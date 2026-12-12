<template>
    <v-dialog v-model="isVisible" max-width="640" persistent>
        <v-card class="reservation-add-dialog">
            <!-- ダイアログヘッダー -->
            <v-card-title class="d-flex align-center pt-5 px-6 pb-2">
                <Icon icon="fluent:record-16-regular" width="24px" height="24px" class="mr-2 text-secondary" />
                <span class="font-weight-bold text-h6">録画予約の追加</span>
                <v-spacer></v-spacer>
                <v-btn icon variant="text" size="small" @click="handleClose">
                    <Icon icon="fluent:dismiss-16-filled" width="20px" height="20px" />
                </v-btn>
            </v-card-title>

            <v-card-text class="pt-2 px-6 pb-4">
                <!-- 対象番組情報カード -->
                <div v-if="program" class="program-summary-card mb-4">
                    <div class="channel-info mb-1">
                        <span class="channel-name">{{ channel?.name ?? program.channel_id }}</span>
                        <span class="ml-2 text-text-darken-1">{{ formattedProgramTime }}</span>
                    </div>
                    <div class="program-title font-weight-bold text-body-1" v-html="ProgramUtils.decorateProgramInfo(program, 'title')"></div>
                </div>

                <!-- 予約タイプ選択（torne 風） -->
                <div class="section-title mb-2">予約タイプ</div>
                <div class="reservation-type-list mb-4">
                    <div v-for="typeOption in typeOptions" :key="typeOption.value"
                        class="reservation-type-card"
                        :class="{ 'reservation-type-card--selected': selectedType === typeOption.value }"
                        @click="selectedType = typeOption.value">
                        <div class="type-radio mr-3">
                            <div class="type-radio__circle" :class="{ 'type-radio__circle--checked': selectedType === typeOption.value }"></div>
                        </div>
                        <div class="type-info">
                            <div class="type-label font-weight-bold">{{ typeOption.label }}</div>
                            <div class="type-desc text-caption text-text-darken-1">{{ typeOption.description }}</div>
                        </div>
                    </div>
                </div>

                <!-- 定期予約の詳細設定（1回録画以外で表示） -->
                <div v-if="isRecurring" class="recurring-options mb-2">
                    <div class="section-title mb-2">自動予約の設定</div>

                    <!-- キーワード候補チップ (複数候補がある場合) -->
                    <div v-if="titleCandidates.length > 1" class="keyword-candidates mb-2">
                        <span class="text-caption text-text-darken-1 mr-1">番組名候補:</span>
                        <div class="keyword-chips d-inline-flex flex-wrap align-center">
                            <v-chip
                                v-for="cand in titleCandidates"
                                :key="cand"
                                size="small"
                                variant="tonal"
                                :color="searchKeyword === cand ? 'secondary' : undefined"
                                class="mr-1 mb-1 cursor-pointer"
                                @click="searchKeyword = cand">
                                {{ cand }}
                            </v-chip>
                        </div>
                    </div>

                    <!-- 検索キーワード (タイトル) -->
                    <div class="mb-3">
                        <v-text-field
                            v-model="searchKeyword"
                            label="検索キーワード（番組名）"
                            hint="サブタイトルや話数を除いた番組名で指定します。手動で微調整も可能です。"
                            persistent-hint
                            density="compact"
                            variant="outlined"
                            hide-details="auto"
                            class="keyword-field" />
                    </div>

                    <!-- 詳細絞り込みオプション -->
                    <div class="options-container pa-3 rounded">
                        <v-checkbox
                            v-model="limitToCurrentChannel"
                            label="このチャンネルのみ録画する (推奨)"
                            density="compact"
                            hide-details
                            class="my-1" />
                        <div class="text-caption text-text-darken-1 ml-8 mb-2">
                            チェックを外すと他チャンネルの同名番組（再放送など）も検索対象になります。
                        </div>

                        <v-checkbox
                            v-model="limitToTimeRange"
                            :label="`放送時間帯（${timeRangeLabel}）に限定する (推奨)`"
                            density="compact"
                            hide-details
                            class="my-1" />
                        <div class="text-caption text-text-darken-1 ml-8 mb-2">
                            放送時間の変更・遅れに対応できるよう、前後2〜3時間のマージンを含めています。
                        </div>

                        <v-checkbox
                            v-model="limitDuration"
                            :label="`番宣・ミニ枠を除外する (${durationMin}分〜${durationMax}分)`"
                            density="compact"
                            hide-details
                            class="my-1" />
                        <div class="text-caption text-text-darken-1 ml-8">
                            5分枠の番宣や直前特番の誤録画を防ぎます。
                        </div>
                    </div>
                </div>
            </v-card-text>

            <!-- アクションボタン -->
            <v-card-actions class="px-6 pb-5 pt-0">
                <v-spacer></v-spacer>
                <v-btn variant="text" :disabled="isSubmitting" @click="handleClose">
                    キャンセル
                </v-btn>
                <v-btn color="secondary" variant="flat" class="px-4" :loading="isSubmitting" @click="handleSubmit">
                    <Icon icon="fluent:checkmark-16-regular" width="18px" height="18px" class="mr-1" />
                    予約を確定する
                </v-btn>
            </v-card-actions>
        </v-card>
    </v-dialog>
