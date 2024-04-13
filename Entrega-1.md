## Entrega 1 - APLICACIONES WEB ESCALABLES EN UN ENTORNO TRADICIONAL

### Como ejecutar la aplicacion

#### Prerequisitos
1. Docker
2. Postman

#### Ejecucion
1. Descargar la branch master, o el release mas reciente
2. En la raiz del repositorio ejecutar "Docker compose up"
Notas:
  La configuracion actual expone el API en el puerto 6000, en caso de que sea necesario, reemplace el puerto para evitar conflictos de puertos con otras aplicaciones que se esten ejecutando en su ambiente.
  Es posible que vea el error "pika.exceptions.AMQPConnectionError" de manera momentanea, esto se debe a que el contenedor de RabbitMQ no esta listo para recibir conexiones de manera inmediata cuando se inicia y toma algunos segundos en estar listo, los servicios reintentan hasta que la conexion es establecida.
3. Importe la coleccion de Postman "Apps en la Nube.postman_collection" presente en la raiz del repositorio
4. En postman use el llamado "signup" corespondiente al endpoint/api/auth/signup, registre un usuario de su preferencia
5. En postman use el llamado "login" corespondiente al endpoint/api/auth/login con las mimas credenciales utilizadas en el paso anterior (email y password)  para autenticarse
6. En postman use el llamado "Crear task" correspondiente al endpoint /api/tasks para cargar un video mp4, puede descarga videos de prueba de sitios web como "https://sample-videos.com/", la respuesta de este endpoint le indicara un numero de tarea que se ha creado
7. En postman use el llamado "Get Task" correspondiente al endpoint /api/tasks/:id, reemplazando el id por el que obtuvo en el paso anterior; Repita esta paso hasta que la respuesta indique que el procesamiento sea a completado (status=completed)
8. En postman use el llamado "Tasks" correspondiente al endpoint /api/tasks para obtener la lista de todas las tareas para el usuario
