# APLICACIONES WEB ESCALABLES EN UN ENTORNO NUBE

## Diseño de la aplicación
### Diagrama de contexto
![Contexto](https://github.com/ramirez-alejo/AppsEnLaNube/assets/142316821/52444e8c-5e5d-4367-8d0d-b6c6e0d79887)

### Diagrma componente-conector
![componentes](https://github.com/ramirez-alejo/AppsEnLaNube/assets/142316821/65feb5b9-cb9d-4f12-ae92-56276256dc31)

### Diagrama de información
![informacion](https://github.com/ramirez-alejo/AppsEnLaNube/assets/142316821/66e3b823-4fd1-42b1-9d75-ba7c9e4d8989)

### Diagrama de despliegue
![image](https://github.com/ramirez-alejo/AppsEnLaNube/assets/142316821/c05d4d73-9ddf-41bd-9c7c-33e2b8ba7941)


## Plan y ejecución de pruebas (Análisis de capacidad)

[E1- Análisis de capacidad.pdf](https://github.com/ramirez-alejo/AppsEnLaNube/files/15064444/E1-.Analisis.de.capacidad.pdf)


## Como ejecutar la aplicacion

### Prerequisitos
1. Cuenta de GCP, y 4 maquinas virtuales linux (Storage, Rabbit, Worker y WebApp)
2. Docker instalado en 3 de las maquinas virtuales (Rabbit, Worker y WebApp)
3. Git instalado en 3 de las maquinas virtuales (Rabbit, Worker y WebApp)
4. Base de datos postgres pre-existente

### Ejecucion
1.  Dentro de las maquinas virtuales (Rabbit, Worker y WebApp), Clonar repo  -> sudo git clone https://github.com/ramirez-alejo/AppsEnLaNube.git
2. Ir a la carpeta de la aplicacion (Rabbit, Worker y WebApp) -> cd AppsEnLaNube/
3. Ir a la branch donde se encuentra el codigo configurado para el despliegue independiente (Rabbit, Worker y WebApp) -> sudo git checkout IsolatedComponents
4. Actualizar el archivo del ambiente con la ip o direccion de la base de datos y usuario, contraseña y la ip del servidor de rabbit (Worker y WebApp)(Para el caso del Worker y WebApp) -> sudo vi .env
5. Configurar el NFS, como servidor para el caso de la maquina storage y como cliente para el caso de las maquinas Worker y WebApp.
6.Iniciar la aplicacion (Rabbit, Worker y WebApp) -> sudo docker componse up <nombre de la app> (remplace <nombre de la app> por "rabbit", "app-drones" o "app-drones-worker")
7. Verifique que el puerto 6000 esta expuesto en la maquina WebApp (app-drones) y tome nota de la ip publica
Importe la coleccion de Postman "Apps en la Nube.postman_collection" presente en la raiz del repositorio
8. En postman use el llamado "signup" corespondiente al endpoint/api/auth/signup, registre un usuario de su preferencia
9. En postman use el llamado "login" corespondiente al endpoint/api/auth/login con las mimas credenciales utilizadas en el paso anterior (email y password)  para autenticarse
10. En postman use el llamado "Crear task" correspondiente al endpoint /api/tasks para cargar un video mp4, puede descarga videos de prueba de sitios web como "https://sample-videos.com/", la respuesta de este endpoint le indicara un numero de tarea que se ha creado
11. En postman use el llamado "Get Task" correspondiente al endpoint /api/tasks/:id, reemplazando el id por el que obtuvo en el paso anterior; Repita esta paso hasta que la respuesta indique que el procesamiento sea a completado (status=completed)
12. En postman use el llamado "Tasks" correspondiente al endpoint /api/tasks para obtener la lista de todas las tareas para el usuario

## Video de demostracion
[Video](https://drive.google.com/file/d/1KWmf6d2KtPi7ZUK2y1SLHTA0E9BS2bSY/view?usp=sharing)
