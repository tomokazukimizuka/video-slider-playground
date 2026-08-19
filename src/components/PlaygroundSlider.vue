<template>
  <div class="slider">
    <SplideSlider
      ref="sliderRef"
      :options
      :showClones
      :showInspect
      @splide:mounted="setupCoverflowSlider"
      @splide:move="onMove"
      @click-slide="clickSlide"
    >
      <template
        v-for="(slide, index) in slides"
        :key="index"
        #[`slide-${index}`]
      >
        <div class="slide-position">
          <div
            class="card"
            :class="{ active: index === _activeIndex }"
          >
            <div class="slide-panel">
              <div class="wrapper">
                <div
                  class="numbered-slide"
                  :style="{ backgroundColor: slide.backgroundColor }"
                >
                  {{ index + 1 }}
                </div>
              </div>
            </div>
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
const sliderEl = useTemplateRef<InstanceType<typeof SplideSlider>>('sliderRef');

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

const _activeIndex = ref<number>(options.start ?? 0);
const onMove = (newIndex: number, _prevIndex: number) => {
  _activeIndex.value = newIndex;
};

defineExpose({
  playAutoplay: () => {
    sliderEl.value?.playAutoplay?.();
    emits('autoplay-change', true);
  },
  pauseAutoplay: () => {
    sliderEl.value?.pauseAutoplay?.();
    emits('autoplay-change', false);
  }
});

// #region 追加分

const setupCoverflowSlider = (splide: SplideType) => {
  const root = splide.root;
  const ORIGINAL_COUNT = slides.length;
  const INACTIVE_SCALE = 0.7;
  const CENTER_CLASS = 'is-center-target';
  const SYNC_CLASS = 'is-visual-sync';

  syncImmediately(splide.index, splide.index);

  splide.on('move', (newIndex, prevIndex) => {
    const Move = splide.Components.Move;
    const physicalPrevIndex = Move.toIndex(Move.getPosition());
    root.classList.add(SYNC_CLASS);
    applyVisualState(prevIndex, physicalPrevIndex);
    void root.offsetWidth;
    root.classList.remove(SYNC_CLASS);
    applyVisualState(newIndex, newIndex);
  });

  splide.on('resized', () => {
    syncImmediately(splide.index, splide.index);
  });

  /**
   * transitionなしで現在の物理位置へvisual stateを同期する。
   */
  function syncImmediately(logicalIndex: number, rawIndex: number = logicalIndex) {
    root.classList.add(SYNC_CLASS);
    applyVisualState(logicalIndex, rawIndex);
    // スライドのループ時に不自然にならないようにするため、アニメーションを停止
    // transition:none の状態を確定
    void root.offsetWidth;

    root.classList.remove(SYNC_CLASS);
  }

  /**
   * targetLogicalIndex:
   *   アクティブにする「正規インデックス」。
   *
   * anchorRawIndex:
   *   現在画面中央にあるコピーのSlide.index。
   *
   * loopでは同じ論理スライドがoriginal/cloneとして複数存在するので、
   * 同じlogical indexを持つ全コピーをactive表示にする。
   */
  function applyVisualState(targetLogicalIndex: number, anchorRawIndex: number) {
    const Slides = getSlidesSorted();
    if (!Slides.length) return;
    const targetLogical = mod(targetLogicalIndex, ORIGINAL_COUNT);

    Slides.forEach((Slide) => {
      const logical = mod(Slide.index, ORIGINAL_COUNT);
      Slide.slide.classList.toggle(CENTER_CLASS, logical === targetLogical);
    });

    let anchorPosition = Slides.findIndex((Slide) => Slide.index === anchorRawIndex);

    if (anchorPosition < 0) {
      anchorPosition = Slides.findIndex((Slide) => Slide.index === targetLogical);
    }

    if (anchorPosition < 0) return;

    const slideWidth = Slides[anchorPosition].slide.getBoundingClientRect().width;

    /**
     * 各スライドの見た目の倍率。
     * activeの全コピー = 1.0
     * その他           = 0.7
     */
    const scales = Slides.map((Slide) => (mod(Slide.index, ORIGINAL_COUNT) === targetLogical ? 1 : INACTIVE_SCALE));

    const shifts = new Array(Slides.length).fill(0);

    // 現在中央にあるコピーを基準位置 0 にする。
    shifts[anchorPosition] = 0;

    // 右方向へ積み上げ
    for (let i = anchorPosition + 1; i < Slides.length; i++) {
      const correction = slideWidth * ((scales[i - 1] + scales[i]) / 2 - 1);
      shifts[i] = shifts[i - 1] + correction;
    }

    // 左方向へ積み上げ
    for (let i = anchorPosition - 1; i >= 0; i--) {
      const correction = slideWidth * ((scales[i] + scales[i + 1]) / 2 - 1);
      shifts[i] = shifts[i + 1] - correction;
    }

    Slides.forEach((Slide, i) => {
      Slide.slide.style.setProperty('--shift', `${shifts[i]}px`);
    });
  }

  function mod(index: number, length: number) {
    return ((index % length) + length) % length;
  }

  function getSlidesSorted() {
    const slides: SlideComponent[] = [];

    splide.Components.Slides.forEach((Slide) => {
      slides.push(Slide);
    });

    slides.sort((a, b) => a.index - b.index);

    return slides;
  }
};

// #endregion
</script>

<style lang="scss">
.slider {
  width: 100%;
  height: 220px;
  .slide-panel {
    overflow: hidden;
    width: min(320px, calc(100vw * (320 / 400)));
    aspect-ratio: 16/9;
    box-shadow: 3px 3px 10px 0px rgba(37, 16, 0, 0.5);
    .wrapper {
      width: 100%;
      height: 100%;
      display: flex;
      align-items: center;
      justify-content: center;
      overflow: hidden;
      background: #000;
    }
  }
}

.numbered-slide {
  display: grid;
  width: 100%;
  height: 100%;
  place-items: center;
  color: #fff;
  font-size: 64px;
  font-weight: bold;
  line-height: 1;
  text-shadow: 0 2px 8px rgba(0, 0, 0, 0.2);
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

.splide__slide.is-center-target .card {
  scale: 1;
}

.splide.is-visual-sync .splide__slide,
.splide.is-visual-sync .slide-position,
.splide.is-visual-sync .card {
  transition: none !important;
}
</style>
