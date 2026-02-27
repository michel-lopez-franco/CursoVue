# Lab 04: Buscador con debounce (`watch`) + lista

## Objetivo del lab
Construir un buscador reactivo que no filtre en cada tecla inmediata, usando debounce con `watch`.

## Requisitos previos
- `ref`, `computed`, `watch`, `onUnmounted`.
- `v-model`, `v-for`.

## Pasos numerados
1. Reemplaza `src/App.vue`.
2. Escribe texto rapidamente y confirma retraso de 400ms.
3. Revisa resultados y contador.

## Codigo por secciones
```vue
<!-- File: src/App.vue -->
<script setup>
import { ref, computed, watch, onUnmounted } from 'vue'

const items = ref([
  'Vue Router', 'Pinia Store', 'Composable Pattern', 'Computed Basics', 'Watch Debounce',
  'Template Syntax', 'Slots and Props', 'Fetch API', 'Local Storage', 'Form Validation'
])

const query = ref('')
const debouncedQuery = ref('')
let timerId = null

watch(query, (value) => {
  clearTimeout(timerId)
  timerId = setTimeout(() => {
    debouncedQuery.value = value.trim().toLowerCase()
  }, 400)
})

onUnmounted(() => clearTimeout(timerId))

const filtered = computed(() => {
  if (!debouncedQuery.value) return items.value
  return items.value.filter(item =>
    item.toLowerCase().includes(debouncedQuery.value)
  )
})
</script>

<template>
  <main class="wrap">
    <h1>Lab 04 - Search + Debounce</h1>
    <input v-model="query" placeholder="Buscar tema..." />
    <p>Resultados: {{ filtered.length }}</p>

    <ul>
      <li v-for="item in filtered" :key="item">{{ item }}</li>
    </ul>

    <p v-if="filtered.length === 0">Sin resultados</p>
  </main>
</template>

<style scoped>
.wrap { max-width: 600px; margin: 2rem auto; font-family: sans-serif; }
input { width: 100%; padding: 0.7rem; margin-bottom: 0.8rem; border: 1px solid #d1d5db; border-radius: 8px; }
ul { padding-left: 1rem; }
</style>
```

## Codigo completo funcional
El bloque anterior completo en `src/App.vue`.

## Explicacion linea por linea (bloque principal)
1. `items`: dataset base de busqueda.
2. `query`: valor en tiempo real del input.
3. `debouncedQuery`: valor aplicado tras espera.
4. `timerId`: referencia para cancelar timeout anterior.
5. `watch(query, ...)`: escucha escritura del usuario.
6. `clearTimeout(timerId)`: evita ejecutar filtros obsoletos.
7. `setTimeout(..., 400)`: aplica debounce de 400ms.
8. `onUnmounted`: limpieza de timeout para evitar fugas.
9. `filtered`: lista derivada segun query final.
10. Template:
   - `v-model` conecta input;
   - `v-for` renderiza resultados;
   - `v-if` muestra estado vacio.

## Checklist de verificacion
- [ ] Al teclear rapido, el filtro no dispara inmediato.
- [ ] Tras ~400ms, la lista se actualiza.
- [ ] Si no hay texto, se muestran todos.
- [ ] Si no hay coincidencias, aparece “Sin resultados”.

## Retos opcionales
1. Resaltar texto coincidente.
2. Permitir buscar por multiples palabras.
3. Agregar boton “Limpiar busqueda”.

## Errores comunes y solucion
1. No limpiar timeout antes de crear otro.
2. Filtrar contra `query` en lugar de `debouncedQuery`.
3. Olvidar limpieza en `onUnmounted`.
