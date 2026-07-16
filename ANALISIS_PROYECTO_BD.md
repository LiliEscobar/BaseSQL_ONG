# Analisis del Proyecto de Base de Datos: ONG Manos Solidarias

## 1. Informacion general del proyecto

| Aspecto | Analisis |
|---|---|
| Nombre del proyecto | **Sistema de Donaciones de una ONG** / **ONG Manos Solidarias** |
| Base de datos | `ONG_ManosSolidarias` |
| Tipo de sistema | Sistema transaccional y analitico de gestion de donaciones, proyectos sociales, beneficiarios, personal, metricas de impacto y reportes |
| Contexto | Proyecto academico para la asignatura **Administracion de Bases de Datos**, Universidad Centroamericana Jose Simeon Canas, ciclo 02/2025 |
| Dominio representado | Una organizacion sin fines de lucro que canaliza donaciones hacia proyectos de educacion, salud, bienestar comunitario y desarrollo social |

El proyecto modela una ONG llamada **Manos Solidarias**, enfocada en administrar donaciones, proyectos, beneficiarios, zonas de impacto, empleados, contratos, objetivos y metricas. Segun la documentacion, la necesidad principal es mejorar la trazabilidad de recursos, transparencia institucional, control de fondos y evaluacion del impacto social.

El problema que busca resolver es la gestion integral de informacion operativa y financiera de una ONG: quien dona, a que proyecto se asigna cada donacion, que beneficiarios reciben apoyo, que personal participa, que objetivos se persiguen y como se mide el resultado de cada iniciativa.

## 2. Estructura del repositorio

El repositorio es pequeno y esta centrado en artefactos de base de datos, documentacion y visualizacion.

| Archivo | Funcion identificada |
|---|---|
| `ONG_Manos_Solidarias_BD_Proyecto.sql` | Script principal de definicion y administracion de la base de datos. Incluye creacion de tablas, llaves, roles, permisos, carga masiva, indices, funciones, triggers, procedimientos almacenados, vistas, auditoria y backups. |
| `Inserts_BD_ONG.sql` | Script de poblado de datos. Inserta catalogos, donantes, empleados, proyectos, beneficiarios, zonas, objetivos, metricas, donaciones y contratos. |
| `DocumentacionABD_OF.pdf` | Documento formal del proyecto academico. Incluye descripcion del sistema, modelo de datos, diccionario de datos, politicas de seguridad, evidencia de auditoria, optimizacion, estrategia de backup/recuperacion y evidencia del dashboard. |
| `Dashboard ONG manos solidarias.pbit` | Plantilla de Power BI conectada a vistas analiticas del modelo, con graficos, tarjetas y filtros para visualizar informacion de la ONG. |
| `.git/` | Control de versiones Git. La rama inspeccionada esta en `main` con seguimiento a `origin/main`. |

### Patron de organizacion

El proyecto no usa una estructura de aplicacion tradicional con carpetas de backend/frontend. Su organizacion corresponde a un proyecto de **Administracion de Bases de Datos**, donde los artefactos principales son:

- Script DDL/DCL/DML administrativo.
- Script de datos de prueba.
- Documentacion tecnica.
- Dashboard de inteligencia de negocios.

El patron general es **database-first**: primero se define y administra la base de datos, luego se cargan datos y finalmente se consumen vistas desde Power BI para analisis.

## 3. Arquitectura del sistema

La arquitectura identificada es una arquitectura **centrada en base de datos**, con enfoque por capas logicas:

| Capa | Componentes |
|---|---|
| Persistencia | Tablas relacionales en SQL Server |
| Logica de datos | Llaves foraneas, triggers, funciones, procedimientos almacenados |
| Seguridad | Usuarios, roles, permisos por tabla y por esquema, auditoria SQL Server |
| Analitica | Consultas con funciones de ventana, vistas de reporte y dashboard Power BI |
| Administracion | Backups full, diferencial y log; auditoria; importacion/exportacion |

Tambien puede describirse como un sistema **cliente-servidor**, donde SQL Server actua como servidor de datos y Power BI/SSMS funcionan como clientes para consulta, administracion y visualizacion.

