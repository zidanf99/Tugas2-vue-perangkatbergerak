<template>
  <div class="weather-app">
    <h1>Prakiraan Cuaca Jakarta</h1>
    
    <p v-if="loading" class="status-message">Memuat data cuaca...</p>
    
    <p v-else-if="error" class="status-message error">{{ error }}</p>

    <div v-else class="table-container">
      <table>
        <thead>
          <tr>
            <th>Waktu Pengukuran</th>
            <th>Suhu (°C)</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="(item, index) in weatherData" :key="index">
            <td>{{ formatTime(item.time) }}</td>
            <td class="temperature">{{ item.temperature }} °C</td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue';

// State variables
const weatherData = ref([]);
const loading = ref(true);
const error = ref(null);

// Fungsi untuk mengambil data dari API
const fetchWeather = async () => {
  try {
    const response = await fetch('https://api.open-meteo.com/v1/forecast?latitude=-6.2&longitude=106.8&hourly=temperature_2m');
    
    if (!response.ok) {
      throw new Error('Gagal mengambil data dari API');
    }
    
    const data = await response.json();

    // API Open-Meteo memisahkan array time dan temperature. 
    // Kita gabungkan menjadi array of objects agar mudah di-looping di template.
    weatherData.value = data.hourly.time.map((timeString, index) => ({
      time: timeString,
      temperature: data.hourly.temperature_2m[index]
    }));
    
  } catch (err) {
    error.value = err.message;
  } finally {
    loading.value = false;
  }
};

// Fungsi untuk memformat format waktu (ISO 8601) menjadi format lokal Indonesia
const formatTime = (datetime) => {
  const date = new Date(datetime);
  return date.toLocaleString('id-ID', {
    weekday: 'short',
    day: 'numeric',
    month: 'short',
    year: 'numeric',
    hour: '2-digit',
    minute: '2-digit'
  });
};

// Jalankan fetchWeather saat komponen pertama kali dimuat
onMounted(() => {
  fetchWeather();
});
</script>

<style scoped>
.weather-app {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  max-width: 600px;
  margin: 2rem auto;
  padding: 1rem;
  box-shadow: 0 4px 6px rgba(0,0,0,0.1);
  border-radius: 8px;
  background-color: #ffffff;
  color: #333;
}

h1 {
  text-align: center;
  color: #2c3e50;
  margin-bottom: 1.5rem;
}

.status-message {
  text-align: center;
  font-size: 1.2rem;
  font-weight: bold;
}

.error {
  color: #e74c3c;
}

.table-container {
  /* Membatasi tinggi tabel agar bisa di-scroll */
  max-height: 500px; 
  overflow-y: auto;
  border: 1px solid #ddd;
  border-radius: 4px;
}

table {
  width: 100%;
  border-collapse: collapse;
}

th, td {
  padding: 12px 15px;
  text-align: left;
  border-bottom: 1px solid #ddd;
}

th {
  background-color: #f8f9fa;
  color: #2c3e50;
  font-weight: 600;
  /* Membuat header tabel tetap di atas saat di-scroll */
  position: sticky;
  top: 0; 
}

tbody tr:hover {
  background-color: #f1f1f1;
}

.temperature {
  font-weight: bold;
  color: #e67e22;
}
</style>