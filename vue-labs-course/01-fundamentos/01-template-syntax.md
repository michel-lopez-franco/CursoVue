# Template Syntax esencial

## Interpolacion
```vue
<!-- File: src/App.vue -->
<template>
  <p>{{ mensaje }}</p>
</template>
```
Muestra texto reactivo en pantalla.

## `v-bind` (atajo `:`)
```vue
<!-- File: src/App.vue -->
<template>
  <img :src="avatarUrl" :alt="nombre" />
</template>
```
Conecta atributos HTML a datos JS.

## `v-on` (atajo `@`)
```vue
<!-- File: src/App.vue -->
<template>
  <button @click="sumar">+1</button>
</template>
```
Responde a eventos del usuario.

## `v-model`
```vue
<!-- File: src/App.vue -->
<template>
  <input v-model="nombre" placeholder="Escribe tu nombre" />
  <p>Hola, {{ nombre }}</p>
</template>
```
Sincroniza input y estado.

## Condicionales y listas
```vue
<!-- File: src/App.vue -->
<template>
  <p v-if="cargando">Cargando...</p>
  <p v-else>Listo</p>

  <ul>
    <li v-for="item in items" :key="item.id">{{ item.nombre }}</li>
  </ul>
</template>
```
`key` evita renders incorrectos al actualizar listas.