### Comunicacion entre componentes

1. SQL Server almacena los datos normalizados.
2. Los scripts SQL crean la estructura, reglas, permisos y datos.
3. Las vistas resumen informacion operativa para reportes.
4. Power BI consume vistas como `v_EjecucionDonaciones`, `v_EmpleadosPorProyecto`, `v_ZonasProyecto` y `vw_ResumenProyectos`.
5. La auditoria registra acciones sensibles y cambios sobre la base de datos.
6. Los backups protegen la continuidad del sistema.

### Flujo general de funcionamiento

1. Se registran catalogos: tipos de donante, paises, estados, cargos, tipos de beneficiario y tipos de beneficio.
2. Se registran proyectos sociales con presupuesto, fechas y estado.
3. Se registran donantes y donaciones asociadas a proyectos.
4. Se registran beneficiarios, zonas de impacto, objetivos y metricas.
5. Se asignan empleados a proyectos mediante contratos.
6. Las funciones, vistas y consultas calculan totales, rankings, duraciones, impacto y ejecucion financiera.
7. Power BI visualiza indicadores clave del sistema.
8. Roles, auditoria y backups cubren seguridad y administracion.

## 4. Base de datos

### Motor utilizado

El motor utilizado es **Microsoft SQL Server**. La evidencia aparece en el uso de:

- `CREATE DATABASE`
- `USE ...`
- `GO`
- `IDENTITY(1,1)`
- `CREATE USER ... WITHOUT LOGIN`
- `CREATE ROLE`
- `GRANT`
- `EXECUTE AS USER`
- `BULK INSERT`
- `xp_cmdshell`
- `CREATE SERVER AUDIT`
- `BACKUP DATABASE`
- `BACKUP LOG`
- `sys.fn_get_audit_file`

### Modelo de datos

El modelo es relacional y representa las siguientes areas:

- Catalogos.
- Donantes y donaciones.
- Proyectos.
- Beneficiarios y beneficios.
- Zonas de impacto.
- Personal, cargos y contratos.
- Objetivos y metricas de evaluacion.
- Historial de cambios de estado.

### Tablas principales

| Tabla | Proposito |
|---|---|
| `TipoDonante` | Catalogo de tipos de donante: individual, corporativo, fundacion, gobierno, ONG aliada. |
| `Pais` | Catalogo de paises de procedencia. |
| `Estado_Proyecto` | Catalogo de estados de proyecto. |
| `Tipo_beneficiario` | Catalogo de clasificacion de beneficiarios. |
| `Tipo_beneficio` | Catalogo de tipos de apoyo recibido. |
| `Cargo` | Catalogo de cargos dentro de la organizacion. |
| `Donante` | Datos de personas u organizaciones que realizan aportes. |
| `Proyecto` | Proyectos sociales con presupuesto, descripcion, fechas y estado. |
| `Empleado` | Personal o voluntariado de la ONG. |
| `Donaciones` | Aportes recibidos, monto, fecha, metodo y relacion con donante/proyecto. |
| `Beneficiario` | Personas, familias, comunidades o instituciones beneficiadas. |
| `TipoBeneficio` | Tabla intermedia entre beneficiarios y tipos de beneficio. |
| `Zona_Impacto` | Direcciones y coordenadas de ejecucion de proyectos. |
| `Objetivo` | Objetivos evaluables por proyecto. |
| `Metrica` | Indicadores asociados a objetivos. |
| `Contrato` | Asignacion de empleados a proyectos con un cargo especifico. |
| `Historial_EstadoProyecto` | Registro historico de cambios de estado de proyectos. |

### Relaciones principales

