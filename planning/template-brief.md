# TECHNICAL BRIEF

Completar solo campos en `[]`. Si algo no aplica, escribir `[No aplica]`.

## Título

[Descripción corta y específica de la tarea].

---

## Problema

### Comportamiento actual
[Qué ocurre actualmente en el sistema].

### Comportamiento esperado
[Qué debería ocurrir después de implementar la solución].

### Impacto
[Por qué es importante: usuarios afectados, escalabilidad, deuda técnica, rendimiento, seguridad].

---

## Contexto

### Proyecto / módulo
[Parte del sistema afectada].

### Stack
[Lenguaje, frameworks, base de datos o herramientas relevantes].

### Flujo relacionado
[Dónde ocurre el problema dentro del sistema].

### Notas del módulo (opcional)
[Arquitectura relevante, decisiones previas o fragmentos de código].

---

## Requerimientos técnicos

### Arquitectura o patrones
[Patrones o lineamientos esperados si aplica].

### Input esperado

```txt
[InputObject]
[field_1]: [type]
[field_2]: [type]
```

### Output esperado

```txt
[OutputObject]
[result]: [type]
[metadata]: [type]
```

---

## Constraints

Reglas base:
- No romper APIs existentes
- No introducir dependencias externas innecesarias
- Seguir arquitectura actual
- Incluir type hints
- Cumplir linters y convenciones del proyecto

### Constraints del caso
- [Constraint específico]
- [Constraint específico]

---

## Supuestos (opcional)

- [Supuesto]
- [Supuesto]

---

## Definition of Done

La tarea se considera terminada cuando:

- el comportamiento esperado funciona correctamente
- los tests existentes pasan
- se agregan tests relevantes si aplica
- se respetan los constraints
- el código pasa linters y convenciones del proyecto

### Criterios adicionales del caso (opcional)
- [Criterio medible]
- [Criterio medible]

---

# Instrucciones para la IA

NO escribir código todavía.

Primero analizar el brief y generar un **plan de implementación**.

Si falta información crítica, indicarlo claramente y hacer solo preguntas necesarias.
Si es posible continuar, usar supuestos razonables y declararlos.

---

# Planificación de implementación

Generar un plan **conciso, práctico y robusto**.

Incluir el nivel de detalle necesario según la complejidad del caso.

El plan debe incluir:

- Orientación inicial del módulo
- Inspección profunda del código relevante
- Identificación de causa raíz
- Diseño de la solución
- Estrategia de implementación
- Estrategia de pruebas y validación

---

# Formato de cada paso

Para cada paso incluir:

Paso  
[número]

Objetivo  
[qué se busca lograr]

Acciones  
[acciones concretas]

Archivos a revisar  
[rutas relevantes si se conocen]

Archivos a modificar o crear  
[rutas + motivo]

Resultado esperado  
[cómo validar el paso]

---

# Reglas

- Priorizar soluciones limpias, robustas y compatibles con el sistema existente
- No inventar dependencias ni asumir cambios no justificados
- Respetar constraints del brief
- Explicitar trade-offs cuando existan varias alternativas válidas

Responder únicamente con:
- orientación inicial del módulo
- plan de implementación
