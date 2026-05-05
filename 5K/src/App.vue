<script setup lang="ts">
import { ref, computed } from 'vue';
import AppHeader from './components/AppHeader.vue';
import CountdownCard from './components/CountdownCard.vue';

const runnerName = ref('Jasmine')
const goalDistance = 5
const longestRun = ref(2)

const progressPercent = computed(() => {
  return (longestRun.value / goalDistance) * 100
})



</script>

<template>
  <div class="app-layout">
    <AppHeader v-model:runnerName="runnerName" />
    <main class="dashboard">
      <h2>Velkommen, {{ runnerName || 'løper' }}!</h2>

      <section class="stat-card">
        <h3>Din fremgang mot 5 km</h3>
        <div class="progress-bar-bg">
          <div class="progress-bar-fill" :style="{ width: progressPercent + '%' }"></div>
        </div>
        <p>{{ longestRun }} km av {{ goalDistance }} km fullført</p>
      </section>

      <section class="countdown">
        <CountdownCard/>
      </section>
    </main>
  </div>
</template>

<style scoped>
.dashboard {
  padding: 20px;
  max-width: 600px;
  margin: 0 auto;
}

.stat-card {
  background: rgb(86, 221, 255);
  color: black;
  padding: 20px;
  border-radius: 12px;
  margin-top: 20px;
}

.progress-bar-bg {
  background: #e0e0e0;
  height: 20px;
  border-radius: 10px;
  overflow: hidden;
}

.progress-bar-fill {
  background: #4caf50;
  height: 100%;
  transition: width 0. 5s ease-in-out;
}

.countdown {
  padding: 20px;
  max-width: 600px;
  margin: 0 auto;
}
</style>