| Relacion | Tipo |
|---|---|
| `Donante.tipo_donante -> TipoDonante.id` | Muchos donantes pertenecen a un tipo |
| `Donante.id_pais -> Pais.id` | Muchos donantes pertenecen a un pais |
| `Proyecto.id_estado_proyecto -> Estado_Proyecto.id` | Muchos proyectos tienen un estado |
| `Donaciones.id_proyecto -> Proyecto.id` | Muchas donaciones pueden asignarse a un proyecto |
| `Donaciones.id_donante -> Donante.id` | Muchas donaciones pueden provenir de un donante |
| `Beneficiario.tipo_beneficiario -> Tipo_beneficiario.id` | Muchos beneficiarios pertenecen a un tipo |
| `Beneficiario.id_proyecto -> Proyecto.id` | Muchos beneficiarios se asocian a un proyecto |
| `TipoBeneficio.id_beneficiario -> Beneficiario.id` | Relacion muchos a muchos con tipos de beneficio |
| `TipoBeneficio.id_tipo_beneficio -> Tipo_beneficio.id` | Relacion muchos a muchos con beneficiarios |
| `Zona_Impacto.id_proyecto -> Proyecto.id` | Zonas asociadas a proyectos |
| `Objetivo.id_proyecto -> Proyecto.id` | Objetivos asociados a proyectos |
| `Metrica.id_objetivo -> Objetivo.id` | Metricas asociadas a objetivos |
| `Contrato.id_proyecto -> Proyecto.id` | Empleados asignados a proyectos |
| `Contrato.id_empleado -> Empleado.id` | Participacion de empleados en proyectos |
| `Contrato.id_cargo -> Cargo.id` | Cargo asignado dentro del proyecto |

### Llaves primarias y foraneas

La mayoria de tablas usan llaves primarias enteras autoincrementales con `IDENTITY(1,1)`. La tabla `TipoBeneficio` usa una llave primaria compuesta:

```sql
PRIMARY KEY (id_beneficiario, id_tipo_beneficio)
```

Esto modela correctamente una relacion muchos a muchos entre beneficiarios y tipos de beneficio.

### Normalizacion

El modelo evidencia normalizacion en catalogos y relaciones:

- Los tipos de donante, paises, estados, cargos y tipos de beneficio estan separados en tablas de referencia.
- Las donaciones no duplican datos del donante ni del proyecto; usan llaves foraneas.
- Los objetivos y metricas estan separados, permitiendo varias metricas por objetivo.
- La asignacion de empleados a proyectos se maneja con `Contrato`, evitando duplicidad directa en `Proyecto` o `Empleado`.

Posibles excepciones:

- `Empleado` contiene un campo `cargo VARCHAR(100)` y tambien existe una tabla `Cargo` usada por `Contrato`. Esto puede generar redundancia.
- La documentacion menciona que un beneficiario puede estar vinculado a uno o varios proyectos, pero el script actual guarda `id_proyecto` directamente en `Beneficiario`, lo cual modela una relacion muchos beneficiarios a un proyecto, no muchos a muchos.

### Scripts SQL existentes

| Script | Contenido principal |
|---|---|
| `ONG_Manos_Solidarias_BD_Proyecto.sql` | DDL, DCL, funciones, triggers, procedimientos, vistas, auditoria, backup y pruebas. |
| `Inserts_BD_ONG.sql` | DML de carga inicial y datos amplios de prueba. |

El script de inserciones incluye datos representativos: catalogos base, decenas de donantes, empleados, proyectos, beneficiarios, zonas geograficas, objetivos, metricas, donaciones y contratos.

### Funciones

| Funcion | Proposito |
|---|---|
| `fn_ProyectosPorEstado(@estado)` | Devuelve proyectos filtrados por estado con presupuesto, fechas y total donado. |
| `fn_ClasificarImpacto()` | Clasifica proyectos en bajo, medio o alto impacto segun monto donado. |
| `fn_TotalDonacionesProyecto(@idProyecto)` | Calcula total donado a un proyecto. |
| `fn_DuracionProyecto(@idProyecto)` | Calcula duracion del proyecto en dias. |
| `fn_TotalDonado(@ID_DONANTE)` | Calcula total donado por un donante. |
| `fn_DonacionesRealizadas(@id_proyecto)` | Lista donaciones por proyecto con donante, monto y fecha. |
| `fn_PaisDonante(@idDonante)` | Devuelve el pais asociado a un donante. |

### Triggers

