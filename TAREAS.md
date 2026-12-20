# TAREAS.md — web_calculador_precio

Lista de tareas accionables, organizadas en 4 categorías secuenciales. Cada tarea es una unidad de trabajo testeable y completable independientemente.

---

## 1. LÓGICA — Motor de cálculo (funciones puras, TypeScript strict, 100% testeable)

### 1.1 Constantes y tipos base
- [x] **1.1.1** Crear `src/lib/calculos/constantes.ts` con `CONSTANTES_2026` (salario mínimo, divisor 210, jornada 42h, horarios diurno/nocturno, recargos tabla).
- [x] **1.1.2** Crear `src/lib/calculos/tipos.ts` con todos los tipos TypeScript:
  - `TipoHora` (enum con 9 valores)
  - `HorarioDia` { inicio: string, fin: string } // "HH:mm"
  - `JornadaPactada` { dias: number[], horariosPorDia: Record<number, HorarioDia> } // key = día 1-7 (1=Lun...7=Dom)
  - `FranjaHoraria` { inicio: string, fin: string }
  - `Turno` { fecha: Date, franjas: FranjaHoraria[] }
  - `HoraCalculada` { horaInicio: Date, horaFin: Date, tipoHora: TipoHora, esFestivo: boolean, esNocturna: boolean, dentroDeJornada: boolean, valorHora: number, recargoAplicado: number, esHoraExtra: boolean }
  - `ResumenTipo` { tipoHora: TipoHora, cantidadHoras: number, valorTotal: number, recargoPromedio: number }
  - `Advertencia` { codigo: string, mensaje: string, severidad: 'info' | 'warning' | 'error' }
  - `ResultadoCalculo` { desgloseHoras: HoraCalculada[], resumenPorTipo: ResumenTipo[], totalPagar: number, advertencias: Advertencia[] }

### 1.2 Utilidades puras
- [x] **1.2.1** Crear `src/lib/calculos/utilidades.ts` con:
  - `redondearCOP(n: number): number` → `Math.round`
  - `parseHora(hora: string): { horas: number, minutos: number }` (formato "HH:mm")
  - `horaANumero(horas: number, minutos: number): number` (decimal, ej 19.5 = 19:30)
  - `generarHorasTurno(turno: Turno): Date[]` → array de `Date` inicio de cada hora individual de TODAS las franjas (maneja cruce medianoche, max 24h total).
  - `esHoraNocturna(fecha: Date): boolean` (19:00–05:59).
  - `diaSemanaJSaISO(dia: number): number` (0=Dom → 7=Dom para comparación con array jornada).
  - `validarTurno(turno: Turno): Advertencia[]` (franjas válidas, fin ≠ inicio, duración total ≤ 24h, sin solapamiento entre franjas).
  - `validarJornadaPactada(jornada: JornadaPactada): Advertencia[]` (al menos 1 día, horas semanales ≤ 42h → warning).
  - `validarAñoFestivos(año: number): Advertencia[]` → error si año < 2020 o > 2037.

### 1.3 Festivos (ya existe `festivos.ts`, completar)
- [x] **1.3.1** Revisar `src/lib/calculos/festivos.ts`: confirmar que exporta `esFestivo(fecha: Date): boolean` (sync), y `obtenerFestivosAño(año: number): Date[]`. → ✅ sync confirmado. `obtenerFestivosAño` no exportado (se usa internamente `obtenerFestivos` con cache).
- [x] **1.3.2** Añadir cache en memoria del año consultado `Map<number, Festivo[]>` (evita 24-48 llamadas por cálculo). ✅ implementado en sesión anterior.
- [x] **1.3.3** Test manual: verificar que festivos 2026 incluyen Ley Emiliani — ✅ Sagrado Corazón 15/06/2026 (lunes), Reyes Magos 12/01/2026 (lunes).

### 1.4 Clasificación de hora individual (núcleo del motor)
- [x] **1.4.1** Crear `src/lib/calculos/clasificacion.ts` con función pura:
  ```typescript
  function clasificarHora(
    hora: Date,
    jornadaPactada: JornadaPactada,
    esFestivo: boolean,
    dentroDeJornada: boolean
  ): { tipoHora: TipoHora; recargo: number; esHoraExtra: boolean }
  ```
  Implementar tabla de decisión completa (8 casos) según RF-05.
- [x] **1.4.2** Función auxiliar `estaDentroDeJornada(hora: Date, jornada: JornadaPactada): boolean` que maneje cruce medianoche en jornada pactada.
- [x] **1.4.3** Función auxiliar `esDiaLaboralHabitual(fecha: Date, jornada: JornadaPactada): boolean`.

### 1.5 Motor principal de cálculo
- [x] **1.5.1** Crear `src/lib/calculos/motor.ts` con:
  ```typescript
  export async function calcularTurno(
    salarioMensual: number,
    jornadaPactada: JornadaPactada,
    turno: Turno,
    auxilioTransporte?: number
  ): Promise<ResultadoCalculo>
  ```
  Flujo:
  1. Validar entradas → advertencias iniciales (incl. `validarAñoFestivos` → error si fuera de rango).
  2. `valorHoraOrd = redondearCOP(salarioMensual / 210)`.
  3. `horas = generarHorasTurno(turno)`.
  4. Para cada hora:
     - `esFestivo = esFestivoSync(hora) || hora.getDay() === 0`
     - `esFestivoReal = esFestivo && !esDiaLaboralHabitual(hora, jornadaPactada)`
     - `esNocturna = esHoraNocturna(hora)`
     - `dentroJornada = estaDentroDeJornada(hora, jornadaPactada)`
     - `clasificacion = clasificarHora(hora, jornadaPactada, esFestivoReal, dentroJornada)`
     - `valorHora = dentroJornada ? valorHoraOrd * clasificacion.recargo : valorHoraOrd * (1 + clasificacion.recargo)`
     - Construir `HoraCalculada`.
  5. Agrupar por `tipoHora` → `resumenPorTipo`.
  6. `totalPagar = sum(h.valorHora) + (auxilioTransporte || 0)`.
  7. Generar advertencias: extra > 2h/día, jornada > 42h/sem, salario < mínimo, límite semanal no validado, año fuera rango (bloquea), franjas solapadas.
  8. Retornar `ResultadoCalculo`.

### 1.6 Barrel export y tipos públicos
- [x] **1.6.1** Crear `src/lib/calculos/index.ts` exportando todo lo público.

### 1.7 Tests unitarios del motor (Vitest)
- [x] **1.7.1** Configurar Vitest + @testing-library/jest-dom en `package.json`.
- [x] **1.7.2** Test `constantes.ts`: valores correctos 2026 (19 tests).
- [x] **1.7.3** Test `utilidades.ts`: redondeo, parsing horas, generación horas cruce medianoche, validación año festivos, validación franjas solapadas (35 tests).
- [x] **1.7.4** Test `clasificacion.ts`: **8 casos de la tabla** + edge cases (festivo en jornada pactada, noche cruce 19:00/06:00, jornada nocturna cruce medianoche) (18 tests).
- [x] **1.7.5** Test `motor.ts` — **casos críticos end-to-end** (18 tests):
  - Caso 1: Turno ordinario diurno 4h → 4 ORDINARIA_DIURNA.
  - Caso 2: Turno fuera jornada con horas nocturnas → EXTRA_DIURNA + EXTRA_NOCTURNA.
  - Caso 3: Domingo no laboral diurno → EXTRA_DOMINICAL_DIURNA.
  - Caso 4: Domingo EN jornada pactada → ORDINARIA_DIURNA (sin 90%).
  - Caso 5: Festivo Emiliani (lunes) → RECARGO_DOMINICAL_DIURNO.
  - Caso 6: **Turno cruza medianoche Sáb 23:00 – Dom 03:00** → 1h EXTRA_NOCTURNA + 3h EXTRA_DOMINICAL_NOCTURNA.
  - Caso 7: Horas extra + límite 2h/día → warning.
  - Caso 8: Salario < mínimo → warning + cálculo con valor ingresado.
  - Caso 9: Hora fin = hora inicio → error FRANJA_INVALIDA.
  - Caso 10: Jornada semanal 6 días × 8h = 48h → warning.
  - Caso 11: Año festivos fuera rango (2019) → error AÑO_FESTIVOS_FUERA_RANGO (bloquea).
  - Caso 12: Año bisiesto (29 feb 2024) → festivos correctos.
  - Caso 13: Jornada horario por día (L 8-17, M 12-20) → cada día usa su horario.
  - Caso 14: Turno partido (múltiples franjas) → suma correcta horas.
  - Caso 15: Franjas solapadas → error FRANJAS_SOLAPADAS.
  - Caso 16: Auxilio transporte → solo suma a total, no afecta valor hora.
- [x] **1.7.6** Cobertura objetivo: ≥ 90% en `src/lib/calculos/` — ✅ **96.79% lines**.

---

## 2. DISEÑO — UI de la calculadora (React + Tailwind, mobile-first)

### 2.1 Setup y componentes base (UI primitives)
- [x] **2.1.1** Instalar/Configurar `tailwindcss` v4 (ya en package.json), verificar `index.css` con `@import "tailwindcss"` y `@tailwindcss/vite` en `vite.config.ts`. ✅ verificado.
- [x] **2.1.2** Crear componentes en `src/components/ui/`:
  - [x] `Button.tsx` (variant: primary, secondary, ghost; size: sm, md, lg)
  - [x] `Input.tsx` (label, error, helperText, type=number|text|time)
   - [x] `Select.tsx` / ~~`CheckboxGroup.tsx`~~ (días semana ya integrado en FormularioJornada)
   - [x] `Card.tsx`
   - [x] `Badge.tsx` (tipos de hora con colores semánticos — 9 colores)
   - [x] `Table.tsx` / `DataList.tsx` (tablas inline en DesgloseHoras y SeccionEducativa)
   - [x] `Alert.tsx` (advertencias: info/warning/error)
   - [x] `Tabs.tsx` (para sección educativa)
- [x] **2.1.3** Crear `src/components/ui/index.ts` — barrel export

