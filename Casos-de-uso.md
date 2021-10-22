| Caso de uso | Descripción Corta                                                                                     | Prioridad |
|-------------|--------------------------------------------------------------------------------------------------|-----------|
| [CU01](https://github.com/k3v1n200101/Gesti-n-de-inventario-de-tiendas-de-barrio./wiki/Casos-de-uso#cu01)        | Validar los usuarios ingresados por medio del inicio de sesión                                   | Media     |
| [CU02](https://github.com/k3v1n200101/Gesti-n-de-inventario-de-tiendas-de-barrio./wiki/Casos-de-uso#cu02)        | Mostrar los elementos: identificador, nombre y cantidad de todos los productos en la base de datos| Alto     |
| [CU03](https://github.com/k3v1n200101/Gesti-n-de-inventario-de-tiendas-de-barrio./wiki/Casos-de-uso#cu03)        | Crear elementos nuevos en el inventario                                                          | Alto      |
| [CU04](https://github.com/k3v1n200101/Gesti-n-de-inventario-de-tiendas-de-barrio./wiki/Casos-de-uso#cu04)        | Editar los elementos del inventario                                           | Alto      |
| [CU05](https://github.com/k3v1n200101/Gesti-n-de-inventario-de-tiendas-de-barrio./wiki/Casos-de-uso#cu05)        | Borrar un elemento en el inventario                                                              | Alto      |
| [CU06](https://github.com/k3v1n200101/Gesti-n-de-inventario-de-tiendas-de-barrio./wiki/Casos-de-uso#cu06)        | Crear nuevos roles de empleado(n)                                                                | Medio     |
| [CU07](https://github.com/k3v1n200101/Gesti-n-de-inventario-de-tiendas-de-barrio./wiki/Casos-de-uso#cu07)        | Borrar los Roles de empleado(n)                                                                  | Medio     |
| [CU08](https://github.com/k3v1n200101/Gesti-n-de-inventario-de-tiendas-de-barrio./wiki/Casos-de-uso#cu08)        | Mostrar las estadísticas del día en una tabla al presionar en el botón "Finalizar día"           | Medio     |
| [CU09](https://github.com/k3v1n200101/Gesti-n-de-inventario-de-tiendas-de-barrio./wiki/Casos-de-uso#cu09)        | Advertir cuando las existencias sean menores a 10                                                | bajo      |
## Diagrama
![Diagrama de casos de uso drawio (1)](https://user-images.githubusercontent.com/86480396/138127489-d6eeb978-a764-4da2-a890-8f2c014a81f7.png)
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
| Campo            | Información                           |
|------------------|---------------------------------------|
| Autor            | Kevin Jeffrey Rojas Angulo            |
| Nombre           | Crear nuevos roles empleado           |
| Datos de entrada | nombre, contraseña                    |
| Datos de salida  | N/A                                   |
| Actor            | Administrador                         |
| Pre Condición    | que el rol no exista                  |
| Post Condición   | Se ha creado un nuevo rol empleado(n) |

### CU07
| Campo            | Información                        |
|------------------|------------------------------------|
| Autor            | Kevin Jeffrey Rojas Angulo         |
| Nombre           | Borrar roles empleado              |
| Datos de entrada | Nombre del rol                     |
| Datos de salida  | N/A                                |
| Actor            | Administrador                      |
| Pre Condición    | que el rol exista                  |
| Post Condición   | Se ha eliminado un rol empleado(n) |

### CU08
| Campo            | Información                                                         |
|------------------|---------------------------------------------------------------------|
| Autor            | Kevin Jeffrey Rojas Angulo                                          |
| Nombre           | Mostrar las estadísticas                                            |
| Datos de entrada | Solicitud(botón)                                                    |
| Datos de salida  | Tabla de estadísticas                                               |
| Actor            | Administrador                                                       |
| Pre Condición    | que se hayan generado disminuciones en la cantidad de los productos |
| Post Condición   | mostrara un tabla con los elementos que hayan disminuido            |

### CU09
| Campo            | Información                                                                                       |
|------------------|---------------------------------------------------------------------------------------------------|
| Autor            | Kevin Jeffrey Rojas Angulo                                                                        |
| Nombre           | Advertir cuando las existencias sean menores a 10                                                 |
| Datos de entrada | N/A                                                                                               |
| Datos de salida  | advertencia de cuando los elementos sean escasos                                                  |
| Actor            | Administrador, empleado                                                                           |
| Pre Condición    | que algún o algunos elementos sean escasos                                                        |
| Post Condición   | se enviara un mensaje de advertencia mostrando el nombre de los elementos con cantidad menor a 10 |

autor: Kevin Jeffrey Rojas Angulo