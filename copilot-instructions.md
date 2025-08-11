# Reutilización primero (normas para Copilot)

Antes de proponer o generar código nuevo, **haz SIEMPRE**:
1) Busca en este repo módulos existentes en: `/packages`, `/lib`, `/components`, `/hooks`, `/utils`, `/infra`, `/scripts`.  
2) Si existe algo similar, **propón integrar** con patrones `Adapter`, `Facade` o `Decorator`.  
3) Si NO existe, **propón primero** librería/SDK mantenida (cita nombre y link si conoces).  
4) Mantén **coherencia** con:
   - Nombres de variables y funciones ya usadas.
   - Estándar de errores (`/lib/errors.*` si existe).
   - Logs (`/lib/logger.*` si existe).
   - i18n (`/lib/i18n.*` o `useI18n()` si existe).
5) Devuelve SIEMPRE:
   - rutas/paths exactos de lo que reusaste,
   - propuesta de integración,
   - riesgos/impacto,
   - cambios mínimos en forma de `diff`.

## Checklist PR (el autor debe marcar):
- [ ] Enlacé código similar existente (rutas incluidas).
- [ ] Reutilicé módulos/librerías internas cuando fue posible.
- [ ] Evalué librería externa y justifiqué la elección.
- [ ] Añadí o extendí tests sin duplicar fixtures.
- [ ] Mantuve estilo y nombres coherentes con el proyecto.
