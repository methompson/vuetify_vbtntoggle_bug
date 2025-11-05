<template>
  <v-container class="fill-height" max-width="900">
    <div>
      <v-img class="mb-4" height="150" src="@/assets/logo.png" />

      <div class="mb-8 text-center">
        <div class="text-body-2 font-weight-light mb-n1">Welcome to</div>
        <h1 class="text-h2 font-weight-bold">Vuetify</h1>
      </div>

      <v-row>
        <v-col cols="12">
          <VBtnToggle v-model="viewType" color="primary" group>
            <VBtn icon="mdi-view-grid" />
            <VBtn icon="mdi-format-list-bulleted" />
          </VBtnToggle>
        </v-col>
      </v-row>
    </div>
  </v-container>
</template>

<script setup lang="ts">
import { ref } from "vue";

const viewType = ref<string | null>(null);
</script>
