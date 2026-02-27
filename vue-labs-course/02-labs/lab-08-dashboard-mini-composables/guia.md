# Lab 08: Dashboard mini (componentes + composables + API mock)

## Objetivo del lab
Construir dashboard modular usando componentes reutilizables y un composable que consume API mock.

## Requisitos previos
- `fetch`, `ref`, `onMounted`.
- Componentes y props.
- Organizacion por carpetas.

## Pasos numerados
1. Crea JSON mock en `public/mock/dashboard.json`.
2. Crea composable `useDashboardData`.
3. Crea componentes `StatCard`, `ActivityList`, `RefreshButton`.
4. Reemplaza `src/App.vue`.
5. Ejecuta y prueba `Refrescar`.

## Codigo por secciones

Archivo `public/mock/dashboard.json`:
```json
{
  "stats": [
    { "id": 1, "title": "Usuarios activos", "value": 1280, "trend": "+4.2%" },
    { "id": 2, "title": "Ventas hoy", "value": 342, "trend": "+1.1%" },
    { "id": 3, "title": "Tickets abiertos", "value": 17, "trend": "-0.8%" }
  ],
  "activities": [
    { "id": 1, "text": "Nueva orden #4812" },
    { "id": 2, "text": "Usuario Laura actualizo perfil" },
    { "id": 3, "text": "Pago confirmado #4809" }
  ]
}
```

```js
// File: src/composables/useDashboardData.js
import { ref } from 'vue'

export function useDashboardData() {
  const stats = ref([])
  const activities = ref([])
  const loading = ref(false)
  const error = ref('')

  async function refresh() {
    loading.value = true
    error.value = ''
    try {
      const res = await fetch('/mock/dashboard.json')
      if (!res.ok) throw new Error(`HTTP ${res.status}`)
      const data = await res.json()
      stats.value = data.stats || []
      activities.value = data.activities || []
    } catch (err) {
      error.value = err.message || 'Error al cargar dashboard'
    } finally {
      loading.value = false
    }
  }

  return { stats, activities, loading, error, refresh }
}
```

```vue
<!-- File: src/components/StatCard.vue -->
<script setup>
defineProps({
  title: { type: String, required: true },
  value: { type: [String, Number], required: true },
  trend: { type: String, default: '' }
})
</script>

<template>
  <article class="card">
    <h3>{{ title }}</h3>
    <p class="value">{{ value }}</p>
    <small>{{ trend }}</small>
  </article>
</template>

<style scoped>
.card { border: 1px solid #e5e7eb; border-radius: 10px; padding: 1rem; background: #fff; }
.value { font-size: 1.4rem; font-weight: 700; margin: 0.2rem 0; }
</style>
```

```vue
<!-- File: src/components/ActivityList.vue -->
<script setup>
defineProps({
  activities: { type: Array, default: () => [] }
})
</script>

<template>
  <section class="panel">
    <h2>Actividad reciente</h2>
    <ul>
      <li v-for="a in activities" :key="a.id">{{ a.text }}</li>
    </ul>
  </section>
</template>

<style scoped>
.panel { border: 1px solid #e5e7eb; border-radius: 10px; padding: 1rem; }
ul { margin: 0; padding-left: 1rem; }
</style>
```

```vue
<!-- File: src/components/RefreshButton.vue -->
<script setup>
defineProps({ loading: { type: Boolean, default: false } })
const emit = defineEmits(['refresh'])
</script>

<template>
  <button @click="emit('refresh')" :disabled="loading">
    {{ loading ? 'Actualizando...' : 'Refrescar' }}
  </button>
</template>
```

```vue
<!-- File: src/App.vue -->
<script setup>
import { onMounted } from 'vue'
import StatCard from './components/StatCard.vue'
import ActivityList from './components/ActivityList.vue'
import RefreshButton from './components/RefreshButton.vue'
import { useDashboardData } from './composables/useDashboardData'

const { stats, activities, loading, error, refresh } = useDashboardData()

onMounted(refresh)
</script>

<template>
  <main class="dashboard">
    <header class="top">
      <h1>Lab 08 - Dashboard Mini</h1>
      <RefreshButton :loading="loading" @refresh="refresh" />
    </header>

    <p v-if="error" class="error">Error: {{ error }}</p>

    <section class="grid">
      <StatCard
        v-for="stat in stats"
        :key="stat.id"
        :title="stat.title"
        :value="stat.value"
        :trend="stat.trend"
      />
    </section>

    <ActivityList :activities="activities" />
  </main>
</template>

<style scoped>
.dashboard { max-width: 900px; margin: 2rem auto; font-family: sans-serif; display: grid; gap: 1rem; }
.top { display: flex; justify-content: space-between; align-items: center; }
.grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(180px, 1fr)); gap: 0.8rem; }
.error { color: #b42318; }
</style>
```

## Codigo completo funcional
1. `public/mock/dashboard.json` (arriba).
2. `src/composables/useDashboardData.js` (arriba).
3. `src/components/StatCard.vue` (arriba).
4. `src/components/ActivityList.vue` (arriba).
5. `src/components/RefreshButton.vue` (arriba).
6. `src/App.vue` (arriba).

## Explicacion linea por linea (bloque principal `src/composables/useDashboardData.js`)
1. `import { ref }`: usa estado reactivo dentro del composable.
2. `export function useDashboardData()`: patron reusable `useX`.
3. `stats/activities/loading/error`: estado central del dashboard.
4. `refresh()`:
   - activa `loading`;
   - limpia error;
   - consulta mock JSON;
   - valida respuesta HTTP;
   - parsea y asigna datos;
   - captura fallos;
   - apaga loading.
5. `return {...}`: expone API del composable al componente.
6. En `App.vue`, `onMounted(refresh)` dispara carga inicial.

## Checklist de verificacion
- [ ] Al entrar, cargan tarjetas y actividad.
- [ ] Boton cambia a “Actualizando...” durante fetch.
- [ ] Al fallar el mock, se ve mensaje de error.
- [ ] Componentes reciben props correctamente.
- [ ] `App.vue` queda limpio con logica extraida a composable.

## Retos opcionales
1. Agregar rango de fechas.
2. Dividir stats en secciones.
3. Agregar estado de “ultima actualizacion”.

## Errores comunes y solucion
1. Guardar JSON mock en `src/` en vez de `public/`.
2. No retornar `refresh` desde composable.
3. Llamar `refresh` sin `onMounted`.
