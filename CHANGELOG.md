# Historial de cambios

Lo nuevo de cada versión de Affluence, de la más reciente a la más antigua.

## 0.3.8 · 26 de diciembre de 2026

### Correcciones
- **Descargas:** si el SAT contesta vacío por error, Affluence ya no lo toma como cero CFDI. Vuelve a preguntar y, si el SAT no responde, te dice qué días faltan.

## 0.3.7 · 26 de diciembre de 2026

### Mejoras
- **Ver en grande:** las gráficas, las tablas recortadas y las rutinas se abren al frente con todo su detalle. En CFDI por mes ves también la tabla mes por mes.
- **Rutinas a tu medida:** una para todos los clientes, otra para un grupo y otra para uno solo, cada una con su propia configuración.
- **Rutinas que explican:** si algo falla, la rutina dice por qué y qué hacer.
- **Reportes con varios clientes:** si uno falla, los demás salen. El aviso dice cuál falló y qué reportes quedaron sin CFDI.
- **Ayuda nueva:** guías cortas, con los nombres de los botones tal como los ves en el programa.
- **Revisión más clara:** dos hallazgos sobre CFDI relacionados ahora dicen qué pasa en palabras sencillas.

### Correcciones
- **Emitidos de un año completo:** al descargar un periodo de casi un año o más, podían faltar todos los CFDI emitidos sin que Affluence avisara. Ya los trae. Si descargaste un periodo así, vuelve a descargarlo para completar tus emitidos.
- **Rutinas de descarga:** si el SAT dejaba días pendientes, podían no pedirse después. Ahora se vuelven a pedir hasta completarlos.
- **Dos rutinas el mismo día:** ya corren las dos; antes la segunda no corría y no avisaba.
- **Rutinas al momento:** la pantalla se actualiza sola cuando una rutina corre.
- **Clientes:** al seleccionar varios, la lista ya no se mueve.
- **Rutinas en pausa:** editar una ya no la reanuda.
- **Respaldo diario:** pausar las rutinas ya no lo detiene.
- **Descargas:** si algún CFDI se baja y no se puede guardar, ahora te avisa cuántos fueron. Antes la descarga parecía completa.
- **Historial de descargas:** la cantidad de CFDI ya incluye los que tenías desde antes.

## 0.3.6 · 26 de diciembre de 2026

### Mejoras
- **Ves en qué va cada cliente:** durante la descarga, un símbolo muestra el avance y cambia al terminar, esperar o fallar. Los renglones ya no se apagan mientras trabajan.
- **Reportes más rápidos:** salen de la información que Affluence ya guardó, sin volver a abrir cada archivo.
- **Un buscador para todo:** escribe una acción, un cliente o un folio en la barra de arriba y ve directo.
- **Primeros pasos:** al empezar, Inicio te dice qué sigue hasta sacar tu primer reporte.
- **Deshacer:** si archivas un cliente o cambias un grupo por error, regrésalo con un clic o con Ctrl+Z.
- **El avance va contigo:** un aviso muestra cómo va la descarga aunque cambies de pantalla.
- **Nada se queda escondido:** si un CFDI trae un dato que Affluence no conoce, Revisión te lo dice.
- **Copia antes de actualizar:** Affluence guarda una copia de tu información antes de cambiarla a una versión nueva, y la retira a los 30 días.
- **Catálogos del SAT al día:** Carta Porte y Comercio Exterior.
- **Del aviso a su renglón:** al abrir un aviso, Affluence te lleva al cliente o a la descarga y lo resalta.
- **Rutinas:** si una no se pudo guardar o leer, ahora te dice por qué.
- **Botones más claros:** las listas se marcan igual en todas las pantallas, y se quitaron los botones que repetían a otro.
- **Avisos que no estorban:** ya no tapan los botones de una ventana abierta ni repiten lo que la pantalla ya dice.

### Correcciones
- **Órdenes que a veces no salían:** al generar un reporte, descargar o respaldar podía aparecer "Affluence no está disponible" sin motivo. Ya no ocurre.
- **Respaldos grandes:** restaurarlos ya no se corta a los pocos segundos. Eliminar a un cliente con muchos CFDI, tampoco.
- **Conteo de CFDI en los reportes:** con un archivo por reporte, el aviso contaba el mismo CFDI varias veces. Los reportes estaban bien.
- **Lista 69-B completa:** el reporte también revisa a los proveedores que solo aparecen en la DIOT.
- **Contraseñas del equipo:** un gerente ya no puede restablecer la de un auxiliar que tiene más permisos que él.
- **Respaldos:** el espacio libre se revisa en el disco donde se guarda el respaldo.
- **Facturas en dólares pagadas en pesos (complemento de pago 1.0, 2023 y anteriores):** ahora usan el tipo de cambio del complemento. Si revisas esos años, vuelve a generar el reporte.
- **Excel de la DIOT:** cada pago cuenta en el mes en que se pagó, aunque su complemento se haya emitido en otro mes. Si sacaste una DIOT con una versión anterior, vuelve a generarla y compárala.
- **Complementos de pago que no entraban:** los que traían en blanco el número de operación ahora se importan. Si te faltaba alguno, vuelve a importarlo.
- **Descripciones muy largas:** una factura con un concepto de más de mil letras ya no se rechaza.

