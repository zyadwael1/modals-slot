<template>
  <button>
    <slot>
      <div></div>
      <label>{{ label }}</label>
      <div></div>
    </slot>
  </button>
</template>

<script setup lang="ts">
defineProps<{
  label: string;
  suffix_icon?: string;
  prefix_icon?: string;
}>();
</script>

<style scoped></style>
