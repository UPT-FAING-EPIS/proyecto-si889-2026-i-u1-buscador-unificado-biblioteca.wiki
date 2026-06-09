# Bienvenido a la Wiki de NexusLib 📚

**NexusLib** es un meta-buscador híbrido estructurado bajo una arquitectura distribuida de microservicios, diseñado para centralizar y simplificar el acceso a la información bibliográfica en la **Universidad Privada de Tacna**. El sistema permite a la comunidad académica explorar simultáneamente el inventario físico local de la universidad y los ecosistemas digitales de proveedores globales desde una sola interfaz integrada y eficiente.

---

## ✨ Características del Producto

El sistema resuelve el problema de la fragmentación de la información académica mediante las siguientes capacidades clave, soportadas por patrones de diseño de software (*Facade, Adapter y Strategy*):

* **Búsqueda Unificada y Concurrente (RF-01 y RF-02):** Orquestación centralizada a través de un Gateway API que consulta simultáneamente el catálogo de la universidad y repositorios externos (Alpha Cloud y E-Libro).
* **Disponibilidad y Localización Física (RF-03):** Control de existencias de último segundo en MySQL y despliegue integrado de las coordenadas espaciales exactas (**Piso y Estante**) dentro de la sala de lectura.
* **Filtrado Inteligente de Resultados (RF-04):** Componentes interactivos de control que segmentan dinámicamente la grilla por *Origen del recurso, Disponibilidad de stock, Temas (categorías)* y *Criterio de búsqueda (título o autor)*.
* **Acceso Digital Directo (RF-05):** Redirección segura hacia los visores y lectores electrónicos oficiales de las plataformas externas asociadas.
* **Seguridad y Gestión Transaccional (RF-07, RF-08 y RF-09):** Sistema de autenticación por tokens que habilita un espacio personal (Dashboard) para almacenar libros favoritos y generar códigos únicos para la reserva de ejemplares físicos.

---

## 🗺️ Roadmap (Hoja de Ruta del Proyecto)

El desarrollo del proyecto se ha planificado de manera incremental en tres hitos cronológicos fundamentales para asegurar la robustez de la lógica de negocio y la estabilidad de las capas lógicas:

| Versión | Estado | Descripción |
| :--- | :--- | :--- |
| **v1.0** | ✅ Completado | **Lanzamiento del Núcleo del Buscador:** Implementación del motor de búsqueda híbrido unificado y desarrollo de los adaptadores de scraping para Alpha Cloud y E-Libro. Conexión y mapeo con la base de datos relacional local de la **Biblioteca Central de la UPT** para la extracción de metadatos básicos. |
| **v2.0** | ✅ Completado | **Espacio Personal y Capa Administrativa:** Integración del sistema de Autenticación segura y el Dashboard interactivo del estudiante (Favoritos y Reservas con decremento automático de stock). Incorporación del **Módulo de Gestión de Administrador**, habilitando un panel de control protegido por tokens para la edición del inventario institucional y visualización en modo lectura de los registros de auditoría de usuarios. |
| **v3.0** | 📅 Planeado | **Infraestructura Nube y DevSecOps:** Configuración de la infraestructura como código (IaC) y automatización del **Despliegue en la Nube (Microsoft Azure)** para garantizar alta disponibilidad. Implementación de *pipelines* de integración continua (GitHub Actions) enfocados en seguridad, corriendo auditorías automáticas de calidad y análisis estático de código mediante **SonarQube** y **Snyk/Semgrep**. |

---

> 📌 **Nota de Documentación:** Esta Wiki sirve como repositorio oficial de especificaciones técnicas del proyecto. Los contenidos se actualizan de forma continua en paralelo con los lanzamientos y versiones registrados en las *Releases* del sistema.