</template>

<script lang="ts" setup>
import dayjs from 'dayjs';
import { ref, computed, watch } from 'vue';

import Message from '@/message';
import { type IChannel } from '@/services/Channels';
import { type IProgram, type IProgramSearchCondition, type IProgramSearchConditionDate } from '@/services/Programs';
import ReservationConditions from '@/services/ReservationConditions';
import Reservations, { type IRecordSettings } from '@/services/Reservations';
import { ProgramUtils } from '@/utils';

// Props
const props = defineProps<{
    modelValue: boolean;
    program: IProgram | null;
    channel: IChannel | null;
    recordSettings: IRecordSettings | null;
}>();

// Emits
const emit = defineEmits<{
    (e: 'update:modelValue', value: boolean): void;
    (e: 'added'): void;
}>();

const isVisible = computed({
    get: () => props.modelValue,
    set: (val: boolean) => emit('update:modelValue', val),
});

// 予約種別
type ReservationType = 'once' | 'weekly' | 'mon_to_fri' | 'mon_to_sat' | 'daily';

const selectedType = ref<ReservationType>('once');
const searchKeyword = ref('');
const limitToCurrentChannel = ref(true);
const limitToTimeRange = ref(true);
const limitDuration = ref(true);
const isSubmitting = ref(false);

// 曜日の日本語表示用
const dayOfWeekNames = ['日', '月', '火', '水', '木', '金', '土'];

// 番組の曜日
const programDayOfWeek = computed(() => {
    if (!props.program) return 0;
    return dayjs(props.program.start_time).day();
});

// 番組の曜日名 (例: "木")
const programDayOfWeekName = computed(() => {
    return dayOfWeekNames[programDayOfWeek.value];
});

// 番組の時間表示
const formattedProgramTime = computed(() => {
    if (!props.program) return '';
    return ProgramUtils.getProgramTime(props.program);
});

// 番組の長さ（分単位）
const programDurationMinutes = computed(() => {
    if (!props.program) return 30;
    return Math.max(1, Math.round(props.program.duration / 60));
});

// 番組長フィルタの最小値・最大値（分）
const durationMin = computed(() => {
    return Math.max(5, Math.floor(programDurationMinutes.value * 0.5));
});
const durationMax = computed(() => {
    return Math.ceil(programDurationMinutes.value * 2.0);
});

// 時間帯限定のラベル
const timeRangeLabel = computed(() => {
    if (!props.program) return '';
    const start = dayjs(props.program.start_time).subtract(2, 'hour');
    const end = dayjs(props.program.end_time).add(2, 'hour');
    return `${start.format('HH:mm')} 〜 ${end.format('HH:mm')}`;
});

// 定期予約かどうか
const isRecurring = computed(() => selectedType.value !== 'once');

// キーワード候補リスト
const titleCandidates = computed(() => {
    if (!props.program) return [];
    return ProgramUtils.extractTitleCandidates(props.program.title);
});

