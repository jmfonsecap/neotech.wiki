## Para controladores:

* Nunca utilice echo o print en los controladores. En su lugar, utilice la respuesta adecuada según el contexto, como una respuesta JSON o una vista renderizada.
* Los métodos de los controladores deben ser concisos y sólo deben realizar una tarea específica. Evite colocar demasiada lógica en un solo método.
* Nunca almacene información adicional en los controladores. Utilice los modelos o servicios correspondientes para manejar y almacenar la información.

## Para modelos:

* Los nombres de los modelos deben ser en singular y en mayúscula la primera letra de cada palabra. Por ejemplo, si tiene una tabla de usuarios, el modelo correspondiente debería llamarse User.
* Utilice los modelos para interactuar con la base de datos. Cada modelo debe representar una tabla en la base de datos y proporcionar métodos para interactuar con esa tabla.
* Los métodos de los modelos deben ser concisos y sólo deben realizar una tarea específica. Evite colocar demasiada lógica en un solo método.

## Para vistas:

* Todas las vistas deben extender de un layout base. 
* Todas las vistas deben utilizar Blade como motor de plantillas.
* Evite colocar demasiada lógica en las vistas. En su lugar, utilice los controladores o servicios para preparar los datos que se van a mostrar en la vista.

## Para rutas:

* Todas las rutas deben estar asociadas a un controlador. Las rutas no deben realizar ninguna lógica, sólo deben delegar a los controladores correspondientes.
* Utilice rutas con nombres para facilitar su referencia en otras partes del código.
* Utilice rutas con parámetros para permitir una mayor flexibilidad en la forma en que los usuarios interactúan con su aplicación.