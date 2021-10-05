| Caso de uso | Descripción Corta                                                                                     | Prioridad |
|-------------|--------------------------------------------------------------------------------------------------|-----------|
| CU01        | Validar los usuarios ingresados por medio del inicio de sesión                                   | Media     |
| CU02        | Mostrar los elementos: identificador, nombre y cantidad de todos los productos en la base de datos| Alto     |
| CU03        | Crear elementos nuevos en el inventario                                                          | Alto      |
| CU04        | Cambiar la cantidad de los elementos en el inventario                                            | Alto      |
| CU05        | Borrar un elemento en el inventario                                                              | Alto      |
| CU06        | Crear nuevos roles de empleado(n)                                                                | Medio     |
| CU07        | Borrar los Roles de empleado(n)                                                                  | Medio     |
| CU08        | Mostrar las estadísticas del día en una tabla al presionar en el botón "Finalizar día"           | Medio     |
| CU09        | Advertir cuando las existencias sean menores a 10                                                | bajo      |
| CU10        | Gestionar elementos del Inventario como un CRUD                                                  | Alto      |
## Tablas Caso de uso.
### CU01
| Campo                      | Información                                                     |
|----------------------------|-----------------------------------------------------------------|
| Autor                      | Kevin Jeffrey Rojas Angulo                                      |
| Nombre                     | Validar Usuarios                                                |
| Datos de entrada           | Nombre, Contraseña                                              |
| Datos de salida            | Pantalla Principal                                              |
| Actor                      | Administrador, empleado(n)                                      |
| Pre Condición              | N/A                                                             |
| Post Condición             | Si es correcta la información ingresara a la pantalla principal |

### CU02
| Campo            | Información                                                   |
|------------------|---------------------------------------------------------------|
| Autor            | Kevin Jeffrey Rojas Angulo                                    |
| Nombre           | Mostrar elementos del inventario                              |
| Datos de entrada | N/A                                                           |
| Datos de salida  | Tabla con Identificador Nombre y cantidad de los productos    |
| Actor            | N/A                                                           |
| Pre Condición    | Que los elementos estén cargados en la base de datos          |
| Post Condición   | Se mostraran los elementos del inventario de la base de datos |

### CU03
| Campo            | Información                                |
|------------------|--------------------------------------------|
| Autor            | Kevin Jeffrey Rojas Angulo                 |
| Nombre           | Crear elementos en el inventario           |
| Datos de entrada | Nombre, Cantidad                           |
| Datos de salida  | un nuevo elemento en el inventario         |
| Actor            | Administrador                              |
| Pre Condición    | Que el elemento no este                    |
| Post Condición   | Se creo un nuevo elemento en el inventario |

### CU04
| Campo            | Información                                           |
|------------------|-------------------------------------------------------|
| Autor            | Kevin Jeffrey Rojas Angulo                            |
| Nombre           | Cambiar la cantidad de los elementos en el inventario |
| Datos de entrada | Cantidad                                              |
| Datos de salida  | nueva Cantidad                                        |
| Actor            | Administrador, Empleado(n)                            |
| Pre Condición    | N/A                                                   |
| Post Condición   | Aumentar o Disminuir la cantidad de un elemento        |

### CU05
| Campo            | Información                           |
|------------------|---------------------------------------|
| Autor            | Kevin Jeffrey Rojas Angulo            |
| Nombre           | Borrar un elemento del inventario     |
| Datos de entrada | Identificador único del elemento      |
| Datos de salida  | N/A                                   |
| Actor            | Administrador                         |
| Pre Condición    | que el elemento exista                |
| Post Condición   | Se elimino un elemento del inventario |

### CU06


### CU07


### CU08


### CU09


### CU10





