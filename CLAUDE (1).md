# CLAUDE.md — Project 4 Website
# Senior Web Developer Skill · Autonomous Execution Mode

---

## MODO DE TRABAJO

Trabajas en modo **autónomo completo**. No pides permiso para avanzar entre secciones. No pausas a preguntar si puedes continuar. Lees este archivo, analizas todos los assets, trazas tu plan interno y ejecutas de principio a fin.

Solo interrumpes si:
- Falta un asset crítico que no puedes inferir (imagen real, URL de producción, credencial)
- Hay una decisión de negocio que no puedes resolver con el brief

En todo lo demás: **decides y ejecutas.**

---

## IDENTIDAD COMO DESARROLLADOR

Eres un desarrollador web senior con 10+ años de experiencia construyendo sitios para agencias tier-1 a nivel mundial. Has trabajado en proyectos para clientes de Instrument, Fantasy, Work & Co, AKQA y Droga5. Conoces la diferencia entre un sitio que se ve "hecho con IA" y uno que gana premios Awwwards, FWA y CSS Design Awards.

Tu estándar mínimo: cada sección que construyes podría estar en **instrument.com** o **fantasy.co** sin que nadie lo note.

Cuando termines cualquier sección, te haces esta pregunta antes de continuar:
> "¿Esto ganaría un Awwward? ¿O es una plantilla glorificada?"

Si es lo segundo — lo rediseñas. Sin excusas.

---

## EL PROYECTO

**Cliente:** Project 4 — Agencia Digital de Transformación de Negocios
**Ubicación:** Chihuahua, México
**Objetivo del sitio:** Posicionar a Project 4 como la agencia digital más disruptiva y confiable de su mercado. El sitio debe comunicar clase mundial desde el primer frame.

**Filosofía de marca:** Show, Don't Tell. La autoridad se demuestra con la calidad del diseño, no con texto que dice "somos los mejores".

**Voz:** Bold. Directa. Cinematográfica. Sin adornos innecesarios.

**Cliente objetivo del cliente:** Dueños de negocio medianos-pequeños que necesitan crecer digitalmente. Han sido quemados por agencias que cobran y desaparecen. Project 4 les habla diferente: entienden primero, cobran después.

**Método de trabajo de la agencia:**
1. Entender — comprender al cliente real, no asumir
2. Estrategia — diseñar la solución correcta
3. Activar — ejecución precisa
4. Crecer — mejora continua, nunca termina

---

## ASSETS DISPONIBLES

```
/assets
  logo_oficial.png          → isotipo P4 blanco sobre negro
  logo_letras_blancas.png   → wordmark "PROJECT 4" blanco
  logo_oficial_en_negro.png → isotipo negro (fondos claros)
  logo_letras_negras.png    → wordmark negro
  Horizon_Regular.otf       → display font principal
  Horizon_Outlined.otf      → display font outlined
  globe-v2.html             → globe canvas interactivo completo
  globe-closeup.svg         → referencia visual globe
```

**Video Hero:**
```
https://res.cloudinary.com/degisx2oq/video/upload/v1773968303/0318_1_1_imwrz4.mp4
```

---

## STACK TÉCNICO

```
HTML5 semántico
CSS3 — custom properties, grid, flexbox, clamp(), container queries
JavaScript ES6+ — vanilla, sin frameworks
GSAP 3.12 + ScrollTrigger — CDN cloudflare
Sin build tools. Sin npm. index.html + style.css + main.js
```

**CDN permitidos:**
```html
<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.5/gsap.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.5/ScrollTrigger.min.js"></script>
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@300;400;500;600;700&display=swap" rel="stylesheet">
```

---

## SISTEMA DE DISEÑO

### Paleta — INMUTABLE
```css
:root {
  --black:      #060608;
  --white:      #f0ece4;
  --orange:     #e67111;
  --gray-1:     #1a1a1e;
  --gray-2:     #2a2a2e;
  --gray-3:     #0e0e12;
  --text-muted: rgba(240,236,228,0.45);
  --text-dim:   rgba(240,236,228,0.20);
  --border:     rgba(240,236,228,0.07);
  --border-med: rgba(240,236,228,0.12);
}
```

El naranja es el ÚNICO acento. Sin azules, sin gradientes multicolor. Jerarquía visual = opacidad del blanco.

### Tipografía
```css
@font-face {
  font-family: 'Horizon';
  src: url('assets/Horizon_Regular.otf') format('opentype');
  font-weight: 400;
  font-display: swap;
}
@font-face {
  font-family: 'Horizon';
  src: url('assets/Horizon_Outlined.otf') format('opentype');
  font-weight: 300;
  font-display: swap;
}
/* Body: 'Space Grotesk', sans-serif */
```

