<script setup lang="ts">
const model = defineModel()
function change(){
    model.value = !model.value
}
</script>

<template>
  
    <div
      class="back-drop fixed inset-0 z-40 bg-gray-400/50 flex justify-center items-center"
    >
      <div
        class="logout-modal-content bg-white w-[512px] h-[525px] rounded-md px-[24px] pt-[28px] pb-[56px] text-center flex flex-col items-center"
      >
        <Button class="closeBtn self-end text-2xl" @click="change">&times;</Button>
        <div class="image h-[261px] w-[273px] bg-gray-500"></div>
        <div
          class="modalText h-[69px] w-[512px] flex flex-col items-center gap-y-3 my-5"
        >
          <h2 class="font-medium">Are you sure you want to logout?</h2>
          <p class="text-gray-400">
            To log back in, you'll need to enter your details in the login form.
          </p>
        </div>
        <div
          class="modalButtons h-[48px] w-[512px] flex justify-center gap-x-5"
        >
          <button
            class="px-[16px] py-[14px] w-[212px] bg-lime-600 rounded-md text-white"
          >
            Keep account open
          </button>
          <button
            class="px-[16px] py-[14px] w-[212px] bg-lime-100 rounded-md text-lime-600"
            @click="change"
          >
            Logout
          </button>
        </div>
      </div>
    </div>
  
</template>
<style scoped></style>
