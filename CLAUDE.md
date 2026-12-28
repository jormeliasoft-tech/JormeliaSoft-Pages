# Jormelia Soft · Sitio web corporativo

Contexto para Claude (y para cualquier persona que retome el proyecto).

## Qué es

Jormelia Soft es un emprendimiento de desarrollo de software en Colombia (lema: **Imagina • Crea • Conecta**). Este repositorio es su página web corporativa: su carta de presentación ante clientes. Por eso el estándar es alto en UI/UX, copy, paleta, accesibilidad y rendimiento. Debe verse hecha por un profesional del área.

- Instagram: https://www.instagram.com/jormelia_soft
- WhatsApp: 300 577 2967 → `https://wa.me/573005772967`
- Correo: hola@jormeliasoft.com
- Público: emprendedores y pymes, muchos sin conocimientos técnicos. La mayoría entra desde el celular.
- **Sitio en vivo**: https://jormeliasoft.com. `www.jormeliasoft.com` redirige (301) a la versión sin `www`. Desplegado en **Cloudflare Pages** (proyecto `jormeliasoft-pages`, framework preset "None", sin build, output directory `/`), conectado al repo `jormeliasoft-tech/JormeliaSoft-Pages` en GitHub (rama `main`, deploy automático en cada push).
- **Acceso al repo en GitHub**: requiere que el colaborador invitado **acepte la invitación**, no basta con que el dueño lo agregue — si un `git push` da 403 después de "agregar" a alguien, revisar con `gh api user/repository_invitations` si la invitación sigue pendiente de aceptar.

## Estado actual

Sitio estático de una sola página, sin frameworks ni build. Funciona abriendo `index.html` (recomendado: extensión **Live Server** en VS Code).

```
jormelia-soft/
├── index.html                # Estructura y contenido (todas las secciones) + meta SEO/OG/JSON-LD
├── css/styles.css            # Tokens de diseño, @font-face, estilos, responsive, modo oscuro
├── js/main.js                # Menú móvil, maquetas interactivas de servicios, formulario, cotizador modal, analítica
├── robots.txt                # Permite todo, apunta al sitemap
├── sitemap.xml                # Una sola URL (sitio de una página)
├── site.webmanifest           # Íconos 192/512 para Android/PWA
├── functions/api/contact.js   # Cloudflare Pages Function: recibe el formulario de contacto y envía correo (Resend)
├── assets/fonts/              # Manrope e Instrument Serif autohospedadas (variable fonts, .woff2) — ver nota abajo
├── assets/img/mock/           # Fotos usadas DENTRO de las maquetas de #servicios (bakery, crochet, salon)
├── assets/img/portfolio/      # Capturas reales de los 4 proyectos del portafolio (hilos-nata, sigap, hebra, trive)
├── assets/img/icons/          # Favicons en varios tamaños + apple-touch-icon
└── assets/img/
    ├── logo-simbolo.webp               # Símbolo </> recortado (nav y favicon)
    ├── logo-blanco.webp                # Logo con texto en blanco (footer oscuro)
    ├── logo-original-transparente.png  # Logo original sin fondo
    └── logo-original-fondo-blanco.png  # Logo original con fondo (usado como og:image)
```

**Nota — fuentes sin usar**: `assets/fonts/` todavía contiene `figtree-variable.woff2` y `outfit-variable.woff2` de un sistema tipográfico anterior. Ningún `@font-face` en `styles.css` las referencia hoy (ver Sistema de diseño) — son archivos huérfanos. Se pueden borrar con seguridad si se quiere limpiar, no se ha hecho todavía.

