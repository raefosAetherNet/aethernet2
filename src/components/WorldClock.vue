<script setup lang="ts">
import { onMounted, onUnmounted, ref } from 'vue';

interface TimeZoneData {
  name: string;
  timezone: string;
  time: string;
  date: string;
}

const timeZones = ref<TimeZoneData[]>([
  { name: 'New York', timezone: 'America/New_York', time: '', date: '' },
  { name: 'London', timezone: 'Europe/London', time: '', date: '' },
  { name: 'Tokyo', timezone: 'Asia/Tokyo', time: '', date: '' },
  { name: 'Sydney', timezone: 'Australia/Sydney', time: '', date: '' },
  { name: 'Dubai', timezone: 'Asia/Dubai', time: '', date: '' },
  { name: 'Singapore', timezone: 'Asia/Singapore', time: '', date: '' },
  { name: 'São Paulo', timezone: 'America/Sao_Paulo', time: '', date: '' },
  { name: 'Los Angeles', timezone: 'America/Los_Angeles', time: '', date: '' },
]);

let intervalId: NodeJS.Timeout | null = null;

function updateClocks() {
  const now = new Date();
  
  timeZones.value.forEach((tz) => {
    const formatter = new Intl.DateTimeFormat('en-US', {
      timeZone: tz.timezone,
      hour: '2-digit',
      minute: '2-digit',
      second: '2-digit',
      hour12: true,
    });
    
    const dateFormatter = new Intl.DateTimeFormat('en-US', {
      timeZone: tz.timezone,
      weekday: 'short',
      month: 'short',
      day: 'numeric',
      year: 'numeric',
    });
    
    tz.time = formatter.format(now);
    tz.date = dateFormatter.format(now);
  });
}

onMounted(() => {
  updateClocks();
  intervalId = setInterval(updateClocks, 1000);
});

onUnmounted(() => {
  if (intervalId) {
    clearInterval(intervalId);
  }
});
</script>

<template>
  <main class="world-clock">
    <h1>🌍 World Clock</h1>
    <div class="clock-grid">
      <div v-for="tz in timeZones" :key="tz.timezone" class="clock-card">
        <div class="location">{{ tz.name }}</div>
        <div class="time">{{ tz.time }}</div>
        <div class="date">{{ tz.date }}</div>
      </div>
    </div>
  </main>
</template>

<style scoped>
.world-clock {
  padding: 2rem;
  max-width: 1200px;
  margin: 0 auto;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

h1 {
  text-align: center;
  color: #333;
  margin-bottom: 2rem;
  font-size: 2.5rem;
}

.clock-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 1.5rem;
}

.clock-card {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border-radius: 12px;
  padding: 1.5rem;
  color: white;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.clock-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 8px 25px rgba(0, 0, 0, 0.3);
}

.location {
  font-size: 0.9rem;
  font-weight: 600;
  opacity: 0.9;
  text-transform: uppercase;
  letter-spacing: 1px;
  margin-bottom: 0.5rem;
}

.time {
  font-size: 2.5rem;
  font-weight: bold;
  font-family: 'Courier New', monospace;
  letter-spacing: 2px;
  margin-bottom: 0.5rem;
}

.date {
  font-size: 0.85rem;
  opacity: 0.8;
}

@media (max-width: 768px) {
  .world-clock {
    padding: 1rem;
  }

  h1 {
    font-size: 1.8rem;
    margin-bottom: 1.5rem;
  }

  .clock-grid {
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 1rem;
  }

  .time {
    font-size: 1.8rem;
  }
}
</style>
