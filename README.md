# Fish Audio es confiable: ¿puedes usarlo para trabajos comerciales, qué pasa con tus grabaciones y cuánto cuesta de verdad? (planes, límites y una prueba de 15 minutos)

Para publicar narraciones con tu propia voz y tus propios guiones en un plan de pago, Fish Audio es confiable. Para clonar voces de clientes, subir material confidencial o procesar datos regulados, no lo es. Los Términos de Uso marcan la diferencia entre ambos casos, y conviene leerlos antes de montar un proyecto encima del servicio.

El plan que cubre a la mayoría de creadores individuales es **Plus: 15 dólares al mes, o 132 al año (11 al mes)**, con 250.000 créditos mensuales que la propia página de planes traduce en unas 200 minutos de audio y uso comercial incluido. Si tu canal o tu tienda ya generan ingresos, ahí empieza la opción sensata. La versión gratuita, con 8.000 créditos, sirve para escuchar timbres y poco más.

> **Resumen para decidir rápido**
> - Publicas narración propia, con guion propio, y quieres monetizar → **Plus** ($15/mes; $132/año).
> - Necesitas asientos para un equipo o guiones de hasta 30.000 caracteres por tanda → **Pro** ($100/mes; $900/año).
> - Solo quieres comprobar si el timbre encaja antes de pagar → **Free**, 8.000 créditos sin tarjeta, exclusivamente para uso personal.
> - Manejás grabaciones de clientes o datos sensibles → ninguno de los planes sirve sin un contrato Enterprise.
>
> 👉 [Ver los planes y precios actuales de Fish Audio](https://fish.audio/plan?fpr=updths)

## Todos los planes de Fish Audio, con precios y límites

La página oficial muestra cinco niveles. Los tres primeros son los que realmente considera un creador individual; Max y Enterprise existen para producción a escala y compras corporativas.

| Plan | Qué incluye | Precio | Facturación | Enlace |
| --- | --- | --- | --- | --- |
| **Free** | 8.000 créditos/mes (~7 min), 500 caracteres por generación, 3 voces públicas | $0 | Mensual | [Probar el plan gratuito](https://fish.audio/plan?fpr=updths) |
| **Plus** | 250.000 créditos (~200 min), 15.000 caracteres por generación, 10 voces privadas + 1 profesional, Voice Design, uso comercial | $15/mes · $11/mes en anual ($132/año) | Mensual o anual | [Ver Plus y su precio anual](https://fish.audio/plan?fpr=updths) |
| **Pro** | 2.000.000 créditos (~1.620 min), 30.000 caracteres por generación, 3 asientos de equipo, voces ilimitadas + 5 profesionales, 7 días de garantía | $100/mes · $75/mes en anual ($900/año) | Mensual o anual | [Comparar Pro con Plus](https://fish.audio/plan?fpr=updths) |
| **Max** | 25.000.000 créditos (~20.000 min), 10 asientos de equipo, 15 voces profesionales | $999/mes · $749/mes en anual ($8.988/año) | Mensual o anual | [Ver el plan Max](https://fish.audio/plan?fpr=updths) |
| **Enterprise** | Retención cero de datos bajo contrato, condiciones negociadas | Precio por contrato | Acuerdo empresarial | [Consultar condiciones Enterprise](https://fish.audio/plan?fpr=updths) |

Max solo tiene sentido si produces más de 300 horas de audio al mes o si necesitas diez personas generando a la vez. Un canal de YouTube con dos vídeos semanales de doce minutos consume alrededor de 100 minutos mensuales: entra de sobra en Plus.

Ojo con el detalle del renglón Pro: la garantía de devolución de 7 días aparece en su tarjeta de plan, no en la de Plus. Si la posibilidad de recuperar el dinero condiciona tu compra, esa diferencia pesa más que los créditos.

## Confiabilidad en tres capas: estabilidad, respuesta y fallos

La pregunta "¿es confiable?" se responde mejor separando tres cosas que suelen mezclarse: si el mismo timbre suena igual entre generaciones, si el servicio responde cuando lo llamas, y qué ocurre cuando una generación falla.

**Estabilidad del timbre.** El clon parte de una muestra de referencia y queda registrado con un identificador de voz que reutilizas en cada llamada. Si la muestra está limpia, la voz se mantiene entre sesiones y entre días. Si la muestra tiene ruido de fondo o varias personas hablando, el identificador arrastra ese problema a todas las tomas futuras. Antes de culpar al motor, revisa la referencia.

**Respuesta del servicio.** Fish Audio no publica un SLA de disponibilidad en su página de planes. Una plataforma de terceros que revende el motor por toma y que sí documenta su implementación reconoce que no mide disponibilidad del proveedor y prefiere no citar porcentajes. Lo que sí describe es el comportamiento ante errores: su integración corta cada llamada a los 120 segundos, marca la toma como fallida en lugar de dejarla pendiente para siempre, y devuelve los créditos al saldo, con un proceso de conciliación que recupera devoluciones que se hayan escapado.

Ese mecanismo pertenece a la capa de integración de ese revendedor, no a una garantía oficial de Fish Audio. Te sirve como referencia de lo que es razonable exigir: si usas la API directamente, tu propio código tiene que implementar el timeout y la devolución.

**Dependencia externa.** Cualquier herramienta construida sobre la API de otra empresa hereda sus malos días sin filtro. La forma práctica de reducir ese riesgo es tener el mismo guion capaz de correr en un segundo motor cuando la ventana de producción no espera.

## Uso comercial: empieza en Plus, y necesitas los derechos por los dos lados

El FAQ de la página de planes lo dice con claridad: los suscriptores de pago pueden usar voces verificadas que posean para fines comerciales, y los usuarios del plan gratuito solo pueden usar el contenido generado en proyectos personales no comerciales. Plus es el primer nivel con uso comercial.

Hay una inconsistencia que conviene conocer: la tarjeta del plan Free lista "Commercial use" entre sus características visibles, mientras el FAQ y los Términos reservan el uso comercial para los planes de pago. Si tu canal ya está monetizado, trata la versión gratuita como no comercial y no discutas con la página.

El segundo requisito es menos evidente y más caro si se ignora: necesitas los derechos sobre la voz **y** sobre el guion. La voz propia no te autoriza a leer el texto de otra persona sin permiso, y un guion propio no te autoriza a clonar a un actor de doblaje. Guarda por escrito la autorización de cualquier voz que no sea la tuya; si un cliente reclama después, el documento es lo que te sostiene.

> Si tu caso es contenido público con tu voz y tus textos, Plus resuelve el requisito legal y además te da 10 voces privadas para separar proyectos.
>
> 👉 [Empezar con Plus, el primer plan con uso comercial](https://fish.audio/plan?fpr=updths)

## Privacidad y datos: la parte que casi ningún análisis menciona

Aquí está el punto que decide más casos de los que parece. Los Términos de Uso permiten usar el contenido que subes y los datos de uso para desarrollar y entrenar los modelos de Fish Audio. La retención cero de datos se ofrece únicamente bajo un acuerdo Enterprise. La auditoría SOC 2 Type II está descrita como en curso, no como certificación obtenida.

A eso se suman tres detalles de los términos que afectan a cualquiera que trabaje con material ajeno: los datos se almacenan y procesan en Estados Unidos por defecto, no hay un plazo de retención claramente definido, y la responsabilidad del proveedor está limitada a 100 dólares o al importe pagado en los últimos doce meses, el mayor de los dos. También puede suspenderse el uso de la cuenta sin previo aviso según el texto contractual.

Traducido a la práctica: publicar tu propia voz leyendo tu propio guion en un vídeo abierto encaja sin problema. Subir la grabación de una entrevista, la voz de un cliente o cualquier cosa sujeta a confidencialidad no encaja, salvo que exista un contrato Enterprise con retención cero. No es una advertencia teórica: es lo que firma el contrato.

Si tu material es público y ya decidiste que sí, el nivel de entrada alcanza.

👉 [Revisar los planes antes de subir material delicado](https://fish.audio/plan?fpr=updths)

## Cuánto audio hace falta para clonar y dónde se rompe

La documentación oficial de clonación pide un mínimo de 10 segundos por muestra y recomienda entre 1 y 2 minutos de voz limpia, de una sola persona, sin música de fondo, sin reverberación y sin voces superpuestas. El clon se crea privado por defecto y se reutiliza mediante su identificador.

Hay que separar esa cifra de la que aplican las plataformas que integran el motor. Un revendedor documenta un mínimo de 3 segundos de audio limpio en su capa, rechaza por debajo de eso, trunca automáticamente los archivos de más de un minuto y acepta hasta 10 MB con compresión automática, además de ofrecer un interruptor para limpiar grabaciones ruidosas. Son reglas de esa plataforma, no del documento oficial de Fish. Si subes audio por la interfaz de Fish, manda el criterio de 10 segundos y la recomendación de 1 a 2 minutos.

Sobre el resultado, un límite que los folletos no explican: el clon hereda el grano de tu voz, pero la forma de articular depende del entrenamiento del modelo, no de tu grabación. El "sh" rioplatense de *calle* o la aspiración de la ese final caribeña no se eligen en el formulario. Para locución neutra casi no se nota; si tu audiencia detecta el acento de lejos, compara de oído antes de comprometer una campaña.

El otro punto débil aparece con textos largos enviados de una sola vez: la prosodia arranca con carácter y se va aplanando con la distancia. La solución no cuesta nada. Corta el guion en escenas de dos o tres párrafos, genera cada escena contra el mismo identificador de voz y monta después. Ganas consistencia y además la edición queda ordenada por escenas.

## El costo real: bytes UTF-8 y créditos que no se acumulan

Fish Audio cobra por la longitud del texto medida en **bytes UTF-8**, a razón de 1 crédito por byte. La página de planes estima que un minuto de voz en inglés equivale a unos 1.250 créditos. Los créditos no se acumulan: se reponen y se reinician en cada ciclo de facturación.

Con los números publicados, la aritmética queda así: Plus sale alrededor de **4,50 dólares por hora** en pago mensual y **3,30** en anual; Pro baja a **3,70** y **2,78** respectivamente. Como referencia, el mismo cálculo sobre ElevenLabs ronda los **9 a 12 dólares por hora**. Para narración intensiva, la diferencia es grande.

Dos avisos para el cálculo en español. Los acentos, la eñe y los signos de apertura como "¿" ocupan dos bytes, así que un guion en español cuesta más que el mismo texto en inglés. Y las promociones cambian: la página muestra la etiqueta "3 months off" al pagar el año, y ese tipo de descuento se mueve con frecuencia. Antes de pagar, relee la página y confirma que el precio anual sigue siendo el que viste.

Para la API, S3 Pro cuesta **15 dólares por millón de bytes UTF-8**, lo que la documentación traduce en unas 12 horas de voz, con pago por uso y sin mínimo mensual. Existe un modelo `s3-pro-free` para pruebas bajo uso razonable.

Si vas a gastar más de 20 horas mensuales, compara Plus y Pro antes de decidir; el salto de precio no compensa si sigues dentro del cupo de Plus.

👉 [Comparar Plus y Pro en la página de planes](https://fish.audio/plan?fpr=updths)

## Qué mide realmente el 95,8% de S3 Pro

La página de S3 Pro afirma 68 idiomas con fluidez en 40, unos 100 ms hasta el primer sonido y el primer puesto en precisión de pronunciación en Artificial Analysis con **95,8%**, frente al **91,7%** de Eleven v4 en la misma tabla.

Ese dato es de la página del propio fabricante citando un benchmark de terceros, y mide qué tan bien se leen palabras en inglés: nombres propios, cifras, direcciones. Es una señal útil para agentes de voz y contenido explicativo, donde un número mal pronunciado arruina la toma. No mide cómo suena una voz emocional durante diez minutos seguidos, que es otra cosa y se evalúa escuchando tu propio guion.

Hay que decirlo: las evaluaciones independientes sobre calidad subjetiva no coinciden entre sí, y al menos una reseña de investigación declara explícitamente que no hizo pruebas de escucha. En G2, con 124 reseñas y una media de 4,5, aparecen los dos extremos. Owen T. describe "voces naturales y asequibles, pero errores en la API y fallos ocasionales en la voz"; Darren T. elogia la clonación natural y el soporte multilingüe, "aunque el audio de formato largo necesita ajustes". Los elogios se concentran en naturalidad, emoción, precio, baja latencia y una API amigable para desarrolladores.

## Quién no debería comprarlo

Cuatro perfiles van a terminar frustrados:

- Quien necesite publicar contenido monetizado desde el plan gratuito. No hay atajo: el uso comercial empieza en Plus.
- Quien maneje voces de clientes, datos regulados o material confidencial sin contrato Enterprise. La política de entrenamiento con el contenido subido lo desaconseja de forma explícita.
- Quien necesite procesos de compra corporativos maduros, garantías de disponibilidad por contrato y soporte con tiempos comprometidos. La responsabilidad está topada en 100 dólares o lo pagado en doce meses, y la suspensión de cuenta está contemplada sin aviso.
- Quien busque un editor grande de cursos y diapositivas integrado en la herramienta. Murf está construido alrededor de ese flujo de trabajo.

En el extremo opuesto, ElevenLabs sigue siendo la referencia cuando la prioridad es un proveedor consolidado para adquisiciones y soporte, con un costo por hora bastante más alto. Ninguna de las dos opciones es mala; sirven a presupuestos y volúmenes distintos.

## Una prueba de 15 minutos antes de pagar

Este protocolo se puede ejecutar con el plan gratuito y cuesta cero dólares. Sirve para responder por tu cuenta lo que ninguna reseña puede responder: si tu voz y tu guion quedan bien.

1. Escribe un párrafo de unas 90 palabras con tu material típico: nombres de producto, una cifra, una pregunta, palabras con acentos y eñes.
2. Genera tres tomas de ese párrafo con la misma voz registrada. Si alguna suena con otro grano o a otra velocidad, el problema está en tu muestra de referencia, no en el motor.
3. Pasa a propósito un archivo ruidoso, una vez con el interruptor de limpieza activado y otra con él apagado. Entre las dos versiones quedan el techo y el piso de la herramienta.
4. Cierra la sesión y vuelve al día siguiente. Genera una toma nueva apuntando al mismo identificador de voz. Si sigue idéntica, la persistencia funciona.
5. Antes de cada generación, mira la cotización en pantalla. En los planes de pago eso se traduce en créditos; si el número no aparece antes, no generes a ciegas.

Si el audio aguanta diez minutos de escucha seguida, tienes una respuesta mejor que cualquier comparativa.

## La decisión final, según tu caso

Con guion y voz propios y publicación recurrente en YouTube o redes, empieza en **Plus anual** después de un mes en mensual. Un mes de pago mensual te dice cuántos créditos consumes de verdad; pasar a anual antes de eso es apostar a un consumo que todavía no mediste.

Con equipo, guiones largos de hasta 30.000 caracteres por tanda o necesidad de asientos compartidos, **Pro** es el nivel correcto. Por debajo de ese uso, los 85 dólares mensuales de diferencia no se justifican.

Para producción de más de 300 horas al mes o diez personas generando a la vez, **Max**. Para retención cero de datos y condiciones negociadas, **Enterprise** con contrato firmado.

Antes de introducir la tarjeta, confirma dos cosas: que la etiqueta de descuento anual sigue vigente el día que pagas, porque esas promociones se mueven, y que ya completaste al menos un ciclo mensual para saber tu consumo real. Con esos dos datos, la decisión deja de ser una apuesta.

👉 [Elegir plan en Fish Audio y ver el precio vigente](https://fish.audio/plan?fpr=updths)