## 0.3.5 · 24 de diciembre de 2026

### Mejoras
- **Descargas más rápidas cuando el SAT falla:** si el SAT no responde al entrar, Affluence vuelve a intentar cada 5 a 10 segundos y te dice cuánto falta. Antes podía esperar varios minutos.
- **Un cliente atorado ya no detiene a los demás:** mientras uno espera al SAT, los otros siguen descargando.
- **Detener es inmediato:** el botón Detener responde al instante, aunque el SAT no haya contestado.
- **Retenciones listas antes:** Affluence revisa más seguido si el SAT ya las preparó.
- La constancia, la opinión de cumplimiento y la vigencia también esperan menos cuando el SAT no contesta.

### Correcciones
- Al detener una descarga, ya no aparece como "Falló".

## 0.3.4 · 24 de diciembre de 2026

### Mejoras
- Mejoras internas en saldos, vigencia y listas del SAT. Tu forma de trabajar no cambia.

## 0.3.3 · 24 de diciembre de 2026

### Nuevo
- **Avisos por cliente:** en Clientes, una etiqueta te dice cuántos avisos tiene cada cliente, con el color del más importante. Al tocarla ves el detalle: proveedores en la lista 69-B (presuntos o definitivos) y CFDI cancelados desde la última vez que los viste. Cada aviso tiene su acción: ver los CFDI, marcar visto o marcar revisado con una nota. Si un proveedor revisado pasa de presunto a definitivo, el aviso vuelve. La ficha del cliente muestra la misma lista e Inicio el total de avisos sin ver.
- **La e.firma se comprueba con el SAT al darla de alta:** antes de guardarla, Affluence confirma con el SAT que la e.firma es válida y no está revocada. Si el SAT la rechaza, no se guarda y te dice por qué. Si el SAT no responde, se guarda y se confirma en cuanto haya conexión.
- **La CIEC se comprueba con el SAT al darla de alta:** escribes el captcha del SAT ahí mismo y la CIEC solo se guarda si el SAT la acepta.

### Mejoras
- La columna "CFDI del mes" de Clientes deja su lugar a los avisos.
- Con la e.firma, el aviso del alta explica que la descarga automática es con rutinas, a la hora que elijas, mientras la computadora esté encendida.
- Inicio sin clientes muestra un solo botón para agregar el primero.

### Correcciones
- Un solo Tab pasa al siguiente campo en las pantallas de cuenta.
- El icono de la ventana y de la barra de tareas se ve nítido en Windows.
- Bienvenida, crear cuenta, inicio de sesión y recuperar cuenta se ven nítidas en cualquier tamaño de ventana.

## 0.3.2 · 23 de diciembre de 2026

### Correcciones
- **Abre en computadoras con video antiguo:** en algunas computadoras con tarjeta de video antigua o sin su controlador, Affluence se cerraba al abrir sin mostrar nada. Ahora, si la tarjeta de video no alcanza, Affluence abre de todos modos y dibuja la ventana sin ella. Si aun así no pudiera abrir, muestra un aviso con el correo de soporte en lugar de cerrarse en silencio.

## 0.3.1 · 22 de diciembre de 2026

### Nuevo
- **Tema Negro:** un tema oscuro de negro puro para pantallas OLED. Affluence abre ya con tu tema, sin destello.
- **Constancia y opinión con la CIEC:** los clientes sin e.firma también pueden descargar su constancia de situación fiscal y su opinión de cumplimiento. Affluence te muestra el captcha del SAT antes de empezar.
- **CFDI en proceso de cancelación:** aparecen aparte de los vigentes, con su propio filtro.
- **Cancelaciones nuevas en Inicio:** Inicio avisa cuántos CFDI se cancelaron desde ayer, cuántos son emitidos y cuántos recibidos, con un botón para verlos.
- **Filtros de descarga:** en Descargas, en Opciones avanzadas, puedes bajar solo los CFDI de un complemento (como Nómina o Pagos), de un RFC emisor o receptor o a cuenta de terceros.
- **Mes anterior:** un botón junto a las fechas en Descargas, Revisión y Reportes elige el mes pasado completo.
- **Catálogos del SAT:** en Configuración puedes ver, buscar y exportar a Excel los catálogos que usa Affluence.
- **Verificar un archivo:** en Reportes > Generados compruebas si un archivo es idéntico al reporte, expediente o PDF que entregaste.
- **Lista 69-B al día:** un botón en Configuración la actualiza sola, sin esperar a los demás catálogos.
- **Aviso de poco disco:** eliges en Configuración con cuántos GB libres te avisa Inicio.
- **Quitar la CIEC de un cliente:** desde Más acciones en su ficha, con confirmación.

### Mejoras
- **Descargas más rápidas:** mientras Affluence guarda un lote de CFDI ya está bajando el siguiente, y cada cliente baja hasta 8 XML a la vez.
- **Revisión se actualiza sola:** los hallazgos se recalculan solo en el periodo que cambió, y la pantalla dice cuándo se calcularon.
- **Excel más rápido:** los reportes se arman y se guardan en menos tiempo y ocupan menos espacio.
- **Animaciones del sistema:** si apagas las animaciones en Windows, Affluence también las apaga.
- **Teclado y lectores de pantalla:** filtros, casillas, pestañas y diálogos se usan con el teclado; los diálogos se cierran con Esc.
- **Confirmaciones:** Affluence pregunta antes de eliminar grupos o detener una descarga.
- **Sesión del SAT:** al terminar la descarga de cada cliente, Affluence cierra su sesión en el portal del SAT.

