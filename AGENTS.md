# Castillo Studio — landing

Web pública del estudio: presentación y casos de éxito. Astro + Tailwind 4,
estática, desplegada en GitHub Pages sobre dominio propio.

**En producción: https://castillostudio.es**

## Comandos

```bash
npm run dev      # servidor de desarrollo en :4321
npm run build    # genera dist/
npm run preview  # sirve dist/
npm run brand    # regenera TODO el pack de marca y los assets de public/
npx astro check  # tipos; lo mismo que corre CI
```

## Ramas

- `develop` — rama por defecto y de trabajo. Aquí van todos los commits.
- `main` — lo publicado. Solo entra por pull request desde `develop`.

Cada push a `main` despliega. **Emilio mezcla los PR**, no los mezcles tú.

## Issues

Un bug o una mejora que no se resuelva en el cambio en curso se abre como issue
(`bug` o `enhancement`) y se añade al tablero del estudio con el campo `Proyecto` en
*Landing*. El PR que lo resuelve lleva `Closes #N`. **Los issues de este repositorio
son públicos**, como el código: lo que no deba verse fuera no se apunta aquí.

## Reglas que no son negociables

### La marca se genera, no se edita

Todo lo que hay en `brand/` y los iconos de `public/` salen de
`scripts/build-brand.mjs`. Editar un SVG a mano es trabajo que el siguiente
`npm run brand` borra. Para cambiar el logotipo se toca el script.

El script dibuja el isotipo por geometría y convierte Montserrat a curvas
(descargándola a `.cache/fonts/`), así que los SVG no dependen de que la
tipografía esté instalada.

**La A de "CASTILLO" es siempre el isotipo**, nunca la A de la tipografía. Es el
rasgo que identifica la marca. Referencia visual original en
`brand/referencias/brand-board.jpeg`.

### Hay dos azules y no son intercambiables

- `#3B82F6` (`blue`) — el punto del isotipo y superficies grandes.
- `#1D4ED8` (`blue-ink`) — **todo el texto pequeño y los botones sobre fondo
  claro**. El azul de marca sobre blanco da 3,1:1 y WCAG AA pide 4,5:1.

La página está en 100 de accesibilidad en Lighthouse. No la bajes.

### El dominio vive en tres sitios a la vez

Si cambia el dominio, hay que tocar los tres o se pelean:

1. `public/CNAME` — **manda sobre los ajustes de la interfaz de GitHub**. Viaja
   dentro del artefacto y reconfigura el dominio propio en cada despliegue. Si
   dice algo distinto de lo que hay en Settings → Pages, gana el archivo y tira
   abajo el certificado. Ya pasó una vez.
2. `SITE_URL` en `.github/workflows/deploy.yml` — de ahí salen el canonical, el
   Open Graph y el sitemap.
3. Los registros DNS en DonDominio (documentados en `CastilloStudio/interno`).

## Estructura

```
src/
  pages/index.astro          la única página
  pages/404.astro
  pages/casos/[id].astro     una página por caso
  pages/casos/trastienda/manual.astro   el manual del panel de Trastienda
  pages/robots.txt.ts        endpoints: se generan para seguir al dominio
  pages/manifest.json.ts
  pages/llms.txt.ts          resumen para asistentes, de los mismos datos
  content/manuales/          COPIADO: npm run manual:trastienda
  components/                una sección por componente
  content/casos/*.md         los casos, con esquema tipado en content.config.ts
  layouts/Base.astro         SEO, Open Graph, datos estructurados
  styles/global.css          tokens de marca sobre Tailwind 4 (@theme)
  config.ts                  nombre, claim, correo, navegación
brand/                       GENERADO
scripts/build-brand.mjs      el generador
docs/marca.md                guía de marca
```

