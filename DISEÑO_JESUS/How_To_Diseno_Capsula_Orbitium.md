# How To: diseñar la cápsula Orbitium

**SATLINK 2026 · Diseño físico**

Esta guía explica cómo desarrollar y documentar el diseño físico de la cápsula: desde convertir las necesidades de la misión en requisitos hasta revisar las vistas y preparar una configuración para prototipado. 

![Prototipo Orbitium](imagenes/VisualFinal.jpeg)

*Prototipo de referencia para comprender la forma y la distribución general.*

## 1. Definir qué debe resolver la cápsula

Antes de dibujar, reúne las condiciones del proyecto y anótalas en una ficha de diseño. Separa los datos confirmados de las decisiones pendientes.

Registra, como mínimo:

- Qué componentes debe alojar y qué volumen necesitan.
- Qué caras requieren acceso, conexiones o elementos visibles.
- Qué conjunto de recuperación debe poder acoplarse a la parte superior.
- Qué condiciones de aterrizaje debe contemplar la base.
- Qué límites de masa y dimensiones fija la convocatoria vigente.
- Qué materiales y herramientas están disponibles.

No asignes valores que no estén en la convocatoria o en una medición. Marca los datos faltantes como **pendientes de confirmar**.

## 2. Convertir las necesidades en requisitos verificables

Escribe cada necesidad como una condición que puedas revisar en el modelo o en el prototipo. Por ejemplo: “la placa y la alimentación caben sin presionar cables” o “la cara de acceso puede abrirse para inspección”.

Organiza los requisitos en cuatro grupos:

| Grupo | Qué definir |
| --- | --- |
| Envolvente | Forma, número de caras, dimensiones exteriores y material. |
| Interior | Componentes, espacio libre, sujeciones, accesos y rutas de cable. |
| Apoyo | Número, posición y geometría de los soportes de aterrizaje. |
| Interfaz superior | Espacio y superficies de contacto para la cubierta y el sistema de recuperación. |

Agrega para cada requisito su fuente y cómo se comprobará. Así podrás distinguir una cota documentada de una estimación visual.

## 3. Elegir la forma general y separar los conjuntos

Parte de una envolvente prismática y descompón el diseño en conjuntos que puedas dimensionar por separado: cuerpo, cierres, soportes inferiores, espacio interior y zona superior de interfaz. Mantén identificada la cubierta desmontable como una pieza externa distinta del cierre superior del cuerpo.

El prototipo Orbitium documentado usa cuatro caras de XPS, cierres superior e inferior, cuatro soportes triangulares centrados —uno por cara— y una cubierta superior de XPS. Usa esta configuración como referencia del diseño existente, no como una obligación para otros vehículos.

![Vistas de diseño](imagenes/frontal.png)

*Vista frontal ilustrada para identificar la envolvente y la posición de los soportes.*

![Vista lateral de diseño](imagenes/lateral.png)

*Vista lateral ilustrada para comparar proporciones y disposición.*

## 4. Dimensionar la envolvente con las cotas disponibles

Usa primero las medidas registradas en el manual técnico. Para la configuración documentada, las cotas aproximadas de las piezas individuales son:

| Pieza | Cantidad | Medida de referencia |
| --- | ---: | ---: |
| Panel frontal y trasero | 2 | 20 × 20 cm cada uno |
| Paneles laterales | 2 | 15 × 20 cm cada uno |
| Cierres superior e inferior | 2 | 20 × 15 cm cada uno |
| Cubierta superior | 1 | 15 × 15 cm; altura aproximada de 5 cm |

Estas dimensiones corresponden a piezas, no al tamaño exterior del conjunto. Antes de fijar las cotas finales, incorpora el espesor real del XPS y define cómo se encuentran las uniones. Mide directamente las dimensiones que el manual deja pendientes, como el espesor del material y la geometría exacta de los soportes. No escales las ilustraciones para obtener medidas.

## 5. Reservar y ordenar el volumen interior

Coloca en un esquema la placa, la alimentación, sensores, cableado y puntos de conexión. Usa las dimensiones de los componentes reales o sus hojas técnicas; dibuja su volumen envolvente y el espacio necesario para manipular conectores.

Comprueba en el esquema que:

