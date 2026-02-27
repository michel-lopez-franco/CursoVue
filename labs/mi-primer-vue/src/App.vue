<!-- File: src/App.vue -->
<script setup>
import { ref } from 'vue'

const query = ref('')
const showList = ref(true)
const tools = ref([
  { id: 1, name: 'Vue' },
  { id: 2, name: 'Router' },
  { id: 3, name: 'Pinia' }
])

function toggleList() {
  showList.value = !showList.value
}
</script>

<template>
  <main>
    <h1 :title="'Busqueda: ' + query">Directivas</h1>

    <input v-model="query" placeholder="Filtra por texto" />
    <button @click="toggleList">Mostrar/Ocultar</button>

    <ul v-if="showList">
      <li
        v-for="tool in tools"
        :key="tool.id"
        v-show="tool.name.toLowerCase().includes(query.toLowerCase())"
      >
        {{ tool.name }}
      </li>
    </ul>
    <p v-else>Lista oculta</p>
  </main>
</template>