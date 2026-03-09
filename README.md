# Herramienta de Verificación de Seguridad en Redes WiFi Gratuitas

## 📝 Descripción General
Este proyecto, desarrollado en el marco del módulo de "Hacking Ético", consiste en la creación de una herramienta automatizada en Python orientada a la verificación de seguridad en redes inalámbricas públicas o gratuitas. Su propósito principal es proteger al usuario final detectando la presencia de puntos de acceso fraudulentos (ataques *Evil Twin*) y manipulaciones en el tráfico de red mediante técnicas de *DNS Spoofing*.

## 🎯 Objetivos
* Automatizar el escaneo de redes WiFi disponibles extrayendo información clave (SSID, BSSID, Potencia de señal).
* Realizar conexiones programáticas a las redes inalámbricas a auditar.
* Validar la autenticidad de la red mediante consultas de resolución de nombres (DNS).
* Detectar discrepancias entre la resolución DNS local (proporcionada por el router de la red) y la resolución de un servidor DNS seguro y confiable.
* Levantar alertas tempranas de seguridad si se detectan indicios de un ataque Man-in-the-Middle (MitM).

## 🛠️ Tecnologías y Herramientas
* **Lenguaje de Programación**: Python 3.
* **Gestión de Redes**: `nmcli` (NetworkManager CLI) para el escaneo y conexión a las redes a nivel de sistema operativo.
* **Validación de Red**: `dig` para la ejecución de consultas DNS seguras hacia servidores externos (ej. 1.1.1.1) y la librería `socket` nativa de Python.
* **Hardware de Red**: Tarjetas de red inalámbricas compatibles con modo monitor (ej. Alfa Network).

## ⚙️ Detalles de Implementación Destacados
* **Módulo de Reconocimiento (`pruebaescaneo.py`)**: Script encargado de interactuar con la interfaz del sistema a través de subprocesos (`subprocess`) para capturar y formatear en tiempo real las redes del entorno, discriminando aquellas sin nombre e identificando las direcciones físicas (BSSID) de los puntos de acceso.
* **Módulo de Auditoría y Validación (`auditoria.py`)**: Motor principal de la herramienta. Una vez conectado al SSID objetivo, realiza una consulta DNS local para un dominio conocido y la contrasta aislando una consulta segura hacia un proveedor DNS externo. Si las direcciones IP devueltas no coinciden, el sistema determina que el tráfico está siendo interceptado y alerta sobre un posible ataque *Evil Twin*.

## 📄 Documentación Completa
Para revisar el código fuente al detalle, el proceso de pruebas, las capturas de ejecución de los scripts en la terminal y los resultados de las alertas generadas por la herramienta, puedes consultar la memoria técnica completa:

👉 [Enlace al Informe Técnico en Google Drive](https://docs.google.com/document/d/1VBznOWszxIfzrrS_IlFk2L0KJC7EpEBx9pQsXiCANug/edit?usp=sharing)

## ⚠️ Aviso Legal / Ética
*Esta herramienta ha sido desarrollada con fines estrictamente educativos y de investigación en ciberseguridad (Hacking Ético). El escaneo y auditoría de redes inalámbricas debe realizarse siempre sobre redes propias o con autorización explícita de los propietarios de la infraestructura.*
