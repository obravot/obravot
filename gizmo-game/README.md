# Gizmo — segunda vida

Juego web interactivo inspirado en la publicación de Pocket compartida en la conversación.

## Cómo jugar
- Toca la esfera turquesa para dividirla en dos.
- Sigue tocando las nuevas bolitas: cada generación es más pequeña.
- Las bolitas se organizan progresivamente hasta formar un corazón.
- Pulsa **Reiniciar** para empezar de nuevo.

## Publicar con GitHub Pages
El juego está en `gizmo-game/index.html`. Para publicarlo sin modificar la portada del perfil:

1. Abre **Settings → Pages** en este repositorio.
2. En **Build and deployment**, selecciona **Deploy from a branch**.
3. Selecciona la rama `main` y la carpeta `/ (root)` solo si mueves el contenido de `gizmo-game` a la raíz; para mantenerlo aislado, configura GitHub Actions con un workflow que publique esa carpeta como artefacto de Pages.
4. La URL final esperada para la carpeta del proyecto, si el sitio Pages de este repositorio está habilitado, será `https://obravot.github.io/obravot/gizmo-game/`.

El conector de GitHub disponible permite subir los archivos, pero no activar Pages ni cambiar sus ajustes desde aquí.
