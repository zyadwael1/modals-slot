<script setup lang="ts">
const model = defineModel();
function change() {
  model.value = !model.value;
}
</script>

<template>
  
    <div
      class="back-drop fixed inset-0 z-50 bg-gray-400/50 flex justify-center items-center"
    >
      <div
        class="delete-account-modal-content bg-white w-[512px] h-[525px] rounded-md px-[24px] pt-[28px] pb-[56px] text-center flex flex-col items-center"
      >
        <div
          class="ModalHeader text-xl flex justify-between items-center w-full"
        >
          <h2>Delete Account</h2>
          <Button class="closeBtn text-2xl font-extralight" @click="change">&times;</Button>
        </div>
        <hr class="w-full bg-gray-300 h-[1px] my-5" />

        <div
          class="modalText text-left w-full flex flex-col gap-y-3 my-3"
        >
          <p class=" font-extralight">
            By submitting a request for Fillcart to delete your account, you
            understand and acknowledge that:
          </p>
          <ul class="list-disc list-inside ">
            <li>
              You will lose all personal details you shared with Fillcart.
            </li>
            <li class="my-3">
              You will lose all past transaction details, saved addresses,
              payment methods,..etc.
            </li>
            <li>
              Any individual account associated with this admin account will be
              subsequently deleted.
            </li>
          </ul>
          <p class="font-extralight mt-4">
            Please note that account deletion requests are usually attended
            <span class="font-normal">within 30 days.</span>
          </p>
        </div>

        <div class="modalButtons h-[48px] w-full flex justify-center gap-x-5 ">
          <button @click="change"
            class="px-[16px] py-[14px] w-[230px] bg-lime-600 rounded-md text-white"
          >
            Keep account open
          </button>
          <button
            class="px-[16px] py-[14px] w-[230px] bg-red-300 rounded-md text-white"
            
          >
            Request account deletion
          </button>
        </div>
        
        <p class="font-extralight text-red-600 text-sm w-full my-4">
          All active orders must be completed or canceled before proceeding
          with deletion.
        </p>
      </div>
    </div>
  
</template>
<style scoped></style>
