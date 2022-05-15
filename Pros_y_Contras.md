# Herramienta: Kraken

|Pros| Contras                                                              | 
| --------------------------- |  ------------------------------------------------------------------------------------------------------------ |  
| Permite una nomenclatura clara limpia de las pruebas con los Give, Then, And.| La instalación y configuración inicial de la herramienta es compleja. | 
| Se puede trabajar con extensiones para copiar los path css de los elementos a trabajar, lo que lo hace más rápido para crear escenarios.| La documentación es limitada. | 
| Permite la ejecución paralela de escenarios.| En windows no permite la ejecución síncrona de los feature, solamente se puede probar una por vez porque tienen un issue con un "/". | 
| El reporte que genera es bueno ya que incluye pantallazos, el paso a paso realizado, el tiempo de ejecución y el detalle de la acción.| No tiene una interfaz gráfica como cypress donde se pueda seleccionar las features a ejecutar ni ver el paso a paso en vivo. | 

# Herramienta: Cypress

|Pros| Contras                                                              | 
| --------------------------- |  ------------------------------------------------------------------------------------------------------------ |  
| Permite realizar un seguimiento del paso a paso de las pruebas en la barra lateral de la herramienta.| Se dificulta que la aplicación ghost encuentre un elemento que se quiere probar.| 
| Permite regresar a un punto de la prueba si es necesario.|  | 
| Tiene una vista en la que se puede seleccionar las pruebas que se quieren ejecutar.| | 
| Facilita la creación y ejecución de pruebas ya que tiene muchos comandos para hacerlo.| | 
| Tiene una documentación extensa que facilita el entendimiento y aprendizaje de la herramienta, así como la solución a inquietudes que se pueden presentar.| |
| Permite realizar acciones dentro de un elemento, por ejemplo, seleccionar un input y a partir de allí entrar y comparar el valor.| | 
| Permite concatenar comandos, por ejemplo, en una misma linea un get para traer un campo, un clear para eliminar el contenidos, un type para darle un contenido nuevo.| |

