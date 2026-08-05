<!-- src/views/HomeView.vue -->
<template>
  <div class="home">
    <h1>🚀 3-Tier Web Application</h1>
    <p>Vue.js + Spring Boot + MySQL on AWS</p>

    <div class="status-card">
      <h3>서비스 상태</h3>
      <p :class="statusClass">API: {{ apiStatus }}</p>
      <button @click="checkHealth">상태 확인</button>
    </div>

    <nav>
      <router-link to="/items">📋 아이템 관리</router-link>
    </nav>
  </div>
</template>

<script setup>
import { ref } from 'vue';
import api from '../api';

const apiStatus = ref('확인 중...');
const statusClass = ref('');

const checkHealth = async () => {
  try {
    await api.healthCheck();
    apiStatus.value = '✅ 정상';
    statusClass.value = 'status-ok';
  } catch (error) {
    apiStatus.value = '❌ 연결 실패';
    statusClass.value = 'status-error';
  }
};

checkHealth();
</script>
