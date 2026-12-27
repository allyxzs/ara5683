# Guía de Calor, Sol e Hidratación · ARA 5683

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara5683/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5683/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Guía de Calor, Sol e Hidratación logo">

**Guía interactiva de calor, sol e hidratación con orientación educativa, mitos y verdades y preguntas frecuentes.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Guía interactiva de calor, sol e hidratación con orientación educativa, mitos y verdades y preguntas frecuentes. La demo es offline y determinista: misma entrada, misma salida, siempre.

- Enseña el primer paso seguro, no todo el manual: quien llega aprende ensayando una rutina bien hecha, con la guía abierta y el número local de emergencia visible.
- La seguridad en el calor se planifica como un viaje: agua antes de la sed, sombra antes del mareo y las horas más calientes como horas de interior para los vulnerables.
- El progreso es información, no presión: una semana de seguridad más lenta es un dato para el plan, y ensayar con calma va antes que la prisa por el plazo. En una emergencia, llama primero al número local de emergencia.
- Todo queda en este dispositivo: exporta una copia JSON local bajo tu control; nada sobre tu casa, rutinas, salud o ti se envía a ningún lugar.

![Screenshot](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:56830> — EN por defecto, PT/ES en el selector (preferencia guardada).

## Ejemplo real (demo determinista)

Entradas (ver `exemplo/entrada.json`):

- **Temas por aprender (hábitos contra el calor)** = `24.0`
- **Temas ya cubiertos** = `6.0`
- **Temas por semana** = `1.0`
- **Semanas de estudio** = `7.0`

Salidas:

- **Temas restantes**: `18.0`
- **Necesario por semana**: `2.57`
- **Proyección de cubiertos**: `13.0`
- **Progreso hasta aquí (%)**: `25.0`

```console
$ ./bin/ara5683 demo
Heat, Sun & Hydration Guide
{"agent": "ara5683", "name": "Heat, Sun & Hydration Guide", "inputs": [24.0, 6.0, 1.0, 7.0], "result": [18.0, 2.57, 13.0, 25.0]}
$ ./bin/ara5683 calculate 24.0 6.0 1.0 7.0 1
```

![Cifra principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interfaz web trilingüe |
| `GET /api/health` | `{"ok":true,"agent":"ara5683","port":56830}` |
| `GET /api/demo` | Demo determinista en JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib ligado solo a `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y los specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tu casa, rutinas y notas nunca salen de esta máquina; exportar e importar son archivos JSON locales bajo tu control.

## Límites honestos

Herramienta educativa y local: sin cuentas, sin rastreo, nada sale de este dispositivo. Enseña solo prevención y preparación y no reemplaza a los servicios de emergencia ni a profesionales calificados. En una emergencia, llama primero al número local de emergencia. La seguridad en el calor se planifica como un viaje: agua antes de la sed, sombra antes del mareo y las horas más calientes como horas de interior para los vulnerables.

## Pruebas

`make check` ejecuta `crystal tool format --check`, `crystal spec` (matemática del núcleo con caso verificado a mano, factor de ritmo, validación, límites educativos en los tres idiomas, export/import local, página trilingüe, ejemplo de accesibilidad - enlace de salto, foco visible, aria-live, movimiento reducido, texto alternativo - READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Parte de la familia ARA (56xx · Seguridad y Primeros Auxilios, educativo).