| Trigger | Proposito |
|---|---|
| `trg_Donacion_Insert` | Actualiza `Proyecto.total_donado` despues de insertar donaciones. |
| `trg_Donacion_Delete` | Resta del total donado cuando se elimina una donacion. |
| `trg_ActualizarEstadoProyecto` | Registra cambios de estado en `Historial_EstadoProyecto`. |
| `trg_ValidarDonacionAntesDeInsertar` | Valida que el monto sea mayor a cero y que exista el donante antes de insertar. |
| `trg_ValidarPresupuestoProyecto` | Evita proyectos con presupuesto menor a 1000. |

### Procedimientos almacenados

| Procedimiento | Proposito |
|---|---|
| `sp_EliminarContrato` | Elimina un contrato por ID si existe. |
| `sp_AgregarDonacion` | Inserta una nueva donacion. |
| `sp_ActualizarEstadoProyecto` | Actualiza el estado de un proyecto. |
| `sp_RegistrarDonacion` | Registra una donacion y actualiza un valor financiero del proyecto. |
| `sp_RegistrarBeneficiario` | Inserta un beneficiario. |
| `sp_ResumenPorTipoDonante` | Resume montos donados por tipo de donante. |

### Vistas

| Vista | Uso |
|---|---|
| `v_EmpleadosPorProyecto` | Reporta empleados por proyecto, cargo, tipo de empleado, orden de ingreso y total por proyecto. |
| `v_ZonasProyecto` | Reporta zonas de impacto, proyecto, fechas, estado y orden de inicio. |
| `v_EjecucionDonaciones` | Calcula presupuesto, total donado, porcentaje ejecutado y ranking financiero. |
| `vw_ResumenProyectos` | Resume proyectos con estado, presupuesto, total donado, beneficiarios y fechas. Evidencia de uso para reportes y Power BI. |

### Indices

| Indice | Tabla/campo | Objetivo |
|---|---|---|
| `IX_Proyecto_Nombre` | `Proyecto(nombre)` | Optimizar agrupamientos, ordenamientos y consultas por proyecto. |
| `IX_Estado_Proyecto_Estado` | `Estado_Proyecto(estado)` | Optimizar busquedas y joins por estado. |
| `IX_Pais_Pais` | `Pais(pais)` | Optimizar agrupaciones y rankings por pais. |
| `IX_ZonaImpacto_Direccion` | `Zona_Impacto(direccion)` | Optimizar particionamiento/ordenamiento por zona. |

Se observa que `IX_Proyecto_Nombre` aparece definido mas de una vez en el script principal, y la documentacion menciona que SQL Server notifica que ya existe. Esto es una buena evidencia de pruebas, pero tambien un area de mejora para limpiar el script final.

### Seguridad, auditoria y administracion

El proyecto implementa politicas administrativas relevantes:

| Elemento | Implementacion |
|---|---|
| Roles | `rol_admin`, `rol_rrhh`, `rol_proyectos`, `rol_donaciones`, `rol_auditor` |
| Usuarios | Usuarios sin login para pruebas de permisos: `usuario_admin`, `usuario_rrhh`, `usuario_proyectos`, `usuario_donaciones`, `usuario_auditor` |
| Permisos | `GRANT SELECT`, `INSERT`, `UPDATE`, `DELETE`, `CREATE VIEW` segun rol |
| Pruebas de permisos | Uso de `EXECUTE AS USER` y `REVERT` |
| Esquemas | `catalogos`, `operaciones`, `evaluacion` |
| Auditoria | `CREATE SERVER AUDIT AuditONG`, especificaciones de servidor y base de datos |
| Logs auditados | Logins exitosos/fallidos, cambios de permisos, DDL, DML y SELECT sobre `Donaciones` |
| Respaldos | Backup full, diferencial y log con `CHECKSUM`, `COMPRESSION` y `STATS` |

La documentacion define una estrategia de recuperacion con:

- Full backup diario a las 00:00.
- Differential backup diario a las 12:00.
- Transaction log backup cada 6 horas.
- RPO maximo de 6 horas.
- RTO maximo de 4.
- Validacion semanal mediante restauracion de prueba.

### Importacion y migracion

