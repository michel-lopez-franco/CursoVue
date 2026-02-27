# Componentes: `props`, `emits`, `slots`

## Para que sirven
- `props`: entrada de datos del padre al hijo.
- `emits`: salida de eventos del hijo al padre.
- `slots`: permitir contenido flexible dentro del hijo.

## Cuando usarlos
- `props` cuando un hijo necesita datos para renderizar.
- `emits` cuando el hijo necesita notificar acciones.
- `slots` cuando quieres layout reusable con contenido variable.

## Mini ejemplo
```vue
<!-- File: src/components/BaseCard.vue -->
<template>
  <section class="card">
    <slot />
  </section>
</template>
```

```vue
<!-- File: src/components/CounterPanel.vue -->
<script setup>
const props = defineProps({
  count: { type: Number, required: true }
})

const emit = defineEmits(['increment'])
</script>

<template>
  <BaseCard>
    <h2>Count: {{ props.count }}</h2>
    <button @click="emit('increment')">+1</button>
  </BaseCard>
</template>
```

```vue
<!-- File: src/App.vue -->
<script setup>
import { ref } from 'vue'
import BaseCard from './components/BaseCard.vue'
import CounterPanel from './components/CounterPanel.vue'

const count = ref(0)
</script>

<template>
  <CounterPanel :count="count" @increment="count++" />
</template>
```

## Explicacion linea por linea
1. `BaseCard` solo define estructura; el contenido entra por `slot`.
2. `defineProps` declara contrato de entrada del hijo.
3. `defineEmits` declara contrato de salida.
4. `:count="count"` manda dato del padre.
5. `@increment="count++"` recibe evento y actualiza estado en el padre.

## Error comun
- Error: modificar una prop dentro del hijo.
- Solucion: emitir evento y dejar que el padre cambie el estado.
