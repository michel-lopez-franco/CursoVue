# Directivas esenciales (`v-bind`, `v-on`, `v-model`, `v-if`, `v-for`)

## Para que sirven
- `v-bind` (`:`): pasar datos a atributos/props.
- `v-on` (`@`): escuchar eventos.
- `v-model`: sincronizar input <-> estado.
- `v-if`/`v-else`: render condicional.
- `v-for`: render de listas.

## Mini ejemplo
```vue
<!-- File: src/App.vue -->
<script setup>
import { ref } from 'vue'

const query = ref('')
const showList = ref(true)
const tools = ref([
  { id: 1, name: 'Vue' },
  { id: 2, name: 'Router' },
  { id: 3, name: 'Pinia' }
])

function toggleList() {
  showList.value = !showList.value
}
</script>

<template>
  <main>
    <h1 :title="'Busqueda: ' + query">Directivas</h1>

    <input v-model="query" placeholder="Filtra por texto" />
    <button @click="toggleList">Mostrar/Ocultar</button>

    <ul v-if="showList">
      <li
        v-for="tool in tools"
        :key="tool.id"
        v-show="tool.name.toLowerCase().includes(query.toLowerCase())"
      >
        {{ tool.name }}
      </li>
    </ul>
    <p v-else>Lista oculta</p>
  </main>
</template>
```

## Explicacion linea por linea
1. `:title="..."`: bind dinamico del atributo title.
2. `v-model="query"`: input sincronizado con estado.
3. `@click="toggleList"`: evento click.
4. `v-if="showList"`: monta/desmonta el bloque de lista.
5. `v-for="tool in tools"`: recorre arreglo.
6. `:key="tool.id"`: identidad estable de cada item.
7. `v-show="..."`: oculta visualmente sin desmontar.

## Cuando usar `v-if` vs `v-show`
- `v-if`: cuando la seccion aparece poco o es pesada.
- `v-show`: cuando alterna muy seguido y quieres mejor fluidez.

## Error comun
- Error: usar indice como `key`.
- Solucion: usa un id estable del dato.
