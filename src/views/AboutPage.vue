<template>
  <ion-page>
    <ion-header>
      <ion-toolbar color="primary">
        <ion-title>Tentang</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content class="ion-padding">
      <div class="about-container">
        <ion-icon :icon="partlySunnyOutline" color="primary" style="font-size: 64px"></ion-icon>
        <h1>Aplikasi Cuaca</h1>
        <p class="subtitle">Informasi cuaca terkini untuk wilayah Jakarta</p>

        <ion-card class="info-card">
          <ion-card-content>
            <ion-list lines="none">
              <ion-item>
                <ion-icon :icon="informationCircleOutline" slot="start" color="primary"></ion-icon>
                <ion-label>
                  <h2>Versi</h2>
                  <p>1.0.0</p>
                </ion-label>
              </ion-item>
              <ion-item>
                <ion-icon :icon="serverOutline" slot="start" color="secondary"></ion-icon>
                <ion-label>
                  <h2>Sumber Data</h2>
                  <p>Open-Meteo API</p>
                </ion-label>
              </ion-item>
              <ion-item>
                <ion-icon :icon="codeSlashOutline" slot="start" color="tertiary"></ion-icon>
                <ion-label>
                  <h2>Framework</h2>
                  <p>Ionic Vue</p>
                </ion-label>
              </ion-item>
            </ion-list>
          </ion-card-content>
        </ion-card>

        <p class="footer-text">Dibuat dengan ❤️ untuk memantau cuaca Jakarta</p>
      </div>
    </ion-content>
  </ion-page>
</template>

<script lang="ts">
import {
  IonPage, IonHeader, IonToolbar, IonTitle, IonContent,
  IonCard, IonCardContent, IonList, IonItem, IonLabel, IonIcon
} from '@ionic/vue'
import {
  partlySunnyOutline, informationCircleOutline,
  serverOutline, codeSlashOutline
} from 'ionicons/icons'
import { defineComponent } from 'vue'

export default defineComponent({
  name: 'AboutPage',
  components: {
    IonPage, IonHeader, IonToolbar, IonTitle, IonContent,
    IonCard, IonCardContent, IonList, IonItem, IonLabel, IonIcon
  },
  data() {
    return {
      partlySunnyOutline, informationCircleOutline,
      serverOutline, codeSlashOutline
    }
  }
})
</script>

<style scoped>
.about-container {
  text-align: center;
  padding: 32px 16px;
}

.about-container h1 {
  font-size: 1.8rem;
  font-weight: 700;
  margin: 16px 0 4px;
}

.subtitle {
  color: var(--ion-color-medium);
  margin-bottom: 24px;
}

.info-card {
  border-radius: 12px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
  margin: 12px 0;
  text-align: left;
}

.footer-text {
  color: var(--ion-color-medium);
  margin-top: 24px;
  font-size: 0.9rem;
}
</style>