El script incluye exportacion con `bcp` mediante `xp_cmdshell` y posterior `BULK INSERT` desde archivos CSV. Esto evidencia conocimientos de carga masiva, migracion y manejo de datos externos.

## 5. Lenguajes de programacion

| Lenguaje | Uso en el proyecto | Evidencia |
|---|---|---|
| T-SQL | Lenguaje principal para crear y administrar la base de datos, definir reglas, seguridad, auditoria, consultas, vistas, procedimientos y triggers. | Archivos `.sql` |
| SQL DDL | Creacion de base, tablas, indices, esquemas, auditoria. | `CREATE DATABASE`, `CREATE TABLE`, `CREATE INDEX`, `CREATE SCHEMA` |
| SQL DML | Insercion, actualizacion, eliminacion y consultas. | `INSERT`, `UPDATE`, `DELETE`, `SELECT` |
| SQL DCL | Seguridad y permisos. | `CREATE USER`, `CREATE ROLE`, `GRANT`, `ALTER ROLE` |
| DAX/Modelo Power BI | No se observaron medidas DAX complejas en el analisis, pero el `.pbit` contiene modelo semantico y visuales basados en vistas SQL. | `Dashboard ONG manos solidarias.pbit` |

No se encontro evidencia de lenguajes de aplicacion como JavaScript, Python, Java, C# o PHP dentro del repositorio. El proyecto es principalmente de base de datos y analitica.

## 6. Tecnologias y herramientas

| Tecnologia / herramienta | Funcion dentro del proyecto | Motivo probable de uso |
|---|---|---|
| Microsoft SQL Server | Motor relacional principal. | Permite modelado relacional, seguridad, auditoria, procedimientos, triggers, backups y administracion avanzada. |
| T-SQL | Desarrollo de scripts de base de datos. | Lenguaje nativo de SQL Server para DDL, DML, DCL y logica procedural. |
| SQL Server Management Studio (SSMS) | Herramienta de administracion mencionada en la documentacion para jobs, backups y pruebas. | Facilita ejecutar scripts, revisar planes, crear jobs y administrar seguridad. |
| SQL Server Audit | Auditoria de servidor y base de datos. | Trazabilidad de operaciones sensibles, logins y cambios estructurales. |
| SQL Server Backup/Restore | Estrategia de continuidad. | Recuperacion ante fallos, errores humanos o perdida de datos. |
| `BULK INSERT` | Importacion masiva de CSV. | Cargar datos rapidamente desde archivos externos. |
| `bcp` | Exportacion de datos a CSV mediante linea de comandos. | Simular migracion/exportacion institucional. |
| `xp_cmdshell` | Ejecucion de comandos del sistema desde SQL Server. | Automatizar exportaciones, aunque requiere controles estrictos por seguridad. |
| Power BI | Dashboard visual del proyecto. | Analisis de indicadores, graficos, tarjetas y filtros interactivos. |
| Git | Control de versiones. | Versionar scripts, documentacion y entregables. |
| PDF/documentacion tecnica | Documento formal del proyecto. | Evidencia academica, diccionario de datos y justificacion tecnica. |

## 7. Funcionalidades implementadas

### Modulos principales

| Modulo | Funcionalidades |
|---|---|
| Gestion de catalogos | Tipos de donante, paises, estados, cargos, tipos de beneficiario y beneficio. |
| Gestion de donantes | Registro de personas y organizaciones donantes, datos de contacto y pais. |
| Gestion de donaciones | Registro de aportes, monto, fecha, metodo de pago, donante y proyecto destino. |
| Gestion de proyectos | Presupuesto, descripcion, fechas, estado y total donado. |
| Gestion de beneficiarios | Registro de beneficiarios y tipo de apoyo recibido. |
| Gestion geografica | Zonas de impacto con direccion y coordenadas. |
| Gestion de personal | Empleados, cargos y contratos asociados a proyectos. |
| Evaluacion de impacto | Objetivos y metricas por proyecto. |
| Seguridad | Roles, usuarios, permisos y pruebas de acceso. |
| Auditoria | Registro de acciones DDL, DML, logins y accesos a datos sensibles. |
| Analitica | Consultas con funciones de ventana, rankings y vistas para Power BI. |
| Respaldo | Backups full, diferencial y log. |

