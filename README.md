# 🤖 Agente Monitor RPA

> Plataforma centralizada para la supervisión, administración y recuperación automática de bots RPA desarrollados en Python.

---

## 📌 Descripción

**Agente Monitor RPA** es una aplicación desarrollada para centralizar la administración de múltiples procesos de automatización (RPA), permitiendo supervisar su estado en tiempo real, detectar fallas, ejecutar reinicios remotos y administrar cada bot desde una única interfaz.

El proyecto nació con el objetivo de eliminar la necesidad de revisar manualmente cada automatización, proporcionando una plataforma única de monitoreo y control operativo.

Actualmente el sistema administra distintos bots productivos utilizados para procesos internos, entregando información de estado mediante Heartbeats, permitiendo reinicios remotos y proporcionando una base escalable para futuras funcionalidades como inicio remoto, notificaciones automáticas y administración centralizada.

---

## 🎯 Objetivos

El desarrollo del **Agente Monitor RPA** tiene como propósito centralizar la operación de los procesos automatizados, proporcionando una plataforma única para su supervisión y administración.

Los principales objetivos del proyecto son:

- Supervisar en tiempo real el estado de todos los bots RPA.
- Detectar automáticamente fallas operacionales mediante Heartbeats.
- Reducir los tiempos de recuperación frente a errores.
- Permitir el reinicio remoto de procesos sin intervención directa sobre el servidor.
- Centralizar la administración de múltiples bots desde una única interfaz.
- Disminuir la necesidad de supervisión manual.
- Facilitar la incorporación de nuevos bots mediante una arquitectura estandarizada.
- Proporcionar una base escalable para futuras funcionalidades de administración remota.

---

# 🛠 Tecnologías Utilizadas

<p align="center">

<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" width="50" alt="Python"/>

<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/flask/flask-original.svg" width="50" alt="Flask"/>

<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/sqlite/sqlite-original.svg" width="50" alt="SQLite"/>

<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/html5/html5-original.svg" width="50" alt="HTML5"/>

<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/css3/css3-original.svg" width="50" alt="CSS3"/>

<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/javascript/javascript-original.svg" width="50" alt="JavaScript"/>

<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/git/git-original.svg" width="50" alt="Git"/>

<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/github/github-original.svg" width="50" alt="GitHub"/>

</p>

## 🚀 Características principales

El Agente Monitor RPA incorpora un conjunto de funcionalidades orientadas a mejorar la disponibilidad, administración y supervisión de los procesos automatizados.

| Funcionalidad | Estado |
|--------------|:------:|
| Dashboard Web de monitoreo | ✅ |
| Supervisión en tiempo real | ✅ |
| Heartbeat de bots | ✅ |
| Estado operativo centralizado | ✅ |
| Reinicio remoto de bots | ✅ |
| Recuperación automática ante errores | ✅ |
| Gestión de procesos (PID) | ✅ |
| Arquitectura estandarizada para bots | ✅ |
| Registro de eventos | ✅ |
| Captura automática de errores | ✅ |
| Inicio remoto de bots | 🚧 En desarrollo |
| Inicio masivo de bots | 🚧 En desarrollo |
| Detención remota de bots | 📋 Planificado |
| Notificaciones Push (ntfy) | 📋 Planificado |
| Historial centralizado de eventos | 📋 Planificado |

---

## 🏗 Arquitectura General

El Agente Monitor RPA está basado en una arquitectura distribuida donde cada bot opera de manera independiente, informando periódicamente su estado mediante un archivo **Heartbeat**.

El Dashboard central consulta estos Heartbeats para conocer el estado de cada proceso y permite ejecutar acciones administrativas como reinicios remotos e inicio de procesos.

```mermaid
flowchart TD

    A[🤖 Bot RPA] --> B[Heartbeat JSON]

    C[🤖 Bot RPA] --> B

    D[🤖 Bot RPA] --> B

    E[🤖 Bot RPA] --> B

    B --> F[Agente Monitor RPA]

    F --> G[Dashboard Web]

    G --> H[Operador]

    H --> I[Reiniciar Bot]

    H --> J[Iniciar Bot]

    I --> F

    J --> F

    F --> A

    F --> C

    F --> D

    F --> E
```

---

### Funcionamiento

El ciclo general de operación es el siguiente:

