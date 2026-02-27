# Resumen rapido: Router, API y Pinia

## Vue Router
- Crea rutas reales (`/`, `/about`, `/items`).
- Usa `<RouterLink>` para navegacion.
- Usa `<RouterView>` para pintar la vista activa.

## API con `fetch`
- Maneja estados:
1. `loading = true` al iniciar.
2. `error = ''` antes de intentar.
3. `try/catch/finally`.

## Pinia
- Store central para estado compartido.
- `state` para datos.
- `getters` para derivados.
- `actions` para mutaciones y logica.

## Composables (`useX`)
- Extraen logica reutilizable.
- Dejan componentes mas limpios.