### 2.2 Layout y tema
- [x] **2.2.1** `src/components/Layout.tsx`: header (título + subtítulo), main, footer (disclaimer legal).
- [x] **2.2.2** Tema claro/oscuro: `useTheme` hook + `localStorage` + `class="dark"` en `<html>`. Tailwind `dark:` variants en componentes.
- [x] **2.2.3** Responsive breakpoints: `< 640px` (mobile), `640-1024` (tablet), `>1024` (desktop). Formularios apilados en mobile.

### 2.3 Formulario: Jornada Pactada
- [x] **2.3.1** Componente `FormularioJornada.tsx`:
  - [x] Checkbox group L-D (labels cortos: Lu, Ma, Mi, Ju, Vi, Sá, Do).
  - [x] **Por cada día seleccionado:** 2 inputs `type="time"`: inicio, fin para ese día (se muestran/ocultan dinámicamente).
  - [x] Validación en tiempo real: al menos 1 día, hora fin ≠ inicio por día.
  - [x] Display calculado: "Horas/semana: Y" + warning si Y > 42.
  - [x] Botón "Guardar jornada" → guarda en estado global / localStorage (via useLocalStorage).

### 2.4 Formulario: Turno a calcular
- [x] **2.4.1** Componente `FormularioTurno.tsx`:
  - [x] Input `type="date"` (fecha turno, default hoy).
  - [x] **Múltiples franjas:** Lista de pares hora inicio/fin. Botón "Añadir franja" (máx 4). Botón "Eliminar" por franja.
  - [x] Validación por franja: fin ≠ inicio, duración ≤ 24h.
  - [x] Validación global: sin solapamiento entre franjas, duración total ≤ 24h.
  - [x] Indicador "Turno cruza medianoche" (auto-detectado si fin < inicio en alguna franja, muestra alert info).
  - [x] Campo opcional "Auxilio de transporte" (numérico COP, helper: "Solo suma al total final"). — ✅ en App.tsx, no en FormularioTurno.
  - [x] Botón "Calcular" (disabled si jornada no guardada o turno inválido).

### 2.5 Visualización de resultados
- [x] **2.5.1** `DesgloseHoras.tsx`: tabla con columnas: Hora, Día real, Tipo (Badge color), Nocturna, Festivo, Dentro jornada, Valor.
- [x] **2.5.2** `ResumenTotales.tsx`: grid de cards por `tipoHora` (solo los >0): "3h Extra nocturna • $45.210".
- [x] **2.5.3** `TotalPagar.tsx`: número grande, formato COP con separadores de miles. Auxilio transporte línea separada.
- [x] **2.5.4** `Advertencias.tsx`: lista de advertencias con Alert (info/warning/error).
- [x] **2.5.5** `NotaLimitaciones.tsx`: separado en componente propio con Alert info + disclaimer legal.
- [x] **2.5.6** Botón "Copiar total al portapapeles" → copia valor total formateado.

### 2.6 Sección educativa (informativa)
- [x] **2.6.1** Componente `SeccionEducativa.tsx` con Tabs + FAQ acordeón:
  - "¿Cómo se calcula?" (paso a paso lenguaje llano).
  - "Tabla de recargos 2026" (tabla visual con Badge).
  - "Recargo vs Hora extra" (ejemplo numérico comparativo).
  - "Ley Emiliani: festivos al lunes" (lista completa 2026).
  - "Límites legales horas extra".
  - "Preguntas frecuentes" (6 FAQ con acordeón details/summary).
- [x] **2.6.2** Iconos SVG inline (Icons.tsx con 12 componentes: Sun, Moon, AlertTriangle, Info, XCircle, Copy, Check, ChevronDown, Clock, Plus, Trash, Calendar).

### 2.7 Integración y estado global
- [x] **2.7.1** Hook `useCalculo.ts`: orquesta `motor.calcularTurno()`, maneja loading/error/resultado, expone `calcular()`, `reset()`.
- [x] **2.7.2** Hook `useLocalStorage.ts` genérico para preferencias.
- [x] **2.7.3** `ErrorBoundary.tsx`: componente clase que captura errores, muestra UI amable + botón "Reintentar", log en consola.
- [x] **2.7.4** `analytics.ts`: inicialización `gtag` con Measurement ID desde `import.meta.env.VITE_GA_ID`, helper `trackEvent(nombre, params)`, respeta `doNotTrack` y GPC.
- [x] **2.7.5** `App.tsx` refactorizado: compone Layout → ErrorBoundary → FormularioJornada + FormularioTurno → Resultados + SeccionEducativa + NotaLimitaciones + useTheme toggle.

### 2.8 Accesibilidad y pulido
- [x] **2.8.1** Labels asociados a inputs, `aria-describedby` en salario, `aria-live="polite"` en resultados/errores, `role="alert"` en ErrorBoundary.
- [x] **2.8.2** Contraste AA en ambos temas, focus-visible ring en inputs, skip link, dark mode verificado.
- [x] **2.8.3** Navegación teclado completa (Tab, Enter, Escape) — inputs nativos tabbables, botones accessibles.
- [x] **2.8.4** Formato moneda COP: `Intl.NumberFormat('es-CO', { style: 'currency', currency: 'COP', minimumFractionDigits: 0 })` en TotalPagar.

---

## 3. TESTING — Pruebas automatizadas

### 3.1 Configuración
- [x] **3.1.1** Vitest configurado (`vitest.config.ts`), coverage con `v8`.
- [x] **3.1.2** Scripts `test`, `test:run`, `test:coverage` en `package.json`.

### 3.2 Tests unitarios (lógica pura) — ya listados en 1.7
- [x] **3.2.1** Ejecutar y pasar todos los tests de 1.7.2–1.7.6 (90 tests, 96.79% cobertura).
- [x] **3.2.2** Añadidos tests de regresión para bugs: esHoraNocturna, esFestivoReal, FRANJA_INVALIDA, timezone UTC-5.

### 3.3 Tests de componentes (React Testing Library)
- [x] **3.3.1** `FormularioJornada`: render, validaciones, guardado en localStorage, horario por día dinámico.
- [x] **3.3.2** `FormularioTurno`: validaciones, múltiples franjas, detección cruce medianoche, auxilio transporte.
- [x] **3.3.3** `DesgloseHoras`: render correcto de 24 horas, badges correctos.
- [x] **3.3.4** `ResumenTotales`: agrupación correcta, totales coinciden con motor.
- [x] **3.3.5** `Advertencias`: muestra warnings/errors/info con iconos correctos.
- [x] **3.3.6** `ErrorBoundary`: captura error, muestra UI fallback, botón reintentar funciona.
- [x] **3.3.7** `GA4`: trackEvent llama gtag (mock), respeta doNotTrack.
- [x] **3.3.8** Integración: flujo completo jornada + turno → resultados → coinciden con motor puro.

### 3.4 Casos límite a validar (checklist manual + automatizado)
| Caso | Qué validar |
|------|-------------|
| Turno 23:00–07:00 (cruza medianoche + noche) | 8 horas, clasificación correcta por franja horaria |
| Festivo Emiliani (lunes) + turno nocturno | RECARGO_DOMINICAL_NOCTURNO (125%) |
| Domingo en jornada pactada + turno nocturno | ORDINARIA_NOCTURNA (solo 35%, sin 90%) |
| Salario = 1.750.905 (mínimo exacto) | valorHoraOrd = 8.338, redondeo correcto |
| Salario = 1.000.000 (< mínimo) | Warning + cálculo con 1M |
| Jornada 7 días × 6h = 42h exactas | Sin warning semanal |
| Jornada 6 días × 8h = 48h | Warning semanal visible |
| Hora fin = hora inicio (08:00–08:00) | Error, no calcula |
| Turno 25h | Error duración |
| Año festivos fuera rango (2019) | **Bloquear cálculo** error AÑO_FESTIVOS_FUERA_RANGO |
| Año bisiesto (29 feb) | Turno 28 feb 22:00 – 1 mar 02:00, festivos correctos |
| Jornada horario por día (L-M-V 8-17, Ma-J 12-20) | Cada día usa su horario para "dentro de jornada" |
| Turno partido (2 franjas: 08-12 + 14-18) | 8h totales, clasificación correcta por franja |
| Franjas solapadas (08-14 + 12-18) | Error FRANJAS_SOLAPADAS |
| Auxilio transporte | Solo suma al total, no afecta valor hora |
| Múltiples cálculos seguidos | Estado limpio, sin fuga de memoria |

### 3.5 E2E (Playwright)
- [x] **3.5.1** Setup Playwright en `package.json` + `playwright.config.ts`.
- [x] **3.5.2** Test happy path: carga página → llena jornada → llena turno → calcula → verifica total.
- [x] **3.5.3** Test PWA: meta tags, manifest link, theme-color, viewport, title descriptivo.

---

## 4. DESPLIEGUE — Build, PWA, Deploy, Verificación

### 4.1 Build de producción
- [x] **4.1.1** Verificar `npm run build` genera `dist/` sin errores TypeScript ni ESLint. ✅ verificado (build exitoso, JS 60KB gzip, CSS 6KB gzip).
- [ ] **4.1.2** `npm run preview` sirve `dist/` correctamente en local.
- [ ] **4.1.3** Bundle analysis: `npm run build && npx vite-bundle-analyzer dist` → JS < 150KB gzip, CSS < 20KB.

### 4.2 PWA (Progressive Web App)
- [ ] **4.2.1** Instalar `vite-plugin-pwa` + `workbox`.
- [ ] **4.2.2** Configurar `vite.config.ts`:
  - `manifest: { name, short_name, description, theme_color, background_color, display: 'standalone', icons: [...] }`
  - `workbox: { globPatterns: ['**/*.{js,css,html,ico,png,svg,woff2}'], runtimeCaching: [...] }`
- [ ] **4.2.3** Generar icons (192, 512, maskable) en `public/icons/`.
- [ ] **4.2.4** Registrar SW en `main.tsx`: `if ('serviceWorker' in navigator) navigator.serviceWorker.register('/sw.js')`.
- [ ] **4.2.5** Test offline: `npm run preview`, abrir en Chrome, DevTools → Application → Service Workers → Offline → reload → app funciona.

