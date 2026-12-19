# Decisiones técnicas

[SOFI](README.md) · [Capturas](galeria/README.md) · [Arquitectura](arquitectura/README.md) · [Pruebas](validacion.md)

## Consolidar conservando el origen

**Decisión.** Mantener los requerimientos de entrada vinculados al artículo consolidado. La persona que revisa puede comprobar de dónde salen las 36 unidades del ejemplo.

**Punto de revisión.** Dos textos parecidos pueden tener especificaciones distintas. Conviene confirmar la capacidad, el material y la unidad antes de dar por válida la consolidación.

## Comparar en la misma unidad

**Decisión.** Registrar la presentación y el factor de conversión junto al importe de origen. El servidor calcula el precio por unidad base y conserva la información para explicar cada comparación.

**Punto de revisión.** El cálculo depende de los datos ingresados. Un factor de empaque incorrecto altera el resultado aunque la operación aritmética sea correcta.

## Separar la alerta de la exclusión

**Decisión.** Mostrar la alerta para que la persona revisora decida si mantiene o excluye la oferta del promedio. El cuadro comparativo conserva la fuente y marca la exclusión.

**Punto de revisión.** Un cambio que reduce el importe puede dejar menos ofertas para sustentar esa cifra. En la demostración la cobertura baja de tres a dos ofertas válidas y pasa a parcial.

## Separar la asistencia del cálculo

**Decisión.** Las ayudas para extracción y redacción son opcionales. Los importes se calculan con reglas del servidor y pueden revisarse a partir de los datos de cada oferta.

**Punto de revisión.** El estudio comprobó el flujo con registro manual de ofertas. Para evaluar la lectura de documentos se necesitaría un conjunto de prueba con formatos variados y una referencia revisada por personas.

## Conservar una salida editable

**Decisión.** Generar un borrador Word y anexos Excel. El comparativo incluye fórmulas para subtotales y totales y mantiene la referencia a las ofertas.

**Punto de revisión.** Si una cifra se ajusta después de exportar, hay que conservar el vínculo con la información que respalda ese cambio.

[Consultar las pruebas](validacion.md) · [Volver a SOFI](README.md)