### Correcciones
- **Textos centrados:** los textos de botones, etiquetas y renglones ya no quedan pegados arriba.
- **Hueco en Inicio:** en ventanas muy altas ya no queda un espacio vacío.
- **Estructura por revisar:** respeta el periodo que elegiste.
- **Contraste:** el texto secundario del tema claro se lee mejor.
- **Intervalo de vigencia:** el botón Guardar ya guarda el intervalo.
- **Sin clientes:** el selector dice "Sin clientes" cuando todavía no hay ninguno.
- **SAT saturado:** si el SAT no muestra la página de la e.firma, Affluence reintenta y avisa que el SAT no responde, en lugar de decir que rechazó tu e.firma.
- **Inicio al abrir:** muestra los números de los clientes que elegiste arriba desde el primer momento.
- **Aviso de poco disco:** el valor propuesto es un número entero de GB.
- **Lista 69-B:** Configuración ya no la marca sin descargar cuando está al día, y los catálogos del artículo 69 y Retenciones 2.0 tienen su nombre.
- **Visor de catálogos:** ya no muestra columnas vacías.

### Seguridad
- **Eliminar un cliente pide la contraseña de tu cuenta**, con el mismo bloqueo por intentos que exportar una e.firma.
- **Después de la beta, el plan Gratis también se activa con tu cuenta.** Sin activar puedes consultar, generar reportes y exportar, pero no descargar, importar ni revisar el estatus en el SAT.

### Términos
- Correo de contacto y soporte: contacto@affluence.com.mx.
- Términos y Aviso de privacidad versión 2026-12-22: cambio de computadora hasta 3 veces por año en los planes de pago y 2 en el plan Gratis.

## 0.3.0 · 22 de diciembre de 2026

### Nuevo
- **Mi licencia:** una pantalla nueva para activar Affluence con tu cuenta de Google, ver tu plan, los RFC que ocupa y cuándo vence. Desde ahí eliges y pagas tu plan con Mercado Pago, en un solo pago o a meses con intereses.
- **Plan Gratis para siempre:** eliges un RFC una sola vez y ese RFC conserva todas las funciones sin pagar. Con un plan de pago trabajas más RFC según el plan.
- **Precio Fundador:** quien pague el plan anual a más tardar el 15 de enero de 2027 conserva cerca de 40 % de descuento mientras siga renovando.
- **Si dejas de pagar:** tienes 18 días naturales de gracia y después pasas al plan Gratis. Tu RFC elegido sigue completo; en los demás puedes consultar, generar reportes y exportar lo que ya tienes, sin descargar nuevos.
- **Código de verificación al activar:** el mismo código aparece en Affluence y en la página, para confirmar que activas tu propio equipo.

### Mejoras
- **Revisión de vigencia más rápida:** después de descargar solo se consultan en el SAT los CFDI nuevos y los que no se revisaron en los últimos 7 días.
- **Textos más claros:** pantallas, errores y guías usan los mismos términos en toda la aplicación.
- **Ficha del cliente:** los datos largos bajan de renglón en vez de cortarse.

### Correcciones
- **Ñ en el nombre:** los certificados con Ñ en el nombre del titular se leen bien.
- **Ventanas sobre la pantalla:** abrir un formulario, como Agregar cliente, ya no angosta la pantalla de atrás en monitores anchos.
- **Reintentos al descargar:** el aviso respeta el tope de reintentos.

### Términos
- Esta versión incluye los Términos de licencia y pago y el Aviso de privacidad. Puedes leerlos en affluence.com.mx/terminos y affluence.com.mx/privacidad.

## 0.2.15 · 13 de diciembre de 2026

### Correcciones
- **Importes del tablero:** los totales, el IVA, los saldos por cobrar y por pagar, la gráfica y la lista de pendientes del tablero del cliente se muestran con signo de pesos y separador de miles ($92,368.91), igual que el resto de Affluence.
- **Icono de la bandeja:** junto al reloj de Windows ya aparece el logo actual de Affluence en lugar del icono provisional.

## 0.2.14 · 13 de diciembre de 2026

### Mejoras
- **Tablero del cliente mucho más rápido:** ahora se calcula directo de la base de datos, sin volver a leer los XML. Con clientes reales abre de 7 a 23 veces más rápido la primera vez después de encender la computadora, y los números son los mismos al centavo. Siempre refleja lo último importado.
- **Sin "tardó demasiado en responder":** el tablero de un cliente grande ya no se corta por tiempo de espera.
- **Inicio que se acomoda a la ventana:** en pantallas anchas usa dos columnas y en ventanas angostas Descargas muestra solo lo esencial. Ya no se ve aplastado.
- **Carga más clara:** mientras el tablero se prepara se muestra su silueta en lugar de una pantalla vacía.
- **Catálogos del SAT con menos memoria:** al actualizarlos, el libro de Excel del SAT (unos 49 MB) ya no se duplica en memoria mientras se lee. Ayuda en computadoras con poca RAM.

