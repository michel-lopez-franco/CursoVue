# Lab 07: Pinia (carrito de compras simple)

## Objetivo del lab
Implementar estado global de carrito usando Pinia con `state`, `getters` y `actions`.

## Requisitos previos
- Vue Router no es necesario aqui.
- Entender reactividad y componentes.

## Pasos numerados
1. Instala Pinia.
2. Crea store `cart`.
3. Conecta store desde `App.vue`.
4. Agrega, remueve y limpia carrito.

## Codigo por secciones

```bash
# File: Terminal
npm install pinia
```

```js
// File: src/main.js
import { createApp } from 'vue'
import { createPinia } from 'pinia'
import App from './App.vue'

createApp(App).use(createPinia()).mount('#app')
```

```js
// File: src/stores/cart.js
import { defineStore } from 'pinia'

export const useCartStore = defineStore('cart', {
  state: () => ({
    products: [
      { id: 1, name: 'Laptop', price: 1200 },
      { id: 2, name: 'Mouse', price: 30 },
      { id: 3, name: 'Monitor', price: 260 }
    ],
    cart: []
  }),
  getters: {
    totalItems: (state) => state.cart.reduce((sum, item) => sum + item.qty, 0),
    totalPrice: (state) => state.cart.reduce((sum, item) => sum + item.price * item.qty, 0)
  },
  actions: {
    addToCart(product) {
      const existing = this.cart.find(i => i.id === product.id)
      if (existing) existing.qty++
      else this.cart.push({ ...product, qty: 1 })
    },
    removeFromCart(id) {
      this.cart = this.cart.filter(i => i.id !== id)
    },
    clearCart() {
      this.cart = []
    }
  }
})
```

```vue
<!-- File: src/App.vue -->
<script setup>
import { storeToRefs } from 'pinia'
import { useCartStore } from './stores/cart'

const store = useCartStore()
const { products, cart, totalItems, totalPrice } = storeToRefs(store)

function add(product) {
  store.addToCart(product)
}

function remove(id) {
  store.removeFromCart(id)
}
</script>

<template>
  <main class="wrap">
    <h1>Lab 07 - Pinia Cart</h1>

    <section>
      <h2>Productos</h2>
      <ul>
        <li v-for="p in products" :key="p.id">
          {{ p.name }} - ${{ p.price }}
          <button @click="add(p)">Agregar</button>
        </li>
      </ul>
    </section>

    <section>
      <h2>Carrito ({{ totalItems }} items)</h2>
      <ul>
        <li v-for="item in cart" :key="item.id">
          {{ item.name }} x{{ item.qty }} = ${{ item.qty * item.price }}
          <button @click="remove(item.id)">Quitar</button>
        </li>
      </ul>

      <p>Total: ${{ totalPrice }}</p>
      <button @click="store.clearCart()">Vaciar carrito</button>
    </section>
  </main>
</template>

<style scoped>
.wrap { max-width: 760px; margin: 2rem auto; font-family: sans-serif; display: grid; gap: 1rem; }
ul { list-style: none; padding: 0; display: grid; gap: 0.5rem; }
li { border: 1px solid #e5e7eb; border-radius: 8px; padding: 0.6rem; display: flex; justify-content: space-between; }
</style>
```

## Codigo completo funcional
1. `src/main.js` (arriba).
2. `src/stores/cart.js` (arriba).
3. `src/App.vue` (arriba).

## Explicacion linea por linea (bloque principal `src/stores/cart.js`)
1. `defineStore('cart', ...)`: crea store global con id `cart`.
2. `state`: datos fuente (`products`, `cart`).
3. `getters.totalItems`: suma cantidades del carrito.
4. `getters.totalPrice`: calcula subtotal total.
5. `actions.addToCart`: incrementa qty si existe, crea item si no.
6. `actions.removeFromCart`: elimina por id.
7. `actions.clearCart`: reinicia carrito.
8. En `App.vue`, `storeToRefs` conserva reactividad al desestructurar.

## Checklist de verificacion
- [ ] Agregar producto incrementa carrito.
- [ ] Agregar repetido aumenta `qty`.
- [ ] Quitar funciona por id.
- [ ] Total de items y precio se actualiza.
- [ ] Vaciar carrito limpia todo.

## Retos opcionales
1. Agregar decremento de cantidad.
2. Persistir carrito en `localStorage`.
3. Agregar impuestos y total final.

## Errores comunes y solucion
1. Desestructurar store sin `storeToRefs`.
2. Mutar estado fuera de acciones sin control.
3. Usar ids duplicados en productos.
