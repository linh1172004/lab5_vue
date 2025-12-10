<template>
  <div class="card border-0 shadow rounded-4 hover-effect">
    <div class="card-header bg-success bg-gradient text-white p-3">
      <h5 class="mb-0 fw-bold">📝 Bài 3: Form Thông tin cá nhân</h5>
    </div>
    <div class="card-body p-4">
      <div class="row align-items-center">
        <div class="col-md-6 mb-3 mb-md-0">
          <div class="form-floating mb-3">
            <input v-model="userInfo.name" class="form-control" id="floatingName" placeholder="Họ tên">
            <label for="floatingName">Họ và Tên</label>
          </div>
          <div class="form-floating mb-3">
            <input v-model="userInfo.age" type="number" class="form-control" id="floatingAge" placeholder="Tuổi">
            <label for="floatingAge">Tuổi</label>
          </div>
          <div class="form-floating">
            <input v-model="userInfo.email" type="email" class="form-control" id="floatingEmail" placeholder="Email">
            <label for="floatingEmail">Email</label>
          </div>
        </div>
        
        <div class="col-md-6">
          <div class="p-4 text-white rounded-4 shadow" 
               style="background: linear-gradient(45deg, #11998e, #38ef7d);">
            <h4 class="mb-3 border-bottom pb-2">🆔 Thẻ Thông Tin</h4>
            <p class="mb-1 opacity-75">Họ tên:</p>
            <p class="fs-5 fw-bold">{{ userInfo.name || '...' }}</p>
            
            <div class="row">
              <div class="col-4">
                <p class="mb-1 opacity-75">Tuổi:</p>
                <p class="fw-bold">{{ userInfo.age || '--' }}</p>
              </div>
              <div class="col-8">
                <p class="mb-1 opacity-75">Email:</p>
                <p class="fw-bold text-truncate">{{ userInfo.email || '...' }}</p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { reactive } from 'vue';
const userInfo = reactive({ name: '', age: null, email: '' });
</script>