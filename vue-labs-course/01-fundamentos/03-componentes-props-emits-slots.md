# Componentes: props, emits, slots

## Props (padre -> hijo)
```vue
<!-- File: src/components/UserCard.vue -->
<script setup>
defineProps({
  name: { type: String, required: true }
})
</script>

<template>
  <article>{{ name }}</article>
</template>
```

## Emits (hijo -> padre)
```vue
<!-- File: src/components/CounterBtn.vue -->
<script setup>
const emit = defineEmits(['increment'])
</script>

<template>
  <button @click="emit('increment')">Incrementar</button>
</template>
```

## Slots
```vue
<!-- File: src/components/BaseCard.vue -->
<template>
  <section class="card">
    <slot />
  </section>
</template>
```
Permiten reutilizar estructura con contenido flexible.

## Patron recomendado
1. `props` para entrada.
2. `emits` para salida.
3. `slots` para composicion visual.
