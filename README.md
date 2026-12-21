# Tiempo

App del tiempo para Android, ligera y sin anuncios. Previsión detallada, radar, mar, calidad del aire, terremotos y avisos, todo en una app de **113 KB**.

**[Descargar la última versión](../../releases/latest)** · Android 8.0 o superior

## Qué ofrece

**Hoy y los próximos 10 días**
- Temperatura, sensación térmica, máxima y mínima, humedad, punto de rocío, presión, nubes, visibilidad, índice UV, amanecer, atardecer y horas de luz.
- Viento con dirección y rachas, coloreados según su fuerza.
- Previsión por horas con el % de probabilidad y los mm de lluvia de cada hora.
- Lluvia de los próximos minutos (cada 15 min) y cuántos mm caerán en el día, con aviso cuando la cantidad es poco probable.
- Cada día se abre con su detalle; los avisos oficiales de AEMET aparecen en el día al que afectan.
- Varias ciudades, con búsqueda por nombre.

**Radar**
- Lluvia medida por el radar en las últimas horas y previsión de las próximas, en un mapa a pantalla completa.
- Animación, zoom y un botón para volver a tu ciudad.

**Mar**
- Temperatura del agua, altura y dirección de las olas, periodo y estado del mar con la escala Douglas (la que usa AEMET).
- Levante o poniente, viento y rachas, hora a hora y para 7 días.
- **¿Día de playa?**: una nota para cada día (Ideal, Buena, Regular o Mala) que junta temperatura, agua, viento, oleaje, lluvia y nubes, y explica qué es lo que más pesa.

**Calidad del aire y polen**
- Índice europeo de calidad del aire, de Muy buena a Extremadamente mala, con PM2,5, PM10, NO₂, ozono, SO₂ y polvo en suspensión (calima).
- Polen por tipo (olivo, gramíneas, etc.) con su nivel, en temporada.

**Terremotos**
- Los terremotos de los últimos 10 días cerca de tus ciudades, del Instituto Geográfico Nacional, con su magnitud y distancia.

**Avisos y notificaciones** (todos opcionales)
- Lluvia: elige la intensidad, la probabilidad y con cuánta antelación.
- Avisos oficiales de AEMET: amarillo, naranja o rojo.
- Índice UV alto.
- Terremotos cercanos a partir de la magnitud que elijas.
- Resumen de la mañana a la hora que elijas: temperaturas, lluvia, UV y si es buen día de playa.

**Widget** para la pantalla de inicio que se adapta a cualquier tamaño: desde solo la temperatura hasta las próximas horas y varios días.

## Por qué es diferente

| | Tiempo |
|---|---|
| Tamaño de la app | 113 KB |
| Memoria en uso | Unos 24 MB en un OPPO Find X5 Pro y unos 64 MB en un OPPO A80 tras recorrer todas las pantallas |
| Arranque en frío | Unos 0,2 segundos (OPPO Find X5 Pro) |
| Anuncios | Ninguno |
| Rastreo y analíticas | Ninguno: la app solo se conecta a las fuentes de datos de abajo |
| Cuenta o registro | No hace falta |
| Ubicación | No la pide: tú eliges tus ciudades |
| Segundo plano | Nada, salvo que actives algún aviso. Entonces Android la despierta cada pocas horas, solo con red y agrupada con otras tareas |
| Batería | Sin servicios permanentes ni GPS |

Está escrita en Java puro, sin librerías externas, con los iconos dibujados en código. Se adapta a pantallas pequeñas y a la letra grande del sistema.

## Instalar y actualizar

1. Descarga el APK de la [última versión](../../releases/latest) desde el móvil.
2. Ábrelo y, si Android lo pide, permite instalar apps de esa fuente.
3. Para actualizar, en la app ve a **Opciones → Buscar actualización**. La app también lo comprueba sola una vez al día.

¿Ideas, mejoras o algún fallo? En la app, **Opciones → Enviar opinión**.

## Permisos

- **Internet y estado de la red**: para descargar la previsión.
- **Notificaciones**: solo para los avisos que actives.
- **Arranque del móvil**: para volver a programar los avisos tras reiniciar.
- **Instalar apps**: solo para instalar las actualizaciones que tú aceptes.

## Fuentes de datos

- Previsión, mar y calidad del aire: [Open-Meteo.com](https://open-meteo.com/) (licencia [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)). Los datos de mar y de calidad del aire y polen vienen del programa europeo Copernicus (CAMS y Copernicus Marine).
- Avisos oficiales: [AEMET](https://www.aemet.es/), Agencia Estatal de Meteorología.
- Terremotos: [IGN](https://www.ign.es/), Instituto Geográfico Nacional.
- Radar: [RainViewer](https://www.rainviewer.com/).
- Mapas: © colaboradores de [OpenStreetMap](https://www.openstreetmap.org/copyright).

Este repositorio solo guarda las versiones publicadas (APK).