### Casos de uso identificables

- Registrar un nuevo donante.
- Registrar una donacion y asociarla a un proyecto.
- Consultar total donado por proyecto.
- Clasificar impacto de proyectos segun monto recaudado.
- Consultar proyectos por estado.
- Registrar beneficiarios de un proyecto.
- Asignar empleados a proyectos mediante contratos.
- Actualizar el estado de un proyecto y guardar historial.
- Consultar ranking de ejecucion financiera.
- Auditar acciones sensibles en la base.
- Respaldar y recuperar la base de datos.
- Visualizar indicadores en Power BI.

### Flujo de informacion

Los datos inician en catalogos y entidades operativas. Donantes, proyectos, beneficiarios y empleados se relacionan mediante donaciones, contratos, zonas, objetivos y metricas. Luego, las vistas y consultas de reporte agregan esa informacion para analisis financiero, operativo y de impacto. Power BI consume esas vistas para presentar graficos, tarjetas y filtros.

## 8. Aspectos destacados para CV

### Conocimientos tecnicos demostrados

- Modelado relacional de una base de datos transaccional.
- Diseno de entidades, relaciones, llaves primarias y foraneas.
- Creacion de scripts DDL, DML y DCL en SQL Server.
- Implementacion de procedimientos almacenados, funciones, triggers y vistas.
- Uso de funciones de ventana (`ROW_NUMBER`, `RANK`, `DENSE_RANK`, `COUNT OVER`).
- Optimizacion basica mediante indices.
- Carga masiva y exportacion/importacion de datos.
- Seguridad basada en roles y permisos.
- Auditoria de servidor y base de datos.
- Estrategia de respaldo y recuperacion.
- Integracion con Power BI para visualizacion de indicadores.

### Habilidades de bases de datos evidenciadas

- Normalizacion y diseno de diccionario de datos.
- Integridad referencial con llaves foraneas.
- Automatizacion de reglas de negocio con triggers.
- Encapsulamiento de operaciones mediante procedimientos almacenados.
- Consultas analiticas agregadas para reporteria.
- Gestion de accesos por area funcional.
- Planeacion de continuidad mediante backups.
- Monitoreo y trazabilidad con SQL Server Audit.

### Tecnologias que puedes mencionar en CV

- Microsoft SQL Server
- T-SQL
- SQL Server Management Studio
- SQL Server Audit
- Stored Procedures
- Triggers
- Views
- User-defined Functions
- Window Functions
- Indexing
- Backup and Recovery
- Bulk Insert / BCP
- Power BI
- Git

### Posibles responsabilidades redactadas como experiencia practica

- Disene e implemente una base de datos relacional para la gestion integral de donaciones, proyectos, beneficiarios y metricas de impacto de una ONG.
- Modele relaciones entre donantes, donaciones, proyectos, beneficiarios, empleados, contratos, objetivos y metricas usando llaves primarias y foraneas.
- Desarrolle procedimientos almacenados, funciones, triggers y vistas para automatizar reglas de negocio, reportes y calculos financieros.
- Configure roles, usuarios y permisos por area funcional para proteger informacion sensible y controlar operaciones de lectura/escritura.
- Implemente auditoria en SQL Server para monitorear logins, cambios estructurales y operaciones DML sobre tablas criticas.
- Defini una estrategia de respaldo y recuperacion con backups full, diferenciales y de log de transacciones.
- Cree vistas analiticas consumidas por Power BI para dashboard de ejecucion financiera, zonas de impacto, empleados por proyecto y resumen de proyectos.

## 9. Evaluacion tecnica

### Fortalezas

- Modelo relacional amplio y coherente con el dominio de una ONG.
- Uso correcto de llaves primarias y foraneas para mantener integridad referencial.
- Separacion de catalogos, operaciones y evaluacion mediante esquemas.
- Implementacion de roles por area funcional: administracion, RRHH, proyectos, donaciones y auditoria.
- Incluye auditoria completa a nivel servidor y base de datos.
- Incluye estrategia de backup y recuperacion, con RPO/RTO documentados.
- Uso de vistas y Power BI para llevar la base de datos hacia analitica.
- Uso de funciones de ventana e indices para consultas de reporte.
- Documentacion formal con diccionario de datos y justificacion de seguridad.

