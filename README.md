# ⚖️ Calculadora de masas

**Cantidades exactas para pizza y pan, desde el amasado hasta el horno.** Pizza napolitana, fugazzeta, focaccia, hogaza de masa madre, biga y poolish: elegís cuántos bollos y cómo vas a fermentar, y la calculadora te da los gramos, la levadura, la temperatura del agua y el horario de cada etapa.

👉 **Abrir la app: https://agu-tondelli.github.io/calculadora-masas/**

Disponible en **español, italiano e inglés**.

---

## Qué hace

1. **Cantidad.** Por bollos o piezas (cuántos y de qué peso, con un margen por pérdidas) o por harina total.
2. **Fórmula** en porcentaje sobre la harina: hidratación, sal y aceite.
3. **Harinas.** Una o varias mezcladas (harina de fuerza, Caputo Pizzeria, Caputo Nuvola, integral o cualquier otra). Con los botones de integral, la hidratación se ajusta sola: unos 0,15 puntos por cada 1 % de integral.
4. **Leudado.** Levadura fresca, seca instantánea (IDY), seca activa o masa madre (con su propia hidratación, que se descuenta de la harina y el agua totales).
5. **Prefermento.** Directo, biga o poolish, con su harina, hidratación y levadura; calcula también el amasado final.
6. **Tiempo y temperatura.** Las etapas de fermentación (en bloque, en bollos, heladera, ambiente…) con horas y grados. A partir de eso **estima la levadura**: con el tiempo de fermentación equivalente a 23 °C (se duplica cada 7 °C), calcula el % de levadura fresca y lo convierte al tipo elegido.
7. **Temperatura del agua** para que la masa termine en el punto buscado, según el ambiente, la harina y la fricción del amasado (a mano, amasadora o Thermomix).
8. **Plan.** Indicás a qué hora empezás y te arma el horario de cada etapa, hasta el horno (o el Ooni).
9. **Receta final** en gramos, lista para pesar, con un botón para copiarla.

### Recetas base

- Napolitana · en bloque al frío *(por defecto)*
- Napolitana · bollos al frío
- Napolitana integral 50 % · en bloque al frío
- Pizza 100 % integral · en bloque al frío
- Napolitana · 8 h a temperatura ambiente
- Fugazzeta argentina (molde de 30–32 cm)
- Napolitana con biga
- Napolitana con poolish
- Hogaza de masa madre
- Focaccia en bandeja 30×40

### Mis recetas

Con **+ Nueva receta** guardás la configuración actual con un nombre. Los cambios se guardan solos y la próxima vez la elegís de la lista.

- **En esta app (GitHub Pages)** las recetas y la última configuración quedan en el navegador del dispositivo, sin cuentas ni servidor.
- La misma calculadora funciona también como artifact de Claude; ahí las recetas se guardan en la cuenta y se sincronizan entre dispositivos.

### Idiomas

Selector **ES / IT / EN** arriba a la derecha. Se traduce todo, incluidos los nombres de harinas, etapas y recetas base, y la elección queda guardada.

## Instalarla en el celular

Es una web instalable (PWA): se abre como app, a pantalla completa y con su ícono.

- **iPhone (Safari):** Compartir → **Añadir a pantalla de inicio**.
- **Android (Chrome):** menú **⋮** → **Instalar app**.

## Cómo se mantiene

- Toda la app está en un solo archivo, `index.html` (HTML, CSS y JavaScript, sin dependencias ni build).
- Los textos de la interfaz están en el objeto `T` (`es`, `it`, `en`), y los nombres de harinas, etapas y recetas base en `DATA`. Un texto nuevo tiene que ir en los tres idiomas.
- **Publicar** es hacer merge a `main`: GitHub Pages despliega solo.

## Archivos

| Archivo | Qué es |
|---|---|
| `index.html` | La calculadora completa. |
| `manifest.json` | Datos para instalarla como app. |
| `icon.svg`, `icon-*.png` | Logo (la balanza con el bollo de 250 g) en los tamaños para iPhone y Android. |

---

Las estimaciones de levadura son un punto de partida: la harina, la sal y tu heladera cambian el resultado.