- Los componentes quedan sujetos y no chocan con las paredes.
- La cara de acceso puede retirarse o abrirse para inspección.
- El cierre no comprime cables ni cubre conexiones necesarias.
- Los pasos de cable no interfieren con las interfaces externas.
- El diseño permite revisar el interior antes de cerrar la cápsula.

![Distribución interior](imagenes/Capsula-Adentro.jpeg)

*Fotografía de referencia del volumen interior y la cara de acceso.*

![Circuito y rutas interiores](imagenes/Adentro-with-circuito-nicromo.jpeg)

*Fotografía de referencia para ubicar el circuito y considerar los pasos de cable.*

## 6. Diseñar los apoyos y la interfaz superior

Para los soportes de aterrizaje, define su geometría a partir de la pieza y del prototipo medidos. En la configuración de referencia son cuatro piezas triangulares centradas en la parte inferior de cada cara.

Para la interfaz superior, reserva el espacio que ocupa el conjunto de recuperación y comprueba que la cubierta pueda asentarse y retirarse. El manual describe una cubierta de aproximadamente 15 × 15 × 5 cm con un hueco inferior cercano a 3 cm de profundidad. La anchura del hueco debe determinarse midiendo el conjunto real.

El diseño debe mantener separados los roles de sus elementos: el arnés es la unión de carga con el paracaídas, mientras que el hilo de retención mantiene la cubierta hasta su liberación. Documenta las superficies de contacto, el volumen requerido y las posibles interferencias; consulta la guía específica para los procedimientos de amarre e integración.

![Cubierta e interfaz superior](imagenes/Cubierta_Despliegue_Paracaidas.png)

*Ilustración de referencia para estudiar el espacio de la cubierta y su relación con el conjunto superior.*

![Vista trasera](imagenes/trasera.png)

*Vista ilustrada de la zona trasera y de la disposición del mecanismo documentado.*

## 7. Preparar las vistas y el despiece

Cuando la distribución esté definida, representa el diseño de forma que otra persona pueda entenderlo y medirlo. Prepara:

1. Una vista frontal, lateral y trasera con nombres de caras y orientación.
2. Una vista superior que muestre la interfaz externa.
3. Un esquema interior con componentes, accesos y rutas de cable.
4. Un despiece con nombre, cantidad, material y cotas de cada pieza.
5. Una tabla que indique cuáles cotas son medidas, aproximadas o pendientes.

Mantén la misma orientación y los mismos nombres en todas las vistas. Si una ilustración es conceptual y no está a escala, indícalo junto a ella.

## 8. Revisar el diseño antes de fabricar

Haz una revisión de interferencias sobre el modelo, los planos o una presentación en seco de piezas. Revisa el cuerpo con el espesor real del material y considera cómo se podrá ensamblar cada conjunto.

- ¿Cabrá cada componente y podrá sujetarse?
- ¿Se puede acceder a las conexiones y retirar el panel previsto?
- ¿Los cuatro apoyos conservan una posición simétrica y estable?
- ¿La interfaz superior deja espacio para la cubierta y el sistema asociado?
- ¿Se distinguen claramente el cierre del cuerpo y la cubierta desmontable?
- ¿Están identificadas las cotas por confirmar?
- ¿La masa y las dimensiones calculadas se compararon con los límites vigentes?

Si una respuesta es negativa o aún no se puede comprobar, registra el cambio necesario y actualiza las vistas antes de fabricar.

## 9. Prototipar, medir y registrar cambios

Prepara un prototipo de la geometría aprobada y compara las piezas con el despiece. Registra las dimensiones reales, el espesor del XPS, la masa y cualquier ajuste realizado. Fotografía cada configuración identificable y anota fecha, versión y razón del cambio.

## Entregables del diseño

- [ ] Ficha de requisitos con fuente y método de comprobación.
- [ ] Vistas frontal, lateral, trasera y superior.
- [ ] Esquema de distribución interior y accesos.
- [ ] Despiece con materiales, cantidades y cotas.
- [ ] Lista de medidas aproximadas o pendientes.
- [ ] Registro de masa, dimensiones, versión y cambios del prototipo.
- [ ] Revisión de interfaces y límites vigentes del proyecto.

**Resultado:** un diseño físico definido, representado y revisable antes de entrar al proceso independiente de fabricación e integración.
