# Fantasticas — Taller de HTML y CSS

Un taller de una hora para que chicas creen su primera página web: una página de links personal al estilo Linktree, con foto de perfil, bio y links a sus redes y sitios favoritos.

---

## Que van a construir

Una página web propia con:

- Foto de perfil con anillo degradado
- Nombre con efecto de color degradado
- Bio con emojis
- Tarjetas de links con efecto hover animado
- Fondo oscuro con burbujas decorativas en violeta y rosa

---

## Archivos del proyecto

```
fantasticas/
├── mi-links.html    ← estructura de la página (el esqueleto)
├── mi-links.css     ← los colores, tipografía y animaciones (la ropa)
└── img/
    └── foto.png     ← reemplazar con su propia foto
```

---

## Como usar este repo en el taller

### Paso 1 — Descargar el código

Descargar o clonar este repositorio en la computadora.

### Paso 2 — Abrir en el editor

Abrir la carpeta en VS Code (u otro editor de texto).

### Paso 3 — Personalizar `mi-links.html`

Buscar los comentarios con emojis dentro del HTML, son las partes a editar:

| Comentario | Que editar |
|---|---|
| `📸 FOTO DE PERFIL` | Reemplazar `img/foto.png` con su foto |
| `✏️ TU NOMBRE` | Cambiar `Tu Nombre Aquí` |
| `💬 TU BIO` | Cambiar las tres frases y emojis |
| `🔗 TUS LINKS` | Cambiar los `href=""` con sus URLs reales |

### Paso 4 — Personalizar los colores en `mi-links.css`

Al principio del archivo hay dos variables para cambiar:

```css
:root {
  --color-a: #a78bfa;   /* violeta — cambiar por otro color */
  --color-b: #f472b6;   /* rosa    — cambiar por otro color */
}
```

Solo con cambiar esos dos valores toda la página cambia de paleta.

### Paso 5 — Ver el resultado

Abrir `mi-links.html` directo en el navegador (doble clic) o usar la extensión **Live Server** en VS Code.

---

## Conceptos que se aprenden

- Estructura básica de un documento HTML (`<!DOCTYPE>`, `<head>`, `<body>`)
- Etiquetas semánticas: `<main>`, `<h1>`, `<p>`, `<a>`, `<img>`, `<div>`
- Atributos HTML: `href`, `src`, `alt`, `target`, `class`
- Variables CSS con `--nombre`
- Colores con `linear-gradient`
- Flexbox para alinear elementos
- Pseudo-elementos `::before` para efectos decorativos
- Transiciones y `hover` para animaciones simples

---

## Requisitos para el taller

- Computadora con navegador (Chrome, Firefox o Edge)
- Editor de texto — se recomienda [VS Code](https://code.visualstudio.com/) con la extensión **Live Server**
- No se necesita instalar nada mas, no se necesita internet para ver la página localmente

---

Hecho con 💜 para el taller Fantasticas.