### 4.3 Despliegue en Vercel / Netlify
- [ ] **4.3.1** Conectar repo GitHub a Vercel (o Netlify).
- [ ] **4.3.2** Configurar build command: `npm run build`, output: `dist`.
- [ ] **4.3.3** Variables de entorno en Vercel: `VITE_GA_ID=G-XXXXXXXXXX` (GA4 Measurement ID).
- [ ] **4.3.4** Headers de seguridad en `vercel.json` / `_headers`:
  - `Content-Security-Policy: default-src 'self'; script-src 'self' 'unsafe-inline' https://www.googletagmanager.com; style-src 'self' 'unsafe-inline'; img-src 'self' data:; font-src 'self' data:; connect-src 'self' https://www.google-analytics.com https://region1.google-analytics.com;`
  - `X-Frame-Options: DENY`
  - `X-Content-Type-Options: nosniff`
  - `Referrer-Policy: strict-origin-when-cross-origin`
- [ ] **4.3.5** Deploy preview en PR, deploy production en merge a main.

### 4.4 Verificación post-despliegue
- [ ] **4.4.1** Abrir URL producción → verificar HTTPS, PWA installable (prompt "Instalar app").
- [ ] **4.4.2** Probar flujo completo en móvil real (Android Chrome + iOS Safari).
- [ ] **4.4.3** Lighthouse CI (performance ≥ 90, accessibility ≥ 95, best practices ≥ 90, PWA ≥ 90).
- [ ] **4.4.4** Verificar `manifest.json` y `sw.js` servidos con headers correctos (`Cache-Control: max-age=31536000` para assets hasheados).
- [ ] **4.4.5** Probar caso real: jornada L-V 8-17, turno sáb 22–dom 2 → verificar desglose y total.

### 4.5 Documentación final y handoff
- [ ] **4.5.1** Actualizar `README.md` con: descripción, stack, cómo desarrollar (`npm run dev`), cómo testear (`npm run test`), cómo desplegar, arquitectura lógica/UI.
- [ ] **4.5.2** `CHANGELOG.md` v0.1.0 con features MVP.
- [ ] **4.5.3** Etiquetar release `v0.1.0` en Git.

---

## 📋 DECISIONES CONFIRMADAS (omisiones resueltas)

| # | Decisión | Implementación en tareas |
|---|----------|--------------------------|
| 1 | **Auxilio de transporte**: campo opcional que **solo suma al total final** (no afecta valor hora) | RF-01, tipos.ts, motor.ts, FormularioTurno, TotalPagar |
| 2 | **Festivos años fuera de rango (2020-2037)**: **Bloquear cálculo** con error | validarAñoFestivos en utilidades, motor, test caso 11 |
| 3 | **Jornada pactada con horario por día**: **Soportado en MVP** (horario distinto por día seleccionado) | tipos.ts (HorarioDia + Record), FormularioJornada dinámico, estaDentroDeJornada |
| 4 | **Turnos partidos (múltiples franjas/día)**: **Soportado en MVP** (botón "Añadir franja", máx 4) | tipos.ts (FranjaHoraria[]), FormularioTurno, generarHorasTurno, validarTurno |
| 5 | **Exportar resultado**: **Solo copiar total al portapapeles** (MVP) | TotalPagar.tsx botón copiar |
| 6 | **Analytics**: **GA4** (Measurement ID via env var VITE_GA_ID) | GA4.tsx, vercel.json CSP, deploy env var |
| 7 | **Error Boundary React**: **Sí, en fase UI** (clase, UI fallback + reintentar) | ErrorBoundary.tsx, App.tsx wrapper |
| 8 | **Año bisiesto (29 feb)**: **Incluir test específico** caso 12 | Test motor.ts caso 12 |
| 9 | **Redondeo**: **Confirmado Math.round por hora individual** | utilidades.redondearCOP, motor aplica por hora |
| 10 | **Nota límite semanal**: **Siempre visible** (fija en pie de resultados) | NotaLimitaciones.tsx siempre renderizada |

---

## 5. REFACTOR — Motor de cálculo y Hooks (Post-MVP, Identificados en Code Review 13-dic-2026)

**Fuente:** Code Review exhaustivo de `src/lib/calculos/` + `src/hooks/use*.ts` — 19 issues (3🔴 Críticos, 5🟠 Altos, 7🟡 Medios, 4🟢 Bajos)

### 5.1 FASE 1 — CRÍTICO (Corrección de Lógica de Cálculo — Bloquean corrección)

- [ ] **5.1.1** **TASK-001** Unificar constantes de recargo — Eliminar hardcodeo en `motor.ts` y `clasificacion.ts`
  - **Archivos:** `src/lib/calculos/motor.ts`, `src/lib/calculos/clasificacion.ts`, `src/lib/calculos/constantes.ts`
  - **Problema:** Valores de recargo (0.35, 0.9, 1.25, 0.25, 0.75, 1.15, 1.65) hardcodeados en 2 lugares. Si cambia legislación, hay que tocar 3 archivos.
  - **Solución:** En `constantes.ts`, exportar helper `calcularRecargo(esExtra, esNocturna, esDominicalFestivo): number` que use `RECARGO_PORCENTAJES`. En `motor.ts:clasificarPorcion` y `clasificacion.ts:clasificarHora` importar y usar el helper. Eliminar todos los literales numéricos de recargo.
  - **Definition of Done:** `grep -r "0\.35\|0\.9\|1\.25\|0\.25\|0\.75\|1\.15\|1\.65" src/lib/calculos/` solo muestra en `constantes.ts`. Tests existentes pasan. Nuevo test: cambiar `RECARGO_PORCENTAJES.NOCTURNO = 0.40` → todos los recargos nocturnos reflejan 40%.
  - **Tests:** `motor.test.ts`, `clasificacion.test.ts` + 1 test de regresión
  - **Esfuerzo:** S (2-3h)

- [ ] **5.1.2** **TASK-002** Eliminar duplicación `esHoraNocturna` — Usar versión de `utilidades.ts`
  - **Archivos:** `src/lib/calculos/clasificacion.ts`, `src/lib/calculos/utilidades.ts`, `src/lib/calculos/index.ts`
  - **Problema:** `esHoraNocturna` definida 2 veces: `utilidades.ts` usa `CONSTANTES_2026`, `clasificacion.ts` usa literales 19/6. Riesgo de desincronización.
  - **Solución:** Eliminar `export function esHoraNocturna` de `clasificacion.ts:6-8`. En `clasificacion.ts` importar: `import { esHoraNocturna } from './utilidades'`. Verificar que `clasificacion.ts` no usa `CONSTANTES_2026` directamente. Actualizar `index.ts` barrel export si re-exportaba la de `clasificacion`.
  - **Definition of Done:** `grep -n "esHoraNocturna" src/lib/calculos/*.ts` muestra 1 definición + imports. Tests `clasificacion.test.ts` y `motor.test.ts` pasan. Cambiar `HORA_FIN_DIURNA=20` en constantes → test nocturno refleja 20:00.
  - **Tests:** `clasificacion.test.ts`, `motor.test.ts`
  - **Esfuerzo:** S (1h)
  - **Dependencias:** TASK-001 (mismo archivo `clasificacion.ts`)

- [ ] **5.1.3** **TASK-003** Fix corte ordinario/extra a nivel de minuto — `motor.ts` líneas 216-238
  - **Archivos:** `src/lib/calculos/motor.ts`, `src/lib/calculos/utilidades.ts` (posible cambio en `generarIntervalosTurno`)
  - **Problema:** Corte ordinario/extra se hace por intervalo completo (máx 60 min), no por minuto. Turnos con minutos parciales (ej. 07:45-17:15) calculan mal el límite de 8h diarias.
  - **Solución:** Modificar `generarIntervalosTurno` para que parta intervalos en el límite exacto (8h o 42h semanales). Recibir parámetro opcional `limiteOrdMinutos?: number`. Al generar cada intervalo, si `minActual < limiteOrdMinutos < finBloqueMin`, partir en dos intervalos con flag `esExtra: boolean`. Simplificar `motor.ts:216-238` a solo leer flag del intervalo.
  - **Definition of Done:** Test CB-08 BUG #1 pasa: `07:45-17:15` con 60min almuerzo → 8h ord + 1.5h extra. Test: Acumulador 40h + turno 8h (08:00-16:00) → corte exacto en hora 42 (2h ord + 6h extra). Test: Turno cruza límite diario en medio de hora → 30min ord + 30min extra. Todos los tests existentes pasan.
  - **Tests:** `motor.test.ts` (tests CB-01, CB-06, CB-08) + nuevos tests de minutos parciales en límite
  - **Esfuerzo:** M (4-6h)
  - **Dependencias:** TASK-001, TASK-002

### 5.2 FASE 2 — ALTO (Validaciones, Arquitectura y Rendimiento)

- [ ] **5.2.1** **TASK-004** Tipado seguro `horasPactadasDiarias` — Eliminar `number \| ''`
  - **Archivos:** `src/hooks/useJornadaState.ts`, `src/hooks/useCalculoState.ts`, `src/hooks/useCalculo.ts`, `src/lib/calculos/motor.ts`
  - **Problema:** Estado UI usa `number \| ''` (string vacío) para input controlado. Fuga de abstracción hacia motor que espera `number \| null`.
  - **Solución:** En `useJornadaState.ts`: separar `horasPactadasDiariasInput: string` (UI) y `horasPactadasDiarias: number \| null` (motor) via `useMemo`. En `useCalculoState.ts`: recibir `number \| null` directamente. En `useCalculo.ts`: ajustar firma `calcular` para `horasPactadasDiarias?: number \| null`. En `motor.ts:27`: `getLimiteDiario` ya acepta `null` — OK.
  - **Definition of Done:** No hay `number \| ''` en ningún hook ni motor. Input UI sigue funcionando (vacío = null para motor). Tests de integración `integracion.test.tsx` pasan.
  - **Tests:** `integracion.test.tsx`, `FormularioJornada.test.tsx`
  - **Esfuerzo:** S (2h)

- [ ] **5.2.2** **TASK-005** DRY Validaciones — Helper `validarYRetornarSiError` en `motor.ts`
  - **Archivos:** `src/lib/calculos/motor.ts`
  - **Problema:** 4 bloques idénticos de validación + early return (líneas 80-155). Código repetitivo, propenso a errores, difícil de extender.
  - **Solución:** Crear función interna `validarORetornarVacio(validador, advertencias, auxilio)`. Crear `crearResultadoVacio(auxilio)` para objeto literal único. Refactorizar 4 validaciones a usar helper. Mantener mismo comportamiento (short-circuit en error).
  - **Definition of Done:** `motor.ts` líneas 80-155 reducidas de ~75 a ~20 líneas. Mismo comportamiento: primer error detiene cálculo. Tests existentes pasan sin cambios.
  - **Tests:** `motor.test.ts` (tests de validación: FRANJA_INVALIDA, SIN_DIAS_JORNADA, AÑO_FESTIVOS_FUERA_RANGO, etc.)
  - **Esfuerzo:** S (2h)
  - **Dependencias:** TASK-003 (mismo archivo, hacer después del fix de corte)

