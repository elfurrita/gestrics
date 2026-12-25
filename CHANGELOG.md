# Changelog

Las novedades importantes de Gestrics, versión a versión.

El versionado es [semántico](https://semver.org/lang/es/).

Versión en inglés: [CHANGELOG.en.md](CHANGELOG.en.md)

---

## [1.1.3] — 2026-12-26

- **Un tarifario de coincidencias CAT por cliente**, en vez de uno solo.
- **La rectificativa corrige todo el documento**: importes, impuestos, datos del cliente y tus datos.
- **La factura original se puede volver a descargar** después de rectificarla.
- **La factura emitida desde Francia lleva las menciones** que pide allí la norma.
- **Antes de restaurar una copia**, la aplicación compara su contenido con lo que tienes y guarda una copia de lo actual.
- **La factura, a dos columnas**: tus datos a la izquierda y los del cliente a la derecha.
- **En la exportación contable, la rectificativa va por diferencias**, y cada columna suma la cifra del periodo.
- **El IVA también en euros al facturar en otra moneda**: escribes el tipo de cambio y la factura lleva el importe.
- **Con el perfil fiscal España, el IVA y la retención salen de la ley**: la ficha del cliente dice si es empresa o particular, su territorio y si su número de IVA está comprobado en VIES, y la factura propone los tipos y la mención que tocan, incluida la exención de la traducción de obras literarias, científicas o artísticas.
- **Vista previa de la factura y de la rectificativa** antes de emitirlas: el PDF exacto, con la marca de borrador, antes de que tenga número.
- **El presupuesto a un particular lleva el IVA y el total** con el perfil fiscal España, en el PDF y en el correo.
- **Aviso de factura electrónica obligatoria en 16 países más**, entre ellos Bélgica, Croacia, Noruega y Eslovaquia.
- **Aviso si los cambios no se están guardando** en el disco. Y si la base de datos está dañada, la aplicación la repara o, si no se puede, te deja apartarla y restaurar tu copia.
- **La contraseña del correo solo viaja cifrada**: si el servidor no ofrece una conexión segura, Gestrics no la envía y te avisa.
- **El motor de la aplicación, al día** con los parches de seguridad. En Mac hace falta macOS 13 o posterior.

## [1.1.2] — 2026-10-28

- **Ingreso por hora por cliente** en Métricas, y cronómetro en todos los encargos.
- **Notas con fecha en el historial del contacto**, que el buscador también encuentra.
- **Proyectos a precio cerrado**, para lo que no se cobra por palabras ni por horas.
- **Rectificar el importe de una factura, o anularla.**
- **La factura nueva propone las condiciones de la anterior** al mismo cliente.
- **Avisos al emitir** cuando el IVA, o su ausencia, no encaja con el país del cliente.
- **Un solo recordatorio para todas las facturas vencidas** de un cliente.
- **Gastos con los datos de la factura del proveedor** y exportación contable también en Excel.
- **Hora en el plazo de entrega.**
- **Email de facturación** en la ficha del contacto y **referencia de pedido (PO)** en la factura.
- **Restaurar una copia desde la bienvenida**, al estrenar ordenador.

## [1.1.1] — 2026-10-03

- **Importación de los análisis de memoQ y de Wordfast Pro.**
- **Los términos de pago se escriben una vez** y salen en el PDF de la factura.

## [1.1.0] — 2026-09-21

- **Periodo de prueba de 14 días**, sin clave y sin tarjeta.
- **Gestrics para Mac**, con Apple Silicon o Intel.
- **Envío de entregables y de facturas** desde la propia ficha del proyecto.
- **Gráficos en Métricas** y moneda principal elegible.
- **Aviso de versión nueva.**
- **Renovación visual completa.**

## [1.0.0] — 2026-08-09

- **Prospección**: contactos, plantillas de correo, envío por lotes, estado e historial.
- **Proyectos**: tarifas, análisis CAT, control de horas, entregables y glosario por cliente.
- **Facturación**: IVA y retención, PDF propio, libro de asientos encadenado, rectificativas, perfiles fiscales por país y enlaces de pago con Stripe.
- **Métricas** de ingresos, gastos y clientes.
- **Copias de seguridad** completas, y contactos en CSV, TSV, Excel y ODS.

[1.1.0]: https://github.com/elfurrita/gestrics/releases/tag/v1.1.0
[1.0.0]: https://github.com/elfurrita/gestrics/releases/tag/v1.0.0
