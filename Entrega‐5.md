# MIGRACIÓN DE UNA APLICACIÓN WEB A UNA PLATAFORMA PAAS EN LA NUBE PÚBLICA

## Arquitectura de la aplicación
### Diagrama de contexto

![image](https://github.com/ramirez-alejo/AppsEnLaNube/assets/142316821/e1b6a4ed-57a9-4b22-9361-97a68fb3eebc)

### Diagrama de componentes
![image](https://github.com/ramirez-alejo/AppsEnLaNube/assets/142316821/3fdb783c-4780-4aa2-be6c-10f4e641f665)

### Diagrama de información
![image](https://github.com/ramirez-alejo/AppsEnLaNube/assets/142316821/63838778-cfa6-47fa-ba32-183708a096a5)

### Diagrama de despliegue
![image](https://github.com/ramirez-alejo/AppsEnLaNube/assets/142316821/ab1aa2f4-bace-4367-90b3-d8d383492382)


## Plan y ejecución de pruebas (Análisis de capacidad)

[E5- Análisis de capacidad.pdf](https://github.com/ramirez-alejo/AppsEnLaNube/files/15445758/E4-.Analisis.de.capacidad.pdf)



## Como ejecutar la aplicacion

### Prerequisitos
1. Cuenta de GCP
2. Base de datos postgres pre-existente
3. Crear servicio de bucket storage
4. Crear servicio de Pub/Sub 
5. Cuenta de servicio de GCP (ServiceAccount) con acceso al bucket storage y al Pub/Sub
6. Crear cloud function utilizando los archivos de la capeta "[app-drones-worker-function](https://github.com/ramirez-alejo/AppsEnLaNube/tree/Entrega-5/app-drones-worker-function)"
7. Crear Cloud Run para la capa web (esto genera un repositorio de artefactos), compilar (docker build) la imagen de la capa web, autenticarse en la line de comandos (gcp CLI) y hacer push de la imagen como artefacto
8. Desplegar a cloud run el artefacto que se publico en el paso anterior actualizando las variables de entorno


### Ejecucion
7. Importe la coleccion de Postman "Apps en la Nube.postman_collection" presente en la raiz del repositorio
8. En postman use el llamado "signup" corespondiente al endpoint/api/auth/signup, registre un usuario de su preferencia
9. En postman use el llamado "login" corespondiente al endpoint/api/auth/login con las mimas credenciales utilizadas en el paso anterior (email y password)  para autenticarse
10. En postman use el llamado "Crear task" correspondiente al endpoint /api/tasks para cargar un video mp4, puede descarga videos de prueba de sitios web como "https://sample-videos.com/", la respuesta de este endpoint le indicara un numero de tarea que se ha creado
11. En postman use el llamado "Get Task" correspondiente al endpoint /api/tasks/:id, reemplazando el id por el que obtuvo en el paso anterior; Repita esta paso hasta que la respuesta indique que el procesamiento sea a completado (status=completed)
12. En postman use el llamado "Tasks" correspondiente al endpoint /api/tasks para obtener la lista de todas las tareas para el usuario

## Video de demostración
[Video Funcionalidad](https://drive.google.com/file/d/1wNz4HlZ3JpwHxNYvEQF5Rxxq2DVhGuAh/view?usp=sharing)
[Video Analisis de Capacidad](https://drive.google.com/file/d/1h-SM4NbXuVuD1-YOa1NMBx0XIwK8NGTx/view)

