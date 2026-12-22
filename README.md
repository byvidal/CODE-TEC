<p align="center">
  <img src="docs/assets/colibri-logo.png" alt="Colibrí" width="140">
</p>

<h1 align="center">Colibrí</h1>

<p align="center">
  Plataforma IoT para el monitoreo y control de invernaderos.
</p>

<p align="center">
  <img alt="Node.js" src="https://img.shields.io/badge/node-%3E%3D20-1F5F3B?style=flat-square">
  <img alt="SQLite" src="https://img.shields.io/badge/db-SQLite-2B8CBE?style=flat-square">
  <img alt="Licencia" src="https://img.shields.io/badge/licencia-No%20Comercial-C04B4B?style=flat-square">
  <img alt="Estado" src="https://img.shields.io/badge/estado-en%20desarrollo-E8A33D?style=flat-square">
  <img alt="Tests" src="https://img.shields.io/badge/tests-20%20passing-2B8CBE?style=flat-square">
</p>

<p align="center">
  <a href="#instalación">Instalación</a> ·
  <a href="#simulador-de-telemetría">Simulador</a> ·
  <a href="#documentación">Documentación</a> ·
  <a href="#antecedentes">Antecedentes</a>
</p>

---

![Dashboard de Colibrí](docs/assets/dashboard.png)

## Descripción

Colibrí adquiere, procesa y visualiza datos de invernaderos. Recibe lecturas de telemetría, evalúa condiciones mediante reglas automatizadas, gestiona alertas y permite controlar actuadores.

Es la evolución técnica del trabajo desarrollado antes bajo los nombres PDA y EDAFONEX.

## Contenido

- [Estado del proyecto](#estado-del-proyecto)
- [Arquitectura](#arquitectura)
- [Requisitos](#requisitos)
- [Instalación](#instalación)
- [Configuración](#configuración)
- [Base de datos](#base-de-datos)
- [Ejecución](#ejecución)
- [Simulador de telemetría](#simulador-de-telemetría)
- [Pruebas](#pruebas)
- [Documentación](#documentación)
- [Antecedentes](#antecedentes)
- [Licencia](#licencia)

## Estado del proyecto

El backend está desarrollado con Node.js y Express, usa SQLite para persistencia y sirve una interfaz web desde `public/`.

### Implementado

| Área | Detalle |
|---|---|
| Telemetría | Recepción por API REST con validación de lecturas |
| Seguridad | Autenticación de dispositivos mediante token |
| Persistencia | SQLite |
| Entidades | Invernaderos, zonas y dispositivos |
| Monitoreo | Registro de eventos y alertas |
| Automatización | Motor de reglas |
| Control | Consulta y comando de actuadores |
| Interfaz | Dashboard web con información del sistema |
| Notificaciones | Telegram, cuando está configurado |

### Limitaciones conocidas

- La base de datos actual es SQLite.
- El simulador usa un token de demostración.
- Las notificaciones de Telegram requieren configuración externa.
- No hay integración de pagos reales en el backend actual.
- Las pruebas de simulación no acreditan la disponibilidad de hardware físico.

## Arquitectura

```text
Simulador Node.js / Wokwi
           │
           │ POST /api/telemetry/readings
           ▼
    API REST (Express)
           │
           ▼
      Validación
           │
           ▼
     Persistencia
        SQLite
           │
           ▼
    Motor de reglas
       │       │
       ▼       ▼
    Alertas  Actuadores
       │
       ▼
    Telegram

Dashboard (public/)
           │
           │ Solicitudes HTTP
           ▼
       API REST
```

| Componente | Tecnología |
|---|---|
| Backend | Node.js |
| API REST | Express |
| Base de datos | SQLite |
| Interfaz web | HTML, CSS y JavaScript |
| Simulación IoT | Node.js y Wokwi |
| Notificaciones | Telegram Bot API |
| Pruebas | Node.js Test Runner |

## Requisitos

- Node.js 20 o superior
- npm
- Git

## Instalación

```bash
git clone https://github.com/byvidal/CODE-TEC.git
cd CODE-TEC
npm install
```

## Configuración

Crea tu archivo de entorno a partir de la plantilla:

```bash
cp .env.example .env
```

Para habilitar Telegram, define:

| Variable | Descripción |
|---|---|
| `TELEGRAM_BOT_TOKEN` | Token del bot |
| `TELEGRAM_CHAT_ID` | Chat que recibe las alertas |

> No publiques archivos `.env` ni credenciales reales.

## Base de datos

```bash
npm run db:init    # crea el esquema
npm run db:seed    # carga datos de demostración
```

> **Advertencia:** `npm run db:reset` elimina la base de datos actual y la reinicializa. No lo uses si quieres conservar tus datos.

Ubicación actual: `data/greenhouse.db`

## Ejecución

```bash
npm start      # inicia el servidor
npm run dev    # desarrollo con reinicio automático
```

Disponible en `http://localhost:3000`.

## Simulador de telemetría

El simulador envía lecturas periódicas al servidor local. Los datos generados **no** representan mediciones de sensores físicos.

| Escenario | Comportamiento |
|---|---|
| `normal` | Lecturas dentro de rangos normales |
| `soil-dry` | Humedad del sustrato baja |
| `heat` | Temperatura elevada |
| `low-water` | Nivel de agua bajo |
| `disconnect` | Deja de enviar lecturas |

```bash
node simulator/index.js --scenario=normal
node simulator/index.js --scenario=soil-dry
node simulator/index.js --scenario=heat
node simulator/index.js --scenario=low-water
node simulator/index.js --scenario=disconnect
```

El repositorio también incluye archivos para Wokwi. Consulta [WOKWI_SETUP](docs/WOKWI_SETUP.md).

## Pruebas

```bash
npm test
```

## Documentación

| Documento | Contenido |
|---|---|
| [ARCHITECTURE](docs/ARCHITECTURE.md) | Arquitectura |
| [API](docs/API.md) | API REST |
| [TELEMETRY](docs/TELEMETRY.md) | Flujo de telemetría |
| [RULES](docs/RULES.md) | Reglas de automatización |
| [DEMO](docs/DEMO.md) | Guion de demostración |
| [WOKWI_SETUP](docs/WOKWI_SETUP.md) | Configuración de Wokwi |
| [BILLING](docs/BILLING.md) | Facturación |
| [BUSINESS_MODEL](docs/BUSINESS_MODEL.md) | Modelo de negocio |

## Antecedentes

Colibrí continúa el desarrollo técnico iniciado con PDA y presentado como EDAFONEX en InnovatecNM 2026, etapa regional, Región 5.

El código histórico, prototipos y scripts anteriores están en `archive/edafonex/`, como referencia. No forman parte del backend activo.

## Licencia

[Licencia de uso no comercial](LICENSE)
