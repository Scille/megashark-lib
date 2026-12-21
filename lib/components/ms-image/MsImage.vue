<!-- Parsec Cloud (https://parsec.cloud) Copyright (c) BUSL-1.1 2016-present Scille SAS -->

<template>
  <div
    v-if="isSvg(image)"
    class="ms-image svg-container"
    v-html="image"
  />
  <img
    v-else
    class="ms-image"
    :src="image"
  />
</template>

<script setup lang="ts">
defineProps<{
  image: string;
}>();

function isSvg(imageData: string): boolean {
  return imageData.startsWith('<');
}
</script>

<style scoped lang="scss">
@use '@lib/theme' as ms;

.svg-container {
  color: var(--fill-color, ms.color('surface-brand-default'));
  display: flex;
}
</style>
