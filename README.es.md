<div align="center">

<img src="docs/banner.es.png" alt="Dark Feather Group" width="100%">

[Sitio en vivo](https://dfgroup-one.vercel.app) | [English](README.md) | Español

</div>

![Screenshot](https://raw.githubusercontent.com/GonzaloRosano/dfgroup/master/docs/screenshot.webp)

---

## Acerca de

Sitio web público de **Dark Feather Group** (también Dark Feather / DF Group), un colectivo creativo y estudio digital que cubre diseño, desarrollo, arte y producción.

El sitio ayuda a quien lo visita a entender quién es el grupo, juzgar la calidad de su trabajo e iniciar una conversación o colaboración.

## Funcionalidades

- Home de una sola página con cinco secciones: hero, grupo, líneas de producto, oficio y contacto.
- Cuatro líneas de producto: DF Hosting, DF Series, DF Atelier y DF Voices.
- Bilingüe: español (`/es/`) e inglés (`/en/`). La raíz `/` redirige a `/es/`.
- Fondo WebGL de nube de puntos (Three.js) que se transforma entre formas, cargado como isla de React.
- Animaciones de aparición al hacer scroll y barra de progreso. Las apariciones se omiten si el usuario prefiere movimiento reducido.
- Página de privacidad (`/es/privacidad`, `/en/privacidad`).
- Contacto por correo, sin formularios.

## Stack

| Área | Tecnología |
| --- | --- |
| Framework | Astro 5 |
| Islas de UI | React 19 |
| 3D / WebGL | Three.js |
| Lenguaje | TypeScript |
| Gestor de paquetes | pnpm |

El build es intencionalmente sin minificar (HTML, JS y CSS legibles, sourcemaps activos). Ver `astro.config.mjs`.

## Desarrollo

Requiere Node.js y pnpm.

```bash
pnpm install
pnpm dev        # servidor de desarrollo en http://localhost:4321
pnpm build      # build de producción
pnpm preview    # vista previa del build
```

## Estructura

```
src/
├─ components/    # Header, footer, progreso de scroll, fondo WebGL y secciones del home
├─ data/          # Definición de las líneas de producto
├─ i18n/          # Traducciones es/en
├─ layouts/       # Layout base
├─ lib/           # Utilidades SVG a puntos para el fondo WebGL
├─ pages/         # Rutas: / (redirección), /[locale]/, /[locale]/privacidad
└─ styles/        # Estilos globales
```

## Despliegue

Publicado en [dfgroup-one.vercel.app](https://dfgroup-one.vercel.app).

## Licencia

[MIT](LICENSE) - Gonzalo Rosano.