### Secciones (en orden)
1. **Nav fija** (`#nav`): símbolo + "Jormelia" + "Soft" en texto, enlaces a secciones, botón "Cotizar proyecto" (abre el modal cotizador, no ancla a `#contacto`). Menú hamburguesa bajo 760px, con el CTA de cotizar duplicado dentro del menú (`.menu-cta`, oculto en escritorio).
2. **Hero** (`.hero`): titular "Convertimos tu idea en software que trabaja por tu negocio." Debajo, 3 `.hero-proj-card` — tarjetas pequeñas y clicables que llevan a `#proyectos` y preseleccionan la pestaña de Hilos Nata / SIGAP / HEBRA (`data-project`). Ya no hay ninguna maqueta animada de editor de código en el hero — esa pieza (`#editor`, `crearSitio({...})`) fue reemplazada por este rediseño; si se busca esa descripción en commits antiguos, está desactualizada.
3. **Franja de marca**: "Imagina · Crea · Conecta" sobre azul marino.
4. **Servicios** (`#servicios`): grilla `.services`. Cada una de las 6 tarjetas (`.svc`) tiene **su propia maqueta interactiva** en vez de una foto o ilustración estática — esta es la pieza más elaborada del sitio hoy:
   - **Páginas web** (`.svc-tint-a`): `.mock` — navegador falso con una landing de panadería ficticia ("La Espiga"): foto + reseña + CTA de WhatsApp, y una lista de productos con botón "Agregar" (puramente decorativo, sin JS).
   - **Tiendas en línea** (`.svc-tint-b`): `.mock` tipo tienda ("Nido de Lana", crochet) con carrito (`#mockCartCount`), lista de productos (`#mockStoreItems`) donde "Agregar" sí suma cantidad y actualiza el total, y selector de método de pago (Nequi/PSE/Tarjeta, `#mockPayRow`) que cambia el detalle y el total mostrados — interacción real vía `js/main.js`.
   - **Aplicaciones móviles** (`.svc-tint-c`): `.mock-phone` tipo app de reservas ("Salón Aura") con slots de horario clicables (`#mockSlots`) y botón "Confirmar asistencia" (`#mockConfirm`) que cambia el estado visualmente.
   - **Software a la medida** (`.svc-tint-d`): `.mock-dash` tipo panel admin con navegación lateral (`#mockDashSide`) que cambia la sección mostrada (Resumen/Inventario/Citas/Pedidos/Ajustes) y sus KPIs — todo simulado en JS, sin datos reales.
   - **Automatización** (`.svc-tint-e`): `.mock-flow` (`#mockFlow`) — una secuencia de pasos tipo "zap" (formulario → WhatsApp enviado → hoja de cálculo → reporte) con un botón "Repetir el flujo" (`#mockReplay`) que reanima la secuencia paso a paso.
   - **Soporte y mantenimiento** (`.svc-dark`, tarjeta ancha y oscura, no usa `.mock`): panel de estado tipo uptime (sitio en línea, última copia de seguridad, actualización aplicada, tiempo de respuesta) + botón "Hablemos de tu proyecto" que abre el cotizador.
   - Las fotos reales usadas dentro de estas maquetas (panadería, crochet, salón) están en `assets/img/mock/` — son fotos de stock/ejemplo, no de clientes reales; los nombres de negocio ("La Espiga", "Nido de Lana", "Salón Aura") son ficticios a propósito, igual que en el hero.
5. **Cómo trabajamos** (`#proceso`): las 3 palabras del lema como pasos reales (1 Imagina, 2 Crea, 3 Conecta), cada uno con 2 bullets con ícono de check.
6. **Por qué nosotros** (`#por-que`): 4 diferenciales (`.why-row`: contacto técnico directo, precio claro, el proyecto es tuyo, mobile first) + **dos** filas de chips de tecnología/capacidades (`.stack` y `.stack-wide`, ver Sistema de diseño) — la primera con 13 tecnologías concretas (TypeScript→Figma), la segunda con 10 capacidades más amplias (IA aplicada, DevOps, Ciberseguridad, etc.), separadas intencionalmente en dos grupos para que no se vea desordenado.
   - Copy pensado a propósito para NO sonar a "hablas con quien programa" / "somos pocos": se usa "contacto técnico directo" / "gente que entiende de tecnología" — decisión explícita del cliente por tema de credibilidad/ética, no reintroducir el framing de "un solo programador".
