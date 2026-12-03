# Kahoot del equipo SIANCO – Sexto día de la novena

Página estática (sin servidor propio). Funciona con GitHub Pages.

## Publicar
1. Crea un repositorio en GitHub y sube `index.html` y `logo.png` a la raíz.
2. Settings → Pages → Source: *Deploy from a branch* → rama `main`, carpeta `/ (root)`.
3. Espera 1–2 minutos. Tu página queda en `https://TU-USUARIO.github.io/NOMBRE-REPO/`.

## Usar
- **Administrador (pantalla grande):** abre `https://TU-USUARIO.github.io/NOMBRE-REPO/?admin`
  Se muestra el QR y el código de sala. Cuando todos hayan entrado, pulsa «Iniciar Kahoot».
- **Participantes:** escanean el QR (o escriben el código de sala), eligen avatar y nombre.

## Notas
- La conexión es directa entre celulares y el computador del administrador (WebRTC con PeerJS).
  El administrador debe mantener esa pestaña abierta durante todo el juego.
- Hace falta internet en todos los dispositivos. Si algún celular no conecta, prueba con otra red (datos móviles o el mismo Wi-Fi).
- Si recargas la pantalla del administrador, el código de sala se conserva pero la partida se reinicia.
- Las preguntas están en la constante `Q` dentro de `index.html`.
