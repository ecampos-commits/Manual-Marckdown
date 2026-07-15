# 📘 Manual de Referencia Rápida — Markdown
### Para Obsidian, Notion y aplicaciones compatibles

---

## Índice

1. [Texto básico](#1-texto-básico)
2. [Encabezados](#2-encabezados)
3. [Listas](#3-listas)
4. [Enlaces](#4-enlaces)
5. [Imágenes](#5-imágenes)
6. [Citas](#6-citas)
7. [Código](#7-código)
8. [Tablas](#8-tablas)
9. [Líneas y separadores](#9-líneas-y-separadores)
10. [Notas al pie](#10-notas-al-pie)
11. [Extensiones específicas de Obsidian](#11-extensiones-específicas-de-obsidian)
12. [Extensiones específicas de Notion](#12-extensiones-específicas-de-notion)
13. [Tabla resumen ultrarrápida](#13-tabla-resumen-ultrarrápida)
14. [Buenas prácticas](#14-buenas-prácticas)

---

## 1. Texto básico

| Efecto | Sintaxis | Resultado |
|---|---|---|
| Negrita | `**texto**` o `__texto__` | **texto** |
| Cursiva | `*texto*` o `_texto_` | *texto* |
| Negrita + cursiva | `***texto***` | ***texto*** |
| Tachado | `~~texto~~` | ~~texto~~ |
| Resaltado | `==texto==` | ==texto== (Obsidian sí, Notion no nativo) |
| Subíndice | `texto~sub~` | texto ₛᵤᵦ (según app) |
| Superíndice | `texto^sup^` | texto ˢᵘᵖ (según app) |
| Salto de línea | dos espacios al final de la línea, o línea vacía | — |

---

## 2. Encabezados

```markdown
# Encabezado 1
## Encabezado 2
### Encabezado 3
#### Encabezado 4
##### Encabezado 5
###### Encabezado 6
```

> 💡 Usa siempre un solo `#` como título principal de la nota y desciende jerárquicamente (no saltes de `#` a `###`).

---

## 3. Listas

**Lista con viñetas**
```markdown
- Elemento 1
- Elemento 2
  - Subelemento (2 espacios de indentación)
    - Sub-subelemento
```

**Lista numerada**
```markdown
1. Primer paso
2. Segundo paso
3. Tercer paso
```

**Lista de tareas (checkboxes)**
```markdown
- [ ] Pendiente
- [x] Completado
```

> 💡 En Obsidian, `[ ]` y `[x]` son interactivos (clic para marcar). En Notion se usa el bloque nativo "To-do list" pero el markdown se convierte igual al pegarlo.

---

## 4. Enlaces

| Tipo | Sintaxis |
|---|---|
| Enlace externo | `[texto visible](https://ejemplo.com)` |
| Enlace con título emergente | `[texto](https://ejemplo.com "título al pasar el mouse")` |
| URL directa (automática) | `<https://ejemplo.com>` |
| Enlace de referencia | `[texto][1]` ... al final: `[1]: https://ejemplo.com` |
| Enlace interno (wikilink, Obsidian) | `[[Nombre de la nota]]` |
| Enlace interno con alias | `[[Nombre de la nota\|texto a mostrar]]` |

---

## 5. Imágenes

```markdown
![Texto alternativo](ruta-o-url-de-la-imagen.png)
```

Con tamaño (solo Obsidian):
```markdown
![Texto alternativo|300](ruta-de-imagen.png)
```

Imagen incrustada estilo Obsidian:
```markdown
![[imagen.png]]
![[imagen.png|300]]
```

---

## 6. Citas

```markdown
> Esto es una cita.
> Puede tener varias líneas.
>
> > Y citas anidadas.
```

> Esto es una cita.
> > Cita anidada.

---

## 7. Código

**Código en línea:**
```markdown
Usa la función `console.log()` para depurar.
```

**Bloque de código (con resaltado de sintaxis):**
```markdown
​```javascript
function saludar() {
  console.log("Hola mundo");
}
​```
```

> 💡 Cambia `javascript` por `python`, `bash`, `html`, `css`, `sql`, `json`, etc., según el lenguaje.

---

## 8. Tablas

```markdown
| Columna 1 | Columna 2 | Columna 3 |
|-----------|:---------:|----------:|
| Izquierda | Centrado  | Derecha   |
| dato A    | dato B    | dato C    |
```

Resultado:

| Columna 1 | Columna 2 | Columna 3 |
|-----------|:---------:|----------:|
| Izquierda | Centrado  | Derecha   |
| dato A    | dato B    | dato C    |

> 💡 `:---` = alinear izquierda · `:---:` = centrado · `---:` = alinear derecha

---

## 9. Líneas y separadores

```markdown
---
***
___
```
Cualquiera de las tres crea una línea horizontal divisoria.

---

## 10. Notas al pie

```markdown
Este es un texto con una nota al pie.[^1]

[^1]: Aquí va la explicación de la nota al pie.
```

---

## 11. Extensiones específicas de Obsidian

| Función | Sintaxis |
|---|---|
| Enlace interno (wikilink) | `[[Nota]]` |
| Enlace a un encabezado dentro de una nota | `[[Nota#Encabezado]]` |
| Enlace a un bloque específico | `[[Nota#^id-del-bloque]]` |
| Etiqueta (tag) | `#etiqueta` o `#etiqueta/subetiqueta` |
| Incrustar nota completa | `![[Nota]]` |
| Resaltado | `==texto resaltado==` |
| Callout / cuadro de aviso | ver abajo |
| Frontmatter (metadatos YAML) | ver abajo |

**Callouts (cuadros de aviso):**
```markdown
> [!note] Título opcional
> Contenido de la nota.

> [!warning] Cuidado
> Contenido de advertencia.

> [!tip]
> Un consejo útil.
```
Tipos comunes: `note`, `tip`, `warning`, `danger`, `success`, `question`, `quote`, `example`, `bug`.

**Frontmatter (metadatos al inicio del archivo):**
```markdown
---
title: Nombre de la nota
tags: [proyecto, dinadeco, importante]
fecha: 2026-07-15
---
```

---

## 12. Extensiones específicas de Notion

Notion no usa archivos `.md` como fuente principal (usa bloques), pero **al pegar texto en markdown, lo convierte automáticamente** a bloques nativos. Algunos atajos útiles al escribir directamente en Notion (equivalentes a markdown):

| Escribes | Notion lo convierte en |
|---|---|
| `# ` + espacio | Encabezado 1 |
| `## ` + espacio | Encabezado 2 |
| `- ` + espacio | Lista con viñetas |
| `1. ` + espacio | Lista numerada |
| `[] ` + espacio | Checkbox / to-do |
| `> ` + espacio | Cita |
| `---` | Línea divisoria |
| ` ``` ` + espacio | Bloque de código |
| `**texto**` | Negrita |
| `*texto*` | Cursiva |
| `/toggle` | Bloque desplegable (no existe en markdown estándar) |

> ⚠️ Notion **no soporta** wikilinks `[[ ]]`, callouts tipo Obsidian, ni el resaltado `==texto==` en markdown puro; usa sus propios bloques para eso (menciones `@`, toggles, callouts nativos).

---

## 13. Tabla resumen ultrarrápida

```markdown
# Título               **negrita**       *cursiva*
- viñeta                1. numerada       - [ ] tarea
[texto](url)            ![alt](img)       [[wikilink]]
> cita                  `código`          ```bloque```
| tabla | ejemplo |      ---  (línea)      ==resaltado==
#etiqueta                [^nota al pie]
```

---

## 14. Buenas prácticas

- **Un solo H1 por nota**, y desciende jerárquicamente sin saltos.
- Deja **una línea en blanco** antes y después de listas, tablas y bloques de código para evitar errores de renderizado.
- Usa **nombres de etiquetas consistentes** (`#proyecto/dinadeco` en vez de mezclar `#Dinadeco` y `#dinadeco-proyecto`).
- En Obsidian, aprovecha el **frontmatter YAML** para metadatos estructurados (fecha, autor, estado, etiquetas) — esto habilita búsquedas y plugins como Dataview.
- Evita mezclar `*` y `_` para el mismo tipo de énfasis dentro de una misma nota; elige un estilo y sé consistente.
- Para tablas grandes, considera herramientas externas (editor de tablas Markdown) antes de pegarlas, ya que a mano son propensas a errores de alineación.

---

*Manual generado para consulta rápida — guárdalo como nota base en tu bóveda de Obsidian o página de Notion para referencia constante.*
