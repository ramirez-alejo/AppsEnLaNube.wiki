# APLICACIONES WEB ESCALABLES EN UN ENTORNO TRADICIONAL

## Diseño de la aplicación
### Diagrama de contexto
![Diagrama de contexto](https://github.com/ramirez-alejo/AppsEnLaNube/assets/142316821/6b2b0403-19cf-4a61-bd57-4bc51ba9b26f)
### Diagrma componente-conector
![componente-conector](https://github.com/ramirez-alejo/AppsEnLaNube/assets/142316821/88215220-370b-4cc2-a762-7ba2b3eb2f1d)
### Diagrama de información
![diagrama de información](https://github.com/ramirez-alejo/AppsEnLaNube/assets/142316821/2aebb310-e219-4a52-a55d-a4aa96a45dc7)
### Diagrama de despliegue
![Diagrama de despliegue](https://github.com/ramirez-alejo/AppsEnLaNube/assets/142316821/23a946d1-c0e2-4b8b-8415-02e2fe84c4a9)

## Plan de pruebas
[E1-Plan de análisis de capacidad.pdf](https://github.com/ramirez-alejo/AppsEnLaNube/files/14973116/E1-Plan.de.analisis.de.capacidad.pdf)


## Como ejecutar la aplicacion

### Prerequisitos
1. Docker
2. Postman

### Ejecucion
1. Descargar la branch master, o el release mas reciente
2. En la raiz del repositorio ejecutar "Docker compose up"

*   La configuracion actual expone el API en el puerto 6000, en caso de que sea necesario, reemplace el puerto para evitar conflictos de puertos con otras aplicaciones que se esten ejecutando en su ambiente.

*   Es posible que vea el error "pika.exceptions.AMQPConnectionError" de manera momentanea, esto se debe a que el contenedor de RabbitMQ no esta listo para recibir conexiones de manera inmediata cuando se inicia y toma algunos segundos en estar listo, los servicios reintentan hasta que la conexion es establecida.

3. Importe la coleccion de Postman "Apps en la Nube.postman_collection" presente en la raiz del repositorio
4. En postman use el llamado "signup" corespondiente al endpoint/api/auth/signup, registre un usuario de su preferencia
5. En postman use el llamado "login" corespondiente al endpoint/api/auth/login con las mimas credenciales utilizadas en el paso anterior (email y password)  para autenticarse
6. En postman use el llamado "Crear task" correspondiente al endpoint /api/tasks para cargar un video mp4, puede descarga videos de prueba de sitios web como "https://sample-videos.com/", la respuesta de este endpoint le indicara un numero de tarea que se ha creado
7. En postman use el llamado "Get Task" correspondiente al endpoint /api/tasks/:id, reemplazando el id por el que obtuvo en el paso anterior; Repita esta paso hasta que la respuesta indique que el procesamiento sea a completado (status=completed)
8. En postman use el llamado "Tasks" correspondiente al endpoint /api/tasks para obtener la lista de todas las tareas para el usuario

## Video de demostracion
https://drive.google.com/file/d/1VakPllISGQ-MJPzOlO5RSmtSpR4VPbLD/view?usp=sharing
