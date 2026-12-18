# Modelos de pérdida: tarificación y reservas de seguros

Proyecto académico colaborativo de Actuaría (2026). Aplicación del modelo de riesgo colectivo a datos simulados para estudiar la frecuencia y severidad de siniestros, las modificaciones de cobertura, la prima de tarifa y la estimación de reservas.

## Componentes

- `loss_models.ipynb`: análisis estadístico de frecuencia y severidad, contraste de distribuciones, pérdida agregada, recursión de Panjer con corrección por truncamiento, validaciones y análisis económico.
- `reserves.Rmd`: método Mack Chain Ladder con datos de ejemplo del paquete ChainLadder, factores de desarrollo, ultimate y reservas.
- `requirements.txt`: dependencias para el cuaderno de Python.

## Resultados y consideraciones

El cuaderno original seleccionó una mezcla Poisson de tres componentes condicionada a 1–9 reclamaciones; modeló la severidad observada mediante una lognormal condicionada y contrastó los cálculos agregados por momentos y convolución. Evaluó deducible, coaseguro y límite de cobertura para distinguir la reducción de indemnizaciones de la utilidad real.

Los datos de frecuencia no contienen pólizas con cero reclamaciones: no se interpreta la prima condicionada como la prima de toda la cartera. Se documenta también que el coeficiente de variación calculado difiere del indicado aproximadamente por el planteamiento original.

## Reproducción

- Python: instalar dependencias con `python -m pip install -r requirements.txt`; obtener el insumo académico autorizado `Proyecto_Final_MP_1.xlsx`, con hojas Frecuencia y Severidad, y colocar junto al cuaderno. Ejecutar todas las celdas en orden.
- R: instalar `ChainLadder`, `knitr` y `rmarkdown`; abrir `reserves.Rmd` y renderizar, por ejemplo `rmarkdown::render("reserves.Rmd", output_format="html_document")`. El código usa `auto$PersonalAutoPaid` y advierte la diferencia respecto de MW2008.

## Créditos y alcance

Trabajo académico grupal, compartido con autorización del equipo. Se retiraron las salidas almacenadas y los metadatos de sesión. La base proporcionada en clase no se incluye hasta confirmar autorización de redistribución. Los resultados documentados corresponden a la entrega original y el material no se ha reejecutado íntegramente para esta versión. No representa una tarifa comercial ni una valuación oficial de reservas.
