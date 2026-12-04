# KokoCam

**Cámara virtual con tus expresiones sobre un avatar 3D.**

KokoCam muestra tus ojos y tu boca reales sobre un modelo 3D que acompaña los giros de tu cabeza, y lo entrega como cámara virtual para OBS o videollamadas.

## ⬇️ Descargar

**[Descargar la última versión](https://github.com/LeoRidner/KokoCam-releases/releases/latest)**

Bajá el archivo que termina en `-setup.exe`. El `latest.json` lo usa la app para actualizarse: no hace falta descargarlo.

## Qué podés hacer

- **Seguimiento de cara:** el modelo gira y se mueve con tu cabeza.
- **Fondo transparente en OBS**, sin pantalla verde.
- **Elegir modelos** de la galería online o importar los tuyos en formato GLB.
- **Acomodar ojos y boca:** posición, tamaño, forma, difuminado y color.
- **Pintar sobre el modelo** lo que quieras: bigote, barba, dibujos.

## Requisitos

- Windows 11 (es donde se probó).
- Una cámara web.
- Permisos de administrador para instalar y actualizar.

## Instalación

1. Ejecutá el instalador.
2. Si aparece **"Windows protegió su PC"**, tocá **Más información** y después **Ejecutar de todas formas**. Pasa porque la app todavía no tiene un certificado de firma. Descargala solo desde esta página.
3. Aceptá el pedido de administrador y seguí los pasos.

La cámara virtual **KokoCam** se instala junto con la app.

## Primeros pasos

1. Abrí KokoCam y elegí tu **Cámara**.
2. Con **Modelo ▾** elegí un modelo. Viene incluido un robot; hay más en la pestaña **Online**.
3. Con **Ajustar rasgos** acomodá tus ojos y tu boca sobre el modelo.

## Usarlo en OBS

1. Dejá KokoCam abierta.
2. Agregá una fuente **Dispositivo de captura de video** y elegí **KokoCam**.
3. Poné resolución personalizada **1920×1080** y formato de video **ARGB**, que es el que conserva la transparencia.

## Otros programas

| Programa | Resultado |
|---|---|
| OBS | Funciona, con transparencia |
| Chrome y Edge | Funciona, con un color de fondo en lugar de transparencia |
| App Cámara de Windows y apps de la Tienda | No ven la cámara |
| Discord, WhatsApp, Telegram, Zoom, Teams | Sin probar |

Solo **un programa a la vez** puede leer la cámara. Para usarla en dos, hacé que OBS la lea y comparta su propia cámara virtual.

## Atajos

| Tecla | Acción |
|---|---|
| H | Ocultar o mostrar el panel |
| G | Ver el color de fondo |
| F | Pantalla completa |
| P | Pintar |
| Ctrl+Z / Ctrl+Y | Deshacer / rehacer |

## Actualizaciones

Cuando hay una versión nueva, aparece un botón arriba del panel. No se instala nada sin que lo aceptes. Tus modelos, ajustes y dibujos se conservan.

## Tus datos y tu privacidad

- El seguimiento de la cara se hace **en tu PC**.
- La app se conecta a internet para la galería online y para buscar actualizaciones. El motor de la ventana (WebView2, de Microsoft) además abre conexiones por su cuenta.
- Tus cosas se guardan en `%LOCALAPPDATA%\KokoCam\user-data`.

## Si algo falla

| Problema | Qué revisar |
|---|---|
| La cámara web no abre | Que no la esté usando otro programa; la app reintenta sola |
| Pantalla verde y amarilla con texto en inglés | KokoCam está cerrada o todavía arrancando |
| El fondo no es transparente en OBS | Elegí el formato **ARGB** en la fuente |
| No aparece la cámara KokoCam en OBS | Cerrá y volvé a abrir OBS |

El botón **Abrir registro** muestra el registro de la sesión. Incluye rutas y nombres de archivos de tu PC: revisalo antes de compartirlo.

## Desinstalar

Desde **Configuración → Aplicaciones** de Windows. También se quita la cámara virtual; tus datos quedan en su carpeta.

## Licencia

© LeoRidner. Todos los derechos reservados.
La cámara virtual deriva de [UnityCapture](https://github.com/schellingb/UnityCapture) (licencia MIT).
