<template>
  <div class="container mx-auto my-0 w-4/5">
    <h1 class="text-white text-6xl font-bold text-center mt-12">PyTube Downloader</h1>

    <form @submit.prevent="getFile" class="my-8 bg-white rounded">
      <div class="form-container grid grid-rows-2 gap-2 p-4 mx-auto my-0 w-4/5">
        <div class="input-group flex flex-col gap-1">
          <label for="url">URL</label>
          <input
            id="url"
            type="text"
            v-model="url"
            class="border-black border-2 rounded p-4"
            placeholder="Введите ссылку на YouTube"
          />
        </div>

        <button
          type="submit"
          class="hover:cursor-pointer text-white bg-[#333] rounded p-4"
          :disabled="isLoading || !isValidYouTubeUrl(url)"
        >
          {{ isLoading ? `Загрузка... ${progress}%` : 'Отправить' }}
        </button>

        <div v-if="isLoading" class="mt-2 h-4 bg-gray-200 rounded">
          <div
            class="h-4 bg-green-500 rounded"
            :style="{ width: progress + '%' }"
          ></div>
        </div>
      </div>
    </form>
  </div>
</template>

<script setup>
import { ref } from 'vue';
import axios from 'axios';

const url = ref('');
const isLoading = ref(false);
const progress = ref(0);

const isValidYouTubeUrl = (value) => {
  return /^(https?\:\/\/)?(www\.youtube\.com|youtu\.?be)\/.+$/.test(value.trim());
};

const getFile = async () => {
  if (!isValidYouTubeUrl(url.value)) return;

  isLoading.value = true;
  progress.value = 0;

  try {
    const formData = new URLSearchParams();
    formData.append('url', url.value.trim());

    const response = await axios.post(
      'http://127.0.0.1:8000/get_video',
      formData,
      {
        responseType: 'blob',
        onDownloadProgress: (event) => {
          if (event.total) {
            progress.value = Math.round((event.loaded * 100) / event.total);
          }
        }
      }
    );

    if (response.data) {
      const blob = new Blob([response.data], { type: 'video/mp4' });
      const link = document.createElement('a');
      link.href = window.URL.createObjectURL(blob);
      link.download = 'video.mp4';
      link.click();
    }

  } catch (error) {
    console.error('Ошибка при скачивании:', error);
    alert('Ошибка при скачивании видео. Проверьте URL и попробуйте снова.');
  } finally {
    isLoading.value = false;
    progress.value = 0;
  }
};
</script>
