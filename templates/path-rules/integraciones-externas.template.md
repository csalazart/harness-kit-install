---
paths:
  - "{{PATHS}}"
---
# Integraciones externas
<!-- Plantilla del harness-kit. Solo si el proyecto consume proveedores externos (APIs, nodos, servicios). Limita {{PATHS}} a los conectores reales, no a todo `src/`. -->
- Un proveedor externo caído no debe romper la respuesta con un error 500: define el comportamiento degradado ({{COMPORTAMIENTO_DEGRADADO}}) y regístralo. <!-- origen: {{ORIGEN_1}} -->
- Particularidades de cada proveedor (límites, formatos, reintentos): anótalas aquí solo tras contrastarlas con el código. <!-- origen: {{ORIGEN_2}} -->
- {{NORMA_3}} <!-- origen: {{ORIGEN_3}} -->