### Areas de mejora

| Area | Observacion |
|---|---|
| Orden y ejecutabilidad del script | Algunas secciones incluyen pruebas, consultas y operaciones destructivas de ejemplo dentro del mismo script principal. Seria recomendable separar `schema.sql`, `seed.sql`, `security.sql`, `audit.sql`, `backup.sql` y `tests.sql`. |
| Esquemas vs referencias sin calificar | Despues de mover tablas a `catalogos`, `operaciones` y `evaluacion`, varias consultas/vistas siguen usando nombres sin esquema como `Proyecto` o `Donaciones`. En un script final convendria usar nombres totalmente calificados, por ejemplo `operaciones.Proyecto`. |
| Indices duplicados | `IX_Proyecto_Nombre` aparece creado mas de una vez. Deberia validarse con `IF NOT EXISTS` o eliminarse la duplicidad. |
| Auditoria sobre `dbo` | La auditoria DML referencia tablas `dbo.*`, pero el script tambien mueve tablas a otros esquemas. Conviene alinear auditoria con los esquemas finales. |
| Uso de `TEXT` | SQL Server considera `TEXT` un tipo legado. Seria mejor usar `VARCHAR(MAX)` o `NVARCHAR(MAX)`. |
| Redundancia en `Empleado.cargo` | Existe campo `cargo` en `Empleado` y tabla `Cargo` asociada a `Contrato`; podria normalizarse para evitar inconsistencias. |
| Beneficiario-proyecto | La documentacion sugiere que un beneficiario puede estar en varios proyectos, pero el modelo actual usa `Beneficiario.id_proyecto`. Para muchos a muchos se podria crear una tabla intermedia. |
| Seguridad de `xp_cmdshell` | Habilitar `xp_cmdshell` es sensible en SQL Server. En un entorno real deberia evitarse o justificarse con controles estrictos. |
| Triggers y procedimientos | `sp_RegistrarDonacion` actualiza `presupuesto`, aunque conceptualmente podria actualizar `total_donado`. Conviene revisar la regla de negocio. |
| Restricciones adicionales | Podrian agregarse `CHECK` para montos positivos, fechas validas, emails, estados permitidos y presupuestos minimos directamente en tablas. |

### Buenas practicas identificadas

- Uso de catalogos para valores repetitivos.
- Uso de llaves foraneas.
- Uso de roles especificos por responsabilidad.
- Uso de auditoria para operaciones sensibles.
- Uso de backups con `CHECKSUM` y `COMPRESSION`.
- Uso de vistas para desacoplar reportes de tablas base.
- Uso de funciones de ventana para analitica.
- Documentacion del diccionario de datos.

### Decisiones tecnicas relevantes

- SQL Server fue usado no solo como almacenamiento, sino como plataforma completa de administracion, seguridad, auditoria y analitica.
- Power BI se alimenta de vistas, lo cual reduce complejidad del dashboard y centraliza reglas de consulta en SQL.
- Los roles reflejan areas reales de una ONG, facilitando una narrativa profesional de control de acceso basado en responsabilidades.
- La inclusion de backup, auditoria e indices demuestra enfoque de administracion de bases de datos, no solamente diseno de tablas.

## 10. Resumen profesional estilo CV

Disene e implemente una base de datos relacional en Microsoft SQL Server para un sistema de gestion de donaciones de una ONG, integrando donantes, proyectos, beneficiarios, empleados, contratos, objetivos y metricas de impacto. Desarrolle procedimientos almacenados, funciones, triggers, vistas analiticas e indices para automatizar reglas de negocio y reporteria. Configure roles, permisos, auditoria SQL Server y estrategia de backups full/diferencial/log. Integre vistas del modelo con Power BI para visualizar ejecucion financiera, zonas de impacto y desempeno de proyectos.
