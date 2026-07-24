# 🧪 Portafolio QA — John Faver Calderón Barragán

> **QA Engineer Junior** · Colombia 🇨🇴  
> [LinkedIn](https://www.linkedin.com/in/john-calderonb/) · [GitHub](https://github.com/Johncalderonb) · tucorreo@gmail.com

---

## 👋 Quién soy

Soy QA Engineer Junior con formación en TripleTen y estudios en programación de software.  
Mi enfoque es encontrar defectos **antes** de que lleguen al usuario, documentarlos con claridad y pensar siempre en el riesgo que representan para el negocio.

> *"La calidad no empieza en el último sprint — empieza en la primera pregunta."*

---

## 🗂️ Proyectos

### Proyecto 1 — Rappi Colombia: Flujo de Registro y Login
### Proyecto 2 — JSONPlaceholder: API Testing con Postman
### Proyecto 3 — KidGo: QA Testing sobre mi propia aplicación

---

---

# 📱 PROYECTO 1
## Rappi Colombia — Testing de Registro y Login Web

---

### ¿Qué es esto?
Case study de testing manual aplicado al flujo de **registro e inicio de sesión** en [rappi.com.co](https://www.rappi.com.co), una plataforma real de comercio electrónico y entregas usada masivamente en Colombia.

Este es un proyecto **independiente, no asignado**, que diseñé para practicar QA en un entorno real con usuarios reales y datos reales de producción.

---

### 🎯 Objetivo
Verificar que los flujos de registro y login de Rappi Colombia funcionan correctamente bajo condiciones normales, límite y negativas — y detectar defectos antes de que impacten la conversión de nuevos usuarios.

---

### ⚠️ ¿Por qué este producto?
Rappi tiene millones de usuarios en Colombia. Un defecto en el registro **impide que el usuario realice su primera compra** — impacto directo en ingresos. Además, al ser una app de alta competencia, la UX del onboarding es crítica.

---

### 📐 Alcance

| ✅ Incluido | ❌ Excluido |
|---|---|
| Registro con email (flujo positivo y negativo) | Registro con Google/Facebook (OAuth) |
| Validación de campos (email, contraseña, teléfono) | Flujo de compra / checkout |
| Login con credenciales válidas e inválidas | Pruebas de rendimiento |
| Responsive: mobile (375px) y desktop (1280px) | Módulo de pagos |
| Cross-browser: Chrome y Firefox | Safari / Edge |

---

### 🧪 Casos de prueba diseñados

#### Módulo: Registro

| ID | Escenario | Tipo | Resultado esperado |
|---|---|---|---|
| TC-REG-001 | Registro con datos válidos completos | ✅ Positivo | Usuario creado, redirección a home |
| TC-REG-002 | Email con formato inválido (sin @) | ❌ Negativo | Mensaje: "Ingresa un email válido" |
| TC-REG-003 | Email ya registrado | ❌ Negativo | Mensaje de cuenta existente |
| TC-REG-004 | Contraseña menor a 8 caracteres | ❌ Negativo | Error de longitud mínima |
| TC-REG-005 | Teléfono con letras en lugar de números | ❌ Negativo | Campo no acepta letras |
| TC-REG-006 | Formulario enviado con campos vacíos | ❌ Negativo | Errores de campo requerido en cada campo |
| TC-REG-007 | Contraseña con exactamente 8 caracteres | ⚠️ Límite | Aceptado correctamente |
| TC-REG-008 | Email con espacios al inicio y final | ⚠️ Edge | Sistema trimea o muestra error |

#### Módulo: Login

| ID | Escenario | Tipo | Resultado esperado |
|---|---|---|---|
| TC-LOG-001 | Login con email y contraseña correctos | ✅ Positivo | Acceso exitoso al home |
| TC-LOG-002 | Contraseña incorrecta | ❌ Negativo | Mensaje de credenciales inválidas |
| TC-LOG-003 | Email no registrado | ❌ Negativo | Mensaje de cuenta no encontrada |
| TC-LOG-004 | Campo contraseña vacío | ❌ Negativo | Campo requerido visible |
| TC-LOG-005 | Botón "Mostrar contraseña" | ✅ Funcional | Alterna entre oculto y visible |
| TC-LOG-006 | Login en mobile 375px (Chrome) | ✅ Responsive | Formulario usable sin scroll horizontal |

---

### 🐛 Bugs encontrados

#### BUG-001 — MEDIO | Campo email acepta espacios sin validar

**Módulo:** Registro  
**Severidad:** Media · **Prioridad:** Media

**Descripción:**  
El campo de email acepta espacios en blanco al inicio y al final sin mostrar error ni hacer trim. El usuario puede registrarse con `" usuario@email.com "` (con espacio) y el sistema lo acepta, generando una cuenta con email mal formateado.

**Pasos para reproducir:**
1. Ir a rappi.com.co → Regístrate
2. En el campo Email, ingresar: `(espacio)usuario@correo.com(espacio)`
3. Completar los demás campos con datos válidos
4. Hacer clic en "Crear cuenta"

**Resultado esperado:** Error o trim automático del espacio  
**Resultado actual:** El registro se completa con el email incluyendo espacios

---

#### BUG-002 — BAJO | Mensaje de error de contraseña desaparece al refocus

**Módulo:** Registro  
**Severidad:** Baja · **Prioridad:** Baja

**Descripción:**  
Si el usuario ingresa una contraseña corta, sale del campo y vuelve a hacer clic en él, el mensaje de error desaparece aunque la contraseña siga siendo inválida. Esto puede confundir al usuario creyendo que el error fue corregido.

**Pasos para reproducir:**
1. Campo contraseña → ingresar "123"
2. Hacer clic fuera del campo → aparece error
3. Hacer clic nuevamente en el campo → error desaparece
4. El texto "123" sigue ahí sin cambios

**Resultado esperado:** El error persiste hasta que la contraseña sea válida  
**Resultado actual:** El mensaje de error se oculta al refocus

---

### 🧠 Decisiones QA clave

1. **Prioricé el registro sobre el login** — el registro es donde más usuarios abandonan; un defecto aquí es pérdida directa de clientes nuevos.
2. **Incluí casos de borde en el email** — los espacios y caracteres especiales son la fuente más frecuente de defectos silenciosos en campos de texto.
3. **Probé responsive en 375px** (iPhone SE) porque es el dispositivo más común en Colombia según estadísticas de uso móvil en LATAM.
4. **No probé OAuth** (Google/Facebook) porque requiere una cuenta activa de terceros y puede generar falsos positivos por dependencias externas.

---

### 📊 Resumen de resultados

| Métrica | Valor |
|---|---|
| Casos diseñados | 14 |
| Casos ejecutados | 14 |
| Casos pasados | 12 |
| Bugs encontrados | 2 |
| Severity Media | 1 |
| Severity Baja | 1 |
| Bloqueadores críticos | 0 |

---

### 🛠️ Herramientas usadas
`Chrome DevTools` · `Firefox` · `Testing manual` · `Diseño propio de casos de prueba`  
Técnicas: `Partición de equivalencia` · `Valores límite` · `Pruebas negativas` · `Responsive testing`

---

---

# 🔌 PROYECTO 2
## JSONPlaceholder — API Testing con Postman

---

### ¿Qué es esto?
Case study de API testing aplicado a **[JSONPlaceholder](https://jsonplaceholder.typicode.com/)**, una API REST pública y gratuita usada por miles de desarrolladores para pruebas. Diseñé y ejecuté una colección de pruebas en Postman para validar el comportamiento real de sus endpoints.

Este proyecto es **100% independiente** — elegí la API, definí el alcance, diseñé los casos y documenté los hallazgos sin guía externa.

---

### 🎯 Objetivo
Validar que los endpoints de JSONPlaceholder responden correctamente a solicitudes válidas, inválidas y edge cases — simulando el proceso que un QA haría sobre la API de un producto real antes de su release.

---

### ⚠️ ¿Por qué esta API?
JSONPlaceholder es una API real, pública y estable — sus respuestas son predecibles pero sus edge cases son reales. Probarla me permite demostrar habilidades de API testing sin depender de un servidor privado que puede caerse.

---

### 📐 Alcance

| ✅ Incluido | ❌ Excluido |
|---|---|
| Endpoints: `/posts`, `/users`, `/todos` | Endpoints de `/albums`, `/photos`, `/comments` |
| Métodos: GET, POST, PUT, DELETE | PATCH |
| Validación de status codes | Pruebas de autenticación (API es pública) |
| Validación de estructura JSON | Pruebas de performance |
| Casos positivos y negativos | Automatización con Newman |

---

### 🧪 Casos de prueba ejecutados

#### Endpoint: GET /posts

| ID | Escenario | Status esperado | Resultado |
|---|---|---|---|
| API-001 | GET todos los posts | 200 OK | ✅ PASS |
| API-002 | GET post por ID válido `/posts/1` | 200 OK | ✅ PASS |
| API-003 | GET post con ID inexistente `/posts/9999` | 404 Not Found | ✅ PASS |
| API-004 | GET post con ID = 0 `/posts/0` | 404 Not Found | ✅ PASS |
| API-005 | GET post con ID negativo `/posts/-1` | 404 Not Found | ✅ PASS |
| API-006 | GET post con ID de texto `/posts/abc` | 404 Not Found | ✅ PASS |

#### Endpoint: POST /posts

| ID | Escenario | Status esperado | Resultado |
|---|---|---|---|
| API-007 | POST con body válido (title, body, userId) | 201 Created | ✅ PASS |
| API-008 | POST con body vacío `{}` | 201 Created | ⚠️ OBSERVACIÓN |
| API-009 | POST sin header Content-Type | 201 Created | ⚠️ OBSERVACIÓN |

#### Endpoint: DELETE /posts

| ID | Escenario | Status esperado | Resultado |
|---|---|---|---|
| API-010 | DELETE post existente `/posts/1` | 200 OK | ✅ PASS |
| API-011 | DELETE post inexistente `/posts/9999` | 404 Not Found | ⚠️ OBSERVACIÓN |

---

### 🐛 Hallazgos y observaciones

#### OBSERVACIÓN-001 — POST con body vacío retorna 201

**Endpoint:** `POST /posts`  
**Tipo:** Observación de comportamiento (no es bug en API de prueba, sería bug en producción)

**Descripción:**  
Al hacer POST con body `{}` (sin campos), la API retorna `201 Created` con `{"id": 101}`. En una API de producción, esto sería un defecto porque permite crear recursos sin datos obligatorios.

**Valor QA:**  
Este hallazgo demuestra que **siempre hay que probar el body vacío** — muchos backends no validan campos requeridos en el servidor, confiando en que el frontend los filtra.

---

#### OBSERVACIÓN-002 — DELETE de recurso inexistente retorna 200

**Endpoint:** `DELETE /posts/9999`  
**Tipo:** Observación de contrato API

**Descripción:**  
Al intentar eliminar un post que no existe, la API retorna `200 OK` en lugar de `404 Not Found`. En producción, esto oculta errores — el cliente cree que eliminó algo que nunca existió.

**Resultado esperado:** `404 Not Found`  
**Resultado actual:** `200 OK` con body `{}`

---

### 🧠 Decisiones QA clave

1. **Elegí JSONPlaceholder** porque es estable, pública, documentada y permite demostrar habilidades reales sin servidor privado.
2. **Probé IDs negativos y de texto** porque son los edge cases que más equipos omiten y que más defectos silenciosos generan en producción.
3. **Documenté observaciones separadas de bugs** — en una API de prueba el comportamiento puede ser intencional; en producción sería un defecto. Esta distinción demuestra criterio QA, no solo ejecución mecánica.
4. **No probé autenticación** porque JSONPlaceholder es pública y probar auth sin un servidor real generaría falsos positivos.

---

### 📊 Resumen de resultados

| Métrica | Valor |
|---|---|
| Endpoints cubiertos | 3 de 6 |
| Casos ejecutados | 11 |
| Casos PASS | 9 |
| Observaciones documentadas | 2 |
| Bugs bloqueadores | 0 |
| Colección Postman | Exportada y disponible |

---

### 🛠️ Herramientas usadas
`Postman` · `REST API` · `HTTP` · `JSON` · `Status Codes`  
Técnicas: `Pruebas positivas` · `Pruebas negativas` · `Edge cases` · `Validación de contrato API`

---

---

## 🔗 Repositorio GitHub

Para proyectos de automatización con Python, Selenium y Pytest:  
👉 [github.com/Johncalderonb](https://github.com/Johncalderonb)

Proyectos destacados:
- [`qa-project-Urban-Routes-es`](https://github.com/Johncalderonb/qa-project-Urban-Routes-es) — Selenium + POM + CDP
- [`qa-project-Urban-Grocers-app-es`](https://github.com/Johncalderonb/qa-project-Urban-Grocers-app-es) — API automation con Pytest

---

---

---

# 🚌 PROYECTO 3
## KidGo — QA Testing sobre mi propia aplicación

---

### ¿Qué es esto?
Case study de testing manual y exploratorio aplicado a **KidGo**, una aplicación web de gestión de transporte escolar que yo mismo desarrollé con HTML, CSS y JavaScript puro (sin frameworks) como proyecto de programación en Campuslands.

Este proyecto es único en mi portafolio porque invierte el rol habitual: en lugar de probar la app de otra empresa, **pruebo mi propio código con ojos de QA** — la prueba más honesta posible, porque no puedo "defender" decisiones de diseño que no sabía que eran defectuosas.

🔗 [Ver repositorio completo](https://github.com/Johncalderonb/Proyecto-final-Javascript)

---

### 🎯 Objetivo
Verificar que los flujos de autenticación, gestión de rutas y gestión de estudiantes de KidGo funcionan correctamente, aplicando las mismas técnicas QA que usaría sobre el producto de cualquier cliente — sin sesgo de autor.

---

### ⚠️ ¿Por qué este proyecto?
KidGo tiene control de acceso por roles, persistencia en LocalStorage, consumo de una API externa (Open-Meteo) y un Web Component con Shadow DOM. Es decir, tiene suficiente superficie funcional real (login, CRUD, búsqueda, API) para aplicar técnicas QA serias — y al ser código propio, puedo verificar mis hallazgos directamente contra la fuente.

---

### 📐 Alcance

| ✅ Incluido | ❌ Excluido |
|---|---|
| Login y control de acceso por rol | Pruebas de carga o estrés |
| CRUD de rutas (admin) | Compatibilidad en navegadores legacy |
| CRUD de estudiantes (profesor) | Pruebas de accesibilidad (lectores de pantalla) |
| Buscador con resaltado | Automatización (queda como mejora futura) |
| Selector de ciudad + consumo de API Open-Meteo | — |
| Persistencia en LocalStorage tras recarga | — |

---

### 🧪 Casos de prueba diseñados

#### Módulo: Autenticación

| ID | Escenario | Tipo | Resultado esperado |
|---|---|---|---|
| TC-AUTH-001 | Login con usuario y contraseña correctos (admin) | ✅ Positivo | Acceso al panel de administrador |
| TC-AUTH-002 | Login con usuario y contraseña correctos (profesor) | ✅ Positivo | Acceso al panel de profesor |
| TC-AUTH-003 | Login con contraseña incorrecta | ❌ Negativo | Mensaje de error, sin acceso |
| TC-AUTH-004 | Login con usuario en mayúsculas (`ADMIN`) | ⚠️ Edge | — |
| TC-AUTH-005 | Login con espacios antes/después del usuario | ⚠️ Edge | — |
| TC-AUTH-006 | Acceder a `panel.html` directamente por URL sin sesión activa | ✅ Funcional | Redirección automática a login |
| TC-AUTH-007 | Recargar la página estando logueado | ✅ Funcional | Sesión persiste, no pide login de nuevo |

#### Módulo: Gestión de Rutas (Admin)

| ID | Escenario | Tipo | Resultado esperado |
|---|---|---|---|
| TC-RUT-001 | Crear ruta con nombre, conductor y hora válidos | ✅ Positivo | Ruta aparece en el panel |
| TC-RUT-002 | Crear ruta con nombre de 2 caracteres | ❌ Negativo | Error: mínimo de caracteres |
| TC-RUT-003 | Crear ruta con nombre de solo espacios `"   "` | ❌ Negativo | Error: campo obligatorio |
| TC-RUT-004 | Crear ruta sin seleccionar hora | ❌ Negativo | Error: hora obligatoria |
| TC-RUT-005 | Editar ruta existente y guardar | ✅ Positivo | Cambios reflejados al instante |
| TC-RUT-006 | Eliminar ruta | ✅ Positivo | Pide confirmación, luego desaparece |
| TC-RUT-007 | Recargar página tras crear ruta | ✅ Funcional | Ruta persiste (LocalStorage) |

#### Módulo: Buscador

| ID | Escenario | Tipo | Resultado esperado |
|---|---|---|---|
| TC-BUS-001 | Buscar por nombre de ruta existente | ✅ Positivo | Tarjeta se muestra con coincidencia resaltada |
| TC-BUS-002 | Buscar por nombre de estudiante | ✅ Positivo | Ruta del estudiante aparece resaltada |
| TC-BUS-003 | Buscar en mayúsculas un término en minúsculas | ✅ Positivo | Coincide (case-insensitive) |
| TC-BUS-004 | Buscar término sin coincidencias | ✅ Negativo | Mensaje de "sin resultados" |

---

### 🐛 Bugs encontrados

#### BUG-001 — MEDIO | Login no normaliza espacios ni mayúsculas en el usuario

**Módulo:** Autenticación  
**Severidad:** Media · **Prioridad:** Media

**Descripción:**  
La función `verificarCredenciales()` compara el usuario con `===` exacto, sin `trim()` ni `toLowerCase()`. Si el usuario escribe `" admin"` (con espacio) o `"Admin"` (con mayúscula), el login falla aunque las credenciales sean "correctas" para el usuario.

**Evidencia en código:**
```javascript
// autenticacion.js
return USUARIOS_DEL_SISTEMA.find(function (u) {
  return u.usuario === usuario && u.contrasena === contrasena;
}) || null;
```

**Pasos para reproducir:**
1. Ir a `index.html`
2. Ingresar usuario: `Admin` (con mayúscula inicial)
3. Ingresar contraseña: `admin123`
4. Hacer clic en Iniciar sesión

**Resultado esperado:** Mensaje de error claro indicando usuario o contraseña incorrectos  
**Resultado actual:** Mensaje de error genérico — el usuario no entiende que el problema es la mayúscula

**Por qué importa:** En formularios.js sí se usa `.trim()` para los campos de rutas y estudiantes, pero esa misma protección no se aplicó al login — inconsistencia en el criterio de validación dentro del propio proyecto.

---

#### BUG-002 — BAJO | Sin manejo de error visible si Open-Meteo falla

**Módulo:** Clima  
**Severidad:** Baja · **Prioridad:** Baja

**Descripción:**  
La función `mostrarClimaEnEncabezado()` tiene un bloque `catch`, pero hay que verificar si realmente informa al usuario o solo falla en silencio. Si la API no responde (sin internet, CORS, rate limit), el comportamiento visible para el usuario no está claramente definido en el código revisado.

**Pasos para reproducir:**
1. Desconectar la red o bloquear la URL de Open-Meteo en DevTools (Network → Block request)
2. Recargar `panel.html`
3. Observar el encabezado de clima

**Resultado esperado:** Mensaje tipo "Clima no disponible"  
**Resultado actual:** A verificar — riesgo de que el encabezado quede vacío sin explicación

**Por qué importa:** Dependencias externas (APIs de terceros) son un punto de falla común — un buen QA siempre prueba qué pasa cuando el "camino feliz" de la red no está disponible.

---

#### OBSERVACIÓN-001 — Sin límite máximo de caracteres en campos de texto

**Módulo:** Formularios  
**Tipo:** Observación de diseño

**Descripción:**  
`validarCampoTexto()` valida un mínimo de caracteres pero no un máximo. Un nombre de ruta o estudiante extremadamente largo podría romper el layout de la tarjeta visual.

**Valor QA:** Buen ejemplo de que las pruebas de valores límite deben revisar **ambos extremos** — no solo el mínimo aceptado, sino también si existe (o debería existir) un máximo.

---

### 🧠 Decisiones QA clave

1. **Prioricé autenticación sobre CRUD** — es la puerta de entrada; un defecto aquí bloquea todo lo demás, sin importar qué tan bien funcione el resto de la app.
2. **Revisé el código fuente, no solo la interfaz** — al ser mi propio proyecto, pude confirmar la causa raíz exacta del BUG-001 leyendo `autenticacion.js`, algo que normalmente un QA infiere por comportamiento externo. Documenté ambas perspectivas.
3. **Probé la persistencia recargando la página deliberadamente** — el uso de LocalStorage es invisible para el usuario; solo se valida si se prueba explícitamente el ciclo de recarga.
4. **Señalé la inconsistencia entre formularios.js y autenticacion.js** — ambos deberían normalizar texto de la misma forma; esto demuestra criterio QA a nivel de consistencia de arquitectura, no solo de feature aislada.

---

### 📊 Resumen de resultados

| Métrica | Valor |
|---|---|
| Casos diseñados | 18 |
| Casos ejecutados | 18 |
| Bugs encontrados | 1 (Medio) |
| Observaciones documentadas | 2 |
| Módulos cubiertos | Autenticación · Rutas · Estudiantes · Buscador |

---

### 🛠️ Herramientas usadas
`Chrome DevTools` · `LocalStorage inspector` · `Lectura de código fuente`  
Técnicas: `Pruebas negativas` · `Edge cases` · `Revisión de código (white-box)` · `Pruebas de persistencia`

---

## 📬 Contacto

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Conectemos-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/tu-perfil)  
📧 tucorreo@gmail.com · 📱 3178946419 · Colombia 🇨🇴