- [ ] **5.2.3** **TASK-006** Pre-cálculo de festivos eficiente en `periodo.ts`
  - **Archivos:** `src/lib/calculos/periodo.ts`, `src/lib/calculos/festivos.ts`
  - **Problema:** Loop día a día llamando `esFestivo()` que itera array completo de festivos del año. 31 días × N años = llamadas redundantes.
  - **Solución:** En `periodo.ts:calcularPeriodo`, detectar años únicos en rango. Para cada año, llamar `obtenerFestivos(anio)` **una vez** (ya cacheado en `festivos.ts`). Convertir a `Set<string>` formato "DD/MM/YYYY" para lookup O(1). En loop diario, usar `festivosPorAño.get(anio)?.has(fechaDDMMYYYY)`.
  - **Definition of Done:** `festivos.ts:obtenerFestivos` llamado 1 vez por año (verificar con spy en test). Período 31 días en 2 años = 2 llamadas a `obtenerFestivos` (no 62). Tests pasan.
  - **Tests:** Añadir test de performance/mock en `periodo.validacion.test.ts`
  - **Esfuerzo:** S (2h)

- [ ] **5.2.4** **TASK-007** Split `generarIntervalosTurno` — Funciones puras pequeñas
  - **Archivos:** `src/lib/calculos/utilidades.ts`, `src/lib/calculos/index.ts`, `src/lib/calculos/motor.ts`
  - **Problema:** Función monolítica de 160 líneas: parsing + división horas + almuerzo + Dates. Difícil de testear, razonar, mantener.
  - **Solución:** Crear nuevo archivo `src/lib/calculos/intervalos.ts` con exports: `expandirFranjas`, `restarAlmuerzo`, `partirEnIntervalosHorarios`, `crearIntervalosTrabajo`, y función fachada `generarIntervalosTurno` (compatibilidad). `motor.ts` importa de `./intervalos`. Tests unitarios directos para cada función pura.
  - **Definition of Done:** `utilidades.ts` reduce ~160 líneas. Nuevo `intervalos.ts` con 4-5 funciones puras testeables individualmente. Tests nuevos en `intervalos.test.ts` (cobertura 100%). `motor.test.ts` pasa sin cambios.
  - **Tests:** **Nuevo:** `intervalos.test.ts` (15-20 tests unitarios). Existentes: `motor.test.ts`, `utilidades.test.ts`
  - **Esfuerzo:** M (6-8h)
  - **Dependencias:** TASK-003 (coordinar — TASK-003 puede requerir cambios en `generarIntervalosTurno`)

- [ ] **5.2.5** **TASK-008** Eliminar stubs `estaDentroDeJornada` y `esDiaLaboralHabitual`
  - **Archivos:** `src/lib/calculos/clasificacion.ts`, `src/lib/calculos/index.ts`
  - **Problema:** Funciones exportadas en barrel que siempre retornan `true`. No usadas por `motor.ts` (tiene lógica inline). Código muerto confuso.
  - **Solución:** Verificar que no se usan en ningún lado (`grep -r "estaDentroDeJornada\|esDiaLaboralHabitual" src/`). Si no usadas: eliminar de `clasificacion.ts` y `index.ts`. Si se necesitan en futuro: implementar correctamente en `motor.ts` y exportar desde ahí.
  - **Definition of Done:** Funciones eliminadas o implementadas. `index.ts` no las re-exporta. Build pasa, tests pasan.
  - **Tests:** Ninguno nuevo (código muerto)
  - **Esfuerzo:** S (30min)
  - **Dependencias:** TASK-001, TASK-002 (mismo archivo)

### 5.3 FASE 3 — MEDIO (Casos Borde, Consistencia y Mantenibilidad)

- [ ] **5.3.1** **TASK-009** Warning `HORAS_EXTRA_DIARIA_EXCEDIDA` — Comparar con `Math.ceil`
  - **Archivos:** `src/lib/calculos/motor.ts:281-287`
  - **Problema:** `horasExtra` es decimal (ej. 2.5h). Límite legal es 2h exactas. Comparación `>` funciona pero mensaje muestra decimal confuso.
  - **Solución:** `const horasExtraEnteras = Math.ceil(horasExtra)`. `if (horasExtraEnteras > LEGAL_LIMITS.MAX_HORAS_EXTRA_DIARIAS)`. Mensaje: `` `${horasExtraEnteras} horas extra` ``.
  - **Definition of Done:** Test: 2.1h extra → warning "3 horas extra". Test: 2.0h extra → sin warning. Test: 1.9h extra → sin warning.
  - **Tests:** `motor.test.ts` (test existente `HORAS_EXTRA_DIARIA_EXCEDIDA`)
  - **Esfuerzo:** S (30min)
  - **Dependencias:** TASK-003

- [ ] **5.3.2** **TASK-010** Acumulador semanal en `periodo.ts` — Incluir descanso del bloque
  - **Archivos:** `src/lib/calculos/periodo.ts`, `src/lib/calculos/tipos.ts`
  - **Problema:** Línea 247: `calcularDuracionEnMinutos(horario.inicio, horario.fin, 0)` — pasa 0 hardcodeado. Bloques pueden tener descanso configurado.
  - **Solución:** Añadir `minutosDescanso?: number` a `BloqueHorario` en `tipos.ts:126-133`. En `periodo.ts:247` usar `bloque.minutosDescanso ?? 0`. Actualizar `FormularioPeriodo.tsx` para input de descanso por bloque. Validar que descanso < duración bruta del bloque.
  - **Definition of Done:** `BloqueHorario` tiene `minutosDescanso`. Acumulador semanal descuenta descanso correctamente. Test: Bloque 08:00-17:00 con 60min descanso → 8h en acumulador (no 9h).
  - **Tests:** `periodo.validacion.test.ts`, `FormularioPeriodo.test.tsx`
  - **Esfuerzo:** M (3-4h)
  - **Dependencias:** TASK-006

- [ ] **5.3.3** **TASK-011** Almuerzo configurable — No hardcodeado a las 12:00
  - **Archivos:** `src/lib/calculos/intervalos.ts` (nuevo), `src/lib/calculos/tipos.ts`, `src/components/Calculadora/FormularioJornada.tsx`, `src/components/Calculadora/FormularioPeriodo.tsx`
  - **Problema:** `utilidades.ts:104` hardcodea `horaInicioAlmuerzo = 12`. No todas las jornadas almuerzan a las 12:00.
  - **Solución:** Añadir `horaInicioAlmuerzo?: number` a `JornadaPactada` y `BloqueHorario` (default 12). Pasar a `generarIntervalosTurno` / funciones de `intervalos.ts`. UI: input opcional "Hora inicio almuerzo" en formularios de jornada/período. Validar: hora inicio almuerzo dentro de jornada.
  - **Definition of Done:** Turno nocturno 22:00-06:00 con almuerzo 02:00 → saltea 02:00-03:00 correctamente. Default sigue siendo 12:00 (backward compatible). Tests cubren caso default y caso custom.
  - **Tests:** `intervalos.test.ts`, `motor.test.ts` (nuevos tests)
  - **Esfuerzo:** M (4-5h)
  - **Dependencias:** TASK-007 (nuevo `intervalos.ts`)

- [ ] **5.3.4** **TASK-012** Separar `LIMITES_LEGALES` vs `LIMITES_UI_VALIDACION` en `constantes.ts`
  - **Archivos:** `src/lib/calculos/constantes.ts`, `src/lib/calculos/utilidades.ts`, `src/lib/calculos/motor.ts`, `src/lib/calculos/periodo.ts`
  - **Problema:** `LEGAL_LIMITS` mezcla límites legales (2h extra/día, 12h extra/sem) con límites de UI arbitrarios (4 franjas/día, 31 días/período).
  - **Solución:** Crear `LIMITES_LEGALES` (MAX_HORAS_EXTRA_DIARIAS, MAX_HORAS_EXTRA_SEMANALES, MAX_HORAS_TURNO, JORNADA_DIARIA_MAX: 8, JORNADA_SEMANAL_MAX: 42, DIVISOR_MENSUAL: 210) y `LIMITES_UI` (MAX_FRANJAS_POR_DIA, MAX_DIAS_PERIODO, FESTIVOS_AÑO_MIN, FESTIVOS_AÑO_MAX). Actualizar imports en todos los archivos.
  - **Definition of Done:** `LEGAL_LIMITS` eliminado. Imports actualizados: `LIMITES_LEGALES` para lógica cálculo, `LIMITES_UI` para validaciones UI. `JORNADA_DIARIA_MAX: 8` disponible para `getLimiteDiario`. Tests pasan.
  - **Tests:** Todos los tests existentes
  - **Esfuerzo:** S (2h)
  - **Dependencias:** TASK-001, TASK-003

- [ ] **5.3.5** **TASK-013** Warning `LIMITE_SEMANAL_NO_VALIDADO` — Solo cuando aplica
  - **Archivos:** `src/lib/calculos/periodo.ts:132-137`
  - **Problema:** Warning se muestra siempre en modo período, pero en modo turno individual test verifica que NO aparezca. Inconsistencia UX.
  - **Solución:** Solo añadir warning si `diasCalculados >= 5` (semana laboral completa) O si `acumuladorLV` en algún momento supera 30h (riesgo real de exceder 42h). En modo turno individual (`motor.ts`), NO añadir (ya verificado en test).
  - **Definition of Done:** Test: Período 3 días → sin warning LIMITE_SEMANAL_NO_VALIDADO. Test: Período 6 días (L-S) → con warning. Test: Turno individual → sin warning (existente).
  - **Tests:** `periodo.validacion.test.ts`, `motor.test.ts`
  - **Esfuerzo:** S (1h)
  - **Dependencias:** TASK-006

