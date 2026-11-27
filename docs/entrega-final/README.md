# Entrega final

Material de la entrega del 1/12/2026.

## Qué hay acá

| Archivo | Qué es |
| --- | --- |
| `ecoruta-arquitectura.png` | Diagrama de arquitectura del MVP, para pegar en el documento del equipo. Marca qué está construido, qué cubre el emulador y qué no existe todavía. |
| `arquitectura.html` | La fuente del diagrama. Si cambia la arquitectura, se edita acá y se vuelve a generar. |

Para regenerar el PNG hace falta Chrome:

```bash
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
  --headless=new --disable-gpu --hide-scrollbars \
  --force-device-scale-factor=2 --window-size=1360,990 \
  --screenshot=docs/entrega-final/ecoruta-arquitectura.png \
  "file://$PWD/docs/entrega-final/arquitectura.html"
```

## Redacción

Las secciones del documento que dependen del código (estado del MVP, narrativa de
solución, arquitectura, User Story Mapping, roadmap, criterio de priorización,
alcance y carpeta MVP) están en un Google Doc aparte, con el texto listo para pegar
y un anexo de correcciones puntuales sobre el documento del equipo.

## Antes de dar acceso a los docentes

`main` quedó en el 19/10 y no tiene la app del chofer, los avisos en vivo, las rutas
por las calles, el pronóstico de desborde, el despacho manual ni el botón Demo. El
estado real del proyecto está en `feature/app-chofer`. Hay que integrarla a `main`
antes de compartir el repositorio.
