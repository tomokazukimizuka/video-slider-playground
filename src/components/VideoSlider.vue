<template>
  <div class="slider">
    <SplideSlider
      ref="sliderRef"
      :options
      :showClones
      :showInspect
      :showControls
      @click-slide="clickslidesSlide"
      @active-index-change="activeIndexChange"
    >
      <template
        v-for="(slide, index) in slides"
        :key="index"
        #[`slide-${index}`]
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
      </template>
    </SplideSlider>
  </div>
</template>

<script lang="ts" setup>
import type SplideSlider from '@/components/SplideSlider.vue';
import styles from '@/assets/breakpoints.module.scss';
import type { Options } from '@splidejs/splide';

defineProps<{
  slides: { backgroundColor: string }[];
  showControls: boolean;
  showClones: boolean;
  showInspect: boolean;
}>();

const emits = defineEmits<{
  'click-slide': [index: number, cloneIndex?: number];
  'active-index-change': [index: number];
  'autoplay-change': [playing: boolean];
}>();

const clickslidesSlide = (index: number, cloneIndex?: number) => emits('click-slide', index, cloneIndex);
const activeIndexChange = (index: number) => emits('active-index-change', index);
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
</script>

<style lang="scss" scoped>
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
</style>
