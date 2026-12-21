# Diseñador de tarjetas NFC

Responde siempre en español. Lee este archivo antes de tocar código y actualízalo al terminar cada cambio importante.

## Qué es
App web de un solo archivo (`index.html`) para crear:
- stickers de tarjetas NFC CR80 (85.6 × 54 mm);
- etiquetas térmicas;
- stickers para soportes NFC de acrílico en L (7.6 × 12.75 cm);
- un brochure PDF para enviar a clientes (usos de los soportes NFC y link de reseñas de Google);
- un panel del negocio (pestaña Negocio): ventas, compras, costos, stock y recuperación del equipo.

**El producto NO es impresión directa en PVC:** es un sticker de vinil de buena calidad con laminado ("cubridor") que se pega encima de la tarjeta, el chip o el acrílico. Las maquetas y vistas previas lo muestran así (ver "Acabado del sticker").

Planes de la propuesta comercial (soles): 1 stand 49 · 2 stands 94 · 3 stands 135 · 4 stands 176 + 2 tarjetas con soporte pequeño de regalo · combo stand + 2 tarjetas 78 · tarjeta adicional 18. Por volumen (stand personalizado, escala suave v3 de dic 2026, pedida por el usuario para que el ahorro del partner se note): 10+ 42 · 20+ 39 · 50+ 36 · 100+ 33 (antes 2/3/4 stands eran 88/120/148 y 10+ 36…).
- **Tarjetas: un link o todos, sola o junto a un stand.** 1 link (una red social, WhatsApp Business o web): negocios 25 sola / 18 junto a cualquier stand del pedido; partners 20 / 16. Todos los links (su tarjeta digital, toma más tiempo programarla): 25 junto a un stand para los dos (mínimo pedido por el usuario); sola, 30 negocios y 25 partners (estos dos los propuso Claude). Las de regalo llevan 1 link. Cartas virtuales: estándar 150 · personalizada 250.
- **Genéricos** (soporte con diseño de fábrica de reseñas de Google, solo se programa el chip; cuestan ≈ S/ 8): 32 c/u y por cantidad 5+ 29 · 10+ 27 · 20+ 24 · 50+ 22.
- **Partners** (agencias de marketing que trabajan en exclusiva con el usuario; v2, dic 2026, para que nunca choquen con el precio público por volumen): stand personalizado 1–2 40 · 3–9 35 · 10–19 33 · 20–49 31 · 50+ 29 (el usuario pidió niveles 1–4, 5–9, 10–19, 20+ y 50+, y luego aceptó bajar a 35 desde 3 para no chocar con los planes de 3 y 4 stands); tarjetas como arriba; genérico 1–4 28 · 5–9 25 · 10–19 23 · 20–49 20 · 50+ 18 (el usuario pidió empezar en 28 con el público en 32; mínimo 18) y 1 tarjeta de regalo (1 link) cada 3 stands. El usuario pidió subir un poco el público por volumen y bajar el de partners; las escalas las propuso Claude.

**Página web del servicio:** `servicio-nfc-pagina-web.md` tiene los textos para ofrecer el servicio en la web del usuario (parte A, para el cliente final: qué es, usos, productos, diseños, precios, pedido, guía del link de Google, preguntas frecuentes) y las indicaciones para armarla (parte B: estructura, botón de WhatsApp con mensaje, imágenes desde la app, SEO y JSON-LD, lista de control). Lo no decidido va como **[POR DEFINIR]**: marca, envío y plazos, formas de pago, garantía, horario y precio de la tarjeta digital. Si cambian precios, productos o funciones de la app, actualizar también ese archivo. No lleva costos, márgenes ni proveedores (el repo es público).

Enlaces:
- En línea: https://leonardow33.github.io/TARJETAS-NFC/ (tras cada push: Ctrl+F5)
- Repo: https://github.com/Leonardow33/TARJETAS-NFC, rama `main`
- Registro de cambios (Claude Docs): https://claude.ai/artifact/LXordyaZsW6rFcCFVkYFLQ
- **Tarjeta digital del usuario** (para grabar en el chip NFC o en un QR): https://leonardow33.github.io/TARJETAS-NFC/perfil/
  - `perfil/index.html` (página aparte, oscura con dorado, sin librerías) y `perfil/doriant-cardenas.vcf` (botón "Guardar contacto").
  - WhatsApp y llamada al +51 910236424, LinkedIn `linkedin.com/in/doriant-cardenas-fernandez-72b071240`, Instagram `@cf.leonardo`. El usuario no pidió poner su correo.
- **Tarjeta digital de cliente: Camel Logística** (hecha a mano por urgencia, copia del estilo de `perfil/` en naranja y arena): https://leonardow33.github.io/TARJETAS-NFC/camel/
  - `camel/index.html`, `logo.png` (recortado, fondo blanqueado), `icono.png` (hexágono, favicon) y `juan-gabriel-salazar.vcf` (con el hexágono como foto).
  - Juan Gabriel Salazar, +51 982244523 (WhatsApp y llamada), sitio https://camel.com.pe/. Sin redes ni cargo (no los dio).
- **Cartas virtuales de muestra** (para mandar por WhatsApp o grabar en un NFC de muestra; spec en `cartas-virtuales-demo.md`):
  - `cartas-demo/` = portada oscura con dorado (como `perfil/`) que presenta las dos: estándar S/ 150 y personalizada S/ 250, con "Quiero mi carta" a su WhatsApp. https://leonardow33.github.io/TARJETAS-NFC/cartas-demo/
  - `cartas-demo/estandar/`: lista blanca y negra (nombre … precio), HTML fijo con `<!-- EDITAR -->`.
  - `cartas-demo/personalizada/`: plantilla reutilizable; todo sale del objeto `CARTA` (nombre, lema, WhatsApp, horario, dirección, mapa, categorías y platos con `tags` "top"/"hot" y `foto` emoji o archivo .jpg/.png/.webp). Portada azul marino con olas, abierto/cerrado según el horario, chips de categoría que siguen el scroll, buscador, filtros (más pedidos, picantes), tarjetas con aparición suave, horario y ubicación, WhatsApp flotante y volver arriba.
  - Mismos 17 platos y precios ficticios (Cevichería Demo) en las dos. Sin librerías ni archivos externos; rutas relativas. El pie dice "carta de muestra" y lleva a su WhatsApp (quitarlo en la carta de un cliente real).
  - Para un cliente real: copiar `personalizada/` a otra carpeta (p. ej. `cartas/<cliente>/`) y editar `CARTA`.
