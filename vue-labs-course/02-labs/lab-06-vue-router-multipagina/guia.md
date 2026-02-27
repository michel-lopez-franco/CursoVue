# Lab 06: Vue Router (Home, About, Items)

## Objetivo del lab
Convertir app de una sola vista en app multipagina con rutas reales.

## Requisitos previos
- Setup Vite + Vue.
- Componentes basicos.

## Pasos numerados
1. Instala router.
2. Crea archivos de rutas y vistas.
3. Reemplaza `App.vue` y `main.js`.
4. Verifica navegacion sin recarga completa.

## Codigo por secciones

```bash
# File: Terminal
npm install vue-router
```

```js
// File: src/main.js
import { createApp } from 'vue'
import App from './App.vue'
import router from './router'

createApp(App).use(router).mount('#app')
```

```js
// File: src/router/index.js
import { createRouter, createWebHistory } from 'vue-router'
import HomeView from '../views/HomeView.vue'
import AboutView from '../views/AboutView.vue'
import ItemsView from '../views/ItemsView.vue'

const routes = [
  { path: '/', name: 'home', component: HomeView },
  { path: '/about', name: 'about', component: AboutView },
  { path: '/items/:id?', name: 'items', component: ItemsView, props: true }
]

export default createRouter({
  history: createWebHistory(),
  routes
})
```

```vue
<!-- File: src/App.vue -->
<template>
  <main class="layout">
    <nav>
      <RouterLink to="/">Home</RouterLink>
      <RouterLink to="/about">About</RouterLink>
      <RouterLink to="/items">Items</RouterLink>
    </nav>
    <RouterView />
  </main>
</template>

<style scoped>
.layout { max-width: 900px; margin: 2rem auto; font-family: sans-serif; }
nav { display: flex; gap: 1rem; margin-bottom: 1rem; }
.router-link-active { font-weight: 700; }
</style>
```

```vue
<!-- File: src/views/HomeView.vue -->
<template>
  <section>
    <h1>Home</h1>
    <p>Bienvenido al Lab 06.</p>
  </section>
</template>
```

```vue
<!-- File: src/views/AboutView.vue -->
<template>
  <section>
    <h1>About</h1>
    <p>Esta app demuestra navegacion con Vue Router.</p>
  </section>
</template>
```

```vue
<!-- File: src/views/ItemsView.vue -->
<script setup>
import { computed } from 'vue'
import { useRoute } from 'vue-router'

const route = useRoute()
const items = [
  { id: '1', name: 'Notebook' },
  { id: '2', name: 'Mouse' },
  { id: '3', name: 'Keyboard' }
]

const selected = computed(() =>
  items.find(i => i.id === route.params.id)
)
</script>

<template>
  <section>
    <h1>Items</h1>
    <ul>
      <li v-for="item in items" :key="item.id">
        <RouterLink :to="`/items/${item.id}`">{{ item.name }}</RouterLink>
      </li>
    </ul>

    <p v-if="selected">Seleccionado: {{ selected.name }}</p>
    <p v-else>Selecciona un item.</p>
  </section>
</template>
```

## Codigo completo funcional
1. `src/main.js` (arriba).
2. `src/router/index.js` (arriba).
3. `src/App.vue` (arriba).
4. `src/views/HomeView.vue` (arriba).
5. `src/views/AboutView.vue` (arriba).
6. `src/views/ItemsView.vue` (arriba).

## Explicacion linea por linea (bloque principal `src/router/index.js`)
1. `createRouter/createWebHistory`: motor de rutas.
2. Import de vistas: cada ruta apunta a un componente.
3. `routes`: define path + nombre + componente.
4. `/items/:id?`: parametro opcional para detalle simple.
5. `createWebHistory()`: URLs limpias sin hash.
6. Export default del router para inyectarlo en app.

## Checklist de verificacion
- [ ] Navegas entre Home/About/Items sin recarga.
- [ ] Link activo se marca.
- [ ] En Items ves lista.
- [ ] Al abrir `/items/2`, se muestra seleccionado.

## Retos opcionales
1. Agregar ruta 404.
2. Cargar vistas en lazy (`() => import(...)`).
3. Agregar nested routes.

## Errores comunes y solucion
1. Olvidar `.use(router)` en `main.js`.
2. Crear archivo router en ruta incorrecta.
3. Usar `<a href>` en vez de `<RouterLink>`.
