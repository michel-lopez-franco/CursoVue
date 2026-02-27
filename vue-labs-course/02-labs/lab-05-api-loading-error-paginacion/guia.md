# Lab 05: Consumo de API (`loading/error`) + paginacion simple

## Objetivo del lab
Consumir una API real con `fetch`, manejar carga/error y navegar por paginas.

## Requisitos previos
- `ref`, `watch`, `onMounted`.
- `async/await`.
- Render de listas.

## Pasos numerados
1. Reemplaza `src/App.vue`.
2. Ejecuta y valida navegacion `Anterior/Siguiente`.
3. Simula error cambiando la URL temporalmente.

## Codigo por secciones
```vue
<!-- File: src/App.vue -->
<script setup>
import { ref, watch, onMounted } from 'vue'

const posts = ref([])
const loading = ref(false)
const error = ref('')
const page = ref(1)
const limit = 10
const totalPages = ref(1)

async function loadPosts() {
  loading.value = true
  error.value = ''
  try {
    const res = await fetch(`https://jsonplaceholder.typicode.com/posts?_page=${page.value}&_limit=${limit}`)
    if (!res.ok) throw new Error(`HTTP ${res.status}`)
    const total = Number(res.headers.get('x-total-count') || '0')
    totalPages.value = Math.max(1, Math.ceil(total / limit))
    posts.value = await res.json()
  } catch (err) {
    error.value = err.message || 'Error desconocido'
  } finally {
    loading.value = false
  }
}

watch(page, loadPosts)
onMounted(loadPosts)

function prevPage() {
  if (page.value > 1) page.value--
}

function nextPage() {
  if (page.value < totalPages.value) page.value++
}
</script>

<template>
  <main class="wrap">
    <h1>Lab 05 - API + Pagination</h1>

    <p v-if="loading">Cargando...</p>
    <p v-else-if="error" class="error">Error: {{ error }}</p>

    <ul v-else>
      <li v-for="post in posts" :key="post.id">
        <h3>{{ post.title }}</h3>
        <p>{{ post.body }}</p>
      </li>
    </ul>

    <div class="pager">
      <button @click="prevPage" :disabled="page === 1">Anterior</button>
      <span>Pagina {{ page }} de {{ totalPages }}</span>
      <button @click="nextPage" :disabled="page === totalPages">Siguiente</button>
    </div>
  </main>
</template>

<style scoped>
.wrap { max-width: 780px; margin: 2rem auto; font-family: sans-serif; }
.error { color: #b42318; }
ul { display: grid; gap: 0.8rem; padding: 0; list-style: none; }
li { border: 1px solid #e5e7eb; border-radius: 8px; padding: 0.8rem; }
.pager { display: flex; gap: 1rem; align-items: center; margin-top: 1rem; }
button:disabled { opacity: 0.45; cursor: not-allowed; }
</style>
```

## Codigo completo funcional
El bloque anterior completo en `src/App.vue`.

## Explicacion linea por linea (bloque principal)
1. `posts/loading/error/page/totalPages`: estados clave de UI y datos.
2. `limit = 10`: tamano fijo por pagina.
3. `loadPosts()`:
   - activa `loading`;
   - limpia error previo;
   - hace `fetch`;
   - valida `res.ok`;
   - calcula paginas desde header `x-total-count`;
   - guarda JSON en `posts`;
   - maneja errores en `catch`;
   - desactiva `loading` en `finally`.
4. `watch(page, loadPosts)`: cada cambio de pagina vuelve a pedir datos.
5. `onMounted(loadPosts)`: carga inicial.
6. `prevPage/nextPage`: evitan salir de limites.
7. Template con estados excluyentes:
   - carga;
   - error;
   - lista cuando todo bien.

## Checklist de verificacion
- [ ] Carga inicial muestra posts.
- [ ] “Cargando...” aparece durante request.
- [ ] Botones cambian paginas correctamente.
- [ ] Botones se deshabilitan en extremos.
- [ ] Error visible si la URL falla.

## Retos opcionales
1. Agregar input “Ir a pagina”.
2. Agregar selector de `limit`.
3. Cachear paginas visitadas localmente.

## Errores comunes y solucion
1. No usar `finally` y dejar `loading` trabado.
2. No validar `res.ok`.
3. Olvidar `:key="post.id"`.
