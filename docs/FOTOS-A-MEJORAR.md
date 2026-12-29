# Fotos del catálogo que deben mejorar

De los 264 productos, **167 ya tienen foto en alta resolución** (página oficial) y **97 siguen con la foto del PDF de Canva**, que se subió en baja resolución. Este archivo lo genera `scripts/photo-report.py`.

- **Tamaño:** la ficha muestra la foto a 320 px y en celulares necesita unos **640 px** (ideal: 800 px). Las fotos del PDF miden entre 160 y 600 px, a su resolución real (sin ampliar).
- **Nitidez:** se midió el detalle de cada foto; las borrosas o con "cuadritos" de compresión van primero.

| Prioridad | Qué significa | Fotos |
| --- | --- | ---: |
| **Alta** | Borrosa o con compresión visible: se nota aun en las tarjetas | 19 |
| **Media** | Pequeña (menos de 400 px): se ve suave en la ficha | 77 |
| **Baja** | Algo más grande o nítida, pero aún por debajo de 640 px | 1 |

## Qué se necesita

1. **Las fotos originales** (las que se subieron a Canva), nombradas con el ID del producto, o
2. **El enlace a la página oficial de cada producto** (se agrega en `PHOTO_PAGES` de `scripts/fetch-product-photos.py`).

## Resumen por marca

| Marca | Pendientes | Alta | Media | Baja | Tienda que ya se puede leer |
| --- | ---: | ---: | ---: | ---: | --- |
| Montoc | 5 | 2 | 3 | 0 | montoccosmetictools.com |
| Bloomshell | 17 | 5 | 12 | 0 | bloomshell.co |
| Girly | 1 | 1 | 0 | 0 | cocopinkstore.com (revendedor) |
| Majikal | 4 | 1 | 3 | 0 | majikalbeauty.com |
| Atenea | 2 | 1 | 1 | 0 | ateneaprofesional.com |
| Ruby Rose | 2 | 0 | 2 | 0 | — |
| Prosa | 3 | 0 | 2 | 1 | — |
| Samy | 2 | 0 | 2 | 0 | samycosmetics.com |
| Raquel | 1 | 0 | 1 | 0 | losestilistas.com.co (revendedor) |
| OG | 2 | 2 | 0 | 0 | ogmantra.co |
| Schwarzkopf | 2 | 0 | 2 | 0 | — |
| Skin 1004 | 1 | 1 | 0 | 0 | — |
| Bioaqua | 15 | 1 | 14 | 0 | — |
| Garnier | 2 | 0 | 2 | 0 | — |
| Milagros | 2 | 1 | 1 | 0 | milagrosbeauty.com |
| Anyeluz | 1 | 0 | 1 | 0 | — |
| Lehit | 2 | 0 | 2 | 0 | — |
| Leche pal pelo | 4 | 0 | 4 | 0 | — |
| Olé | 2 | 1 | 1 | 0 | — |
| Johnson's | 6 | 1 | 5 | 0 | — |
| Arrurrú | 6 | 0 | 6 | 0 | — |
| Nivea | 6 | 1 | 5 | 0 | — |
| Chap Stick | 1 | 0 | 1 | 0 | — |
| Fantiluna | 7 | 0 | 7 | 0 | fantiluna.com |
| Lula | 1 | 1 | 0 | 0 | lulabeauty.co |

## Lista de pendientes

"Enlace" indica si ya hay página oficial del producto (la de sus tonos).

### Montoc

| ID | Producto | Pág. | Tamaño | Prioridad | Enlace |
| --- | --- | ---: | ---: | --- | --- |
| `montoc-003-2` | Polvos Translúcidos | 3 | 315 px | Alta | — |
| `montoc-009-1` | Set de Borlas | 9 | 339 px | Alta | — |
| `montoc-003-1` | Base Glow Filter | 3 | 315 px | Media | sí |
| `montoc-008-1` | Fijador de maquillaje Dixy Fix | 8 | 258 px | Media | — |
| `montoc-009-2` | Kit de brochas de maquillaje Fluffy x 10 | 9 | 345 px | Media | sí |

### Bloomshell

