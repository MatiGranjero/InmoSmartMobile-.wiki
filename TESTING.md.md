# Estrategia de Calidad y Testing - InmoSmart Mobile (Sprint 2)
 
Este documento detalla la estrategia de pruebas de **InmoSmart Mobile**: pruebas de integración con la API, pruebas funcionales, pruebas automatizadas, accesibilidad y los resultados registrados durante el Sprint 2.
 
El objetivo es verificar las funcionalidades principales de la aplicación, la comunicación con la API REST y la experiencia de uso en dispositivos móviles.
 
## 1. Estrategia y capas de pruebas
 
* **Integración y API (Postman):** validación de los endpoints del backend (Django REST Framework) desplegado en PythonAnywhere para autenticación, turnos, favoritos, perfil y contacto.
* **Funcionales manuales (APK):** navegación, formularios, acciones y mensajes, sobre la aplicación instalada en un dispositivo Android.
* **Automatizadas:** pruebas unitarias (JUnit) y de interfaz (Espresso, con `AccessibilityChecks`).
* **Accesibilidad:** análisis de pantallas con la aplicación Prueba de accesibilidad de Google (Accessibility Scanner), tomando como referencia WCAG 2.2 AA.
* **Seguridad:** verificación de la autenticación con tokens JWT y del acceso a funcionalidades protegidas.
 
## 2. Entorno y herramientas
 
| Elemento | Herramienta o tecnología |
| :--- | :--- |
| Aplicación cliente | InmoSmart Mobile (APK) |
| Sistema operativo | Android |
| Backend | Django REST Framework (PythonAnywhere) |
| Base de datos | MySQL |
| Pruebas de API | Postman |
| Pruebas automatizadas | JUnit y Espresso |
| Accesibilidad | Prueba de accesibilidad (Accessibility Scanner) |
| Autenticación | JWT |
 
## 3. Planilla consolidada de casos de prueba
 
El diseño de los casos, precondiciones, datos, pasos, resultados esperados y evidencias se encuentra en la planilla:
 
**[Planilla de Test Cases - InmoSmart Sprint 2](https://docs.google.com/spreadsheets/d/1rCJHZQB-g4zZsZ-U36eFaELe5WAfWA9jfZoXq8VyGXg/edit?usp=sharing)**
 
## 4. Resumen de casos ejecutados
 
| ID | Caso de prueba | Endpoint / tipo | Resultado |
| :--- | :--- | :--- | :---: |
| TC-INMO-01 | Baja lógica de usuario | POST /api/baja/ | PASS |
| TC-INMO-02 | Rechazo de inicio de sesión de usuario inactivo | POST /api/login/ | PASS |
| TC-INMO-03 | Cancelación de la baja de cuenta | UI | PASS |
| TC-INMO-04 | Registro de nuevo usuario | POST /api/register/ | PASS |
| TC-INMO-05 | Autenticación y generación de JWT | POST /api/login/ | PASS |
| TC-INMO-06 | Creación de turno vinculado a propiedad y usuario | POST /api/mobile/turnos/ | PASS |
| TC-INMO-07 | Alta de relación Propiedad-Favorito | POST /api/mobile/favoritos/ | PASS |
| TC-INMO-08 | Eliminación de relación Propiedad-Favorito | DELETE /api/mobile/favoritos/{id}/ | PASS |
| TC-INMO-09 | Cancelación de turno por ID | DELETE /api/mobile/turnos/{id}/ | PASS |
| TC-INMO-10 | Envío de formulario de contacto | POST /api/contacto/ | PASS |
| TC-INMO-11 | Modificación de datos del perfil | PUT /api/perfil/ | PASS |
 
**Resultado general:** los 11 casos ejecutados fueron aprobados.
 
## 5. Casos de prueba pendientes
 
| ID | Caso de prueba | Resultado esperado | Estado |
| :--- | :--- | :--- | :---: |
| TC-INMO-12 | Prevención de turnos duplicados (mismo usuario, propiedad, fecha y hora) | No se crea el turno y se informa que ya existe | NOT RUN |
| TC-INMO-13 | Carrusel de últimas propiedades en el inicio | Muestra hasta 5 propiedades (ID más alto primero), con indicadores y avance automático (primer cambio a los 4 segundos, luego cada 5) | NOT RUN |
| TC-INMO-14 | Abrir una propiedad desde el carrusel | Se abre el detalle de la propiedad seleccionada | NOT RUN |
| TC-INMO-15 | Íconos de favoritos | El detalle y la lista de favoritos usan el mismo ícono de estrella, y en el detalle refleja si la propiedad es favorita | NOT RUN |
 
## 6. Pruebas automatizadas
 
El repositorio incluye las siguientes pruebas. Su ejecución todavía no tiene un resultado registrado en este documento.
 
| Archivo | Tipo |
| :--- | :--- |
| `ValidadorTest.java` | Unitaria |
| `ApiServiceTest.java` | Unitaria |
| `LoginUiTest.java` | Interfaz (Espresso + accesibilidad) |
 
## 7. Pruebas de accesibilidad
 
Se analizaron distintas pantallas desde un teléfono Android, prestando atención a:
 
* Tamaño y legibilidad de los textos.
* Contraste entre texto y fondo.
* Tamaño de los elementos interactivos.
* Descripción de los componentes visuales.
* Facilidad de interacción con los controles.
 
**[Evidencias: 15 capturas del análisis](https://drive.google.com/drive/folders/1ZfDBS201In0ycQbLMuYlawzsjqviQqct?usp=sharing)**
 
Las capturas son anteriores a los cambios de interfaz del 13/12 (carrusel, íconos de favoritos y ajustes del inicio de sesión), que quedan pendientes de revisión.
 
## 8. Conclusión
 
Durante el Sprint 2 se realizaron pruebas funcionales y de integración sobre las principales funcionalidades, verificando la comunicación entre la aplicación Android y el backend Django, además de una revisión de accesibilidad.
 
Los 11 casos ejecutados fueron aprobados. Quedan para una próxima iteración la prevención de turnos duplicados, la validación de los cambios recientes de interfaz y el registro de los resultados de las pruebas automatizadas.
 