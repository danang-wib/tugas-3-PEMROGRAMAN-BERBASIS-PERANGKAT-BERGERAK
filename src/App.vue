<template>
  <ion-page>
    <ion-header>
      <ion-toolbar color="primary">
        <ion-title>Crypto Table</ion-title>
      </ion-toolbar>
    </ion-header>

 
    <ion-content class="ion-padding" :fullscreen="true">

      <div v-if="loading" class="loading">
        <ion-spinner></ion-spinner>
      </div>

     
      <div class="table-container" v-if="!loading">
        <table class="crypto-table">
          <thead>
            <tr>
              <th>Rank</th>
              <th>Name</th>
              <th>Symbol</th>
              <th>Price (USD)</th>
            </tr>
          </thead>

          <tbody>
            <tr v-for="item in cryptos" :key="item.id">
              <td>{{ item.rank }}</td>
              <td>{{ item.name }}</td>
              <td>{{ item.symbol }}</td>
              <td>${{ item.price_usd }}</td>
            </tr>
          </tbody>
        </table>
      </div>

    </ion-content>
  </ion-page>
</template>

<script lang="ts">
import { defineComponent, ref, onMounted } from "vue";
import axios from "axios";

export default defineComponent({
  name: "HomePage",
  setup() {
    const cryptos = ref<any[]>([]);
    const loading = ref(true);

    const loadData = async () => {
      try {
        const res = await axios.get("https://api.coinlore.net/api/tickers/");
        cryptos.value = res.data.data;
      } catch (err) {
        console.error("API error:", err);
      }
      loading.value = false;
    };

    onMounted(loadData);

    return { cryptos, loading };
  }
});
</script>

<style>

ion-content {
  --padding-top: 0 !important;
  --padding-bottom: 0 !important;
  --background: transparent !important;
  --background-color: transparent !important;
  --offset-top: 0 !important;
  --offset-bottom: 0 !important;
  --overflow: hidden !important; 
}


ion-content::part(scroll) {
  background: transparent !important;
}

ion-content::part(background) {
  background: transparent !important;
}


ion-content::part(mask) {
  display: none !important;
}


.table-container {
  overflow-y: scroll;
  height: 100vh;        
  padding: 0;
  margin: 0;
}


.crypto-table {
  width: 100%;
  background: white;
  border-collapse: collapse;
}

.crypto-table th,
.crypto-table td {
  border: 1px solid #ccc;
  padding: 8px;
}

.crypto-table th {
  background: #efefef;
}

</style>
