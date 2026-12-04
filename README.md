# Cotizador MindsellerZ · SaleZ Gym

Cotizador de ofertas de SaleZ Gym: 4 capas (viaje, experiencia, personas y detalle), oferta confirmada con la lista de entregables y su valor, PDF de la oferta y presentación PDF.

Es HTML, CSS y JavaScript en un solo archivo por página. No necesita instalar nada ni servidor propio.

## Archivos

| Archivo | Qué es |
|---|---|
| `index.html` | Cotizador que abre con el plan base de SaleZ Gym: 4 fases en N2, Behavior Installation Medium de 12 semanas, 1 líder y 5 vendedores, 4 meses |
| `clientes/simplifica.html` | Cotización de Simplifica (Kenny Ramírez) |
| `clientes/integracion-agricola.html` | Cotización de Integración Agrícola (tope de 30 M con IVA) |
| `clientes/seitem.html` | Cotización de Seitem (Juan M. Cárdenas y Jhoneider) |
| `.nojekyll` | Le dice a GitHub Pages que publique los archivos tal cual |

## Publicarlo en GitHub Pages

1. Crea un repositorio en GitHub (por ejemplo `cotizador`). Si lo dejas público, cualquiera con el enlace verá los precios; con un plan gratuito, GitHub Pages solo funciona en repositorios públicos.
2. Sube todos los archivos de esta carpeta a la raíz del repositorio (botón **Add file → Upload files**, arrastra la carpeta y confirma con **Commit changes**).
3. Ve a **Settings → Pages**. En **Source** elige **Deploy from a branch**, rama `main` y carpeta `/ (root)`. Guarda.
4. En uno o dos minutos queda en `https://TU-USUARIO.github.io/cotizador/`. Las cotizaciones de clientes quedan en `.../cotizador/clientes/simplifica.html`, etc.

Por terminal:

```bash
cd cotizador
git init
git add .
git commit -m "Cotizador MindsellerZ v10"
git branch -M main
git remote add origin https://github.com/TU-USUARIO/cotizador.git
git push -u origin main
```

## Cómo funciona

- Todo cambio se guarda solo en el navegador (localStorage) de quien lo usa. No se comparte entre personas ni entre equipos: para pasar una cotización, envía el PDF.
- Cada cotización de cliente guarda sus cambios aparte. El botón para restaurar la cotización la deja como recién armada.
- Los PDF se generan en el navegador con jsPDF, jsPDF-AutoTable y html2canvas, que se cargan desde cdnjs. Necesita internet.
- Para una cotización nueva de cliente, duplica `index.html` dentro de `clientes/` y cambia en el código la línea `const KEY='mz-cotizador-v9';` por una clave propia (por ejemplo `'mz-cotizacion-nuevocliente'`). Si no la cambias, esa copia y el cotizador base comparten los mismos datos guardados.

## Versión

v10 · diciembre de 2026: precio que sigue todos los cambios, capa 5 (oferta confirmada), PDF de la oferta, copia para seguimiento y capa 6 (presentación PDF).
