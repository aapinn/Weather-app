<template>
  <ion-page>
    <ion-header>
      <ion-toolbar color="primary">
        <ion-title>Prakiraan Cuaca</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content class="ion-padding">
      <ion-card class="info-card">
        <ion-card-content>
          <div style="display: flex; justify-content: space-between; align-items: center">
            <ion-text color="medium"><strong>Prakiraan 7 Hari</strong></ion-text>
            <ion-button fill="clear" size="small" @click="ambilPrakiraan" :disabled="loading">
              <ion-icon :icon="refreshOutline" slot="start"></ion-icon>
              {{ loading ? 'Memuat...' : 'Muat Ulang' }}
            </ion-button>
          </div>
        </ion-card-content>
      </ion-card>

      <ion-card class="info-card" v-if="dailyData.length > 0">
        <ion-card-content style="padding: 0">
          <ion-list lines="full">
            <ion-item v-for="(day, index) in dailyData" :key="index">
              <ion-label slot="start" class="ion-text-center" style="min-width: 40px">
                <ion-icon :icon="getWeatherIcon(day.temperatureMax)" size="small"></ion-icon>
              </ion-label>
              <ion-label>
                <strong>{{ day.dayName }}</strong>
              </ion-label>
              <ion-label class="ion-text-end">
                <span style="color: var(--ion-color-danger)">{{ day.temperatureMax }}°</span>
                <span style="color: var(--ion-color-medium)"> / {{ day.temperatureMin }}°</span>
              </ion-label>
            </ion-item>
          </ion-list>
        </ion-card-content>
      </ion-card>

      <ion-card class="info-card" v-if="dailyData.length === 0 && !loading">
        <ion-card-content class="ion-text-center">
          <ion-icon :icon="calendarOutline" size="large" color="medium"></ion-icon>
          <p>Tekan tombol di bawah untuk melihat prakiraan cuaca</p>
          <ion-button expand="block" @click="ambilPrakiraan" class="ion-margin-top">
            <ion-icon :icon="cloudDownloadOutline" slot="start"></ion-icon>
            Ambil Prakiraan
          </ion-button>
        </ion-card-content>
      </ion-card>

      <ion-card class="info-card" v-if="loading">
        <ion-card-content class="ion-text-center">
          <ion-spinner name="crescent"></ion-spinner>
          <p class="ion-margin-top">Mengambil data prakiraan...</p>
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
  refreshOutline, cloudDownloadOutline, calendarOutline,
  sunnyOutline, cloudOutline, rainyOutline, snowOutline
} from 'ionicons/icons'
import { defineComponent } from 'vue'

const DAYS = ['Minggu', 'Senin', 'Selasa', 'Rabu', 'Kamis', "Jum'at", 'Sabtu']

export default defineComponent({
  name: 'ForecastPage',
  components: {
    IonPage, IonHeader, IonToolbar, IonTitle, IonContent,
    IonCard, IonCardContent, IonButton, IonIcon, IonList,
    IonItem, IonLabel, IonText, IonSpinner
  },
  data() {
    return {
      dailyData: [] as any[],
      loading: false,
      refreshOutline, cloudDownloadOutline, calendarOutline,
      sunnyOutline, cloudOutline, rainyOutline, snowOutline
    }
  },
  methods: {
    getWeatherIcon(temp: number) {
      if (temp > 30) return this.sunnyOutline
      if (temp > 25) return this.cloudOutline
      if (temp > 20) return this.rainyOutline
      return this.snowOutline
    },
    async ambilPrakiraan() {
      this.loading = true
      try {
        const api = new EndPointAccess(
          'https://api.open-meteo.com/v1/forecast?latitude=-6.2&longitude=106.8&daily=temperature_2m_max,temperature_2m_min'
        )
        const response = await api.getRes()
        this.dailyData = response.data.daily.time.map(
          (time: string, index: number) => ({
            dayName: index === 0 ? 'Hari Ini' : DAYS[new Date(time).getDay()],
            temperatureMax: response.data.daily.temperature_2m_max[index],
            temperatureMin: response.data.daily.temperature_2m_min[index]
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
.info-card {
  border-radius: 12px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
  margin: 12px 0;
}
</style>
