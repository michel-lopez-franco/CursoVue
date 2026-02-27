# Flujo de decision: que usar y cuando

Usa este flujo antes de codificar:

1. El dato se usa solo en este componente?
- Si -> `ref` o `reactive`.
- No -> ve al paso 2.

2. El dato se comparte por pocos niveles (padre/hijo)?
- Si -> `props` + `emits`.
- No -> ve al paso 3.

3. Muchos componentes separados necesitan el mismo dato?
- Si -> Pinia.
- No -> revisa estructura de componentes.

4. Solo necesitas calcular una vista derivada?
- Si -> `computed`.
- Si ademas debes guardar, llamar API o temporizar -> `watch`.

5. La logica se repite en varios componentes?
- Si -> extrae composable `useX`.

6. Necesitas varias pantallas con URL?
- Si -> Vue Router.

## Mini checklist previo a cada lab
- [ ] Separe estado base de estado derivado.
- [ ] Evite duplicar logica en multiples componentes.
- [ ] Defini entradas/salidas de componentes con props/emits.
- [ ] Eligi `computed` o `watch` por motivo correcto.
- [ ] Si hay rutas reales, configure Router.
- [ ] Si hay estado global, use Pinia.
