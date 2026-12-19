# Pruebas e investigación aplicada

[SOFI](README.md) · [Capturas](galeria/README.md) · [Arquitectura](arquitectura/README.md) · [Decisiones](decisiones.md)

## Qué se comprobó en local

La demostración se ejecutó con PHP 8.4, MariaDB local y un esquema de prueba. Las ofertas se registraron manualmente con proveedores ficticios.

| Comprobación | Resultado observado |
| --- | --- |
| Consolidar dos aportes | Se obtuvieron 36 unidades en un artículo con dos referencias de origen. |
| Convertir una caja de 12 | 142.800 COP por caja equivalieron a 11.900 COP por unidad. |
| Comparar tres ofertas | La oferta de 30.000 COP quedó señalada y el total inicial fue 648.000 COP. |
| Excluir la oferta señalada | El total pasó a 432.000 COP y SOFI marcó cobertura parcial con dos ofertas válidas. |
| Generar el borrador y los anexos | Se comprobó que el Word incluye el proceso y que los dos Excel tienen una hoja legible. El comparativo conserva la marca de exclusión y contiene fórmulas. |
| Ejecutar las pruebas existentes de las fases 3, 4 y 5 | 18 comprobaciones superadas entre conversión de precios, detección de atípicos y generación de documentos. |

La validación describe el flujo local con datos ficticios. Las cifras se presentan como resultados del ejercicio.

## Una pregunta para estudiar con equipos de formación

**¿Ver el precio original junto al precio por unidad ayuda a detectar una oferta mal registrada?**

Propondría un ejercicio con ofertas ficticias de artículos de laboratorio. Un grupo vería únicamente los precios por unidad. Otro vería también la presentación, el precio original y el factor de conversión. Los equipos resolverían los mismos casos y explicarían qué datos respaldan su decisión.

- **Medida principal.** Proporción de conversiones incorrectas detectadas.
- **Medida complementaria.** Tiempo para revisar una oferta y proporción de justificaciones que citan el empaque.
- **Diseño.** Alternar el orden de casos de dificultad similar. Usar una pauta de revisión común y presentar resultados agregados.

<details>
<summary>Ejemplo de la tarea</summary>

Un proveedor ofrece una caja de 12 por 142.800 COP. Otro ofrece la unidad por 12.100 COP. Para comparar ambos importes con la misma unidad, divide el valor de la caja entre 12. El resultado es 11.900 COP por unidad. Antes de decidir, verifica que ambas ofertas se refieran al mismo artículo y que incluyan conceptos comparables.

</details>

[Volver a SOFI](README.md) · [Recorrer las capturas](galeria/README.md)
