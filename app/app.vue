<script setup lang="ts">
const isLogOutModal = ref(false);
const isDeleteAccountModal = ref(false);
</script>

<template>
  <div>
    <button @click="isLogOutModal = true" class="p-4 shadow-2xl border m-5">
      Logout
    </button>

    <button
      class="p-4 shadow-2xl border m-5"
      @click="isDeleteAccountModal = true"
    >
      Delete Account
    </button>

    <CommonButton label="normal text">pipi pepo</CommonButton>
    <LogOutModal v-model:is-open="isLogOutModal" v-show="isLogOutModal" />
    <DeleteAccountModal
      v-model="isDeleteAccountModal"
      v-show="isDeleteAccountModal"
    />
  </div>
</template>
