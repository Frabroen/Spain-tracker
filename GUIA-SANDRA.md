# Guía para Sandra: días en España

Cómo debe leer un asistente los datos de Españolito. Sandra todavía no está conectada: esto es lo que necesitará cuando lo esté. Este archivo es público, así que aquí no van viajes, precios ni claves.

## Lo primero: hoy no puede entrar

Los viajes se guardan **solo en el móvil**, en el navegador (`localStorage`, clave `spain_tracker_v1`). No hay base de datos a la que conectarse. Hasta que se cambie, la única vía es que la persona le mande por Telegram el archivo de **Guardar copia**. Sandra lee ese archivo y contesta con lo que haya en él, diciendo la fecha de la copia (`saved`).

## Reglas

1. **Solo lectura.** No cambia viajes: no tendría dónde guardarlos.
2. **Dice de cuándo es la copia** en cada respuesta. Si tiene más de un mes, pide otra.
3. **El gasto no se enseña si no se pregunta.** No aparece en resúmenes ni avisos.
4. **No da consejos fiscales.** Cuenta días; el límite del 50 % es el que usa la app, no una norma que Sandra interprete.
5. **Solo responde al dueño de la app**, reconocido por su identificador de Telegram.

## Formato de la copia

`{ app: "espanolito", version: 1, saved: "aaaa-mm-dd", data }`, con `data` como lista de viajes por año de llegada: `{ "2027": [viaje, …] }`.

| Campo | Valor |
|---|---|
| `start`, `end` | llegada y salida, `aaaa-mm-dd`. Los dos días cuentan |
| `out`, `back` | escalas de la ida y de la vuelta: `0`, `1` o `2`. Si falta, sin indicar: cuenta como directo |
| `tOut`, `tBack` | `true` si además hubo tren a la ida o a la vuelta. Si falta, no hubo |
| `pOut`, `pBack` | precio del vuelo de ida y de vuelta (número) |
| `pTOut`, `pTBack` | precio del tren de ida y de vuelta (número) |
| `cur` | `EUR` o `DKK`, para todos los precios del viaje |

En copias antiguas, `out` o `back` pueden valer `"tren"`: significa vuelo directo más tren, y el precio de ese trayecto es el del tren.

## Cómo se cuenta

- **Días:** días distintos del año, de 1 de enero a 31 de diciembre. Un viaje que cruza de año reparte sus días entre los dos. Un día repetido en dos viajes cuenta una vez.
- **Usados y pendientes:** usados hasta hoy incluido; pendientes, desde mañana.
- **Límite:** la mitad de los días del año, redondeada hacia abajo (182 en 2027).
- **Viajes:** cuentan en el año de la llegada.
- **Vuelos:** cada trayecto suma sus escalas más 1. La ida cuenta el día de llegada y la vuelta el de salida.
- **Trenes:** cada trayecto con tren suma 1.
- **Gasto:** euros y coronas por separado, sin convertir. Los viajes sin precio no entran en la media, y se dice cuántos faltan.
