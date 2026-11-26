# NovaTech — Esquema de implementación completa

> **Versión:** 1.0 · **Fecha:** 26 de noviembre de 2026 · **Estado:** propuesta para revisión
> **Ámbito:** sitio corporativo, captación de leads, CMS, portal de cliente, infraestructura y operación.
> **Punto de partida:** landing estática existente en este repositorio (`index.html`, `css/styles.css`, `js/main.js`, `js/background3d.js`).

---

## Índice

1. [Resumen ejecutivo](#1-resumen-ejecutivo)
2. [Alcance, supuestos y restricciones](#2-alcance-supuestos-y-restricciones)
3. [Auditoría del estado actual](#3-auditoría-del-estado-actual)
4. [Objetivos, usuarios y métricas](#4-objetivos-usuarios-y-métricas)
5. [Arquitectura objetivo](#5-arquitectura-objetivo)
6. [Mapa del sitio y rutas](#6-mapa-del-sitio-y-rutas)
7. [Sistema de diseño](#7-sistema-de-diseño)
8. [Modelo de datos](#8-modelo-de-datos)
9. [API](#9-api)
10. [Flujo de captación de leads](#10-flujo-de-captación-de-leads)
11. [Panel de administración](#11-panel-de-administración)
12. [Portal de cliente](#12-portal-de-cliente)
13. [Ingeniería de frontend](#13-ingeniería-de-frontend)
14. [SEO](#14-seo)
15. [Accesibilidad](#15-accesibilidad)
16. [Seguridad y privacidad](#16-seguridad-y-privacidad)
17. [Infraestructura, CI/CD y operación](#17-infraestructura-cicd-y-operación)
18. [Testing y calidad](#18-testing-y-calidad)
19. [Roadmap por fases](#19-roadmap-por-fases)
20. [Backlog priorizado](#20-backlog-priorizado)
21. [Riesgos](#21-riesgos)
22. [Definición de terminado y checklist de lanzamiento](#22-definición-de-terminado-y-checklist-de-lanzamiento)
23. [Anexos](#23-anexos)

---

## 1. Resumen ejecutivo

NovaTech ya tiene una **landing visualmente terminada**: una sola página en español, tema *liquid glass* sobre un fondo 3D con Three.js, seis servicios, proceso, testimonios, tres planes y un formulario de contacto. El HTML es semántico, el CSS está tokenizado y el JavaScript respeta `prefers-reduced-motion`. Como pieza de marketing, la base es sólida.

Lo que **no existe** es el sistema detrás de la landing:

| Capacidad | Hoy | Objetivo |
|---|---|---|
| Captación de leads | Simulada con `setTimeout`, sin backend | Persistencia real, notificación, CRM, antispam |
| Contenido | Hardcodeado en HTML | CMS con borradores, publicación y vista previa |
| Páginas | Una sola (`/`) | Servicios y casos indexables, legales, 404, gracias |
| SEO técnico | Parcial | Metadatos, JSON-LD, sitemap, canonical, OG |
| Analítica | Ninguna | Eventos de negocio sin cookies |
| Área de cliente | Ninguna | Portal con tickets y SLA (fase 3) |
| Operación | Archivos sueltos | Repositorio, CI/CD, entornos, backups, observabilidad |

La propuesta es evolucionar en **cinco fases** (F0–F4), sin tirar el trabajo actual: el HTML/CSS se migra a componentes, el lenguaje visual se conserva y el 3D pasa a ser una mejora progresiva opcional.

**Esfuerzo estimado:** 12–16 semanas con 1 desarrollador full-stack y 0.5 diseñador/contenido. Las fases F1 y F2 son las que generan retorno; F3 (portal) solo se justifica si hay contratos de soporte recurrentes.

**Decisión clave pendiente:** confirmar datos comerciales reales (dominio, teléfono, dirección, razón social) y si existirá portal de cliente. Ambos bloques están marcados en [Anexo D](#d-preguntas-abiertas).

---

## 2. Alcance, supuestos y restricciones

### 2.1 Dentro del alcance

- Sitio público multipágina con la landing actual como home.
- Captación de leads con persistencia, notificaciones y exportación.
- CMS para servicios, planes, testimonios, casos, blog y páginas legales.
- SEO técnico y de contenido, analítica y consentimiento.
- Panel de administración con roles y auditoría.
- Portal de cliente con tickets y SLA (fase 3).
- Infraestructura como código, CI/CD, backups y observabilidad.

### 2.2 Fuera del alcance (explícito)

- Pasarela de pagos y facturación electrónica (CFDI). El portal podrá listar facturas emitidas por un sistema externo, pero no timbrarlas.
- CRM propio: se integra con uno existente (HubSpot, Pipedrive o Zoho) vía webhook.
- App móvil nativa.
- Mesa de ayuda con telefonía/CTI, chat en vivo y base de conocimiento completa (evaluable en F4).
- Multi-idioma. Se deja preparado el modelo, pero el lanzamiento es solo `es-MX`.

### 2.3 Supuestos

| # | Supuesto | Impacto si es falso |
|---|---|---|
| S1 | Empresa mexicana, operación en CDMX, precios en MXN | Cambia el marco legal y la moneda |
| S2 | El tráfico esperado es < 50 000 visitas/mes | Cambia el dimensionamiento y el coste |
| S3 | Los leads se atienden por correo y WhatsApp, no por chat | Cambia la integración de F1 |
| S4 | No hay equipo de desarrollo interno permanente | Favorece stack aburrido y mantenible |
| S5 | Los datos de contacto actuales (`+52 55 1234 5678`, `contacto@novatech.mx`, `Av. Reforma 245`) son provisionales | Bloquea el lanzamiento y el SEO local |
| S6 | Se prioriza privacidad: analítica sin cookies | Simplifica el banner de consentimiento |

### 2.4 Restricciones

- El diseño actual debe preservarse: paleta cian/violeta, *glassmorphism*, tipografías Inter + Space Grotesk, fondo 3D.
- El sitio debe funcionar sin JavaScript para contenido y navegación.
- Presupuesto de infraestructura objetivo: < 60 USD/mes en F1–F2.
- Todo el contenido editorial en español; el código y los identificadores en inglés.

---

## 3. Auditoría del estado actual

### 3.1 Inventario

| Archivo | Peso | Líneas | Rol |
|---|---:|---:|---|
| `index.html` | 21.8 KB | 447 | Landing completa (navbar, hero, servicios, nosotros, proceso, testimonios, precios, contacto, footer) |
| `css/styles.css` | 21.7 KB | 739 | Tokens, glass, grid, componentes, responsive, reduced motion |
| `js/main.js` | 6.1 KB | 171 | Navbar, menú móvil, scrollspy, reveal, contadores, tilt, formulario simulado |
| `js/background3d.js` | 7.5 KB | 233 | Escena Three.js: blob deformable, toro, octaedro, partículas, parallax |
| `js/vendor/three.min.js` | 603 KB | — | Three.js r128 vendorizado |
| `img/fondo.png` | 3.46 MB | — | Fallback del hero, 2688×1024 |
| `img/fondo-1920.webp` | 124 KB | — | Hero 1920×731 |
| `img/fondo-1280.webp` | 52 KB | — | Hero 1280×488 |
| `img/fondo.webp` | 124 KB | — | Variante suelta, no referenciada |
| **Total del sitio** | **4.3 MB** | — | — |

### 3.2 Lo que ya funciona bien

- **Semántica correcta:** un solo `h1`, secciones con `id`, `header/nav/main/footer`, `aria-label` en navegación, `aria-expanded` en el menú, `role="status"` y `aria-live="polite"` en el formulario.
- **Tokens de diseño** en `:root` y sistema de breakpoints coherente (1024 / 900 / 768 / 480).
- **Accesibilidad de movimiento:** `prefers-reduced-motion` desactiva reveal, tilt, orbes y animación 3D.
- **Contraste:** los tokens base cumplen AA con holgura (`#9fb0c9` sobre `#060a18` = 8.95:1; `#eaf0fb` = 17.25:1; texto del botón primario `#06121e` sobre cian = 10.43:1).
- **Formulario:** etiquetas asociadas, validación cliente, estados de error y de éxito visibles.
- **Rendimiento del hero:** `<picture>` con WebP responsive y `fetchpriority="high"`; el PNG solo se sirve como fallback.
- **Detalles de oficio:** `defer` en scripts, `will-change` limitado a las tarjetas con tilt, pausa del render 3D al ocultar la pestaña, sin dependencias de build.

### 3.3 Hallazgos y deuda técnica

Prioridad: **P0** bloquea lanzamiento · **P1** necesario para operar · **P2** mejora.

| ID | Hallazgo | Evidencia | Impacto | Prioridad | Fase |
|---|---|---|---|---|---|
| H-01 | El formulario no envía nada: simula éxito con `setTimeout` | `js/main.js:155-166` | Pérdida total de leads | P0 | F1 |
| H-02 | Datos de contacto y dominio provisionales | `index.html:373-381` | Leads a buzón inexistente; SEO local inválido | P0 | F0 |
| H-03 | Sin aviso de privacidad ni consentimiento | Formulario completo | Incumplimiento LFPDPPP | P0 | F1 |
| H-04 | Sin `robots.txt`, `sitemap.xml`, canonical, OG/Twitter ni JSON-LD | `<head>` | Indexación y CTR degradados | P1 | F1 |
| H-05 | Sin favicon ni `site.webmanifest` | `<head>` | Marca incompleta, 404 en `/favicon.ico` | P1 | F0 |
| H-06 | Sin analítica ni medición de conversión | — | Decisiones a ciegas | P1 | F1 |
| H-07 | Contenido hardcodeado: precios, servicios, testimonios | `index.html` | Cada cambio requiere deploy | P1 | F2 |
| H-08 | Una sola URL: sin páginas de servicio indexables | — | Pierde búsquedas long-tail | P1 | F2 |
| H-09 | Three.js r128 (2021) vendorizado, 603 KB | `js/vendor/three.min.js` | Deuda de seguridad y peso | P2 | F1 |
| H-10 | El 3D se ejecuta siempre, también en móvil y con `saveData` | `js/background3d.js:226-232` | Coste de CPU/batería | P1 | F1 |
| H-11 | `fondo.png` pesa 3.46 MB y tiene permisos `0400` | `img/fondo.png` | Fallback lento y riesgo de 403 en servidor | P0 | F0 |
| H-12 | No hay estado de error de red ni reintento; el éxito es simulado | `js/main.js:155-166` | Usuario sin feedback real si falla | P1 | F1 |
| H-13 | El CTA “Cotizar ahora” desaparece bajo 900 px | `styles.css:712` | Menos conversión móvil | P1 | F1 |
| H-14 | El `<select>` no tiene `value` ni opción vacía | `index.html:403-410` | Envía etiqueta, no slug estable | P1 | F1 |
| H-15 | Sin 404, página de gracias ni rutas legales | — | Mala experiencia y SEO | P1 | F1 |
| H-16 | Sin `autocomplete`, `inputmode` ni límites de longitud | Formulario | UX móvil y validación débil | P2 | F1 |
| H-17 | Sin tests, linting, CI ni entornos | Repositorio | Regresiones silenciosas | P1 | F1 |
| H-18 | Sin variante AVIF ni 640w; el móvil nunca baja de la imagen de 1280w | `index.html:61-64` | Peso innecesario en pantallas pequeñas | P2 | F2 |
| H-19 | Sin `backdrop-filter` fallback | `.glass` | Legibilidad en navegadores antiguos | P2 | F2 |
| H-20 | Sin rate limiting ni captcha: cuando exista API será spam | — | Buzón inundado | P1 | F1 |
| H-21 | Sin `og:image` dedicada (se reutiliza el hero) | — | Compartidos pobres | P2 | F2 |
| H-22 | Dependencia de Google Fonts en el camino crítico | `index.html:9-11` | Latencia y privacidad | P2 | F2 |

### 3.4 Bugs concretos detectados

1. **Redimensionar con `prefers-reduced-motion` deja el canvas en blanco.**
   En `js/background3d.js:226-232` se hace un único render estático, pero el handler de `resize` (`:205-209`) redimensiona el renderer sin volver a dibujar. Al cambiar el tamaño de ventana el canvas se limpia y no se repinta. **Fix:** llamar a `renderer.render(...)` dentro de `resize` cuando `reduceMotion` sea `true`.

2. **Salto de animación al reanudar tras ocultar la pestaña.**
   En `js/background3d.js:217-218` se llama a `clock.getDelta()` sin usar el valor: eso acumula todo el tiempo oculto en `elapsedTime`, así que la escena salta al volver. El bucle sí queda único (el wrapper reprograma una sola vez), pero el estado se gestiona reasignando la función (`:223-224`), lo que dificulta razonar sobre él. **Fix:** `clock.start()` al reanudar y un `requestAnimationFrame` con ID cancelable.

3. **El 3D no sobrevive a un fallo de WebGL.**
   `new THREE.WebGLRenderer(...)` (`:20`) lanza excepción si no hay contexto; el script muere y no queda ni siquiera el fondo estático. **Fix:** `try/catch` y fallback a gradiente CSS.

4. **El éxito del formulario persiste al reeditar.**
   Tras enviar, el mensaje “✓ Mensaje enviado” permanece aunque el usuario empiece a escribir de nuevo. **Fix:** limpiar el estado en `input`.

5. **El formulario no distingue error de red de error de validación.**
   Todo el flujo es local; al conectar backend hará falta un tercer estado (error recuperable con reintento).

6. **`img/fondo.webp` no se usa.** Duplicado huérfano de 124 KB. Eliminar o referenciar.

7. **El PNG del hero tiene permisos `0400`.** Si el proceso del servidor web no es el mismo usuario, devolverá 403. Corregir a `0644` y añadirlo al pipeline de despliegue.

8. **El `<select>` envía texto visible.** Sin `value`, el backend recibiría “Soporte técnico 24/7” en lugar de `soporte-tecnico`; cualquier cambio de copy rompe la analítica.

### 3.5 Conclusión de la auditoría

La landing es un buen **escaparate**, no un **sistema**. No hay nada que reescribir de cero: el HTML se convierte en componentes, el CSS se conserva como base del design system y el JS se modulariza. El orden correcto es **primero cerrar la fuga de leads (F1)**, después dar autonomía editorial (F2) y solo entonces construir portal (F3).

---

## 4. Objetivos, usuarios y métricas

### 4.1 Objetivos de negocio

1. Convertir visitas en solicitudes de cotización medibles.
2. Posicionar servicios concretos en búsquedas locales (“soporte técnico CDMX”, “redes para empresas”).
3. Reducir el tiempo de publicación de contenido de días a minutos.
4. Soportar contratos de soporte con trazabilidad (portal, fase 3).

### 4.2 Personas

| Persona | Necesidad | Recorrido |
|---|---|---|
| Dueño de PyME | Resolver TI sin contratar personal | Home → Servicios → Precios → Formulario |
| Gerente de TI | Comparar alcance, SLA y certificaciones | Servicio → Proceso → Casos → Contacto |
| Comprador corporativo | Evidencia, proveedor formal, facturación | Nosotros → Casos → Cotización |
| Cliente con contrato | Levantar y seguir tickets | Portal → Ticket → Seguimiento |

### 4.3 Journeys críticos

1. **Cotizar:** llega por búsqueda orgánica → lee servicio → compara planes → envía formulario → recibe confirmación → comercial contacta en < 24 h hábiles.
2. **Urgencia:** llega por campaña → toca teléfono/WhatsApp → se registra lead manualmente en el panel.
3. **Cliente:** entra por enlace mágico → ve sus tickets → abre uno con adjunto → recibe respuesta y notificación.

### 4.4 KPIs

| Métrica | Definición | Objetivo a 90 días |
|---|---|---|
| Tasa de conversión | Leads válidos / sesiones | ≥ 1.8 % |
| Leads/mes | Formularios válidos únicos | ≥ 40 |
| Coste por lead | Inversión / leads | Línea base en F1 |
| Tiempo de primera respuesta | `first_response_at - created_at` | < 4 h hábiles (mediana) |
| Cumplimiento de SLA | Tickets resueltos dentro de plazo | ≥ 95 % |
| LCP móvil (p75) | Core Web Vitals | ≤ 2.0 s |
| INP (p75) | Core Web Vitals | ≤ 200 ms |
| CLS (p75) | Core Web Vitals | ≤ 0.05 |
| Lighthouse móvil | Performance / A11y / SEO | ≥ 90 / 100 / 100 |
| Publicación editorial | Tiempo de borrador a público | < 15 min |

---

## 5. Arquitectura objetivo

### 5.1 Principios

1. **HTML primero.** El contenido y la navegación funcionan sin JS; el JS solo añade comportamiento.
2. **Mejora progresiva del 3D.** El fondo es decorativo: si falla, no se nota.
3. **Un solo lenguaje de datos.** El contenido vive en la base de datos, no en el HTML.
4. **Stack aburrido.** Tecnologías con mantenimiento a largo plazo y contratación fácil.
5. **Privacidad por defecto.** Sin cookies de terceros, sin fuentes externas, sin datos innecesarios.
6. **Operación reproducible.** Todo despliegue sale del mismo pipeline; nada se edita a mano en producción.

### 5.2 Diagrama

```
                        ┌─────────────────────────────┐
        Visitante ─────▶│  CDN / Edge (estático)      │
                        │  HTML, CSS, JS, imágenes    │
                        └──────────────┬──────────────┘
                                       │ fetch (solo islas)
                                       ▼
                        ┌─────────────────────────────┐
                        │  apps/web (Astro SSR/SSG)   │
                        │  rutas públicas + /admin    │
                        └──────────────┬──────────────┘
                                       │ REST /api/v1
                                       ▼
                        ┌─────────────────────────────┐
                        │  apps/api (Fastify + Zod)   │
                        │  auth, leads, CMS, tickets  │
                        └───┬──────────┬──────────┬───┘
                            │          │          │
                     ┌──────▼───┐ ┌────▼─────┐ ┌──▼──────────┐
                     │ Postgres │ │  Redis   │ │ S3/R2       │
                     │ datos    │ │ rate lim │ │ adjuntos    │
                     └──────────┘ └──────────┘ └─────────────┘
                            │
                     ┌──────▼──────────────┐
                     │ Correo transaccional│
                     │ (Resend / Postmark) │
                     └─────────────────────┘
```

### 5.3 Stack recomendado

| Capa | Elección | Motivo | Alternativa descartada |
|---|---|---|---|
| Render web | **Astro** (última estable) + TypeScript | Conserva HTML/CSS, islas mínimas, content collections, salida estática o SSR por ruta | Next.js (más JS en cliente), WordPress (mantenimiento y seguridad) |
| Estilos | **CSS actual + tokens** (opcional: Tailwind solo en admin) | El CSS existente ya es un sistema; reescribirlo no aporta | Reescritura total en Tailwind |
| API | **Fastify** (última estable) + Zod | Rápido, tipado, esquemas compartidos, ecosistema estable | Express (más laxo), NestJS (excesivo) |
| ORM | **Drizzle** | SQL explícito, migraciones versionadas, tipado | Prisma (motor binario, menos control) |
| Base de datos | **PostgreSQL 16+** | JSONB, constraints, `citext`, robustez | SQLite (solo para desarrollo local) |
| Caché / límites | **Redis 7** (Upstash) | Rate limiting y sesiones opcionales | En memoria (no sirve multi-instancia) |
| Adjuntos | **S3 compatible** (Cloudflare R2) | Coste bajo, URLs firmadas | Disco local |
| Correo | **Resend** o **Postmark** | Entregabilidad y plantillas | SMTP propio |
| Analítica | **Plausible** o **Umami** (sin cookies) | Privacidad, sin banner complejo | GA4 (consentimiento y peso) |
| Errores | **Sentry** | Front + back con trazas | Solo logs |
| Hosting | **Cloudflare Pages/Workers** o **Vercel** + **Fly.io** para API | CDN global, previews, coste bajo | VPS único (sin CDN ni rollback) |

### 5.4 Decisiones de arquitectura (ADR)

| ADR | Decisión | Consecuencia |
|---|---|---|
| ADR-001 | Sitio estático + API separada, no SPA | SEO y rendimiento; el admin sí puede ser una isla React |
| ADR-002 | Postgres desde el inicio | Evita migración dolorosa; SQLite solo en tests y desarrollo |
| ADR-003 | Sesiones con cookie `HttpOnly` + token opaco en BD | Revocación inmediata; sin JWT en `localStorage` |
| ADR-004 | El 3D es una isla cargada en `requestIdleCallback` | LCP no depende de Three.js; fallback estático |
| ADR-005 | Fuentes autoalojadas y subseteadas | Elimina 2 conexiones externas y mejora privacidad |
| ADR-006 | Analítica sin cookies y sin datos personales | Banner reducido a informativo; menos fricción |
| ADR-007 | Un solo repositorio con `apps/web` y `apps/api` | Cambios coordinados y un solo pipeline |

### 5.5 Estructura del repositorio

```
novatech/
├─ apps/
│  ├─ web/                       # Astro
│  │  ├─ src/
│  │  │  ├─ pages/               # rutas del sitio
│  │  │  ├─ components/          # Navbar, Hero, ServiceCard, PricingTable…
│  │  │  ├─ layouts/             # BaseLayout, LegalLayout, AdminLayout
│  │  │  ├─ content/             # colecciones locales (fallback / seed)
│  │  │  ├─ lib/                 # fetch API, formato de moneda, analytics
│  │  │  └─ styles/              # tokens.css, base.css, components.css
│  │  └─ public/                 # favicon, og, robots.txt, _headers
│  └─ api/                       # Fastify
│     ├─ src/
│     │  ├─ routes/              # public, admin, portal
│     │  ├─ plugins/             # db, auth, rateLimit, mailer
│     │  ├─ services/            # leads, content, tickets, mail
│     │  ├─ schemas/             # Zod compartidos
│     │  └─ jobs/                # recordatorios SLA, reintentos de correo
│     └─ test/
├─ packages/
│  ├─ db/                        # esquema Drizzle + migraciones + seed
│  ├─ ui/                        # tokens y componentes compartidos
│  └─ config/                    # eslint, tsconfig, prettier
├─ infra/
│  ├─ docker-compose.yml         # Postgres + Redis + mailhog locales
│  └─ terraform/                 # DNS, buckets, base de datos
├─ docs/                         # este esquema, runbooks, ADRs
└─ .github/workflows/
```

### 5.6 Entornos

| Entorno | URL | Datos | Correo | Acceso |
|---|---|---|---|---|
| Local | `http://localhost:4321` | Seed + Docker | Mailhog | Libre |
| Preview | `pr-<n>.preview.novatech.mx` | BD de staging | Capturado | Equipo |
| Staging | `staging.novatech.mx` | Anonimizados | Capturado | Equipo + cliente |
| Producción | `novatech.mx` | Reales | Real | Público |

Reglas: **nunca** datos reales en preview; migraciones aplicadas primero en staging; promoción a producción solo por tag.

---

## 6. Mapa del sitio y rutas

### 6.1 Fase 1 (lanzable)

| Ruta | Tipo | Contenido | Indexable |
|---|---|---|---|
| `/` | Estática | Landing actual (hero, servicios, nosotros, proceso, testimonios, precios, contacto) | Sí |
| `/gracias` | Estática | Confirmación con siguientes pasos y enlace a WhatsApp | No (`noindex`) |
| `/legal/aviso-de-privacidad` | Estática | Aviso integral LFPDPPP | Sí |
| `/legal/terminos` | Estática | Términos de servicio | Sí |
| `/404` | Estática | Página no encontrada con navegación | No |
| `/robots.txt`, `/sitemap.xml` | Generadas | Indexación | — |
| `/admin/*` | SSR + auth | Panel | No |

### 6.2 Fase 2 (contenido)

| Ruta | Tipo | Contenido |
|---|---|---|
| `/servicios` | Listado | Todos los servicios con resumen |
| `/servicios/[slug]` | Detalle | Qué incluye, para quién, entregables, FAQ, CTA |
| `/precios` | Estática | Tabla comparativa completa y FAQ de contratación |
| `/nosotros` | Estática | Historia, equipo, certificaciones |
| `/casos` | Listado | Casos de éxito (opcional) |
| `/casos/[slug]` | Detalle | Reto, solución, resultado con métricas |
| `/blog` y `/blog/[slug]` | Listado/detalle | Contenido SEO (opcional, F2.5) |
| `/contacto` | Estática | Formulario completo + datos + mapa |

**Decisión:** la home sigue siendo una one-page (funciona y convierte); las páginas de servicio son nuevas y enlazan a la home. No se parte la landing en secciones separadas.

### 6.3 Navegación

- Desktop: Inicio · Servicios · Nosotros · Proceso · Precios · Contacto + CTA “Cotizar ahora”.
- Móvil: mismo orden en panel desplegable, **CTA visible fuera del menú** (corregir H-13).
- Footer: Servicios · Precios · Contacto · Aviso de privacidad · Términos · © año.
- Enlaces legales también junto al checkbox del formulario.

### 6.4 Redirecciones

| Origen | Destino | Código |
|---|---|---|
| `/index.html` | `/` | 301 |
| `/servicios.html` (si existió) | `/servicios` | 301 |
| `/aviso-de-privacidad` | `/legal/aviso-de-privacidad` | 301 |
| Cualquier `/wp-*` | `/` | 410 |

---

## 7. Sistema de diseño

### 7.1 Principios visuales

1. **Vidrio sobre profundidad:** superficies translúcidas, borde luminoso, sombra amplia.
2. **Color como señal:** cian = acción, violeta = marca/secundario, verde = éxito, rojo = error.
3. **Tipografía con dos voces:** Space Grotesk para display, Inter para lectura.
4. **Movimiento sutil:** nada dura más de 700 ms ni bloquea la lectura.
5. **Contraste primero:** el efecto nunca justifica texto ilegible.

### 7.2 Tokens

```css
:root {
  /* Color base */
  --bg: #060a18;
  --bg-elevated: #0d1428;
  --text: #eaf0fb;
  --text-dim: #9fb0c9;
  --cyan: #22d3ee;
  --violet: #8b5cf6;
  --blue: #3b82f6;

  /* Semánticos */
  --success: #34d399;
  --warning: #fbbf24;
  --danger: #f87171;
  --focus: #67e8f9;

  /* Superficies */
  --glass-bg: linear-gradient(135deg, rgba(255,255,255,.10), rgba(255,255,255,.035));
  --glass-border: rgba(255,255,255,.16);
  --glass-highlight: rgba(255,255,255,.22);

  /* Forma */
  --radius-sm: 12px;
  --radius: 22px;
  --radius-lg: 32px;

  /* Elevación */
  --shadow: 0 10px 40px rgba(2,6,23,.55);
  --shadow-hover: 0 18px 50px rgba(2,6,23,.65);

  /* Tipografía */
  --font-body: "Inter", system-ui, -apple-system, sans-serif;
  --font-display: "Space Grotesk", "Inter", system-ui, sans-serif;

  /* Layout */
  --container: 1180px;
  --nav-h: 74px;

  /* Movimiento */
  --ease-out: cubic-bezier(.22, 1, .36, 1);
  --dur-fast: 150ms;
  --dur: 250ms;
  --dur-slow: 700ms;

  /* Capas */
  --z-bg: -2;
  --z-base: 0;
  --z-nav: 100;
  --z-overlay: 200;
  --z-modal: 300;
  --z-toast: 400;
}
```

**Reglas de uso:** no introducir colores fuera de tokens; todo texto sobre superficie debe superar 4.5:1; los degradados de texto solo en tamaños ≥ 24 px o negrita ≥ 19 px.

### 7.3 Tipografía

| Token | Tamaño | Uso |
|---|---|---|
| Display XL | `clamp(2.6rem, 6vw, 4.6rem)` | `h1` del hero |
| Display L | `clamp(2rem, 4vw, 3rem)` | `h2` de sección |
| Display M | `1.35rem` | `h3` de tarjeta |
| Body L | `1.12rem` | Subtítulo del hero |
| Body | `1rem` | Texto general |
| Body S | `0.92rem` | Tarjetas, listas |
| Caption | `0.8rem` | Etiquetas, notas legales |

- Interlina 1.6 en cuerpo, 1.1 en display.
- Ancho de medida: 65–75 caracteres.
- Sin `text-align: justify`.

### 7.4 Espaciado, radios y sombras

Escala de 4 px: `4, 8, 12, 16, 24, 32, 48, 64, 96, 128`. Secciones: `clamp(4.5rem, 9vw, 7.5rem)`. Radios: 12 (inputs/botones), 22 (tarjetas), 999 (pills). Sombras: solo dos niveles + `inset` de brillo.

### 7.5 Inventario de componentes

| Componente | Clase actual | Estados | Requisitos |
|---|---|---|---|
| Navbar | `.navbar` | top, scrolled, menú abierto | `aria-expanded`, `Escape`, foco atrapado en móvil |
| Botón | `.btn`, `.btn-primary`, `.btn-glass` | default, hover, focus-visible, active, disabled, loading | Área ≥ 44×44 px, texto + icono opcional |
| Tarjeta | `.card.glass.tilt` | default, hover, focus-within | Tilt desactivado en táctil y reduced motion |
| Badge | `.badge` | — | No comunica estado solo por color |
| Panel de métricas | `.hero-panel` | — | Números con `aria-label` completo |
| Dashboard decorativo | `.dashboard` | fuera de vista, en vista | `aria-hidden="true"` (es ilustrativo) |
| Paso de proceso | `.step` | — | Numeración real, no solo visual |
| Precio | `.price-card` | normal, destacado | Precio legible por lector de pantalla |
| Testimonio | `.card` + `figure` | — | `blockquote` + `figcaption` |
| Acordeón FAQ | nuevo | cerrado, abierto | `<details>/<summary>` nativo |
| Campo de formulario | `.field` | default, focus, error, disabled | `label`, `aria-describedby`, `aria-invalid` |
| Alerta | `.form-status` | ok, error, loading | `role="status"` / `role="alert"` |
| Menú móvil | `.nav-links` | cerrado, abierto | Foco, scroll lock, cierre por enlace |

### 7.6 Interacción y estados

- **Foco visible siempre:** anillo `2px var(--focus)` con `outline-offset: 3px`; nunca `outline: none` sin reemplazo.
- **Hover no es obligatorio para entender:** toda acción tiene equivalente por teclado.
- **Carga:** botón con spinner y `aria-busy="true"`, deshabilitado, texto “Enviando…”.
- **Error:** mensaje junto al campo + resumen al inicio del formulario; foco al primer campo inválido.
- **Éxito:** reemplaza el formulario por un panel de confirmación, no solo un texto bajo el botón.

### 7.7 Responsive

| Breakpoint | Cambios |
|---|---|
| ≥ 1025 px | Grids de 3 y 4 columnas; navbar completa |
| 901–1024 px | Grids a 2 columnas; split apilado con visual arriba |
| ≤ 900 px | Menú hamburguesa; CTA principal permanece visible |
| ≤ 768 px | Grids a 1 columna; hero centrado; panel de métricas 2×2 |
| ≤ 480 px | Formulario a 1 columna; botones a ancho completo; footer centrado |

Probar también 320 px y landscape de 667×375.

### 7.8 Movimiento

- Reveal: 700 ms, `translateY(28px)` → 0, una sola vez.
- Tilt: máximo ±9°, desactivado en `(pointer: coarse)` y reduced motion.
- Contadores: 1.8 s con easing cúbico, valor final exacto en el DOM.
- Fondo 3D: 60 fps objetivo, 30 fps mínimo; pausa en pestaña oculta y fuera del viewport.
- `prefers-reduced-motion: reduce`: sin animaciones, sin parallax, render estático.

### 7.9 Iconografía

- SVG inline de 24×24, `stroke-width` 1.8, `stroke-linecap="round"`.
- Un solo set (Lucide o custom) envuelto en un componente `<Icon name="..."/>`.
- Iconos decorativos con `aria-hidden="true"`; si comunican, `role="img"` + `<title>`.
- Sin emojis en UI de producción.

---

## 8. Modelo de datos

### 8.1 Convenciones

- Claves primarias `uuid` (v7 si el runtime lo permite; si no, `gen_random_uuid()`).
- Fechas `timestamptz` en UTC; la presentación usa `America/Mexico_City`.
- Correos `citext` para comparación sin mayúsculas.
- Borrado lógico solo donde hay historial (`deleted_at`); el resto, borrado real con `ON DELETE` explícito.
- Dinero en centavos (`integer`), nunca `float`.
- `created_at` / `updated_at` en todas las tablas editables, con trigger.
- Textos largos en Markdown, saneados al renderizar.
- JSONB solo para datos variables (UTM, payload de correo), nunca para el núcleo.

### 8.2 Diagrama entidad-relación

```
admin_users 1───* admin_sessions
admin_users 1───* leads (owner)
admin_users 1───* audit_log

services 1───* leads
plans    1───* plan_features
plans    1───* leads

clients 1───* projects
clients 1───* tickets
clients 1───* portal_users
projects 1───* tickets
tickets 1───* ticket_messages
tickets 1───* attachments (polymorphic)

testimonials, posts, legal_documents, settings, newsletter_subscribers
email_outbox, lead_notes
```

### 8.3 DDL (PostgreSQL 16+)

```sql
CREATE EXTENSION IF NOT EXISTS citext;
CREATE EXTENSION IF NOT EXISTS pgcrypto;

-- ---------- Enums ----------
CREATE TYPE user_role      AS ENUM ('owner', 'admin', 'editor', 'agent');
CREATE TYPE content_status AS ENUM ('draft', 'published', 'archived');
CREATE TYPE lead_status    AS ENUM ('new', 'contacted', 'qualified', 'proposal', 'won', 'lost', 'spam');
CREATE TYPE ticket_status  AS ENUM ('open', 'pending_client', 'pending_agent', 'resolved', 'closed');
CREATE TYPE ticket_priority AS ENUM ('low', 'normal', 'high', 'urgent');
CREATE TYPE author_type    AS ENUM ('client', 'agent', 'system');
CREATE TYPE outbox_status  AS ENUM ('queued', 'sent', 'failed');

-- ---------- Utilidades ----------
CREATE OR REPLACE FUNCTION set_updated_at() RETURNS trigger AS $$
BEGIN
  NEW.updated_at = now();
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- ---------- Equipo y sesiones ----------
CREATE TABLE admin_users (
  id            uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  email         citext NOT NULL UNIQUE,
  name          text NOT NULL,
  password_hash text NOT NULL,
  role          user_role NOT NULL DEFAULT 'editor',
  totp_secret   text,
  is_active     boolean NOT NULL DEFAULT true,
  last_login_at timestamptz,
  created_at    timestamptz NOT NULL DEFAULT now(),
  updated_at    timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE admin_sessions (
  id          uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id     uuid NOT NULL REFERENCES admin_users(id) ON DELETE CASCADE,
  token_hash  bytea NOT NULL UNIQUE,
  csrf_secret bytea NOT NULL,
  ip_hash     text,
  user_agent  text,
  expires_at  timestamptz NOT NULL,
  revoked_at  timestamptz,
  created_at  timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX admin_sessions_user_idx ON admin_sessions (user_id, expires_at DESC);

-- ---------- Contenido ----------
CREATE TABLE services (
  id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  slug            citext NOT NULL UNIQUE,
  title           text NOT NULL,
  summary         text NOT NULL,
  body_md         text NOT NULL DEFAULT '',
  icon            text NOT NULL DEFAULT 'sparkles',
  accent          text NOT NULL DEFAULT '#22d3ee',
  position        smallint NOT NULL DEFAULT 0,
  status          content_status NOT NULL DEFAULT 'draft',
  seo_title       text,
  seo_description text,
  published_at    timestamptz,
  created_at      timestamptz NOT NULL DEFAULT now(),
  updated_at      timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX services_public_idx ON services (status, position) WHERE status = 'published';

CREATE TABLE plans (
  id             uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  slug           citext NOT NULL UNIQUE,
  name           text NOT NULL,
  tagline        text,
  price_cents    integer CHECK (price_cents IS NULL OR price_cents >= 0),
  currency       char(3) NOT NULL DEFAULT 'MXN',
  billing_period text NOT NULL DEFAULT 'month'
                 CHECK (billing_period IN ('month', 'year', 'custom')),
  price_label    text,
  cta_label      text NOT NULL DEFAULT 'Comenzar',
  is_featured    boolean NOT NULL DEFAULT false,
  is_active      boolean NOT NULL DEFAULT true,
  position       smallint NOT NULL DEFAULT 0,
  created_at     timestamptz NOT NULL DEFAULT now(),
  updated_at     timestamptz NOT NULL DEFAULT now(),
  CHECK (price_cents IS NOT NULL OR price_label IS NOT NULL)
);

CREATE TABLE plan_features (
  id        uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  plan_id   uuid NOT NULL REFERENCES plans(id) ON DELETE CASCADE,
  label     text NOT NULL,
  included  boolean NOT NULL DEFAULT true,
  position  smallint NOT NULL DEFAULT 0
);
CREATE INDEX plan_features_plan_idx ON plan_features (plan_id, position);

CREATE TABLE testimonials (
  id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  author_name     text NOT NULL,
  author_role     text,
  company         text,
  quote           text NOT NULL CHECK (char_length(quote) BETWEEN 20 AND 600),
  rating          smallint NOT NULL DEFAULT 5 CHECK (rating BETWEEN 1 AND 5),
  avatar_initials char(2) NOT NULL,
  avatar_from     text NOT NULL DEFAULT '#22d3ee',
  avatar_to       text NOT NULL DEFAULT '#3b82f6',
  is_published    boolean NOT NULL DEFAULT false,
  position        smallint NOT NULL DEFAULT 0,
  created_at      timestamptz NOT NULL DEFAULT now(),
  updated_at      timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE posts (
  id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  slug            citext NOT NULL UNIQUE,
  title           text NOT NULL,
  excerpt         text,
  body_md         text NOT NULL,
  cover_key       text,
  status          content_status NOT NULL DEFAULT 'draft',
  seo_title       text,
  seo_description text,
  published_at    timestamptz,
  created_at      timestamptz NOT NULL DEFAULT now(),
  updated_at      timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX posts_public_idx ON posts (published_at DESC) WHERE status = 'published';

CREATE TABLE legal_documents (
  id           uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  slug         citext NOT NULL,
  version      text NOT NULL,
  title        text NOT NULL,
  body_md      text NOT NULL,
  effective_at date NOT NULL,
  created_at   timestamptz NOT NULL DEFAULT now(),
  UNIQUE (slug, version)
);

-- ---------- Captación ----------
CREATE TABLE leads (
  id           uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  public_id    text NOT NULL UNIQUE DEFAULT encode(gen_random_bytes(8), 'hex'),
  name         text NOT NULL CHECK (char_length(name) BETWEEN 2 AND 120),
  email        citext NOT NULL,
  phone        text CHECK (phone IS NULL OR char_length(phone) <= 30),
  company      text CHECK (company IS NULL OR char_length(company) <= 120),
  service_id   uuid REFERENCES services(id) ON DELETE SET NULL,
  plan_id      uuid REFERENCES plans(id) ON DELETE SET NULL,
  message      text NOT NULL CHECK (char_length(message) BETWEEN 10 AND 4000),
  source_path  text,
  utm          jsonb NOT NULL DEFAULT '{}'::jsonb,
  status       lead_status NOT NULL DEFAULT 'new',
  owner_id     uuid REFERENCES admin_users(id) ON DELETE SET NULL,
  consent_at   timestamptz NOT NULL,
  ip_hash      text,
  user_agent   text,
  created_at   timestamptz NOT NULL DEFAULT now(),
  updated_at   timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX leads_status_idx  ON leads (status, created_at DESC);
CREATE INDEX leads_email_idx   ON leads (email, created_at DESC);
CREATE INDEX leads_created_idx ON leads (created_at DESC);

CREATE TABLE lead_notes (
  id         uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  lead_id    uuid NOT NULL REFERENCES leads(id) ON DELETE CASCADE,
  author_id  uuid REFERENCES admin_users(id) ON DELETE SET NULL,
  body       text NOT NULL,
  created_at timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX lead_notes_lead_idx ON lead_notes (lead_id, created_at DESC);

-- ---------- Clientes y soporte ----------
CREATE TABLE clients (
  id             uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  name           text NOT NULL,
  tax_id         text,
  contact_email  citext NOT NULL,
  contact_phone  text,
  plan_id        uuid REFERENCES plans(id) ON DELETE SET NULL,
  is_active      boolean NOT NULL DEFAULT true,
  created_at     timestamptz NOT NULL DEFAULT now(),
  updated_at     timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE portal_users (
  id            uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  client_id     uuid NOT NULL REFERENCES clients(id) ON DELETE CASCADE,
  email         citext NOT NULL UNIQUE,
  name          text NOT NULL,
  is_active     boolean NOT NULL DEFAULT true,
  last_login_at timestamptz,
  created_at    timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE projects (
  id           uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  client_id    uuid NOT NULL REFERENCES clients(id) ON DELETE CASCADE,
  name         text NOT NULL,
  description  text,
  status       text NOT NULL DEFAULT 'active'
               CHECK (status IN ('planned', 'active', 'paused', 'delivered')),
  started_on   date,
  delivered_on date,
  created_at   timestamptz NOT NULL DEFAULT now()
);

CREATE SEQUENCE ticket_seq START 1;

CREATE TABLE tickets (
  id                uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  number            text NOT NULL UNIQUE
                    DEFAULT 'NT-' || to_char(now(), 'YYYY') || '-' ||
                            lpad(nextval('ticket_seq')::text, 5, '0'),
  client_id         uuid NOT NULL REFERENCES clients(id) ON DELETE CASCADE,
  project_id        uuid REFERENCES projects(id) ON DELETE SET NULL,
  subject           text NOT NULL CHECK (char_length(subject) BETWEEN 5 AND 200),
  description       text NOT NULL,
  status            ticket_status NOT NULL DEFAULT 'open',
  priority          ticket_priority NOT NULL DEFAULT 'normal',
  sla_due_at        timestamptz,
  first_response_at timestamptz,
  resolved_at       timestamptz,
  assigned_to       uuid REFERENCES admin_users(id) ON DELETE SET NULL,
  created_by        uuid REFERENCES portal_users(id) ON DELETE SET NULL,
  created_at        timestamptz NOT NULL DEFAULT now(),
  updated_at        timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX tickets_client_idx ON tickets (client_id, status, created_at DESC);
CREATE INDEX tickets_sla_idx    ON tickets (sla_due_at) WHERE status IN ('open', 'pending_agent');

CREATE TABLE ticket_messages (
  id          uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  ticket_id   uuid NOT NULL REFERENCES tickets(id) ON DELETE CASCADE,
  author_type author_type NOT NULL,
  author_id   uuid,
  body        text NOT NULL,
  is_internal boolean NOT NULL DEFAULT false,
  created_at  timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX ticket_messages_ticket_idx ON ticket_messages (ticket_id, created_at);

-- ---------- Archivos, correo, operación ----------
CREATE TABLE attachments (
  id           uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  owner_type   text NOT NULL CHECK (owner_type IN ('ticket', 'ticket_message', 'post', 'service')),
  owner_id     uuid NOT NULL,
  filename     text NOT NULL,
  mime         text NOT NULL,
  size_bytes   integer NOT NULL CHECK (size_bytes > 0 AND size_bytes <= 10485760),
  storage_key  text NOT NULL UNIQUE,
  sha256       text NOT NULL,
  created_at   timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX attachments_owner_idx ON attachments (owner_type, owner_id);

CREATE TABLE email_outbox (
  id         uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  to_email   citext NOT NULL,
  template   text NOT NULL,
  payload    jsonb NOT NULL DEFAULT '{}'::jsonb,
  status     outbox_status NOT NULL DEFAULT 'queued',
  attempts   smallint NOT NULL DEFAULT 0,
  last_error text,
  sent_at    timestamptz,
  created_at timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX email_outbox_pending_idx ON email_outbox (status, created_at) WHERE status = 'queued';

CREATE TABLE newsletter_subscribers (
  email         citext PRIMARY KEY,
  status        text NOT NULL DEFAULT 'pending'
                CHECK (status IN ('pending', 'confirmed', 'unsubscribed')),
  confirmed_at  timestamptz,
  created_at    timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE settings (
  key        text PRIMARY KEY,
  value      jsonb NOT NULL,
  updated_at timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE audit_log (
  id          bigserial PRIMARY KEY,
  actor_id    uuid REFERENCES admin_users(id) ON DELETE SET NULL,
  action      text NOT NULL,
  entity_type text NOT NULL,
  entity_id   text,
  diff        jsonb,
  ip_hash     text,
  created_at  timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX audit_log_created_idx ON audit_log (created_at DESC);

-- ---------- Triggers updated_at ----------
DO $$
DECLARE t text;
BEGIN
  FOREACH t IN ARRAY ARRAY['admin_users','services','plans','testimonials','posts','leads','clients','tickets']
  LOOP
    EXECUTE format(
      'CREATE TRIGGER %I_updated_at BEFORE UPDATE ON %I
       FOR EACH ROW EXECUTE FUNCTION set_updated_at()', t, t);
  END LOOP;
END $$;
```

### 8.4 Reglas de negocio e integridad

| Regla | Implementación |
|---|---|
| Un lead siempre tiene consentimiento | `consent_at NOT NULL`; si el checkbox no se marca, no se inserta |
| El correo de lead no es único | La misma empresa puede escribir varias veces; se agrupa por `email` en el panel |
| Un plan sin precio debe tener etiqueta (“Cotización”) | `CHECK` en `plans` |
| Un ticket resuelto tiene `resolved_at` | Trigger o servicio de dominio |
| El SLA se calcula al crear | `sla_due_at = created_at + horas por prioridad y plan` |
| Los adjuntos no superan 10 MB | `CHECK` + validación en API y en el cliente |
| Un usuario de portal pertenece a un cliente | FK obligatoria |
| Nada se borra físicamente del historial de leads | `status='spam'` o archivo, no `DELETE` |

**Cálculo de SLA (propuesta):**

| Plan | Urgente | Alto | Normal | Bajo |
|---|---|---|---|---|
| Esencial | — | — | 8 h hábiles | 24 h hábiles |
| Empresarial | 1 h | 4 h | 8 h hábiles | 24 h hábiles |
| Corporativo | 30 min | 2 h | 4 h | 8 h hábiles |

El reloj corre solo en horario laboral (L–V 09:00–18:00 America/Mexico_City) salvo urgencias 24/7 del plan Empresarial/Corporativo.

### 8.5 Retención y privacidad

| Dato | Retención | Acción |
|---|---|---|
| Leads no convertidos | 24 meses | Anonimizar email/teléfono |
| Leads convertidos | Duración de la relación + 5 años | Archivar |
| Tickets | 5 años | Archivar |
| Adjuntos | Igual que su dueño | Borrado en cascada |
| Logs de auditoría | 12 meses | Rotación |
| Analítica | 13 meses | Agregada, sin PII |
| Correos salientes | 90 días | Purgar payload |

---

## 9. API

### 9.1 Convenciones

- Base: `https://api.novatech.mx/api/v1`.
- JSON UTF-8; fechas ISO 8601 con zona (`2026-11-26T17:55:00-06:00`).
- Recursos en plural, `kebab-case` en rutas, `camelCase` en JSON.
- Paginación por cursor: `?limit=20&cursor=<opaco>` → `{ "data": [...], "nextCursor": "..." }`.
- Cabecera `X-Request-Id` en toda respuesta; se registra en logs.
- Errores con `application/problem+json` (RFC 9457).
- `Idempotency-Key` obligatorio en `POST /leads` y `POST /tickets`.
- Versionado por prefijo; cambios incompatibles crean `/v2`.

### 9.2 Autenticación y autorización

| Contexto | Método | Detalle |
|---|---|---|
| Admin | Cookie de sesión `nt_session` | `HttpOnly`, `Secure`, `SameSite=Lax`, 8 h, rotación al login |
| CSRF | Doble envío | Cookie `nt_csrf` + cabecera `X-CSRF-Token` en métodos mutables |
| Portal | Enlace mágico | Token de un uso, 15 min, ligado a correo y IP hash |
| API máquina | API key | Solo para integraciones (CRM), scope limitado, hash en BD |

Contraseñas: Argon2id (`m=19456, t=2, p=1`), mínimo 12 caracteres, bloqueo progresivo tras 5 intentos. 2FA TOTP opcional para `owner`/`admin`.

Roles:

| Rol | Permisos |
|---|---|
| `owner` | Todo, incluida gestión de usuarios y ajustes |
| `admin` | Contenido, leads, tickets, ajustes no críticos |
| `editor` | Contenido y medios; sin leads ni usuarios |
| `agent` | Leads asignados y tickets; sin contenido |

### 9.3 Endpoints públicos

| Método | Ruta | Descripción | Caché |
|---|---|---|---|
| `GET` | `/services` | Servicios publicados | `s-maxage=300` |
| `GET` | `/services/:slug` | Detalle | `s-maxage=300` |
| `GET` | `/plans` | Planes activos con features | `s-maxage=300` |
| `GET` | `/testimonials` | Testimonios publicados | `s-maxage=600` |
| `GET` | `/posts?limit&cursor` | Blog publicado | `s-maxage=300` |
| `POST` | `/leads` | Alta de lead | Sin caché |
| `POST` | `/newsletter` | Suscripción doble opt-in | Sin caché |
| `GET` | `/health` | Estado de API y BD | Sin caché |

### 9.4 Endpoints de administración

| Método | Ruta | Descripción |
|---|---|---|
| `POST` | `/auth/login` | Correo + contraseña (+ TOTP) |
| `POST` | `/auth/logout` | Revoca sesión |
| `GET` | `/auth/me` | Usuario y rol |
| `GET/POST` | `/admin/leads` | Listar (filtros: estado, servicio, fechas, texto) / crear manual |
| `GET/PATCH` | `/admin/leads/:id` | Detalle / cambiar estado, dueño, notas |
| `POST` | `/admin/leads/:id/notes` | Nota interna |
| `GET` | `/admin/leads/export` | CSV con filtros aplicados |
| `GET/POST/PATCH/DELETE` | `/admin/services` | CRUD de servicios |
| `GET/POST/PATCH/DELETE` | `/admin/plans` | CRUD de planes y features |
| `GET/POST/PATCH/DELETE` | `/admin/testimonials` | CRUD |
| `GET/POST/PATCH/DELETE` | `/admin/posts` | CRUD |
| `GET/PUT` | `/admin/settings` | Ajustes del sitio |
| `POST` | `/admin/media` | Subida firmada; devuelve URL y metadatos |
| `GET` | `/admin/audit` | Bitácora filtrable |

### 9.5 Endpoints de portal (fase 3)

| Método | Ruta | Descripción |
|---|---|---|
| `POST` | `/portal/auth/magic-link` | Envía enlace si el correo existe (respuesta uniforme) |
| `GET` | `/portal/auth/verify?token=` | Crea sesión de portal |
| `GET` | `/portal/tickets` | Tickets del cliente |
| `POST` | `/portal/tickets` | Nuevo ticket |
| `GET` | `/portal/tickets/:number` | Detalle + mensajes visibles |
| `POST` | `/portal/tickets/:number/messages` | Respuesta del cliente |
| `POST` | `/portal/tickets/:number/attachments` | URL firmada de subida |

### 9.6 Contrato `POST /api/v1/leads`

**Request**

```http
POST /api/v1/leads
Content-Type: application/json
Idempotency-Key: 3f1c2a9e-5b7d-4c8a-9e21-7b6f0d4a1c33
```

```json
{
  "name": "María González",
  "email": "maria@grupoandanza.mx",
  "phone": "+52 55 1234 5678",
  "company": "Grupo Andanza",
  "serviceSlug": "soporte-tecnico",
  "planSlug": "empresarial",
  "message": "Tenemos 30 equipos y queremos soporte 24/7 con monitoreo.",
  "consent": true,
  "sourcePath": "/servicios/soporte-tecnico",
  "utm": { "source": "google", "medium": "cpc", "campaign": "soporte-cdmx" },
  "website": "",
  "startedAt": 1764194100000
}
```

**Respuesta 201**

```json
{
  "id": "ld_01JC9Z6Q2M8V4T1R7X3K5B0NFA",
  "status": "new",
  "receivedAt": "2026-11-26T17:55:00-06:00"
}
```

**Errores**

| Código | Cuándo | Cuerpo |
|---|---|---|
| `400` | JSON inválido | `problem+json` con `type: invalid-json` |
| `422` | Validación | `errors: [{ "field": "email", "code": "invalid_email", "message": "…" }]` |
| `429` | Límite excedido | `Retry-After` en segundos |
| `503` | Dependencia caída | Se guarda en cola local y se reintenta |

**Validación servidor**

| Campo | Regla |
|---|---|
| `name` | 2–120 caracteres, sin URLs |
| `email` | Formato + MX válido + no desechable (lista configurable) |
| `phone` | 7–30 caracteres, dígitos/espacios/`+()-` |
| `company` | ≤ 120 |
| `serviceSlug` | Debe existir y estar publicado (si viene) |
| `planSlug` | Debe existir y estar activo (si viene) |
| `message` | 10–4000, máximo 3 URLs |
| `consent` | Debe ser `true`; se guarda `consent_at` |
| `website` | Debe venir vacío (honeypot) |
| `startedAt` | Debe haber ≥ 3 s entre render y envío |

### 9.7 Formato de error

```json
{
  "type": "https://api.novatech.mx/problems/validation",
  "title": "La solicitud contiene campos inválidos",
  "status": 422,
  "detail": "Revisa los campos marcados.",
  "instance": "/api/v1/leads",
  "requestId": "req_01JC9Z7A8B",
  "errors": [
    { "field": "email", "code": "invalid_email", "message": "El correo no es válido." }
  ]
}
```

### 9.8 Límites e idempotencia

| Endpoint | Límite | Ventana | Clave |
|---|---|---|---|
| `POST /leads` | 5 | 1 h por IP | `ip_hash` |
| `POST /leads` | 3 | 24 h por correo | `email` |
| `POST /newsletter` | 3 | 1 h por IP | `ip_hash` |
| `POST /auth/login` | 10 | 15 min por IP + 5 por cuenta | usuario |
| `POST /portal/tickets` | 20 | 24 h por cliente | cliente |
| Global | 120 | 1 min por IP | IP |

`Idempotency-Key` se guarda 24 h; repetir la misma clave devuelve la respuesta original con `200`.

---

## 10. Flujo de captación de leads

### 10.1 Secuencia

```
Usuario            Web (Astro)              API                    Correo/CRM
  │                    │                     │                        │
  │ completa form      │                     │                        │
  ├───────────────────▶│ valida cliente      │                        │
  │                    ├────────────────────▶│ Zod + antispam         │
  │                    │                     ├─ INSERT lead ──┐       │
  │                    │                     │                 │       │
  │                    │                     ├─ outbox: aviso ────────▶│ comercial
  │                    │                     ├─ outbox: acuse ────────▶│ usuario
  │                    │◀── 201 ─────────────┤                        │
  │◀─ /gracias ────────┤                     │                        │
  │                    │                     └─ webhook CRM ──────────▶│
```

### 10.2 Validación en dos capas

- **Cliente:** HTML5 (`required`, `type`, `maxlength`) + JS para mensajes inmediatos; nunca es la única barrera.
- **Servidor:** Zod con los mismos esquemas exportados desde `packages/.../schemas`; devuelve errores por campo.
- **Accesibilidad:** `aria-invalid`, `aria-describedby` al mensaje, resumen con enlace al primer error.

### 10.3 Antispam (por capas, sin captcha por defecto)

1. **Honeypot** `website` oculto con CSS (no `display:none`; usar posición absoluta y `tabindex="-1"`).
2. **Trampa temporal:** rechazar envíos < 3 s desde `startedAt`.
3. **Rate limit** por IP y por correo.
4. **Heurística de contenido:** > 3 URLs, palabras de casino/crypto, mensaje idéntico repetido.
5. **Cloudflare Turnstile** invisible solo si la tasa de spam supera el 2 %; se activa por configuración, no por defecto.

### 10.4 Persistencia y notificaciones

- El lead se guarda **antes** de enviar correo. Si el correo falla, queda en `email_outbox` y se reintenta con backoff (1, 5, 30 min, 2 h, 6 h; máximo 5 intentos).
- Aviso interno a `ventas@` con: nombre, empresa, correo, teléfono, servicio, plan, mensaje, UTM, ruta de origen y enlace al panel.
- Acuse al usuario con tiempo de respuesta y datos de contacto directos.
- Webhook al CRM con `lead.created` firmado (HMAC-SHA256) y reintentos; si el CRM cae, no bloquea la respuesta al usuario.

### 10.5 Estados y SLA comercial

```
new ──▶ contacted ──▶ qualified ──▶ proposal ──▶ won
  │          │             │            │
  └──────────┴─────────────┴────────────┴──▶ lost
  └──▶ spam
```

| Transición | Responsable | Plazo |
|---|---|---|
| `new → contacted` | Comercial asignado | 24 h hábiles |
| `contacted → qualified` | Comercial | 3 días |
| `qualified → proposal` | Comercial + técnico | 5 días |
| `proposal → won/lost` | Dirección | 15 días |

Sin movimiento 7 días → recordatorio automático; 21 días → se marca `lost` con motivo.

### 10.6 Plantillas de correo

| Plantilla | Destino | Contenido |
|---|---|---|
| `lead_internal` | Ventas | Datos + enlace al panel + botón “Llamar” |
| `lead_ack` | Lead | Gracias, qué sigue, teléfono/WhatsApp, aviso de privacidad |
| `lead_assigned` | Comercial | Asignación y SLA |
| `ticket_created` | Cliente + agente | Número, resumen, SLA |
| `ticket_reply` | Contraparte | Respuesta sin incluir el hilo completo |
| `ticket_sla_warning` | Agente | 2 h antes del vencimiento |
| `magic_link` | Cliente | Enlace de un uso, 15 min |

Todos: HTML + texto plano, remitente verificado (SPF, DKIM, DMARC), pie con baja y aviso.

### 10.7 Analítica de conversión

| Evento | Cuándo | Propiedades |
|---|---|---|
| `cta_click` | Clic en CTA principal | `location`, `label` |
| `form_start` | Primer foco en el formulario | `service` |
| `form_submit` | Intento de envío | `service`, `plan` |
| `form_success` | 201 recibido | `leadId` (seudónimo) |
| `form_error` | 4xx/5xx | `code`, `field` |
| `phone_click` | Clic en teléfono | `location` |
| `whatsapp_click` | Clic en WhatsApp | `location` |
| `plan_select` | Clic en plan | `plan` |

Sin cookies, sin `user_id` persistente, IP anonimizada.

---

## 11. Panel de administración

### 11.1 Pantallas

| Pantalla | Contenido | Acciones |
|---|---|---|
| Dashboard | Leads nuevos, tickets por SLA, visitas, publicaciones recientes | Filtrar, asignar |
| Leads | Tabla + vista kanban, búsqueda, filtros, exportación CSV | Ver, asignar, cambiar estado, nota, correo, llamar |
| Servicios | Lista con estado y posición | Crear, editar, previsualizar, publicar, archivar, reordenar |
| Planes | Lista + editor de features | CRUD, destacar, precios |
| Testimonios | Lista | CRUD, publicar, ordenar |
| Blog | Lista | CRUD, borrador, programar |
| Páginas legales | Versiones | Editar y publicar nueva versión |
| Medios | Biblioteca con búsqueda | Subir, copiar URL, borrar |
| Ajustes | Contacto, redes, SEO por defecto, textos | Guardar |
| Usuarios | Equipo | Invitar, rol, desactivar |
| Auditoría | Bitácora | Filtrar |

### 11.2 Editor de contenido

- Markdown con barra básica (títulos, negrita, enlace, lista, cita, imagen).
- Vista previa lado a lado con el mismo renderizador del sitio.
- Campos SEO con contador de caracteres (título 50–60, descripción 140–160).
- Guardado automático cada 10 s; historial de versiones (mínimo 10).
- “Publicar” valida: slug único, título, descripción, imagen OG.

### 11.3 Medios

- Subida directa a R2 con URL firmada; el API solo registra metadatos.
- Límite 10 MB; tipos permitidos: `image/jpeg`, `image/png`, `image/webp`, `image/avif`, `application/pdf`.
- Validación real por magic bytes, no por extensión.
- Conversión automática a WebP/AVIF y generación de miniaturas.
- Nombres aleatorios; nunca se sirve el nombre original.

### 11.4 Roles y auditoría

- Toda mutación registra `actor_id`, acción, entidad y `diff`.
- `editor` no ve leads (contienen PII).
- `agent` solo ve leads asignados y tickets de sus clientes.
- Sesiones revocables desde “Usuarios → Sesiones activas”.

---

## 12. Portal de cliente

> **Fase 3.** Se implementa solo si hay contratos de soporte recurrentes. Sin ellos, es coste sin retorno.

### 12.1 Alcance

- Acceso sin contraseña mediante enlace mágico.
- Listado y detalle de tickets con historial.
- Creación de tickets con adjuntos (capturas, logs).
- Estado, prioridad y SLA visibles.
- Perfil y contactos del cliente.
- Base de conocimiento mínima (opcional).
- Facturas: solo consulta de PDFs emitidos externamente (F4).

### 12.2 Autenticación

1. El cliente introduce su correo.
2. La API responde siempre `202` (“si el correo existe, recibirás un enlace”).
3. Se crea token de 32 bytes, hash en BD, TTL 15 min, un solo uso.
4. Al verificar: sesión de 30 días, `HttpOnly`, rotación en cada uso.
5. Cinco intentos por hora por correo; se registra IP hash.

### 12.3 Reglas de tickets

- El cliente solo ve `is_internal = false`.
- No puede reabrir un ticket `closed`; crea uno nuevo enlazado.
- Adjuntos: máximo 5 por mensaje, 10 MB cada uno.
- El agente puede responder y cambiar estado; el cliente solo responder y cerrar.
- Cada mensaje notifica a la contraparte (con debounce de 5 min).
- SLA se recalcula si cambia la prioridad, nunca hacia atrás.

### 12.4 Experiencia

- Misma identidad visual que el sitio, layout más sobrio (sin 3D).
- Estado vacío con CTA “Abrir primer ticket”.
- Badge de SLA: en plazo (verde), por vencer < 2 h (ámbar), vencido (rojo).
- Accesible por teclado y en móvil; tablas convertidas en tarjetas < 768 px.

---

## 13. Ingeniería de frontend

### 13.1 Estrategia de render

| Ruta | Render | Hidratación |
|---|---|---|
| `/` y páginas de marketing | Estático en build (ISR cada 5 min o revalidate on publish) | Solo navbar, formulario y 3D |
| `/servicios/[slug]` | Estático generado desde API en build + revalidación | Ninguna |
| `/admin/*` | SSR con auth | Isla React completa |
| `/portal/*` | SSR con auth | Isla React/Preact |
| `/gracias`, `/404` | Estático | Ninguna |

### 13.2 Migración desde el código actual

| Actual | Destino |
|---|---|
| `index.html` completo | `src/pages/index.astro` + componentes por sección |
| `<header class="navbar">` | `components/Navbar.astro` + `Navbar.client.ts` (menú, scrollspy) |
| Hero | `components/Hero.astro` + `HeroStats.astro` |
| Tarjetas de servicio | `ServiceCard.astro` alimentado por API/colección |
| Dashboard decorativo | `components/MonitoringPanel.astro` con `aria-hidden` |
| Testimonios | `TestimonialCard.astro` |
| Precios | `PricingTable.astro` + `PlanCard.astro` |
| Formulario | `ContactForm.astro` + isla `ContactForm.client.ts` |
| `styles.css` | `styles/tokens.css`, `base.css`, `layout.css`, `components.css` |
| `main.js` | Módulos: `nav.ts`, `reveal.ts`, `counters.ts`, `tilt.ts`, `form.ts` |
| `background3d.js` | `three/scene.ts` cargado con `import()` diferido |
| `three.min.js` r128 | `three` moderno vía bundler, solo módulos usados |

El CSS se migra **sin reescribir**: se parte el archivo por responsabilidad y se mantienen los selectores durante F1 para reducir riesgo visual.

### 13.3 Presupuesto de rendimiento

| Recurso | Presupuesto (gzip) |
|---|---|
| HTML por página | ≤ 30 KB |
| CSS total | ≤ 25 KB |
| JS crítico (nav + form) | ≤ 40 KB |
| Chunk 3D (lazy) | ≤ 180 KB |
| Imagen LCP (AVIF 1280) | ≤ 120 KB |
| Peso inicial total (móvil) | ≤ 450 KB |
| Fuentes | ≤ 90 KB (2 archivos WOFF2) |

Métricas p75 móvil: LCP ≤ 2.0 s, INP ≤ 200 ms, CLS ≤ 0.05, TTFB ≤ 400 ms.

### 13.4 Imágenes

- Formatos: AVIF → WebP → JPEG fallback.
- Anchos: 640, 1280, 1920, 2560; `sizes="100vw"` en hero, `sizes="(min-width: 768px) 33vw, 100vw"` en tarjetas.
- `width`/`height` siempre presentes para evitar CLS.
- `fetchpriority="high"` solo en la imagen LCP; el resto `loading="lazy"` + `decoding="async"`.
- Placeholder: color dominante o LQIP de 20 px inline.
- Pipeline en build con `sharp`: genera variantes y falla si una imagen supera el presupuesto.
- Eliminar `fondo.png` del repo o reducirlo a un JPEG de 1600 px (~250 KB); corregir permisos a `0644`.

### 13.5 Fuentes

- Autoalojar Inter (400, 500, 600, 700) y Space Grotesk (500, 600, 700) en WOFF2.
- Subset `latin` + `latin-ext`; sin cirílico ni vietnamita.
- `preload` de las dos caras usadas en el hero; `font-display: swap`.
- `size-adjust` en la fuente de fallback para minimizar CLS.
- Eliminar `<link>` a `fonts.googleapis.com` y `fonts.gstatic.com`.
- Licencia OFL incluida en `public/fonts/LICENSE`.

### 13.6 Estrategia 3D

- Cargar solo si: `matchMedia('(min-width: 768px)')`, WebGL disponible, `navigator.connection.saveData !== true`, `deviceMemory >= 4` (si existe).
- `import('three')` en `requestIdleCallback` tras el primer render; nunca bloquea LCP.
- Reducir coste: `IcosahedronGeometry` con detalle ≤ 6, DPR ≤ 1.5, `powerPreference: 'low-power'`.
- Deformación en shader (vertex) en lugar de recorrer vértices en JS cada frame.
- Pausar con `IntersectionObserver` (canvas fuera de viewport) y `visibilitychange`.
- Fallback: gradiente CSS + orbes existentes; mismo aspecto general.
- `prefers-reduced-motion`: un solo frame estático y **repintar en resize** (corrige el bug 3.4.1).
- Destruir contexto en `pagehide` (`renderer.dispose()`).

### 13.7 Formularios

- `autocomplete="name"`, `email`, `tel`, `organization`; `inputmode="tel"` en teléfono.
- `maxlength` alineado con el servidor.
- Mensajes en español, específicos por campo.
- Estado `submitting` con `aria-busy`, timeout de 15 s y botón “Reintentar”.
- Persistencia del borrador en `sessionStorage` (sin datos sensibles) para no perder el mensaje.
- Nunca registrar el contenido del mensaje en analítica.

### 13.8 i18n (preparación, no lanzamiento)

- Textos en `src/i18n/es.ts` con claves; sin cadenas sueltas en componentes.
- Fechas y moneda con `Intl` (`es-MX`, `MXN`).
- `hreflang` y rutas `/en/` reservadas; no se traducen en F1–F3.

---

## 14. SEO

### 14.1 Metadatos por página

| Etiqueta | Regla |
|---|---|
| `<title>` | 50–60 caracteres, marca al final: “Soporte técnico 24/7 \| NovaTech” |
| `meta description` | 140–160 caracteres, con propuesta de valor y CTA |
| `canonical` | URL absoluta sin parámetros, sin trailing slash salvo raíz |
| `og:title`, `og:description`, `og:image` | 1200×630, PNG/JPG < 300 KB |
| `twitter:card` | `summary_large_image` |
| `robots` | `index,follow` salvo `/gracias`, `/admin`, `/portal`, búsquedas internas |
| `lang` | `es-MX` |

### 14.2 JSON-LD

- `Organization` + `LocalBusiness` (dirección, teléfono, horario, `areaServed`, `sameAs`).
- `Service` por página de servicio (`serviceType`, `provider`, `areaServed`).
- `BreadcrumbList` en servicios, casos y blog.
- `FAQPage` en bloques de preguntas frecuentes.
- `Article` en blog.
- `WebSite` + `SearchAction` si hay buscador.

Ejemplo mínimo:

```json
{
  "@context": "https://schema.org",
  "@type": "LocalBusiness",
  "@id": "https://novatech.mx/#business",
  "name": "NovaTech Soluciones de Cómputo",
  "url": "https://novatech.mx",
  "telephone": "+52-55-0000-0000",
  "email": "contacto@novatech.mx",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "Av. Reforma 245",
    "addressLocality": "Ciudad de México",
    "addressRegion": "CDMX",
    "addressCountry": "MX"
  },
  "areaServed": { "@type": "City", "name": "Ciudad de México" },
  "openingHoursSpecification": [{
    "@type": "OpeningHoursSpecification",
    "dayOfWeek": ["Monday","Tuesday","Wednesday","Thursday","Friday"],
    "opens": "09:00",
    "closes": "18:00"
  }]
}
```

> Los datos de arriba son provisionales; deben sustituirse por los reales antes de publicar (S5).

### 14.3 Rastreo e indexación

- `robots.txt` generado: permite todo excepto `/admin`, `/portal`, `/api`, `/gracias`.
- `sitemap.xml` generado en build con `lastmod` real.
- Sin `noindex` accidental en producción (test automático).
- Enlaces internos con texto descriptivo; sin “clic aquí”.
- URLs en minúsculas, guiones, sin fechas ni IDs.

### 14.4 Contenido

- Una intención de búsqueda por página de servicio.
- Estructura: problema → solución → alcance → evidencia → FAQ → CTA.
- 800–1500 palabras en páginas de servicio; 1200+ en artículos.
- Enlazado interno: home → servicio → caso → contacto; blog → servicio.
- Evitar duplicación entre home y páginas de servicio (la home resume, el servicio detalla).

### 14.5 SEO local

- Google Business Profile con categoría “Servicios informáticos”, fotos y horario.
- NAP (nombre, dirección, teléfono) idéntico en sitio, GBP y directorios.
- Reseñas: enlace directo tras cierre de ticket (con consentimiento).
- Páginas de ciudad solo si hay operación real; evitar doorway pages.

### 14.6 Medición

- Search Console y Bing Webmaster verificados.
- Core Web Vitals desde CrUX + laboratorio (Lighthouse CI).
- Informe mensual: impresiones, clics, CTR, posición media, conversiones por landing.

---

## 15. Accesibilidad

**Objetivo:** WCAG 2.2 nivel AA en todas las páginas públicas y del portal.

### 15.1 Correcciones sobre el código actual

| # | Acción | Referencia |
|---|---|---|
| A-01 | Añadir enlace “Saltar al contenido” visible al foco | `index.html` tras `<body>` |
| A-02 | Foco visible unificado (`:focus-visible`) | `styles.css` |
| A-03 | Menú móvil: cerrar con `Escape`, devolver foco al botón, atrapar foco | `main.js:21-34` |
| A-04 | `aria-current="page"` en el enlace activo | scrollspy |
| A-05 | Formulario: `aria-describedby`, `aria-invalid`, resumen de errores | `index.html:386-418` |
| A-06 | `autocomplete` e `inputmode` | campos |
| A-07 | `<option value="...">` estables | `index.html:403-410` |
| A-08 | Contraste de placeholders (hoy ~3:1) | `styles.css:636` |
| A-09 | No comunicar estado solo por color (SLA, errores) | panel/portal |
| A-10 | Área táctil ≥ 24×24 px (ideal 44×44) | botones, iconos |
| A-11 | Jerarquía de encabezados sin saltos | páginas nuevas |
| A-12 | Texto alternativo en imágenes de contenido (el hero es decorativo: `alt=""` correcto) | `index.html:67` |
| A-13 | `prefers-contrast: more` con superficies opacas | `styles.css` |
| A-14 | Sin trampas de teclado en el tilt ni en el canvas | 3D |
| A-15 | Tablas del portal con `caption` y `scope` o tarjetas en móvil | fase 3 |

### 15.2 Checklist de verificación

- [ ] Navegación completa solo con teclado, orden lógico.
- [ ] Axe sin violaciones críticas/serias en todas las rutas.
- [ ] Zoom 200 % sin pérdida de contenido ni scroll horizontal.
- [ ] Reflow a 320 px correcto.
- [ ] Lectura con NVDA (Windows) y VoiceOver (macOS/iOS).
- [ ] Formulario anunciado: errores, carga y éxito.
- [ ] `prefers-reduced-motion` respetado en todo.
- [ ] Contraste comprobado en textos, botones, bordes y placeholders.
- [ ] Sin contenido que parpadee más de 3 veces por segundo.

---

## 16. Seguridad y privacidad

### 16.1 Cabeceras

```http
Content-Security-Policy: default-src 'self'; img-src 'self' data: blob:; media-src 'self';
  script-src 'self'; style-src 'self' 'unsafe-inline'; font-src 'self';
  connect-src 'self' https://api.novatech.mx; frame-ancestors 'none';
  base-uri 'self'; form-action 'self'; upgrade-insecure-requests
Strict-Transport-Security: max-age=63072000; includeSubDomains; preload
X-Content-Type-Options: nosniff
Referrer-Policy: strict-origin-when-cross-origin
Permissions-Policy: camera=(), microphone=(), geolocation=(), payment=()
Cross-Origin-Opener-Policy: same-origin
```

`style-src 'unsafe-inline'` es necesario por los estilos inline del progreso y las variables de avatar; se puede endurecer con nonces en SSR.

### 16.2 Controles

| Área | Control |
|---|---|
| Autenticación | Argon2id, bloqueo progresivo, 2FA opcional, sesiones revocables |
| CSRF | Token de doble envío en todo método mutables |
| XSS | Escape por defecto del framework; Markdown saneado con allowlist; nunca `innerHTML` con datos de usuario |
| SQL | Consultas parametrizadas (Drizzle); sin concatenación |
| Subidas | Magic bytes, límite de tamaño, antivirus (ClamAV) en segundo plano, servido desde dominio distinto |
| Secretos | Gestor del proveedor; nunca en el repo; rotación trimestral |
| Dependencias | `npm audit` en CI, Dependabot semanal, lockfile obligatorio |
| Logs | Sin contraseñas, tokens, PII completa ni cuerpos de mensajes |
| Backups | Diarios, cifrados, probados trimestralmente |
| Acceso a BD | Solo desde la API; sin exposición pública; usuarios con mínimo privilegio |

### 16.3 Privacidad (LFPDPPP, México)

- **Aviso de privacidad integral** accesible desde el footer y junto al formulario.
- **Consentimiento expreso** para finalidades primarias y secundarias; checkbox no premarcado.
- **Datos mínimos:** nombre, correo, teléfono opcional, empresa opcional, mensaje.
- **Finalidades:** contactar, cotizar, dar seguimiento; marketing solo con consentimiento separado.
- **Derechos ARCO:** correo dedicado `privacidad@` y formulario; respuesta ≤ 20 días hábiles.
- **Transferencias:** solo encargados (hosting, correo, CRM) con contrato y cláusulas.
- **Seguridad:** cifrado en tránsito y en reposo, control de acceso por rol, registro de auditoría.
- **Retención:** según tabla 8.5; aviso de privacidad lo declara.
- **Cookies:** analítica sin cookies; si se añade una que identifique, banner con aceptar/rechazar y bloqueo previo.
- **Menores:** sitio B2B, no dirigido a menores; no se recogen datos de menores.

### 16.4 Respuesta a incidentes

1. Detectar y clasificar (Sentry, uptime, reporte).
2. Contener (revocar sesiones, rotar claves, aislar servicio).
3. Evaluar alcance y datos afectados.
4. Notificar a afectados y autoridad si hay datos personales comprometidos (plazo legal aplicable).
5. Post-mortem sin culpables, con acciones y fecha.

---

## 17. Infraestructura, CI/CD y operación

### 17.1 Topología

| Componente | Proveedor | Plan inicial |
|---|---|---|
| Web estática | Cloudflare Pages | Free/Pro |
| API | Fly.io (2 instancias pequeñas) o Railway | ~15–25 USD/mes |
| Postgres | Neon o Supabase | Free/Pro |
| Redis | Upstash | Pay per use |
| Objetos | Cloudflare R2 | ~1 USD/mes |
| Correo | Resend | 20 USD/mes |
| DNS + WAF | Cloudflare | Free |
| Errores | Sentry | Free/Team |
| Analítica | Plausible self-host o cloud | 9 USD/mes |

Coste estimado F1–F2: **45–75 USD/mes**.

### 17.2 CI/CD (GitHub Actions)

```yaml
# .github/workflows/ci.yml (esquema)
on: [pull_request, push]

jobs:
  quality:
    steps:
      - checkout
      - setup-node 22 + cache
      - pnpm install --frozen-lockfile
      - pnpm lint
      - pnpm typecheck
      - pnpm test -- --coverage
      - pnpm build
      - pnpm exec playwright test
      - pnpm exec axe --exit
      - pnpm exec lighthouse-ci autorun   # presupuestos de 13.3
  migrate:
    if: branch == main
    needs: quality
    environment: production
    steps:
      - pnpm db:migrate
  deploy:
    needs: migrate
    steps:
      - deploy web (Pages)
      - deploy api (Fly)
      - smoke test /health y /api/v1/services
      - notificar
```

Reglas: PR obligatorio, 1 revisión, checks verdes, sin `force push` a `main`. Migraciones destructivas prohibidas sin plan de reversión.

### 17.3 Backups y recuperación

- Postgres: snapshot diario + PITR 7 días (Neon).
- R2: versionado de objetos y ciclo de vida.
- Prueba de restauración trimestral documentada.
- **RPO** ≤ 15 min; **RTO** ≤ 2 h.

### 17.4 Observabilidad

| Señal | Herramienta | Alerta |
|---|---|---|
| Errores 5xx | Sentry + logs | > 1 % en 5 min |
| Latencia API p95 | Logs/métricas | > 800 ms en 10 min |
| Disponibilidad | UptimeRobot/Better Stack | 2 fallos consecutivos |
| Cola de correo | Consulta a `email_outbox` | > 20 pendientes 15 min |
| SLA tickets | Job diario | Tickets por vencer |
| Core Web Vitals | CrUX + Lighthouse CI | Fuera de presupuesto 7 días |
| Espacio en BD | Métricas del proveedor | > 80 % |

Logs estructurados JSON con `requestId`, ruta, estado, duración y `ip_hash`; sin PII.

### 17.5 Runbook mínimo

- **API caída:** verificar deploy, revisar Sentry, rollback a la versión anterior, comprobar `/health`.
- **BD no responde:** revisar conexiones, reiniciar pool, restaurar PITR si hay corrupción.
- **Correo fallando:** revisar dominio/DKIM, reintentar outbox, avisar a ventas por canal alterno.
- **Spam masivo:** activar Turnstile, endurecer rate limit, purgar leads `spam`.
- **Fuga de datos:** seguir 16.4 y rotar credenciales.

---

## 18. Testing y calidad

### 18.1 Matriz

| Nivel | Herramienta | Qué cubre | Umbral |
|---|---|---|---|
| Unitario | Vitest | Validaciones, SLA, formato de moneda, slugs | ≥ 80 % en `services/` |
| Integración | Vitest + Testcontainers | API + Postgres real, constraints, migraciones | Rutas críticas |
| E2E | Playwright | Formulario, navegación, admin CRUD, portal | Flujos P0 |
| Accesibilidad | axe-core | Todas las rutas públicas | 0 críticas |
| Visual | Playwright screenshots | Home, precios, servicio, admin | Diferencia < 0.5 % |
| Rendimiento | Lighthouse CI | Presupuestos 13.3 | Bloqueante |
| Carga | k6 | `POST /leads` 50 rps, lectura 200 rps | p95 < 300 ms |
| Seguridad | `npm audit`, ZAP baseline | Dependencias y cabeceras | 0 altas |

### 18.2 Casos obligatorios

1. Enviar formulario válido → 201, lead en BD, dos correos encolados.
2. Enviar sin consentimiento → 422, sin inserción.
3. Honeypot relleno → 202 simulado, sin inserción, log.
4. 6 envíos por IP en 1 h → 429 con `Retry-After`.
5. Duplicar `Idempotency-Key` → misma respuesta, un solo lead.
6. Correo inválido y mensaje corto → errores por campo.
7. Login correcto/incorrecto/bloqueo tras 5 intentos.
8. Editor no puede acceder a leads (403).
9. Ticket creado calcula SLA correcto según plan y prioridad.
10. Cliente no ve notas internas.
11. Adjunto > 10 MB rechazado.
12. Página 404 devuelve estado 404 real.
13. `robots.txt` bloquea `/admin` y `/portal`.
14. Reduced motion: sin animación y canvas repintado al redimensionar.

### 18.3 Revisión manual antes de cada release

- Safari iOS y macOS, Chrome Android, Firefox, Edge.
- 320 px, 375 px, 768 px, 1024 px, 1440 px, 2560 px.
- Teclado y lector de pantalla en el formulario.
- Enlaces rotos (crawler), imágenes faltantes, consola limpia.
- Metadatos y OG con validador de tarjetas.

---

## 19. Roadmap por fases

> Estimaciones para 1 desarrollador full-stack + 0.5 diseñador/contenido. No incluyen tiempos de aprobación del cliente.

### F0 — Higiene y blockers (1 semana)

**Objetivo:** dejar el activo actual publicable sin fugas evidentes.

- Datos reales de contacto, dominio y razón social; encargo del texto legal.
- Corregir permisos de `fondo.png`, eliminar `fondo.webp` huérfano.
- Favicon, manifest, 404, página de gracias.
- Repositorio, linting, CI básico, entornos.
- Fix del canvas en reduced motion y del doble bucle.

**Aceptación:** sitio desplegado en staging, sin datos provisionales, 404 correcta, CI verde.

### F1 — Captación real (3 semanas)

**Objetivo:** ningún lead se pierde.

- Migración a Astro de la home (misma apariencia).
- API de leads + Postgres + correo + outbox.
- Formulario real con validación, antispam, estados y `/gracias`.
- Aviso de privacidad y consentimiento.
- SEO base: metadatos, canonical, OG, JSON-LD, sitemap, robots.
- Analítica sin cookies y eventos de conversión.
- Panel mínimo de leads (lista, detalle, estado, nota, export).
- Presupuesto de rendimiento y fuentes autoalojadas.

**Aceptación:** lead real de punta a punta en producción; correo interno y acuse recibidos; 0 violaciones críticas de axe; Lighthouse móvil ≥ 90; LCP ≤ 2.0 s.

### F2 — Autonomía editorial y SEO (3 semanas)

**Objetivo:** publicar sin deploy y captar long-tail.

- CMS completo (servicios, planes, testimonios, posts, legales, medios, ajustes).
- Páginas `/servicios`, `/servicios/[slug]`, `/precios`, `/nosotros`, `/contacto`.
- Blog (opcional) con RSS.
- Roles, auditoría, versiones y vista previa.
- Redirecciones y enlazado interno.
- Sustitución de contenido hardcodeado por datos.

**Aceptación:** el equipo publica un servicio y un artículo sin desarrollador; revalidación < 5 min; sitemap actualizado; 100 en SEO.

### F3 — Portal de cliente (5 semanas)

**Objetivo:** trazabilidad de contratos de soporte.

- Clientes, proyectos, tickets, mensajes, adjuntos.
- Enlace mágico, sesiones, permisos.
- SLA, recordatorios, notificaciones.
- Panel de agente y bandeja.
- Onboarding de 3 clientes piloto.

**Aceptación:** cliente piloto abre y sigue un ticket; SLA correcto; sin acceso cruzado entre clientes (test explícito).

### F4 — Optimización y automatización (2 semanas)

- 3D en shader y presupuesto validado.
- A/B testing de hero y CTA (sin cookies).
- Automatizaciones CRM, reseñas y newsletter.
- Informe mensual automatizado.
- Hardening: CSP con nonces, 2FA obligatorio para admin.

**Aceptación:** mejoras medibles en conversión o rendimiento; sin regresiones de accesibilidad.

### Resumen

| Fase | Duración | Valor entregado | Riesgo |
|---|---|---|---|
| F0 | 1 sem | Publicable y seguro | Bajo |
| F1 | 3 sem | Leads reales + SEO base | Medio |
| F2 | 3 sem | Autonomía y contenido | Medio |
| F3 | 5 sem | Retención y soporte | Alto |
| F4 | 2 sem | Eficiencia | Bajo |

---

## 20. Backlog priorizado

### P0 — Bloqueantes

| ID | Tarea | Fase |
|---|---|---|
| NT-001 | Confirmar datos comerciales y legales reales | F0 |
| NT-002 | Aviso de privacidad y consentimiento | F1 |
| NT-003 | API `POST /leads` + persistencia | F1 |
| NT-004 | Formulario real con estados y errores | F1 |
| NT-005 | Correo interno + acuse + outbox | F1 |
| NT-006 | Corregir permisos de imágenes y peso del hero | F0 |
| NT-007 | 404, `/gracias`, favicon | F0 |
| NT-008 | Rate limiting y antispam | F1 |
| NT-009 | Metadatos, canonical, OG, JSON-LD, sitemap | F1 |
| NT-010 | CI + entornos + backups | F0–F1 |

### P1 — Necesarios para operar

| ID | Tarea | Fase |
|---|---|---|
| NT-011 | Panel de leads con estados y notas | F1 |
| NT-012 | Analítica y eventos | F1 |
| NT-013 | CMS de servicios/planes/testimonios | F2 |
| NT-014 | Páginas de servicio | F2 |
| NT-015 | Blog | F2 |
| NT-016 | Roles y auditoría | F2 |
| NT-017 | Sustituir Google Fonts | F1–F2 |
| NT-018 | Optimizar 3D (lazy, shader, fallback) | F1–F4 |
| NT-019 | CTA móvil visible | F1 |
| NT-020 | Tests E2E y a11y en CI | F1 |

### P2 — Mejoras

| ID | Tarea | Fase |
|---|---|---|
| NT-021 | Casos de éxito | F2 |
| NT-022 | Newsletter con doble opt-in | F2 |
| NT-023 | Buscador interno | F4 |
| NT-024 | A/B testing | F4 |
| NT-025 | Facturas en portal | F4 |
| NT-026 | i18n inglés | F4+ |
| NT-027 | Chat/WhatsApp automatizado | F4 |
| NT-028 | Base de conocimiento | F4 |

---

## 21. Riesgos

| # | Riesgo | Prob. | Impacto | Mitigación |
|---|---|---|---|---|
| R1 | Datos de contacto/legales no llegan a tiempo | Alta | Alto | Bloquear lanzamiento; usar placeholders solo en staging |
| R2 | El 3D degrada móviles de gama baja | Media | Medio | Lazy, shader, DPR bajo, fallback estático, medir en dispositivos reales |
| R3 | Spam masivo al abrir el formulario | Alta | Medio | Capas de 10.3, Turnstile bajo demanda, alertas |
| R4 | Scope creep del portal | Alta | Alto | F3 separada, criterios de aceptación cerrados, piloto con 3 clientes |
| R5 | Contenido editorial escaso | Media | Alto | Plan de 8 páginas + 6 artículos antes de F2; responsable asignado |
| R6 | Migración a Astro rompe el diseño | Media | Medio | Migración por secciones, capturas visuales, revisión en 6 viewports |
| R7 | Dependencia de un solo proveedor | Baja | Medio | Postgres estándar, contenedores, backups exportables |
| R8 | Three.js r128 con vulnerabilidades | Media | Bajo | Actualizar en F1 o aislar en iframe si se retrasa |
| R9 | Pérdida de leads por fallo de correo | Media | Alto | Outbox + reintentos + alerta de cola + registro en panel |
| R10 | Incumplimiento de privacidad | Baja | Alto | Revisión legal del aviso, consentimiento, retención y ARCO |

---

## 22. Definición de terminado y checklist de lanzamiento

### 22.1 Definition of Done (por historia)

- [ ] Criterios de aceptación verificados.
- [ ] Código revisado por otra persona.
- [ ] Tests unitarios/integración/e2e según aplique.
- [ ] Sin violaciones nuevas de axe.
- [ ] Presupuestos de rendimiento respetados.
- [ ] Textos en español revisados.
- [ ] Analítica instrumentada.
- [ ] Documentación actualizada (README/runbook).
- [ ] Desplegado en staging y validado.

### 22.2 Checklist de lanzamiento

**Contenido y marca**
- [ ] Nombre, logo, razón social y datos fiscales reales.
- [ ] Teléfono, WhatsApp, correo y dirección verificados.
- [ ] Precios y alcance de planes aprobados por dirección.
- [ ] Testimonios con permiso escrito.
- [ ] Textos sin faltas; revisión editorial.

**Legal**
- [ ] Aviso de privacidad publicado y enlazado.
- [ ] Términos de servicio publicados.
- [ ] Checkbox de consentimiento no premarcado.
- [ ] Correo `privacidad@` operativo.
- [ ] Contratos con encargados (hosting, correo, CRM).

**Técnico**
- [ ] Dominio, DNS, TLS y redirecciones (http→https, www→apex).
- [ ] `robots.txt` y `sitemap.xml` correctos.
- [ ] Sin `noindex` en páginas públicas.
- [ ] 404 y 500 personalizadas.
- [ ] Formulario probado en producción con lead real.
- [ ] Correos llegan a inbox (SPF/DKIM/DMARC).
- [ ] Backups activos y restauración probada.
- [ ] Alertas configuradas.
- [ ] Lighthouse móvil ≥ 90 en las 4 categorías.
- [ ] Sin errores en consola.
- [ ] Favicon y OG validados.

**Operación**
- [ ] Panel accesible para el equipo con roles.
- [ ] Manual de 1 página para publicar y gestionar leads.
- [ ] Responsable de leads y SLA asignado.
- [ ] Plan de respuesta a incidentes compartido.

---

## 23. Anexos

### A. Variables de entorno

```bash
# Web
PUBLIC_API_URL=https://api.novatech.mx/api/v1
PUBLIC_SITE_URL=https://novatech.mx
PUBLIC_ANALYTICS_DOMAIN=novatech.mx
PUBLIC_TURNSTILE_SITE_KEY=

# API
NODE_ENV=production
PORT=3000
DATABASE_URL=postgres://...
REDIS_URL=redis://...
SESSION_SECRET=            # 32+ bytes aleatorios
IP_HASH_SALT=              # sal para hashear IPs
RESEND_API_KEY=
MAIL_FROM="NovaTech <no-reply@novatech.mx>"
SALES_EMAIL=ventas@novatech.mx
PRIVACY_EMAIL=privacidad@novatech.mx
CRM_WEBHOOK_URL=
CRM_WEBHOOK_SECRET=
R2_ACCOUNT_ID=
R2_ACCESS_KEY_ID=
R2_SECRET_ACCESS_KEY=
R2_BUCKET=novatech-media
SENTRY_DSN=
TURNSTILE_SECRET_KEY=
```

Nunca se commitea `.env`; se documenta `.env.example` sin valores.

### B. Convenciones de código y Git

- **Commits:** Conventional Commits (`feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:`).
- **Ramas:** `main` protegida; `feat/NT-012-panel-leads`; squash merge.
- **TypeScript:** `strict: true`, sin `any` implícito.
- **Nombres:** componentes en PascalCase, funciones en camelCase, tablas en snake_case plural.
- **CSS:** BEM ligero o clases utilitarias del design system; sin `!important` salvo utilidad.
- **Accesibilidad:** toda PR de UI incluye revisión de teclado.
- **Documentación:** ADR para decisiones que cuestan más de un día revertir.

### C. Eventos analíticos

| Evento | Propósito |
|---|---|
| `pageview` | Tráfico por ruta |
| `cta_click` | Intención |
| `form_start` | Fricción inicial |
| `form_submit` | Intento |
| `form_success` | Conversión |
| `form_error` | Calidad del formulario |
| `phone_click` / `whatsapp_click` | Canales alternos |
| `plan_select` | Interés comercial |
| `service_view` | Contenido más consultado |
| `portal_login` | Adopción del portal |

### D. Preguntas abiertas

1. ¿Cuál es el dominio definitivo y la razón social?
2. ¿Teléfono, WhatsApp, correo y dirección reales?
3. ¿Los precios (899 / 2,499 MXN) son definitivos? ¿Incluyen IVA?
4. ¿Existe CRM? ¿Cuál y con qué plan?
5. ¿Se ofrecerá portal de cliente en los próximos 6 meses?
6. ¿Hay equipo de contenido o se subcontrata?
7. ¿Se requiere inglés?
8. ¿Restricciones de hosting (proveedor, país, cumplimiento)?
9. ¿Presupuesto y fecha objetivo de lanzamiento?
10. ¿Activos de marca (logo vectorial, manual, fotos propias)?

### E. Glosario

| Término | Definición |
|---|---|
| Lead | Persona que solicita información o cotización |
| SLA | Acuerdo de nivel de servicio; plazo comprometido |
| CMS | Sistema de gestión de contenido |
| ISR | Regeneración estática incremental |
| LCP / INP / CLS | Métricas de Core Web Vitals |
| PITR | Recuperación a un punto en el tiempo |
| RPO / RTO | Pérdida y tiempo de recuperación aceptables |
| LFPDPPP | Ley Federal de Protección de Datos Personales en Posesión de los Particulares |
| ARCO | Derechos de Acceso, Rectificación, Cancelación y Oposición |

---

**Fin del documento.** Cualquier cambio de alcance debe reflejarse aquí antes de implementarse; este archivo es la fuente de verdad del proyecto.
