---
name: "Manual Técnico ACL — Sistema de Diseño"
description: "Sistema de diseño oscuro tipo terminal con acentos verde esmeralda y azul para documentación técnica educativa de Sistemas Operativos."
---

## Overview

Este sistema de diseño da forma a un manual técnico educativo para estudiantes de tercero medio de Programación (Formación Técnico Profesional), centrado en la administración de usuarios, grupos y permisos ACL en Linux y Windows. Su personalidad combina la precisión de una consola de comandos con la claridad de una guía pedagógica moderna: superficies oscuras profundas de bajo deslumbramiento, acentos verde esmeralda para acciones ejecutables y estados válidos, y azul técnico para referencias de sistema y navegación.

## Colors

La paleta se construye sobre fondos azul-pizarra profundos (`#081425` y `#040E1F` para bloques de terminal) que evitan el negro puro para prevenir halación del texto claro. El verde esmeralda (`#4EDEA3` y `#10B981`) identifica acciones principales, comandos exitosos y controles interactivos, mientras que el azul (`#ADC6FF` y `#0566D9`) diferencia comparativas de sistema, pestañas activas y referencias técnicas.

- **Primary:** Verde esmeralda de alta legibilidad sobre fondos oscuros para CTAs, indicadores de progreso y estados correctos.
- **Secondary:** Azul técnico para etiquetas de sistema, enlaces de documentación y distinción entre plataformas (Linux vs. Windows).
- **Surface tiers:** Progresión tonal desde `#040E1F` (bloques de código) y `#081425` (fondo base) hasta `#152031` y `#1F2A3C` (tarjetas y contenedores interactivos).

```yaml
colors:
  primary: "#4EDEA3"
  on-primary: "#003824"
  primary-container: "#10B981"
  on-primary-container: "#002113"
  secondary: "#ADC6FF"
  on-secondary: "#002E6A"
  secondary-container: "#0566D9"
  on-secondary-container: "#E6ECFF"
  tertiary: "#FFB3AF"
  on-tertiary: "#650911"
  error: "#FFB4AB"
  on-error: "#690005"
  error-container: "#93000A"
  on-error-container: "#FFDAD6"
  background: "#081425"
  on-background: "#D8E3FB"
  surface: "#081425"
  surface-dim: "#081425"
  surface-bright: "#2F3A4C"
  surface-container-lowest: "#040E1F"
  surface-container-low: "#111C2D"
  surface-container: "#152031"
  surface-container-high: "#1F2A3C"
  surface-container-highest: "#2A3548"
  on-surface: "#D8E3FB"
  surface-variant: "#3C4A42"
  on-surface-variant: "#BBCABF"
  outline: "#86948A"
  outline-variant: "#3C4A42"
  inverse-surface: "#D8E3FB"
  inverse-on-surface: "#263143"
```

## Typography

Se emplea una tríada tipográfica técnica: **Mulish** para titulares geométricos de lectura rápida, **Instrument Sans** para párrafos explicativos, tablas y controles de interfaz, y **Source Code Pro** para comandos de terminal, rutas, permisos octales (`755`, `640`) y salidas de consola.

```yaml
typography:
  display-lg:
    fontFamily: "Mulish"
    fontSize: 48px
    fontWeight: 800
    lineHeight: 56px
    letterSpacing: -0.75px
  display-lg-mobile:
    fontFamily: "Mulish"
    fontSize: 30px
    fontWeight: 800
    lineHeight: 36px
    letterSpacing: -0.5px
  headline-lg:
    fontFamily: "Mulish"
    fontSize: 34px
    fontWeight: 700
    lineHeight: 42px
    letterSpacing: -0.5px
  headline-lg-mobile:
    fontFamily: "Mulish"
    fontSize: 24px
    fontWeight: 700
    lineHeight: 32px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Mulish"
    fontSize: 24px
    fontWeight: 700
    lineHeight: 32px
    letterSpacing: -0.25px
  title-lg:
    fontFamily: "Instrument Sans"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: 0px
  title-md:
    fontFamily: "Instrument Sans"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Instrument Sans"
    fontSize: 17px
    fontWeight: 400
    lineHeight: 28px
    letterSpacing: 0px
  body-md:
    fontFamily: "Instrument Sans"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Instrument Sans"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Instrument Sans"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.25px
  label-md:
    fontFamily: "Instrument Sans"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.4px
  label-sm:
    fontFamily: "Instrument Sans"
    fontSize: 11px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.5px
  code-md:
    fontFamily: "Source Code Pro"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 22px
    letterSpacing: 0px
  code-sm:
    fontFamily: "Source Code Pro"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0px
```

## Layout & Spacing

El sitio sigue una grilla fluida centrada con ancho máximo de `1200px` en escritorio y columna única en móvil, con barra de navegación superior fija (`64px` de alto) y menú hamburguesa en pantallas pequeñas. El ritmo espacial usa múltiplos de `8px` (`4px` para micro-ajustes internos).

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 64px
  page-margin: 24px
```

## Elevation & Depth

La jerarquía visual se resuelve mediante **capas tonales** y **bordes sutiles de bajo contraste** (`outline-variant` al 100% o baja opacidad), sin sombras pesadas ni desenfoques decorativos. Los bloques de código descienden al nivel más oscuro (`surface-container-lowest`) para simular una terminal empotrada, mientras que las tarjetas y pestañas activas ascienden hacia `surface-container` y `surface-container-high`.

## Shapes

Las tarjetas, bloques de código y contenedores de laboratorio utilizan esquinas redondeadas consistentes que suavizan la estética de terminal sin perder rigor técnico.

```yaml
rounded:
  sm: 6px
  DEFAULT: 10px
  md: 12px
  lg: 16px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Las transiciones son rápidas y mecánicas: cambios de estado en botones, pestañas, acordeones y botones de copiar responden en `120ms`–`200ms` usando solo `transform`, `opacity` y color, respetando `prefers-reduced-motion`.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 200ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Tono:** Didáctico, directo y técnico, adaptado a estudiantes de tercero medio TP en español. Explica el "por qué" práctico de cada permiso antes del comando.
- **Mayúsculas:** Tipo oración en títulos y botones ("Comenzar", "Copiar comando", "Comprobar respuesta").
- **Terminología:** Consistencia en español técnico ("propietario", "grupo", "otros", "lectura", "escritura", "ejecución", "lista de control de acceso (ACL)").
- **Comandos:** Siempre en fuente monoespaciada con botón de copiado rápido y confirmación visual ("Copiado").

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Accordion** → `@components/accordion.html` — `accordion-single`, `accordion-group`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Table** → `@components/table.html` — `table-standard`, `table-interactive`, `table-selectable`
- **Tabs** → `@components/tabs.html` — `tabs-horizontal`, `tabs-with-icon`
