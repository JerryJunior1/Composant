<script setup>
import { ref, shallowReactive } from 'vue';
let id=0
let listElement=ref([{
    id:id++, nom:'Le dilleme'},
    {id:id++, nom:'L\'alchimiste'},
    {id:id++, nom:'L etranger'},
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
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    
 }


</style>