1. Cada bot ejecuta su proceso de manera independiente.
2. Periódicamente actualiza un archivo Heartbeat con su estado.
3. El Agente Monitor consulta estos Heartbeats en tiempo real.
4. El Dashboard presenta la información al operador.
5. El operador puede ejecutar acciones administrativas, como iniciar o reiniciar un bot.
6. El Agente Monitor ejecuta la acción solicitada y continúa supervisando el proceso.

---

## 🤖 Bots Administrados

Actualmente el Agente Monitor RPA administra los siguientes procesos de automatización:

| Bot | Descripción | Estado |
|------|-------------|:------:|
| **TOA** | Descarga automática de reportes operacionales y distribución de archivos. | ✅ Producción |
| **OT Digital** | Automatización del procesamiento de órdenes técnicas y generación de información para las operaciones. | ✅ Producción |
| **ONFIDE** | Consulta automática de estados de órdenes y actualización de información en Google Sheets. | ✅ Producción |
| **Consulta Vecino** | Automatización de consultas de información vecinal y almacenamiento de resultados en base de datos. | ✅ Producción |

---

### TOA

Bot encargado de la descarga periódica de información operacional desde la plataforma TOA, organizando los archivos obtenidos y dejándolos disponibles para otros procesos internos.

---

### OT Digital

Automatiza el procesamiento de órdenes técnicas, ejecutando consultas y generando la información necesaria para la operación.

---

### ONFIDE

Realiza consultas automáticas sobre la plataforma ONFIDE, obteniendo el estado de las órdenes y actualizando la información en Google Sheets.

---

### Consulta Vecino

Consulta automáticamente información asociada a Access ID, almacena los resultados en base de datos y mantiene actualizado el estado de cada registro.

---


## 📂 Arquitectura del Proyecto

El Agente Monitor RPA está organizado en módulos independientes, donde cada componente cumple una responsabilidad específica. Esta estructura facilita el mantenimiento, la escalabilidad y la incorporación de nuevos bots sin modificar la arquitectura principal.

```text
Agente_Monitor_RPA/
│
├── dashboard.py              # Dashboard Web (Flask)
├── monitor.py                # Supervisor principal de Heartbeats
├── bot_launcher.py           # Inicio remoto de bots
├── command_manager.py        # Gestión de comandos remotos
├── heartbeat.py              # Lectura y validación de Heartbeats
├── bot_status.py             # Estado de los bots
├── config.py                 # Configuración general
│
├── bots.json                 # Configuración de bots registrados
├── commands.json             # Cola de comandos remotos
│
├── templates/                # Plantillas HTML
│   └── dashboard.html
│
├── static/
│   ├── css/
│   ├── js/
│   └── img/
│
├── logs/                     # Registros del sistema
│
└── README.md
```

---

## Descripción de Componentes

### dashboard.py

Implementa la interfaz web del sistema utilizando Flask. Desde este módulo el operador puede visualizar el estado de todos los bots y ejecutar acciones administrativas como iniciar o reiniciar procesos.

---

### monitor.py

Motor principal del Agente Monitor.

Se encarga de consultar periódicamente los archivos Heartbeat generados por cada bot para determinar su estado operativo.

---

### bot_launcher.py

Responsable de iniciar procesos RPA desde el Dashboard.

Obtiene la información del bot desde `bots.json` y ejecuta el comando de inicio correspondiente.

---

### command_manager.py

Gestiona la comunicación entre el Dashboard y los bots mediante archivos de comandos.

Actualmente permite el envío de solicitudes de reinicio remoto.

---

### heartbeat.py

Contiene la lógica necesaria para leer, validar e interpretar los archivos Heartbeat generados por los distintos bots.

---

### bots.json

Archivo de configuración donde se registra cada bot administrado por el sistema.

Incluye información como:

- Ruta del Heartbeat.
- Comando de inicio.
- Directorio de trabajo.
- Patrón de identificación del proceso.

---

### commands.json

Archivo utilizado como cola de comandos entre el Dashboard y los bots.

Actualmente soporta acciones como:

- Reiniciar Bot
- Iniciar Bot

La arquitectura permite incorporar nuevas acciones sin modificar la comunicación existente.

---

### templates/

Contiene todas las vistas HTML utilizadas por el Dashboard.