7. **Proyectos** (`#proyectos` — **no** `#portafolio`, ese id ya no existe): 4 proyectos **reales** con un selector de pestañas (`#projTabs`, `.proj-tab`) en vez de tarjetas fijas en grilla: **Hilos Nata** (tienda de crochet — hilosnata.com), **SIGAP** (software multi-tenant de analítica/gestión pastoral, roles local/distrital/nacional — sigap.com.co), **HEBRA** (software de costeo y gestión para negocios de producción — hebrasoft.com) y **Trive** (app de viajes compartidos/carpooling para toda Colombia, disponible en Android — trivesoft.com; **es un producto propio de Jormelia Soft**, no un cliente externo, según el footer del sitio de Trive). Al hacer clic en una pestaña cambia la captura mostrada (`.proj-frame`, con barra de navegador falsa) y el texto descriptivo (`.proj-panel-content`) vía JS — la lógica es genérica por `data-project`, así que agregar un proyecto nuevo es solo sumar un `.proj-tab` + `.proj-panel` + `.proj-panel-content` con el mismo `data-project`, y una entrada en el objeto `urls` dentro de `js/main.js` (para que `#projUrlLabel` muestre el dominio correcto). Las capturas (`assets/img/portfolio/*.webp`, 1800×1120, ~2x el tamaño de display) se generaron con Playwright + un pipeline de canvas para recorte/escala, sin depender de ImageMagick/cwebp.
8. **Preguntas frecuentes** (`#preguntas`): `<details>` nativos.
9. **Contacto** (`#contacto`): layout de **dos columnas** (`.contact-grid`), rediseñado a partir de una maqueta en React/Tailwind que el cliente aprobó:
   - Izquierda (`.contact-intro`): título, 3 `.channel-card` (WhatsApp / Instagram / Correo, cada uno con ícono circular con tinte propio y texto), y una lista `.guarantees` de 3 promesas con `.bullet-dot` (punto simple, **no** un ícono de check en círculo con degradado — eso se probó y se descartó por verse "genérico/IA").
   - Derecha (`.quote-form`, `<form id="form">`): formulario de cotización con selector de servicio en píldoras (`.qf-pills`, 7 opciones incluyendo "Aún no lo sé"), textarea con contador de caracteres en vivo (`#fMsgCount`, máx. 600), una burbuja de vista previa estilo WhatsApp (`#fPreviewText`) que se actualiza en vivo según lo que el usuario escribe, y **dos botones de envío**: "Enviar por WhatsApp" (abre chat prellenado) y "Enviar por correo" (POST real a `/api/contact`, la Cloudflare Pages Function con Resend — pensado para un cliente internacional que no usa WhatsApp).
   - **Ya no existe** la ilustración vectorial de persona (`.cta-illustration`) que hubo en una versión anterior del sitio (documentada en commits viejos como decisión deliberada de "toque humano sin foto real") — se quitó al adoptar este rediseño. Si se quiere reintroducir un elemento similar, sería una decisión nueva, no una restauración automática.
10. **Footer**: 4 columnas (marca, servicios, empresa, contacto) + botón flotante de WhatsApp (`.float-wa`).
11. **Cotizador** (`#quoteModal`): modal (no es una sección del flujo de la página) con backdrop oscurecido y blur, abierto desde "Cotizar proyecto" (nav), el botón del menú móvil, o "Hablemos de tu proyecto" en la tarjeta de Soporte. Flujo: elegir 1 de varios servicios (`#qSvcGrid`) → responder 1-2 preguntas específicas de ese servicio (`#qQuestions`) → ver un rango de precio en vivo + tiempo estimado (`#qResult`) → botón de WhatsApp con el mensaje prellenado según las respuestas.
    - **Los precios están en el objeto `services` dentro de `js/main.js`** (min/max/semanas por opción base, más modificadores). Son un estimado de referencia alineado al mercado colombiano, **no la tarifa oficial** — si Jormelia Soft cambia lo que cobra, hay que actualizar estos números a mano.
    - Accesibilidad: cierra con Enter en el botón X, clic en el backdrop, o Escape; no tiene focus-trap completo (no cicla el Tab dentro), es una limitación conocida.

**Sobre fotos/ilustraciones de personas**: sigue sin usarse una foto real del equipo (privacidad) ni una foto generada por IA presentada como si fuera real. Las fotos que sí aparecen (en las maquetas de `#servicios` y en el fondo del hero histórico) son fotos de stock genéricas usadas como material de ejemplo dentro de una maqueta de producto, no como "la empresa" o "el equipo" — esa distinción es la que hace que no choquen con el principio de "nada inventado presentado como real".

## Sistema de diseño

Colores, definidos como variables en `:root` (css/styles.css):

| Token | Hex (claro) | Uso |
|---|---|---|
| `--navy` | `#0A1430` | Texto principal, secciones oscuras, botón primario |
| `--navy-2` | `#142050` | Variante de navy |
| `--cobalt` | `#1E4ED8` | Iconos, degradado |
| `--azure` | `#5EA8F7` | Acentos, foco, degradado, outline de `:focus-visible` |
| `--violet` | `#6D3BD1` | Final del degradado de marca |
| `--soft` | `#2E5CFF` | Acentos, detalles, botones secundarios |
| `--sage` / `--sage-soft` | `#527566` / `#EAF2EE` | Tinte verde (ej. estado "pagado", ícono de canal) |
| `--lav-soft` | `#F0EAFB` | Tinte lavanda (ej. ícono de Instagram, apps móviles) |
| `--gold` / `--gold-soft` | `#D9A45B` / `#FBF0DC` | Tinte dorado (ej. estado "en preparación") |

Tokens que **cambian** entre modo claro y oscuro (`--paper`, `--surface`, `--ink`, `--ink-2`, `--muted`, `--faint`, `--line`, `--tint`): nunca usar un token "fijo" como `--navy` para texto/fondo que deba verse bien en ambos modos — usar `--ink`/`--paper`/`--surface`. Error típico ya cometido más de una vez: poner `color:var(--navy)` en un `<h2>` o `<h3>` sobre fondo normal, que se vuelve invisible en modo oscuro — si un título no se ve en dark mode, revisar primero si tiene un color fijo así y quitarlo (dejar que herede `--ink`).

