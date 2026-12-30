# DoseCalc

La calculadora que me hubiera gustado tener en el turno: cargás caudal y turbidez, revisás concentración y nivel de cada tanque, y te dice a cuánto poner cada bomba en L/h, cuántos días te dura el producto con el nivel real y cómo viene la alcalinidad.

Coagulante (PAC, sulfato de aluminio o cloruro férrico), hipoclorito, polímero, cal/CO₂ orientativos, jar test, balance de masas y lodos. Favoritos, historial buscable, compartir por WhatsApp y autoguardado: cerrás y al volver sigue todo como estaba.

**Usala:** https://famatias.github.io/DoseCalc/
**Android:** APK desde la misma página, en «Apps para Android» de [famatias.github.io](https://famatias.github.io/).

Sin registro ni claves, funciona offline y todo queda en tu navegador. Ojo: la dosis automática es un punto de partida para el jar test, no una receta. El que manda es el jar test, el residual en red y el criterio del operador.

## Historia del proyecto

La idea y las cuentas vienen de hace años, de operar planta y hacer estas dosificaciones en el turno. La calculadora como herramienta quedó pendiente mucho tiempo y recién en diciembre de 2026 la retomé, la ordené y la publiqué. No nació de un día para el otro: es la cuenta de siempre, puesta en una página que se puede usar en el momento.

## Por qué así

- **La página en un `index.html`, sin framework:** es una herramienta de turno, con manifest y service worker para instalarla y usarla offline. Tiene que abrir rápido, funcionar offline y no romperse porque cambió una dependencia. Si la necesito a las 3 de la mañana, no quiero un build entre la pregunta y la respuesta.
- **Autonomía con el nivel real del tanque:** el cálculo que importa no es cuánto producto cabe, sino cuántos días te dura con lo que hay hoy. Por eso el nivel real manda sobre la capacidad nominal.
- **Todo queda en el navegador:** favoritos, historial y autoguardado viven en tu equipo. Sin registro, sin claves y sin que los datos de tu planta viajen a ningún servidor mío.
- **Limitación honesta:** la dosis que sugiere es un punto de partida para el jar test. Cada agua es distinta y el residual en red manda; la calculadora ordena la cuenta, no reemplaza el criterio.

## Correrla en tu máquina

Abrí `index.html` en el navegador, o usá la demo en vivo. No hay nada que instalar.

## Qué aprendí / qué sigue

Aprendí que la cuenta difícil no es la dosis, es presentarla para que se entienda de un vistazo en pleno turno: bomba en L/h, días de autonomía y alcalinidad, sin vueltas. Sigo ajustándola con los casos que me aparecen operando.
