# Reactividad: `ref`, `reactive`, `computed`, `watch`

## `ref`
```js
// File: src/App.vue (script setup)
import { ref } from 'vue'
const count = ref(0)
```
Para primitivos y valores sueltos.

## `reactive`
```js
// File: src/App.vue (script setup)
import { reactive } from 'vue'
const user = reactive({ name: '', age: 0 })
```
Para objetos con varias propiedades.

## `computed`
```js
// File: src/App.vue (script setup)
import { computed } from 'vue'
const doubled = computed(() => count.value * 2)
```
Deriva estado sin duplicar datos.

## `watch`
```js
// File: src/App.vue (script setup)
import { watch } from 'vue'
watch(count, (newVal, oldVal) => {
  console.log('Cambio', oldVal, '->', newVal)
})
```
Reacciona a cambios para efectos secundarios (API, `localStorage`, debounce).

## Regla practica
1. Si el dato se edita directamente: `ref`/`reactive`.
2. Si se calcula desde otros: `computed`.
3. Si dispara efecto externo: `watch`.