| ID | Producto | Pág. | Tamaño | Prioridad | Enlace |
| --- | --- | ---: | ---: | --- | --- |
| `bloomshell-011-1` | Base líquida 2 en 1 My foundation | 11 | 327 px | Alta | sí |
| `bloomshell-012-2` | Polvos sueltos 4 tonos | 12 | 267 px | Alta | — |
| `bloomshell-018-1` | Llavero Mimosa Tinta + Gloss | 18 | 217 px | Alta | — |
| `bloomshell-019-1` | Papel matificante Bloom powder paper | 19 | 240 px | Alta | — |
| `bloomshell-019-2` | Papel matificante Bloom Oil Stop | 19 | 312 px | Alta | — |
| `bloomshell-011-2` | Corrector My concealer | 11 | 318 px | Media | sí |
| `bloomshell-012-1` | Polvos sueltos | 12 | 294 px | Media | — |
| `bloomshell-013-1` | Rubor líquido Bloom Floral | 13 | 384 px | Media | — |
| `bloomshell-013-2` | Iluminador líquido Dewy | 13 | 372 px | Media | — |
| `bloomshell-015-2` | Trío de Rubores | 15 | 288 px | Media | sí |
| `bloomshell-016-2` | Iluminador Bloom Dazlee | 16 | 243 px | Media | — |
| `bloomshell-017-1` | Laminador de cejas | 17 | 330 px | Media | — |
| `bloomshell-017-2` | Paleta de sombras Bloom Vibes | 17 | 300 px | Media | — |
| `bloomshell-018-2` | Brillo labial - Bombón | 18 | 267 px | Media | — |
| `bloomshell-021-1` | Bloom Termo | 21 | 271 px | Media | — |
| `bloomshell-021-2` | Bloom porta cosméticos | 21 | 261 px | Media | — |
| `bloomshell-022-1` | Kit Kiss Love | 22 | 336 px | Media | — |

### Girly

| ID | Producto | Pág. | Tamaño | Prioridad | Enlace |
| --- | --- | ---: | ---: | --- | --- |
| `girly-024-3` | Polvo suelto | 24 | 226 px | Alta | — |

### Majikal

| ID | Producto | Pág. | Tamaño | Prioridad | Enlace |
| --- | --- | ---: | ---: | --- | --- |
| `majikal-031-3` | Shiny Lip Oil | 31 | 201 px | Alta | sí |
| `majikal-031-1` | Polvos sueltos - 4 tonos | 31 | 319 px | Media | — |
| `majikal-032-1` | Rubor Magic cheek | 32 | 322 px | Media | — |
| `majikal-032-2` | Corrector pure cover | 32 | 358 px | Media | — |

### Atenea

| ID | Producto | Pág. | Tamaño | Prioridad | Enlace |
| --- | --- | ---: | ---: | --- | --- |
| `atenea-034-1` | Polvo en gel matificante Matterpowder | 34 | 273 px | Alta | — |
| `atenea-037-1` | Paleta de sombras multiusos Moccalush | 37 | 345 px | Media | — |

### Ruby Rose

| ID | Producto | Pág. | Tamaño | Prioridad | Enlace |
| --- | --- | ---: | ---: | --- | --- |
| `ruby-rose-046-1` | Gel de cejas | 46 | 378 px | Media | — |
| `ruby-rose-046-2` | Primer Alicia | 46 | 369 px | Media | — |

### Prosa

| ID | Producto | Pág. | Tamaño | Prioridad | Enlace |
| --- | --- | ---: | ---: | --- | --- |
| `prosa-049-1` | Pestañina Profesional Silicon - Café | 49 | 303 px | Media | — |
| `prosa-051-2` | Aceite para pestañas | 51 | 199 px | Media | — |
| `prosa-052-2` | Tratamiento en máscara para pestañas y cejas | 52 | 596 px | Baja | — |

### Samy

| ID | Producto | Pág. | Tamaño | Prioridad | Enlace |
| --- | --- | ---: | ---: | --- | --- |
| `samy-053-1` | Polvo suelto | 53 | 348 px | Media | sí |
| `samy-057-2` | Paleta de sombras x9 | 57 | 330 px | Media | sí |

### Raquel

| ID | Producto | Pág. | Tamaño | Prioridad | Enlace |
| --- | --- | ---: | ---: | --- | --- |
| `raquel-065-1` | Polvo suelto traslúcido mate minerals con avena y trigo | 65 | 255 px | Media | sí |

### OG

| ID | Producto | Pág. | Tamaño | Prioridad | Enlace |
| --- | --- | ---: | ---: | --- | --- |
| `og-068-1` | Gloss and lip Dreamy | 68 | 217 px | Alta | — |
| `og-068-2` | Brillo labial Yess Queen | 68 | 207 px | Alta | — |

