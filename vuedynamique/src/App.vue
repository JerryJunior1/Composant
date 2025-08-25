<script setup>
import GrilleView from './components/GrilleView.vue';
import ListeView from './components/ListeView.vue';
import { shallowRef } from 'vue';

let vueActive = shallowRef(ListeView)
// let components = {
//   ListeView,
//   GrilleView,

// }


</script>

<template>
  <h1>Liste de livre</h1>
  <button @click="() => vueActive=ListeView">Liste</button>
  <button @click="() => vueActive=GrilleView">Grid</button>
  <button>Tableau</button>
  <!-- <ListeView></ListeView>
<GrilleView></GrilleView> -->
  <component :is="vueActive"></component>
</template>

<style scoped></style>
