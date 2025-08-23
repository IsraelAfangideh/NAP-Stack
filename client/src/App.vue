<script setup lang="ts">
import { Button, FileUpload, type FileUploadSelectEvent } from 'primevue';
import { ref } from 'vue';

const files = ref<File[] | undefined>([]);

let onVideoSelected = (FileUploadSelectEvent: FileUploadSelectEvent) => {
  files.value = FileUploadSelectEvent.files as File[];
}
</script>

<template>
  <div class="bg-mint-500 flex flex-col items-center gap-4">
    <h1>Welcome to ArchAngel</h1>
    <p>Upload your file below</p>
    <div v-if="files && files.length">
      Selected File: 
      {{ files[0]?.name }}
    </div>
    <div class="flex flex-col">
      <FileUpload @select="onVideoSelected" mode="basic" accept="video/*" />
      <Button label="Upload" />
    </div>
  </div>
</template>

<style scoped></style>
