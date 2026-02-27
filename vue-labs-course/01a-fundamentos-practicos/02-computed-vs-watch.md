# `computed` vs `watch`

## Para que sirven
- `computed`: calcular un valor derivado.
- `watch`: ejecutar un efecto secundario cuando algo cambia.

## Cuando usar cada uno
- Usa `computed` para UI derivada: filtros, totales, labels, clases.
- Usa `watch` para efectos externos: API, `localStorage`, `setTimeout`, logs.

## Mini ejemplo
```vue
<!-- File: src/App.vue -->
<script setup>
import { ref, computed, watch } from 'vue'

const price = ref(100)
const qty = ref(2)

const total = computed(() => price.value * qty.value)

watch(total, (newTotal) => {
  localStorage.setItem('cart-total', String(newTotal))
})
</script>

<template>
  <main>
    <h1>computed + watch</h1>
    <input type="number" v-model.number="price" />
    <input type="number" v-model.number="qty" />
    <p>Total: {{ total }}</p>
  </main>
</template>
```

## Explicacion linea por linea
1. `price` y `qty` son estado editable.
2. `total` se deriva con `computed` y no se guarda duplicado.
3. `watch(total, ...)` escucha cambios del derivado.
4. `localStorage.setItem(...)` es efecto secundario fuera de la UI.
5. `v-model.number` convierte input a numero real.

## Regla mental rapida
- Pregunta: "quiero calcular algo?" -> `computed`.
- Pregunta: "quiero reaccionar y hacer algo externo?" -> `watch`.

## Error comun
- Error: usar `watch` para calcular valores que podrian ser `computed`.
- Riesgo: codigo mas verboso y propenso a inconsistencias.
