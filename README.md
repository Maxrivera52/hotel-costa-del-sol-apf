# Hotel Wyndham Costa del Sol Chiclayo - Proyecto Final

## Proyecto Final - Desarrollo Web Integrado
**Curso:** Desarrollo Web Integrado (1000005154)  
**Docente:** Mtro. Ing. César Augusto Cárdenas Latorre  
**Ciclo:** 2026 - Ciclo 2 Agosto (Perú) — Universidad Tecnológica del Perú (UTP)

### Integrantes del Equipo:
1. **Miguel Ángel Suárez Perdomo** — Código: `U23246385` (`Miguelperdom543@gmail.com`) — *Backend & Frontend*
2. **Neo Injante Ventura Lorenzo** — Código: `U23245533` (`nventtura420@gmail.com`) — *Frontend & Diseño UI*
3. **Max Joel Rivera Morán** — Código: `U22242437` (`maxrivera938@gmail.com`) — *Backend, Database & Arquitectura*

---

## 1. Arquitectura y Principios Aplicados (APF3 - 70%)
- **Patrón de Arquitectura MVC:**
  - **Modelo:** Entidades DTO (`UsuarioDTO`, `TipoHabitacionDTO`, `HabitacionDTO`, `ReservaDTO`, `CotizacionDTO`, `EstanciaDTO`, `PagoDTO`, `AuditoriaDTO`) y Servicios de Negocio (`AuthService`, `HabitacionService`, `ReservaService`, `RecepcionService`, `ExcelExportService`).
  - **Vista:** Plantillas y vistas Facelets (`.xhtml`) con Bootstrap 5.3 (`index.xhtml`, `login.xhtml`, `habitaciones.xhtml`, `reservas.xhtml`, `recepcion.xhtml`).
  - **Controlador:** `FacesServlet` + Managed Beans (`LoginBean`, `HabitacionBean`, `ReservaBean`, `RecepcionBean`) + `SecurityFilter`.
- **Patrón DAO y Principios SOLID:**
  - **S (Single Responsibility):** Separación estricta entre acceso a datos (`DAO`), reglas de negocio (`Service`), exportación de reportes (`ExcelExportService`) y presentación (`Bean`).
  - **O / I / D (Open-Closed, Interface Segregation, Dependency Inversion):** Uso de contratos `IHabitacionDAO`, `IReservaDAO` e `IReporteExportService` inyectados por constructor para desacoplar la lógica y facilitar pruebas unitarias.
- **Desarrollo Guiado por Pruebas (TDD):**
  - Suite de pruebas unitarias automatizadas con **JUnit 5** y **Mockito** (`PasswordEncoderTest`, `HabitacionServiceTest`, `ReservaServiceTest`, `RecepcionServiceTest`, `ExcelExportServiceTest`).
- **Seguridad:**
  - Hashing criptográfico de contraseñas con **BCrypt** (factor de costo 12).
  - Control de acceso basado en roles (**RBAC**: `ROLE_ADMIN`, `ROLE_RECEPCION`, `ROLE_CLIENTE`) y cabeceras HTTP de seguridad OWASP en `SecurityFilter`.
  - Prevención de inyección SQL mediante `PreparedStatement` y bitácora en `AuditoriaDAO`.

---

## 2. Uso de Recursos y Librerías Java (Sección 3 del Informe)
1. **3.1. Google Guava (`com.google.guava:guava:33.1.0-jre`):**
   - `Preconditions.checkNotNull` y `Preconditions.checkArgument` para validaciones defensivas de negocio y seguridad.
   - `CacheBuilder` en `HabitacionService` para caché en memoria del catálogo de tipos de habitación.
   - `ImmutableList`, `ImmutableMap` e `ImmutableSet` para proteger colecciones frente a mutaciones externas.
