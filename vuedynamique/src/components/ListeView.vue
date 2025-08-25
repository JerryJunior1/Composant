<script setup>
import { ref } from 'vue';
let id=0
let listElement=ref([{
    id:id++, nom:'Le dilleme'},
    {id:id++, nom:'L\'alchimiste'},
    {id:id++, nom:'L\'alchimiste'},
    {id:id++, nom:'L\'alchimiste'}
    ])
</script>

<template>
  
  
  <div>
      <li v-for="item in listElement" :key="item.id">{{ item.nom }}</li>
  </div>
</template>

<style scoped>
 li {
    list-style-type: none;
    margin: 4px;
 }
 div{
    margin: 20px;
 }

</style>