Actualmente incluye la interfaz principal de monitoreo.

---

### static/

Recursos estáticos utilizados por la interfaz web.

Incluye hojas de estilo, JavaScript e imágenes.

---

### logs/

Almacena los registros generados por el Agente Monitor para facilitar el diagnóstico de incidentes y el seguimiento operativo.

---
## 🏛 Arquitectura de Componentes

El Agente Monitor RPA fue diseñado utilizando una arquitectura modular, donde cada componente cumple una responsabilidad específica y se comunica mediante archivos de configuración y Heartbeats.

```mermaid
flowchart LR

    Dashboard["🖥 Dashboard Web"]

    Launcher["🚀 bot_launcher.py"]

    Command["📨 command_manager.py"]

    Monitor["👁 monitor.py"]

    Heartbeat["💓 heartbeat.json"]

    Config["⚙ bots.json"]

    Commands["📄 commands.json"]

    Bot1["🤖 TOA"]

    Bot2["🤖 OT Digital"]

    Bot3["🤖 ONFIDE"]

    Bot4["🤖 Consulta Vecino"]

    Dashboard --> Launcher

    Dashboard --> Command

    Dashboard --> Monitor

    Launcher --> Config

    Launcher --> Bot1
    Launcher --> Bot2
    Launcher --> Bot3
    Launcher --> Bot4

    Command --> Commands

    Commands --> Bot1
    Commands --> Bot2
    Commands --> Bot3
    Commands --> Bot4

    Bot1 --> Heartbeat
    Bot2 --> Heartbeat
    Bot3 --> Heartbeat
    Bot4 --> Heartbeat

    Heartbeat --> Monitor

    Monitor --> Dashboard
```

---
### Flujo General

El funcionamiento del sistema puede resumirse en las siguientes etapas:

1. Cada bot ejecuta su proceso de forma independiente.
2. Durante su ejecución actualiza periódicamente su archivo Heartbeat.
3. El módulo **monitor.py** consulta continuamente los Heartbeats registrados.
4. El Dashboard presenta el estado actualizado de cada bot.
5. El operador puede ejecutar acciones administrativas desde la interfaz.
6. Dependiendo de la acción solicitada:
   - **bot_launcher.py** inicia un nuevo proceso.
   - **command_manager.py** envía comandos al bot correspondiente.
7. El bot procesa la solicitud y continúa informando su estado mediante Heartbeat.

---
## 🔄 Ciclo de Vida de un Bot

Todos los bots administrados por el Agente Monitor RPA siguen un ciclo de vida estandarizado, lo que permite supervisar su operación, detectar fallas y ejecutar acciones de recuperación de forma automática.

```mermaid
stateDiagram-v2

    [*] --> Iniciando

    Iniciando --> Login

    Login --> Procesando

    Procesando --> Esperando

    Esperando --> Procesando

    Procesando --> Error

    Error --> ReinicioAutomatico

    ReinicioAutomatico --> Login

    Procesando --> Finalizado

    Finalizado --> Esperando
```

---

### Estados Operacionales

| Estado | Descripción |
|---------|-------------|
| 🟡 **INICIANDO** | El proceso ha sido ejecutado y comienza su inicialización. |
| 🔐 **LOGIN** | El bot realiza la autenticación en la plataforma correspondiente. |
| ⚙️ **PROCESANDO** | El bot ejecuta su lógica principal de negocio. |
| ⏳ **ESPERANDO** | Estado de reposo entre ciclos de ejecución. |
| ✅ **OK** | El último ciclo fue ejecutado correctamente. |
| ❌ **ERROR** | Se produjo una excepción durante la ejecución del proceso. |
| 🔄 **REINICIANDO** | El bot ejecuta un reinicio automático o remoto. |
| 🛑 **DETENIDO** | El proceso fue detenido manualmente o finalizó su ejecución. |

---

### Recuperación Automática

Cuando un bot detecta una excepción no controlada durante su ejecución, el Agente Monitor permite ejecutar mecanismos de recuperación que incluyen:

- Registro del error.
- Actualización del Heartbeat.
- Captura de evidencia (Screenshot).
- Reinicio automático del proceso.
- Actualización de los PID del navegador y del proceso.
- Continuación del ciclo normal de operación.

Este comportamiento permite minimizar la intervención manual y aumentar la disponibilidad de las automatizaciones en producción.

