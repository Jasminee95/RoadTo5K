<script setup lang="ts">
import { computed } from 'vue';

const targetDate = new Date('2026-05-27T00:00:00')
const daysLeft = computed(() => {
    const today = new Date()
    const diffInMs = targetDate.getTime() - today.getTime()
    const diffInDays = Math.ceil(diffInMs / (1000 * 60 * 60 * 24))
    return diffInDays > 0 ? diffInDays : 0
})
</script>

<template>
    <div class="countdown-card">
        <h3>Vårruset 27 Mai</h3>
        <div class="days-circle">
            <span class="number">{{ daysLeft }}</span>
            <span class="label"> dager igjen</span>
        </div>
        <p v-if="daysLeft === 0">I dag er dagen! Lykke til med 5 km! 🏃‍♂️</p>
    </div>
</template>

<style scoped>
.countdown-card {
    background: rgb(86, 221, 255);
    border: 2px solid #3498db;
    color: #3498db;
    font-family:'Gill Sans', 'Gill Sans MT', Calibri, 'Trebuchet MS', sans-serif;
    font-size: 50px;
    border-radius: 15px;
    padding: 20px;
    text-align: center;
    box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}

.days-circle {
    width: 120px;
    height: 120px;
    border-radius: 50%;
    background: #3498db;
    color: white;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    margin: 15px auto;
}

.number {
    font-size: 2.5rem;
    font-weight: bold;
}

.label {
    font-size: 0.8rem;
    text-transform: uppercase;
}
</style>
