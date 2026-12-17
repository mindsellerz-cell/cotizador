# Flujo comercial MindsellerZ · SaleZ Gym

Página web del flujo comercial: llamada de diagnóstico → informe → cotización → llamada de oferta → informe de oferta.

Es HTML, CSS y JavaScript, sin servidor propio. GitHub Pages la publica tal cual.

## Archivos

| Archivo | Qué es |
|---|---|
| `index.html` | El panel. Pestaña **Llamadas**: cada caso con su informe de llamada (formato Feedback Loop: nota por fase, prescripción, diagnóstico de la IA, dominio de la conversación y desglose de criterios), el análisis del cliente (dolores, deseos y objeciones) y sus llamadas. Pestaña **Cotizaciones**: todas las cotizaciones con historial de versiones y el cotizador completo dentro |
| `cotizador.html` | El cotizador de 6 capas que se abre dentro del panel, con los planes de Moris, Integración Agrícola, Simplifica y Seitem |
| `datos.json` | Datos iniciales: casos, llamadas con sus informes y cotizaciones. Se cargan la primera vez que alguien abre la página en un navegador |
| `cotizador-base.html` | El cotizador solo, como estaba antes, abierto con el plan base |
| `clientes/` | Las cotizaciones sueltas anteriores (Simplifica, Integración Agrícola, Seitem) |
| `.nojekyll` | Le dice a GitHub Pages que publique los archivos tal cual |

## Cómo funciona en la web

- Los datos se guardan en el navegador de quien usa la página (localStorage). No se comparten entre personas ni entre computadores. Para pasarlos, usa **Exportar datos** y en el otro navegador **Importar datos** (menú lateral).
- La versión dentro de Claude guarda en la nube del equipo y es la que se comparte en vivo.
- Para generar informes con IA en la web, pon tu clave de la API de Anthropic en **Clave de IA** (menú lateral). Se guarda solo en ese navegador. Sin clave, todo lo demás funciona.
- Toda cotización nueva arranca desde la plantilla **Plan base SaleZ Gym**. Lo que cambies en ella aplica a las cotizaciones nuevas.
- Los PDF se generan en el navegador con jsPDF y html2canvas desde cdnjs. Necesita internet.

## Capa 1 · El viaje

Va en 6 pasos: 1 la llamada (análisis con IA), 2 punto A → punto B, 3 GAP financiero, 4 los 3 principales, 5 insights y 6 la promesa.

El **GAP financiero** cuantifica el dolor en pesos con 6 preguntas: ventas actuales al mes, tiempo estable en ese nivel, meta mensual, tiempo pensando en la meta sin lograrla, el cálculo y la conexión emocional. Fórmula: (meta − actual) × meses sin avanzar = ingresos perdidos. La IA saca cada cifra de la llamada con la frase literal del cliente y lista las preguntas que faltan para la próxima llamada. El dolor financiero va primero en los 3 principales, alimenta el impacto de la promesa y tiene su propia diapositiva en la presentación.

## Versión

v12 · 17 de diciembre de 2026: capa 1 reorganizada en 6 pasos con el GAP financiero.

v11 · 15 de diciembre de 2026: panel del flujo comercial con informes de llamada estilo Feedback Loop y cotizador integrado.
