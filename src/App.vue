<template>
  <div class="wrapper">
    <div class="slider-panel">
      <VideoSlider
        ref="videoSliderRef"
        :slides
        :showControls
        :showClones
        :showInspect
        @click-slide="clickSlide"
        @active-index-change="onActiveIndexChange"
        @autoplay-change="onAutoplayChange"
      />
    </div>
    <div class="control-panel">
      <div class="status-panel">
        <VideoStatus :isVideoPlaying />
        <VolumeControl
          :isMuted
          :isVideoPlaying
          @toggle-mute="toggleMute"
        />
        <ControlsControl
          :showControls
          @toggle-controls="toggleControls"
        />
        <SliderControl
          :isAutoplaying
          @toggle-autoplay="toggleAutoplay"
        />
        <ClonesControl
          :showClones
          @toggle-clones="toggleClones"
        />
        <InspectControl
          :showInspect
          @toggle-inspect="toggleInspect"
        />
      </div>
      <div class="log-area">
        <div
          v-for="(log, index) in logs"
          :key="index"
          class="log-item"
        >
          {{ log }}
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import type VideoSlider from '@/components/VideoSlider.vue';

const slides = [{ backgroundColor: '#ff6b6b' }, { backgroundColor: '#4dabf7' }, { backgroundColor: '#51cf66' }, { backgroundColor: '#ffd43b' }];

const activeIndex = ref(0);
const isVideoPlaying = ref(false);
const isAutoplaying = ref(true);
const isMuted = ref(true);

const toggleMute = () => {
  isMuted.value = !isMuted.value;
  addLog(`${isMuted.value ? '🔇音声をOFFにしました' : '🔊音声をONにしました'}`);
};

const showControls = ref(false);
const toggleControls = () => {
  showControls.value = !showControls.value;
  addLog(`🕹️${showControls.value ? 'コントロールを表示しました' : 'コントロールを非表示にしました'}`);
};

const showClones = ref(false);
const toggleClones = () => {
  showClones.value = !showClones.value;
  addLog(`🧬${showClones.value ? 'クローンスライドが可視化されました' : 'クローンスライドの可視化を解除しました'}`);
};

const showInspect = ref(false);
const toggleInspect = () => {
  showInspect.value = !showInspect.value;
  addLog(`🔬${showInspect.value ? 'スライドの状態が可視化されました' : 'スライドの状態可視化を解除しました'}`);
};

const clickSlide = (index: number, cloneIndex?: number) => {
  if (cloneIndex === -1) {
    addLog(`🖱️✅スライドがクリックされました index: ${index}`);
  } else {
    addLog(`🖱️🧬クローンスライドがクリックされました cloneIndex: ${cloneIndex}`);
  }
};

const onActiveIndexChange = (index: number) => (activeIndex.value = index);

const onAutoplayChange = (playing: boolean) => {
  if (isAutoplaying.value !== playing) {
    isAutoplaying.value = playing;
    addLog(`🖼️${isAutoplaying.value ? '▶️オートスライドが再開されました' : '⏸️オートスライドが停止されました'}`);
  } else {
    isAutoplaying.value = playing;
  }
};

const toggleAutoplay = () => {
  isAutoplaying.value = !isAutoplaying.value;
  if (isAutoplaying.value) {
    videoSliderEl.value?.playAutoplay();
    addLog('🖼️▶️オートスライドが再開されました');
  } else {
    videoSliderEl.value?.pauseAutoplay();
    addLog('🖼️⏸️オートスライドが停止されました');
  }
};

const videoSliderEl = useTemplateRef<InstanceType<typeof VideoSlider>>('videoSliderRef');

const logs = ref<string[]>([]);
const addLog = (message: string) => {
  logs.value.unshift(message);
  if (logs.value.length > 15) logs.value.pop();
};

addLog('📢ここにログが表示されます');
</script>

<style lang="scss" scoped>
.wrapper {
  display: flex;
  flex-direction: column;
  justify-content: center;
  width: 100%;
  height: 100%;
  .slider-panel {
    height: 300px;
    min-height: 300px;
    padding-top: 50px;
    background: linear-gradient(to bottom, #f0f8ff, #a0d8ef, #87ceeb, #00bfff, #1e90ff, #4682b4);
  }
  .control-panel {
    padding: 20px 30px;
    width: 100%;
    height: 100%;
    display: flex;
    flex-direction: column;
    align-items: center;
    padding-bottom: 20px;
    gap: 20px;
    .status-panel {
      display: flex;
      gap: 12px;
      background-color: rgba(0, 0, 0, 0.1);
      padding: 8px 12px;
      border-radius: 15px;
      align-items: center;
      justify-content: center;
    }

    .log-area {
      min-height: 220px;
      max-height: 220px;
      max-width: 500px;
      width: 100%;
      overflow-y: auto;
      background-color: rgba(0, 0, 0, 0.1);
      border-radius: 8px;
      padding: 8px;
      color: #333;
      font-size: 12px;
      &::-webkit-scrollbar {
        width: 12px;
      }
      &::-webkit-scrollbar-track {
        background: #ebd8b7;
        border-radius: 5px;
      }

      &::-webkit-scrollbar-thumb {
        background: rgba(0, 0, 0, 0.1);
        border-radius: 5px;
        border: 2px solid rgba(0, 0, 0, 0.1);
      }

      &::-webkit-scrollbar-thumb:hover {
        background: rgba(0, 0, 0, 0.3);
      }
      .log-item {
        padding: 2px 0;
        border-bottom: 1px solid rgba(0, 0, 0, 0.05);
        &:last-child {
          border-bottom: none;
        }
      }
    }
  }
}
</style>
