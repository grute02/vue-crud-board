<script setup>
import { ref, onMounted, computed } from "vue";
import { marked } from "marked";

const posts = ref([]);
const newTitle = ref("");
const newContent = ref("");
const editId = ref(0);
let postStorage = [];

onMounted(() => {
  if (postStorage.length > 0) {
    posts.value = [...postStorage];
  }
});

function save() {
  postStorage = [...posts.value];
}

function addPost() {
  if (!newTitle.value) return;
  const lastId = posts.value.length == 0 ? 0 : posts.value[posts.value.length - 1].id;
  posts.value.push({
    id: lastId + 1,
    title: newTitle.value,
    content: newContent.value,
    isPinned: false,
  });
  save();
  newTitle.value = "";
  newContent.value = "";
}

function deletePost(postId) {
  if (confirm("삭제하시겠습니까?")) {
    const indexToDelete = posts.value.findIndex((p) => p.id === postId);
    if (indexToDelete > -1) {
      posts.value.splice(indexToDelete, 1);
      save();
    }
  }
}

function updatePost() {
  save();
  editId.value = 0;
}

function togglePin(postToToggle) {
  postToToggle.isPinned = !postToToggle.isPinned;
  save();
}

const compiledMarkdown = computed(() => {
  return (content) => {
    if (!content) return "";
    return marked(content);
  };
});

const sortedPosts = computed(() => {
  return [...posts.value].sort((a, b) => {
    if (a.isPinned !== b.isPinned) {
      return b.isPinned - a.isPinned;
    }
    return b.id - a.id;
  });
});
</script>

<template>
  <div class="min-h-screen bg-gradient-to-br from-blue-50 to-indigo-100 py-8 px-4">
    <div class="w-full max-w-4xl mx-auto">
      <div class="bg-white rounded-2xl shadow-xl overflow-hidden">
        <div class="bg-gradient-to-r from-blue-500 to-indigo-600 px-6 py-5">
          <h1
            class="text-2xl font-bold text-white text-center flex items-center justify-center gap-2"
          >
            <span class="text-3xl">🗒️</span>
            <span>개인 게시판</span>
          </h1>
        </div>
        <div class="p-6">
          <div class="space-y-3 mb-6">
            <input
              type="text"
              v-model.trim="newTitle"
              class="w-full px-4 py-3 border-2 border-gray-200 rounded-lg"
              placeholder="제목을 입력하세요"
            />
            <textarea
              v-model.trim="newContent"
              class="w-full px-4 py-3 border-2 border-gray-200 rounded-lg"
              placeholder="내용을 마크다운으로 입력하세요. (예: # 제목)"
              rows="3"
            ></textarea>
            <button
              @click="addPost"
              class="w-full px-6 py-3 bg-blue-500 hover:bg-blue-600 text-white font-semibold rounded-lg"
            >
              글 추가하기
            </button>
          </div>

          <div class="space-y-3">
            <div
              v-for="post in sortedPosts"
              :key="post.id"
              :class="[
                'rounded-lg p-4 transition-shadow border',
                post.isPinned ? 'bg-yellow-50 border-yellow-200' : 'bg-gray-50 border-gray-200',
              ]"
            >
              <template v-if="editId != post.id">
                <div class="flex justify-between items-start">
                  <div class="flex-1">
                    <h3 class="font-bold text-lg text-gray-800">{{ post.title }}</h3>
                    <div
                      class="mt-2 text-gray-600 prose"
                      v-html="compiledMarkdown(post.content)"
                    ></div>
                  </div>
                  <div class="flex gap-2 ml-4">
                    <button
                      @click="togglePin(post)"
                      :class="[
                        'px-3 py-1.5 rounded',
                        post.isPinned ? 'text-yellow-600' : 'text-gray-400',
                      ]"
                      title="상단 고정"
                    >
                      📌
                    </button>
                    <button @click="editId = post.id" class="px-3 py-1.5 rounded" title="수정">
                      ✏️
                    </button>
                    <button @click="deletePost(post.id)" class="px-3 py-1.5 rounded" title="삭제">
                      🗑️
                    </button>
                  </div>
                </div>
              </template>
              <template v-else>
                <div class="space-y-3">
                  <input
                    type="text"
                    v-model.trim="post.title"
                    class="w-full px-3 py-2 border-2 border-blue-300 rounded-lg"
                  />
                  <textarea
                    v-model.trim="post.content"
                    class="w-full px-3 py-2 border-2 border-blue-300 rounded-lg"
                    rows="4"
                  ></textarea>
                  <div class="flex justify-end gap-2">
                    <button
                      @click="updatePost()"
                      class="px-4 py-2 bg-green-500 hover:bg-green-600 text-white rounded"
                    >
                      ✓ 저장
                    </button>
                    <button
                      @click="editId = 0"
                      class="px-4 py-2 bg-gray-400 hover:bg-gray-500 text-white rounded"
                    >
                      ✕ 취소
                    </button>
                  </div>
                </div>
              </template>
            </div>

            <div v-if="posts.length == 0" class="text-center py-12 text-gray-400">
              <div class="text-5xl mb-3">📄</div>
              <p>작성된 글이 없습니다.</p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style>
.prose h1,
.prose h2,
.prose h3 {
  margin-bottom: 0.5em;
  font-weight: 600;
}
.prose p {
  margin-bottom: 1em;
}
.prose ul,
.prose ol {
  padding-left: 1.5em;
  margin-bottom: 1em;
}
.prose li {
  margin-bottom: 0.25em;
}
.prose a {
  color: #3b82f6;
  text-decoration: underline;
}
.prose code {
  background-color: #e5e7eb;
  padding: 0.2em 0.4em;
  border-radius: 0.25rem;
}
.prose pre {
  background-color: #1f2937;
  color: #d1d5db;
  padding: 1em;
  border-radius: 0.5rem;
}
</style>
