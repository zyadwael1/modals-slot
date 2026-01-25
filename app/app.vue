<script setup lang="ts">
const isLogOutModal = ref(false);
const isDeleteAccountModal = ref(false);
</script>

<template>
  <div>
    <button @click="isLogOutModal = true" class="p-4 shadow-2xl border m-5">
      Logout
    </button>
    <LogOutModal v-model="isLogOutModal" v-show="isLogOutModal" />

    <button
      @click="isDeleteAccountModal = true"
      class="p-4 shadow-2xl border m-5"
    >
      Delete Account
    </button>
    <DeleteAccountModal
      v-model="isDeleteAccountModal"
      v-show="isDeleteAccountModal"
    />
  </div>
</template>
