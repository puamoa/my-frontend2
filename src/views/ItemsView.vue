<!-- src/views/ItemsView.vue -->
<template>
  <div class="items">
    <h2>📋 아이템 관리</h2>

    <!-- 아이템 추가 폼 -->
    <form @submit.prevent="addItem" class="add-form">
      <input v-model="newItem.name" placeholder="아이템 이름" required />
      <input v-model="newItem.description" placeholder="설명" />
      <button type="submit">추가</button>
    </form>

    <!-- 아이템 목록 -->
    <div class="item-list">
      <div v-for="item in items" :key="item.id" class="item-card">
        <div>
          <strong>{{ item.name }}</strong>
          <p>{{ item.description }}</p>
        </div>
        <button @click="removeItem(item.id)" class="delete-btn">삭제</button>
      </div>
      <p v-if="items.length === 0">아이템이 없습니다.</p>
    </div>

    <router-link to="/">← 홈으로</router-link>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue';
import api from '../api';

const items = ref([]);
const newItem = ref({ name: '', description: '' });

const fetchItems = async () => {
  try {
    const response = await api.getItems();
    items.value = response.data;
  } catch (error) {
    console.error('아이템 로드 실패:', error);
  }
};

const addItem = async () => {
  try {
    await api.createItem(newItem.value);
    newItem.value = { name: '', description: '' };
    await fetchItems();
  } catch (error) {
    console.error('아이템 추가 실패:', error);
  }
};

const removeItem = async (id) => {
  try {
    await api.deleteItem(id);
    await fetchItems();
  } catch (error) {
    console.error('아이템 삭제 실패:', error);
  }
};

onMounted(fetchItems);
</script>