## 0.2.13 · 12 de diciembre de 2026

### Nuevo
- **Listado 69 del SAT:** además de la lista 69-B, Affluence descarga las seis listas del artículo 69 (CSD sin efectos, no localizados, sentencias, firmes, exigibles y cancelados). Los reportes y la revisión marcan al emisor o receptor que aparezca en alguna, con la fecha de publicación.
- **Comercio Exterior 1.1:** los CFDI con este complemento se leen completos.
- **PDF en escala de grises:** en Configuración > General, un interruptor deja barras y encabezados en gris para imprimir en blanco y negro, con tinta o láser. Aplica a los PDF que se generen desde ese momento.

### Mejoras
- **PDF con los colores de Affluence:** barras en verde azulado y encabezados de tabla en verde agua.
- **PDF más claro y compacto:** encabezados de conceptos centrados, impuestos de cada concepto sin encimarse y los conceptos ya no se parten entre dos hojas (salvo uno tan largo que no cabe en una).
- **Factura global:** el PDF muestra la Información Global (periodicidad, meses y año).
- **Textos largos en el PDF:** un RFC, folio, nombre o descripción sin espacios se parte dentro de su casilla en lugar de encimarse o salirse de la hoja. Los encabezados de todas las tablas van centrados y los conceptos llevan un poco más de aire entre sí. Los datos del emisor y del receptor y la cantidad con su unidad tienen más espacio entre renglones.
- **Acentos rotos en el PDF:** los nombres y descripciones que el sistema del emisor guardó con acentos o comillas mal codificados se imprimen bien.
- **Búsqueda más rápida:** con 300 mil CFDI, la primera página sale en 1.9 segundos (antes 3.8) y las siguientes páginas al instante.
- **Excel más rápido:** en computadoras de 4 núcleos o más, el reporte se arma hasta 12 % más rápido.
- **CFDI que antes no se podían leer:** un complemento de versión que Affluence no conoce, un monto con más de 6 decimales o un concepto 4.0 sin ObjetoImp ya no dejan fuera el CFDI. Se lee y se anota un aviso. También se leen los CFDI con Carta Porte 3.0.
- **IVA sin tasa:** en todos los reportes va en su propia columna y con aviso.

### Correcciones
- **Lista 69-B:** se descarga de la nueva dirección del SAT en Datos abiertos. La anterior dejó de actualizarse en diciembre de 2025.
- **Reparto proporcional de montos:** el IVA reconstruido de un abono de Pagos 1.0 sin desglose de impuestos y el reparto de una nota de crédito entre varias facturas salían con cifras equivocadas desde la 0.2.11. Ya salen bien. Si generaste reportes con esos casos en la 0.2.11 o la 0.2.12, vuelve a generarlos.
- **Constancia de situación fiscal:** la descarga vuelve a funcionar.
- **PDF de los CFDI:** la tabla de impuestos de cada concepto ya no se encima con el texto del concepto ni con el siguiente.
- **Reportes con un REP de montos imposibles:** el reporte ya no se detiene; ese abono sale solo con su total y un aviso.
- **Avisos de los reportes:** el conteo de CFDI con IVA sin tasa ya no incluye los cancelados.
- **Conciliación con moneda extranjera:** una factura PUE ya pagada mostraba en "Saldo MXN" su total. Ahora muestra cero, igual que su saldo y su estatus.
- **Catálogos del SAT "Atrasado":** cuando el SAT no cambiaba un catálogo, Inicio lo marcaba atrasado aunque Affluence lo revisara cada día. Ahora cada revisión cuenta.
- **Conciliación:** "Método de pago" muestra la descripción del catálogo ("PUE - Pago en una sola exhibición"), como la hoja GENERAL.

### Seguridad
- Las contraseñas de Affluence se guardan con un cifrado más resistente. Se actualiza solo la próxima vez que cada usuario inicia sesión.
- El inicio de sesión ya no revela qué usuarios existen.
- Al cambiar o quitar la CIEC de un cliente, la anterior se borra y su espacio en la base y en su diario se llena de ceros.
- Muchos intentos de inicio de sesión al mismo tiempo ya no pueden acaparar la memoria de la computadora.
- Ver las contraseñas guardadas en la bóveda solo lo puede hacer un administrador.
- Las actualizaciones se revisan contra una firma con fecha y número de publicación, y se instala una copia verificada del instalador.
- Si el reloj de la computadora está atrasado, las actualizaciones siguen llegando.
- La e.firma y la llave de la bóveda se borran de la memoria en cuanto dejan de usarse.
- Affluence solo se conecta a las direcciones oficiales del SAT.

## 0.2.12 · 7 de diciembre de 2026

### Nuevo
- **Tablero del cliente en Inicio:** elige un cliente y un mes o un año, y ve lo emitido, lo recibido, el IVA estimado y lo que queda por cobrar y por pagar, con su gráfica. Affluence recuerda el último cliente que elegiste. Al pulsar Por cobrar o Por pagar se abre la lista de facturas pendientes.
- **IVA estimado por flujo:** las facturas PUE cuentan en su mes. De las PPD solo cuenta lo que traen sus complementos de pago, en el mes de cada pago, aunque sean abonos parciales. Los CFDI cancelados no cuentan.

