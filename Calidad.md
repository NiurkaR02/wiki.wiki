## 📊 Calidad y Buenas prácticas
 
Este documento define los estándares de calidad que seguimos para mantener el código **legible, consistente, testeable y fácil de evolucionar**, apoyándonos en reglas comunes de SonarQube y buenas prácticas del equipo.
 
 
### 🎯 Objetivos de Calidad
 
*Llena la siguiente tabla con los valores definidas en el sonar*
 
 
**Metricas de sonar**
 
| Métrica | Objetivo |
|---|---|
| Bugs | **0** bugs críticos/bloqueantes |
| Security Hotspots | **0** |
| Code Smells | 🔴 Critical  **0** - 🟠 Major **0 ≤ 10% del total** - 🟡 Minor **0  ≤ 25% del total** - 🔵 Info **Sin límite**
| Duplicación | **< 3%**|
| Cobertura (Coverage) | **>= 80%**
 
> **no agregar deuda nueva**. Si ya existe, la reducimos por partes.
 
 
## ✅ Reglas y prácticas comunes de Sonar
 
*Con finalidad de mantener o mejorar la calidad del código, especifica en el siguiente contenido los estándares que ayudan a mantener el código limpio, legible y que cumplan con las reglas del sonar, puedes agregar o eliminar cointenido del siguiente ejemplo:*
 
### 1) Duplicación
**Evitar:** bloques repetidos (validaciones, mapeos, formateos, lógica de UI repetida).  
**Preferir:**
- `utils/` o `shared/` con helpers puros
- funciones reutilizables por dominio
- componentes UI reutilizables
 
**Ejemplos de refactor típico**
- “Si esto se repite en 3+ lugares” → extraer a helper/servicio.
- “Si cambia por contexto” → estrategia (`strategy pattern`) o función parametrizada.
 
---
 
### 2) Responsabilidad única (SRP)
**Evitar:** componentes gigantes con lógica de negocio + UI + integración.  
**Preferir:**
 
componentes unicos divididos en sus funcionalidades:
 
- IU (User Interface) solo coordina
- CC (Cross components)
- DM (data manager) concentra reglas del negocio
 
---
 
### 3) Complejidad ciclomática y métodos largos
**Recomendación:**
- funciones pequeñas
- extraer condiciones a helpers con nombres claros
 
**Guías rápidas**
- Función > ~40-60 líneas → refactorizar
- `if/else` anidados → early returns o extraer condiciones
 
---
 
### 4) Null safety / defensivo
**Evitar:** `any`, null checks tarde, accesos sin optional chaining.  
**Preferir:**
- tipos estrictos
- `unknown` + type guards
- `?.` y `??` con intención
 
---
 
### 5) Logs y errores
**Evitar:** `console.log`.  
**Preferir:**
- logger central
- errores tipados
- mensajes consistentes
 
---
 
## 🧱 Estándar de capas: DM / CC / IU
*
 
### ✅ Principios por capa
 
#### DM (Dominio)
- ✅ **Puro**: sin dependencias de UI, sin HTTP directo, sin framework.
- ✅ Funciones determinísticas (mismo input → mismo output).
- ✅ Modelos y reglas en un solo lugar.
 
**DM NO debe:**
- acceder a servicios HTTP
- tocar almacenamiento local
 
#### CC (Coordinación)
- ✅ llama servicios externos
- ✅ maneja side effects
- ✅ arma el flujo (ej. validación → llamada → mapping → estado)
 
**CC NO debe:**
- tener lógica compleja de UI
- replicar reglas del dominio
 
#### IU (UI)
- ✅ presenta información
- ✅ coordina interacción (eventos)
- ✅ delega lógica a CC/DM
 
**IU NO debe:**
- duplicar reglas de validación
- hacer transformaciones pesadas
- “inventarse” lógica del negocio
 
---
 
## 🧠 Sugerencias de código para mantener calidad
 
### Helpers puros para validaciones (reduce duplicación)
#
 
```ts
// dm/dm-user-validation.rules.ts
export function isValidDocument(doc: string): boolean {
  return /^[0-9]{6,12}$/.test(doc);
}
```
 
Tipos estrictos (reduce bugs y smells)
✅ Preferir:
unknown + type guards
Record<string, T>
Readonly<>
as const para enums internos
❌ Evitar:
any
casteos sin necesidad
 
# 🗂️ Estándares de Organización Global (Constantes, Utils y Storage)
 
Para mantener consistencia, evitar duplicación y facilitar mantenimiento, el proyecto define reglas obligatorias sobre archivos globales compartidos.
 
---
 
## 📌 1️⃣ Constantes Globales
 
### 🎯 Objetivo
Evitar strings mágicos, valores duplicados y configuraciones dispersas.
 
### 📁 Ubicación recomendada
 
 
### ✅ Reglas
 
- Toda constante reutilizable debe vivir en `utils/constants/`(*Define aqui la carpeta donde usan las contantes globales*)
 
- No declarar strings mágicos dentro de componentes
 
- No repetir nombres de rutas, keys o códigos de error
 
- Agrupar constantes por responsabilidad
 
---
 
### ✅ Ejemplo correcto
 
```js
 
// utils/constants.js
 
export const SESSION_KEYS = {
 
  USER: 'app_user',
 
  TOKEN: 'app_token',
 
  USER_ROLE: 'app_user_role'
 
} as const;
```
 
✅ Reglas Obligatorias
 
❗ Nunca usar sessionStorage directamente en IU, CC o DM.
❗ Toda key debe declararse en constants.js.
❗ El acceso debe hacerse mediante un servicio centralizado.
❗ Si se crea una nueva key, debe agregarse en el archivo correspondiente.
❗ Las keys deben tener prefijo del proyecto (app_).
❗ Clean Code  
❗ Principios SOLID  
❗ Separación lógica/UI  
❗ No dependencias circulares  
❗ Reutilización antes de crear componente  
 
 
 
*Define aqui la estructura manejada en tu proyecto*
 
Estructura recomendada
src/
  app/
    core/
      utils/
        session-storage.service.js
        constants.js
 
## 19. Sugerencias
 
 
Las Cells deben asegurar buenas prácticas de rendimiento:
 
 
- Lazy loading cuando aplique
- Evitar renders innecesarios
- Minimizar dependencias
- Optimización de bundle
- Uso eficiente de servicios
 
 
Se debe considerar impacto en:
- tiempo de carga
- renderizado
- consumo de recursos
 
 
---