---
# ⚙️ Instalación y Configuración

## Requisitos

Antes de ejecutar el Agente Monitor RPA es necesario contar con el siguiente entorno:

- Python 3.11 o superior
- Google Chrome
- ChromeDriver compatible
- Git
- Sistema Operativo Windows
- Acceso a los directorios compartidos utilizados por los bots

---

## Instalación

Clonar el repositorio:

```bash
git clone https://github.com/<usuario>/agente-monitor-rpa.git
```

Ingresar al proyecto:

```bash
cd agente-monitor-rpa
```

Crear entorno virtual:

```bash
python -m venv venv
```

Activar entorno virtual:

```bash
venv\Scripts\activate
```

Instalar dependencias:

```bash
pip install -r requirements.txt
```

---

## Configuración

El archivo **bots.json** contiene la configuración de todos los bots administrados por el sistema.

Cada registro incluye:

- Nombre del bot
- Ruta del Heartbeat
- Comando de inicio
- Directorio de trabajo
- Identificador del proceso

Ejemplo:

```json
{
    "ONFIDE": {

        "heartbeat": "...",

        "start_cmd": "...",

        "cwd": "...",

        "process_match": "main.py"

    }
}
```

---

## Ejecución

Para iniciar el Agente Monitor:

```bash
python dashboard.py
```

o

```bash
python monitor.py
```

(según la arquitectura utilizada)

Una vez iniciado, acceder desde el navegador:

```
http://localhost:5001
```

---

# ➕ Integrar un Nuevo Bot

Uno de los principales objetivos del Agente Monitor RPA es facilitar la incorporación de nuevas automatizaciones sin modificar la arquitectura principal del sistema.

Cada nuevo bot debe seguir una estructura estándar para poder ser administrado por el Monitor.

---

## 1. Estructura mínima del Bot

Todo bot debe incluir, como mínimo, los siguientes componentes:

```text
Bot/
│
├── main.py
├── bot_state.py
├── heartbeat.py
├── bot_controller.py
│
├── automation/
│   ├── proceso_x.py
│   ├── session_manager.py
│   └── restart_manager.py
│
├── monitoring/
│   └── command_listener.py
│
└── heartbeat.json
```

---

## 2. Implementar Heartbeat

Cada bot debe actualizar periódicamente un archivo **heartbeat.json**, informando su estado operacional.

Ejemplo:

```json
{
    "estado": "OK",
    "mensaje": "Proceso completado",
    "ultima_actualizacion": "2026-07-03 09:30:15",
    "pid_bot": 12584,
    "pid_chrome": 8460,
    "pid_chromedriver": 9324
}
```

Este archivo será utilizado por el Agente Monitor para conocer el estado del proceso.

---

## 3. Implementar Command Listener

El bot debe incluir un módulo responsable de escuchar comandos enviados por el Dashboard.

Actualmente se soportan acciones como:

- Reiniciar Bot

En futuras versiones se incorporarán nuevas acciones sin modificar la arquitectura existente.

---

## 4. Registrar el Bot

Agregar una nueva entrada en **bots.json**.

Ejemplo:

```json
{
    "MiBot": {

        "heartbeat": "C:/Bots/MiBot/heartbeat.json",

        "start_cmd": "C:/Bots/MiBot/venv/Scripts/python.exe C:/Bots/MiBot/main.py",

        "cwd": "C:/Bots/MiBot",

        "process_match": "main.py"

    }
}
```

Cada registro contiene toda la información necesaria para que el Agente Monitor pueda supervisar e iniciar el proceso.

---

## 5. Ejecutar el Agente Monitor

Una vez registrado el bot:

- Será detectado automáticamente por el Dashboard.
- Su estado será mostrado en tiempo real.
- Podrá iniciarse desde la interfaz.
- Podrá reiniciarse de forma remota.
- Formará parte del monitoreo centralizado.

No es necesario modificar el código fuente del Agente Monitor para incorporar nuevos bots.

---

## Principios de Integración

Para mantener una arquitectura consistente, todos los bots deben seguir las siguientes reglas:

- Mantener independencia respecto al Agente Monitor.
- Actualizar periódicamente su Heartbeat.
- Escuchar comandos mediante el Command Listener.
- Mantener la lógica de negocio separada de la lógica de administración.
- Utilizar la arquitectura estándar definida para el ecosistema RPA.

