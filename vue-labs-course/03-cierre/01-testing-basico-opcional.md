# Testing basico (opcional) con Vitest

## Objetivo
Agregar una prueba minima para logica de negocio.

## Instalacion
```bash
# File: Terminal
npm install -D vitest @vue/test-utils jsdom
```

## Script de test
```json
{
  "scripts": {
    "test": "vitest"
  }
}
```

## Ejemplo simple (funcion pura)
```js
// File: src/utils/math.js
export function sum(a, b) {
  return a + b
}
```

```js
// File: src/utils/math.test.js
import { describe, it, expect } from 'vitest'
import { sum } from './math'

describe('sum', () => {
  it('suma dos numeros', () => {
    expect(sum(2, 3)).toBe(5)
  })
})
```

## Ejecutar
```bash
# File: Terminal
npm run test
```

## Recomendacion practica
1. Empieza testeando utilidades y composables.
2. Luego prueba componentes criticos.
3. Prioriza casos de error y bordes.