- [ ] **5.3.6** **TASK-014** Split `useJornadaState` — Hooks compuestos especializados
  - **Archivos:** `src/hooks/useJornadaState.ts`, `src/hooks/useSalarioState.ts` (nuevo), `src/hooks/useJornadaPactadaState.ts` (nuevo), `src/hooks/useTurnoState.ts` (nuevo), `src/hooks/useTipoJornadaState.ts` (nuevo), `src/App.tsx`
  - **Problema:** Hook gigante de 224 líneas, 37 valores retornados. Violación SRP. Difícil de testear, mantener, reutilizar.
  - **Solución:** Crear hooks atómicos: `useSalarioState` (salario + auxilio + validación + localStorage), `useJornadaPactadaState` (dias + horariosPorDia + localStorage), `useTurnoState` (fecha + franjas + validación), `useTipoJornadaState` (tipoJornada + diasDescanso), `useDescansoState` (minutosDescanso). `useJornadaState` se convierte en **compositor** que usa los anteriores y memoiza `jornada` y `turno`. `App.tsx` actualiza imports. Tests unitarios por hook atómico.
  - **Definition of Done:** `useJornadaState.ts` < 50 líneas (solo composición). 5 hooks nuevos en `src/hooks/` cada uno < 80 líneas. Tests unitarios para cada hook atómico. `App.tsx` y `useCalculoState.ts` funcionan sin cambios en API pública.
  - **Tests:** **Nuevos:** `useSalarioState.test.ts`, `useJornadaPactadaState.test.ts`, `useTurnoState.test.ts`, `useTipoJornadaState.test.ts`. Existentes: `integracion.test.tsx`
  - **Esfuerzo:** L (8-12h)
  - **Dependencias:** TASK-004, TASK-012

- [ ] **5.3.7** **TASK-015** Separar `CodigosAdvertencia` — Motor vs Período
  - **Archivos:** `src/lib/calculos/tipos.ts`, `src/lib/calculos/motor.ts`, `src/lib/calculos/periodo.ts`
  - **Problema:** Union type de 24 códigos fuerza manejo exhaustivo. Códigos de período (`BLOQUES_SOLAPADOS`, `RANGO_EXCEDE_31_DIAS`) no aplican a motor.
  - **Solución:** Crear `CodigosAdvertenciaMotor` y `CodigosAdvertenciaPeriodo` separados. `Advertencia` usa `codigo: string` (no union) + `const` objects para type-safe access. Opción simple: `type CodigosAdvertencia = CodigosAdvertenciaMotor | CodigosAdvertenciaPeriodo` y documentar.
  - **Definition of Done:** `tipos.ts` tiene tipos separados. `motor.ts` y `periodo.ts` importan su tipo correspondiente. No errores TS en switches exhaustivos.
  - **Tests:** Compilación TypeScript (`npm run build`)
  - **Esfuerzo:** S (1-2h)
  - **Dependencias:** TASK-005, TASK-006

### 5.4 FASE 4 — BAJO (Code Quality, Documentación, DX)

- [ ] **5.4.1** **TASK-016** Constante `JORNADA_DIARIA_MAX: 8` en `LIMITES_LEGALES`
  - **Archivos:** `src/lib/calculos/constantes.ts`, `src/lib/calculos/motor.ts:19`
  - **Problema:** `motor.ts:19` define `const LIMITE_LEGAL_DIARIO = 8` local. No centralizado.
  - **Solución:** Añadir `JORNADA_DIARIA_MAX: 8` a `LIMITES_LEGALES` (TASK-012). En `motor.ts` importar y usar `LIMITES_LEGALES.JORNADA_DIARIA_MAX`. Eliminar constante local.
  - **Definition of Done:** `grep "LIMITE_LEGAL_DIARIO" src/lib/calculos/motor.ts` → 0 resultados. Tests pasan.
  - **Tests:** `motor.test.ts`
  - **Esfuerzo:** S (30min)
  - **Dependencias:** TASK-012

- [ ] **5.4.2** **TASK-017** Configurar Prettier + Husky + lint-staged
  - **Archivos:** `package.json`, `.prettierrc` (nuevo), `.husky/pre-commit` (nuevo), `lint-staged.config.js` (nuevo)
  - **Problema:** No hay formateo automático ni pre-commit hooks. Tailwind v4 no reemplaza Prettier.
  - **Solución:** `npm i -D prettier prettier-plugin-tailwindcss husky lint-staged`. `.prettierrc` con config estándar + plugin tailwind. `lint-staged.config.js`: `*.{ts,tsx,json,md}` → `prettier --write`. `husky install` + `pre-commit` hook ejecuta `lint-staged`. `package.json`: `"prepare": "husky install"`.
  - **Definition of Done:** `npx prettier --check .` pasa. Commit ejecuta lint + prettier automáticamente. CI ejecuta `prettier --check`.
  - **Tests:** Manual: `git commit` ejecuta hooks
  - **Esfuerzo:** S (1-2h)

- [ ] **5.4.3** **TASK-018** Documentar `MEJORAS_CORRECIONES.md` en `CHANGELOG.md`
  - **Archivos:** `CHANGELOG.md`, `MEJORAS_CORRECIONES.md`
  - **Problema:** Historial fragmentado en 2 archivos. `CHANGELOG.md` debería ser source of truth.
  - **Solución:** Mover entradas relevantes de `MEJORAS_CORRECIONES.md` a `CHANGELOG.md` formato Keep a Changelog. Mantener `MEJORAS_CORRECIONES.md` como log interno técnico si se desea. Establecer convención: cada PR actualiza `CHANGELOG.md`.
  - **Definition of Done:** `CHANGELOG.md` tiene historial completo cronológico. Formato: `## [vX.Y.Z] - YYYY-MM-DD` con Added/Changed/Fixed/Removed. `MEJORAS_CORRECIONES.md` referenciado o archivado.
  - **Tests:** Ninguno
  - **Esfuerzo:** S (1h)

- [ ] **5.4.4** **TASK-019** Verificar `strict: true` en `tsconfig.app.json`
  - **Archivos:** `tsconfig.app.json`, `tsconfig.json`, `tsconfig.node.json`
  - **Problema:** Project references pueden heredar `strict`. Verificar que esté activado en app.
  - **Solución:** Revisar `tsconfig.app.json` → `"strict": true`. Si no, añadir y correr `npm run build` (tsc -b). Fixear errores que aparezcan.
  - **Definition of Done:** `tsconfig.app.json` tiene `"strict": true`. `npm run build` pasa sin errores. No `any` implícitos en código nuevo.
  - **Tests:** `npm run build`
  - **Esfuerzo:** S (30min-1h)

---

## 📅 Cronograma Sugerido

| Semana | Foco | Tareas |
|--------|------|--------|
| **Semana 1** | Críticos | TASK-001, TASK-002, TASK-003 |
| **Semana 2** | Altos | TASK-004, TASK-005, TASK-006, TASK-007, TASK-008 |
| **Semana 3** | Medios | TASK-009, TASK-010, TASK-011, TASK-012, TASK-013, TASK-015 |
| **Semana 4** | Refactor Hooks | TASK-014 (puede ser 2 semanas) |
| **Semana 5** | Calidad | TASK-016, TASK-017, TASK-018, TASK-019 |

---

## ✅ Checklist de Validación Global (Pre-Release)

Antes de mergear a main tras completar todas las tareas:

- [ ] `npm run lint` — 0 errores, 0 warnings
- [ ] `npm run build` — Compila sin errores TypeScript
- [ ] `npm test` — Todos los tests unitarios pasan (cobertura ≥50% en `lib/calculos/`)
- [ ] `npm run test:coverage` — Reporte generado, sin regresiones
- [ ] `npm run test:e2e` — Tests E2E pasan (Playwright)
- [ ] Casos críticos manuales verificados:
  - [ ] Turno 07:45-17:15 con 60min almuerzo → corte exacto 8h ord
  - [ ] Acumulador 40h + 8h turno → 2h ord + 6h extra
  - [ ] Cruce medianoche sáb→dom → clasificación por día real
  - [ ] Festivo Emiliani (lunes trasladado) → recargo dominical
  - [ ] Jornada rotativa día descanso → sin recargo dominical
  - [ ] Salario < mínimo → warning + cálculo con valor ingresado
  - [ ] Auxilio transporte → solo suma a total
- [ ] `CHANGELOG.md` actualizado con versión nueva
- [ ] Commits firmados/conventional commits

---

## 6. RENDIMIENTO — Optimizaciones Frontend (Identificadas en Code Review 13-dic-2026)

**Fuente:** Análisis de rendimiento exhaustivo — 10 mejoras (2🔴 Alto, 4🟡 Medio, 4🟢 Bajo)

### 6.1 FASE 1 — ALTO (Impacto directo en UX y estabilidad)

- [ ] **6.1.1** **PERF-001** Split `useJornadaState` en hooks atómicos — Elimina renders en cascada
  - **Archivos:** `src/hooks/useJornadaState.ts`, `src/hooks/useSalarioState.ts` (nuevo), `src/hooks/useJornadaPactadaState.ts` (nuevo), `src/hooks/useTurnoState.ts` (nuevo), `src/hooks/useTipoJornadaState.ts` (nuevo), `src/hooks/useDescansoState.ts` (nuevo), `src/App.tsx`
  - **Problema:** `App.tsx` destructuring 37 valores de `useJornadaState()` → cualquier cambio (input salario, toggle día, franja turno) re-renderiza `App` + **todos sus hijos** (`FormularioJornada`, `FormularioTurno`, `DesgloseHoras`, `ResumenTotales`, `TotalPagar`, `Advertencias`, `SeccionEducativa`).
  - **Solución:** Crear hooks especializados por dominio:
    - `useSalarioState` — salario + auxilio + validación + localStorage
    - `useJornadaPactadaState` — dias + horariosPorDia + localStorage
    - `useTurnoState` — fecha + franjas + validación
    - `useTipoJornadaState` — tipoJornada + diasDescanso
    - `useDescansoState` — minutosDescanso
    - `useJornadaState` → **compositor** que usa los anteriores y memoiza `jornada`/`turno`
  - **Definition of Done:** `useJornadaState.ts` < 50 líneas. 5 hooks nuevos < 80 líneas cada uno. `App.tsx` se suscribe solo a lo que necesita. React DevTools Profiler: `App` render count = 1 por interacción atómica.
  - **Tests:** **Nuevos:** `useSalarioState.test.ts`, `useJornadaPactadaState.test.ts`, `useTurnoState.test.ts`, `useTipoJornadaState.test.ts`, `useDescansoState.test.ts`. Existentes: `integracion.test.tsx`.
  - **Esfuerzo:** L (8-12h)
  - **Dependencias:** TASK-004 (tipado `horasPactadasDiarias`), TASK-012 (constantes)

