# Tiempo

App del tiempo para Android, ligera y sin anuncios. Previsión detallada, radar, viento, mar y playas, incendios, calidad del aire, terremotos y avisos, todo en una app de **186 KB**.

**[Descargar la última versión](../../releases/latest)** · Android 8.0 o superior

## Qué ofrece

**Hoy y los próximos 10 días**
- Temperatura, sensación térmica, máxima y mínima, humedad, punto de rocío, presión, nubes, visibilidad, índice UV, amanecer, atardecer y horas de luz.
- Viento con dirección y rachas, coloreados según su fuerza.
- Previsión por horas con el % de probabilidad y los mm de lluvia de cada hora.
- **Histórico de lluvia**: lo que ha llovido en la última hora, 12 h y 24 h, con el pluviómetro de AEMET más cercano cuando lo hay.
- Lluvia de los próximos minutos (cada 15 min) y cuántos mm caerán en el día, con aviso cuando la cantidad es poco probable.
- **Riesgo de incendio** del día en tu zona (España), con el nivel oficial de AEMET.
- **Fase de la luna**, cuánto falta para la llena y las fechas de las próximas fases.
- **Compartir**: manda la previsión del día que estés viendo, en un texto corto, por la app que quieras.
- Cada día se abre con su detalle; los avisos oficiales de AEMET aparecen en el día al que afectan.
- Varias ciudades, con búsqueda por nombre o, si quieres, con tu ubicación.
- **Con [H2O](https://github.com/TheTitanESP/h2o-app)**, la app de avisos para beber agua: si lo eliges allí, recibe los nombres de tus ciudades y el clima medio y la temperatura prevista de una, sin sus coordenadas. Ninguna otra app puede leerlos.

**Radar**, en un mapa a pantalla completa con zoom y un botón para volver a tu ciudad, con cinco capas:
- **Lluvia**: la medida por el radar en las últimas horas y la previsión de las próximas, con animación. La previsión tiene más detalle alrededor de tu ciudad y al ampliar el mapa.
- **Viento**: flechas hacia donde va, con colores según la velocidad, para las próximas 24 horas. Amplía la zona que quieras y toca un punto para ver su viento y sus rachas.
- **Incendios**: el riesgo de AEMET coloreado por zonas y los focos de calor vistos por los satélites de la NASA en las últimas 24 h, con las flechas del viento encima y una barra de horas. Toca un foco para ver cuándo se vio, el viento allí en las próximas 12 horas y si va a girar o arreciar. Es orientativo: no sirve para decidir en un incendio; si ves uno, llama al 112.
- **Playas**: las zonas de baño oficiales cercanas con la calidad de su agua (Excelente, Buena, Suficiente o Insuficiente).
- **Terremotos**: los de los últimos 10 días en España y alrededores, con su tamaño y color según la magnitud. Toca uno para ver dónde, cuándo y a qué distancia.

Playas, terremotos y focos solo se descargan cuando tocas su capa. La previsión de lluvia y de viento se pide junta y se guarda una hora.

**Mar**
- Temperatura del agua, altura y dirección de las olas, periodo y estado del mar con la escala Douglas (la que usa AEMET).
- Levante o poniente, viento y rachas, hora a hora y para 7 días.
- **¿Día de playa?**: una nota para cada día (Ideal, Buena, Regular o Mala) que junta temperatura, agua, viento, oleaje, lluvia y nubes, y explica qué es lo que más pesa.
- **Bandera estimada** (verde, amarilla o roja) según el oleaje, el viento y la corriente. Con un aviso de AEMET en vigor nunca sale verde, y se ve el aviso con su horario. Es un cálculo orientativo, no la bandera oficial de la playa.
- **Calidad del agua oficial** de las playas más cercanas, con acceso al mapa.
- En ciudades de interior muestra el mar de la playa más cercana; si está a más de 100 km, Mar y Playas no aparecen.

**Calidad del aire y polen**
- Índice europeo de calidad del aire, de Muy buena a Extremadamente mala, con PM2,5, PM10, NO₂, ozono, SO₂ y polvo en suspensión (calima).
- Polen por tipo (olivo, gramíneas, etc.) con su nivel, en temporada.

**Terremotos**
- Los terremotos de los últimos 10 días cerca de tus ciudades, del Instituto Geográfico Nacional, con su magnitud y distancia. Al tocar uno se abre el mapa con el epicentro marcado.

**Avisos y notificaciones** (todos opcionales)
- Lluvia: elige la intensidad, la probabilidad y con cuánta antelación.
- Avisos oficiales de AEMET: amarillo, naranja o rojo.
- Índice UV alto.
- **Helada**: si la mínima va a bajar a 2°, 0° o -3°, hasta 24 horas antes y una vez por noche.
- **Viento fuerte**: con rachas desde 50, 70 o 90 km/h, hasta 24 horas antes y una vez al día.
- Terremotos cercanos a partir de la magnitud que elijas.
- **Incendios**: focos de calor detectados por satélite a 10, 25, 50 o 100 km de tus ciudades.
- Resumen de la mañana a la hora que elijas: temperaturas, lluvia, UV y si es buen día de playa.
- **Horas de silencio**: en el tramo que elijas, los avisos llegan sin sonido ni vibración. Los rojos de AEMET y los de incendios suenan siempre, salvo que el móvil esté en silencio o en No molestar.

**Widget** para la pantalla de inicio que se adapta a cualquier tamaño: desde solo la temperatura hasta las próximas horas y varios días, con la hora actual y la fase de la luna si hay sitio. El fondo se puede hacer transparente para que se vea tu foto; se ajusta desde el engranaje del propio widget.

**Sin conexión o con el servidor caído**
- Enseña lo último guardado, puesto al día con la previsión que ya traía y con la hora de los datos.
- Si una descarga falla, la app lo reintenta sola.

## Por qué es diferente

| | Tiempo |
|---|---|
| Tamaño de la app | 186 KB |
| Anuncios | Ninguno |
| Rastreo y analíticas | Ninguno: la app solo se conecta a las fuentes de datos de abajo, a sus dos webs de apoyo y a GitHub para buscar actualizaciones |
| Cuenta o registro | No hace falta |
| Ubicación | Solo si pulsas "Mi ubicación" al añadir una ciudad: una vez, aproximada y nunca en segundo plano |
| Segundo plano | Nada, salvo que actives algún aviso. Entonces Android la despierta cada pocas horas, solo con red y agrupada con otras tareas |
| Batería | Sin servicios permanentes ni GPS en segundo plano |

Está escrita en Java puro, sin librerías externas, con los iconos dibujados en código. Se adapta a pantallas pequeñas y a la letra grande del sistema.

## Instalar y actualizar

1. Descarga el APK de la [última versión](../../releases/latest) desde el móvil.
2. Ábrelo y, si Android lo pide, permite instalar apps de esa fuente. Si Play Protect pregunta, contesta en su ventana: puedes dejar que analice la app o abrir **Más detalles** para instalarla sin analizar. Si la cierras, no se instala.
3. La app avisa sola de las versiones nuevas al abrirla (como mucho una vez por hora). También puedes mirarlo en **Opciones → Buscar actualización**. Si la descarga se corta, lo reintenta sola.

¿Ideas, mejoras o algún fallo? En la app, **Opciones → Enviar opinión**.

## Permisos

- **Internet y estado de la red**: para descargar la previsión.
- **Notificaciones**: solo para los avisos que actives.
- **Arranque del móvil**: para volver a programar los avisos tras reiniciar.
- **Instalar apps**: solo para instalar las actualizaciones que tú aceptes.
- **Ubicación aproximada**: solo si usas "Mi ubicación"; Android te pide permiso en ese momento.

## Fuentes de datos

- Previsión, viento, mar, calidad del aire e histórico del clima: [Open-Meteo.com](https://open-meteo.com/) (licencia [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)). Los datos de mar y de calidad del aire y polen vienen del programa europeo Copernicus (CAMS y Copernicus Marine).
- Avisos oficiales, pluviómetros y riesgo de incendio: [AEMET](https://www.aemet.es/), Agencia Estatal de Meteorología.
- Focos de calor: [NASA FIRMS](https://firms.modaps.eosdis.nasa.gov/) (satélites VIIRS y MODIS).
- Calidad del agua de baño: [Agencia Europea de Medio Ambiente](https://www.eea.europa.eu/) (datos de Náyade en España).
- Terremotos: [IGN](https://www.ign.es/), Instituto Geográfico Nacional.
- Radar: [RainViewer](https://www.rainviewer.com/).
- Mapas: © colaboradores de [OpenStreetMap](https://www.openstreetmap.org/copyright).

La lluvia de los pluviómetros llega a través de las webs de la propia app (tiempo-app-djw.pages.dev y tiempo-app-reserva.netlify.app), que también dan los avisos, el riesgo de incendio y los terremotos si AEMET o el IGN no responden.

Este repositorio solo guarda las versiones publicadas (APK).
