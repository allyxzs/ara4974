# Curador de Diseño de Juguetes · ARA 4974

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4974/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4974/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Curador de Diseño de Juguetes logo">

**Curador de diseño de juguetes con selección comentada, criterios, rankings personales y recomendaciones locales.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Curador de diseño de juguetes con selección comentada, criterios, rankings personales y recomendaciones locales. La demo es offline y determinista: misma entrada, misma salida, siempre.

- Clasifica por la casa que realmente tienes: material a mano, minutos y planos en este dispositivo vencen a cualquier top diez global.
- Diseña juguetes para las manos que los sostendrán: sin piezas pequeñas desmontables para niños pequeños, bordes redondeados en todo y prueba de juego antes del acabado.
- El progreso es información, no presión: una semana de taller más lenta es un dato para el plan, y el tiempo de curado y el descanso de manos y ojos van antes que la prisa por la entrega.
- Todo queda en este dispositivo: exporta una copia JSON local bajo tu control; nada sobre tu casa, tus planos, tus fotos de la casa o ti se envía a ningún lugar.

![Screenshot](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:49740> — EN por defecto, PT/ES en el selector (preferencia guardada).

## Ejemplo real (demo determinista)

Entradas (ver `exemplo/entrada.json`):

- **Elementos por clasificar (prototipos de juguetes)** = `38.0`
- **Ya clasificados** = `9.5`
- **Clasificados por semana** = `2.0`
- **Semanas de curaduría** = `10.0`

Salidas:

- **Falta clasificar**: `28.5`
- **Necesario por semana**: `2.85`
- **Proyección de clasificados**: `29.5`
- **Progreso hasta aquí (%)**: `25.0`

```console
$ ./bin/ara4974 demo
Toy Design Curator
{"agent": "ara4974", "name": "Toy Design Curator", "inputs": [38.0, 9.5, 2.0, 10.0], "result": [28.5, 2.85, 29.5, 25.0]}
$ ./bin/ara4974 calculate 38.0 9.5 2.0 10.0 1
```

![Cifra principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interfaz web trilingüe |
| `GET /api/health` | `{"ok":true,"agent":"ara4974","port":49740}` |
| `GET /api/demo` | Demo determinista en JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib ligado solo a `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y los specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tus planos y fotos de la casa nunca salen de esta máquina; exportar e importar son archivos JSON locales bajo tu control.

## Límites honestos

Herramienta educativa y local: sin cuentas, sin rastreo, nada sale de este dispositivo, y los planos y fotos de la casa quedan solo en este dispositivo. Respeta los derechos de diseño; usa planos comerciales bajo su licencia. Estructura, electricidad y gas son trabajo de profesionales habilitados. Diseña juguetes para las manos que los sostendrán: sin piezas pequeñas desmontables para niños pequeños, bordes redondeados en todo y prueba de juego antes del acabado.

## Pruebas

`make check` ejecuta `crystal tool format --check`, `crystal spec` (matemática del núcleo con caso verificado a mano, factor de ritmo, validación, límites educativos en los tres idiomas, export/import local, página trilingüe, ejemplo de accesibilidad - enlace de salto, foco visible, aria-live, movimiento reducido, texto alternativo - READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Parte de la familia ARA (49xx · Diseño, Objetos e Interiores).