// torne 風の選択肢リスト
const typeOptions = computed(() => [
    {
        value: 'once' as ReservationType,
        label: '1回のみ録画',
        description: 'この番組の指定回のみを予約録画します。',
    },
    {
        value: 'weekly' as ReservationType,
        label: `毎週録画 (毎週${programDayOfWeekName.value}曜)`,
        description: `毎週${programDayOfWeekName.value}曜日の同時刻に自動録画します。`,
    },
    {
        value: 'mon_to_fri' as ReservationType,
        label: '月〜金 (帯番組)',
        description: '月曜日から金曜日までの平日同時刻に自動録画します。',
    },
    {
        value: 'mon_to_sat' as ReservationType,
        label: '月〜土 (帯番組)',
        description: '月曜日から土曜日までの同時刻に自動録画します。',
    },
    {
        value: 'daily' as ReservationType,
        label: '毎日 (帯番組)',
        description: '曜日を問わず毎日同時刻に自動録画します。',
    },
]);

// ダイアログが開かれたときの初期化
watch(() => props.modelValue, (newVal) => {
    if (newVal && props.program) {
        selectedType.value = 'once';
        searchKeyword.value = titleCandidates.value[0] || ProgramUtils.extractCleanTitle(props.program.title);
        limitToCurrentChannel.value = true;
        limitToTimeRange.value = true;
        limitDuration.value = true;
        isSubmitting.value = false;
    }
});

// 閉じる
const handleClose = () => {
    if (isSubmitting.value) return;
    isVisible.value = false;
};

// 予約確定
const handleSubmit = async () => {
    if (!props.program) return;
    isSubmitting.value = true;

    try {
        const recordSettings = props.recordSettings;
        if (!recordSettings) {
            Message.error('録画設定を取得できませんでした。');
            isSubmitting.value = false;
            return;
        }

        // 1. 「1回のみ録画」の場合
        if (selectedType.value === 'once') {
            const success = await Reservations.addReservation(props.program.id, recordSettings);
            if (success) {
                Message.success('録画予約を追加しました。');
                emit('added');
                isVisible.value = false;
            }
            return;
        }

        // 2. 定期録画（毎週 / 帯番組）の場合
        const keyword = searchKeyword.value.trim();
        if (!keyword) {
            Message.warning('検索キーワードを入力してください。');
            isSubmitting.value = false;
            return;
        }

        // 放送日時範囲 (date_ranges) の組み立て
        let dateRanges: IProgramSearchConditionDate[] | null = null;
        if (limitToTimeRange.value) {
            const programStart = dayjs(props.program.start_time);
            const programEnd = dayjs(props.program.end_time);

            if (selectedType.value === 'weekly') {
                // 毎週: 前後2時間のマージン
                const windowStart = programStart.subtract(2, 'hour');
                const windowEnd = programEnd.add(2, 'hour');
                dateRanges = [{
                    start_day_of_week: windowStart.day(),
                    start_hour: windowStart.hour(),
                    start_minute: windowStart.minute(),
                    end_day_of_week: windowEnd.day(),
                    end_hour: windowEnd.hour(),
                    end_minute: windowEnd.minute(),
                }];
            } else if (selectedType.value === 'mon_to_fri') {
                // 月〜金: 1(月) 〜 5(金)
                const windowStart = programStart.subtract(1, 'hour');
                const windowEnd = programEnd.add(1, 'hour');
                dateRanges = [{
                    start_day_of_week: 1,
                    start_hour: windowStart.hour(),
                    start_minute: windowStart.minute(),
                    end_day_of_week: 5,
                    end_hour: windowEnd.hour(),
                    end_minute: windowEnd.minute(),
                }];
            } else if (selectedType.value === 'mon_to_sat') {
                // 月〜土: 1(月) 〜 6(土)
                const windowStart = programStart.subtract(1, 'hour');
                const windowEnd = programEnd.add(1, 'hour');
                dateRanges = [{
                    start_day_of_week: 1,
                    start_hour: windowStart.hour(),
                    start_minute: windowStart.minute(),
                    end_day_of_week: 6,
                    end_hour: windowEnd.hour(),
                    end_minute: windowEnd.minute(),
                }];
            } else if (selectedType.value === 'daily') {
                // 毎日: 0(日) 〜 6(土)
                const windowStart = programStart.subtract(1, 'hour');
                const windowEnd = programEnd.add(1, 'hour');
                dateRanges = [{
                    start_day_of_week: 0,
                    start_hour: windowStart.hour(),
                    start_minute: windowStart.minute(),
                    end_day_of_week: 6,
                    end_hour: windowEnd.hour(),
                    end_minute: windowEnd.minute(),
                }];
            }
        }

        // チャンネル範囲 (service_ranges) の組み立て
        const serviceRanges = limitToCurrentChannel.value ? [{
            network_id: props.program.network_id,
            transport_stream_id: props.channel ? (props.channel as any).transport_stream_id ?? props.program.network_id : props.program.network_id,
            service_id: props.program.service_id,
        }] : null;

        // 番組検索条件 (IProgramSearchCondition)
        const condition: IProgramSearchCondition = {
            is_enabled: true,
            keyword: keyword,
            exclude_keyword: '',
            note: '',
            is_title_only: true, // 番組名のみを対象にする (誤爆防止)
            is_case_sensitive: false,
            is_fuzzy_search_enabled: false,
            is_regex_search_enabled: false,
            service_ranges: serviceRanges,
            genre_ranges: null,
            is_exclude_genre_ranges: false,
            date_ranges: dateRanges,
            is_exclude_date_ranges: false,
            duration_range_min: limitDuration.value ? durationMin.value : null,
            duration_range_max: limitDuration.value ? durationMax.value : null,
            broadcast_type: 'All',
            duplicate_title_check_scope: 'SameChannelOnly',
            duplicate_title_check_period_days: 6,
        };

        const success = await ReservationConditions.addReservationCondition(condition, recordSettings);
        if (success) {
            const typeLabel = typeOptions.value.find(t => t.value === selectedType.value)?.label ?? '定期';
            Message.success(`「${keyword}」の${typeLabel}予約を追加しました。`);
            emit('added');
            isVisible.value = false;
        }
    } catch (error) {
        console.error('Failed to add reservation condition:', error);
        Message.error('自動録画予約の追加に失敗しました。');
    } finally {
        isSubmitting.value = false;
    }
};
</script>

