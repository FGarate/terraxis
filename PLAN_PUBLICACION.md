# Plan de publicación — sitio de Terraxis SpA

> Creado 04-12-2026 por Claude Code. **Publicado el 04-12-2026** con el «sí» de Francisco: repo público
> `github.com/FGarate/terraxis`, sitio en **https://fgarate.github.io/terraxis/** (Pages desde `gh-pages`).
> Primera ejecución: Quarto exige que `gh-pages` exista antes; se creó vacía y se volvió a correr la Action.
> Pendiente: poner la URL en la página de LinkedIn e invitar a Pamela (paso 6). Dominio propio: sin decidir.

## Receta (copiada del blog)

| | Blog_Francisco_Garate | Terraxis_web |
|---|---|---|
| Generador | Quarto (website) | Quarto (website), una sola página |
| Publicación | GitHub Actions → rama `gh-pages` en cada push a `master` | Igual (`.github/workflows/publish.yml`, sin instalar R: no hay código R) |
| Dominio | `fgarate.github.io/Blog_Francisco_Garate/`, sin dominio propio | Propuesta: `fgarate.github.io/terraxis/` |

## Decisiones para Francisco

1. **Nombre del repo en GitHub → define la URL.** Recomendado: `FGarate/terraxis` (público) →
   `https://fgarate.github.io/terraxis/`. El `site-url` de `_quarto.yml` ya está escrito así; si se elige otro
   nombre, se cambia esa línea. Alternativa: `FGarate/Terraxis_web` → `fgarate.github.io/Terraxis_web/`.
2. **Dominio propio (opcional, después).** `terraxis.cl` habría que verificarlo en NIC Chile y pagarlo; con él se
   agrega un archivo `CNAME` y un registro DNS. No hace falta para LinkedIn: basta la URL de GitHub.
3. **Contacto.** Hoy el botón lleva a la página de LinkedIn de Terraxis. No se puso ningún correo ni teléfono:
   si se quiere uno (p. ej. un correo de Terraxis), Francisco lo indica y se agrega.

## Pasos (en orden)

1. Francisco revisa el sitio en local (`_site\index.html`, o `quarto preview` en la carpeta). Cambios de texto, aquí.
2. **«sí»** → crear el repo público en GitHub (lo crea Francisco en github.com/new, sin README, o Claude con
   su sesión del navegador). No hay `gh` en este PC.
3. **«sí»** → `git remote add origin https://github.com/FGarate/terraxis.git` y `git push -u origin master`.
   Ese push **publica**: el workflow crea la rama `gh-pages`.
4. En GitHub: Settings → Pages → Source «Deploy from a branch», rama `gh-pages`, carpeta `/ (root)` (como el blog).
   Y Settings → Actions → General → «Read and write permissions» si el workflow falla al empujar.
5. Comprobar que `https://fgarate.github.io/terraxis/` responde y que la vista previa de LinkedIn muestra la portada.
6. En LinkedIn (página `terraxis-spa`): Editar página → Sitio web → la URL; desmarcar «Mi empresa no tiene sitio web».
   Luego invitar a Pamela a seguir la página y, cuando la siga, hacerla superadministradora.

## Regla vigente

El push a GitHub es una publicación (igual que en el blog): cada cambio posterior en `master` también publica.
Para trabajar sin publicar, usar otra rama. La pausa de GitLab no afecta a este repo (va a GitHub), pero el push
sigue pidiendo «sí».
