# ONG Manos Solidarias - Sistema de Donaciones y Analitica BI

Proyecto academico de **Administracion de Bases de Datos** desarrollado para modelar, administrar y analizar la informacion de una organizacion sin fines de lucro dedicada a canalizar donaciones hacia proyectos sociales en comunidades vulnerables.

El sistema representa a la ONG **Manos Solidarias** y centraliza la gestion de donantes, donaciones, proyectos, beneficiarios, zonas de impacto, empleados, contratos, objetivos y metricas de evaluacion. Ademas, incorpora componentes de administracion avanzada de bases de datos como seguridad por roles, auditoria, indices, funciones, procedimientos almacenados, triggers, vistas y estrategia de respaldos.

## Objetivo del proyecto

Disenar e implementar una base de datos relacional en **Microsoft SQL Server** que permita mejorar la trazabilidad de donaciones, controlar la ejecucion de proyectos sociales, evaluar resultados institucionales y generar informacion confiable para reportes operativos y dashboards de inteligencia de negocios.

## Enfoque de Business Intelligence

Uno de los elementos mas importantes del proyecto es la integracion con **Power BI** mediante la plantilla:

`Dashboard ONG manos solidarias.pbit`

El dashboard consume vistas analiticas construidas en SQL Server para presentar indicadores clave sobre la operacion de la ONG. Esta capa de BI transforma los datos transaccionales en informacion visual para apoyar la toma de decisiones.

### Vistas utilizadas para analitica

| Vista | Proposito BI |
|---|---|
| `vw_ResumenProyectos` | Resume proyectos por estado, presupuesto, total donado, beneficiarios y fechas. |
| `v_EjecucionDonaciones` | Calcula presupuesto asignado, total donado, porcentaje ejecutado y ranking de ejecucion financiera. |
| `v_EmpleadosPorProyecto` | Muestra personal asignado a proyectos, cargos, tipo de empleado y conteos por proyecto. |
| `v_ZonasProyecto` | Visualiza zonas de impacto, proyectos asociados, fechas y estado de ejecucion. |

### Indicadores visualizados

- Total donado por proyecto.
- Porcentaje de ejecucion financiera.
- Ranking de proyectos segun avance de donaciones.
- Cantidad de beneficiarios por proyecto.
- Distribucion de empleados por proyecto y cargo.
- Zonas de impacto asociadas a iniciativas sociales.
- Estados de proyectos y seguimiento temporal.

La plantilla de Power BI incluye visuales como graficos de barras, columnas, pastel/donut, tarjetas y filtros interactivos. Esto permite que la base de datos no solo funcione como repositorio transaccional, sino tambien como fuente para analisis institucional y presentacion ejecutiva.

## Modelo de datos

La base de datos principal es:

`ONG_ManosSolidarias`

El modelo esta organizado alrededor de las siguientes entidades:

| Area | Tablas principales |
|---|---|
| Catalogos | `TipoDonante`, `Pais`, `Estado_Proyecto`, `Tipo_beneficiario`, `Tipo_beneficio`, `Cargo` |
| Operacion | `Donante`, `Donaciones`, `Proyecto`, `Beneficiario`, `TipoBeneficio`, `Zona_Impacto` |
| Recursos humanos | `Empleado`, `Contrato` |
| Evaluacion | `Objetivo`, `Metrica` |
| Auditoria funcional | `Historial_EstadoProyecto` |

El diseno usa llaves primarias, llaves foraneas y tablas intermedias para mantener integridad referencial entre donantes, proyectos, beneficiarios, empleados y metricas.

## Funcionalidades principales

- Registro de donantes individuales, corporativos, fundaciones, gobierno y ONG aliadas.
- Registro de donaciones con fecha, monto, metodo de pago y proyecto destino.
- Administracion de proyectos sociales con presupuesto, fechas y estado.
- Gestion de beneficiarios y tipos de beneficio.
- Registro de zonas de impacto con direccion y coordenadas.
- Asignacion de empleados a proyectos mediante contratos.
- Seguimiento de objetivos y metricas de impacto.
- Reportes SQL con agregaciones, rankings y funciones de ventana.
- Visualizacion de indicadores en Power BI.

## Administracion de base de datos

El proyecto evidencia practicas de administracion en SQL Server:

- Creacion de usuarios y roles por area funcional.
- Permisos diferenciados para administracion, donaciones, proyectos, recursos humanos y auditoria.
- Separacion logica mediante esquemas: `catalogos`, `operaciones` y `evaluacion`.
- Triggers para validacion de reglas de negocio y registro historico.
- Procedimientos almacenados para operaciones frecuentes.
- Funciones definidas por el usuario para calculos reutilizables.
- Indices para optimizar consultas de reporte.
- Auditoria de eventos DDL, DML, logins y accesos a datos sensibles.
- Estrategia de backups full, diferenciales y de log de transacciones.

## Archivos del repositorio

| Archivo | Descripcion |
|---|---|
| `ONG_Manos_Solidarias_BD_Proyecto.sql` | Script principal de creacion, seguridad, funciones, triggers, procedimientos, vistas, auditoria y backups. |
| `Inserts_BD_ONG.sql` | Script de carga de datos para catalogos, proyectos, donantes, beneficiarios, metricas, donaciones y contratos. |
| `Dashboard ONG manos solidarias.pbit` | Plantilla de Power BI para visualizacion de indicadores de la ONG. |
| `DocumentacionABD_OF.pdf` | Documentacion academica formal del proyecto. |
| `ANALISIS_PROYECTO_BD.md` | Analisis tecnico completo del repositorio, arquitectura, tecnologias y valor profesional del proyecto. |

## Tecnologias utilizadas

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

## Resumen profesional

Base de datos relacional en SQL Server para la gestion integral de donaciones de una ONG, con modelado de proyectos, beneficiarios, donantes, empleados, objetivos y metricas de impacto. Incluye seguridad por roles, auditoria, respaldo y recuperacion, procedimientos almacenados, triggers, vistas e indices. El proyecto integra una capa de **Business Intelligence en Power BI** para convertir los datos operativos en dashboards con indicadores financieros, sociales y administrativos.
