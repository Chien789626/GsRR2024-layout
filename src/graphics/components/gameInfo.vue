<script setup lang="ts">
import { useReplicant } from 'nodecg-vue-composable';
import { computed, ref } from 'vue';
import { RunDataActiveRun } from '@GsRR2024-layouts/types/schemas/speedcontrol';

interface IfAdjustFontSizeOption {
  // フォントサイズの最大値
  max: number;
  // フォントサイズの最小値
  min: number;
  // フォントサイズの最大値になる文字数
  base: number;
}

const adjustFontSize = (text: string, { max, min, base }: IfAdjustFontSizeOption): number => {
  const textLength = text.length;

  // 基準の文字数に達しない場合は常に最大フォントサイズ
  if (textLength <= base) return max;

  // フォントサイズを可変
  const ratio = max / base;
  const diff = Math.ceil(textLength * ratio);

  // どちらか大きい方
  return Math.max(min, max - (diff - max));
};

const runTitleFS = ref<number>(0);
const runCategoryFS = ref<number>(0);

const runDataActiveRun = useReplicant<RunDataActiveRun>('runDataActiveRun', 'nodecg-speedcontrol');

const runTitle = computed(() => {
  const title = runDataActiveRun?.data?.game ?? '';
  runTitleFS.value = adjustFontSize(title, { max: 40, min: 20, base: 25 });
  return title;
});

const runCategory = computed(() => {
  const category = runDataActiveRun?.data?.category ?? '';
  runCategoryFS.value = adjustFontSize(category, { max: 32, min: 14, base: 21 });
  return category;
});

// const runTitle = computed(() => runDataActiveRun?.data?.game ?? '');
// const runCategory = computed(() => runDataActiveRun?.data?.category ?? '');

const runSystem = computed(() => runDataActiveRun?.data?.system ?? '');
</script>

<template>
  <div class="gametitle">
    <span :style="{ fontSize: runTitleFS + 'px' }">
      {{ runTitle }}
    </span>
  </div>
  <div class="runcategory">
    <span :style="{ fontSize: runCategoryFS + 'px' }">
      {{ runCategory }}
    </span>
  </div>
</template>