### Mejoras
- **Búsqueda:** encuentra con o sin acentos ("papeleria" encuentra "PAPELERÍA") y también busca en la descripción de los conceptos y en la clave de producto o servicio. Responde más rápido y ocupa menos espacio. La primera vez que abras esta versión, el índice se arma de nuevo solo.
- **DIOT:** avisa cuando incluye CFDI que nunca se consultaron en el SAT o que el SAT no encontró.
- **Descargas:** si la e.firma del cliente está vencida y tiene CIEC, la descarga usa la CIEC. La descarga masiva ocupa menos memoria.

### Correcciones
- **DIOT sin cancelados:** ya no suma facturas PUE canceladas, complementos de pago cancelados ni pagos a facturas canceladas. "En proceso de cancelación" sigue contando como vigente.
- **"No consultado":** un CFDI que nunca se consultó en el SAT ya no aparece como Vigente en los reportes.
- **Ficha del cliente:** muestra la e.firma vencida.
- **Descargas:** ya no se quedan girando cuando el SAT deja de responder.
- **Importar:** acepta ZIP con carpetas adentro.

### Seguridad
- La contraseña CIEC y el permiso de acceso del SAT se borran de la memoria al terminar y nunca se escriben en los registros.
- Los catálogos del SAT y la lista 69-B que se descargan se revisan antes de usarse. Si llegan incompletos, se conserva la versión anterior.
- Se actualizó la librería que lee archivos de Excel por un aviso de seguridad.

## 0.2.11 · 30 de noviembre de 2026

### Correcciones
- **Iconos completos:** el signo de interrogación de Ayuda y el signo de admiración de los avisos ya muestran su punto.
- **CFDI con todos los clientes:** la tabla cabe completa en la ventana, sin desplazarse a la derecha. Los nombres del emisor y del receptor se leen enteros y, si son muy largos, terminan en "…". Cuando la ventana es chica, el RFC del emisor y del receptor se consulta en el detalle del CFDI.
- **Configuración, Usuarios:** la columna "Último acceso" se ve completa y los interruptores de permisos conservan su margen.
- **Descargas, Historial:** la flecha para abrir el desglose de una descarga es más clara y queda alineada con la fecha.

## 0.2.10 · 29 de noviembre de 2026

### Correcciones
- **La ficha del cliente ya no se corta a la derecha.** Los datos, la vigencia de la e.firma y los botones caben
  completos en su panel. Si un dato es largo, baja a un segundo renglón.
- **Ningún panel, tarjeta ni tabla se sale de su espacio**, desde una ventana de 1280 x 720 hasta pantallas
  de 2560 x 1440. Se revisaron todas las pantallas con nombres, razones sociales y cifras largas.
- **Certificados:** el renglón ya no es más ancho que la tabla y los nombres se ven completos.
- **Inicio:** el panel de la derecha conserva su margen en ventanas chicas.
- **Revisión:** las fechas con hora se ven completas en la columna Detectado.
- **Rutinas:** la lista de clientes de una rutina baja de renglón en vez de perder el "y 11 más".

### Por dentro
- Todos los anchos de paneles, fichas, formularios y columnas salen del sistema de diseño. Una revisión
  automática rechaza medidas sueltas y cualquier contenido que se salga de su panel.

## 0.2.9 · 28 de noviembre de 2026

### Nuevo
- **CFDI de Retenciones e Información de Pagos:** se descargan como un tipo más (emitidas y
  recibidas, con un solo botón), entran a la base, se consultan en CFDI con sus propias columnas
  y tienen su consulta de vigencia ante el SAT.
- **PDF de retenciones:** "Abrir PDF" genera, para toda retención (recibidas y emitidas), la
  constancia en un instante, con todos los datos del XML: dividendos, intereses, enajenación de acciones, pagos a extranjeros y plataformas
  tecnológicas, con las descripciones de los catálogos oficiales del SAT.
- **Grupos de clientes:** arma grupos y úsalos en el selector, en la búsqueda, en la Revisión y
  en las Rutinas (antes Automatizaciones).
- **Reportes con retenciones:** las retenciones de plataformas son una hoja más del reporte
  normal, con su resumen mensual.
- **Insignia Lista 69-B** en cada renglón de la búsqueda, según la otra parte.

### Mejoras
- **Abre más rápido:** el servicio arranca al mismo tiempo que la ventana y tus datos aparecen
  en menos de un segundo.
- **Pantalla de CFDI más completa:** muestra las dos partes, el IVA, el método de pago, la moneda
  y los hallazgos, y el pie suma el IVA exacto de todo lo filtrado.
- **Se adapta a ventanas chicas:** menú lateral plegable, columnas por prioridad y tablas
  completas desde 1280 x 720.
- **Configuración en cinco pestañas** y la pantalla de Inicio más sencilla.
- **Descargas más claras:** desglose por cliente en Descargar y renglón que se abre en el
  Historial.
- **Letras más nítidas en Windows.**
- **Aspecto más pulido:** esquinas más suaves, tarjetas con relieve que se elevan al pasar el ratón, sombras con el color de la marca, todos los botones responden al clic y más tablas muestran su silueta mientras cargan.
- **Catálogos del SAT de Retenciones 2.0** se actualizan solos, como los demás.