- **Carta virtual de cliente: Wencos Fast Food** (20 dic 2026, a partir de la carta impresa y el logo que mandó el usuario): https://leonardow33.github.io/TARJETAS-NFC/cartas/wencos/
  - `cartas/wencos/index.html` + `logo.jpg` (520 px) e `icono.png` (favicon). Basada en `personalizada/`, pero oscura con los colores de su carta (amarillo #ffc40c, naranja #f26522, turquesa #13b3ad, rojo #e52420): portada con franjas de esos colores y el logo en un círculo, títulos de sección en "brochazo" (máscara SVG en `.brush::before`) y letra condensada (Impact o la condensada del sistema, sin fuentes externas).
  - Los 59 productos y precios de la carta impresa en `CARTA.categorias` (super combos primero, con su propio diseño `combos: true`; luego broaster, alitas, hamburguesas, salchipapas, sandwich, platos a la carta, porciones y bebidas). Se corrigieron erratas del impreso: "Honey mustard", "Gaseosa 1 ½ L" y la descripción repetida del sandwich a la plancha.
  - **Pedido armado:** "+ Agregar" y cantidad en cada producto, barra amarilla con el total, hoja "Mi pedido" (delivery, recojo o comer en el local; dirección obligatoria para delivery; nombre y notas) y "Enviar pedido por WhatsApp" con el detalle y el total. Se guarda en localStorage (`wencos-pedido`, `wencos-datos`). Filtros "De la casa" (hamburguesa y salchipapa Wencos), "Picantes" (búfalo y BBQ picante) y "Hasta S/ 10".
  - WhatsApp de Wencos: 51913643673 (`CARTA.whatsapp`; antes iba al del usuario por error). Su link corto de WhatsApp Business (`api.whatsapp.com/message/JWEVVHIOO7KLB1`) está en `CARTA.walink`: no deja escribir el mensaje ni revela el número (devuelve 400 a curl), así que solo se usa si `whatsapp` queda vacío; en ese modo (`COPY`) el pedido se copia al portapapeles (`copyText`) y la hoja explica cómo pegarlo (`#copied`).
  - Datos del local (de su ficha de Google): todos los días 17:00–02:00 (`CARTA.horario`; "Abierto ahora" sigue valiendo de madrugada con el horario del día anterior; se muestra en 12 h con `h12`) y `nota_horario` (feriados). Dirección "Av. Angélica Gamarra, Los Olivos, Lima" (sacada de las coordenadas del link de Maps con OpenStreetMap; el número de la calle no se sabe) y `mapa` = su link de Maps. `resenas` = https://g.page/r/Ca4aUryQke4uEBM/review: botón "Califícanos" en la portada y tarjeta blanca "¿Te gustó? Califícanos" con la G de Google antes del horario. Sin Instagram ni teléfono fijo (no tienen o no los dio): esos botones no salen.

## Git
- Usa solo el repo de esta carpeta. NUNCA el repo externo de `C:/Users/elirg` (es todo el home).
- Push por https a `origin main`. No hay `gh` CLI.
- Commits en español, con `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`.
- El usuario espera push tras cada cambio terminado y probado.
- No subir `guia-costos-nfc.md` (costos y márgenes del negocio): el repo es público. El usuario la guarda aparte (privado) y la copia a la carpeta del proyecto en cada equipo.
- **Equipo nuevo:** clonar el repo y abrir la carpeta con Claude Code. Los datos del negocio (ventas, compras, clientes, adjuntos, links) y los diseños guardados viven en el navegador, no en el repo: se recuperan con Negocio → Restaurar del respaldo JSON (nunca subir ese respaldo al repo). Tras restaurar, las compras y links precargados no se duplican (`biz.seeds`).

## Código (`index.html`, ~9700 líneas)
- JS ES5 dentro de una IIFE (`var`, `function`, sin flechas). CSS con tokens y modo oscuro.
- Librerías por cdnjs: jsPDF 2.5.1 (`window.jspdf.jsPDF`) y qrcode-generator 1.4.4. jsQR 1.4.0 (no está en cdnjs) se carga de jsdelivr solo al subir un QR de pago (`loadJsQR`).
- Pestañas: `#view-design` (Foto), `#view-tpl` (Plantillas), `#view-sup` (Soportes), `#view-print` (Hoja A4), `#view-biz` (Negocio) y `#view-links` (Links). `showView(v)` las cambia.
- **Calidad de impresión** (`.q-dpi`: `#q-dpi1` en Hoja A4 y `#q-dpi2` en Soportes → Imprimir, localStorage `nfc-dpi`): `PRINT_DPI` 300 o 600 y `EXPORT_PPMM = PRINT_DPI / 25.4`. Afecta A4, PDF y PNG a tamaño real; la térmica usa sus 203 DPI y no cambia.
- **Acabado del sticker** (solo en pantalla; no cambia A4, PDF, PNG ni térmica), junto a `texTri`:
  - `stickerOutline(w,h,r,circle)` da el contorno en mm; `supOutline()` el del soporte; `stickerPath`, `stickerEdge` (canto y sombra, antes del diseño) y `stickerGloss` (brillo del laminado y bisel, después).
  - `tplMock(img, t)`: vista previa y miniaturas de Plantillas con el sticker sobre la tarjeta o el chip de PVC blanco (con su grosor); las etiquetas térmicas van sin laminado. Casilla `#t-mock`.
    - En tarjeta y chip el sticker se muestra al menos 0.9 mm más chico por lado que el PVC (`vi`, solo en pantalla) y lleva una línea fina en el filo, para que se note el corte del sticker blanco sobre el PVC blanco.
  - Soportes: vista previa y miniaturas de modelos con canto y brillo. Casilla `#s-fx` ("Relieve y laminado").
- Utilidades de color, junto al código de Soportes: `hex2rgb`, `rgb2hex`, `lum`, `sat`, `mix`, `contrastOn`, `vivid` e `inkFor`. Para medir imagen o canvas: `iw` e `ih`.
- **Texturas de fondo** (compartidas por Plantillas y Soportes), antes de `drawTemplate`:
  - `TEX` = { honey (madera miel, la de referencia del usuario, veta a lo largo del lado corto), wood (madera natural, la original), oak, walnut, marble, marbleBlack, linen, kraft, concrete, slate, y las de locales (pedidas con el menú de la chicharronería "César I"): planks (madera blanca), awning (toldo de tienda: madera blanca con toldo rojo y blanco arriba, `texAwning`, bajito para no tapar el título de los modelos), terracotta (cerámica rojiza), brick (ladrillo, junta oscura para que se lea el texto blanco), subway (azulejo blanco) y gingham (mantel a cuadros rojo), y las multicolor: splash (salpicaduras sobre blanco), splashDark (sobre negro), brush (6 franjas, una por color de su `pal`, de arriba hacia abajo y repartidas para cubrir el sticker girado; por defecto amarillo, naranja y turquesa dos veces; rayones negros cortos en los bordes, como una carta de comida rápida) y watercolor (acuarela) } con `bg` (color promedio para contrastes y temas), `ink` (tinta que resalta), `dark` y los parámetros de su `kind` (wood, marble, paper, linen, concrete, slate, planks, tiles, brick, gingham, splash, brush, watercolor; tiles y brick usan `texCell` por pieza y `texRR`; las multicolor usan `texBlob`, `texSplat`, `texBrush` y `texEdgePt`, que manda las manchas grandes a los costados para que el texto centrado se lea; ni blanco sobre negro ni negro sobre blanco en las salpicaduras). Orden de los botones: `TEX_ORDER`.
  - `texPaint(g, T, w, h, S)` dibuja en mm con semilla fija (`texRand`), así sale igual a cualquier resolución; helpers `texCloud` y `texDots`. `texCanvas` la guarda en caché (8 entradas, por id + medida + S) y `drawTexture(c, id, x, y, w, h, S)` la pega. `drawWood` = `drawTexture("wood")`; `WOOD_BG`/`WOOD_INK` siguen como alias.
  - No hay carpetas de texturas: todas se dibujan por código (nítidas a cualquier DPI). Para una nueva, agregar su `kind` en `texPaint` o reutilizar uno con otros colores, y sumarla a `TEX_ORDER`.
  - **Ajustes de la textura (solo Soportes, pestaña Fondo, `#s-texadj`):** `sup.texAdj` = { b (brillo −60…60), sat (0…200), hue (−180…180°), seed ("Otra variación"), pal (colores) } o null; se guarda en `supPack` y vuelve a null al elegir otro material o textura.
    - Si `A.pal` tiene menos colores que la textura, se repiten en orden (un diseño de brochazos guardado con 3 colores se ve igual que antes).
    - `texEff(id, A)` aplica semilla y colores (`texColorKey`: la `pal` de las multicolor, `awn` del toldo, `base` del mantel; `texColors` los da en hex); `texAdjPixels` aplica tono, saturación (matriz como los filtros CSS, `texMatrix`) y brillo a los píxeles. La caché (`texCanvas`) incluye `texAdjKey(A)`; `drawTexture(..., A)`.
    - `texEffBg(id, A)` es el color promedio ajustado: `applyMaterial` lo usa como `d.bg` e `inkFor` voltea la tinta (blanca ↔ oscura) si ya no contrasta. `supTexAdj(patch, final)` cambia el ajuste (siempre un objeto nuevo, por las copias de la hoja A4) y, si la tinta cambia, llama `supSetMaterial` para recolorear textos e íconos. `supTemplateDesign` pasa el ajuste a las miniaturas de los modelos.
    - Plantillas no usa los ajustes (por ahora).
  - `texPicker(el, cur)` arma los botones `.tex` con su muestra (`texThumb`) y marca el elegido.
- Maquetas 3D (soporte y tarjeta) comparten `drawTable3D`, `drawCaption3D`, `shadeCol` y `sticker3D(c, outl, sw, sh, F3, scr, tS, tex, k, bp, cut)` (sombra, canto blanco, malla `texTri`, brillo y bisel). Los videos usan `startVideo(p, nombre, makeFrame)` + `recordVideo` con los controles `p-3dv*` (p = "s" o "t").
  - **Rendimiento (el video se trababa):** las sombras usan `softPolys(c, r, [{pts, fill}])` (difumina solo el recuadro y a menor resolución si el radio es grande; el canvas auxiliar se crea a la medida exacta en cada llamada, si no quedan restos de la sombra anterior como un rectángulo) en vez de `c.filter = blur` sobre todo el canvas; la mesa se pinta una vez por medida y tipo (`table3DCache`, `paintTable3D`); `texTri` copia solo el recuadro de la textura de cada triángulo; el brillo del laminado se pinta solo en el recuadro del sticker; las texturas del video son de 1000 px (soporte) y 1100 px (tarjeta).
  - `recordVideo` dibuja a 30 cuadros por segundo (no a la frecuencia de la pantalla) y usa `captureStream(0)` + `track.requestFrame()` para mandar cada cuadro dibujado (si no existe, `captureStream(30)`). En Edge sin GPU: 6 s de video pasaron de 6 cuadros grabados a 146; el giro 3D de 139 a ~40 ms por cuadro.
- **Video 3D + tarjeta digital** (Soportes y Plantillas, select `#s-3dvpage` / `#t-3dvpage`, clase `.dc-vpage`): al final del video un celular se acerca al soporte o la tarjeta, onda NFC, aviso "NFC · Tarjeta digital" en la pantalla bloqueada y se abre la página del negocio elegido (con su dirección debajo). **El usuario lo revisó (20 dic 2026) y le gusta cómo se ve, también tras el arreglo del lag:** no cambiar el estilo sin que lo pida.
  - `dcVidOpts()` llena la lista con los negocios que tienen tarjeta digital (desde `renderBiz` y al cargar) y elige sola la que coincide con el link del diseño (`sup.link` o `chipLink(tpl)`, `linkKey`).
  - `dcPageCanvas(c, cb)` dibuja la página real de `dcHTML` como imagen: CSS con `body` → `.pg`, sin animaciones, alto medido en un shadow DOM (mínimo 844 px), SVG con `foreignObject` a 2× → canvas (780 px de ancho). Probado en Edge: no "ensucia" el canvas (Safari sí lo haría; el video solo graba en Chrome/Edge).
  - `startVideoPage(p, nombre, makeFrame)` reemplaza a `startVideo` en los dos botones; `pageVideoFrame(base, pg, cli, p)` envuelve el fotograma del 3D. **La duración elegida es el total** (5–30 s): la escena del celular dura `pageVideoSecs(T)` = 60 % (entre 4.2 y 7 s, escalada sobre una escena de 7 s) y el giro 3D usa el resto (más segundos = giro más lento). `vidSplitNote` (`#s-3dvpnote` / `#t-3dvpnote`) muestra el reparto.
  - Texto: "Acerca tu celular / al soporte NFC" y luego siempre "Se abre la tarjeta digital" (lo pidió el usuario; ya no "mi tarjeta"); arriba en vertical, a la izquierda en cuadrado y horizontal (con degradado oscuro). Ayudantes `drawPhone` (sombra del celular en caché, `phoneShadow`, sin `shadowBlur`), `rrPath`, `vEase`. En `pageVideoFrame` el 3D quieto se dibuja una vez (`frozen`) y desde u ≥ 3.1 todo menos la pantalla queda en una capa (`layer`, `drawFinal`): la escena del celular cuesta ~10–25 ms por cuadro.

### Foto
- `state`: size `card`|`l70x40`, orientation, img, zoom, cx, cy, bg, text, bright, contrast, auto, dither.
- `draw(c,S,bleed,d,mono)` y `renderCard(ppmm,bleed,d,mono)`.
- En `l70x40`, `photoToMono` aplica la mejora automática (niveles 1–99 %, gamma 1.45, enfoque) y el tramado: atkinson, fs, bayer o none.
- Exportación con `photoLabelCanvas(d)`. Una foto vertical se gira para que los 70 mm vayan a lo ancho.
- Cola de etiquetas 70 × 40 (`labelQueue`, `updateLabelQueue`, botones `p-qadd`, `p-qpdf`, `p-qclear`):
  - guarda una copia del estado y su cantidad (toma "Copias") y genera un solo PDF con todas;
  - vive en memoria y se pierde al recargar.

### Plantillas (tarjeta y etiquetas)
- `tpl` usa `TPL_SIZES` (card / l70x40 / l50x25 / chip25 / chip30) y tiene frente y reverso. El tamaño se elige en la lista desplegable `#tplsize` (select con grupos Tarjeta, Etiqueta térmica y Chip NFC).
- `drawTemplate` incluye los helpers `stack`, `qr`, `logo` y `nfc`.
- En etiquetas (`FILL`) el contenido crece hasta 1.6×, y el nombre manda: las demás líneas quedan en ≤ 72 % de su tamaño.
- En modo mono (`BOLDEN`) el texto lleva un trazo extra de 0.12 mm.
- **Chips NFC** (`chip25` redonda Ø 25 con `circle`, `chip30` de 30 × 20.8; ambos con `chip: true`):
  - Redonda: recorta en círculo y dibuja el diseño en el cuadrado inscrito (72 % del diámetro), con un margen más chico (`chipP`).
  - Al elegir un chip: la cara pasa a "grande" y el sello (reverso) a "qrsolo" (redonda) o "qrpal" (rectangular), si no tenían ya un diseño apto.
  - **Cara y sello:** `tplChipItem` trae `cv`/`cvBack` y `at(ppmm, lado)`. `tkItems` los pone seguidos (`pairStart`) y `tkTickets` no los separa entre etiquetas.
  - Con `at`, cada sticker se dibuja a la resolución exacta de la impresora y se copia en píxeles enteros, para que el QR salga nítido.
  - Sellos: "qrsolo" (solo QR) y "qrpal" (QR + `short2`, p. ej. "IA · DATOS"; en rectangular las palabras van a la derecha).
    - El QR del sello ocupa el alto menos 0.1 mm: su borde blanco hace de margen.
    - Con 1 mm de franja, el rectangular sale con cuadros de 4 puntos a 203 DPI. Ojo: con más margen el QR cae a 3 puntos.
  - **Franja visible** (`tpl.chipInset`, `#t-chipinset`, por defecto 1 mm por lado): `tplDims` achica el sticker, no el chip.
    - Ø25 → sticker Ø23; 30 × 20.8 → 28 × 18.8. Así se ve un borde del chip y el corte no tiene que ser perfecto.
  - El QR usa `chipLink(t)` = `t.chiplink` (por defecto la tarjeta digital `perfil/`) o, si está vacío, `t.link`. `qr(x,y,size,link)` acepta un link propio.
  - Botones de etiqueta 70 × 40 / 70 × 50 (`.tkpre`, se recuerdan en localStorage `nfc-ticket`). Ø25: 1 chip (cara + sello) por etiqueta; 30 × 20.8 en 70 × 50: 2 chips.
  - Se imprime con el ticket compartido de Soportes (`tplChipItem`, `updateTplTicket`, `tplTicketPDF`, `#t-tk`). `tkQueue` y la medida de la etiqueta se comparten (t-tkw ↔ s-tkw).
  - Si la lista tiene diseños, el PDF imprime la lista; si está vacía, el diseño actual × copias.
- **"Texto grande (chips)"** (id `grande`): usa el campo `short` (`#t-short`, por defecto "IA").
  - `shortLines` corta donde haya "/"; si no, palabra por palabra.
  - Pensado para que la térmica de 203 DPI no empaste letras chicas.
- Hay 11 diseños en `TEMPLATES`. "Tarjeta completa en térmica" va centrada y girada en una etiqueta de 60 × 90.
- "Agregar a hoja A4" (`#t-card`, `t-add`, `tplA4Snap`) se ve en todos los tamaños. Los chips se agregan con la medida de su sticker (Ø 23 / 28 × 18.8, cara y sello, corte redondo en la Ø25); las etiquetas 70 × 40 y 50 × 25 pasan a tarjeta 85.6 × 54. "PDF tamaño real" usa la misma medida.
- **Maqueta 3D de tarjeta y chips** (`#t-3dbtn`, `#t-3d`, `renderCard3D(o)`; oculta en etiquetas térmicas, `card3DOK`):
  - PVC blanco con grosor (canto sombreado por segmento) y el sticker laminado en cada cara con diseño (`sticker3D(..., cut = true)`); una cara sin diseño queda en PVC liso.
  - Para que se noten las líneas del sticker, como en Soportes: el sticker va al menos 0.9 mm más chico por lado que el PVC (`vi`), con el mismo grosor exagerado que en Soportes (`tS` = 1.1 % del lado menor). Además, `cut` agrega una línea de contacto oscura en la base y un filo fino arriba.
  - Posición `#t-3dpose`: "stand" (parada e inclinada 8° en un bloque de acrílico transparente con ranura; el bloque se achica para chips) o "flat" (acostada; el reverso se voltea). Frente/Reverso usa `tpl.side` (en stand suma 180° de giro).
  - Giro `#t-3dyaw` de −180 a 180 (arrastrar da la vuelta completa). Encuadre fijo calculado con todos los giros, para que no cambie de tamaño. Mesa `#t-3dtable`, PNG `#t-3ddl`.
  - Texturas en caché `t3dTex` (se borra en `renderTpl`, que además refresca la maqueta). `o` acepta { cv, yaw, pose, side, table, tex {front, back}, zoom, caption }.
  - Video (`t-3dv*`): en el soporte, vuelta completa con easing (frente, reverso, frente) si hay reverso; si no, o sobre la mesa, vaivén suave.
- **Logo** (`tpl.logo` { img, cache }, no se guarda al recargar; `tpl.logoMode` sí, en `TPL_SAVE`): seg `#tpllogomode` con "color" (colores originales, dibuja la imagen tal cual con su transparencia), "logo" (un color con `logoMask`, más "Invertir logo") y "photo" (tramado).
  - En la térmica (`t.thermal`), "color" cae a `logoMask`. `#t-logonote` lo explica; "Invertir" se oculta en modo color.
  - Solo las plantillas Bloque, Banda y "Logo / imagen" usan el logo.
- **Mostrar en la tarjeta** (`#t-show`, casillas `data-show`; `tpl.hide` = { name, role, company, phone, email, link, rule }, en `TPL_SAVE`; siempre un objeto nuevo al cambiar, por las copias de la hoja A4): oculta lo preestablecido sin borrar el dato. `drawTemplate` empieza con `t = tplVisible(t)` (deja vacíos los textos ocultos, `_noLinkText` hace que `handle()` no ponga el link escrito y `_noRule` quita las líneas de `stack`). El link oculto sigue en el QR y el chip. La casilla del QR (`#t-qr`) está en la misma lista.
- **Tamaño de letras y logo** (grupo `#t-free`): `tpl.tscale` (`#t-tscale`, 60–170 %) multiplica el tamaño de cada línea en `stack` (`TS`; si no entra a lo ancho, igual se achica) y el alto de la línea del diseño "Logo / imagen" (`a.ts`); `tpl.lscale` (`#t-lscale`, 40–160 %) agranda o achica el logo (`LS` en `logo()`).
- **Íconos y textos libres** (`tpl.extras` = { front: [], back: [] }, por cara; se guardan en `TPL_SAVE` y se copian al agregar a la hoja A4 o editar desde ella):
  - Elemento: { type "icon" | "text", key (de `XICON`), fx, fy (centro en fracción de la tarjeta), fs (tamaño en fracción del alto), label/text, bold, color: "brand" (círculo con el color de la marca y el ícono blanco), "ink" (tinta de la tarjeta) o un hex }.
  - `XICON` (+ `XICON_ORDER`): wa, fb, ig, tt, li, yt, x, tel, mail, web, loc y nfc, en trazos de 24 × 24 con `Path2D` (`xPath` en caché). `drawXIcon(c, key, cx, cy, s, col, S, INK, PAPER, thermal)`; en la térmica todo va en tinta (el círculo en INK y el ícono en PAPER).
  - `drawTemplate` los dibuja al final, encima del diseño (`t.xside` lo pone `sideTpl`), y deja sus cajas en `t._boxes`.
  - Editor: botones `#t-xadd` (con su miniatura), panel `#t-xpanel` (texto, tamaño, color, negrita, Centrar, Duplicar y Borrar), `tplX()`, `tplSel` (se reinicia al cambiar de cara), `syncXPanel`, `xSet`.
  - En la vista previa se toca y se arrastra (pointer events, se pega al centro), la rueda cambia el tamaño, las flechas mueven y Supr borra. `tplPv` guarda el mapa px ↔ mm (`tplMock.last` cuando está el acabado laminado) y las cajas; el marco azul punteado es solo de pantalla.
- **Material** (`tpl.material`, `#tplmat`): white, black o el id de una textura de `TEX` ("Con textura" abre `#tpltex`; por defecto honey). Reemplaza a "Invertir".
  - `tpl.invert` queda en sync para compatibilidad.
  - `tplTexOK(t)`: texturas en tarjeta y chips, no en las etiquetas 70 × 40 / 50 × 25 ni cuando se dibuja para la térmica (ahí cae a blanco).
  - `tplMonoPV(t)`: la vista previa, las miniaturas y la maqueta 3D de los chips van en B/N como la térmica, salvo un chip con textura, que va a color (se imprime en A4).
- Datos por defecto: Doriant Cardenas / Analista de Inteligencia Comercial / Ingeniero A / +51 910236424 / doriantleodor@gmail.com / linkedin.com/in/doriantcardenas.
  - `loadTpl` cambia los antiguos de ejemplo (Ana Torres…) guardados en localStorage.

### Soportes (`#view-sup`, ids `s-*`)
Editor libre para el sticker que se pega en el soporte de acrílico.
- **Diseño de pantalla:**
  - Pantalla ancha (≥ 760 px, todas las pestañas): la columna `.controls` (340 px) es sticky con scroll propio, así la vista previa no se pierde.
  - Ordenador (≥ 1200 px): `.wrap` llega a 1500 px y `.controls` (salvo `.s-controls`) va en 2 columnas CSS (`column-count`, 700 px, sin scroll propio). Soportes usa 420 px y una vista previa más alta (hasta 780 px).
  - Soportes: menú de pestañas `#s-tabs` (Modelos, Elemento, Medida, Fondo, Imprimir) y solo se ve el `.group[data-tab]` con clase `on`. `showSupTab(t)`.
  - Al tocar un elemento se abre la pestaña Elemento (en `syncSupEl`), y un punto verde indica que hay uno seleccionado.
  - Celular: la vista previa queda fija arriba (`.stage.stick`, `syncSupStick`, `--stage-h`), salvo con la maqueta 3D abierta.
- `sup`: w, h (mm), preset, bg, rounded, els, material, texture, baseBg, logoPal, tplId, shape y link.
  - preset: `127.5x76` = 12.75 × 7.6 cm, `85.6x54`, `25x25c`, `30x20.8` o `custom`, en la lista desplegable `#s-preset` (select). Los campos van en cm.
- Elementos en `sup.els`: x, y (centro en mm), rot (×90°), w o size (mm) y color.
  - Tipos: img, text, qr, ring (aro), bar, stars y nfc (ícono).
  - ring, bar y text pueden llevar `colors` (multicolor, por segmento o letra). `palette` guarda los colores para "Volver a multicolor". `thick` es el grosor.
  - `base` es el color sin tema, `orig` el original del modelo y `slot: "logo"` marca el espacio del logo.
- `drawSupport(c,S,bleed,d?)`: `d` permite dibujar otro diseño, para las miniaturas. También `renderSupport(ppmm,bleed)`.
- Vista previa `renderSup()`: se arrastra con snap al centro, la rueda cambia el tamaño, las flechas mueven y Supr borra.
  - La línea punteada azul es la zona segura de 3 mm.
- **Modelos** (`SUP_TEMPLATES`): resenas, resenas2, instagram, wifi, menu, pago, califica y califica-g.
  - califica / califica-g: fondo negro como "Paga aquí", con estrellas blancas en vez de "A nombre de". califica-g lleva "Google" con `lock: true` (colores de Google que el tema no cambia).
  - Usan `fy` (y opcional `fx`) en fracción y medidas para `ref` (por defecto 76 × 127.5 vertical). `supTemplateEls` los escala.
  - Al aplicar un modelo, el soporte pasa a vertical (u horizontal si el `ref` es horizontal) y se conserva el logo actual.
  - Usa siempre `supModels()` / `supModel(id)`, no `SUP_TEMPLATES` directo.
- **Editar modelos** (`s-msave`, `s-mnew`, `s-mreset`, `syncModelBar`):
  - `supCustom` en localStorage `nfc-sup-modelos`; `supToModel(id,name)` convierte el diseño actual (el logo pasa a "TU LOGO").
  - Uno con el id de un predeterminado lo reemplaza (`edited`, ✎ en la miniatura) y se puede restaurar; los nuevos se pueden borrar.
  - Imágenes de modelos guardados: `cachedImg(src)`.
  - `supTemplateDesign(t,W,H)` arma el modelo con material, logo y tema. Lo usan las miniaturas (`buildSupTplGrid`) y la aplicación del modelo.
- **Editor de imagen** (modal `#ie`, `openImgEditor(img, ed0, cb, title)`): se abre al subir el logo ("Cambiar logo"), al subir **una** imagen con "Imagen" o "Reemplazar", y con "Editar logo" (`s-logoedit`) o "Editar imagen" (`s-imgedit`, pestaña Elemento).
  - `ed` = { cut, sens (10–100, 50 normal), crop {x,y,w,h} en fracción, mode "orig" | "one" | "map", one, map [{from,to}] }.
  - Vista previa a 900 px (`ieBase` → `IE.base`, `ieView` → `IE.view`); al aplicar, `edRender` a `IMG_MAX` = 2400 px, `recolor` y `edCrop`.
  - Recorte arrastrando esquinas, bordes o el centro (`ieHit`, `IE_CURSOR`); un toque suelto no recorta. "Ajustar al contenido" = `autoCrop` (`alphaBox` + 2 %).
  - Fondo (si `logoAnalyze` detecta uno liso): logo de un tono (sin `pal`) → `cutMono` (transparencia por distancia al fondo: se van los huecos de las letras y los bordes quedan suaves); con colores → `cutFlood` (relleno desde el borde; si el fondo no es blanco, también los huecos cerrados; con fondo blanco se dejan porque suelen ser textos blancos dentro de una figura) y separa el contorno para que no quede halo del fondo viejo. Así no hay dos negros distintos.
  - Colores: "Un color" pinta todo lo visible y conserva la transparencia; "Cambiar" (`imgColors` saca hasta 6 colores) mueve cada píxel con un promedio ponderado por distancia (los bordes suaves se conservan).
  - Fondo de la vista previa (`ieBgv`): el del soporte, cuadros, blanco o negro. Si el logo de un tono se va a teñir (`logoFor`), la vista previa ya lo muestra teñido (`IE.tinted`).
  - En memoria se guardan `orig` y `ed` (logo: `supLogo.orig`/`.ed`; imagen: `e.orig`/`e.ed`, fuera de `SUP_EL_KEYS`) para volver a editar desde la original. Tras recargar se edita la versión guardada.
  - `storeURL` guarda en localStorage una copia de hasta 1600 px; la de memoria (hasta 2400 px) es la que se imprime.
- **Logo:** `supLogoProcess(img, done, ed0)` abre el editor y, al aplicar, arma `supLogo` (img, src0, pal, ink, tintable = colores originales y sin fondo, orig, ed), aplica el tema y llama `done`. `supPlace(img, src, idx, extra)` lo pone en los elementos `idx` (o lo agrega).
  - `logoAnalyze` (acepta img o canvas) detecta el color del borde si es un fondo liso y saca hasta 4 colores saturados.
  - `logoFor(d)` tiñe con `logoTint` un logo sin color que no contrasta con el fondo de ese diseño.
- **Tema del logo** (`supApplyTheme(pal)`; con `null` restaura):
  - Fondo sin material: si el modelo era oscuro, pasa a un tono muy oscuro del color principal (80 %); si era blanco, sigue blanco; si era de color, pasa al principal oscurecido al 45 %.
  - Con material, el fondo no cambia.
  - Multicolor (aro, barra): toma la paleta del logo avivada (`vivid`).
  - Estrellas de color: doradas (`GOLD`); blancas o negras siguen la tinta. El QR y los elementos `lock` no cambian.
  - Textos e íconos neutros siguen la tinta, según su rol ink o soft.
  - Logo sin colores: estilo monocromo con acento dorado.
- **Material del soporte** (`#s-mat`): free, white, black o "Textura" (abre `#s-tex`; `sup.material` = id de `TEX`). En la pestaña Fondo, `#s-bgtex` aplica la textura igual. Los dos llaman `supSetMaterial(m)`; `supTexUI` marca los botones.
  - `applyMaterial(d, mat)` fija el fondo; `MATS` incluye cada textura con `texture: id`, e `inkFor` usa su `ink`.
  - El selector `#s-mat` se llama "Fondo del sticker" en pantalla: cambia solo el sticker, no el acrílico de la maqueta.
  - Recalcula desde `e.orig` los textos e íconos neutros a `inkFor` y marca `base.role`.
  - Elegir un color de fondo a mano vuelve a "free".
- **Maqueta 3D** (`render3D`, `#s-3d`):
  - Soporte en L de acrílico con inclinación de 10° y pie detrás de 5 cm. Bordes y pie del color del acrílico elegido en `#s-3dacr` (blanco o negro), no del fondo del sticker.
  - "Soporte de acrílico" (`#s-3dacr`, localStorage `nfc-3dacr`): blanco (por defecto) o negro, **independiente del fondo del sticker** (el usuario quiere combinar, p. ej., sticker de madera sobre acrílico negro); vale para la maqueta, el PNG y el video (`o.mat` del brochure manda). Ya no existe "según el material" ni el acrílico color madera. El negro lleva un reflejo fino en las aristas para no perderse en la mesa oscura; el sticker conserva su canto blanco, sombra y brillo.
  - El frente es un sticker laminado pegado sobre el acrílico: 1.5 mm más chico por lado (se ve el marco del acrílico), con grosor de ~0.8 mm (exagerado para que se note), canto blanco, sombra, bisel y una franja de brillo que se mueve con el giro (en el video recorre el sticker).
  - El diseño va en perspectiva real, con una malla de triángulos afines (`texTri`) recortada al contorno del sticker.
  - Se gira con el deslizador o arrastrando (yaw de ±60°). Mesa oscura, clara o de madera, y descarga en PNG.
  - "Mostrar medidas" (`#s-3dmeas`, activo por defecto): cotas de alto, ancho y base (pie) en cm; salen también en el PNG.
  - `render3D(o)` acepta `{ cv, yaw, tex, zoom, side, caption }` para dibujar en otro canvas; textos y líneas escalan con `U`.
  - **Video para redes** (`s-3dvid`, `s-3dvfmt`, `s-3dvdur`, `s-3dvtxt`): `videoFrame` gira de −52° a −4° con un acercamiento leve, en un canvas de 1080×1920, 1080×1080 o 1920×1080. Se graba con `captureStream` + `MediaRecorder` (MP4 en Chrome y Edge; si no, WEBM), sin audio: la música se agrega en CapCut, InShot, etc.
  - Para probar la grabación real, el tiempo virtual no sirve: lanza Edge con `--remote-debugging-port` y lee el resultado con `cdp.js` (Node con WebSocket).
- **QR de pago (Yape, Plin…), opcional** (Modelos → "QR de pago", `#s-payfile`, `#s-payadd`, `#s-paylogo`, `#s-paydel`, `#s-paynote`; `syncPayUI` se llama desde `syncModelBar`):
  - `supPay` = { text, logo { img, src } | null } (fuera de `sup`, como `supLogo`; se guarda en `supPack` como `pay`). `readQR(img, cb)` usa `BarcodeDetector` si existe o jsQR a varias escalas; el QR se redibuja nítido con qrcode-generator. Probado con un QR real de Yape: el redibujado se lee idéntico.
  - Elementos: QR con `slot: "pay"` (el link del cliente y el brochure no lo tocan; sin QR subido dibuja `payPlaceholder`, un recuadro punteado, y `supReady` avisa antes de imprimir) y logo con `slot: "paylogo"` (texto "Yape" en el modelo o imagen; `fillSlots(d, slot, img, src)`, `payLogoPlace`). Al subir: si el diseño no tiene QR de pago, `payAdd` lo agrega; luego ofrece recortar el logo de la misma captura con el editor de imagen.
  - Modelos: "Paga aquí" (`pago`) usa ahora el QR de pago y "Doble: NFC + pago" (`nfc-pago`): el chip abre el link del cliente y el QR es para pagar. `supToModel` vacía el QR de pago (es de cada cliente) y su logo vuelve a texto "Yape".
  - El contenido del QR de pago es de solo lectura en la pestaña Elemento.
- **Link del cliente** (`#s-link`, `sup.link`, se guarda): se pone en todos los QR del diseño y de los modelos que se apliquen. Debajo, dos `details.howto`: cómo sacar el link de reseñas de Google ("Pedir reseñas", `g.page/r/…/review`) y cómo el cliente crea su Perfil de Empresa (google.com/business, verificación). Alternativa: `search.google.com/local/writereview?placeid=…`.
- **Brochure para clientes** (`#s-brochure`, `brochurePDF()`): PDF A4 de 3 páginas hecho con jsPDF (texto vectorial, helvetica, solo Latin-1).
  - P1: portada oscura con maqueta 3D de "califica-g" (`render3D` acepta `w`, `h`, `mat`, `meas`, `table`), qué es NFC y 4 beneficios. P2: 6 modelos predeterminados (sin el logo actual) con su uso, y tarjetas/stickers NFC. P3: link de Google paso a paso, crear el perfil, flujo del pedido y contacto con QR vectorial a `chipLink`.
  - Nombre, teléfono y QR de contacto salen de `myInfo()` (Negocio → Catálogo: `nombre`, `wa`, `web`), **nunca de Plantillas**: ahí suele estar la tarjeta de un cliente (pasó con "Fiorella Calderon Camacho" en el pie de las tarjetas digitales). Cargo fijo "Soportes y tarjetas NFC".
- **Chips NFC pequeños:**
  - Presets `25x25c` (redonda Ø 25 mm; `sup.shape = "circle"`, check `#s-circle`) y `30x20.8` (rectangular).
  - `supSetSize(w,h,scale)` escala también los elementos al cambiar de medida, no al girar.
  - Modelos chip-toca, chip-logo, chip-texto, chip-texto-rect y chip-rect con `fit` (medida, forma y preset que toman). Al elegir un modelo normal desde un chip, se vuelve a 76 × 127.5.
  - Zona segura: min(3 mm, 7 % del lado). El A4 dibuja el corte redondo con `doc.circle`.
- **Ticket térmico** (`#s-tk`, en la pestaña Imprimir): varios stickers por etiqueta (70 × 40 por defecto).
  - `tkQueue` vive en memoria; si está vacía, se usa el diseño actual × `s-tkqty`.
  - `tkFit` prueba normal y girado con margen de 1.5 mm. `tkTickets(ppmm)` pone un solo tamaño por etiqueta, aplica `toMono` (B/N y tramado opcional) y dibuja la línea de corte. El PDF se arma con `labelPDF`.
  - Ø25 → 2 por 70 × 40; 30 × 20.8 → 3 girados.
- **"Agregar a hoja A4"** (`s-addA4`, pestaña Imprimir): manda una copia del soporte (× Copias) a la hoja A4 compartida (`kind: "sup"`, sin botón de editar en la lista).
- **Guardado:** localStorage `nfc-soporte`, con imágenes y logo en dataURL; si no caben, sin ellas.
- **Exportar:**
  - `A4Fit()` calcula cuántos entran por A4, normal o girado (margen 6 mm, separación elegible). 12.75 × 7.6 da 4 por hoja.
  - PDF A4 con líneas de corte, PDF a tamaño real y PNG a 300 o 600 DPI (calidad de impresión). Sangrado opcional de 2 mm.
  - El diseño cubre toda la cara. Con sangrado, la línea de corte sigue en el tamaño exacto.

### Hoja A4 y PDF
- La cola `queue` acepta cualquier medida: `item.render(ppmm, bleed)`, `item.mm` {w,h} (si falta, `cardMM(item.d)`), `item.shape` ("circle") y `item.rounded`. Helpers `itemMM`, `itemKey`, `mmLabel`.
- `sheetGroups(o)` agrupa por medida y `sheetLayout(o, mm)` da la mejor distribución de cada una (tarjeta: 11 por A4 con distribución mixta).
- `paginate(o)` → `[{slots, items}]`: las hojas llenas usan esa distribución; lo que sobra de cada medida se acomoda en franjas y comparte hoja con las demás.
- `needsRotate` nunca gira cuadrados ni redondos. "Completar hoja" completa la última hoja de cada medida.
- `labelPDF(pages, w, h, copies, name)`: una página por etiqueta, y los canvas repetidos se guardan una sola vez.

### Negocio (`#view-biz`, ids `b-*`, localStorage `nfc-negocio`)
Basado en `guia-costos-nfc.md` (guía local del usuario, sin subir al repo porque es público y tiene costos).
- `biz` = { cfg, mats, plans, clientes, ventas, invs, seeds, plansV, matsV } (las tres últimas son marcas de migraciones que se aplican una sola vez). `bizDefaults()` trae los valores de la guía y el equipo inicial: impresora + lectora/grabadora NFC (S/ 350) y selladora USB (S/ 7.78).
  - cfg: hora, minStand, minTarjeta, stkStand (4), stkTarjeta (11), impresion, impuesto (%), tiempo (bool), umbral.
  - Catálogo con los precios del restock del 23 nov 2026 (`matsV: 2`; `loadBiz` los aplica una vez y luego respeta lo que edite el usuario): stand 5 × S/ 47.47 → 9.49, chip NFC 6 × S/ 7.49 → 1.25 y soporte pequeño 60 × S/ 14.79 → 0.25.
    - Con esto, un stand cuesta ≈ S/ 12.43 en materiales y una tarjeta ≈ S/ 1.71. El plan con menos margen es "4 stands + 2 tarjetas" (≈ 57 %, contando el tiempo).
  - Materiales del restock que no entran en las recetas: "Tarjeta NFC RFID tipo llave" (`tarjllave`, S/ 0.67) y "Stand acrílico negro mate" (`standneg`, S/ 4.76). Solo suman al stock; la receta del stand usa el precio del blanco (`stand`).
- **Cotizador por volumen** (`#b-quote`, arriba de Registrar venta; `renderQuote` se llama en `renderBiz`):
  - Producto `#b-qprod` (`QPROD`: stand blanco, stand negro con `swap: "standneg"`, tarjeta con soporte), cantidad `#b-qqty`, precio normal `#b-qbase` (`cfg.qbase[producto]`; si no hay, el plan de 1 stand o de 1 tarjeta) y margen mínimo `#b-qmin` (`cfg.qmin`, 35 %).
  - `qCost` = receta (`qRecipe`) × catálogo + tiempo si `cfg.tiempo`. `qFloor` = costo ÷ (1 − margen mínimo) es "lo más bajo que puedes dejarlo".
  - Escala `cfg.qtiers` [{min, desc}] (por defecto `BIZ_QTIERS`: 1 → 0 %, 2 → 4, 3 → 8, 4 → 10, 10 → 14, 20 → 20, 50 → 27, 100 → 33), editable en la tabla `#b-qtbl` (+ Escalón, ×, "Escala por defecto"). `qPrice` redondea a soles enteros, así 2, 3 y 4 stands dan 94, 135 y 176 como los planes. `qtV: 3` en `loadBiz` fuerza una vez esta escala y los precios de los planes p2–p4. Los escalones bajo el mínimo salen en rojo con ⚠.
  - Lista `#b-qneed`: lo que falta comprar para el pedido según `bizStock()` (comprado − usado, compartido con la tabla de stock), en packs y soles.
  - "Copiar cotización para WhatsApp" (`#b-qcopy`): texto con cantidad, precio c/u, descuento, total e "Incluye".
- `bizRecipe("stand"|"tarjeta")`: materiales por producto (la hoja A4 en fracción). `bizProdCost`, `bizTimeCost`, `bizCalc(v)` → mat, time, cost, util, utilMat, margin. Usa siempre el catálogo actual: si cambia un precio, cambian todos los márgenes.
- Venta: fecha, cliente, clienteId, plan (nombre), cant, total, stands, tarjetas (totales), notas, `adj` (metadatos de archivos) y `links` (lista de URL). El plan llena stands, tarjetas y precio (editables). "Otro (manual)".
- **Historial de negocios** (`#b-hist`, `renderClients`): `biz.clientes` = { id, nombre, tel, contacto, dir, link, notas, creado }.
  - Se arma solo con las ventas: `bizCliEnsure` busca por nombre normalizado (`cliKey`: sin tildes, mayúsculas ni espacios de más) y `bizLinkClients` (en `loadBiz`) une las ventas antiguas o restauradas.
  - El campo Cliente tiene `datalist` (`#b-clist`) y `#b-vcliinfo` avisa si el negocio ya existe. "Nuevo negocio" usa `prompt()`.
  - Cada negocio (`details.bcli`, `cliOpen` recuerda los abiertos) muestra datos editables, compras con su 📎, "Registrar venta a este negocio", "Usar su link en Soportes" (pone `#s-link`) y WhatsApp (`waLink`, +51 si son 9 dígitos). Solo se borra si no tiene ventas. Al renombrarlo cambia `v.cliente` de sus ventas.
  - `keepFocus(fn)` vuelve a dibujar sin perder el campo activo.
- **Links por venta** (`v.links`): en el formulario, filas `#b-vlinks` (2 al inicio, "+ Otro link" hasta 8, "Traer el link de Soportes" usa `sup.link`); en la ventana `#bv`, lista con Copiar y Quitar y campo `#bv-linkin` (Enter agrega).
  - `linkNorm` (agrega https://), `linkList` (sin repetidos), `linkKind` (Reseñas Google, link corto, Instagram, WhatsApp, Facebook, TikTok, LinkedIn, Tarjeta digital o el dominio).
  - `cliTakeLink`: si el negocio no tiene link de reseñas, toma el de la venta. El buscador del historial también busca en los links. El botón de la tabla muestra "📎 n · 🔗 m". CSV ventas con columna links.
- **Archivos por venta** (IndexedDB `nfc-adjuntos`, store `files` { id, venta, name, type, size, fecha, blob, design? }): `adjPut/adjGet/adjAll/adjDel/adjClear`, `adjAdd(v, recs)`.
  - Al registrar la venta: dos espacios de archivo (`#b-vfile1`, `#b-vfile2`) y `#b-vdesign` (diseño actual de Soportes, Plantillas o los dos). Ventana `#bv` (`bvOpen`, botón 📎 en ventas y en el historial): notas, miniaturas, Ver, Descargar, Borrar y subir más.
  - `adjDesign(area, v)`: PNG a `EXPORT_PPMM` + JSON editable (`supPack(true)` o las claves `TPL_SAVE`). "Editar en Soportes/Plantillas" (`adjOpenDesign`) escribe `nfc-soporte`/`nfc-plantilla`, deja `sessionStorage nfc-goto` y recarga.
  - Borrar una venta borra sus archivos. El respaldo JSON lleva `adjuntos` en base64 (`data`); al restaurar se reemplaza el IndexedDB.
- Panel (`renderBiz`): filtro por mes (`b-month`), KPI (vendido, invertido, ganancia, caja neta), barra de recuperación del equipo (utilidad solo materiales ÷ inversión en equipo, todo el historial), ventas, por plan, por mes, compras y stock (comprado − usado; aviso si queda menos que el umbral).
- Editores en `details.bizcfg` (`buildBizEditors`, `bizEditorNums`): parámetros, catálogo y planes.
- Compras (`b-iadd`): tipo `stock` (material del catálogo), `equipo` o `gasto` (envío, publicidad, pasajes: suma en Invertido y caja neta, no en stock ni en la recuperación del equipo; sin piezas).
  - "+ Otro material (nuevo)…" (`__new`, `#b-inew`) lo agrega al catálogo con pack = piezas y precio = costo; si el nombre ya existe (`cliKey`), usa ese.
  - En la tabla de compras, piezas y costo se editan en la misma fila (`data-ie`).
  - **Compras precargadas** (`BIZ_SEED`, `BIZ_SEED_MATS`, `bizSeed(o)` en `loadBiz`): se agregan una sola vez con id fijo y quedan en `biz.seeds`, así que si se borran no vuelven. Si un material no está en el catálogo, se agrega. Primer lote: restock de Temu del 23 nov 2026 (tarjetas llave 24, stand blanco 10, stand negro 5, chips 18, soportes pequeños 60; S/ 172.02, con el precio de Temu tomado como precio por pack × cantidad).
  - Catálogo: "Agregar material" (`#b-madd`, `prompt()`) y × solo en los materiales propios (los de `BIZ_BASE_MATS` usan las recetas y no se quitan). Los materiales nuevos no entran en el costo de los productos.
- CSV (`bizCSV`, con BOM, separador coma) de ventas (con nombres de archivos), inversiones, catálogo, planes y negocios; respaldo y restauración en JSON.
- **Catálogo de precios en PDF** (`#b-cat`, debajo del cotizador; `catalogPDF(kind, photo)`, A4 con jsPDF, solo Latin-1: 2 páginas el de negocios y 3 el de partners):
  - `"cli"` (botón `#b-catcli`, para negocios): P1 portada + "Con tu marca" (stand y tarjeta con su precio, de `qBaseDefault`) + tabla de `biz.plans` con "Ahorras" frente a stand × 49 + tarjeta × 18 + "Incluye". P2 genéricos (escala `gen` y foto de producto `genShot`: el stand negro de fábrica de 12 × 14 cm en 3D, `genStandCanvas` = "Review Us On", aro de 4 colores, "TAP HERE", estrellas y barra; y delante la tarjeta cuadrada `genCardCanvas` = franja azul con ola, G de colores, "review us on Google", "TAP YOUR PHONE" y QR al link de contacto. Dibujados por código, parecidos a las fotos de Temu que mandó el usuario, sin usar esas fotos), "¿Cuál te conviene?", pasos del pedido y contacto (menciona el programa de partners). No lleva precios de partners.
  - `"partner"` (`#b-catpar`, para agencias): P1 beneficios ("Ganas hasta S/ X por stand"), condiciones (exclusividad) y "Cómo trabajamos"; P2 tablas de partner (`ptable`: stand, tarjeta de 1 link, tarjeta con todos los links y genérico) con la columna "Ganas por … (vendido a S/ público)" y un ejemplo con las tarjetas de regalo; P3 "Comparativa de precios" (solo partners, `pages = 3`): 3 recuadros con cifras grandes (ganancia máxima por stand, mayor % de ahorro, ganancia con 10 stands), barras negocio (gris, `pubAt(q)` = `qPrice` de la escala) vs. partner (dorado) por cada escalón de `pStand` con el "-X %" en verde, tabla "Genéricos y tarjetas NFC" con "Ahorras c/u" en verde y el recuadro "EJEMPLO" (+S/ ganancia).
  - Títulos: `secTitle(title, sub, hot)`; lo personalizado (stand y tarjeta) va grande con la etiqueta dorada "PERSONALIZADO" y encabezado dorado (`HOT`), el genérico en gris más chico (`COLD`). `table(x, y, cols, rows, hl, mark, hc)` acepta colores de encabezado y una columna con `col` se pinta de ese color en negrita.
  - En el de negocios: fila "MEJOR VALOR" en el plan que más ahorra (`table(..., mark)`; la tabla de planes deja fuera los planes solo de tarjetas), tabla "Tarjetas NFC con soporte pequeño" (1 link / todos los links × sola / junto a un stand), nota de que las de regalo llevan 1 link, y en P2 "Pedidos grandes" con la escala del cotizador (`qTiers` desde 10, `qPrice`).
  - Config `biz.cfg.cat` (`catCfg()` con `CAT_DEF`; campos `CAT_F` en `#b-catf`): `gen`, `pStand`, `pGen` como texto `cantidad:precio, …` (`catTiers`, `catRange`, `catAt`), `genCost` (no sale en el PDF), `cardSolo`, `pCardSolo`, `pCard`, `cardAll`, `cardAllSolo`, `pCardAllSolo` (la tarjeta de 1 link junto a un stand para negocios sale del plan "Tarjeta adicional"), `pGift`, `nombre`, `wa` y `web` (QR de contacto). El contacto **no** sale de Plantillas (ahí puede haber datos de un cliente).
  - `renderCat` (desde `renderBiz`) avisa en rojo si el partner paga igual o más que un negocio en alguna cantidad de 1 a 120 (stand: planes y escala del cotizador con `qTierFor`/`qPrice`; genérico: `gen`), y muestra en `#b-catm` la ganancia por unidad de cada escalón (costo de `qCost` o `genCost`), el costo del regalo por stand y un aviso si la tarjeta de partners queda más cara que la del público. `sol(n)` = "S/ 49" sin decimales si es entero.
  - **Foto real en la portada** de los dos catálogos (`catPhoto(cb)` → `catalogPDF(kind, photo)`; `catPhotoPanel` la recorta tipo "cover" con esquinas redondeadas, pie "Foto real: stand y tarjeta personalizados"; sin foto, vuelve a la maqueta 3D). Por defecto `catalogo/personalizados.jpg` (foto del usuario: stand de casa&estilo con mármol y tarjeta de Camel Logística, en el repo); con "Cambiar la foto real de la portada" (`#b-catfoto`) se guarda otra en localStorage `nfc-catfoto` (JPEG ≤ 1400 px, no va en el respaldo JSON) y `#b-catfotodel` vuelve a la de ejemplo. En pruebas con file:// hace falta `--allow-file-access-from-files`.
  - En el de partners, la tabla del genérico va más angosta (`ptable(..., wT)`) con `genShot` a su derecha.
  - El de partners resalta la personalización: "Vende soportes NFC personalizados con la marca de tus clientes" y el beneficio "Con la marca de tu cliente".
  - El brochure y el catálogo comparten `pdfKit(doc, DARK, GC)` (fill, stroke, color, font, para, dot, num, gbar, qrPDF) y `broFlat(id, S, link, strip)`.

### Links (`#view-links`, ids `l-*`)
- Links guardados para copiar y enviar a los negocios: `biz.links` = [{ id, titulo, url, cat, para, msg }] (va en `nfc-negocio`, así entra en el respaldo JSON).
- `LINK_SEED` (`LINK_HOME` + `cartas-demo/`, `estandar/`, `personalizada/` y `perfil/`) se agrega una vez desde `bizSeed` con su id en `biz.seeds`; si se borra, no vuelve.
- `renderLinks`: selector `#l-to` (negocio del historial), buscador `#l-q`, chips de categoría `#l-cats` (`lCat`) y tarjetas `.lcard` con Copiar mensaje, Copiar link, WhatsApp (chat del negocio con `waLink(c.tel)` o `wa.me/` para elegir contacto), "Al QR" (pone el link en `#s-link`), ✎ y ×.
- `lMsg(l)`: cambia `{negocio}` y `{link}` (si falta `{link}`, va al final) y limpia "Hola ," → "Hola,". `copyTxt(txt, btn, label)` copia con respaldo `prompt()`.
- Formulario `#l-form` para agregar o editar (`lEdit`, `lFormReset`). Abajo, `#l-auto` arma solo los links de cada negocio: reseñas (`c.link`), tarjeta digital (`dcURL`) y los de sus ventas.

### Tarjetas digitales de clientes (Negocio → `#b-site`, ventana `#dc`)
- Para vender tarjetas digitales como `perfil/`, alojadas en Cloudflare (Pages o Worker con archivos estáticos, plan gratis). La guía paso a paso, los costos y el dominio propio están en `details.howto` dentro de `#b-site`.
- Datos: `c.card` en cada negocio (`biz.clientes`): on, slug, titulo, sub, desc, wa, tel, wamsg, email, web, resenas, menu, ig, fb, tt, li, dir, maps, horario, accent, theme (dark / light = gris suave / white = blanco puro, sin el brillo de color de fondo), logobg y logo (bool). `dcDefaults(c)` lo llena con los datos del negocio.
  - Logo: PNG de hasta 320 px en IndexedDB con id `cardlogo-<id>` (mismo store que los adjuntos, así entra en el respaldo); en memoria `dcLogoURL`. Se sube pasando por `openImgEditor` (`#ie` tiene z-index 70 y `#fn` 80, encima de `#dc`).
- `biz.cfg.siteBase` (`#b-sitebase`) = dirección del sitio. `dcURL(card)` = base + "/" + slug + "/". `slugify`, `dcSlugUnique` (no repite ni usa "404").
  - `siteBaseFix(v)` deja solo el dominio (agrega https y quita la ruta: el usuario había pegado `…/perfil/chicharroneria-cesar` y el link salía con el slug dos veces); `siteBase()` usa el valor corregido. Una dirección de github.io se rechaza al escribirla (`alert`) y, si ya estaba guardada, `siteBaseWarn` muestra el aviso en rojo en `#b-sitesum` y en la ventana.
  - El sitio del usuario (2026-12) es un **Worker** de Cloudflare: https://gentle-union-a0c4.doriantleodor.workers.dev (primera tarjeta: `/chicharroneria-cesar/`). Workers con archivos estáticos también sirve; para actualizar se sube el ZIP al mismo proyecto.
  - La casilla `#dc-on` ("Incluir esta tarjeta en el sitio (ZIP)") no publica nada sola: solo la mete en el ZIP. En la ventana, `#dc-zip` la marca y dispara `#b-sitezip`; `#dc-live` abre el link publicado.
  - La portada del sitio y el pie de cada tarjeta (`dcFoot`) usan tu nombre y WhatsApp de `myInfo()` (`dcMyName` = `myInfo().name`, por defecto Doriant Cardenas), no Plantillas; la portada ya no lleva correo. `dcMail` descarta un correo sin "@" (en la página y en el .vcf).
- `dcHTML(d, o)`: página de un solo archivo (sin librerías, logo incrustado, mismo estilo que `perfil/`, color de acento y fondo oscuro o claro). Botones solo de los campos llenos: reseña (ancho, acento), WhatsApp, llamar, Instagram, Facebook, TikTok, LinkedIn, menú, web, correo, cómo llegar (Maps o búsqueda de la dirección) y guardar contacto. Si quedan impares, el último medio botón pasa a ancho. Pie con link a la portada (`dcFoot`).
  - `dcPhone`: +51 si son 9 dígitos con 9, fijo con 0 o 7 dígitos de Lima. `dcHandle`: @usuario o link.
  - **Estilos** (`d.style`, select `#dc-style`, `DC_STYLES` + `DC_STYLE_ORDER`; el CSS extra sale de `dcStyleCSS(st, ac, dark)` y pisa al base): clasico (el original), tinta (dark para tatuajes, rock o barbería: negro con grano SVG, serif en mayúsculas, bordes rectos, íconos de un tono; fuerza fondo oscuro), neon (brillo del acento; fuerza fondo oscuro), elegante (serif, íconos con contorno del acento) y minimal (sin brillos ni colores de marca). Al elegir un estilo se ponen su acento y su fondo (`#dc-theme` se desactiva en tinta y neón); luego se pueden cambiar. `#dc-stylenote` describe el estilo.
  - **Voz de los botones** (`d.voz`, `#dc-voz`): "neg" (Escríbenos, Síguenos, Déjanos tu reseña, Menú / Ver la carta) o "per" (Escríbeme, Sígueme, Déjame tu reseña, Portafolio / Mira mi trabajo); textos en `dcTxt(per)`. Al cambiarla, el mensaje de WhatsApp cambia solo si seguía con el de la otra voz (`DC_WAMSG`). Las tarjetas antiguas sin `style`/`voz` salen como clásico y negocio.
  - `dcAt(v)` saca el @usuario también de un link de Instagram, TikTok o Facebook (antes un link mostraba "Síguenos").
- `dcVCF(d, url, jpg)`: vCard 3.0 (CRLF, líneas de 75, foto JPEG de 240 px con `dcJpg`).
- `dcBuildSite` + `zipBlob` (ZIP propio sin compresión con `crc32`, sin librerías): `index.html` (portada con tu nombre y WhatsApp de `myInfo()`), `404.html` y `<slug>/index.html` + `<slug>/contacto.vcf` de cada tarjeta publicada. Cloudflare reemplaza todo el sitio en cada subida, por eso siempre se exporta completo.
- Ventana: vista previa en un iframe tipo celular (`srcdoc`, se actualiza 250 ms después de escribir), Copiar link, Usar en Soportes (QR), Guardar en su última venta (`v.links`), Abrir vista previa (blob) y Quitar tarjeta. En el historial, botón "Crear tarjeta digital" / "Tarjeta digital ✓" (`data-ca="card"`).
- Límites de Cloudflare (verificados en 2026-11): gratis con 20 000 archivos por sitio y 25 MiB por archivo; arrastrando desde el panel, 1 000 archivos por subida (≈ 490 tarjetas: 2 archivos cada una); con Wrangler, 20 000. Un .com en Cloudflare Registrar cuesta ≈ US$ 10.5 al año.

### Descargas
- Todo pasa por `downloadBlob(blob, name, named)`: abre el cuadro `#fn` (`askFileName`) para escribir el nombre; la extensión se conserva y `fnClean` quita caracteres inválidos. Los PDF usan `savePDF(doc, name)` (no `doc.save`). El PNG de Foto (`#resultdl`) también pregunta.
- El video pide el nombre **antes** de grabar (`recordVideo(mime, ext, fname)`) y al terminar descarga directo.

## Pruebas
- Sintaxis: `node -e` con `new Function(script)`.
- Render: Edge headless lanzado desde **PowerShell** con `Start-Process ... --dump-dom --virtual-time-budget=...`. Desde Bash falla a ratos.
- Usa una página de prueba en el scratchpad:
  - exponla con reemplazos dentro de la IIFE (p. ej. `window.__lg`);
  - escribe en `<pre id="res">` los logs y las imágenes como `IMG<nombre> data:...`;
  - extrae las imágenes con un script de Python y revísalas con Read;
  - los PDF ya no usan `doc.save`: para contarlos o sacarlos, parchea `jspdf.jsPDF.API.output` o `HTMLAnchorElement.prototype.click` (captura el `href` del blob tras pulsar `#fn-ok`).
- Para ver un PDF no hay poppler (Read no lo abre): se renderiza con pdf.js 3.11.174 de cdnjs en Edge headless.
  - El PDF va embebido en base64 (fetch de file:// falla) y `pdf.worker.min.js` se carga como `<script>` (worker falso); `--virtual-time-budget=30000`.
  - Scripts en el scratchpad: `mkbro.py` (página de prueba), `expdf.py`, `mkpv.py` y `eximg.py`.
- Para varias líneas de Python desde PowerShell, usa un `.py`: `python -c` con comillas y `<` se rompe.
- Capturas de la página completa: `--screenshot=archivo.png --window-size=1300,1700 --hide-scrollbars` en vez de `--dump-dom`.
- Usa un `--user-data-dir` nuevo por prueba: si no, el localStorage de la corrida anterior se mezcla (p. ej. ventas duplicadas en Negocio).
- Scripts del editor y de Negocio en el scratchpad: `mkt.py` (página de prueba con modos gray, wob, map, biz, dpi, shotbiz, shotie), `run.ps1 <modo>` (dump-dom + `showres.py`) y `shot.ps1 <modo>` (captura).
- El scratchpad cambia en cada sesión: si no están los scripts, hay que rehacerlos. Los de la última sesión (Negocio, Links, texturas y editor libre):
  - `cdp.js <url> [captura.png] [selector]`: Edge headless por CDP en tiempo real; acepta los `confirm()`, espera a que `#res` diga DONE, imprime `#res` y, si se pide, guarda una captura con el selector a la vista.
  - `mkN.py <index.html> <salida.html> [modo]`: copia la página con una prueba por pasos al final del `<body>` (mk9 compras precargadas, mk11 cotizador, mk13 Links, mk15 texturas en Plantillas y Soportes, mk17 editor libre). La prueba escribe en `#res` y termina con DONE.
  - Para revisar varias vistas de una vez: la prueba dibuja los canvas en un canvas "collage" (`#col`) que se pone arriba de la página, y `cdp.js` lo captura.
  - `ex.py <salida> <carpeta>`: extrae las imágenes `IMG<nombre> data:...` en PNG. `unz.py` revisa el ZIP de tarjetas digitales.
- La vista previa de Plantillas se dibuja en `requestAnimationFrame`: en las pruebas, espera ~150 ms entre un cambio y la captura del canvas.
- Edge headless no achica la ventana por debajo de ~500 px: para ver una página en tamaño celular, cárgala en un `<iframe>` de 390 px dentro de una página de prueba.
- **Ojo:** aplicar un modelo de Soportes abre un `confirm()` que deja colgado el Edge headless (con `--dump-dom` nunca termina). Para pruebas que hagan clic en modelos, usa `cdp.js` (scratchpad): lanza Edge con `--remote-debugging-port`, acepta los diálogos (`Page.handleJavaScriptDialog`) y espera a que `#res` diga DONE. `--timeout` no sirve: vuelca el DOM al cargar.
- Las cargas de archivos (FileReader, toBlob) a veces no terminan dentro del tiempo virtual: dales 1.5–2.5 s y repite antes de suponer un error.
- Los parches grandes van en un `.py` del scratchpad (Write + `python archivo.py`). Los heredoc largos en Bash fallan con las comillas.

## Soporte físico (Temu)
- Acrílico en L, blanco o negro: cara de 7.6 × 12.75 cm y pie de 5 cm.
- El sticker se imprime en vinil o papel adhesivo A4 (tinta o láser), se recorta y se pega en la cara.
- **Sangrado:** depende del fondo del diseño frente al papel, que es blanco, y no del plástico.
  - Fondo de color, negro o madera: usar sangrado.
  - Fondo blanco: no hace falta.
- **Plástico:** si el fondo del diseño coincide con el plástico, un sticker un poco chico o corrido no se nota. Si no coinciden, hay que cortar exacto y centrar bien.
- Medir el acrílico antes de una tanda, porque puede variar 1–2 mm. Si cambia, usar la medida "Otra".
- **Papel recomendado (acabado pro):** vinil adhesivo blanco imprimible A4 + laminado en frío transparente.
  - Impresora de tinta: vinil para inyección (brillante o satinado), calidad alta, tipo "fotográfico brillante"; secar 20–30 min antes de laminar.
  - Impresora láser: vinil o papel adhesivo para láser (el de inyección se derrite).
  - Laminado mate: elegante, sin reflejos y el QR se lee mejor (ideal con fondo negro). Brillante: combina con el acrílico.
  - Evitar papel metalizado, holográfico, dorado o plateado (bloquea el NFC), vinil transparente sobre acrílico negro (no hay tinta blanca) y papel bond o adhesivo común.
  - Proceso: laminar y luego cortar con cúter y regla metálica; esquinas con sacabocados R3–R5; limpiar el acrílico con alcohol y pegar desde un borde con una tarjeta para que no queden burbujas.
  - En Perú: "vinil adhesivo imprimible A4" y "laminado en frío A4" (librerías, insumos de impresión, Mercado Libre).

## Herramientas externas evaluadas
El usuario prefiere no instalar nada: antes de recomendar un repo o herramienta, revísalo y explica riesgos y costos.
- **open-jarvis/openjarvis:** asistente de IA local (Ollama), NO da voz a Claude Code; ejecuta comandos, pide Google OAuth y se instala con `curl | bash`. No recomendado.
  - Para dictarle a Claude Code: dictado de Windows con **Win + H** en la caja de texto.
- **tashfeenahmed/freellmapi:** router de las capas gratuitas de otros proveedores con las claves propias del usuario. No incluye Claude ni modelos top, no sirve para Claude Code, es inestable y los planes gratis pueden usar los datos para entrenar.
- **lemomo-ai/lemo-opuscar:** plugin real de Claude Code que hace videos animados con código (canvas/WebGL + TTS + música). Gasta muchos tokens (30–60 min por video) e instala ffmpeg, Node y Python. Se descartó; en su lugar se hizo el video del soporte dentro de la app (ver Maqueta 3D).
- **google/elephant-goldfish-model (EGM):** plugin de Claude Code (Apache 2.0, ~20k estrellas; "no es producto oficial de Google") para escribir y revisar documentos de diseño de software con subagentes "sin memoria". Solo trae skills y agentes en markdown, sin hooks ni MCP. Útil para proyectos grandes con varias personas; para esta app de un archivo aporta poco y gasta muchos tokens por revisión. Opcional, no instalado.

## Impresora del usuario: BIENEX HQ300B
- **Hardware:** 203 DPI, etiquetas de 20–80 mm de ancho, rollo de máximo 50 mm de diámetro. USB solo en Windows, Bluetooth solo en Android.
- **Driver:** "Label Mode Windows Driver", modelo de 3 pulgadas / 203 DPI. No usar HiLabel_2inch ni 300DPI.
  - Si Windows la muestra como "HQ300_3C83" (Bluetooth), hay que quitarla.
- **Page Settings:**
  - papel 70x40 (ancho 70, alto 40), Rotation 0, Offset 0;
  - Media Gap de 3 mm, Direct, Tear;
  - Speed 50–102 mm/s;
  - **Density 8 para fotos y 10–12 para texto.**
- Halftone: None. Watermark: apagado.
- **Chrome:** papel 70x40, Ver más → Márgenes: Ninguno y Escala: Personalizado 100. En la app, "Girar 90°" va desmarcado.
- **Rollos:** prueba con 70 × 40. Para la tarjeta completa, 60 × 90 térmica directa (ideal con top coat), diámetro ≤ 50 mm, núcleo de 25 mm.
- **Nota:** el papel térmico se desvanece con sol, calor y roce. Para tarjetas duraderas: laminar, o usar la hoja A4 con tinta o láser.

## Pendiente
- **Links acortados de reseñas (p. ej. `reviewthis.biz/...`):** respondido, sin implementar. Son un 302 a `search.google.com/local/writereview?placeid=…` (verificado con curl). Desde la app (GitHub Pages) no se puede leer la redirección por CORS. Opciones ofrecidas: campo que acepte el link final pegado y saque el `placeid`, o un proxy propio (Google Apps Script o Cloudflare Worker gratis) para resolverlo solo. Recomendado grabar en el chip el link directo de Google, no el acortador.
- **Ofrecido, sin respuesta del usuario:**
  - "Reducir sticker" (0.5–1 mm por lado) en Soportes, como en tarjetas, para cuando el fondo coincide con el plástico;
  - estrellas doradas brillantes con borde oscuro sobre madera (hoy salen en dorado oscuro);
  - un botón "Ver cartas de muestra" en su tarjeta personal (`perfil/`);
  - más íconos en el editor libre de Plantillas (Telegram, Yape, Google Maps…);
  - enderezar un poco los "Brochazos de colores" en stickers horizontales (la primera franja queda angosta en la esquina);
  - que las texturas de locales y multicolor tomen los colores del logo del cliente;
  - llevar los ajustes de textura (brillo, tono, colores) también a Plantillas;
  - en la tarjeta de Camel Logística: agregar cargo o cambiar la línea "Escríbeme o llámame para coordinar tu servicio".
- **Página web:** el usuario completa los **[POR DEFINIR]** de `servicio-nfc-pagina-web.md` y la publica en su web (aún no dijo cuál es ni con qué está hecha).
  - Su web ya tiene una sección "Precio por cantidad" con calculadora que decía "tarjetas digitales" con la escala vieja del stand (49/45/42/40/36/34/30/28; 100+ a S/ 28 quedaba bajo el precio de partners). Se le dio un texto para que otro Claude Code la cambie a soportes NFC con la escala v3 (49/47/45/44/42/39/36/33) y la tarjeta digital aparte (S/ 30 sola, S/ 25 con soporte; volumen por WhatsApp). Falta que confirme y mande captura para revisarla contra los catálogos.
- **Por probar con el usuario:**
  - pagar de verdad (monto mínimo) escaneando un soporte impreso con el QR de pago redibujado, y el recorte del logo de Yape en el editor;
  - escanear con el celular el QR impreso de los chips NFC (no se pudo verificar sin OpenCV);
  - el brochure con un negocio real: los nombres de los botones de Google ("Pedir reseñas") pueden cambiar;
  - impresión real de un soporte (medidas, corte y sangrado);
  - foto en vertical con la mejora automática, Density 8 y márgenes en Ninguno;
  - el editor de imagen en el celular (recortar con el dedo) y volver a subir su logo "Industry Secrets" (el guardado se procesó con el método anterior);
  - imprimir un A4 a 600 DPI y comparar con 300;
  - el relieve y el brillo del sticker en pantalla (maqueta, video y vistas previas): ajustar si lo quiere más fino o con menos brillo (`tS`, `ins` y la franja `bp` en `render3D`; `stickerGloss`);
  - las cartas de muestra (`cartas-demo/`) abiertas desde su celular y grabadas en un NFC de muestra;
  - la pestaña Links en el celular (Copiar mensaje y el botón WhatsApp);
  - las texturas impresas en su vinil (si alguna sale muy oscura o muy marcada, aclararla o bajarle la veta en `TEX`);
  - el editor libre de Plantillas en el celular (arrastrar con el dedo) y con su diseño "Logo / imagen" (tarjeta de Camel Logística);
  - el cotizador con el redondeo a soles enteros: se verificó a mano, no en Edge.
- **Calidad:** el usuario quiere la mejor calidad (HD) en A4, PDF y PNG; en la térmica, solo si se puede mejorar sin romper nada.
- **Negocio:** las compras de material anteriores al restock del 23 nov 2026 siguen sin registrar, así que el stock de antes sale incompleto. Falta confirmar con el total del pedido de Temu si el precio era por pack (se cargó así) o por línea. También hay que ver si las "tarjetas llave RFID" son NTAG21x: si son MIFARE Classic, el iPhone no las lee. El precio del laminado sigue sin confirmar (S/ 0.50 por stand).
  - Ofrecido, sin respuesta: que una venta pueda indicar stand negro o blanco (o tarjeta tipo llave), para descontar el stock y el costo correctos.
  - Planes: 49/94/135/176/78/18 (escala suave v3, dic 2026; antes 49/88/120/148). `plansV: 2` fue la migración a la propuesta comercial (se quitó "Promo 4 stands"); `qtV: 3` fuerza una vez los planes p2–p4 y la escala nueva.
- **Posible:** ajuste de desplazamiento si la impresión sale corrida, y tamaño 50 × 25 para fotos.
- **Catálogo de precios:** escala suave v3 aplicada (`qtV: 3`; antes `qtV: 2` cambió la escala v1 y borró los precios de partners v1). Partners ahorran ≈ 20 % en cada nivel del stand (comparativa en la hoja 3). Sin choques entre partners y negocios (lo verifica `renderCat`). Falta que el usuario revise los PDF. Ofrecido: agregar los genéricos a `servicio-nfc-pagina-web.md` (sin los precios de partners) y que una venta indique stand genérico para su costo de S/ 8.
- **Tarjetas digitales en Cloudflare:** ya subió el primer ZIP (Worker `gentle-union-a0c4`, nombre al azar: si lo cambia, cambia la URL, hacerlo antes de grabar chips). Su nombre y WhatsApp ya salen de `myInfo()` (no de Plantillas). Falta que vuelva a subir el ZIP completo con "New deployment" (para el pie con su nombre y los estilos nuevos; deben ir marcadas todas las tarjetas ya publicadas), revise que Jesús Castro quede con el estilo Tinta y voz de persona, y pruebe el botón "Guardar contacto" (.vcf con foto) en Android y en iPhone, el fondo claro y decidir si compra un dominio propio antes de grabar chips. Su tarjeta personal sigue en GitHub Pages (`perfil/`).
- **Sistema de marcaciones NFC:** solo está planificado, falta que el usuario decida:
  1. lector (tablet Android, PC con lector USB o celular);
  2. almacenamiento (Google Sheets con Apps Script recomendado, Supabase o M365);
  3. marcas de entrada/salida o también refrigerio;
  4. número de trabajadores y sedes.