<style lang="scss" scoped>
.reservation-add-dialog {
    background: rgb(var(--v-theme-background));
    border-radius: 16px !important;
}

.program-summary-card {
    background: rgba(255, 255, 255, 0.04);
    border: 1px solid rgba(255, 255, 255, 0.08);
    border-radius: 10px;
    padding: 12px 14px;

    .channel-info {
        font-size: 0.85rem;
    }

    .channel-name {
        color: rgb(var(--v-theme-secondary));
        font-weight: bold;
    }

    .program-title {
        color: rgb(var(--v-theme-text));
        line-height: 1.4;
    }
}

.section-title {
    font-size: 0.9rem;
    font-weight: bold;
    color: rgb(var(--v-theme-text-darken-1));
}

.reservation-type-list {
    display: flex;
    flex-direction: column;
    gap: 8px;
}

.reservation-type-card {
    display: flex;
    align-items: center;
    padding: 10px 14px;
    border: 1px solid rgba(255, 255, 255, 0.1);
    border-radius: 10px;
    background: rgba(255, 255, 255, 0.02);
    cursor: pointer;
    transition: all 0.2s ease;

    &:hover {
        background: rgba(255, 255, 255, 0.06);
        border-color: rgba(255, 255, 255, 0.2);
    }

    &--selected {
        background: rgba(var(--v-theme-secondary), 0.12) !important;
        border-color: rgb(var(--v-theme-secondary)) !important;

        .type-label {
            color: rgb(var(--v-theme-secondary));
        }
    }

    .type-radio {
        &__circle {
            width: 18px;
            height: 18px;
            border-radius: 50%;
            border: 2px solid rgba(255, 255, 255, 0.4);
            display: flex;
            align-items: center;
            justify-content: center;
            transition: all 0.2s ease;

            &--checked {
                border-color: rgb(var(--v-theme-secondary));

                &::after {
                    content: '';
                    width: 10px;
                    height: 10px;
                    border-radius: 50%;
                    background: rgb(var(--v-theme-secondary));
                }
            }
        }
    }

    .type-label {
        font-size: 0.95rem;
        color: rgb(var(--v-theme-text));
        line-height: 1.3;
    }

    .type-desc {
        line-height: 1.3;
    }
}

.options-container {
    background: rgba(255, 255, 255, 0.03);
    border: 1px solid rgba(255, 255, 255, 0.06);
}
</style>