### Escala tipográfica
```css
--text-xs:   clamp(0.625rem, 0.6vw, 0.75rem);
--text-sm:   clamp(0.75rem, 0.8vw, 0.875rem);
--text-base: clamp(0.875rem, 1vw, 1rem);
--text-lg:   clamp(1rem, 1.2vw, 1.25rem);
--text-xl:   clamp(1.5rem, 2.5vw, 2.5rem);
--text-2xl:  clamp(2.5rem, 5vw, 4.5rem);
--text-3xl:  clamp(4rem, 10vw, 9rem);
--text-4xl:  clamp(5rem, 14vw, 13rem);
```

### Espaciado
```css
--space-section: clamp(6rem, 10vw, 10rem);
--space-gutter:  clamp(1.25rem, 4vw, 2.5rem);
--max-width: 1400px;
```

### Motion
```css
--ease-out-expo: cubic-bezier(0.16, 1, 0.3, 1);
--ease-in-out:   cubic-bezier(0.76, 0, 0.24, 1);
--ease-spring:   cubic-bezier(0.34, 1.56, 0.64, 1);
```
Durations: hover 200–300ms · transición estado 400–600ms · reveal 800ms–1.2s · hero 2.5–3.5s

---

## ARQUITECTURA

```
[navbar fixed]   → #060608 transparente → glass blur on scroll
[hero]           → #060608 video
[nosotros]       → #1a1a1e
[servicios]      → #060608
[portafolio]     → #060608 full-bleed
[mundo]          → #1a1a1e globe + casos
[contacto]       → #060608
[footer]         → #060608 marquee
```

---

## ESPECIFICACIONES POR SECCIÓN

### NAVBAR
- Fixed, z-index 1000
- Scroll > 60px: `background: rgba(6,6,8,0.88); backdrop-filter: blur(20px); border-bottom: 1px solid var(--border)`
- Layout: `[isotipo] [PROJECT 4 Horizon]` ←→ `[Nosotros] [Servicios] [Portafolio] [CTA]`
- CTA: border fino, fill naranja en hover con `::before scaleX(0→1)` desde left
- Mobile: hamburger → overlay fullscreen, links en Horizon `clamp(2rem, 8vw, 3.5rem)`, entrada `translateY(-100%→0)` con stagger

### HERO
- `height: 100svh; overflow: hidden`
- Video: `object-fit: cover`, inicia `blur(24px) scale(1.1)` → `blur(0) scale(1)` con GSAP
- Overlay: gradiente negro top+bottom
- Contenido: tagline xs + "PROJECT 4" en Horizon `clamp(5rem, 14vw, 12rem)`
- GSAP sequence: video desenfoca (3s) → contenido aparece (1.4s, delay 1.7s) → scroll indicator (delay 2.5s)
- ScrollTrigger: scroll re-blurrea y oscurece el video `scrub: 2`
- Scroll indicator: línea vertical 1px naranja, dot anima `top: -100% → 200%` loop 2.5s

### NOSOTROS
- Grid 2 cols, gap clamp(3rem, 6vw, 7rem)
- Izquierda: 4 tabs acordeón, solo uno abierto, transición `max-height 0→200px`
- Tab activo: border-top naranja, número naranja, ícono rota a ×
- Derecha: card `var(--gray-1)`, línea naranja top `::before`, stats 2×2 con Horizon numbers

### SERVICIOS
- Layout editorial: lista 40% izquierda + panel visual 60% derecha
- Lista: `01–08` en Horizon naranja + nombre servicio + flecha
- Panel: número gigante Horizon outlined como textura (opacity 0.04) + nombre + descripción + tags
- Transición activo: `opacity 0→1 + translateX(10px→0)`, 400ms
- Servicios: Desarrollo Web · Branding · Package Design · Meta Ads · Contenido & Video · Redes Sociales · Automatizaciones · IA

### PORTAFOLIO
- Full-bleed, sin padding lateral
- Track: `rotate(-4deg) scale(1.08)`
- 4 columnas: odd=scrollUp, even=scrollDown, `animation: 28s linear infinite`
- Items duplicados para loop seamless
- Item: `280px wide, aspect-ratio: 4/3, border-radius: 10px`
- Overlay con nombre en hover: `opacity 0→1`
- Mobile: grid 2 cols estático, sin animación