- [ ] **6.1.2** **PERF-002** Fix timer cleanup en `FormularioTurno.handleCalcular` — Memory leak real
  - **Archivos:** `src/components/Calculadora/FormularioTurno.tsx:101-114`
  - **Problema:** `handleCalcular` usa `setTimeout(500ms)` sin cleanup si componente desmonta durante la espera. Usuario cambia tab → `setCalculando(false)` en componente desmontado → **warning React + memory leak**.
  - **Solución:** AbortController pattern o flag de montaje:
    ```tsx
    const handleCalcular = useCallback(async () => {
      if (!puedeCalcular) return;
      const mounted = { current: true };
      setCalculando(true);
      setResultadoMostrado(false);
      await new Promise((resolve) => setTimeout(resolve, 500));
      if (!mounted.current) return;
      onCalcular();
      setCalculando(false);
      setResultadoMostrado(true);
      return () => { mounted.current = false; };
    }, [puedeCalcular, onCalcular]);
    ```
    **Mejor:** Mover "simular carga" al hook `useCalculo` (capa negocio) y no en UI.
  - **Definition of Done:** 0 warnings "Can't perform state update on unmounted component" en consola tras navegar durante cálculo. Chrome Memory: 0 detached DOM nodes tras 20 cálculos + navegación.
  - **Tests:** Test E2E: calcular → navegar a otra tab antes de 500ms → sin warnings.
  - **Esfuerzo:** S (1h)

### 6.2 FASE 2 — MEDIO (Previene re-renders y mejora mantenibilidad)

- [ ] **6.2.1** **PERF-003** Derivar `cantidadDescansos` en `FormularioTurno` — Elimina useEffect sync
  - **Archivos:** `src/components/Calculadora/FormularioTurno.tsx:60-67`
  - **Problema:** `useEffect` sincroniza prop `diasDescanso` → state local `cantidadDescansos`. Posible loop si prop cambia rápido.
  - **Solución:** Derivar directamente (no state):
    ```tsx
    const cantidadDescansos = diasDescanso.length || 1; // Derivado, no useState
    // Eliminar useEffect líneas 63-67 y setCantidadDescansos
    ```
  - **Definition of Done:** `useEffect` líneas 63-67 eliminado. `cantidadDescansos` actualizado instantáneo al cambiar `diasDescanso`. Sin renders intermedios.
  - **Tests:** `FormularioTurno.test.tsx` (cambiar tipo jornada → descanso actualizado sin delay)
  - **Esfuerzo:** S (30min)

- [ ] **6.2.2** **PERF-004** `React.memo` en componentes de resultados puros
  - **Archivos:** `src/components/Calculadora/DesgloseHoras.tsx`, `src/components/Calculadora/ResumenTotales.tsx`, `src/components/Calculadora/TotalPagar.tsx`, `src/components/Calculadora/Advertencias.tsx`, `src/components/Calculadora/NotaLimitaciones.tsx`
  - **Problema:** Componentes puros (solo props) re-renderizan cuando `App` cambia por tema/animación/inputs.
  - **Solución:** Envolver en `React.memo`:
    ```tsx
    // DesgloseHoras.tsx
    export const DesgloseHoras = React.memo(function DesgloseHoras({ horas }: DesgloseHorasProps) {
      // ...
    });
    // Igual para ResumenTotales, TotalPagar, Advertencias, NotaLimitaciones
    ```
  - **Definition of Done:** React DevTools Profiler: componentes de resultados **no re-renderizan** al escribir en input salario o toggle día jornada. Solo renderizan tras `handleCalcular`.
  - **Tests:** Existentes pasan. Test visual: escribir en salario → solo `FormularioJornada`/`FormularioTurno` re-renderizan.
  - **Esfuerzo:** S (1h)

- [ ] **6.2.3** **PERF-005** `Badge` — Mover `badgeColors` a module level + `React.memo`
  - **Archivos:** `src/components/ui/Badge.tsx`
  - **Problema:** Objeto `badgeColors` recreado cada render (línea 3-13). Componente sin memo.
  - **Solución:**
    ```tsx
    // Module level — una sola vez
    const badgeColors: Record<string, string> = { ... };
    
    export const Badge = React.memo(function Badge({ tipo, children }: BadgeProps) {
      const colors = badgeColors[tipo] ?? 'bg-slate-800 text-slate-300';
      return <span className={`inline-block rounded-md px-2 py-0.5 text-xs font-medium ${colors}`}>{children ?? tipo.replace(/_/g, ' ')}</span>;
    });
    ```
  - **Definition of Done:** `badgeColors` fuera del componente. `Badge` envuelto en `React.memo`. Profiler: 0 re-renders de Badge si props iguales.
  - **Tests:** `Badge.test.tsx` (si existe) o visual: múltiples badges mismo tipo → una instancia.
  - **Esfuerzo:** S (10min)

- [ ] **6.2.4** **PERF-006** Eliminar `key={seccionActiva}` en `App.tsx` — Mantiene estado interno
  - **Archivos:** `src/App.tsx:163-171`, `src/index.css` (animaciones)
  - **Problema:** `key={seccionActiva}` **desmonta y remounta** componente entero al cambiar tab. Pierde scroll, inputs, animaciones en curso.
  - **Solución:** CSS-only transition sin key change:
    ```tsx
    // App.tsx — mantener mismo key, usar transform
    <div className={`
      transition-transform duration-300 ease-out
      ${animando && direccionSlide === 'derecha' ? 'translate-x-full' : ''}
      ${animando && direccionSlide === 'izquierda' ? '-translate-x-full' : ''}
      ${!animando ? 'translate-x-0' : ''}
    `}>
      {/* Contenido */}
    </div>
    ```
    Actualizar `index.css` para animaciones de entrada/salida con `transform` + `opacity`.
  - **Definition of Done:** Cambiar tab turno→período → `FormularioTurno` **no remounta** (estado preservado: franjas, fecha, minutosDescanso). Animación slide fluida.
  - **Tests:** E2E: llenar turno → cambiar a período → volver a turno → datos preservados.
  - **Esfuerzo:** S (1h)

### 6.3 FASE 3 — BAJO (Optimizaciones de bundle y assets)

- [ ] **6.3.1** **PERF-007** Lazy load secciones no críticas (`FormularioPeriodo`, `ResultadoPeriodo`, `SeccionEducativa`)
  - **Archivos:** `src/App.tsx`, `src/components/Calculadora/FormularioPeriodo.tsx`, `src/components/Calculadora/ResultadoPeriodo.tsx`, `src/components/SeccionEducativa.tsx`
  - **Problema:** Todo en bundle inicial (60KB). Sección período y educativa no son landing principal.
  - **Solución:**
    ```tsx
    // App.tsx
    const FormularioPeriodo = lazy(() => import('./components/Calculadora/FormularioPeriodo'));
    const ResultadoPeriodo = lazy(() => import('./components/Calculadora/ResultadoPeriodo'));
    const SeccionEducativa = lazy(() => import('./components/SeccionEducativa'));
    
    // En render:
    <Suspense fallback={<PeriodoSkeleton />}>
      {seccionActiva === 'periodo' && <FormularioPeriodo onCalcular={handleCalcularPeriodo} />}
      {seccionActiva === 'periodo' && periodoResultado && <ResultadoPeriodo resultado={periodoResultado} />}
    </Suspense>
    <Suspense fallback={<EducativaSkeleton />}>
      <SeccionEducativa />
    </Suspense>
    ```
  - **Definition of Done:** `npm run build` → chunk separado `periodo-[hash].js` + `educativa-[hash].js`. Bundle inicial ≤ 55KB gzip. Carga diferida verificada en Network tab.
  - **Tests:** E2E: navegar a tab período → chunk cargado → formulario funcional.
  - **Esfuerzo:** M (3h)

- [ ] **6.3.2** **PERF-008** Dynamic import `festivos-colombia` — Carga bajo demanda
  - **Archivos:** `src/lib/calculos/festivos.ts`
  - **Problema:** `import fc from 'festivos-colombia'` (~8KB) siempre en bundle inicial. Solo se usa al calcular con festivos.
  - **Solución:**
    ```ts
    // festivos.ts
    let festivosModule: typeof import('festivos-colombia') | null = null;
    
    async function obtenerFestivos(anio: number): Promise<FestivoInfo[]> {
      if (!festivosModule) {
        festivosModule = await import('festivos-colombia');
      }
      return festivosModule.getHolidaysByYear(anio);
    }
    // Actualizar `esFestivo` y `nombreFestivo` a async o usar cache sincrónico tras primera carga
    ```
  - **Definition of Done:** Bundle inicial -8KB. `festivos-colombia` chunk cargado solo al primer cálculo con festivos. Tests pasan (async/await en tests).
  - **Tests:** `festivos.test.ts` (async), `motor.test.ts` (await en cálculos con festivos).
  - **Esfuerzo:** M (2h)

- [ ] **6.3.3** **PERF-009** WebP/AVIF para PWA icons — Formatos modernos
  - **Archivos:** `tools/generate-pwa-icons.mjs`, `vite.config.ts` (manifest), `public/icons/`
  - **Problema:** Icons solo PNG. Navegadores modernos soportan WebP/AVIF (menor tamaño).
  - **Solución:**
    ```js
    // tools/generate-pwa-icons.mjs
    await sharp(input).webp({ quality: 80 }).toFile('icon-192x192.webp');
    await sharp(input).avif({ quality: 70 }).toFile('icon-192x192.avif');
    // Repetir para 512x512 y maskable
    ```
    En `vite.config.ts` manifest, añadir entries WebP/AVIF con `purpose: "any"`.
  - **Definition of Done:** `public/icons/` tiene `.webp` y `.avif` para cada icono. Manifest referencia formatos modernos. Lighthouse PWA score ≥ 95.
  - **Tests:** Manual: DevTools Application → Manifest → icons muestran WebP/AVIF.
  - **Esfuerzo:** S (1h)

