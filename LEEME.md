# Ventana de aplicación · Viento Sur

App web para pulverización terrestre. Calcula hora por hora el riesgo de inversión térmica, el viento, la dirección, las ráfagas, el Delta T y la vida media de la gota. Con eso arma un semáforo y busca la mejor franja para aplicar en cualquier lote. Todo está en un solo archivo: `index.html`.

## Cómo publicarla en GitHub Pages

1. En GitHub, creá un repositorio nuevo (por ejemplo `ventana-aplicacion`) y marcalo como **Public**.
2. Entrá al repositorio, tocá **Add file → Upload files**, subí `index.html` (y este `LEEME.md` si querés) y tocá **Commit changes**.
3. Andá a **Settings → Pages**. En *Build and deployment*, elegí **Deploy from a branch**, la rama **main** y la carpeta **/ (root)**, y tocá **Save**.
4. En uno o dos minutos la app queda en `https://TU-USUARIO.github.io/ventana-aplicacion/`.

Para actualizarla, subí un `index.html` nuevo en el mismo repositorio: reemplaza al anterior.

## Uso

- **Elegir el lote:** con *Usar mi ubicación* (GPS, ideal parado en el lote), con *Elegir en el mapa*, o cargando latitud y longitud a mano. *Guardar lote* lo deja guardado en ese celular o computadora.
- **Período:** elegís 24, 36 o 48 h, desde la próxima hora en punto.
- **Exportar:**
  - *Descargar PDF*: en la ventana de impresión, elegí "Guardar como PDF".
  - *Imagen del semáforo*: en el celular se puede compartir directo a WhatsApp.
  - *Planilla (CSV)*: se abre en Excel.
  - *Enviar por WhatsApp*: manda la mejor franja con un link. Quien lo abre ve el semáforo del mismo lote, calculado en ese momento.

## Fuente de datos y uso comercial

La app usa la API gratuita de Open-Meteo, que es solo para uso **no comercial**, con un máximo de 10.000 consultas por día y la mención de Open-Meteo como fuente. Cada vez que alguien calcula una ventana se hacen 2 consultas. Si la app se vuelve parte de un servicio pago de Viento Sur, conviene contratar un plan comercial de Open-Meteo: <https://open-meteo.com/en/pricing>.

## Criterios

Son los mismos del informe de Viento Sur. Están en la sección *Criterios del semáforo* de la app, y las fuentes aparecen al final (INTA EEA Oliveros para el Delta T y la vida media de la gota).

## Windguru
- Debajo del semáforo, la app muestra el **widget oficial y gratuito de Windguru** (modelo WG, hora por hora, en km/h) para el spot que se elija. Por defecto es el 8170 (Necochea). El número de spot está en la dirección de la página: windguru.cz/**8170**.
- El spot se guarda con cada lote y viaja en el link compartido (`&wg=8170`).
- Windguru permite hasta 20 widgets por sitio. El widget se ve en la página publicada en GitHub, no al abrir el archivo desde la computadora.
- **Viento ajustado a Windguru** (activado por defecto; se puede apagar en el panel): el viento del semáforo es el promedio de GFS, ICON y ECMWF, y las ráfagas son ese viento × 1,7. Es una calibración provisoria, hecha con el parte de la skill del 08/12/2026 en Necochea. Contra Windguru, el error medio del viento bajó de 4,1 a 1,8 km/h y el de las ráfagas, de 9,8 a 4,1 km/h. El semáforo de viento y ráfagas coincidió en 21 de 31 horas, contra 12 de 31 sin el ajuste. Se va a recalibrar con más partes. El factor está en la constante `AJ` de `index.html`.
- Si igual no coincide con la tabla de Windguru, manda Windguru.
- Para que el semáforo se calcule directamente con los datos de Windguru, hace falta su autorización o una cuenta con acceso a datos. El navegador no deja leer el widget porque viene de otro sitio. Copiar los datos de la página sin permiso va contra sus condiciones de uso.
