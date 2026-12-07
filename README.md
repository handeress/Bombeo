# Casa Guake · Visor interactivo del sistema de bombeo (V4)

Visor 3D de coordinación del sistema de agua presurizado de Casa Guake, Suesca, preparado el 7 de diciembre de 2026.

## Abrir

Después de activar GitHub Pages desde la rama `main`, carpeta `/ (root)`:

https://handeress.github.io/Bombeo/

El archivo `index.html` incorpora la geometría y los datos necesarios. No requiere servicios externos, registro ni instalación.

## Controles

- **Girar:** arrastrar con botón izquierdo. Giro corregido para acompañar el movimiento del puntero.
- **Mover:** seleccionar `Mover` y arrastrar, o usar botón derecho / Shift + arrastre.
- **Zoom al puntero:** rueda del mouse; funciona sobre los extremos del modelo y no solo el centro.
- **Vista:** 3D, Planta, Perfil y Redes.
- **Capas:** terreno, cubiertas, construcciones, equipo, tuberías y controles.
- **Localizar piezas:** seleccionar nombre en escena o abajo en la ficha; al acercarse aparecen etiquetas técnicas.
- **Informes debajo del 3D:** equipo/despiece, justificación de cambios frente a SGE, funcionamiento, presupuesto y materiales, observaciones.

## Alcance de la versión

Base visual `Bombeo.ifc`: se conservan posiciones y vértices de la geometría del archivo IFC. La geometría se ha embebido en el HTML para evitar descargar modelos externos; **el archivo IFC original no se publicó**, solo su representación gráfica.

Los objetos agregados, tuberías y ubicación exacta de nuevos dispositivos son esquemáticos; no sirven como mediciones, planos de replanteo ni proyecto hidráulico aprobado. La caseta y las baterías contienen representaciones tridimensionales de sus equipos para comunicar el funcionamiento.

Cambios representados: caseta de bombeo enterrada frente a la primera cabaña, controlador y baterías en depósito debajo de los paneles, presurizador de agua caliente en cielo raso, reductora de fría de ducha, bypass, alarma de dos niveles, jardín con llave final, red fría a bloques distantes por terreno y **agua caliente solo a ducha y lavaplatos de la primera cabaña**. El botón/animación de flujo fue eliminado.

Textos y cifras según el documento `Suesca sistema de agua V2.docx` suministrado por el propietario. Presupuesto incluido: **COP $10.574.000**. No sustituye verificación técnica ni cotización.

## Fuentes de trabajo

- `Bombeo.ifc` — geometría del terreno y construcciones, usada solo como base gráfica.
- `Proyecto Guake.pdf` — identificación de espacios y aparatos.
- `Suesca sistema de agua V2.docx` — explicación de cambios, ubicaciones, funcionamiento, presupuesto y materiales.

Este repositorio contiene solo la versión publicada del visor, sin información privada adicional ni archivos originales de trabajo.

## Versiones

- **V4 (07-dic-2026):** caja de la bomba junto a la acometida; llaves de jardín en la misma zanja (4 por gravedad + 2 presurizadas, propuesta); presurizador nombrado igual en todo el visor; texto de la reductora; agua caliente solo a ducha y lavaplatos de la primera cabaña (decisión); observaciones con lo que falta definir; pestañas nuevas Presiones, Uso y alarmas y Mantenimiento; cifras clave y descarga del documento V2 en PDF (`docs/`).
- **V3:** visor con fichas, cambios frente a SGE, funcionamiento, presupuesto y materiales.
