# Protocolo de Review — Código Generado por IA

> Usar por secciones durante la generación, no solo al final.
> Cada sección indica cuándo ejecutarla.

---

## Cuándo ejecutar cada sección

| Sección | Momento |
|---|---|
| 1. Librerías | Al ver el bloque de imports |
| 2. Lógica de negocio | Al revisar funciones de cálculo o transformación |
| 3. Seguridad | Al ver inputs externos, queries o auth |
| 4. Contexto del brief | Al recibir la respuesta completa |
| 5. Stack específico | Antes de hacer commit |

---

## 1. Alucinaciones de librerías
**Cuándo:** en cuanto aparezca el primer `import`

**Preguntas:**
- ¿Este paquete existe en PyPI / el registry correspondiente?
- ¿La función o método que llama existe en esa versión?
- ¿La API que usa es la actual o una deprecada?

**Checklist:**
- [ ] Verifiqué cada import en documentación oficial o PyPI
- [ ] Los métodos usados existen en la versión del proyecto
- [ ] No hay imports que nunca se usen (señal de código copiado sin adaptar)

**Si falla:** pide a la IA que reemplace el import antes de continuar.
No sigas revisando código que usa librerías no verificadas.

---

## 2. Lógica de negocio

**Cuándo:** al revisar funciones que calculan, transforman o filtran datos

### Para lógica general
- [ ] Tracé manualmente el caso principal con valores reales
- [ ] Verifiqué los casos edge: valor cero, lista vacía, None, valor máximo
- [ ] No se usa `float` para dinero o acumulados críticos
- [ ] Los redondeos son explícitos y usan la regla correcta
- [ ] El manejo de fechas especifica timezone cuando es relevante

### Para ETL / transformación de datos
- [ ] La operación es idempotente (ejecutarla dos veces da el mismo resultado)
- [ ] Los nulos se manejan explícitamente, no por omisión
- [ ] Las coerciones de tipo son explícitas (`int(x)`, no asumidas)
- [ ] El orden de las operaciones no afecta el resultado de forma no evidente
- [ ] Los filtros no descartan filas silenciosamente por tipo incorrecto

### Para APIs / servicios backend
- [ ] Los códigos de respuesta HTTP son semánticamente correctos
  (404 para not found, 422 para validación, no 500 para todo)
- [ ] El contrato de error es consistente con el resto de la API
- [ ] La serialización maneja tipos no estándar (datetime, Decimal, Enum)
- [ ] Las respuestas paginadas tienen estructura consistente

**Si falla:** este tipo de error la IA no detecta sola.
Corrígelo manualmente o dale el caso exacto que falla y pídele que lo solucione.

---

## 3. Seguridad

**Cuándo:** al ver inputs externos, queries a base de datos, o lógica de autenticación

### General
- [ ] Los inputs externos están validados antes de usarse
- [ ] No hay credenciales, tokens o secrets en el código
- [ ] No hay secrets en strings de log o mensajes de error

### Para APIs
- [ ] Los parámetros de query/body se validan con schema (Pydantic, marshmallow, etc.)
- [ ] Los errores de validación no exponen estructura interna del sistema
- [ ] Los endpoints que lo requieren verifican autenticación antes de ejecutar lógica

### Para ETL / scripts de datos
- [ ] Las queries usan parámetros, no string interpolation
- [ ] Los archivos de entrada se validan antes de procesar
- [ ] Los paths de archivo no se construyen con input del usuario sin sanitizar

**Si falla:** no omitas este punto aunque el código "funcione".
Un ETL con inyección SQL funciona perfectamente hasta que no.

---

## 4. Pérdida de contexto del brief

**Cuándo:** al recibir la respuesta completa de cada sección generada

- [ ] Se respetan todos los constraints del brief
- [ ] La arquitectura propuesta es la que se pidió, no una alternativa que "la IA prefiere"
- [ ] No se agregaron dependencias externas no aprobadas
- [ ] Los archivos marcados como intocables no fueron modificados
- [ ] La fase generada es solo la que se pidió, no avanzó a la siguiente

**Señales de pérdida de contexto:**
- La IA cambia el patrón arquitectónico a mitad del proyecto
- Aparecen imports que no estaban en el stack definido
- El output no respeta la estructura definida en el brief
- La IA "simplifica" un constraint en lugar de respetarlo

**Si falla:** no corrijas el síntoma. Vuelve a pasar el brief completo
con el constraint específico resaltado y pide que rehaga esa parte.

---

## 5. Revisión final antes del commit

**Cuándo:** antes de hacer commit, una vez integrado todo

- [ ] Ejecuté el código manualmente con un caso real (no solo unit tests)
- [ ] Los logs no registran datos que no deberían (IDs de usuarios, payloads completos)
- [ ] El código nuevo no rompe ningún flujo existente que toque los mismos datos
- [ ] La estructura de archivos y nombres sigue la convención del proyecto
- [ ] No dejé código comentado, prints de debug, ni TODOs sin resolver

---

## Resultado

- [ ] Pasó todas las secciones relevantes
- [ ] Las correcciones necesarias fueron aplicadas
- [ ] Listo para commit

**Fecha:** ____  
**Tarea (del brief):** ____________________
