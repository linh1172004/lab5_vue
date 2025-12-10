<template>
  <div class="card border-0 shadow rounded-4 hover-effect">
    <div class="card-header bg-info bg-gradient text-white p-3">
      <h5 class="mb-0 fw-bold">⚡ Bài 2: V-model Reactivity</h5>
    </div>
    <div class="card-body p-4">
      <label class="fw-bold text-secondary mb-2">Nhập dữ liệu vào đây:</label>
      <div class="input-group mb-3 shadow-sm">
        <span class="input-group-text bg-white">✍️</span>
        <input v-model="userInput" class="form-control form-control-lg text-primary" placeholder="Gõ gì đó đi..." />
      </div>
      <div class="p-3 bg-light rounded-3 border border-dashed">
        Giá trị hiện tại: <strong class="text-danger fs-5">{{ userInput }}</strong>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue';
const userInput = ref('FPL Polytechnic');
</script>