### Correcciones
- La ventana se vuelve a dibujar sola al regresar del reposo o al encender el monitor; ya no se queda en blanco.
- Exportar con un cliente sin CFDI en el filtro termina con aviso, no con error.

### Aviso de la beta
- La beta gratuita termina el **15 de enero de 2027**. Después, la app sigue abriendo en modo
  consulta: puedes ver y exportar todo lo que ya tienes. Los planes Fundador se anuncian en la
  página de Affluence.

## 0.2.8 · 18 de noviembre de 2026

### Nuevo
- **¿Olvidaste tu contraseña?** Si eres administrador, en la pantalla de acceso usa
  "Olvidé mi contraseña": con tu frase de recuperación, en la misma computadora, eliges una
  contraseña nueva. La cuenta se desbloquea y tus e.firmas siguen abriendo.
- **Descarga con CIEC:** los clientes sin e.firma ya se descargan con su RFC y contraseña CIEC.
  Los captchas se resuelven todos al inicio, uno tras otro, y después la descarga corre sola.
- **Exportar archivos:** en Operaciones, o desde CFDI con lo que tengas filtrado o marcado: solo
  los XML, solo los PDF o ambos, en la carpeta que elijas, sueltos o en un ZIP, con tu plantilla
  de nombres y carpetas.
- **Llevar el respaldo a otra computadora:** cada respaldo verificado se guarda como un solo
  archivo para abrirlo en otra computadora con "Restaurar desde un archivo…".

### Mejoras
- **Respaldos mucho más rápidos:** cada XML se guarda una sola vez; el respaldo diario solo agrega
  lo nuevo y cada respaldo se sigue restaurando completo. Tus respaldos anteriores se conservan.
- **Reportes de Excel muy grandes:** si una hoja pasa del límite de Excel (1,048,576 renglones),
  el reporte sale igual y te avisa qué hoja quedó cortada.

## 0.2.7 · 16 de noviembre de 2026

### Nuevo
- **Constancia de situación fiscal y opinión de cumplimiento:** en Descargas, la pestaña
  "Documentos del SAT" baja los dos documentos de tus clientes con su e.firma, guarda el historial
  y te dice si la opinión salió positiva o negativa. También se puede programar.
- **Navega entre comprobantes relacionados:** desde el detalle de una factura abres sus complementos
  de pago, notas de crédito o sustituciones, pasas de uno a otro con "Anterior" y "Siguiente" y
  vuelves con "Regresar". También con Alt + flecha izquierda y derecha.
- **Copia los folios fiscales relacionados con un clic,** todos juntos o uno por uno.
- **El recibo de nómina en pantalla:** periodo, días pagados, percepciones, deducciones, otros
  pagos, horas extra, incapacidades e impuestos retenidos, con cada clave traducida.
- **Impuestos de los pagos:** el detalle de un complemento de pago muestra sus totales y los
  impuestos trasladados y retenidos de cada pago.
- **Más datos de tus comprobantes:** residencia fiscal y registro tributario del receptor
  extranjero, números de pedimento y operaciones a cuenta de terceros. Lo que ya tenías descargado
  se completa solo al actualizar.
- **Factura global identificada** en el detalle, con su periodicidad, meses y año.
- **Exportar la e.firma de un cliente:** quien administra puede entregarle a su cliente la e.firma
  guardada en Affluence, después de confirmar su contraseña.
- **Pedimentos en el reporte por concepto:** una columna nueva, antes de la clave de producto.

### Mejoras
- **Reportes de Excel con las claves traducidas:** moneda, forma y método de pago, tipo de
  relación, objeto de impuesto y los datos de nómina salen con su clave y su descripción del
  catálogo del SAT.
- **El detalle muestra primero lo importante:** conceptos, impuestos y desgloses a la vista; los
  comprobantes relacionados salen cerrados y se abren con "Mostrar".
- **Respaldos verificados más a la vista:** el panel muestra cinco respaldos sin desplazarte.
- **Programaciones más claras:** cada una dice de quién es, y eliges cada cuántos días se vuelve a
  consultar la vigencia (de 1 a 30).
- Tablas del detalle con todas sus columnas y menos memoria al instalar los catálogos del SAT.

### Correcciones
- En los reportes de nómina, el estado ahora sale con su nombre y no con el país.

## 0.2.6 · 15 de noviembre de 2026

### Nuevo

- **Eliminar un cliente y entregarle lo suyo.** Antes de eliminar, exportas su expediente completo desde el mismo diálogo. Ya no hay que esperar el plazo de conservación: confirmas que entregaste la información, escribes el RFC y listo.
- **Consultar el estado ante el SAT de todos tus clientes a la vez**, desde la búsqueda general, con avance y botón para cancelar.
- **Modo de una sola persona.** Si trabajas solo, ya no ves usuarios, roles ni permisos. Si después compartes el equipo, enciendes "Varios usuarios en este equipo" en Configuración, Avanzado.
- **Resumen de descargas más claro.** Cada cliente muestra cuántos comprobantes son nuevos, cuántos ya tenías y cuántos están cancelados, con el desglose de emitidos y recibidos.
- **Programaciones de tu equipo.** Cada persona crea las suyas, y quien administra o gerencia puede verlas y ajustarlas cuando varias personas comparten el equipo.
- **Cada descarga actualiza el estado ante el SAT de todo el periodo.** Al terminar, Affluence vuelve a preguntar al SAT por los comprobantes nuevos y por los que ya tenías de ese periodo, y te dice cuántos siguen vigentes, cuántos están cancelados y cuántos cambiaron.
- **Marcar un hallazgo como revisado.** En Validación, los hallazgos que ya atendiste dejan de aparecer; con "Ver revisados" los vuelves a mostrar.

