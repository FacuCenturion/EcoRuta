# Entrega final

Material de la entrega del 1/12/2026.

## Qué hay acá

| Archivo | Qué es |
| --- | --- |
| `ecoruta-arquitectura.png` | Diagrama de arquitectura del MVP, para pegar en el documento. Marca qué está construido, qué cubre el emulador y qué no existe todavía. |
| `arquitectura.html` | La fuente del diagrama. Si cambia la arquitectura, se edita acá y se vuelve a generar. |
| `capturas/` | Capturas de la aplicación real corriendo contra el backend, para la sección de prototipos y para la presentación. |

## Capturas

Son de la aplicación funcionando con el backend y la base real, no del diseño.
El Figma del equipo quedó vacío, así que estas capturas lo reemplazan: muestran
algo construido, que es más fuerte que un wireframe.

| Archivo | Qué muestra |
| --- | --- |
| `01-panel-general.png` | Resumen del día, mapa, incidentes para revisar y llenado por hora |
| `02-mapa-en-vivo.png` | Contenedores por nivel y lista de prioritarios con su motivo |
| `03-rutas-y-camiones.png` | Recorrido dibujado por las calles, paradas en orden, parada "de paso" y comparación contra la línea recta |
| `04-estado-de-sensores.png` | Sensores por estado y curva de las últimas 24 h |
| `05-incidentes.png` | Alertas con confirmar y descartar |
| `06-reportes-vecinales.png` | Reportes recibidos y el formulario que simula a Boti |
| `07-indicadores.png` | Comparación contra la ruta fija: km, CO₂, desbordes y eficiencia |
| `08-chofer-login.png` | Ingreso a la app del chofer |
| `09-chofer-llegada-a-la-parada.png` | Llegada a una parada, con datos del contenedor y las dos acciones |
| `10-chofer-no-se-pudo.png` | Motivos de "no se pudo recolectar", con foto y nota dictada |

Para regenerarlas hay que levantar backend, panel y app del chofer, y recorrer las
pantallas con un navegador controlado (se usó `puppeteer-core` apuntando al Chrome
del sistema; no quedó como dependencia del proyecto).

Para regenerar el diagrama hace falta Chrome:

```bash
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
  --headless=new --disable-gpu --hide-scrollbars \
  --force-device-scale-factor=2 --window-size=1360,990 \
  --screenshot=docs/entrega-final/ecoruta-arquitectura.png \
  "file://$PWD/docs/entrega-final/arquitectura.html"
```

## Publicar la demo

La configuración está puesta, falta crear las cuentas y conectar el repositorio.

| Pieza | Archivo | Variables |
| --- | --- | --- |
| Panel | `vercel.json` (raíz) | `VITE_API_URL` |
| App del chofer | `chofer/vercel.json` (raíz del proyecto: `chofer`) | `VITE_API_URL` |
| Backend | `backend/Dockerfile` | `DB_URL`, `DB_USER`, `DB_PASSWORD`, `JWT_SECRETO`, `CORS_ORIGENES`, `EMULADOR_ACTIVO=true` |

Dos cosas a tener en cuenta:

- **El emulador avanza el reloj solo**, 5 minutos simulados cada 4 segundos reales, así
  que el backend no puede dormirse. Varios planes gratuitos suspenden el servicio por
  inactividad: el reloj queda guardado en la base y retoma, pero la simulación se
  congela mientras nadie entra.
- **OSRM apunta por defecto al servidor público de demostración**, que acepta
  aproximadamente un pedido por segundo y no garantiza disponibilidad. El trazado de
  cada ruta se guarda en la base, así que no se vuelve a pedir. Si OSRM no responde,
  las rutas se dibujan como líneas rectas.

El `Dockerfile` no se pudo probar con Docker en la máquina donde se escribió. Sí se
verificó que `./mvnw package` genera el jar y que el jar arranca solo y responde en
`/actuator/health`.

## Desbordes: qué se corrigió y qué queda por decidir

La ruta dinámica daba **22 desbordes** contra 0 de la ruta fija, lo que contradecía la
promesa de mitigar los desbordes. La causa era un error de diseño: el horizonte de
pronóstico era de 3 horas, más corto que el tiempo que tarda el sistema en detectar,
despachar y recorrer la ruta. El despacho forzado se disparaba a 3 puntos del desborde,
menos de una hora de llenado, así que el sistema registraba el desborde en vez de evitarlo.

Se extendió el horizonte a 5 horas (`HORAS_DE_PROYECCION` en `comun/Parametros.java`).
Medido sobre las mismas 8 semanas de historial:

| Horizonte | Desbordes | Km | Ahorro contra la ruta fija |
| --- | --- | --- | --- |
| 3 h (antes) | 22 | 5156 | 36,6 % |
| 4 h | 8 | 5396 | 33,6 % |
| **5 h (ahora)** | **6** | **5604** | **31,0 %** |
| 6 h | 6 | 5882 | 27,6 % |

A partir de 5 horas los desbordes no bajan más y solo se suman kilómetros.

### Lo que queda abierto

La ruta fija de referencia sigue dando 0 desbordes, porque vacía los 180 contenedores tres
veces por día: 135 visitas diarias por sector, de las cuales el 96,6 % son a contenedores
con menos de la mitad de la carga. Contra un servicio así no se puede ganar en desbordes.

Hacerla realista, limitándola a la misma flota (14 paradas por ronda), tiene un costo que
conviene conocer antes de intentarlo: recorrería 4722 km en 56 días contra los 5604 de la
ruta dinámica. Es decir, **EcoRuta pasaría a recorrer un 20 % más** y el indicador de km y
CO₂ evitados se daría vuelta.

Con una flota fija los dos objetivos del proyecto se contradicen: evitar desbordes exige ir
más seguido y reducir kilómetros exige ir menos. La forma más sólida de presentarlo es
mostrar las dos comparaciones en lugar de elegir una:

> Contra un servicio que vacía todos los contenedores tres veces por día, EcoRuta consigue
> el mismo resultado con un 31 % menos de kilómetros y baja las visitas inútiles del 96,6 %
> al 11,2 %. Contra una ruta fija operada con la misma flota, EcoRuta evita los desbordes
> que esa ruta produce, a cambio de más kilómetros.

## Antes de dar acceso a los docentes

`main` ya tiene todo el trabajo integrado. Falta invitar a los dos docentes al
repositorio o pasarlo a público. `develop` quedó en el 4/10 y muy atrás: conviene
borrarla para que no confunda.
