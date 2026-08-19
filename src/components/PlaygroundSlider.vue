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

// #region 追加分

const setupCoverflowSlider = (splide: SplideType) => {
  // 1. Coverflow 表示の基準となる要素・スライド数・見た目の設定値を用意する。
  const root = splide.root;
  const ORIGINAL_COUNT = slides.length;
  const INACTIVE_SCALE = 0.7;
  const SYNC_CLASS = 'is-visual-sync';

  // 2. 初期表示ではアニメーションさせず、現在のスライド位置に見た目を同期する。
  syncImmediately(splide.index, splide.index);

  // 3. スライドの移動開始時に、移動元から移動先へ Coverflow の見た目を切り替える。
  splide.on('move', (newIndex, prevIndex) => {
    // 3-1. ループ内で現在中央にある移動元スライドの物理インデックスを取得する。
    const Move = splide.Components.Move;
    const physicalPrevIndex = Move.toIndex(Move.getPosition());

    // 3-2. transition を一時的に止め、移動元の実体またはクローンへ見た目を即時同期する。
    root.classList.add(SYNC_CLASS);
    applyVisualState(prevIndex, physicalPrevIndex);

    // 3-3. transition が無効な状態をリフローで確定してから、再び有効にする。
    void root.offsetWidth;
    root.classList.remove(SYNC_CLASS);

    // 3-4. 移動先を中央表示に更新し、拡大・縮小と位置補正をアニメーションさせる。
    applyVisualState(newIndex, newIndex);
  });

  // 4. リサイズ後は再計算された幅を使い、現在位置の見た目をアニメーションなしで再同期する。
  splide.on('resized', () => {
    syncImmediately(splide.index, splide.index);
  });

  /**
   * transitionなしで現在の物理位置へvisual stateを同期する。
   */
  function syncImmediately(logicalIndex: number, rawIndex: number = logicalIndex) {
    // 1. 同期中を示すクラスを付け、CSS transition を一時的に無効化する。
    root.classList.add(SYNC_CLASS);

    // 2. 指定された論理・物理インデックスを基準に、中央表示と位置補正を反映する。
    applyVisualState(logicalIndex, rawIndex);

    // 3. 強制リフローを発生させ、transition が無効な状態で変更を確定する。
    void root.offsetWidth;

    // 4. 同期用クラスを外し、以降の変更で transition が働く状態に戻す。
    root.classList.remove(SYNC_CLASS);
  }

  /**
   * targetLogicalIndex:
   *   物理インデックスが見つからない場合に使う「正規インデックス」。
   *
   * anchorRawIndex:
   *   現在画面中央にあるコピーのSlide.index。
   *
   * loopでは同じ論理スライドがoriginal/cloneとして複数存在するため、
   * anchorRawIndexと一致する物理スライドだけをactive表示にする。
   */
  function applyVisualState(targetLogicalIndex: number, anchorRawIndex: number) {
    // 1. original と clone を含む全スライドを物理インデックス順に取得する。
    const Slides = getSlidesSorted();
    if (!Slides.length) return;

    // 2. 対象の論理インデックスを original のスライド数の範囲に正規化する。
    const targetLogical = mod(targetLogicalIndex, ORIGINAL_COUNT);

    // 3. 現在中央にある実体またはクローンを、物理インデックスから探す。
    let anchorPosition = Slides.findIndex((Slide) => Slide.index === anchorRawIndex);

    // 4. 物理インデックスで見つからない場合は、正規化した論理インデックスで探し直す。
    if (anchorPosition < 0) {
      anchorPosition = Slides.findIndex((Slide) => Slide.index === targetLogical);
    }

    // 5. 中央にするスライドを特定できなければ、見た目を変更せず終了する。
    if (anchorPosition < 0) return;

    // 6. 中央の物理スライドだけを active にし、カードの拡大表示を切り替える。
    Slides.forEach((Slide, index) => {
      Slide.slide.querySelector('.card')?.classList.toggle('active', index === anchorPosition);
    });

    // 7. 中央スライドの幅を取得し、中央は等倍、それ以外は縮小する倍率を用意する。
    const slideWidth = Slides[anchorPosition].slide.getBoundingClientRect().width;
    const scales = Slides.map((_, index) => (index === anchorPosition ? 1 : INACTIVE_SCALE));

    // 8. 中央スライドを基準位置 0 として、各スライドの横方向の補正量を初期化する。
    const shifts = new Array(Slides.length).fill(0);
    shifts[anchorPosition] = 0;

    // 9. 縮小で生じる隙間を詰めるため、中央から右方向へ補正量を積み上げる。
    for (let i = anchorPosition + 1; i < Slides.length; i++) {
      const correction = slideWidth * ((scales[i - 1] + scales[i]) / 2 - 1);
      shifts[i] = shifts[i - 1] + correction;
    }

    // 10. 同じ計算を中央から左方向にも行い、補正量を積み上げる。
    for (let i = anchorPosition - 1; i >= 0; i--) {
      const correction = slideWidth * ((scales[i] + scales[i + 1]) / 2 - 1);
      shifts[i] = shifts[i + 1] - correction;
    }

    // 11. 計算した補正量を CSS カスタムプロパティへ設定し、各スライドを横移動させる。
    Slides.forEach((Slide, i) => {
      Slide.slide.style.setProperty('--shift', `${shifts[i]}px`);
    });
  }

  function mod(index: number, length: number) {
    // 1. 負のインデックスも含め、値を 0 以上 length 未満の範囲へ正規化する。
    return ((index % length) + length) % length;
  }

  function getSlidesSorted() {
    // 1. Splide が管理する original と clone の全スライドを配列へ集める。
    const slides: SlideComponent[] = [];

    splide.Components.Slides.forEach((Slide) => {
      slides.push(Slide);
    });

    // 2. 画面上の並びを計算できるよう、物理インデックスの昇順に並べ替える。
    slides.sort((a, b) => a.index - b.index);

    // 3. 並べ替えたスライド一覧を呼び出し元へ返す。
    return slides;
  }
};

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
