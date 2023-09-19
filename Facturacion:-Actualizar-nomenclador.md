Para actualizar el nomenclador de Sumar cuando se realizan cambios de código, filtrar aquellos que tienen el campo sumar y realizar los cambios de equivalencias correspondientes.

db.getCollection('configFacturacionAutomatica').find({sumar: {$ne: null}})