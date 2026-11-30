# Video de cierre — Guion (v1, para aprobar)

Reunión: *IA en la Venta de Seguros: Optimización y Estrategia 2027* · Mi Auto Seguro · 30/12
Fuente única: `03_Informe_MiAutoSeguro_Dic2026_v5.pdf` (26 págs.)

**Formato:** 1920x1080 · 30 fps · H.264 · **~86 s** · mudo (no hay `./assets/` ni archivo de música).
**Estética:** fondo azul noche (`#0B1B2E`), texto blanco, acento naranja tomado del propio informe (`#E8901A`), una sans (Inter o la sans del sistema). Transiciones: fundido + desplazamiento corto (≤ 12 px). Nada de zoom, giros ni rebotes.
**Regla de texto:** todo lo que está entre comillas sale literal del PDF. Máx. ~12 palabras por placa, mín. 3 s en pantalla.

## Escenas

| # | Dur. | Texto en pantalla (literal) | Pág. | Animación |
|---|---|---|---|---|
| 1 | 4,0 s | "En seguros, las acciones claras generan confianza." | 3 | Fundido desde negro. La frase entra palabra por palabra; "acciones claras" queda en naranja. |
| 2 | 5,0 s | "el cliente no paga lo más barato, paga la confianza" | 3 | Fundido cruzado. Línea fina naranja se dibuja debajo de "paga la confianza". |
| 3 | 3,0 s | **Feb 2025** — "Envíos manuales uno por uno" | 22 | Aparece una línea de tiempo horizontal con 6 puntos (solo fechas). El punto activo se enciende en naranja; el texto del hito sube debajo. |
| 4 | 3,0 s | **Jul 2025** — "Respuestas rápidas con comandos" | 22 | El indicador se desliza al siguiente punto; el texto anterior se va, entra el nuevo. |
| 5 | 3,0 s | **Ene 2026** — "Cotizador 2ª versión" | 22 | Igual. |
| 6 | 3,0 s | **Jul 2026** — "Un correo único con todo listo para enviar" | 23 | Igual. |
| 7 | 3,0 s | **Oct 2026** — "Menú de informes con envío automático y agenda diaria" | 23 | Igual. |
| 8 | 3,5 s | **Hoy** — "Todo centralizado en una planilla general" | 23 | Último punto; la línea completa queda en naranja. |
| 9 | 5,0 s | "Cotización" · Febrero 2025: "10-15 min c/u" → Hoy: "3-6 min c/u" | 21 | Dos columnas. La cifra de febrero en gris; la de hoy entra después, grande, en blanco con acento naranja. |
| 10 | 5,0 s | "Avisos de renovación" · Febrero 2025: "1 semana de anticipación" → Hoy: "15 a 30 días" | 21 | Mismo esquema que la 9. |
| 11 | 4,0 s | "Informes semanales" / "Informes mensuales" · Febrero 2025: "No" → Hoy: "Sí" | 21 | Mismo esquema, dos filas. |
| 12 | 5,0 s | "No se pueden reducir tareas y tiempos de golpe sin riesgos" | 24 | Placa de texto sola, fundido. Etiqueta chica arriba: "Conclusión". |
| 13 | 4,0 s | "fue construcción, aprendizaje, prueba y error" | 24 | Las cuatro piezas entran de a una, separadas por puntos naranjas. |
| 14 | 4,0 s | "Ir por sector y de manera escalonada" | 25 | Etiqueta chica: "Propuesta de trabajo". Debajo, tres escalones que se dibujan de izquierda a derecha. |
| 15 | 4,5 s | "Atención al cliente automatizada" → "Llega la solicitud de cotización pronta" | 25 | Dos cajas con flecha naranja que se dibuja entre ellas. |
| 16 | 4,0 s | "La IA devuelve el contacto con la cotización pronta" | 25 | Las cajas anteriores se reducen a puntos sin texto; entra la tercera caja. |
| 17 | 4,0 s | "Dos opciones:" "OK a la emisión" · "gestión personalizada" | 25 | La flecha se bifurca en dos cajas con borde naranja. |
| 18 | 3,0 s | "Dos campos de trabajo" — "Mi Auto Seguro" · "Visión macro" | 26 | Título + dos columnas vacías con su encabezado. |
| 19 | 4,0 s | "Mi Auto Seguro" — "Cotización directa con API de aseguradoras" | 26 | Se ilumina la columna izquierda; la derecha queda atenuada sin texto. |
| 20 | 4,0 s | "Visión macro" — "Servidor propio o alquilado en Uruguay o Mercosur" | 26 | Se ilumina la columna derecha. |
| 21 | 3,5 s | "las acciones claras generan confianza" | 3 | Vuelve la frase de la escena 1, centrada, sin animación de palabras: solo fundido. |
| 22 | 4,5 s | "Mi Auto Seguro · Diciembre 2026" | 2–26 (pie) | Placa final. Línea naranja corta arriba del texto. Fundido a negro el último segundo. |

**Total:** 85,5 s (+ ~0,5 s de colchón al final ≈ 86 s).

## Ajustes al arco que sugeriste

1. **Agregué la escena 21 (vuelta al mensaje central) antes de la placa final.** Por qué: el video abre con "acciones claras generan confianza"; cerrar con la misma frase hace que la propuesta se lea como la forma de cumplir ese mensaje, no como una lista de tareas.
2. **El mensaje central se partió en dos placas (1 y 2).** La frase completa de la pág. 3 tiene 40 palabras; no entra en una placa de 12.
3. **Del resto, mantuve tu orden.** Recorrido antes que cifras funciona: primero se ve el camino, después el resultado.

## Lo que dejé afuera y por qué

- **Marcas de terceros:** saqué del texto en pantalla WAPI, Keep, WhatsApp, Apps Script, n8n, Python, VS Code y "Wink" (pág. 26: "nuestro propio Wink"). Por eso en la línea de tiempo elegí, para cada fecha, el hito del PDF que se entiende sin nombrar una herramienta. "IA" y "API" los dejé porque son términos genéricos.
- **Tabla de la pág. 21:** de las 9 filas mostré las 4 con contraste más claro (cotización, renovaciones, informes semanales y mensuales). Si querés otra fila (por ejemplo "Proyección de renovaciones: No → Sí"), cambia una placa sin mover el resto.
- **Pág. 26:** de cada columna puse un solo ítem para no pasar las 12 palabras. Si preferís otro ítem, por ejemplo "Conectar la IA de atención con la IA de cotización", decímelo.
- **[falta dato]:** ninguno. Todas las placas tienen texto del PDF.

## Para aprobar

¿Va así, o cambiás algo antes de renderizar?