Siguiendo este procedimiento, cualquier nuevo bot puede integrarse al sistema con una cantidad mínima de configuración.

# 🧠 Filosofía de Diseño

El Agente Monitor RPA fue diseñado siguiendo principios de modularidad, independencia entre componentes y facilidad de mantenimiento.

La arquitectura busca que cada módulo tenga una única responsabilidad, permitiendo incorporar nuevas automatizaciones sin modificar el núcleo del sistema.

---

## Principios

### Independencia de los Bots

Cada bot es una aplicación completamente independiente.

El Agente Monitor nunca ejecuta la lógica de negocio del bot, únicamente administra su ciclo de vida.

Esto permite desarrollar, probar y desplegar cada automatización de manera aislada.

---

### Comunicación Desacoplada

La comunicación entre el Agente Monitor y los bots se realiza mediante archivos de intercambio.

Actualmente se utilizan dos mecanismos:

- Heartbeat (`heartbeat.json`)
- Cola de comandos (`commands.json`)

Gracias a este enfoque, los bots no requieren conocer la existencia del Dashboard ni mantener conexiones permanentes.

---

### Una Responsabilidad por Módulo

Cada componente del sistema cumple una única función.

| Módulo | Responsabilidad |
|---------|-----------------|
| Dashboard | Interfaz de administración |
| Monitor | Supervisión de Heartbeats |
| Bot Launcher | Inicio de procesos |
| Command Manager | Envío de comandos |
| Bots | Automatización del negocio |

Esta separación reduce el acoplamiento y facilita el mantenimiento.

---

### Recuperación Automática

Los bots fueron diseñados para recuperarse automáticamente ante fallas.

Dependiendo del tipo de error, el sistema puede:

- Registrar la excepción.
- Actualizar el Heartbeat.
- Capturar evidencia.
- Reiniciar automáticamente el proceso.
- Continuar la operación sin intervención manual.

---

### Escalabilidad

La incorporación de nuevos bots requiere únicamente:

- Registrar el bot en `bots.json`.
- Implementar la estructura estándar del proyecto.
- Configurar el Heartbeat y el Command Listener.

No es necesario modificar la arquitectura principal del Agente Monitor.

---

### Estandarización

Todos los bots del ecosistema comparten una arquitectura común.

Esto facilita:

- Mantenimiento.
- Depuración.
- Incorporación de nuevas funcionalidades.
- Reutilización de componentes.
- Capacitación de nuevos desarrolladores.

---

### Evolución Continua

El proyecto está diseñado para evolucionar de forma incremental.

Las nuevas funcionalidades deben integrarse respetando la arquitectura existente y evitando afectar el funcionamiento de los bots ya desplegados en producción.

---
# 📈 Evolución del Proyecto

El Agente Monitor RPA no nació como una plataforma completa. Su desarrollo ha sido incremental, respondiendo a necesidades reales surgidas durante la operación diaria de los bots RPA.

Cada etapa incorporó nuevas capacidades orientadas a mejorar la disponibilidad, facilitar la administración y reducir la intervención manual.

---

## Fase 1 · Primer Bot

El proyecto comenzó con el desarrollo del bot **TOA**, cuya finalidad era automatizar la descarga periódica de información operacional.

En esta etapa cada bot funcionaba de manera completamente independiente y era administrado manualmente.

### Características

- Automatización de descargas.
- Ejecución independiente.
- Sin monitoreo centralizado.

---

## Fase 2 · Supervisión mediante Heartbeat

Con el aumento de automatizaciones surgió la necesidad de conocer el estado de cada proceso en tiempo real.

Se incorporó el concepto de **Heartbeat**, permitiendo que cada bot informara periódicamente su estado operacional.

### Se incorporó

- Heartbeat JSON.
- Estados operacionales.
- Registro de actividad.
- Supervisión básica.

---

## Fase 3 · Dashboard Central

Posteriormente se desarrolló una interfaz web para visualizar todos los bots desde un único lugar.

Esta etapa marcó el nacimiento del **Agente Monitor RPA** como plataforma de supervisión.

### Se incorporó

- Dashboard Web.
- Visualización centralizada.
- Consulta de Heartbeats.
- Estado de todos los bots.

---