Añadir un caso de éxito es crear un `.md` en `src/content/casos/` con el
frontmatter del esquema, y su icono cuadrado en `src/assets/casos/`. No hace
falta tocar código. Un caso que se enseña a fondo (Trastienda) añade
`funciones`, `capturas` (en `src/assets/casos/<caso>/`), `manual` y `compartir`
(la imagen de la tarjeta del enlace), todos opcionales. Si el resumen pasa de
160 caracteres, `descripcion` es lo que ven buscadores y tarjetas.

Los casos se escriben para quien podría encargarnos algo, no para otro
desarrollador: **nada técnico** (ni nombres de frameworks, ni «firmware», ni
«despliegue»), y **nada obvio** («probada», «rápida»): lo que cualquiera da por
hecho, dicho en voz alta, resta confianza en vez de sumarla.

### El manual de Trastienda no se escribe aquí

Vive en el repositorio de Trastienda (`docs/manual/`), al lado del código que
describe, y se trae con `npm run manual:trastienda` (desde `../trastienda`).
Lo que se edite en `src/content/manuales/` lo pisa la siguiente copia. Se
publica en `/casos/trastienda/manual/` y, en texto, en
`/casos/trastienda/manual.md`.

### Asistentes

`robots.txt` deja entrar a todos los rastreadores, también los de asistentes,
a propósito. `llms.txt` se genera con los casos y el manual: si cambia un caso,
cambia solo.

## Contexto del negocio

Castillo Studio lo fundan **Emilio Castillo y Alejandro Castillo**. Es un
estudio de desarrollo de software **y hardware**. El
argumento de venta es que cubre el recorrido completo —placa, firmware, cloud,
producto, instalador y soporte— y hay prueba de ello en la propia organización:

- **AquaCore** (`CastilloStudio/aquacore`, privado) — ecosistema IoT, ESP32 +
  MQTT/TLS + PostgreSQL + Next.js, hardware en KiCad. Vivo en aquacorelabs.es.
- **Bitácora** (`CastilloStudio/bitacora`, privado) — producto propio: aplicación
  .NET de escritorio para consultas de psicología, que se distribuye en
  bitacora.castillostudio.es (repo `CastilloStudio/bitacora-descargas`, público).
- **Trastienda** (`CastilloStudio/trastienda`, privado) — base de comercio
  electrónico que se copia por cliente: Medusa v2 + Next.js, preparada para
  vender en España.

Al escribir copy, la prueba de trabajo entregado manda sobre el discurso de
agencia.

### Vuelvo: producto en desarrollo

Vuelvo by CastilloStudio se presenta en `#en-desarrollo` y `/casos/vuelvo/`.
`estado: en-desarrollo` lo separa de «Cosas que ya están funcionando». El contenido
público vive en `src/content/casos/vuelvo.md`; pautas e imágenes en `docs/vuelvo.md`.
No anunciar como disponibles Wallet, NFC, acceso por código, canjes, reservas o
planes de pago hasta validar su estado. No enlazar el repositorio privado ni la
demo local. La planificación y las dependencias externas viven en el contexto
privado del estudio y en el repositorio de producto.

### Setas: app en pruebas

Está en `#en-desarrollo` y `/casos/setas/` (`src/content/casos/setas.md`). La
política de privacidad (`/setas/privacidad/`) y el soporte (`/setas/soporte/`) son
las direcciones que piden App Store y Google Play: **no cambiarlas de sitio**. Al
salir en las tiendas se cambian `disponibilidad` y `web`. Nunca decir ni insinuar
que la app sirva para saber si una seta se come. Las fotos de setas de las capturas
llevan autor y licencia en el pie.

## Este repositorio es público

Antes de escribir algo aquí —código, comentario, documento o mensaje de
commit—, la pregunta es si molestaría verlo citado por un tercero. La
planificación, el estado legal y el inventario de infraestructura viven en
`CastilloStudio/interno`, que es privado. Los pendientes del proyecto, también.

Lo único que conviene recordar aquí: la sección "quiénes somos" es un borrador,
faltan las fotos, y **no se inventan trayectorias que no estén respaldadas**.