### Mejoras

- **Tablas que no recortan lo importante.** RFC, fechas, montos, conteos y estado se ven completos en Clientes, CFDI, Certificados, Usuarios, Validación, Folios repetidos, Bitácora, historial de descargas y Respaldos. Si la ventana es angosta, la tabla se desplaza hacia los lados.
- **La consulta que pides a mano siempre pregunta al SAT.** El botón "Consultar estado ante el SAT" ya no se salta comprobantes consultados hace poco.
- **Iconos del menú más grandes y claros**, ficha del cliente sin textos cortados e historial de respaldos completo.
- **"Acerca de Affluence" ahora sí habla de Affluence:** versión, qué hace y dónde se quedan tus datos.

- **Descargas más tranquilas con el SAT.** Affluence reparte un número limitado de conexiones entre todos tus clientes y baja el ritmo solo cuando el SAT se satura, para que tus descargas terminen sin que tengas que vigilarlas.
- **Menos distracciones mientras descargas.** La selección de clientes queda bloqueada con la nota "Descarga en curso", y el aviso de periodos largos aparece solo cuando la descarga ya lleva más de 20 minutos.
- **El aviso de que terminó la descarga se queda hasta que lo cierres.** Ya no se pierde si te levantaste un momento.
- **Más rapidez al consultar.** Más pantallas leen tu información sin esperar a que termine otra tarea, así que la búsqueda, el detalle y las listas responden con más soltura aunque haya una importación en marcha.
- **Actualizaciones con más respaldo.** El programa verifica las actualizaciones con una segunda llave de reserva, para que las versiones futuras lleguen aunque cambie la llave principal.
- **Guías de la Ayuda al día.** Nuevas secciones sobre qué hacer cuando el SAT se satura, cómo eliminar un cliente y cómo trabajar solo o en equipo.
- **Importar XML dice "ya existentes"** en lugar de "ya estaban", para nombrar mejor lo que ya tenías.

### Correcciones

- **Las ventanas "Acerca de" y "Licencias de terceros" ya no reaparecen** al cambiar de sección.
- **La consulta de vigencia por periodo incluye el último día** del rango.

- **Permisos más estrictos.** Se cerraron varios huecos para que cada persona vea y haga solo lo que le corresponde: un gerente ya no conserva alcance sobre clientes que se le quitaron, y las tareas visibles dependen de lo que cada quien puede hacer.
- **Sesión y bóveda más seguras.** Al cambiar tu contraseña, tus otras sesiones se cierran de verdad, y la e.firma solo se abre cuando la bóveda lo permite.
- **El alcance del gerente ya no crece solo** al asignar clientes a otras personas.
- **Un error en una lectura ya no detiene todo el programa.**

## 0.2.5 · 14 de noviembre de 2026

### Nuevo
- **Mantener sesión iniciada:** marca la casilla al entrar, elige 15, 20, 30 o 60 días y Affluence
  abre directo en ese equipo. Tu contraseña nunca se guarda; al cerrar sesión o cambiarla, el equipo
  te la vuelve a pedir.
- **Buscador en todos tus clientes:** la caja de la barra superior busca folio fiscal, RFC o nombre
  en todos los clientes que puedes ver. En CFDI eliges entre "Cliente activo" y "Todos".
- **Nombre y carpetas del expediente a tu gusto:** tú decides con qué datos se nombra cada XML y su
  PDF, y cómo se ordenan las carpetas (año, mes, emitidos o recibidos).
- **Descargas con avance por cliente:** cada cliente muestra su estado durante la descarga y el
  resumen final dice cuántos se completaron y cuántos quedaron pendientes por el SAT.
- **Reintentar pendientes:** vuelve a descargar solo los clientes y periodos que el SAT no entregó.
- **Almacenamiento por categoría** en Configuración: cuánto ocupan catálogos, descargas, PDF y
  reportes, y acceso directo a la carpeta "Mis archivos".

### Mejoras
- **Descargas más rápidas y firmes:** el doble de bajadas a la vez. Si el SAT rechaza el acceso de un
  cliente, la descarga sigue con los demás y ese cliente queda pendiente en lugar de perderse.
- El expediente incluye siempre su resumen, genera los PDF que falten y clasifica cada comprobante
  por su vigencia real.
- Los avisos dicen el RFC y el nombre del cliente, y su botón "Ver" abre el resultado.
- Las tarjetas e indicadores de Inicio llevan a su pantalla.
- Ayudas (i) en todas las pantallas, fechas con un solo formato y controles con el mismo estilo.
- Affluence limpia sola sus archivos internos viejos; tus XML, PDF y reportes no se tocan.

### Correcciones
- El expediente ya encuentra los PDF generados antes.
- Al borrar un cliente también se borran sus archivos exportados.