## Fase 4 · Administración Remota

Una vez consolidado el monitoreo, el siguiente paso fue permitir la administración remota de los procesos.

Los bots comenzaron a escuchar comandos enviados por el Dashboard mediante una cola de comandos compartida.

### Se incorporó

- Reinicio remoto.
- Gestión de PID.
- Recuperación automática.
- Reinicio seguro de procesos.

---

## Fase 5 · Arquitectura Estandarizada

Con la incorporación de nuevos bots se definió una arquitectura común para todos los proyectos.

Esto permitió reutilizar componentes y simplificar el mantenimiento.

### Se incorporó

- bot_state.py
- heartbeat.py
- bot_controller.py
- session_manager.py
- restart_manager.py
- command_listener.py

Todos los nuevos bots siguen actualmente esta arquitectura.

---

## Fase 6 · Ecosistema de Bots

El Agente Monitor comenzó a administrar múltiples automatizaciones de manera simultánea.

Actualmente forman parte del ecosistema:

- TOA
- OT Digital
- ONFIDE
- Consulta Vecino

Todos ellos administrados desde una única plataforma.

---

## Próxima Etapa

Actualmente el proyecto continúa evolucionando con nuevas funcionalidades orientadas a la administración centralizada de bots.

Entre las próximas mejoras se encuentran:

- Inicio remoto de bots.
- Inicio masivo de procesos.
- Notificaciones Push.
- Registro centralizado de eventos.
- Plantillas para creación automática de nuevos bots.
- Administración completa del ciclo de vida de las automatizaciones.

---

> El objetivo del proyecto es evolucionar desde un sistema de monitoreo hacia una plataforma integral de administración de procesos RPA, capaz de supervisar, iniciar, detener, recuperar y administrar múltiples automatizaciones desde una única interfaz.


# 🗺️ Roadmap

El Agente Monitor RPA continúa evolucionando con el objetivo de convertirse en una plataforma integral para la administración de procesos RPA.

Las siguientes funcionalidades forman parte de la hoja de ruta del proyecto.

---

## 🚧 Versión 4.0 · Administración Centralizada

### Administración de Bots

- [x] Supervisión mediante Heartbeat.
- [x] Dashboard Web.
- [x] Reinicio remoto.
- [x] Inicio remoto de bots.
- [ ] Inicio masivo de bots.
- [ ] Detención remota de bots.
- [ ] Detención masiva de bots.
- [ ] Reinicio masivo.

---

### Monitoreo

- [x] Estado operativo.
- [x] Tiempo desde el último Heartbeat.
- [x] Identificación de PID.
- [ ] Consumo de CPU.
- [ ] Consumo de Memoria RAM.
- [ ] Tiempo de ejecución por ciclo.
- [ ] Historial de disponibilidad.

---

### Notificaciones

- [ ] Integración con ntfy.
- [ ] Alertas de error.
- [ ] Alertas por bot detenido.
- [ ] Alertas por reinicio automático.
- [ ] Resumen diario de actividad.

---

### Registro de Eventos

- [ ] Event Logger centralizado.
- [ ] Historial de acciones del operador.
- [ ] Auditoría de reinicios.
- [ ] Auditoría de inicios.
- [ ] Exportación de eventos.

---

### Dashboard

- [x] Vista centralizada.
- [ ] Vista detallada por bot.
- [ ] Búsqueda de bots.
- [ ] Filtros por estado.
- [ ] Gráficos históricos.
- [ ] Estadísticas operacionales.

---

### Arquitectura

- [ ] Librería compartida para todos los bots.
- [ ] Plantilla automática para creación de nuevos bots.
- [ ] Configuración centralizada.
- [ ] Actualización automática de componentes comunes.

---

### Automatización

- [ ] Inicio automático después de reiniciar Windows.
- [ ] Recuperación automática de todos los bots.
- [ ] Verificación automática de versiones.
- [ ] Actualización automática de configuración.

---

## 🎯 Visión

La visión del proyecto es evolucionar desde un sistema de monitoreo hacia una plataforma integral de administración de automatizaciones RPA.

En sus próximas versiones el Agente Monitor RPA será capaz de:

