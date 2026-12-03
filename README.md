<h1 align="center">Nicolás Ángel Rojas Yáñez</h1>

<p align="center">
  <b>Estudiante de Ingeniería de Sistemas</b> · Corporación Universitaria Remington · Séptimo semestre<br>
  Los Patios, Norte de Santander, Colombia
</p>

<p align="center">
  <a href="mailto:nr039020@gmail.com"><img src="https://img.shields.io/badge/Correo-nr039020%40gmail.com-1f2a36?style=for-the-badge&logo=gmail&logoColor=white" alt="Correo"></a>
  <a href="https://postvental.com.co"><img src="https://img.shields.io/badge/Sitio-postvental.com.co-2c3743?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Sitio web"></a>
  <a href="https://github.com/Nico1091/certificados"><img src="https://img.shields.io/badge/Certificaciones-10%20diplomas-3d4753?style=for-the-badge&logo=coursera&logoColor=white" alt="Certificaciones"></a>
  <img src="https://img.shields.io/badge/Disponible-para%20contrataci%C3%B3n-2f6f4e?style=for-the-badge" alt="Disponible para contratación">
</p>

---

Programo en **Python, JavaScript y Java**, entreno **redes neuronales con PyTorch**, diseño y consulto
**bases de datos relacionales** y construyo **servicios web que integran modelos de lenguaje**. También trabajo **redes**: direccionamiento, VLAN, listas
de control de acceso y NAT sobre Cisco Packet Tracer.

Administro desde noviembre de 2024 una tienda en línea propia, [POSTVENTAL](https://postvental.com.co), de
extremo a extremo: catálogo, carrito, pasarela de pago, seguimiento de pedidos y atención al cliente
automatizada con un modelo de lenguaje, además del dominio, el alojamiento y la red.

**Busco un equipo donde asumir tareas de desarrollo, datos e integración.**

---

## Proyecto principal

### [Modelo de comportamiento de BTC/USD](https://github.com/Nico1091/modelo-comportamiento-btc) · PyTorch

Un **modelo fundacional pequeño** que aprende cómo se mueve el Bitcoin, sin pronosticar: resume cada ventana del
mercado en un código de 64 números y la vuelve a dibujar. Está entrenado **solo con CPU**.
- Datos: más de **1.000 millones** de BTC/USD verificados con SHA-256, en 5 escalas (de 100 ms a 1 día), más el
  libro de órdenes y las posiciones de futuros.
- **104 redes** de 26 familias compiten contra el PCA. La mejor lo supera por **13 puntos** en un año que nunca vio.
- Un Transformer de **224 M de parámetros** que hereda *Chronos-Bolt* de Amazon y lo afina con **LoRA**, con una
  **mezcla de 384 expertos** y **destilación** hacia un modelo de ~5 M.
- Se empaqueta como un modelo de IA publicado (safetensors, config, ficha) y queda abierto a seguir entrenando.

<p>
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white">
  <img src="https://img.shields.io/badge/Transformers-FFD21E?style=flat-square&logo=huggingface&logoColor=black">
  <img src="https://img.shields.io/badge/Mixture%20of%20Experts-3d4753?style=flat-square">
  <img src="https://img.shields.io/badge/LoRA-3d4753?style=flat-square">
  <img src="https://img.shields.io/badge/Series%20de%20tiempo-2f6f4e?style=flat-square">
</p>

---

## Otros proyectos

### [agent-data-toolkit](https://github.com/Nico1091/agent-data-toolkit) · Python

API de pago por llamada para agentes de IA. Cobra en **USDC sobre la red Base** mediante el protocolo
**x402**: seis puntos de acceso tarifados, control de límites de gasto, manifiesto de descubrimiento,
pruebas automatizadas e integración continua.

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white">
  <img src="https://img.shields.io/badge/x402-1f2a36?style=flat-square">
  <img src="https://img.shields.io/badge/USDC%20%C2%B7%20Base-2775CA?style=flat-square">
</p>

### [Panel OpenClaw](https://github.com/Nico1091/openclaw-dashboard) · Python

Extracción automática de conversaciones a una base **SQLite** y panel web que las visualiza en gráficos
interactivos, con actualización periódica.

<p>
  <img src="https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white">
  <img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white">
  <img src="https://img.shields.io/badge/Chart.js-FF6384?style=flat-square&logo=chartdotjs&logoColor=white">
</p>

### [Kit de blindaje de Windows](https://github.com/Nico1091/kit-blindaje-windows) · PowerShell

Kit gratuito de seguridad y privacidad para Windows 11 en nueve capas: menos telemetría sin romper las
actualizaciones, cortafuegos estricto, DNS local con Unbound y navegador LibreWolf por Tor. Todo con botones
de doble clic y reversión automática a los diez minutos.

<p>
  <img src="https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white">
  <img src="https://img.shields.io/badge/Windows%2011-0078D4?style=flat-square&logo=windows11&logoColor=white">
  <img src="https://img.shields.io/badge/Ciberseguridad-3d4753?style=flat-square">
</p>

### [Bot de trading en Binance](https://github.com/Nico1091/binance-trading-bot) · JavaScript

Bot automatizado en Node.js sobre la API de Binance (entorno de pruebas), con panel web y estrategias
configurables.

<p>
  <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white">
  <img src="https://img.shields.io/badge/Binance%20API-F0B90B?style=flat-square&logo=binance&logoColor=black">
</p>

### [trader-btc](https://github.com/Nico1091/trader-btc) · Python

Operación en papel de Bitcoin: binarias a diez minutos en los Contratos de Evento de Binance, con registro
de cada decisión y un agente de futuros.

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/Bitcoin-F7931A?style=flat-square&logo=bitcoin&logoColor=white">
</p>

---

## Herramientas

| | |
|---|---|
| **Lenguajes** | Python · JavaScript · Java · SQL · HTML y CSS |
| **Bases de datos** | MySQL · PostgreSQL · SQLite · Modelado relacional y normalización |
| **Redes** | TCP/IP y modelo OSI · Subredes · VLAN · Listas de control de acceso · NAT · Cisco Packet Tracer |
| **Entorno** | Git y GitHub · Visual Studio Code · Docker · Linux |
| **Aprendizaje automático** | PyTorch · Transformers · LoRA · Mezcla de expertos · Destilación · Aprendizaje autosupervisado · Series de tiempo |
| **Modelos de lenguaje** | Consumo de APIs · Asistentes conectados a bases de datos · Ejecución en local |
| **Idiomas** | Español (lengua materna) · Inglés (A2) |

---

## Formación

**Ingeniería de Sistemas** — Corporación Universitaria Remington, Medellín (modalidad virtual)
Séptimo semestre · 108 de 160 créditos aprobados

**Ingeniería de Sistemas** — Universidad Simón Bolívar, Cúcuta
Estudios previos al traslado · Veinte asignaturas convalidadas

**Técnico en Asistencia Administrativa** — SENA, Regional Norte de Santander

### Certificaciones

Diez diplomas en ciberseguridad, programación y control de versiones, emitidos por **TryHackMe**,
**MinTIC**, **Platzi**, **SENA** y **Generación TIC**. Los documentos originales están publicados en
**[Nico1091/certificados](https://github.com/Nico1091/certificados)**; el de programación básica del
MinTIC es verificable en blockchain.

---

<p align="center">
  <a href="mailto:nr039020@gmail.com">nr039020@gmail.com</a> · 322 391 2699 ·
  <a href="https://postvental.com.co">postvental.com.co</a>
</p>
