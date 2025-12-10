<template>
  <div class="container py-5">
    <div class="text-center mb-5">
      <h1 class="display-4 fw-bold text-primary bg-white d-inline-block px-5 py-2 rounded-pill shadow-sm">
        🚀 LAB 5 - VUEJS
      </h1>
      <p class="text-muted mt-2">Data Binding & Reactivity Mastery</p>
    </div>
    
    <div class="row g-4">
      <div class="col-12"><Bai1 /></div>
      <div class="col-12"><Bai2 /></div>
      <div class="col-12"><Bai3 /></div>
      <div class="col-12"><Bai4 /></div>
    </div>

    <footer class="text-center mt-5 text-muted fst-italic">
      Designed with ❤️ by Linh
    </footer>
  </div>
</template>

<script setup>
import Bai1 from './components/Bai1.vue';
import Bai2 from './components/Bai2.vue';
import Bai3 from './components/Bai3.vue';
import Bai4 from './components/Bai4.vue';
</script>