<template>
  <div class="slide-panel">
    <div class="wrapper">
      <div
        class="numbered-slide"
        :style="{ backgroundColor }"
      >
        {{ number }}
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
defineProps<{
  backgroundColor: string;
  number: number;
}>();
</script>

<style lang="scss" scoped>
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