- Degradado de marca: `--brand-grad` (azure → cobalt → violet, para fondos/blobs) y `--accent-grad` (cobalt → soft → violet, para texto en degradado `.grad-text` y el botón primario).
- Tipografías (Google Fonts eliminado, autohospedadas como variable fonts en `assets/fonts/`, vía `@font-face` al inicio de `styles.css`): **Manrope** para todo (`--display` y `--body`, pesos 400-800) y **Instrument Serif** (solo itálica) para los acentos editoriales (`.serif-i`, frases como "software" o "Hablemos hoy." dentro de los títulos). **Ya no se usan Outfit ni Figtree** — ver nota en Estado actual sobre los archivos huérfanos.
- `color-mix(in srgb, X Y%, Z)` se usa para variaciones de color derivadas (ej. tags en el hero).
- Botones de WhatsApp (flotante, formulario, maquetas): navy/cobalto de marca con ícono blanco, no el verde oficial de WhatsApp — refuerza identidad propia sobre la de terceros.
- Modo oscuro: automático con `prefers-color-scheme`, y forzable con `data-theme="dark"|"light"` en `<html>`.
- Breakpoints: 980px (una columna) y 760px (móvil).
- Accesibilidad: foco visible (`:focus-visible` con outline azure), `prefers-reduced-motion` desactiva animaciones y reveals, textos alternativos, contraste AA.

### Principios a mantener
- Copy en español de Colombia, tuteando, claro y sin tecnicismos para el cliente. Verbos concretos en los botones.
- Nada de estadísticas, clientes o testimonios inventados. Solo contenido real.
- Evitar el look de plantilla / "generado por IA": sin etiquetas en mayúsculas sobre cada título, sin tarjetas idénticas repetidas, **sin íconos de check en círculo con degradado** para listas simples de confianza (usar un punto simple tipo `.bullet-dot` en su lugar — ya se corrigió una instancia de esto en `.guarantees`; el check-en-círculo de `#proceso` es un patrón distinto, más liviano, y sí está aprobado, no confundir los dos).
- Evitar el framing de "hablas directo con quien programa" / equipo muy pequeño — usar lenguaje de "equipo que entiende de tecnología", por pedido explícito del cliente.

## Cómo trabajar
- No hay dependencias ni build para el sitio en sí. Editar y recargar. La única pieza "de servidor" es `functions/api/contact.js` (Cloudflare Pages Function, JS plano) — no requiere Node/npm localmente para editarla.
- Mantener todo el color vía variables CSS; no escribir hex sueltos fuera de `:root` salvo casos puntuales ya existentes (verde de WhatsApp oficial si aparece en algún ícono de terceros, colores específicos dentro de las maquetas de `#servicios` que imitan UI de producto real).
- Probar siempre en 390px de ancho y en modo oscuro antes de dar algo por terminado.
- **Crítico — cache-busting de `css/styles.css`, `js/main.js` y los favicons**: Cloudflare Pages sirve estos archivos con caché larga por defecto. Si se edita cualquiera sin cambiar su URL, visitantes con el archivo viejo en caché ven una mezcla rota (HTML nuevo con clases que el CSS viejo no conoce). Por eso se referencian con `?v=N` en `index.html` (actualmente `css/styles.css?v=25`, `js/main.js?v=8`, favicons `?v=2`). **Cada vez que se edite `styles.css` o `main.js`, subir en 1 el número de versión correspondiente en `index.html`.**
- Arquitectura: sitio estático, no migrar a React salvo que se agregue algo con estado complejo real (CMS, panel de cliente, blog). Ninguno de los rediseños hechos hasta ahora lo ha requerido.

## Pendiente / próximos pasos conocidos
- **Testimonios / prueba social**: pendiente desde hace varias sesiones. El cliente pidió algo tipo widget de Trustpilot realista; se rechazó inventar contenido. El camino correcto: (1) crear cuenta real de la empresa en Trustpilot, (2) pedir reseñas cortas autorizadas a Hilos Nata/SIGAP/HEBRA con nombre real, (3) con 2-3 reseñas reales, integrar el widget oficial. Mientras tanto, no agregar nada en su lugar.
- Decidir si vale la pena borrar los archivos de fuentes huérfanos (`figtree-variable.woff2`, `outfit-variable.woff2`) ya que no se usan.
- Confirmar con el cliente si la ausencia de `.cta-illustration` en el nuevo `#contacto` está bien, o si quiere reintroducir algún elemento ilustrado ahí.
- Opcional / más adelante: selector manual de tema claro/oscuro, páginas individuales por servicio, blog, versión en inglés.
