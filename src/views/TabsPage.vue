<template>
  <ion-page>
    <ion-tabs>
      <ion-router-outlet></ion-router-outlet>
      <ion-tab-bar slot="bottom">
        <ion-tab-button tab="home" href="/tabs/home">
          <ion-icon :icon="homeOutline"></ion-icon>
          <ion-label>Cuaca</ion-label>
        </ion-tab-button>

        <ion-tab-button tab="forecast" href="/tabs/forecast">
          <ion-icon :icon="calendarOutline"></ion-icon>
          <ion-label>Prakiraan</ion-label>
        </ion-tab-button>
        
        <ion-tab-button tab="about" href="/tabs/about">
          <ion-icon :icon="informationCircleOutline"></ion-icon>
          <ion-label>Tentang</ion-label>
        </ion-tab-button>
      </ion-tab-bar>
    </ion-tabs>
  </ion-page>
</template>

<script lang="ts">
import { IonPage, IonTabs, IonTabBar, IonTabButton, IonIcon, IonLabel, IonRouterOutlet } from '@ionic/vue'
import { homeOutline, calendarOutline, informationCircleOutline } from 'ionicons/icons'
import { defineComponent } from 'vue'

export default defineComponent({
  name: 'TabsPage',
  components: { IonPage, IonTabs, IonTabBar, IonTabButton, IonIcon, IonLabel, IonRouterOutlet },
  data() {
    return { homeOutline, calendarOutline, informationCircleOutline }
  }
})
</script>
