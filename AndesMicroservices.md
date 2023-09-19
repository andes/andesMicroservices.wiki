## Configuración

Para comenzar a trabajar con algún microservicio debemos clonar el repositorio de andesMicroservices. 

`git clone` [https://github.com/andes/andesMicroservices](https://github.com/andes/andesMicroservices)

Dentro de este repositorio se encuentra el proyecto de bi-queries. En el archivo index.ts debemos configurar la constante MONGO_HOST, que debe apuntar a la base donde se encuentra la colección queries con las consultas. Por ejemplo, si yo tengo en mi base local las consultas que quiero ejecutar, hago:

`const MONGO_HOST = process.env.MONGO_HOST || 'mongodb://localhost:27017/andes?authSource=admin';`

Hay que instalar las dependencias tanto en la carpeta principal de andesMicroservices como en el proyecto bi-queries.
Después, sobre el proyecto principal compilar:

`tsc`

Puede ser que largue errores por no tener los config.private en los otros microservicios, pero se pueden ignorar. Por último, dentro de bi-queries corremos el servicio:

`node index.js`

## Estructura de las queries

Una query tiene el siguiente formato:

```
{
   "_id" : "5e7d2fb18fe0e0cde9ed6076",
   "nombre" : "prestacion",
   "coleccion" : "prestaciones",
   "query" : [
       {
    "!match" : {
               "paciente.id" : "#paciente"
               }
       },
       {
           "!project" : {
               "paciente_nombre" : "$paciente.nombre",
               "paciente_apellido" : "$paciente.apellido",
               "paciente_documento" : "$paciente.documento"
           }
       }
   ],
   "argumentos" : [
       {
           "key" : "paciente",
           "tipo" : "string",
           "required" : true,
       }
   ],
   "mapping" : []
} 
```

La query tiene que ser un aggregate, pero por una limitación de mongo los operadores del pipeline deben ser guardados con __!__ y no con el signo __$__. 

Puede recibir argumentos, e insertarlos en el aggregate. Por ejemplo:


```
"argumentos" : [ 
               {
                 "key" : "desde",
        		"label" : "Desde",
        		"tipo" : "date",
        		"required" : true 
               },
    	       {
                 "key" : "hasta",
        		"label" : "Hasta",
        		"tipo" : "date",
	                "required" : true 
               }
]
```


Las key “desde” y “hasta” luego son reemplazadas en el pipeline en cada una de sus ocurrencias que aparecen antecedidas por el prefijo “#”.

Las queries también se pueden usar para exportar los datos que se obtienen a otra base. Se debe sumar una propiedad más llamada export, con las credenciales para conectarse a la base a la que se va a exportar, la tabla destino y el adapter. Por ejemplo:

```
{   
"export" : {
       "adapter" : "sql-server",
       "table" : "checkouts",
       "deleteColumnKey" : "_id",
       "config" : {
           "user" : "user-db",
           "password" : "password",
           "server" : "184.16.1.121",
           "database" : "Andes"
       }
}
```

_* Por un bug no se pueden ejecutar queries que no tengan argumentos. Devuelve el error "Cannot read property 'concat' of undefined"._

##  Probando las queries

Las queries se pueden probar usando Postman. Por ejemplo, para probar una y verificar que el csv que devuelve sea el correcto, hacemos una llamada GET a _http://localhost:3000/queries/:id/csv_, reemplazando :id por el nombre de la query (corre en el puerto 3000 por defecto).

Todas las rutas que tenemos disponibles se encuentran en index.ts.

La API  funciona como proxy entre la APP y el microservicio y redirecciona cada petición de “bi” al microservicio. Entonces, también podemos probar una ruta desde postman con las rutas que comienzan con  “localhost:3002/api/bi/…”, suponiendo que la API corre en localhost puerto 3002.


