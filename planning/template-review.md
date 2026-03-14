# REVIEW CHECKLIST

Protocolo de revisión para código generado por IA.

Marcar cada item con `[x]` cuando se verifique. Completar campos en `[]` donde aplique.

---

## Alucinaciones de dependencias

¿Los imports, funciones y APIs usados realmente existen?

La IA puede inventar librerías, funciones, métodos o APIs completas.

Verificar contra documentación oficial y compatibilidad con la versión del stack.

- [ ] Los imports existen y están disponibles en el entorno
- [ ] Las funciones y métodos usados son reales
- [ ] La API corresponde a la versión actual del paquete

---

## Lógica de negocio

¿La lógica es realmente correcta?

Errores comunes de IA: cálculos incorrectos, redondeos erróneos, manejo incorrecto de fechas, uso de float para dinero.

- [ ] Los cálculos son correctos
- [ ] El manejo de fechas es consistente
- [ ] No se usa float para valores monetarios
- [ ] Edge cases están contemplados

---

## Seguridad

¿El código introduce riesgos de seguridad?

La IA puede generar código funcional pero inseguro.

Revisar: validación de inputs, inyección (SQL, comandos, etc.), exposición de secretos, manejo de datos sensibles.

- [ ] Inputs están validados
- [ ] No hay riesgo de inyección
- [ ] No se exponen credenciales o secretos
- [ ] No se filtran datos sensibles en logs o respuestas

---

## Context window

¿La IA olvidó algo del brief?

Cuando el contexto es largo la IA puede ignorar constraints, decisiones arquitectónicas o requisitos definidos.

- [ ] El código respeta el brief original
- [ ] Se cumplen los constraints definidos
- [ ] No se agregaron dependencias innecesarias
- [ ] Se cumple la Definition of Done

---

## Validación del caso

Puntos de revisión específicos del proyecto o stack.

- [ ] Tests cubren el código nuevo
- [ ] Logs no exponen datos sensibles
- [ ] Performance es aceptable
- [ ] [Criterio específico del caso]
- [ ] [Criterio específico del caso]

---

## Resultado

- [ ] El código pasa todos los puntos del checklist
- [ ] Se hicieron las correcciones necesarias
- [ ] El código está listo para commit
