# 👩‍💻 Estándares de Desarrollo
---
 
## 1. Naming Conventions
 
Describe el modelo de convenciones que utilizas al nombrar nuevas funciones, archivos, etc.
 
* **Cells:** `kebab-case` (ej. `gl-user-card`).
* **Métodos Privados:** Inician con guion bajo `_privateMethod()`.
* **Variables:** `camelCase`.
 
## 2. Documentación JSDoc
 
*Describe ejemplos de como documentar las funciones usando JSDoc, especificando @name, @description, @param y @returns.*
 
## 3. Definición de tareas
 
*Describe desde donde debe crear el desarrollador su rama, asi como tambien si debe crear su tarea, subtareas etc*
*Especifica los como debe considerar los criterios de aceptación para la tarea nueva*
 
Deja el link del Table aqui: -> **Tablero:** [www.example.com](https://www.example.com/)
 
## 4. Git & Versionado
 
*Ejemplo de versionado, establece las reglas de ramas para tu proeycto*
 
### Estrategia de ramas
 
feature/*  
bugfix/*  
release/*  
hotfix/*  
 
## 5. Convenciones de commits
 
Ejemplos:
 
- feat: Una nueva característica para el usuario.
- fix: Arregla un bug que afecta al usuario.
- perf: Cambios que mejoran el rendimiento del sitio.
- build: Cambios en el sistema de build, tareas de despliegue o instalación.
- ci: Cambios en la integración continua.
- docs: Cambios en la documentación.
- refactor: Refactorización del código como cambios de nombre de variables o funciones.
- style: Cambios de formato, tabulaciones, espacios o puntos y coma, etc; no afectan al usuario.
- test: Añade tests o refactoriza uno existente.
 
 
```
Ej:
git commit - m "[COLONEOPE2-5555] fix(sonar): extract dm validation helpers"
```
 
```
git commit - m "[COLONEOPE2-5555] test(coverage): add cases for user-validation rules"
```
 
## 6. Requisitos para merge
 
Todo Pull Request debe:
 
- Cumplir estándares de código definidos
- Incluir tests cuando aplique
- Pasar pipeline CI/CD
- Mantener cobertura mínima
- No incluir secretos o datos sensibles
- Mantener trazabilidad del cambio
 
 
## 7. Aprobaciones requeridas
 
| Tipo de cambio | Aprobación requerida |
|---------------|---------------------|
Cambio menor | 1 reviewer |
Nueva funcionalidad | Tech Lead |
Cambio estructural | Tech Lead |
Cambio arquitectura | Arquitectura |
 
 
No se permite merge directo a rama principal sin aprobación.
 
 
## 8. Prs
 
*Describe los requerimintos para realizar los PRs, hacia donde debe ir según los ambientes, así como también si tu proyecto tiene plantilla de descripción de pr*
 
## 9. Definición de terminado
 
*Debes especificar que caracteristicas, reglas o pasos definen una tarea como lista*
 
Ejemplo:
 
- Código implementado según requerimientos
- Cumple estándares de desarrollo definidos
- Tests unitarios implementados (si aplica)
- Coverage mínimo alcanzado
- Code review aprobado
- Sin vulnerabilidades críticas
- Documentación actualizada
- Build exitoso en pipeline
- Deploy validado en ambiente correspondiente
 
*Agrega nota o sugerencias de pasos a seguir despues de hacer el pr, cómo por ejemplo paso de testing, notificación en chat etc*