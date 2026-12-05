# Plan de Implementación: Avance de Proyecto Final 3 (APF3 - 70% Proyecto Final)

## 1. Validación de Tecnologías Exigidas (Imagen y Consigna APF3 - Semana 12)

Se verificó el proyecto base `hotel-costa-del-sol-apf2` (40%) frente a la imagen adjunta (**3. Uso de recursos Java**) y la rúbrica oficial del **Avance de Proyecto Final 3**, incorporando todas las librerías y patrones requeridos:

1. **3.1. Google Guava (`com.google.guava:guava:33.1.0-jre`):**
   - `Preconditions.checkNotNull` y `Preconditions.checkArgument` en `DatabaseConfig`, `PasswordEncoder`, `HabitacionDAO`, `ReservaDAO`, `AuditoriaDAO`, `ReservaService`, `RecepcionService` y `ExcelExportService`.
   - `CacheBuilder` en `HabitacionService` para almacenamiento en caché con expiración del catálogo de tipos de habitación.
   - `ImmutableList`, `ImmutableMap` e `ImmutableSet` en `SecurityFilter`, `HabitacionDAO`, `ReservaDAO`, `AuditoriaDAO` y `ReservaService`.
2. **3.2. Apache POI (`org.apache.poi:poi:5.2.5` y `poi-ooxml:5.2.5`):**
   - Implementación de `ExcelExportService` (bajo contrato SOLID `IReporteExportService`) usando `XSSFWorkbook`, estilos corporativos y formato numérico `S/ #,##0.00` para exportar:
     - `Inventario_Habitaciones_CostaDelSol.xlsx` desde `habitaciones.xhtml`.
     - `Reporte_Reservas_CostaDelSol.xlsx` desde `reservas.xhtml`.
3. **3.3. Apache Commons (`commons-lang3:3.14.0` y `commons-collections4:4.4`):**
   - `StringUtils` para sanitización y normalización de entradas en todas las capas.
   - `RandomStringUtils` en `ReservaService` para generar códigos únicos de reserva (`WYN-2026-XXXXXX`).
   - `CollectionUtils` en `HabitacionService` y `ExcelExportService`.
4. **3.4. Logback (`ch.qos.logback:logback-classic:1.5.3` + `slf4j-api:2.0.12`):**
   - Configuración en `src/main/resources/logback.xml` con salida en consola y archivo rotativo (`logs/hotel-costa-del-sol-apf2.log`), reemplazando `printStackTrace()` por `LoggerFactory.getLogger(...)`.
5. **Arquitectura MVC, DAO, SOLID, TDD y Seguridad:**
   - **Interfaces SOLID:** `IHabitacionDAO`, `IReservaDAO`, `IReporteExportService` e inyección por constructor.
   - **Seguridad:** `PasswordEncoder` (BCrypt costo 12), `Rol` (RBAC), `SecurityFilter` (cabeceras OWASP) y `AuditoriaDAO`.
   - **TDD:** 13 pruebas unitarias automatizadas con **JUnit 5** y **Mockito**.

---

## 2. Escalamiento Funcional del 40% al 70%

| Módulo | Estado en APF2 (40%) | Estado en APF3 (70%) |
| :--- | :---: | :---: |
| Autenticación BCrypt y Sesiones (`login.xhtml`) | ✅ | ✅ |
| Dashboard KPI Operativo (`index.xhtml`) | ✅ | ✅ (Ampliado con KPIs de Reservas e Ingresos) |
| Catálogo e Inventario de Habitaciones (`habitaciones.xhtml`) | ✅ | ✅ (+ Caché Guava y Exportación Excel POI) |
| Cotizador Dinámico y Gestión de Reservas (`reservas.xhtml`) | ❌ | ✅ **Nuevo en APF3 (+15%)** |
| Recepción: Check-in, Check-out y Pagos (`recepcion.xhtml`) | ❌ | ✅ **Nuevo en APF3 (+10%)** |
| Seguridad RBAC, Auditoría y Exportación Apache POI | ❌ | ✅ **Nuevo en APF3 (+5%)** |
| **Cobertura Funcional Total** | **40%** | **70%** |

---

## 3. Equipo de Desarrollo

1. **Miguel Ángel Suárez Perdomo** — Código: `U23246385` (`Miguelperdom543@gmail.com`) — *Backend & Frontend*
2. **Neo Injante Ventura Lorenzo** — Código: `U23245533` (`nventtura420@gmail.com`) — *Frontend & Diseño UI*
3. **Max Joel Rivera Morán** — Código: `U22242437` (`maxrivera938@gmail.com`) — *Backend, Database & Arquitectura*

---

## 4. Trazabilidad de Commits Git

| Integrante | Rol Principal | Commits | Porcentaje |
| :--- | :--- | :---: | :---: |
| **Max Joel Rivera Morán** (`U22242437`) | Backend, Database & Arquitectura | **27** | **60.0%** |
| **Miguel Ángel Suárez Perdomo** (`U23246385`) | Backend & Frontend | **9** | **20.0%** |
| **Neo Injante Ventura Lorenzo** (`U23245533`) | Frontend & Diseño UI | **9** | **20.0%** |
| **Total General (`main`)** | **Equipo de Desarrollo** | **45** | **100%** |

Las cifras corresponden al historial de la rama `main` y se pueden comprobar con `git shortlog -sn main`. Los 31 primeros commits cubren el alcance del APF2; la etapa final (reservas, recepción, reportes, seguridad, pruebas, despliegue y mantenimiento) se integró en 14 commits registrados por Max Joel Rivera Morán.
