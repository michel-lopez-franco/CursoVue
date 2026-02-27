# Lab 01: Contador + estilos + computed

## Objetivo del lab
Construir un contador visual con estado reactivo, clases dinamicas y valores derivados con `computed`.

## Requisitos previos
- Proyecto Vite + Vue creado.
- Entender `ref`, `computed`, `v-on`, `v-bind`.

## Pasos numerados
1. Reemplaza `src/App.vue`.
2. Ejecuta `npm run dev`.
3. Valida comportamiento con botones.

## Codigo por secciones

```vue
<!-- File: src/App.vue -->
<script setup>
import { ref, computed } from 'vue'

const count = ref(0)

const doubled = computed(() => count.value * 2)

const statusClass = computed(() => {
  if (count.value < 0) return 'negative'
  if (count.value === 0) return 'neutral'
  return 'positive'
})

function increment() {
  count.value++
}

function decrement() {
  count.value--
}

function reset() {
  count.value = 0
}
</script>

<template>
  <main class="wrapper">
    <h1>Lab 01 - Counter</h1>
    <p class="count" :class="statusClass">Count: {{ count }}</p>
    <p>Doble: {{ doubled }}</p>

    <div class="actions">
      <button @click="decrement">-1</button>
      <button @click="reset">Reset</button>
      <button @click="increment">+1</button>
    </div>
  </main>
</template>

<style scoped>
.wrapper { max-width: 520px; margin: 2rem auto; text-align: center; font-family: sans-serif; }
.count { font-size: 2rem; font-weight: 700; }
.positive { color: #1d7a34; }
.neutral { color: #1f2937; }
.negative { color: #b42318; }
.actions { display: flex; gap: 0.75rem; justify-content: center; margin-top: 1rem; }
button { border: 1px solid #d1d5db; border-radius: 8px; padding: 0.6rem 1rem; cursor: pointer; background: #fff; }
</style>
```

## Codigo completo funcional
El archivo completo funcional es exactamente el bloque anterior en `src/App.vue`.

## Explicacion linea por linea (bloque principal)
1. `import { ref, computed } from 'vue'`: trae APIs reactivas necesarias.
2. `const count = ref(0)`: estado base del contador.
3. `const doubled = computed(...)`: evita recalcular manualmente el doble.
4. `const statusClass = computed(...)`: deriva la clase CSS segun el valor.
5. `increment/decrement/reset`: encapsulan cambios de estado para eventos.
6. `:class="statusClass"`: conecta estado derivado con estilos.
7. `@click="..."`: asocia botones a acciones concretas.
8. Estilos `.positive/.neutral/.negative`: feedback visual inmediato.

## Checklist de verificacion
- [ ] `+1` incrementa.
- [ ] `-1` decrementa.
- [ ] `Reset` vuelve a 0.
- [ ] El color cambia segun positivo/0/negativo.
- [ ] El doble siempre coincide con `count * 2`.

## Retos opcionales
1. Deshabilitar `-1` cuando el contador sea menor que -10.
2. Agregar historial de cambios.
3. Animar el numero al actualizar.

## Errores comunes y solucion
1. Usar `count++` en vez de `count.value++`.
2. Poner logica derivada en variable normal en vez de `computed`.
3. Olvidar `:class` y usar `class="statusClass"` (no reactivo).