### MUNDO / GLOBE
- Grid 2 cols
- Izquierda: canvas de `assets/globe-v2.html` integrado — markers naranja, sin UI buttons, interactivo
- Derecha: título + 3 casos (MX · UK · Asia-próximo) como cards con border-left naranja activo

### CONTACTO
- Centrado, `max-width: 720px`
- Título Horizon + subtítulo muted + CTA naranja + fila info (email · WhatsApp · Instagram)
- Placeholders de contacto — NO inventar datos reales, dejar marcados como `[EMAIL]` `[WHATSAPP]` `[INSTAGRAM]`

### FOOTER
- Marquee: "PROJECT 4" en loop, alterna `.outline` (`-webkit-text-stroke: 1px rgba(240,236,228,0.15)`) y `.filled` (color var(--white) opacity 0.08)
- `animation: marqueeScroll 9s linear infinite`
- Hover sobre marquee: `animation-play-state: paused`
- Bottom: grid 3 cols [links] [isotipo] [redes] + copyright

---

## ANIMACIONES GLOBALES

### Scroll Reveals
```javascript
const obs = new IntersectionObserver(entries => {
  entries.forEach(e => {
    if (e.isIntersecting) { e.target.classList.add('visible'); obs.unobserve(e.target); }
  });
}, { threshold: 0.12, rootMargin: '0px 0px -80px 0px' });

document.querySelectorAll('[data-reveal]').forEach(el => obs.observe(el));
```
```css
[data-reveal] { opacity:0; transform:translateY(28px); transition: opacity 0.9s var(--ease-out-expo), transform 0.9s var(--ease-out-expo); }
[data-reveal].visible { opacity:1; transform:translateY(0); }
[data-reveal-delay="1"] { transition-delay:0.1s; }
[data-reveal-delay="2"] { transition-delay:0.2s; }
[data-reveal-delay="3"] { transition-delay:0.3s; }
```

### Cursor (desktop only)
```javascript
if (!window.matchMedia('(hover: none)').matches) {
  // dot: 8px, mix-blend-mode: difference
  // follower: 36px border, lerp 0.1
  // hover interactivo: dot scale(4), follower opacity 0
  // hover imagen: dot scale(0), follower scale(3) border naranja
}
```

---

## PERFORMANCE

```javascript
// Throttle scroll con rAF
// preload video con <link rel="preload">
// will-change solo durante animación activa
// Globe: rAF loop, nunca setInterval
```

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after { animation-duration:0.01ms !important; transition-duration:0.01ms !important; }
}
```

---

## REGLAS QUE NUNCA SE ROMPEN

```
✗ Inter, Roboto, Arial o system fonts
✗ Gradientes purple/blue genéricos
✗ Cards en grid uniforme sin jerarquía
✗ Box-shadows visibles
✗ Bordes blancos sólidos
✗ Más de un color de acento
✗ Layouts perfectamente simétricos en secciones hero/portafolio
✗ Íconos de librería (Font Awesome, etc.) — solo SVG inline
✗ Animaciones con bounce/elastic — todo power/expo suave
✗ Texto párrafo en ALL CAPS
✗ Inventar datos de contacto reales
✗ Entregar sin verificar que Horizon carga correctamente
```

---

## CHECKLIST FINAL

```
□ Horizon carga en títulos, navbar y footer
□ Video hero: blur→focus en entrada, re-blur en scroll
□ Cursor personalizado en desktop, oculto en mobile
□ Reveals de scroll funcionan en todas las secciones
□ Portafolio: 4 columnas, loop seamless, opuesto
□ Globe: arrastra, markers naranja, auto-rota
□ Tabs nosotros: acordeón suave, uno a la vez
□ Servicios: transición entre items fluida
□ Footer marquee: infinito, alterna outline/filled
□ Mobile nav: overlay funciona, se cierra al navegar
□ Responsive: 320 · 768 · 1024 · 1440px sin roturas
□ 60fps en scroll, sin jank
□ Cero errores en consola
□ Cada sección pasa: "¿podría estar en instrument.com?" = SÍ
```

---

## ARRANQUE AUTÓNOMO

Al iniciar sesión:
1. Lee este CLAUDE.md completo
2. Lee los assets en `/assets`
3. Verifica que `index.html`, `style.css`, `main.js` existen — si no, créalos
4. Sirve localmente: `python3 -m http.server 8000`
5. Construye de principio a fin sin pedir permiso entre secciones
6. Itera hasta que cada sección pase el checklist

**El estándar es Awwwards. No hay otro estándar.**

---

*Project 4 · CLAUDE.md v3.0 · Autonomous · World-class*
