# thigupla.github.io
Conceptos y Principios de Hardware e Instalacion de Software 
🛠️ Portal de Alistamiento de Infraestructura: Auto-Logistics Pro

¡Bienvenido al repositorio de documentación técnica esencial para la implementación del sistema de gestión operativa Auto-Logistics Pro!

Este portal consolida todos los principios, conceptos y configuraciones críticas de Hardware, Software y Networking necesarios para garantizar una implantación exitosa, estable y segura.

🎯 Objetivo de la Documentación

El objetivo de este sitio (alojado en GitHub Pages) es servir como una Guía de Referencia Rápida (GRR) para los equipos de IT y Operaciones durante la fase de despliegue.

🌟 Visión General

Área Clave

Enfoque Principal

Hardware

Sizing, Redundancia (HA) y Compatibilidad.

Software (SO)

Estabilidad (LTS), Hardening de Seguridad y Gestión de Roles (CU-01).

Networking

Protocolos (TCP vs. UDP), Estandarización (IEEE, IETF) y Medios de Transmisión.

💻 Características del Entorno de Despliegue

La plataforma Auto-Logistics Pro requiere una arquitectura de servidor central dedicada con las siguientes garantías:

Servidor y Sistema Operativo

Estabilidad y Confiabilidad: Uso de versiones con Soporte a Largo Plazo (LTS) para maximizar el uptime.

Seguridad: Implementación de Mecanismos de Firewall (ej. iptables) y gestión estricta de Permisos de Usuario (CU-01).

Rendimiento: SO optimizado con Soporte Multi-hilo para manejar la concurrencia en el registro de Órdenes de Trabajo (CU-02).

🔗 Fundamentos de Redes (Networking Core)

Protocolos y Fiabilidad

La comunicación se basa en dos grandes familias:

Orientado a Conexión (TCP): Utilizado para la integridad de los datos (transmisiones a la BDD, registro de OT). Garantiza la entrega.

No Orientado a Conexión (UDP): Utilizado donde la velocidad es prioritaria (ej. streaming de vigilancia). No garantiza la entrega.

Estándares de Conectividad

La interoperabilidad está asegurada por las siguientes organizaciones:

IEEE (802.3 y 802.11): Para la red física y Wi-Fi del taller.

IETF (TCP/IP): Para los protocolos de Internet que permiten la comunicación de la aplicación.

🚀 Cómo Visualizar la Documentación

Este repositorio contiene el archivo informe_infraestructura_landing.html, que es la versión estilizada y navegable del informe técnico.

Navegación Directa: Abre la página directamente a través de GitHub Pages en la URL configurada.

Localmente (Recomendado):
a.  Clona este repositorio.
b.  Abre el archivo informe_infraestructura_landing.html en cualquier navegador web moderno (Chrome, Firefox, Edge).

Desarrollado para la Implantación de Auto-Logistics Pro

<p align="center">
<sub>Proyecto de Gestión Logística y Operativa de Talleres Automotrices.</sub>
</p>
