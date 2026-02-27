# Lab 02: Todo List (CRUD) + filtros + localStorage

## Objetivo del lab
Crear un todo app con crear, editar, completar, eliminar, filtrar y persistencia local.

## Requisitos previos
- `ref`, `computed`, `watch`.
- `v-model`, `v-for`, `v-if`.

## Pasos numerados
1. Reemplaza `src/App.vue`.
2. Levanta el servidor con `npm run dev`.
3. Crea, filtra y recarga la pagina para validar persistencia.

## Codigo por secciones
```vue
<!-- File: src/App.vue -->
<script setup>
import { ref, computed, watch } from 'vue'

const STORAGE_KEY = 'lab02-todos-vue'
const newTodo = ref('')
const filter = ref('all')
const todos = ref(loadTodos())

function loadTodos() {
  const raw = localStorage.getItem(STORAGE_KEY)
  return raw ? JSON.parse(raw) : []
}

watch(
  todos,
  (value) => localStorage.setItem(STORAGE_KEY, JSON.stringify(value)),
  { deep: true }
)

const filteredTodos = computed(() => {
  if (filter.value === 'pending') return todos.value.filter(t => !t.done)
  if (filter.value === 'done') return todos.value.filter(t => t.done)
  return todos.value
})

const remaining = computed(() => todos.value.filter(t => !t.done).length)

function addTodo() {
  const text = newTodo.value.trim()
  if (!text) return
  todos.value.push({ id: Date.now(), text, done: false })
  newTodo.value = ''
}

function toggleTodo(id) {
  const todo = todos.value.find(t => t.id === id)
  if (todo) todo.done = !todo.done
}

function editTodo(id) {
  const todo = todos.value.find(t => t.id === id)
  if (!todo) return
  const updated = prompt('Editar tarea:', todo.text)
  if (updated !== null && updated.trim()) todo.text = updated.trim()
}

function removeTodo(id) {
  todos.value = todos.value.filter(t => t.id !== id)
}

function clearCompleted() {
  todos.value = todos.value.filter(t => !t.done)
}
</script>

<template>
  <main class="todo">
    <h1>Lab 02 - Todo List</h1>

    <form class="row" @submit.prevent="addTodo">
      <input v-model="newTodo" placeholder="Nueva tarea..." />
      <button>Agregar</button>
    </form>

    <div class="filters">
      <button @click="filter = 'all'">Todas</button>
      <button @click="filter = 'pending'">Pendientes</button>
      <button @click="filter = 'done'">Completadas</button>
    </div>

    <p>Pendientes: {{ remaining }}</p>

    <ul>
      <li v-for="todo in filteredTodos" :key="todo.id">
        <label>
          <input type="checkbox" :checked="todo.done" @change="toggleTodo(todo.id)" />
          <span :class="{ done: todo.done }">{{ todo.text }}</span>
        </label>
        <div class="actions">
          <button @click="editTodo(todo.id)">Editar</button>
          <button @click="removeTodo(todo.id)">Eliminar</button>
        </div>
      </li>
    </ul>

    <button @click="clearCompleted">Limpiar completadas</button>
  </main>
</template>

<style scoped>
.todo { max-width: 640px; margin: 2rem auto; font-family: sans-serif; }
.row { display: flex; gap: 0.5rem; margin-bottom: 1rem; }
input { padding: 0.6rem; }
.filters { display: flex; gap: 0.5rem; margin-bottom: 0.8rem; }
ul { list-style: none; padding: 0; display: grid; gap: 0.6rem; }
li { display: flex; justify-content: space-between; align-items: center; border: 1px solid #e5e7eb; border-radius: 8px; padding: 0.6rem; }
.done { text-decoration: line-through; color: #6b7280; }
.actions { display: flex; gap: 0.4rem; }
</style>
```

## Codigo completo funcional
El bloque anterior completo en `src/App.vue`.

## Explicacion linea por linea (bloque principal)
1. `STORAGE_KEY`: clave unica para no mezclar datos con otras apps.
2. `newTodo`, `filter`, `todos`: estado principal.
3. `loadTodos()`: hidrata desde `localStorage` al iniciar.
4. `watch(todos, ..., { deep: true })`: guarda cada cambio interno del arreglo.
5. `filteredTodos`: evita logica duplicada en template.
6. `remaining`: contador derivado para UX.
7. `addTodo`: valida texto, crea id unico y limpia input.
8. `toggleTodo/editTodo/removeTodo`: operaciones CRUD.
9. `clearCompleted`: limpieza rapida.
10. Template con `@submit.prevent`: evita recarga.
11. `v-for` + `:key`: render estable por id.
12. `:class="{ done: todo.done }"`: estado visual de completado.

## Checklist de verificacion
- [ ] Puedes agregar tareas.
- [ ] Puedes marcar/desmarcar tareas.
- [ ] Puedes editar y eliminar.
- [ ] Filtros `Todas/Pendientes/Completadas` funcionan.
- [ ] Al recargar, las tareas persisten.

## Retos opcionales
1. Ordenar por fecha de creacion.
2. Agregar prioridad.
3. Evitar `prompt` y usar modal propio.

## Errores comunes y solucion
1. Olvidar `{ deep: true }` en `watch`.
2. Usar indice como `key` en vez de `id`.
3. No usar `.trim()` y aceptar tareas vacias.