## 0.2.4 · 13 de noviembre de 2026

### Nuevo
- **Alta de cliente desde la e.firma:** al dar de alta un cliente, Affluence toma el RFC y el nombre
  del certificado y guarda la e.firma en el mismo paso.
- **PDF desde la pantalla CFDI:** botón PDF en cada renglón y "Generar PDF de seleccionados", por
  renglones marcados o por todos los resultados del filtro.
- Filtro **Todos, Emitidos o Recibidos** en CFDI.
- **Detalle del comprobante ordenado como la factura:** emisor y receptor lado a lado, claves con su
  descripción, conceptos siempre a la vista y botón Copiar en el folio fiscal y los RFC. Una factura
  a crédito lleva a sus complementos de pago, y el complemento a las facturas que paga.
- **Primeros pasos** en Inicio y pantalla **Ayuda** con guías y "Buscar actualizaciones".
- **Historial de reportes y expedientes**, con "Abrir archivo" y "Abrir carpeta".
- Gráfica de comprobantes por mes en Inicio.
- Cambio de la llave de la bóveda desde Configuración.

### Mejoras
- **Descargas más rápidas:** el listado del SAT se pide por mes completo en lugar de día por día.
  La sesión del SAT se reutiliza 10 minutos por cliente. Si un XML falla, se reintenta solo ese.
  Si el SAT se satura, la descarga hace una pausa y continúa.
- La barra de descarga dice en qué paso va ("Paso 1 de 3") y avanza por comprobante. Avisa cuando
  está reintentando con el SAT.
- Nombres de pantallas, reglas y avisos en lenguaje claro. Las reglas salen ordenadas por gravedad.
- Las tarjetas de Inicio llevan a su pantalla.
- Pantallas ajustadas para ventanas pequeñas: filtros y tablas ya no se cortan.
- Al cambiar tu contraseña se cierran las demás sesiones abiertas con tu usuario.
- Un gerente solo puede archivar sus clientes y los de sus auxiliares.
- Si un PDF por grupo, un expediente o una vista previa sale recortado por su tamaño, ahora lo avisa.

### Correcciones
- El selector desplegable no cambiaba de opción al elegirla.
- El IVA por concepto salía mal en algunos comprobantes.
- La descarga masiva fallaba con archivos de más de 10 MB.
- El respaldo fallaba con bases de más de 4 GB.
- Los catálogos solo se aceptan de los servidores del SAT.

## 0.2.3 · 3 de noviembre de 2026

### Nuevo
- El selector de cliente de la barra superior abre una lista para cambiar de cliente ahí mismo,
  con buscador cuando hay más de 8 clientes y la opción "Ver todos los clientes".
- Al cerrar la ventana, Affluence se queda en la bandeja de Windows, junto al reloj. Desde su
  ícono puedes volver a abrirlo, "Salir de Affluence" (las descargas y tareas programadas siguen)
  o "Salir y detener el servicio".

### Correcciones
- Elegir un cliente en la pantalla Clientes no lo dejaba como cliente activo.
- Validación se quedaba con el primer cliente aunque eligieras otro.
- En periodos largos, si el SAT rechazaba la conexión al iniciar sesión, se perdía un tramo entero
  de años. Ahora el inicio de sesión se reintenta antes de darlo por perdido.
- Al detener la verificación de vigencia ya no se pierde la respuesta que el SAT acababa de dar.

## 0.2.2 · 3 de noviembre de 2026

### Nuevo
- Todas las descargas van por el portal del SAT con la e.firma, para cualquier periodo, incluso
  varios años de una vez. El servicio de descarga masiva del SAT ya no se usa: tardaba días y sus
  solicitudes caducaban.

### Mejoras
- **Una descarga nunca parece completa si falta algo.** Si el SAT no deja revisar algún día o algún
  XML no baja después de 3 intentos, la descarga dice "quedó incompleta" con las fechas exactas y
  cuántos XML faltan. Lo que sí bajó queda guardado.
- Si no se pudo bajar nada por una sola causa (sin internet, conexión segura bloqueada, SAT sin
  responder), el aviso nombra esa causa y su código de soporte.
- La revisión del portal reintenta sola cada día que falla y sigue con los demás.
- La verificación de vigencia en el SAT es hasta 6 veces más rápida (4 consultas a la vez) y
  reintenta sola antes de marcar un comprobante como "sin respuesta".
- Pantallas, diálogos y letras más nítidos en Windows.

### Correcciones
- En "Cambiar mi contraseña" el texto del pie empujaba fuera los botones Cancelar y Cambiar
  contraseña.

## 0.2.1 · 3 de noviembre de 2026

### Nuevo
- Actualización automática: Affluence avisa cuando hay una versión nueva y, al aceptar, hace un
  respaldo, instala y se vuelve a abrir. Cada actualización va firmada y se comprueba antes de
  instalarse.

### Mejoras
- Los respaldos viejos se limpian solos: se conservan los de los últimos 7 días, 4 semanas y 6
  meses, nunca menos de 2 verificados.
- Si al restaurar un respaldo falta algún archivo, se ve en Configuración.
- Los XML se guardan exactamente como los entrega el SAT, byte por byte.

## 0.2.0

Primera versión de la beta.
