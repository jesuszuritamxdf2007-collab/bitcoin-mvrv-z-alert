# Bitcoin MVRV-Z Alert (PWA)

## Qué incluye
- Aplicación web instalable en Android.
- Panel oscuro.
- Consulta experimental de MVRV-Z y precio realizado desde Explore21.
- Confirmación manual de que el MVRV-Z está en la zona verde del gráfico oficial.
- Comparación del precio BTC con el precio realizado.
- Alarma y notificación del navegador mientras la aplicación está abierta.

## Importante
Esta versión no garantiza notificaciones con la aplicación cerrada. Para alertas fiables en segundo plano se necesita un servicio alojado que consulte periódicamente los datos y envíe Web Push. La lectura del color verde no se automatizó porque no se debe inventar un umbral que no esté verificado con la escala del gráfico oficial.

Los endpoints de datos y el formato JSON pueden cambiar o restringir solicitudes desde el navegador (CORS). Si no carga, usa los enlaces de los gráficos y la app mostrará el error; será necesario adaptar el conector.

## Publicar gratis con GitHub Pages
1. Crea una cuenta en https://github.com/ si no tienes.
2. Crea un repositorio público llamado `bitcoin-mvrv-z-alert`.
3. Sube todos los archivos de esta carpeta a la raíz del repositorio.
4. En el repositorio entra a Settings > Pages.
5. En Build and deployment elige Deploy from a branch, selecciona `main` y `/ (root)`, y guarda.
6. Cuando GitHub Pages publique el sitio, abre la URL que te entrega GitHub en Chrome de Android.
7. En Chrome toca ⋮ > Instalar aplicación (o Añadir a pantalla principal).

Se requiere HTTPS para instalar una PWA. GitHub Pages proporciona HTTPS.

Datos: Explore21, CC BY 4.0. También se incluyen enlaces a Look Into Bitcoin y CoinGlass como gráficos de referencia.
