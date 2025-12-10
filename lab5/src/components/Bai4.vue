<template>
  <div class="card border-0 shadow-lg rounded-4">
    <div class="card-header bg-warning bg-gradient text-dark p-3">
      <h5 class="mb-0 fw-bold">📰 Bài 4: Mini Blog App</h5>
    </div>
    <div class="card-body p-4 bg-light">
      <div class="row">
        <div class="col-md-5 mb-4">
          <CreatePost @add-post="addPost" />
        </div>
        
        <div class="col-md-7">
          <h5 class="text-secondary mb-3">
            Danh sách bài viết mới nhất 
            <span class="badge bg-primary">{{ posts.length }}</span>
          </h5>
          
          <div class="posts-container" style="max-height: 500px; overflow-y: auto; padding-right: 5px;">
            
            <div v-for="(post, index) in posts" :key="index" class="mb-3">
              <PostList 
                :post="post" 
                @delete-post="deletePost(index)" 
              />
            </div>

            <div v-if="posts.length === 0" class="text-center text-muted py-5">
               📭 Chưa có bài viết nào.
            </div>

          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, watch } from 'vue';
import CreatePost from './CreatePost.vue';
import PostList from './PostList.vue';

const posts = ref([]);

onMounted(() => {
  const savedPosts = sessionStorage.getItem('myBlogPosts');
  if (savedPosts) {
    posts.value = JSON.parse(savedPosts);
  } else {
    posts.value = [
      { title: 'Chào mừng đến với VueJS', author: 'FPT Poly', content: 'VueJS là framework tuyệt vời...' },
      { title: 'Làm quen với Bootstrap 5', author: 'Admin', content: 'Bootstrap giúp thiết kế web nhanh chóng...' }
    ];
  }
});

watch(posts, (newPosts) => {
  sessionStorage.setItem('myBlogPosts', JSON.stringify(newPosts));
}, { deep: true });

function addPost(newPost) {
  posts.value.unshift(newPost);
}

// ===> Hàm xóa bài viết mới thêm vào <===
function deletePost(index) {
  // Hỏi xác nhận trước khi xóa (tùy chọn)
  if(confirm('Bạn có chắc muốn xóa bài này không?')) {
    posts.value.splice(index, 1); // Xóa 1 phần tử tại vị trí index
  }
}
</script>