<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/portada-oscuro.png">
  <img src="assets/portada-claro.png" width="100%" alt="SOFI · Sistema de Optimización y Formulación de Insumos. Un vaso de precipitados junto a un cuadro comparativo.">
</picture>

<h1 align="center">¿Cómo comparas una caja de 12 con una oferta por unidad?</h1>

<p align="center">SOFI apoya al equipo que prepara estudios previos para adquirir materiales de formación. Recibe listados de distintas áreas, consolida insumos y lleva las cotizaciones a una unidad común antes de generar el borrador y sus anexos.</p>

<p align="center"><a href="galeria/README.md">8 capturas</a> &nbsp; · &nbsp; <a href="arquitectura/README.md">7 diagramas</a> &nbsp; · &nbsp; <a href="decisiones.md">Decisiones técnicas</a> &nbsp; · &nbsp; <a href="validacion.md">Pruebas e investigación</a></p>

![Pantalla de homologación de SOFI con tres ofertas comparables y una alerta de precio atípico.](galeria/alerta.png)

*Demostración local. Los proveedores, las cantidades y los importes pertenecen a un caso ficticio.*

## Del trazo al código

El Aula de ciencias solicita **12 vasos de precipitados de 250 mL** y el Taller ambiental pide **24**. SOFI consolida los dos aportes en un artículo de 36 unidades, conserva su origen y muestra el código UNSPSC para revisión.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/boceto-oscuro.png">
  <img src="assets/boceto-claro.png" width="100%" alt="Boceto del recorrido de SOFI. Consolidar, cotizar, comparar y documentar.">
</picture>

Una oferta de **142.800 COP por caja de 12** equivale a **11.900 COP por unidad**. Esa conversión permite compararla con dos ofertas unitarias de **12.100 COP** y **30.000 COP**. Los tres valores del ejemplo se compararon con IVA incluido.

## El importe baja y la cobertura también

SOFI señala la oferta de **30.000 COP**. La evaluadora la revisa y la excluye del promedio. El importe calculado para las 36 unidades pasa de **648.000 COP** a **432.000 COP** y quedan dos ofertas válidas. El aplicativo muestra **cobertura parcial** y la oferta excluida sigue registrada en el comparativo.

![SOFI muestra el importe recalculado y la cobertura parcial tras excluir la oferta atípica.](galeria/ajuste.png)

[Recorrer las ocho capturas](galeria/README.md) · [Ver la pantalla móvil](galeria/README.md#vista-m%C3%B3vil)

## Implementación

**Mi aporte.** Diseñé la arquitectura funcional y lideré el desarrollo técnico de SOFI con el Equipo PREVIOS del Centro de Formación Minero Ambiental, en El Bagre, Antioquia.

**Tecnologías.** JavaScript, Tailwind CSS, API REST en PHP, PDO y MySQL o MariaDB. El servidor calcula la comparación con BCMath y genera archivos Word y Excel en formato Open XML. La asistencia para lectura y redacción se configura por separado.

![El navegador presenta la interfaz y la API PHP gestiona la lógica, la base de datos y los archivos.](arquitectura/componentes.svg)

[Ver arquitectura](arquitectura/README.md) · [Leer decisiones técnicas](decisiones.md) · [Consultar pruebas e investigación](validacion.md)

**Alcance.** El caso de estudio documenta una ejecución local con datos de prueba. El código fuente de SOFI se conserva en su repositorio privado. Los importes y los documentos del ejemplo se generaron para esta demostración.

---

<p align="center">
  <a href="https://github.com/FARGOZ"><img src="assets/fargoz.jpg" width="72" height="72" alt="Firma de FARGOZ"></a>
</p>
<p align="center">
  <strong>Farley Giovanni González Londoño</strong><br>
  Ingeniería de sistemas y diseño gráfico · Colombia<br>
  <a href="https://github.com/FARGOZ">GitHub</a> &nbsp; · &nbsp; <a href="https://www.linkedin.com/in/fargoz/">LinkedIn</a> &nbsp; · &nbsp; <a href="https://www.behance.net/FARGOZ">Behance</a>
</p>
