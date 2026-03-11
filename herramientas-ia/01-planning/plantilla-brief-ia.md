# Technical Brief

## 1. Título
**Nombre:** [Nombre claro y específico, ej: "Servicio Desacoplado de Cálculo de Impuestos"]  
**Objetivo en una línea:** [Qué se implementa y para qué, en máximo 20 palabras]

---

## 2. Contexto

**Sistema actual:**  
[Describe cómo funciona hoy. Qué componentes existen, cómo se relacionan.]

**Problema:**  
[Qué falla, qué deuda técnica existe, qué restricción impone el diseño actual.]

**Objetivo de la tarea:**  
[Qué debe quedar resuelto al terminar. Debe ser verificable.]

El sistema actual **____**. Esto genera problemas como **____**.

El objetivo de esta tarea es **____** para mejorar **____**.

---

## 3. Requerimientos técnicos

### Stack
- Lenguaje: [ej: Python 3.11+]
- Framework: [ej: FastAPI / ninguno]
- Base de datos: [ej: PostgreSQL / no aplica]

### Arquitectura y patrones
- [ej: Clean Architecture]
- [ej: Strategy Pattern para variantes de cálculo]
- [ej: Stateless — sin estado interno en el servicio]

### Contrato de datos

**Input:**
```python
# Nombre: [InputObject]
# field_1: tipo  — descripción
# field_2: tipo  — descripción
```

**Output:**
```python
# Nombre: [OutputObject]
# field_1: tipo  — descripción
# field_2: tipo  — descripción
```

**Casos de error esperados:**
- [ej: campo faltante → ValueError con mensaje descriptivo]
- [ej: valor fuera de rango → retornar error tipado, no excepción cruda]

### Integraciones
- [ej: módulo de autenticación interno — solo lectura]
- [ej: ninguna integración externa permitida]

---

## 4. Constraints (Restricciones)

> Estos límites son obligatorios. La IA no debe ignorarlos bajo ningún argumento.

- [ ] [ej: Solo librerías del archivo `requirements-approved.txt`]
- [ ] [ej: Type hints en todas las funciones públicas]
- [ ] [ej: Sin efectos secundarios en funciones de dominio]
- [ ] [ej: No logging de datos sensibles]
- [ ] [agregar constraint específico del proyecto]

---

## 5. Definition of Done

El trabajo se considera terminado **solo cuando se cumplen todos estos criterios:**

**Funcional:**
- [ ] [ej: El servicio calcula correctamente los casos del ejemplo en §2]
- [ ] [ej: Maneja todos los casos de error definidos en §3]

**Técnico:**
- [ ] Pasa linter sin warnings (`[ej: flake8 / ruff]`)
- [ ] Cobertura de tests unitarios ≥ [X]%
- [ ] Los tests cubren casos edge: [listar cuáles]

**Integración:**
- [ ] [ej: El módulo existente puede sustituirse sin cambiar su interfaz]
- [ ] [ej: No rompe ningún test de regresión existente]
