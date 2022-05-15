# Pruebas de Regresiones. Herramienta para pruebas automatizadas: Kraken -  Herramienta para regresiones visuales: ResembleJS

|Pros| Contras                                                              | 
| --------------------------- |  ------------------------------------------------------------------------------------------------------------ |  
| La captura de pantallazos con Kraken permite guardar en una ruta especifica con un formato especifico sin tener que mover las imagenes de una carpeta por default.|Kraken en windows no permite la ejecución síncrona de los feature, solamente se puede probar una por vez porque tienen un issue con un "/".  | 
| ResembleJS es una herramienta intuitiva para la generacion de los reportes. Se basa en una comparación base de dos imágenes lo que que su configuración sea mas simple.| Al ser una herramienta de comparación visual, nos dimos cuenta que entre las versiones de ghost existen muchas diferencias visuales sin que la funcionalidad se vea afectada, lo que indica que no  son issues de la app. Para identificar esto es necesario revisar cada diff exaustivamente.   | 
| No requiere de alto consumo de recursos, genera el reporte en unos pocos segundos dependiendo de la cantidad de imagenes a comparar.  Es de facil instalación| | 
| El reporte visual permite configurar en formato HTML los elementos del reporte.|  | 
| La data generada al comparar dos imagenes es clara y precisa .| | 
| Es facil identificar a nivel visual en la imagen generada, el diff entre los dos screenshots donde se observe los cambios visuales entre versiones .|  | 


# Pruebas de Regresiones. Herramienta para pruebas automatizadas: Cypress-  Herramienta para regresiones visuales: ResembleJS

|Pros| Contras                                                              | 
| --------------------------- |  ------------------------------------------------------------------------------------------------------------ |  
| Permite realizar un seguimiento del paso a paso de las pruebas en la barra lateral de la herramienta.| Se dificulta que la aplicación ghost encuentre un elemento que se quiere probar.| 
| Permite regresar a un punto de la prueba si es necesario.|  | 
| Tiene una vista en la que se puede seleccionar las pruebas que se quieren ejecutar.| | 
| Facilita la creación y ejecución de pruebas ya que tiene muchos comandos para hacerlo.| | 
| Tiene una documentación extensa que facilita el entendimiento y aprendizaje de la herramienta, así como la solución a inquietudes que se pueden presentar.| |
| Permite realizar acciones dentro de un elemento, por ejemplo, seleccionar un input y a partir de allí entrar y comparar el valor.| | 
| Permite concatenar comandos, por ejemplo, en una misma linea un get para traer un campo, un clear para eliminar el contenidos, un type para darle un contenido nuevo.| |

