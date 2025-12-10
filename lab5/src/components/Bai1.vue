<template>
  <div class="card border-0 shadow rounded-4 hover-effect overflow-hidden">
    <div class="card-header bg-primary bg-gradient text-white p-3">
      <h5 class="mb-0 fw-bold">✨ Bài 1: Binding Thông điệp</h5>
    </div>
    <div class="card-body p-4 text-center">
      <div class="alert alert-success border-0 shadow-sm fs-5 py-3">
        {{ message }} 📢
      </div>
      <button class="btn btn-dark btn-lg rounded-pill px-4 shadow" @click="updateMessage">
        🔄 Thay đổi thông điệp
      </button>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue';

// Khai báo nội dung tin nhắn để dễ quản lý
const defaultMessage = 'Xin chào! Đây là thông điệp ban đầu.';
const newMessage = '🎉 Chúc mừng! Bạn đã thay đổi thông điệp thành công.';

const message = ref(defaultMessage);

const updateMessage = () => {
  // Kiểm tra: Nếu tin nhắn hiện tại giống tin nhắn gốc -> đổi sang mới
  if (message.value === defaultMessage) {
    message.value = newMessage;
  } else {
    // Ngược lại -> đổi về gốc
    message.value = defaultMessage;
  }
};
</script>