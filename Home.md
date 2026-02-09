# Andes Microservices

## Instalación inicial en Andes Microservices

Para comenzar a trabajar con algún microservicio debemos clonar el repositorio de andesMicroservices:

       git clone https://github.com/andes/andesMicroservices


Dentro de este repositorio se encuentra una carpeta por cada micro-servicio.


Para ejecutar cualquiera de estos micro-servicios, la primera vez debemos:
* Instalar las dependencias del repositorio principal andesMicroservices: 

       npm install

* Instalar las dependencias en bootstrap: 

       cd bootstrap
       npm install

*  Generar los archivos Javascript en andesMicroservices:

       cd ..
       tsc


***


## Instalación en un micro-servicio
Una vez hecho lo anterior (al menos una vez), para ejecutar algún micro-servicio:
* Instalar las dependencias en la carpeta del micro-servicio que quiero ejecutar (ejemplo bi-queries): 

       cd bi-queries
       npm install
* Variables de Entorno: Agregar las configuraciones que requiera cada micro-servicio (ver descripción de cada uno). Ej: archivo config.private.ts
* Generar los archivos Javascript en el micro-servicio:

``       npm run tsc``
* Ejecutar el archivo index.js con node: 

       node index.js
