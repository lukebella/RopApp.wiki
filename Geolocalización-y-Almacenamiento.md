## Geolocalización

Simplemente la utilizamos para la API de Weather, para conocer de forma más precisa el tiempo y la temperatura en el entorno del usuario. 

Con el objetivo de poder recomendarle conjuntos en base a estos parámetros.

## Almacenamiento

Utilizamos dos tipos de almacenamiento:

* **En local**, lo utilizamos para las fotos que puede realizar el usuario con la cámara desde dentro de la aplicación. 

> Concretamente las guardamos en la carpeta de acceso exclusivo de nuestra app, desde el almacenamiento externo.

* **En la nube**, lo utilizamos para guardar todos los datos de los usuarios, desde las cuentas de usuario hasta los conjuntos creados, incluyendo sus fotos asociadas. También se incluyen las fotos de las prendas y de los avatares de los usuarios, para poder mantener la permanencia en caso de cambio del dispositivo.

> En nuestro caso utilizamos Firebase, por su integración y facilidad de uso.