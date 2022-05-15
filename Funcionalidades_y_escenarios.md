## 

|Funcionalidad| Requerimiento(Func., No func.)                                                                                                     | Tipo de escenario (Positivo, Negativo, Mix) | Nombre del escenario |
| --------------------------- | ------------------------ | ------------------------ | ------------------------------------------------------------------------------------------------------------ |
| Acceso al sistema| Funcional | Positivo |Como usuario registrado ingreso un usuario y una contraseña valida y acceso a la plataforma .|
| Acceso al sistema| Funcional | Negativo |Como usuario no registrado ingreso un usuario y una contraseña invalida entonces retorne mensaje indicando que el usuario no existe. |
| Acceso al sistema| Funcional | Negativo |Como usuario no registrado quiero recuperar una contraseña entonces retorne mensaje usuario no existe.|
| Acceso al sistema| Funcional | Negativo |Como usuario registrado ingreso un usuario valido y una contraseña invalida entonces retorne.|
| Staff| Funcional | Positivo |Como owner ingreso a Staff , link owner y cambio la información de mi localización para validar la actualización de datos.|
| Staff| Funcional | Positivo |Como owner ingreso a Staff, link author cambio la información de mi website para validar la actualización de datos.|
| Staff| Funcional | Negativo |Como owner ingreso a Staff, actualizo el valor del correo del autor a un formato errado entonces aparece mensaje de alerta y no deja guardar.|
| Staff| Funcional | Negativo |Como owner ingreso a Staff, actualizo el password del owner con menos de 10 caracteres entonces aparece mensaje de alerta y no deja guardar.|
| Tags| Funcional | Negativo |Cuando creamos un nuevo tag y no se asigna un nombre al tag entonces no deja guardar el tag y muestra un mensaje de error.|
| Tag| Funcional | Positivo |Como creamos un nuevo tag diligenciamos los campos obligatorios entonces el tag se crea con éxito.|
| Tags| Funcional | Positivo |Cuando abrimos un tag existe y actualizamos el color, entonces se debe guardar la actualización.|
| Tag| Funcional | Positivo |Cuando damos clic en eliminar un tag entonces el tag se elimina del listado de tags existentes.|
| Post| Funcional | Positivo |Creamos un nuevo post diligenciamos todos los campos y el post se crea con éxito.|
| Post| Funcional | Positivo |Modificamos un post con éxito.|
| Post| Funcional | Positivo |Publicamos un post con éxito.|
| Post| Funcional | Positivo |Eliminamos un post con éxito.|
| Pages| Funcional | Positivo |Como owner/staff ingreso a Pages para crear una nueva página.|
| Pages| Funcional | Positivo |Como owner/staff ingreso a Pages , edito una pagina existente y se actualiza la pagina.|
| Pages| Funcional | Positivo |Como owner/staff ingreso a Pages , cambio la hora de publicacion de la pagina.|