<template>
  <div 
    class="p-3 border rounded shadow-sm h-100 position-relative"
    :class="{ 'border-danger': post.title && post.title.length > 20 }" 
    :style="{ backgroundColor: post.title && post.title.length > 20 ? '#fff3cd' : '#ffffff' }"
  >
    <button 
      @click="$emit('delete-post')" 
      class="btn btn-sm btn-outline-danger position-absolute top-0 end-0 m-2"
      title="Xóa bài viết này"
    >
      <i class="bi bi-trash"></i> ❌
    </button>

    <h5 class="text-success fw-bold pe-4">{{ post.title }}</h5>
    <h6 class="text-secondary fst-italic badge bg-light text-dark border">
      <i class="bi bi-person-circle"></i> {{ post.author }}
    </h6>
    <p class="card-text mt-2">{{ post.content }}</p>
  </div>
</template>

<script setup>
defineProps({
  post: {
    type: Object,
    required: true,
    default: () => ({ title: '', author: '', content: '' })
  }
});

// Khai báo sự kiện delete-post để gửi ra cha
defineEmits(['delete-post']);
</script>