### Schwarzkopf

| ID | Producto | Pág. | Tamaño | Prioridad | Enlace |
| --- | --- | ---: | ---: | --- | --- |
| `schwarzkopf-069-1` | Gel fijador Glued Got2b amarillo | 69 | 192 px | Media | — |
| `schwarzkopf-069-2` | Gel para cejas Got2b amarillo | 69 | 247 px | Media | — |

### Skin 1004

| ID | Producto | Pág. | Tamaño | Prioridad | Enlace |
| --- | --- | ---: | ---: | --- | --- |
| `skin-1004-071-2` | Centella Poremizing Deep Cleansing Foam Limpiador 125 ml | 71 | 220 px | Alta | — |

### Bioaqua

| ID | Producto | Pág. | Tamaño | Prioridad | Enlace |
| --- | --- | ---: | ---: | --- | --- |
| `bioaqua-076-2` | Espuma limpiadora de arroz | 76 | 288 px | Alta | — |
| `bioaqua-072-1` | Kit facial de rosas | 72 | 273 px | Media | — |
| `bioaqua-072-2` | Kit facial de arroz | 72 | 282 px | Media | — |
| `bioaqua-073-1` | Kit facial de centella asiática | 73 | 273 px | Media | — |
| `bioaqua-073-2` | Kit facial de ácido salicílico | 73 | 300 px | Media | — |
| `bioaqua-074-1` | Kit facial con retinol | 74 | 285 px | Media | — |
| `bioaqua-074-2` | Kit facial de ácido hialurónico | 74 | 273 px | Media | — |
| `bioaqua-075-1` | Mascarilla facial en velo | 75 | 360 px | Media | — |
| `bioaqua-077-1` | Tónico de vitamina C | 77 | 297 px | Media | — |
| `bioaqua-077-2` | Tónico de centella asiática | 77 | 207 px | Media | — |
| `bioaqua-078-1` | Tónico de arroz | 78 | 267 px | Media | — |
| `bioaqua-078-2` | Tónico de ácido hialurónico | 78 | 258 px | Media | — |
| `bioaqua-079-2` | Sérum de centella asiática | 79 | 199 px | Media | — |
| `bioaqua-082-2` | Crema hidratante con centella asiática | 82 | 234 px | Media | — |
| `bioaqua-083-2` | Crema hidratante con ácido hialurónico | 83 | 220 px | Media | — |

### Garnier

| ID | Producto | Pág. | Tamaño | Prioridad | Enlace |
| --- | --- | ---: | ---: | --- | --- |
| `garnier-085-1` | Agua micelar Pure Active x 400 ml | 85 | 252 px | Media | — |
| `garnier-085-2` | Agua micelar con vitamina C x 400 ml | 85 | 312 px | Media | — |

### Milagros

| ID | Producto | Pág. | Tamaño | Prioridad | Enlace |
| --- | --- | ---: | ---: | --- | --- |
| `milagros-095-1` | Perfume capilar y corporal | 95 | 273 px | Alta | sí |
| `milagros-091-2` | Doypack tratamiento capilar a base de frutas x 100 ml | 91 | 276 px | Media | — |

### Anyeluz

| ID | Producto | Pág. | Tamaño | Prioridad | Enlace |
| --- | --- | ---: | ---: | --- | --- |
| `anyeluz-101-2` | Tratamiento reparación, restauración y brillo - línea profesional | 101 | 324 px | Media | — |

### Lehit

| ID | Producto | Pág. | Tamaño | Prioridad | Enlace |
| --- | --- | ---: | ---: | --- | --- |
| `lehit-103-1` | Tratamiento aceite de aguacate x 30 gr | 103 | 273 px | Media | — |
| `lehit-104-1` | Tratamiento cebolla y jengibre x 30 gr | 104 | 276 px | Media | — |

### Leche pal pelo

| ID | Producto | Pág. | Tamaño | Prioridad | Enlace |
| --- | --- | ---: | ---: | --- | --- |
| `leche-pal-pelo-111-1` | Mascarilla Regenerador Intenso 7 Óleos x 40 ml | 111 | 288 px | Media | — |
| `leche-pal-pelo-111-2` | Mascarilla WOW x 40 ml | 111 | 327 px | Media | — |
| `leche-pal-pelo-115-1` | Tratamiento capilar reconstructor instantáneo x 30 ml | 115 | 261 px | Media | — |
| `leche-pal-pelo-115-2` | Termoprotector tradicional x 30 ml | 115 | 220 px | Media | — |

