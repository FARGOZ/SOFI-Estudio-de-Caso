# Arquitectura de SOFI

[SOFI](../README.md) · [Capturas](../galeria/README.md) · [Decisiones](../decisiones.md) · [Pruebas](../validacion.md)

Los diagramas siguen un proceso de ejemplo desde su entrada hasta la generación de archivos. Describen las responsabilidades y los datos sin detallar rutas internas ni configuración de instalación.

## Roles y contexto

El apoyo técnico trabaja sobre procesos asignados. La evaluadora revisa el proceso y puede generar la documentación. Administración configura el sistema. Las vistas dependen del perfil.

![Apoyo técnico, evaluadora, administración y salida documental.](contexto.svg)

## Componentes

El navegador ejecuta el frontend en JavaScript y consume la API REST en PHP. Los controladores reciben las acciones. Los servicios consolidan artículos, calculan precios y generan documentos. La base de datos relacional conserva los vínculos y los archivos se manejan por separado.

![Navegador, controladores, servicios, base relacional y almacenamiento de archivos.](componentes.svg)

## Trazabilidad del listado

Las solicitudes se consolidan en una línea y se conserva una relación con cada aporte. Así se puede reconstruir cuál área pidió cada cantidad.

![Doce unidades del Aula de ciencias y veinticuatro del Taller ambiental forman un artículo de treinta y seis.](trazabilidad.svg)

## Homologación de precios

El servidor compara precios por la misma unidad. En este ejercicio, la caja de 12 se convierte en un precio por unidad. Se conservaron el importe de origen y el valor calculado.

![Comparación por unidad antes y después de la exclusión de una oferta.](homologacion.svg)

## Revisión de una alerta

El motor señala una oferta atípica. La evaluadora puede mantenerla o excluirla del promedio. La exclusión se registra y cambia el conjunto de ofertas válidas.

![Ramas para mantener o excluir una oferta tras su revisión.](decision.svg)

## Generación documental

El generador usa el proceso, su listado y la comparación para producir el borrador de estudios previos y los anexos. El cuadro comparativo conserva el nombre ficticio del proveedor excluido y lo señala en la columna de fuentes.

![Generación del borrador Word y de los dos anexos Excel.](entrega.svg)

## Cálculo y asistencia

El cálculo sigue las reglas implementadas en PHP. El proyecto contempla asistencia opcional para extraer información y elaborar texto. Durante la demostración se deshabilitaron las conexiones con proveedores externos.

![Separación entre resultados calculados y sugerencias de texto.](asistencia.svg)

[Revisar las decisiones](../decisiones.md) · [Volver a SOFI](../README.md)