- Supervisar todos los bots desde una única interfaz.
- Iniciar y detener procesos de forma remota.
- Recuperar automáticamente automatizaciones ante fallas.
- Centralizar el registro de eventos.
- Notificar incidentes en tiempo real.
- Facilitar la incorporación de nuevos bots mediante plantillas estandarizadas.
- Mantener una arquitectura modular, escalable y reutilizable.

El objetivo final es reducir al mínimo la intervención manual en la operación diaria de las automatizaciones, aumentando la disponibilidad, trazabilidad y mantenibilidad del ecosistema RPA.

---

# 🏆 Logros del Proyecto

Desde su primera versión, el Agente Monitor RPA ha evolucionado desde una automatización aislada hasta convertirse en una plataforma centralizada para la administración de procesos RPA.

A lo largo de su desarrollo se han alcanzado los siguientes hitos:

---

## Arquitectura

- ✅ Diseño de una arquitectura modular para bots RPA.
- ✅ Estandarización de la estructura interna de todos los bots.
- ✅ Separación entre lógica de negocio y lógica de administración.
- ✅ Componentes reutilizables entre proyectos.

---

## Administración Centralizada

- ✅ Dashboard Web para administración de múltiples bots.
- ✅ Monitoreo centralizado mediante Heartbeats.
- ✅ Gestión remota del estado operativo.
- ✅ Reinicio remoto desde una única interfaz.
- ✅ Inicio remoto de procesos.
- ✅ Administración simultánea de múltiples automatizaciones.

---

## Alta Disponibilidad

- ✅ Recuperación automática ante errores.
- ✅ Reinicio seguro de procesos.
- ✅ Gestión automática de sesiones.
- ✅ Actualización continua del estado operativo.
- ✅ Registro permanente del estado de los bots.

---

## Escalabilidad

- ✅ Incorporación de nuevos bots mediante configuración.
- ✅ Arquitectura preparada para múltiples automatizaciones.
- ✅ Componentes comunes reutilizables.
- ✅ Preparado para crecimiento del ecosistema RPA.

---

## Operación

Actualmente el Agente Monitor administra de forma centralizada los siguientes procesos productivos:

| Bot | Estado |
|------|:------:|
| TOA | ✅ Operativo |
| OT Digital | ✅ Operativo |
| ONFIDE | ✅ Operativo |
| Consulta Vecino | ✅ Operativo |

La arquitectura implementada permite incorporar nuevas automatizaciones manteniendo un único modelo de administración y monitoreo.

---

## Impacto

La evolución del proyecto ha permitido:

- Reducir significativamente la intervención manual sobre los bots.
- Centralizar la supervisión operativa.
- Disminuir los tiempos de recuperación ante incidentes.
- Estandarizar el desarrollo de nuevas automatizaciones.
- Facilitar el mantenimiento y evolución del ecosistema RPA.
- Establecer una plataforma preparada para el crecimiento futuro del área de automatización.

---
# 💬 Reflexión del Proyecto

El Agente Monitor RPA nació como una necesidad para supervisar un único proceso automatizado.

Con el crecimiento del número de bots surgieron nuevos desafíos relacionados con la disponibilidad, el monitoreo, la recuperación automática y la administración centralizada.

Cada nueva funcionalidad fue desarrollada para resolver necesidades reales detectadas durante la operación diaria, permitiendo que la plataforma evolucionara de forma incremental sin perder simplicidad ni mantenibilidad.

Actualmente el proyecto continúa creciendo bajo una arquitectura modular y escalable, preparada para incorporar nuevas automatizaciones y nuevas capacidades de administración remota.

Más que una aplicación de monitoreo, el Agente Monitor RPA representa la base tecnológica sobre la cual se administran los procesos RPA de la organización.

## 👨‍💻 Autor

**Adolfo Puentes Hormazabal**

Analista de Datos y Desarrollador de Automatizaciones RPA.

Proyecto desarrollado para la administración y supervisión centralizada de procesos automatizados.

## 📄 Licencia

Proyecto de uso interno.

Todos los derechos reservados.

## 📊 Estado del Proyecto

| Módulo | Estado |
|---------|:------:|
| Dashboard | ✅ |
| Heartbeat | ✅ |
| Reinicio Remoto | ✅ |
| Inicio Remoto | 🚧 |
| Inicio Masivo | 🚧 |
| Event Logger | 🚧 |
| Notificaciones | 📋 |
| Plantillas de Bots | 📋 |