2. **3.2. Apache POI (`org.apache.poi:poi-ooxml:5.2.5`):**
   - Generación de libros Microsoft Excel (`.xlsx`) en `ExcelExportService` (`XSSFWorkbook`) para exportar el **Inventario de Habitaciones** y el **Reporte Consolidado de Reservas e Ingresos**.
3. **3.3. Apache Commons (`commons-lang3:3.14.0` y `commons-collections4:4.4`):**
   - `StringUtils` para normalización y sanitización de cadenas de entrada.
   - `RandomStringUtils` para generación de códigos únicos de reserva (`WYN-2026-XXXXXX`).
   - `CollectionUtils` para validación segura de colecciones.
4. **3.4. Logback (`ch.qos.logback:logback-classic:1.5.3` + `slf4j-api:2.0.12`):**
   - Registro estructurado de eventos operativos, errores SQL y trazas de auditoría en consola y archivo rotativo (`logs/hotel-costa-del-sol-apf2.log`) configurado en `src/main/resources/logback.xml`.

---

## 3. Evolución del Alcance Funcional (40% -> 70% -> 100%)
- **Alcance APF2 (40%):** Login con BCrypt, Dashboard KPI e Inventario de Habitaciones.
- **Alcance APF3 (70%):**
  - Cotizador dinámico de estancias y registro/cancelación de Reservas (`reservas.xhtml`).
  - Operaciones de Recepción: verificación de pagos, check-in con asignación de habitación y check-out con liquidación de consumos (`recepcion.xhtml`).
  - Exportación de reportes en Excel (`.xlsx`) con Apache POI y bitácora de auditoría de seguridad.
- **Entrega final:**
  - Portal público: paquetes (`paquetes.xhtml`), restaurante (`restaurante.xhtml`), servicios (`servicios.xhtml`), acerca (`acerca.xhtml`) y contacto (`contacto.xhtml`).
  - Registro y perfil de clientes (`registro.xhtml`, `perfil.xhtml`) y gestión de usuarios (`usuarios.xhtml`).
  - Reportes de ocupación e ingresos (`reportes.xhtml`) y comprobantes de pago en PDF (`ComprobantePdfService`).
  - Manejo centralizado de errores y de sesión expirada (`error.xhtml`, `acceso-denegado.xhtml`).
  - Despliegue con Docker (`Dockerfile`, `railway.toml`) y scripts de monitoreo y respaldo de PostgreSQL (`scripts/`).

### Puesta en marcha local
1. Crear la base de datos y cargar el esquema con datos iniciales: `scripts/rerun_db.ps1` (base `hotel_costa_del_sol`; ajustar usuario y clave en `src/main/resources/config/db.properties`).
2. Abrir la carpeta `hotel-costa-del-sol-apf2` en Apache NetBeans y ejecutar **Clean and Build**.
3. Ejecutar el proyecto sobre Apache Tomcat 10.1 / 11: `http://localhost:8080/hotel-costa-del-sol-apf2/`.
4. Usuarios de prueba: `admin` / `admin123`, `recepcion` / `recep123`, `cliente` / `client123`, `huesped` / `huesped123`.

---

## 4. Distribución de Commits en el Repositorio

| Integrante | Rol Principal | Commits | Porcentaje |
| :--- | :--- | :---: | :---: |
| **Max Joel Rivera Morán** (`U22242437`) | Backend, Database & Arquitectura | **27** | **60.0%** |
| **Miguel Ángel Suárez Perdomo** (`U23246385`) | Backend & Frontend | **9** | **20.0%** |
| **Neo Injante Ventura Lorenzo** (`U23245533`) | Frontend & Diseño UI | **9** | **20.0%** |
| **Total General (`main`)** | **Equipo de Desarrollo** | **45** | **100%** |

Las cifras corresponden al historial de la rama `main` y se pueden comprobar con `git shortlog -sn main`. Los 31 primeros commits cubren el alcance del APF2; la etapa final (reservas, recepción, reportes, seguridad, pruebas, despliegue y mantenimiento) se integró en 14 commits registrados por Max Joel Rivera Morán.
