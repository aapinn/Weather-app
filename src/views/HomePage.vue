<template>
  <ion-page>
    <ion-header>
      <ion-toolbar color="primary">
        <ion-title>Cuaca Jakarta</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content class="ion-padding">
      <div class="weather-card">
        <div style="display: flex; justify-content: space-between; align-items: center">
          <div>
            <p class="desc">Jakarta, Indonesia</p>
            <p class="temp" v-if="weatherData.length > 0">{{ weatherData[0].temperature }}°C</p>
            <p class="desc" v-if="weatherData.length > 0">{{ formatTime(weatherData[0].time) }}</p>
          </div>
          <ion-icon :icon="sunnyOutline" size="large"></ion-icon>
        </div>
      </div>

      <ion-card class="info-card">
        <ion-card-content>
          <div style="display: flex; justify-content: space-between; align-items: center">
            <ion-text color="medium"><strong>Prakiraan Suhu Per Jam</strong></ion-text>
            <ion-button fill="clear" size="small" @click="ambilData" :disabled="loading">
              <ion-icon :icon="refreshOutline" slot="start"></ion-icon>
              {{ loading ? 'Memuat...' : 'Muat Ulang' }}
            </ion-button>
          </div>
        </ion-card-content>
      </ion-card>

      <ion-card class="info-card" v-if="weatherData.length > 0">
        <ion-card-content style="padding: 0">
          <ion-list lines="full">
            <ion-item v-for="(item, index) in weatherData" :key="item.time">
              <ion-label>
                <span class="gradient-header">{{ index + 1 }}</span>
              </ion-label>
              <ion-label class="ion-text-center">
                <ion-icon :icon="timeOutline" style="vertical-align: middle; margin-right: 4px"></ion-icon>
                {{ formatTime(item.time) }}
              </ion-label>
              <ion-label class="ion-text-end">
                <ion-icon :icon="thermometerOutline" style="vertical-align: middle; margin-right: 4px; color: var(--ion-color-danger)"></ion-icon>
                <strong>{{ item.temperature }}°C</strong>
              </ion-label>
            </ion-item>
          </ion-list>
        </ion-card-content>
      </ion-card>

      <ion-card class="info-card" v-if="weatherData.length === 0 && !loading">
        <ion-card-content class="ion-text-center">
          <ion-icon :icon="cloudOutline" size="large" color="medium"></ion-icon>
          <p>Tekan tombol di bawah untuk mengambil data cuaca</p>
          <ion-button expand="block" @click="ambilData" class="ion-margin-top">
            <ion-icon :icon="cloudDownloadOutline" slot="start"></ion-icon>
            Ambil Data Cuaca
          </ion-button>
        </ion-card-content>
      </ion-card>

      <ion-card class="info-card" v-if="loading">
        <ion-card-content class="ion-text-center">
          <ion-spinner name="crescent"></ion-spinner>
          <p class="ion-margin-top">Mengambil data cuaca...</p>
        </ion-card-content>
      </ion-card>
    </ion-content>
  </ion-page>
</template>

<script lang="ts">
import EndPointAccess from '@/services';
import {
  IonPage, IonHeader, IonToolbar, IonTitle, IonContent,
  IonCard, IonCardContent, IonButton, IonIcon, IonList,
  IonItem, IonLabel, IonText, IonSpinner
} from '@ionic/vue'
import {
  sunnyOutline, refreshOutline, timeOutline,
  thermometerOutline, cloudOutline, cloudDownloadOutline
} from 'ionicons/icons'
import { defineComponent } from 'vue'

export default defineComponent({
  name: 'HomePage',
  components: {
    IonPage, IonHeader, IonToolbar, IonTitle, IonContent,
    IonCard, IonCardContent, IonButton, IonIcon, IonList,
    IonItem, IonLabel, IonText, IonSpinner
  },
  data() {
    return {
      weatherData: [] as any[],
      loading: false,
      sunnyOutline, refreshOutline, timeOutline,
      thermometerOutline, cloudOutline, cloudDownloadOutline
    }
  },
  methods: {
    formatTime(timeStr: string) {
      const date = new Date(timeStr)
      return date.toLocaleTimeString('id-ID', { hour: '2-digit', minute: '2-digit' })
    },
    async ambilData() {
      this.loading = true
      try {
        const api = new EndPointAccess(
          'https://api.open-meteo.com/v1/forecast?latitude=-6.2&longitude=106.8&hourly=temperature_2m'
        )
        const response = await api.getRes()
        this.weatherData = response.data.hourly.time.map(
          (time: string, index: number) => ({
            time,
            temperature: response.data.hourly.temperature_2m[index]
          })
        )
      } catch (err) {
        console.error(err)
      } finally {
        this.loading = false
      }
    }
  }
})
</script>

<style scoped>
.weather-card {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border-radius: 16px;
  padding: 24px;
  margin: 16px 0;
  box-shadow: 0 4px 15px rgba(102, 126, 234, 0.4);
}

.weather-card .temp {
  font-size: 3rem;
  font-weight: 700;
  margin: 4px 0;
}

.weather-card .desc {
  font-size: 1rem;
  opacity: 0.9;
  margin: 2px 0;
}

.info-card {
  border-radius: 12px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
  margin: 12px 0;
}

.gradient-header {
  font-weight: 600;
  color: var(--ion-color-primary);
}
</style>
