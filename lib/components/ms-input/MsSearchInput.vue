<!-- Parsec Cloud (https://parsec.cloud) Copyright (c) BUSL-1.1 2016-present Scille SAS -->

<template>
  <div
    class="input-content ms-search-input"
    id="ms-search-input"
    @click="setFocus()"
  >
    <ion-icon
      :icon="search"
      slot="start"
      class="icon"
    />
    <ion-input
      class="input"
      ref="input"
      :value="modelValue"
      :placeholder="$msTranslate(placeholder)"
      :clear-input="true"
      aria-hidden="false"
      @ion-input="onChange($event)"
      @ion-focus="hasFocus = true"
      @ion-blur="hasFocus = false"
      @keyup.enter="onEnterPress()"
      mode="ios"
      :debounce="debounce"
    />
    <!-- mode=ios to change the clear icon style -->
  </div>
</template>

<script setup lang="ts">
import { InputInputEventDetail, IonInputCustomEvent } from '@ionic/core';
import { IonIcon, IonInput } from '@ionic/vue';
import { Translatable } from '@lib/services';
import { search } from 'ionicons/icons';
import { ref, useTemplateRef } from 'vue';

const props = defineProps<{
  modelValue?: string;
  placeholder?: Translatable;
  debounce?: number;
}>();

const inputRef = useTemplateRef('input');
const hasFocus = ref(false);

const emits = defineEmits<{
  (e: 'change', value: string): void;
  (e: 'enter'): void;
  (e: 'update:modelValue', value: string): void;
  (e: 'clear'): void;
}>();

defineExpose({
  setFocus,
  selectText,
});

function setFocus(): void {
  setTimeout(() => {
    if (inputRef.value && inputRef.value.$el) {
      inputRef.value.$el.setFocus();
    }
  }, 100);
}

async function selectText(range?: [number, number]): Promise<void> {
  if (!inputRef.value) return;
  const input = await inputRef.value.$el.getInputElement();

  let begin = 0;
  let end = props.modelValue ? props.modelValue.length : 0;
  if (range) {
    begin = range[0];
    end = range[1];
  }
  input.setSelectionRange(begin, end);
}

function onEnterPress(): void {
  if (props.modelValue && props.modelValue.length > 0) {
    emits('enter');
  }
}

function onChange(event: IonInputCustomEvent<InputInputEventDetail>): void {
  emits('update:modelValue', event.detail.value ?? '');
  emits('change', event.detail.value ?? '');
  if (event.detail.event?.type === 'click' && !event.detail.value) {
    emits('clear');
  }
}
</script>

<style scoped lang="scss">
@use '@lib/theme' as ms;

.ms-search-input {
  width: 100%;
  overflow: hidden;

  .icon {
    flex-shrink: 0;
    font-size: 1.125rem;
    color: ms.color('icon-neutral-default');
    opacity: ms.opacity('disabled');
  }
}
</style>
