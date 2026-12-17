# LUMARAY · Sitio web

Todo el sitio está en un solo archivo: `index.html`.
Las fotos van en la carpeta `img/`.

```
lumaray/
├── index.html
├── README.md
├── CNAME                  ← tu dominio (lumarayoficial.com), no lo borres
└── img/
    ├── portada.jpg        ← foto principal (y vista previa al compartir el link)
    └── (tus fotos de productos)
```

## 1. Cambiar tus datos

Abre `index.html` y busca **CONFIGURACIÓN**. Ahí cambias:

| Dato | Ejemplo |
|------|---------|
| `whatsapp` | `"5215512345678"` (código de país, sin `+` ni espacios) |
| `redes` | link completo; si lo dejas `""` el ícono no aparece |
| `googleAnalyticsId` | `"G-ABC123XYZ"` |
| `metaPixelId` | `"123456789012345"` |
| `correo`, `ubicacion`, `horario` | texto libre |

En la parte de arriba (`<head>`) también puedes cambiar:
- El código de **Google Search Console** (`google-site-verification`).
- La **dirección y ubicación** del negocio (bloque `application/ld+json`).

## 2. Agregar o borrar una categoría (pestaña)

Busca `const CATEGORIAS`. Copia una línea, pégala debajo y cambia los datos:

```js
{ id: "hogar", nombre: "Hogar", icono: "🏠" },
```

## 3. Agregar o borrar un producto (tarjeta)

Busca `const PRODUCTOS`. Copia un bloque completo `{ ... },`, pégalo y cambia los datos.
`categoria` debe ser igual al `id` de una categoría.

```js
{
  nombre: "Taza Corazón",
  categoria: "hogar",
  descripcion: "Taza de cerámica de 350 ml.",
  precio: 150,
  precioAnterior: null,
  imagen: "img/taza-corazon.jpg",
  etiqueta: "Nuevo",
  disponible: true,
  detalles: ["350 ml", "Apta para microondas"]
},
```

Consejo: usa fotos cuadradas (por ejemplo 800×800 px) en `.jpg` o `.webp` para que carguen rápido.

## 4. Publicar en GitHub Pages

1. Crea un repositorio en GitHub, por ejemplo `lumaray`.
2. Sube `index.html` y la carpeta `img/`.
3. Ve a **Settings → Pages**, en *Source* elige **Deploy from a branch**, rama `main`, carpeta `/ (root)` y guarda.
4. En 1–2 minutos tu sitio estará en `https://TU-USUARIO.github.io/lumaray/`.

## 5. Conectar tu dominio lumarayoficial.com (comprado en Spaceship)

El archivo `CNAME` ya viene incluido con `lumarayoficial.com`. Súbelo junto con `index.html`.

**A) En GitHub**

1. **Settings → Pages → Custom domain**, escribe `lumarayoficial.com` y presiona **Save**.

**B) En Spaceship**

1. Entra a tu cuenta → **Launchpad → Domain Manager** → `lumarayoficial.com`.
2. Revisa que los **Nameservers** sean los de Spaceship (opción por defecto, "Spaceship DNS" / "Basic DNS").
3. Abre **DNS records**. **Borra** los registros que ya existan para `@` y `www` (los de "parking" o página temporal).
4. Agrega estos registros:

| Tipo | Host | Valor |
|------|------|-------|
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |
| CNAME | `www` | `TU-USUARIO.github.io` |

(Cambia `TU-USUARIO` por tu usuario de GitHub, sin el nombre del repositorio.)

**C) Esperar y activar el candado 🔒**

1. Los cambios de DNS tardan de unos minutos hasta 24 horas.
2. En **Settings → Pages**, cuando diga que el DNS está correcto, activa **Enforce HTTPS**.
   El certificado es gratis; si la casilla no se puede marcar todavía, espera un rato más.

**D) Recomendado: verificar el dominio en GitHub** (protege tu dominio para que nadie más lo use en GitHub)

1. En GitHub: tu foto → **Settings → Pages → Add a domain** → `lumarayoficial.com`.
2. GitHub te da un registro **TXT**; agrégalo en Spaceship en **DNS records** y presiona **Verify**.
