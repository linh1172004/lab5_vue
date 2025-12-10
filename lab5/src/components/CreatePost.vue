<template>
  <div class="card border-0 shadow-sm rounded-3">
    <div class="card-body">
      <h5 class="card-title text-primary">✏️ Viết bài mới</h5>
      <input v-model="title" class="form-control mb-2 rounded-pill" placeholder="Tiêu đề bài viết..." />
      <input v-model="author" class="form-control mb-2 rounded-pill" placeholder="Tên tác giả..." />
      <textarea v-model="content" class="form-control mb-3 rounded-3" rows="3" placeholder="Nội dung..."></textarea>
      <button @click="submit" class="btn btn-primary w-100 rounded-pill shadow-sm fw-bold">
        🚀 Đăng bài ngay
      </button>
    </div>
  </div>
</template>
<script setup>
import { ref } from 'vue';
const emit = defineEmits(['add-post']);
const title = ref('');
const author = ref('');
const content = ref('');
function submit() {
  if (title.value) {
    emit('add-post', { title: title.value, author: author.value, content: content.value });
    title.value = ''; author.value = ''; content.value = '';
  }
}
</script>