- [ ] **6.3.4** **PERF-010** Bundle analysis y Lighthouse CI en pipeline
  - **Archivos:** `package.json`, `.github/workflows/` (nuevo), `vite.config.ts`
  - **Problema:** Sin validación automática de bundle size ni performance regression.
  - **Solución:**
    1. `package.json`: `"bundle:analyze": "vite build && npx vite-bundle-analyzer dist"`
    2. GitHub Action workflow: `lighthouse.yml` corre Lighthouse CI en PR
    3. Thresholds: JS < 70KB gzip, CSS < 10KB gzip, Performance ≥ 95, Accessibility ≥ 95
  - **Definition of Done:** PR falla si bundle excede thresholds. Lighthouse CI reporte en PR checks.
  - **Tests:** CI pipeline verificado.
  - **Esfuerzo:** S (2h)

---

## 📅 Cronograma Sugerido — Rendimiento

| Semana | Foco | Tareas |
|--------|------|--------|
| **Semana 1** | Críticos Rendimiento | PERF-001 (paralelo con TASK-014), PERF-002 |
| **Semana 2** | Medios Rendimiento | PERF-003, PERF-004, PERF-005, PERF-006 |
| **Semana 3** | Bundle/Assets | PERF-007, PERF-008, PERF-009 |
| **Semana 4** | CI/Calidad | PERF-010, TASK-017, TASK-019 |

---

## ✅ Checklist de Validación Rendimiento (Post-Cambios)

- [ ] `npm run build` — Bundle JS inicial ≤ 55KB gzip (con lazy chunks)
- [ ] React DevTools Profiler — `App` render count = 1 por interacción atómica
- [ ] Chrome Memory tab — 0 detached DOM nodes tras 20 cálculos + navegación tabs
- [ ] Lighthouse Performance ≥ 95 (mobile), Accessibility ≥ 95
- [ ] 0 warnings React en consola ("Can't perform state update on unmounted component")
- [ ] Cambiar tab turno→período→turno → estado preservado (franjas, fecha, descanso)
- [ ] Chunks lazy: `periodo-[hash].js`, `educativa-[hash].js` cargados bajo demanda
- [ ] `festivos-colombia` chunk cargado solo al primer cálculo con festivos

---

## 7. SEGURIDAD — Auditoría y Hardening (Identificada en Security Audit 13-dic-2026)

**Fuente:** `npm audit` + revisión manual código/config — 23 hallazgos (1🔴 Crítico, 12🟠 Alto, 17🟡 Medio, 1🟢 Bajo)  
**Contexto:** App 100% client-side, sin backend, sin BD, sin auth, sin API keys en código. Vulnerabilidades **solo en devDependencies** (build/test/lint).

### 7.1 FASE 1 — INMEDIATA (Ejecutar hoy — 15 min)

- [ ] **7.1.1** **SEC-001** `npm audit fix --force` — Actualiza tooling vulnerable
  - **Archivos:** `package.json`, `package-lock.json`
  - **Problema:** 31 vulnerabilidades (1 Crítica `cross-spawn`, 12 Altas, 17 Medias, 1 Baja) — todas en `devDependencies`.
  - **Solución:** `npm audit fix --force` actualiza `vite`, `vitest`, `typescript-eslint`, `sharp`, `happy-dom`/`jsdom`, `vite-plugin-pwa`, etc.
  - **Definition of Done:** `npm audit --audit-level=high` → 0 vulnerabilidades High/Critical en **prod deps** (las 42 de `dependencies`). `npm run build` y `npm test` pasan.
  - **Tests:** `npm run build`, `npm test`, `npm run test:e2e`
  - **Esfuerzo:** S (15 min)

- [ ] **7.1.2** **SEC-002** Cambiar `vitest.config.ts` → `environment: 'jsdom'` (reemplaza `happy-dom`)
  - **Archivos:** `vitest.config.ts:6`
  - **Problema:** `happy-dom@20.11.1` tiene 3 CVEs High (code execution, SSRF, cookie forgery). Solo usado en tests.
  - **Solución:** `environment: 'jsdom'` (ya en deps, más maduro, menos CVEs recientes).
  - **Definition of Done:** `npm test` pasa con `jsdom`. `happy-dom` removido de `devDependencies`.
  - **Tests:** `npm test` (137 tests)
  - **Esfuerzo:** S (10 min)

### 7.2 FASE 2 — CORTO PLAZO (Esta semana — 4-6h)

- [ ] **7.2.1** **SEC-003** Endurecer CSP en `vercel.json` — Remover `'unsafe-inline'` de `script-src`
  - **Archivos:** `vercel.json:11`
  - **Problema:** `script-src 'self' 'unsafe-inline' https://www.googletagmanager.com` — `'unsafe-inline'` debilita CSP contra XSS. React 19 + Vite 8 **no usan inline scripts en producción**.
  - **Solución:**
    ```json
    "Content-Security-Policy": "default-src 'self'; script-src 'self' https://www.googletagmanager.com; style-src 'self' 'unsafe-inline'; img-src 'self' data:; font-src 'self' data:; connect-src 'self' https://www.google-analytics.com https://region1.google-analytics.com"
    ```
    (`style-src 'unsafe-inline'` **sí necesario** para Tailwind JIT)
  - **Definition of Done:** `npm run preview` → Network tab → CSP header sin `'unsafe-inline'` en script-src. Lighthouse Security ≥ 90.
  - **Tests:** Manual + Lighthouse
  - **Esfuerzo:** S (30 min)

- [ ] **7.2.2** **SEC-004** Añadir CSP meta tag en `index.html` — Defensa en profundidad
  - **Archivos:** `index.html`
  - **Problema:** CSP solo en `vercel.json` (server headers). Si se sirve desde otro host sin configurar headers, **no hay CSP**.
  - **Solución:** Añadir en `<head>`:
    ```html
    <meta http-equiv="Content-Security-Policy" content="default-src 'self'; script-src 'self' https://www.googletagmanager.com; style-src 'self' 'unsafe-inline'; img-src 'self' data:; font-src 'self' data:; connect-src 'self' https://www.google-analytics.com https://region1.google-analytics.com">
    <meta http-equiv="Cross-Origin-Opener-Policy" content="same-origin">
    <meta http-equiv="Cross-Origin-Embedder-Policy" content="require-corp">
    ```
  - **Definition of Done:** `npm run build` → `dist/index.html` contiene meta tags. Verificar en `npm run preview`.
  - **Tests:** Manual
  - **Esfuerzo:** S (20 min)

- [ ] **7.2.3** **SEC-005** Fix clipboard fallback en `TotalPagar.tsx` — Soporte HTTP/localhost
  - **Archivos:** `src/components/Calculadora/TotalPagar.tsx:22-28`
  - **Problema:** `navigator.clipboard.writeText` requiere HTTPS (secure context). Falla en `npm run preview` (HTTP) y localhost file://.
  - **Solución:** Fallback con `document.execCommand('copy')` para contextos no seguros:
    ```tsx
    const handleCopiarTotal = async () => {
      const text = `$${totalReferencial.toLocaleString('es-CO')}`;
      try {
        if (navigator.clipboard && window.isSecureContext) {
          await navigator.clipboard.writeText(text);
        } else {
          const textarea = document.createElement('textarea');
          textarea.value = text;
          textarea.style.position = 'fixed';
          textarea.style.opacity = '0';
          document.body.appendChild(textarea);
          textarea.select();
          document.execCommand('copy');
          document.body.removeChild(textarea);
        }
      } catch (e) {
        console.warn('Clipboard copy failed:', e);
      }
    };
    // Igual para handleCopiarRecargos
    ```
  - **Definition of Done:** Copy funciona en HTTPS (Vercel) Y HTTP (`npm run preview`) Y localhost.
  - **Tests:** Manual en ambos entornos
  - **Esfuerzo:** S (30 min)

- [ ] **7.2.4** **SEC-006** Validar formato `VITE_GA_ID` en `analytics.ts` — Supply chain protection
  - **Archivos:** `src/lib/analytics.ts:8-10`
  - **Problema:** Si atacante controla env var (Vercel/GitHub Actions), inyecta Measurement ID malicioso.
  - **Solución:**
    ```ts
    const MEASUREMENT_ID = import.meta.env.VITE_GA_ID;
    if (MEASUREMENT_ID && !/^G-[A-Z0-9]+$/.test(MEASUREMENT_ID)) {
      console.warn('Invalid GA4 Measurement ID format, analytics disabled');
      // No inicializar analytics
    }
    ```
  - **Definition of Done:** Build pasa. Test unitario: `analytics.test.ts` con ID inválido → no inicializa.
  - **Tests:** `analytics.test.ts` (nuevo test)
  - **Esfuerzo:** S (20 min)

- [ ] **7.2.5** **SEC-007** Actualizar `vite-plugin-pwa@>=1.1.0` — Fix `glob`/`workbox-build` vulns
  - **Archivos:** `package.json`, `vite.config.ts` (revisar breaking changes)
  - **Problema:** `vite-plugin-pwa@1.3.0` depende de `workbox-build` → `glob@<=14.0.5` (Moderate: AbortSignal bypass, absolute ignore bypass).
  - **Solución:** `npm i -D vite-plugin-pwa@latest` (v1.1.0+ es major, revisar changelog y ajustar config `vite.config.ts`).
  - **Definition of Done:** `npm audit --audit-level=moderate` → 0 vulns en `vite-plugin-pwa` tree. PWA funcional (manifest, SW, offline).
  - **Tests:** `npm run build`, `npm run preview` → PWA installable, offline works
  - **Esfuerzo:** M (2h)

### 7.3 FASE 3 — MEDIANO PLAZO (Próximo sprint — 3-4h)

- [ ] **7.3.1** **SEC-008** Añadir `npm audit --audit-level=high` en CI pipeline — Previene regresiones
  - **Archivos:** `.github/workflows/ci.yml` (nuevo) o existente
  - **Problema:** Sin gate automático para vulnerabilidades nuevas en PRs.
  - **Solución:** GitHub Action workflow:
    ```yaml
    # .github/workflows/security.yml
    name: Security Audit
    on: [push, pull_request]
    jobs:
      audit:
        runs-on: ubuntu-latest
        steps:
          - uses: actions/checkout@v4
          - uses: actions/setup-node@v4
            with: { node-version: '20', cache: 'npm' }
          - run: npm ci
          - run: npm audit --audit-level=high --if-present
    ```
  - **Definition of Done:** PR falla si introduce vuln High/Critical. Workflow visible en GitHub Actions.
  - **Tests:** PR de prueba con vuln simulada
  - **Esfuerzo:** S (30 min)

