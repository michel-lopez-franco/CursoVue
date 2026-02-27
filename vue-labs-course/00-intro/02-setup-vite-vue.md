# Setup base con Vite + Vue 3

## Requisitos
- Node.js LTS (18+ recomendado).
- npm.

## Crear proyecto
```bash
# File: Terminal
npm create vite@latest mi-primer-vue -- --template vue
cd mi-primer-vue
npm install
npm run dev
```

## Estructura minima inicial
```txt
mi-primer-vue/
  index.html
  package.json
  src/
    main.js
    App.vue
```

## Punto de entrada
```js
// File: src/main.js
import { createApp } from 'vue'
import App from './App.vue'
import './style.css'

createApp(App).mount('#app')
```

## Componente raiz
```vue
<!-- File: src/App.vue -->
<script setup>
const titulo = 'Vue listo con Vite'
</script>

<template>
  <main>
    <h1>{{ titulo }}</h1>
  </main>
</template>
```

## Run rapido
```bash
# File: Terminal
npm run dev
```
Abre la URL local y confirma que ves el titulo.
