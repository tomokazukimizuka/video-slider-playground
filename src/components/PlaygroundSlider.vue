<template>
  <div class="slider">
    <SplideSlider
      ref="sliderRef"
      :options
      :showClones
      :showInspect
      @splide:mounted="onMounted"
      @click-slide="clickSlide"
    >
      <template
        v-for="(slide, index) in slides"
        :key="index"
        #[`slide-${index}`]
      >
        <div class="slide-position">
          <div class="card">
            <SlidePanel
              :backgroundColor="slide.backgroundColor"
              :number="index + 1"
            />
          </div>
        </div>
      </template>
    </SplideSlider>
  </div>
</template>

<script lang="ts" setup>
import styles from '@/assets/breakpoints.module.scss';
import type SplideSlider from '@/components/SplideSlider.vue';
import type { Options, SlideComponent, Splide as SplideType } from '@splidejs/splide';

const { slides } = defineProps<{
  slides: { backgroundColor: string }[];
  showClones: boolean;
  showInspect: boolean;
}>();

const emits = defineEmits<{
  'click-slide': [index: number, cloneIndex?: number];
  'autoplay-change': [playing: boolean];
}>();

const clickSlide = (index: number, cloneIndex?: number) => emits('click-slide', index, cloneIndex);

const options: Options = {
  type: 'loop',
  start: 0,
  speed: 300,
  focus: 'center',
  autoWidth: true,
  rewind: true,
  autoplay: true,
  trimSpace: true,
  interval: 4000,
  clones: 10,
  gap: 16,
  flickPower: 200,
  snap: true,
  waitForTransition: true,
  mediaQuery: 'max',
  breakpoints: {
    [styles.sp]: {
      gap: 16
    }
  }
};

const onMounted = (splide: SplideType) => {
  setupCoverflowSlider(splide);
};

// #region Coverflow

const INACTIVE_SCALE = 0.7;
const VISUAL_SYNC_CLASS = 'is-visual-sync';

type CoverflowContext = {
  splide: SplideType;
  root: HTMLElement;
  originalSlideCount: number;
};

function setupCoverflowSlider(splide: SplideType) {
  // 1. Coverflow処理で共有する依存値をまとめる。
  const context: CoverflowContext = {
    splide,
    root: splide.root,
    originalSlideCount: slides.length
  };

  // 2. 初期表示を現在のスライド位置へ即時同期する。
  syncCoverflowImmediately(context, splide.index);

  // 3. 移動開始時に、移動元から移動先へ見た目を切り替える。
  splide.on('move', (newIndex, previousIndex) => {
    handleCoverflowMove(context, newIndex, previousIndex);
  });

  // 4. リサイズ後の幅を使い、現在位置の見た目を再同期する。
  splide.on('resized', () => {
    syncCoverflowImmediately(context, splide.index);
  });
}

/** ループ内の物理的な移動元を基準にしてから、移動先の見た目へ遷移させる。 */
function handleCoverflowMove(context: CoverflowContext, newIndex: number, previousIndex: number) {
  const moveComponent = context.splide.Components.Move;
  const physicalPreviousIndex = moveComponent.toIndex(moveComponent.getPosition());

  syncCoverflowImmediately(context, previousIndex, physicalPreviousIndex);
  applyCoverflowVisualState(context, newIndex, newIndex);
}

/** transitionを一時停止し、指定された物理位置へ見た目を即時同期する。 */
function syncCoverflowImmediately(context: CoverflowContext, logicalIndex: number, rawIndex: number = logicalIndex) {
  context.root.classList.add(VISUAL_SYNC_CLASS);
  applyCoverflowVisualState(context, logicalIndex, rawIndex);

  // transitionが無効な状態で変更を確定してから、アニメーションを再び有効にする。
  void context.root.offsetWidth;
  context.root.classList.remove(VISUAL_SYNC_CLASS);
}

/** 中央の物理スライドを特定し、拡大状態と横方向の位置補正を反映する。 */
function applyCoverflowVisualState(context: CoverflowContext, targetLogicalIndex: number, anchorRawIndex: number) {
  const slideComponents = getSlidesSorted(context.splide);
  if (!slideComponents.length) return;

  const targetLogical = normalizeIndex(targetLogicalIndex, context.originalSlideCount);
  let anchorPosition = slideComponents.findIndex((slideComponent) => slideComponent.index === anchorRawIndex);

  // 物理インデックスが見つからない場合は、originalの論理インデックスへフォールバックする。
  if (anchorPosition < 0) {
    anchorPosition = slideComponents.findIndex((slideComponent) => slideComponent.index === targetLogical);
  }

  if (anchorPosition < 0) return;

  slideComponents.forEach((slideComponent, index) => {
    slideComponent.slide.querySelector('.card')?.classList.toggle('active', index === anchorPosition);
  });

  const slideWidth = slideComponents[anchorPosition].slide.getBoundingClientRect().width;
  const scales = slideComponents.map((_, index) => (index === anchorPosition ? 1 : INACTIVE_SCALE));
  const shifts = calculateSlideShifts(scales, anchorPosition, slideWidth);

  slideComponents.forEach((slideComponent, index) => {
    slideComponent.slide.style.setProperty('--shift', `${shifts[index]}px`);
  });
}

/** スライドの縮小で生じる隙間を詰めるため、中央から左右へ補正量を積み上げる。 */
function calculateSlideShifts(scales: number[], anchorPosition: number, slideWidth: number) {
  const shifts = new Array<number>(scales.length).fill(0);
  shifts[anchorPosition] = 0;

  for (let index = anchorPosition + 1; index < scales.length; index++) {
    const correction = slideWidth * ((scales[index - 1] + scales[index]) / 2 - 1);
    shifts[index] = shifts[index - 1] + correction;
  }

  for (let index = anchorPosition - 1; index >= 0; index--) {
    const correction = slideWidth * ((scales[index] + scales[index + 1]) / 2 - 1);
    shifts[index] = shifts[index + 1] - correction;
  }

  return shifts;
}

function getSlidesSorted(splide: SplideType) {
  const slideComponents: SlideComponent[] = [];

  splide.Components.Slides.forEach((slideComponent) => {
    slideComponents.push(slideComponent);
  });

  return slideComponents.sort((a, b) => a.index - b.index);
}

function normalizeIndex(index: number, length: number) {
  return ((index % length) + length) % length;
}

// #endregion
</script>

<style lang="scss">
.slider {
  width: 100%;
  height: 220px;
}

.slide-position {
  width: 100%;
  transition: transform 300ms ease;
  transform: translateX(var(--shift, 0px));
  will-change: transform;

  .card {
    transition: scale 300ms ease;
    transform-origin: center center;
    scale: 0.7;
    &.active {
      scale: 1;
    }
  }
}

.splide.is-visual-sync .splide__slide,
.splide.is-visual-sync .slide-position,
.splide.is-visual-sync .card {
  transition: none !important;
}
</style>
