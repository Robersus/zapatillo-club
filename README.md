# zapatillo-club

Formulario web de **Club de Clientes** para restaurantes. El ejemplo está armado para
la Taquería El Zapatillo, pero la página es genérica: se re-marca para cualquier otro
restaurante cambiando un solo bloque de configuración.

## Archivos

| Archivo | Para qué sirve |
|---|---|
| `index.html` | La página del formulario. Una sola página, sin dependencias externas. |
| `club-clientes.xlsx` | Plantilla para subir a Google Drive / Google Sheets, donde n8n guarda cada registro. |

## Cómo conecta con n8n

El formulario hace `POST` con `Content-Type: application/json` al webhook:

- **Producción:** `https://solutionsmx.app.n8n.cloud/webhook/formulario`
- **Pruebas:** `https://solutionsmx.app.n8n.cloud/webhook-test/formulario`

Para probar con el botón *"Escuchar el evento de prueba"* de n8n, abre la página con
`?test=1` al final de la URL (o pon `modoPrueba: true` en la configuración).

Si el navegador bloquea la petición por CORS, la página reintenta automáticamente en
modo `no-cors` enviando el mismo JSON como texto plano, así el registro no se pierde.

### Campos que se envían

```json
{
  "negocio": "Taquería El Zapatillo",
  "giro": "taqueria",
  "nombre": "María López Hernández",
  "telefono": "5512345678",
  "correo": "maria.lopez@ejemplo.com",
  "cumpleanos": "1992-03-14",
  "sucursal": "Centro",
  "favorito": "Tacos al pastor",
  "comoNosConocio": "Recomendación",
  "calificacion": 5,
  "comentarios": "Muy buena atención.",
  "promociones": "Sí",
  "privacidad": "Sí",
  "fecha": "28/07/2026, 14:32:05",
  "timestamp": "2026-07-28T20:32:05.412Z",
  "origen": "formulario-web"
}
```

## El Excel

`club-clientes.xlsx` tiene cuatro hojas:

- **Clientes** — los encabezados de la fila 1 son idénticos a los campos del JSON, para que
  el nodo *Google Sheets → Append Row* de n8n los empareje solo con "Map Automatically".
  Incluye listas desplegables y validación de la calificación (1 a 5).
- **Catalogos** — las listas de sucursales, platillos y "cómo nos conociste". Deben coincidir
  con el bloque `CONFIG` de `index.html`.
- **Resumen** — totales, porcentaje que acepta promociones, calificación promedio y registros
  por sucursal. Son fórmulas: se actualizan solas conforme entran filas nuevas.
- **Instrucciones** — pasos de conexión y un registro de ejemplo con el formato esperado.

Súbelo a Google Drive y ábrelo con Google Sheets antes de conectarlo en n8n.

## Reutilizar la página en otro restaurante

Todo lo específico del negocio vive en el objeto `CONFIG`, al inicio del `<script>` de
`index.html`:

```js
const CONFIG = {
  webhook:     'https://.../webhook/formulario',
  webhookTest: 'https://.../webhook-test/formulario',
  modoPrueba:  false,

  negocio:   'Taquería El Zapatillo',
  giro:      'taqueria',
  logo:      '🌮',
  subtitulo: 'Regístrate en nuestro Club de Clientes...',
  beneficios: ['🎁 Regalo de cumpleaños', '🔥 Promos exclusivas', '⭐ Puntos por visita'],

  sucursales:     ['Centro', 'Plaza Norte', 'Sucursal Sur'],
  platillos:      ['Tacos al pastor', '...'],
  comoNosConocio: ['Recomendación', '...'],

  avisoPrivacidad: '#',
  mensajeExito:    '¡Bienvenido al club!',
};
```

Los colores se cambian en las variables CSS de `:root` (`--color-primario`,
`--color-secundario`, `--color-fondo`). No hay que tocar nada más.

## Otros detalles

- Validación en el navegador: nombre, teléfono de 10 dígitos (con formato automático),
  correo opcional y aviso de privacidad obligatorio.
- Campo trampa oculto (*honeypot*) para descartar bots sin molestar al usuario.
- Diseño responsivo, pensado primero para celular.