### Olé

| ID | Producto | Pág. | Tamaño | Prioridad | Enlace |
| --- | --- | ---: | ---: | --- | --- |
| `ole-116-2` | Shampoo hidratación y nutrición x 500 ml | 116 | 237 px | Alta | — |
| `ole-121-2` | Spray antihumedad - antifrizz | 121 | 273 px | Media | — |

### Johnson's

| ID | Producto | Pág. | Tamaño | Prioridad | Enlace |
| --- | --- | ---: | ---: | --- | --- |
| `johnsons-125-2` | Baño líquido - Antes de dormir | 125 | 273 px | Alta | — |
| `johnsons-123-1` | Shampoo baby - Cabello oscuro | 123 | 234 px | Media | — |
| `johnsons-124-2` | Shampoo baby - amarillo | 124 | 279 px | Media | — |
| `johnsons-125-1` | Baño líquido - Avena | 125 | 273 px | Media | — |
| `johnsons-126-2` | Crema líquida - Avena | 126 | 282 px | Media | — |
| `johnsons-140-1` | Aceite rosado | 140 | 387 px | Media | — |

### Arrurrú

| ID | Producto | Pág. | Tamaño | Prioridad | Enlace |
| --- | --- | ---: | ---: | --- | --- |
| `arrurru-127-1` | Shampoo Arrurrú cabello claro x 750 ml | 127 | 252 px | Media | — |
| `arrurru-127-2` | Shampoo Arrurrú cabello oscuro x 750 ml | 127 | 258 px | Media | — |
| `arrurru-128-1` | Shampoo Arrurrú suavidad x 750 ml | 128 | 312 px | Media | — |
| `arrurru-128-2` | Shampoo y baño líquido Arrurrú x 750 ml | 128 | 336 px | Media | — |
| `arrurru-129-1` | Colonia Arrurrú Original Azul | 129 | 267 px | Media | — |
| `arrurru-129-2` | Colonia Arrurrú Original Rosada | 129 | 273 px | Media | — |

### Nivea

| ID | Producto | Pág. | Tamaño | Prioridad | Enlace |
| --- | --- | ---: | ---: | --- | --- |
| `nivea-131-1` | Crema corporal Nivea reafirmante Q10 Creatina x 400 ml | 131 | 283 px | Alta | — |
| `nivea-130-1` | Crema hidratante | 130 | 306 px | Media | — |
| `nivea-132-1` | Desodorante aclarado natural Classic Touch x 50 ml | 132 | 264 px | Media | — |
| `nivea-132-2` | Desodorante tono natural mujer satín spray x 150 ml | 132 | 306 px | Media | — |
| `nivea-133-2` | Desodorante dama Invisible Black & White x 50 ml | 133 | 327 px | Media | — |
| `nivea-134-1` | Lip care - 24 horas de humectación | 134 | 345 px | Media | sí |

### Chap Stick

| ID | Producto | Pág. | Tamaño | Prioridad | Enlace |
| --- | --- | ---: | ---: | --- | --- |
| `chap-stick-135-1` | Protector labial | 135 | 333 px | Media | sí |

### Fantiluna

| ID | Producto | Pág. | Tamaño | Prioridad | Enlace |
| --- | --- | ---: | ---: | --- | --- |
| `fantiluna-136-1` | Perfume capilar | 136 | 336 px | Media | — |
| `fantiluna-137-1` | Mantequilla corporal x 220 ml | 137 | 345 px | Media | sí |
| `fantiluna-137-2` | Exfoliante corporal x 220 ml | 137 | 267 px | Media | sí |
| `fantiluna-138-1` | Splash corporal x 250 ml | 138 | 357 px | Media | sí |
| `fantiluna-138-2` | Splash corporal x 105 ml | 138 | 339 px | Media | sí |
| `fantiluna-139-1` | Iluminador corporal x 160 ml | 139 | 300 px | Media | sí |
| `fantiluna-139-2` | Crema corporal | 139 | 276 px | Media | sí |

### Lula

| ID | Producto | Pág. | Tamaño | Prioridad | Enlace |
| --- | --- | ---: | ---: | --- | --- |
| `lula-141-1` | Base líquida | 141 | 387 px | Alta | — |

