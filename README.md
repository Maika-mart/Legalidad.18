# Invitación Mis 18 — Maika ✨

Landing page interactiva, editorial y responsive (mobile-first) con estética **Brown Birthday Vibes**, lista para publicar en **GitHub Pages**.

## Cómo personalizar los datos

Abrí `index.html` y buscá el bloque `EVENT_CONFIG` al comienzo del `<script>`:

```js
const EVENT_CONFIG = {
  // Texto visible de la fecha en el Ticket (Boarding Pass)
  dateDisplay: "Sábado 16 de Enero",

  // Fecha en formato editorial para la barra superior (MES | DÍA | HORA)
  metaMonth: "ENE",
  metaDay: "16",
  metaHour: "21:00 HS",

  // Fecha y hora objetivo para la Cuenta Regresiva (formato ISO con zona horaria Argentina -03:00)
  targetDateISO: "2027-01-16T21:00:00-03:00",

  // Hora y dirección visibles en el Ticket
  timeDisplay: "21:00 hrs",
  addressDisplay: "Luis Dávila 763 (Llavallol)",

  // Número de WhatsApp destino (código país + área + número, sin '+' ni espacios)
  whatsappNumber: "54911XXXXXXXX",

  // Link de la Playlist Colaborativa de Spotify
  spotifyUrl: "https://open.spotify.com/playlist/..."
};
```

1. **Fecha del evento:** editá `dateDisplay`, la barra editorial (`metaMonth`, `metaDay`, `metaHour`) y `targetDateISO` (para la cuenta regresiva en vivo).
2. **Número de WhatsApp:** reemplazá `"54911XXXXXXXX"` por tu número real en formato internacional sin signos ni espacios (ej. `"5491123456789"`). Se usa tanto para el formulario de confirmación (RSVP) como para el **Buzón de Ideas**.

## Publicar en GitHub Pages

1. Creá un repositorio nuevo en GitHub y subí `index.html` en la raíz.
2. En el repositorio, andá a **Settings → Pages**.
3. En **Build and deployment**, elegí **Deploy from a branch**, seleccioná `main` y carpeta `/ (root)`, y guardá.
4. En un par de minutos tu invitación quedará online para compartir el link por WhatsApp.
