## Análisis con el AccessibilityScanner.

### Antes
En esta sección se muestra el resultado del análisis a la aplicación con el AccessibilityScanner por primera vez.

![screen1](https://github.com/user-attachments/assets/0ebb2376-4f3f-4fca-b9a4-38d87d3bf46e)

Contraste del texto
com.miso.vinilosapp:id/titleText
¿Por qué no aumentas la relación de contraste entre el color de fondo y de primer plano del texto de este elemento?
La relación de contraste del texto del elemento es 1.13. Esta cifra se basa en un color de primer plano estimado de #000000 y un color de fondo estimado de #141218. Te recomendamos que aumentes la relación de contraste del texto de ese elemento a 3.00 o a un valor superior.

![screen2](https://github.com/user-attachments/assets/d3829bf6-ac1a-4703-9ba0-b50b4266f6b2)


Elemento táctil
com.miso.vinilosapp:id/txtArtistSection
¿Por qué no agrandas este elemento en el que se puede hacer clic?
Este elemento tiene una altura de 32dp. ¿Por qué no la aumentas a 48dp o a un valor superior?

Elemento táctil
com.miso.vinilosapp:id/txtAlbumSection
¿Por qué no agrandas este elemento en el que se puede hacer clic?
Este elemento tiene una altura de 32dp. ¿Por qué no la aumentas a 48dp o a un valor superior?

Elemento táctil
com.miso.vinilosapp:id/txtCollectorSection
¿Por qué no agrandas este elemento en el que se puede hacer clic?
Este elemento tiene una altura de 32dp. ¿Por qué no la aumentas a 48dp o a un valor superior?

Ajuste de texto
[66,498][396,894]
Este ViewGroup tiene un ancho fijo y contiene una TextView con texto ajustable.
Prueba a modificar los LayoutParams para permitir que el texto se amplíe.

Ajuste de texto
[418,1839][748,2169]
Este ViewGroup tiene un ancho fijo y contiene una TextView con texto ajustable.
Prueba a modificar los LayoutParams para permitir que el texto se amplíe.

Contraste del texto
com.miso.vinilosapp:id/collectorInitials
¿Por qué no aumentas la relación de contraste entre el color de fondo y de primer plano del texto de este elemento?
La relación de contraste del texto del elemento es 2.32. Esta cifra se basa en un color de primer plano estimado de #FFFFFF y un color de fondo estimado de #AAAAAA. Te recomendamos que aumentes la relación de contraste del texto de ese elemento a 3.00 o a un valor superior.

Contraste del texto
com.miso.vinilosapp:id/collectorInitials
¿Por qué no aumentas la relación de contraste entre el color de fondo y de primer plano del texto de este elemento?
La relación de contraste del texto del elemento es 2.32. Esta cifra se basa en un color de primer plano estimado de #FFFFFF y un color de fondo estimado de #AAAAAA. Te recomendamos que aumentes la relación de contraste del texto de ese elemento a 3.00 o a un valor superior.

Ajuste de texto
com.miso.vinilosapp:id/greeting
Esta TextView tiene una altura fija y un texto ajustable.
Prueba a modificar los LayoutParams para permitir que el texto se amplíe.

Ajuste de texto
com.miso.vinilosapp:id/collectorInitials
Esta TextView tiene una altura fija y un texto ajustable.
Prueba a modificar los LayoutParams para permitir que el texto se amplíe.

Ajuste de texto
com.miso.vinilosapp:id/collectorInitials
Esta TextView tiene una altura fija y un texto ajustable.
Prueba a modificar los LayoutParams para permitir que el texto se amplíe.

Ajuste de texto
[66,1048][891,1685]
Este ViewGroup tiene un ancho fijo y contiene una TextView con texto ajustable.
Prueba a modificar los LayoutParams para permitir que el texto se amplíe. Es posible que este elemento solo sea parcialmente visible en un contenedor desplazable.

Ajuste de texto
[913,1048][1014,1685]
Este ViewGroup tiene un ancho fijo y contiene una TextView con texto ajustable.
Prueba a modificar los LayoutParams para permitir que el texto se amplíe. Es posible que este elemento solo sea parcialmente visible en un contenedor desplazable.

Ajuste de texto
[66,1839][396,2169]
Este ViewGroup tiene un ancho fijo y contiene una TextView con texto ajustable.
Prueba a modificar los LayoutParams para permitir que el texto se amplíe.

### Después
En esta sección se muestra el resultado del análisis a la aplicación con el AccessibilityScanner después de aplicar las correcciones sugeridas.

## Análisis con Lint de Android Studio.

### Antes
En esta sección se muestra el resultado del análisis a la aplicación con el 'Inspect Code' de Lint en el apartado de accesibilidad por primera vez.

![Before Lint](https://github.com/user-attachments/assets/32938bdf-12b0-40bd-ba25-7c5fea81e0ed)

### Después
En esta sección se muestra el resultado del análisis a la aplicación con el 'Inspect Code' de Lint en el apartado de accesibilidad después de aplicar las correcciones sugeridas.

