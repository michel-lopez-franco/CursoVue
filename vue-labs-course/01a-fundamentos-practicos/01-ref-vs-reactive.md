# `ref` vs `reactive`

## Para que sirven
- `ref`: guardar un valor reactivo individual (numero, string, boolean, o incluso objeto).
- `reactive`: hacer reactivo un objeto completo.

## Cuando usar cada uno
- Usa `ref` cuando el estado es simple o independiente (`count`, `loading`, `query`).
- Usa `reactive` cuando tienes un formulario u objeto con varios campos relacionados.

## Mini ejemplo
```vue
<!-- File: src/App.vue -->
<script setup>
import { ref, reactive } from 'vue'

const count = ref(0)
const form = reactive({
  name: '',
  email: ''
})

function increment() {
  count.value++
}
</script>

<template>
  <main>
    <h1>ref + reactive</h1>

    <p>Count: {{ count }}</p>
    <button @click="increment">+1</button>

    <hr />

    <input v-model="form.name" placeholder="Nombre" />
    <input v-model="form.email" placeholder="Correo" />
    <p>{{ form.name }} - {{ form.email }}</p>
  </main>
</template>
```

## Explicacion linea por linea
1. `import { ref, reactive }`: traes los dos tipos base de estado.
2. `const count = ref(0)`: valor suelto reactivo.
3. `const form = reactive({ ... })`: objeto reactivo con varias propiedades.
4. `count.value++`: en JS debes usar `.value` con `ref`.
5. `{{ count }}`: en template, Vue desenrolla `.value` automaticamente.
6. `v-model="form.name"`: enlaza directamente propiedad de `reactive`.

## Cuando NO usarlo
- No uses `reactive` para valores sueltos si `ref` basta.
- No mezcles sin razon `ref` y `reactive` para el mismo dato.

## Error comun
- Error: `count++` en `script setup`.
- Solucion: `count.value++`.
