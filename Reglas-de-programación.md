Reglas de programación

Modelos:
1.	En la migraciones, las tablas siempre deben ser el plural del nombre del modelo.
2.	En todo los modelos agregar un comentario al inicio con los atributos de este.
3.	Nunca llamar un atributo directamente desde una vista o un controlador, en cambio, llamar el get o set de este.
4.	No validad los datos ingresados por formularios en el controlador sino en el modelo.
5.	Seguir el principio DRY [Don’t repeat yourself]

Controladores:

6.	Empaquetar los datos que se envían a la vista en un arreglo asociativo.

7.	El controlador no debe contener o definir elementos de la capa visual de la aplicación

8.	Todas las rutas deben ser asociadas a un controlador.

9.	Por cada modelo debe haber un clase controlador.

Vistas:

10.	En las vistas no debe haber texto quemado, en lugar de esto usar la herramienta lang.

11.	Todas las vistas deben ser blade y por este motivo no se debe abrir php en la vista en ningún momento.

12.	Todas las vistas deben extender de un layoutMaster


