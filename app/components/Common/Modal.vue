<template>
  <div
    v-if="model"
    class="back-drop fixed inset-0 z-40 bg-gray-400/50 flex justify-center items-center"
  >
    <div
      class="logout-modal-content bg-white w-[512px] h-[525px] rounded-md px-[24px] pt-[28px] pb-[56px] text-center flex flex-col items-center"
    >
      <button class="closeBtn self-end text-2xl" @click="change">
        &times;
      </button>

      <slot />
    </div>
  </div>
</template>

<script setup lang="ts">
const model = defineModel();

function change() {
  model.value = !model.value;
}
</script>
<style scoped></style>