- [ ] **7.3.2** **SEC-009** Lighthouse CI en PR — Performance + Security regression
  - **Archivos:** `.github/workflows/lighthouse.yml` (nuevo), `package.json`
  - **Problema:** Sin validación automática de bundle size, performance, accessibility, security headers.
  - **Solución:**
    1. `package.json`: `"lighthouse:ci": "lighthouse-ci"`
    2. Workflow Lighthouse CI en PR con thresholds:
       - Performance ≥ 95, Accessibility ≥ 95, Best Practices ≥ 90, SEO ≥ 90, PWA ≥ 90
       - JS bundle < 70KB gzip, CSS < 10KB gzip
  - **Definition of Done:** PR check muestra Lighthouse scores. Fallo si thresholds no cumplidos.
  - **Tests:** PR de prueba
  - **Esfuerzo:** M (2h)

- [ ] **7.3.3** **SEC-010** Revisar y documentar decisión: `happy-dom` vs `jsdom` en `vitest.config.ts`
  - **Archivos:** `vitest.config.ts`, `README.md` (sección testing)
  - **Problema:** Cambio de environment necesita justificación documentada para futuro mantenimiento.
  - **Solución:** Añadir comentario en `vitest.config.ts` y actualizar `README.md`:
    ```ts
    // vitest.config.ts:6
    // environment: 'jsdom' — Preferido sobre 'happy-dom' por:
    // - Menor superficie de ataque (0 CVEs High recientes vs 3 en happy-dom)
    // - API más estable y compatibilidad estándar DOM
    // - Ya en dependencias (@testing-library/jest-dom usa jsdom)
    environment: 'jsdom',
    ```
  - **Definition of Done:** Comentario en config + README actualizado.
  - **Tests:** N/A
  - **Esfuerzo:** S (15 min)

---

## 📅 Cronograma Sugerido — Seguridad

| Semana | Foco | Tareas |
|--------|------|--------|
| **Hoy** | Inmediato | SEC-001 (`npm audit fix --force`), SEC-002 (`jsdom`) |
| **Esta semana** | Corto plazo | SEC-003 a SEC-007 (CSP, clipboard, GA4 validation, vite-plugin-pwa) |
| **Próximo sprint** | Mediano | SEC-008 a SEC-010 (CI gates, Lighthouse CI, docs) |

---

## ✅ Checklist de Validación Seguridad (Post-Cambios)

- [ ] `npm audit --audit-level=high` → 0 High/Critical en **prod deps** (42 dependencies)
- [ ] `npm audit --audit-level=moderate` → 0 Moderate en **prod deps** (opcional)
- [ ] `npm run build` → Compila sin errores
- [ ] `npm test` → Tests pasan con `jsdom`
- [ ] `npm run preview` → CSP headers verificados (sin `'unsafe-inline'` en script-src)
- [ ] Clipboard copy funciona en HTTPS (Vercel) Y HTTP (preview local)
- [ ] Lighthouse Security ≥ 90, Performance ≥ 95, Accessibility ≥ 95
- [ ] GitHub Actions: Security audit + Lighthouse CI en PR checks
- [ ] `CHANGELOG.md` actualizado con versión nueva (security fixes)

---

## ✅ RESUMEN DE LO REALIZADO

**Fase 1 — LÓGICA (100% completada)**

| Tarea | Archivo | Estado |
|-------|---------|--------|
| 1.1.1 | `constantes.ts` | ✅ Creado — CONSTANTES_2026, RECARGO_PORCENTAJES, LEGAL_LIMITS |
| 1.1.2 | `tipos.ts` | ✅ Creado — TipoHora, interfaces, types (convertido a const+type por compatibilidad TS6) |
| 1.2.1 | `utilidades.ts` | ✅ Creado — 9 funciones puras (redondeo, parsing, validaciones, generación horas) |
| 1.3.1-2 | `festivos.ts` | ✅ Corregido — `'static'` en interface, cache Map, validación Invalid Date + null |
| 1.4.1-3 | `clasificacion.ts` | ✅ Creado — tabla 8 casos, `estaDentroDeJornada` (cruce medianoche), `esDiaLaboralHabitual` |
| 1.5.1 | `motor.ts` | ✅ Creado — orquestador completo con validaciones, cálculo hora a hora, agrupación, advertencias |
| 1.6.1 | `index.ts` | ✅ Creado — barrel export público |
| 1.7.1-6 | Tests unitarios | ✅ 90 tests, 4 archivos, 96.79% cobertura línea |

**Configuración corregida:**
- `tsconfig.app.json`: agregado `"strict": true`
- `index.html`: `lang="en"` → `lang="es-CO"`, título descriptivo
- `package.json`: dependencias verificadas sin conflictos

**Errores de lógica corregidos en tests:**
- `esHoraNocturna`: lógica invertida (usaba `>= 6` en vez de `>= 19 \|\| < 6`)
- `esFestivoReal`: festivos no-dominicales perdían condición si el día estaba en jornada pactada
- Tests usaban `new Date('YYYY-MM-DD')` (UTC) → error por zona horaria UTC-5
- `validarTurno`: faltaba validación para franjas con `inicio === fin`

**Fase 2 — DISEÑO (100% completada)**:
- ✅ 2.1.1 Tailwind v4 setup
- ✅ 2.1.2 Componentes ui/ (Button, Input, Select, Card, Badge, Alert, Tabs, Icons)
- ✅ 2.1.3 barrel index.ts para componentes ui/
- ✅ 2.2.1 Layout.tsx (con skip link + theme toggle + dark: variant)
- ✅ 2.2.2 Tema claro/oscuro (useTheme localStorage + Tailwind dark: variant)
- ✅ 2.2.3 Responsive breakpoints (grid sm:grid-cols-2, sm:p-8, flex-wrap)
- ✅ 2.3.1 FormularioJornada.tsx (validación + localStorage + theme-aware + labels sr-only)
- ✅ 2.4.1 FormularioTurno.tsx (múltiples franjas, validación, cruce medianoche auto-detect, icons, labels)
- ✅ 2.5.1-4,6 Resultados (DesgloseHoras, ResumenTotales, TotalPagar, Advertencias, Copiar — theme-aware)
- ✅ 2.5.5 NotaLimitaciones.tsx (componente separado con Alert info + disclaimer)
- ✅ 2.6.1 Sección educativa (Tabs con: Cómo se calcula, Tabla recargos, Recargo vs Extra, Ley Emiliani, Límites legales, FAQ con acordeón + ChevronDownIcon)
- ✅ 2.6.2 Iconos SVG inline (Icons.tsx con 12 componentes SVG inline)
- ✅ 2.7.1-3 Hooks (useCalculo, useLocalStorage, useTheme) + ErrorBoundary (role="alert")
- ✅ 2.7.4 analytics.ts (gtag + env var + doNotTrack + GPC)
- ✅ 2.7.5 App.tsx refactorizado con SeccionEducativa, NotaLimitaciones, theme toggle, trackEvent
- ✅ 2.8 Accesibilidad (labels, aria, contraste, teclado, COP formateado, prefers-reduced-motion)

**Fase 3 — TESTING (100% completada)**:
- ✅ 3.1 Configuración (Vitest + v8 coverage + scripts + jsdom + @testing-library + Playwright)
- ✅ 3.2 Tests unitarios — 90 tests, 96.79% cobertura línea
- ✅ 3.3 Component tests (React Testing Library) — 47 tests nuevos:
  - ✅ 3.3.1 FormularioJornada (7 tests: render, días, toggle, inputs, update, horas, domingo)
  - ✅ 3.3.2 FormularioTurno (13 tests: render, fecha, franjas, añadir/eliminar, calcular disabled/enabled, cruce medianoche)
  - ✅ 3.3.3 DesgloseHoras (6 tests: null, headers, valores, nocturna/festivo/jornada, badge, múltiples)
  - ✅ 3.3.4 ResumenTotales (4 tests: null, título, badge+valor, horas+recargo)
  - ✅ 3.3.5 Advertencias (3 tests: null, render, múltiples severidades)
  - ✅ 3.3.6 ErrorBoundary (5 tests: children, captura, retry, fallback personalizado, role alert)
  - ✅ 3.3.7 analytics.test.ts (5 tests: doNotTrack, GPC, tracking allowed, trackEvent sin GA, trackEvent con GA)
  - ✅ 3.3.8 Integración (4 tests: ordinario diurno, extra nocturna, horas extra excedidas, auxilio transporte)
- ✅ 3.4 Casos límite checklist (verificados en tests unitarios — cobertura 96.79%)
- ✅ 3.5 E2E Playwright (2 tests: happy path + PWA meta tags — ambos pasando)
  - `e2e/happy-path.spec.ts` — flujo completo UI → calcular → verificar resultados
  - `e2e/pwa.spec.ts` — manifest link, theme-color, viewport meta, title
  - Playwright config con `webServer` auto (npm run dev en port 5173)
  - Scripts: `npm run test:e2e`, `npm run test:e2e:ui`
- ✅ **Total: 12 test files, 137 unit/component + 2 e2e tests, todos pasando**

**Fase 4 — DESPLIEGUE (~10%)**:
- ✅ 4.1.1 Build verificado (JS 60KB gzip, CSS 6KB gzip)
- ✅ theme-color meta tag agregado en index.html
- ✅ manifest link en index.html (href /manifest.json, content pending PWA plugin)
- ⬜ 4.1.2 Preview local (npm run preview)
- ⬜ 4.1.3 Bundle analysis
- ⬜ 4.2 PWA (vite-plugin-pwa + workbox + manifest + icons + offline)
- ⬜ 4.3 Despliegue Vercel/Netlify + env vars + security headers
- ⬜ 4.4 Verificación post-despliegue (Lighthouse ≥90, móvil real)
- ⬜ 4.5 Documentación (README, CHANGELOG v0.1.0, release tag Git)