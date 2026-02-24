🏗️ Flujo de Trabajo Diario
 
Para mantener el estandar, sigue este flujo para cada tarea:
 
*Especifica los pasos que debiste cumplir antes de hacer un despliegue*
 
Ejemplo:
 
Paso A: Crear una Rama
# Formato: feature/[JIRA-ID]-[descripcion-breve]
git checkout -b feature/PROY-123-login-biometrico
Paso B: Desarroll
Paso C: Validaciones de Calidad
Antes de subir código, es obligatorio que estos comandos pasen sin errores:
 
 
# Ejecutar el linter (valida JSDoc y estilos)
npm run lint
 
# Ejecutar los tests unitarios
npm test
 
 
# ✅ Definition of Done (DoD)
 
Para marcar una tarea como **DONE**, debe cumplir:
 
1. [ ] Código revisado por 2 pares.
2. [ ] Tests unitarios pasando con > 80% coverage.
3. [ ] Wiki y README de la Cell actualizados.
 
 
- Código funcional
- Tests unitarios
- PR aprobado
- Documentación actualizada
- Sin vulnerabilidades
- Build pasa
- Deploy QA OK
 
## 🔀 Control de Versiones del Documento
 
*Ejemplo del cotrol de versiones*
 
 
| Versión | Fecha | Autor | Descripción del cambio |
|--------|------|------|-----------------------|
| 1.0 | | | Creación documento |
| 1.1 | | | Actualización técnica |
| 1.2 | | | Ajustes post QA |
 
 
Este historial permite mantener trazabilidad de cambios en el documento de entrega.
 
### Ambientes
 
*Describe los ambientes que se usan en tu proyecto*
 
| Ambiente | Uso |
|----------|----|
Dev | Desarrollo |
QA | Validación |
Prod | Producción |