# Composables, Router y Pinia: para que sirven y cuando usarlos

## Composables (`useX`)
### Para que sirven
Extraer logica reutilizable (API, filtros, temporizadores, etc.) fuera del componente.

### Cuando usarlos
Cuando 2 o mas componentes repiten la misma logica.

### Mini ejemplo
```js
// File: src/composables/useCounter.js
import { ref } from 'vue'

export function useCounter() {
  const count = ref(0)
  const inc = () => count.value++
  return { count, inc }
}
```

## Vue Router
### Para que sirve
Construir apps de varias paginas/vistas sin recargar todo el sitio.

### Cuando usarlo
Cuando tu app necesita URLs reales (`/`, `/about`, `/items/2`).

### Mini ejemplo
```js
// File: src/router/index.js
import { createRouter, createWebHistory } from 'vue-router'
import HomeView from '../views/HomeView.vue'

export default createRouter({
  history: createWebHistory(),
  routes: [{ path: '/', component: HomeView }]
})
```

## Pinia
### Para que sirve
Estado global compartido entre vistas/componentes.

### Cuando usarlo
Cuando props/emits ya no escalan y muchos componentes necesitan el mismo estado.

### Mini ejemplo
```js
// File: src/stores/counter.js
import { defineStore } from 'pinia'

export const useCounterStore = defineStore('counter', {
  state: () => ({ count: 0 }),
  actions: {
    inc() {
      this.count++
    }
  }
})
```

## Regla de eleccion rapida
1. Estado local del componente -> `ref`/`reactive`.
2. Logica reutilizable -> composable `useX`.
3. Navegacion por URL -> Router.
4. Estado global compartido -> Pinia.
