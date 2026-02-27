# Lab 03: Formulario (validacion) + componentes reutilizables

## Objetivo del lab
Construir un formulario con validacion simple reutilizando componentes base (`BaseInput`, `BaseButton`).

## Requisitos previos
- `props`, `emits`, `slots`.
- `reactive`, `ref`, `v-model`.

## Pasos numerados
1. Crea `src/components/BaseInput.vue`.
2. Crea `src/components/BaseButton.vue`.
3. Reemplaza `src/App.vue`.
4. Ejecuta y prueba casos validos e invalidos.

## Codigo por secciones

```vue
<!-- File: src/components/BaseInput.vue -->
<script setup>
defineProps({
  label: { type: String, required: true },
  modelValue: { type: [String, Number], default: '' },
  type: { type: String, default: 'text' },
  placeholder: { type: String, default: '' },
  error: { type: String, default: '' }
})
const emit = defineEmits(['update:modelValue'])
</script>

<template>
  <div class="field">
    <label>{{ label }}</label>
    <input
      :type="type"
      :value="modelValue"
      :placeholder="placeholder"
      @input="emit('update:modelValue', $event.target.value)"
    />
    <small v-if="error" class="error">{{ error }}</small>
  </div>
</template>

<style scoped>
.field { display: grid; gap: 0.3rem; }
.error { color: #b42318; }
</style>
```

```vue
<!-- File: src/components/BaseButton.vue -->
<template>
  <button class="btn">
    <slot>Enviar</slot>
  </button>
</template>

<style scoped>
.btn { border: 0; background: #111827; color: #fff; padding: 0.7rem 1rem; border-radius: 8px; cursor: pointer; }
</style>
```

```vue
<!-- File: src/App.vue -->
<script setup>
import { reactive, ref } from 'vue'
import BaseInput from './components/BaseInput.vue'
import BaseButton from './components/BaseButton.vue'

const form = reactive({
  name: '',
  email: '',
  password: '',
  role: 'student',
  terms: false
})

const errors = reactive({
  name: '',
  email: '',
  password: '',
  terms: ''
})

const submitted = ref(false)

function validate() {
  errors.name = form.name.trim() ? '' : 'El nombre es obligatorio'
  errors.email = /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(form.email) ? '' : 'Correo invalido'
  errors.password = form.password.length >= 6 ? '' : 'Minimo 6 caracteres'
  errors.terms = form.terms ? '' : 'Debes aceptar terminos'
  return !errors.name && !errors.email && !errors.password && !errors.terms
}

function submitForm() {
  submitted.value = false
  if (!validate()) return
  submitted.value = true
}
</script>

<template>
  <main class="wrap">
    <h1>Lab 03 - Formulario</h1>

    <form @submit.prevent="submitForm" class="form">
      <BaseInput label="Nombre" v-model="form.name" placeholder="Ana" :error="errors.name" />
      <BaseInput label="Correo" type="email" v-model="form.email" placeholder="ana@mail.com" :error="errors.email" />
      <BaseInput label="Contrasena" type="password" v-model="form.password" :error="errors.password" />

      <label>Rol</label>
      <select v-model="form.role">
        <option value="student">Student</option>
        <option value="teacher">Teacher</option>
      </select>

      <label>
        <input type="checkbox" v-model="form.terms" />
        Acepto terminos
      </label>
      <small v-if="errors.terms" class="error">{{ errors.terms }}</small>

      <BaseButton>Registrar</BaseButton>
    </form>

    <pre v-if="submitted">{{ form }}</pre>
  </main>
</template>

<style scoped>
.wrap { max-width: 560px; margin: 2rem auto; font-family: sans-serif; }
.form { display: grid; gap: 0.7rem; }
.error { color: #b42318; }
select, input { padding: 0.55rem; border: 1px solid #d1d5db; border-radius: 8px; }
</style>
```

## Codigo completo funcional
1. `src/components/BaseInput.vue` (arriba).
2. `src/components/BaseButton.vue` (arriba).
3. `src/App.vue` (arriba).

## Explicacion linea por linea (bloque principal `src/App.vue`)
1. Importas `reactive/ref` para estado de formulario y bandera de envio.
2. Importas componentes reutilizables para evitar duplicar markup.
3. `form`: estado editable del usuario.
4. `errors`: estado paralelo de validaciones por campo.
5. `submitted`: controla mensaje/preview final.
6. `validate()`:
   - limpia/reescribe cada error segun regla;
   - usa regex simple para email;
   - retorna `true` solo si no hay errores.
7. `submitForm()`:
   - reinicia `submitted`;
   - valida;
   - marca exito solo si todo pasa.
8. En template:
   - `v-model` sincroniza inputs;
   - `:error` inyecta feedback en cada `BaseInput`;
   - checkbox y select cubren tipos comunes;
   - `@submit.prevent` evita recarga de pagina.

## Checklist de verificacion
- [ ] Campos vacios muestran error.
- [ ] Email invalido muestra error.
- [ ] Password corta falla.
- [ ] Si todo es valido, aparece `<pre>` con datos.
- [ ] `BaseInput` funciona con `v-model`.

## Retos opcionales
1. Mostrar errores al salir del campo (`blur`).
2. Agregar confirmacion de contrasena.
3. Limpiar formulario tras envio exitoso.

## Errores comunes y solucion
1. No emitir `update:modelValue` en componente hijo.
2. Validar en template en vez de funcion central.
3. Mezclar tipos string/boolean en checkbox.
