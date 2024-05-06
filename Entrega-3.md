# APLICACIONES WEB ESCALABLES EN UN ENTORNO NUBE

## Diseño de la aplicación
### Diagrama de contexto
![Contexto](https://github.com/ramirez-alejo/AppsEnLaNube/assets/142316821/33edfb5f-3362-42a2-baec-dce84d83fb75)

### Diagrma componente-conector
![Componentes](https://github.com/ramirez-alejo/AppsEnLaNube/assets/142316821/d418dc59-6378-4e83-aea5-329b02530260)

### Diagrama de información
![Información](https://github.com/ramirez-alejo/AppsEnLaNube/assets/142316821/e0d676df-5951-4d19-a6fb-066fc2ba3977)

### Diagrama de despliegue
![Despliegue](https://github.com/ramirez-alejo/AppsEnLaNube/assets/142316821/728b8040-8727-4d42-a991-b526e6a9585c)



## Plan y ejecución de pruebas (Análisis de capacidad)
[E2- Análisis de capacidad.pdf](https://github.com/ramirez-alejo/AppsEnLaNube/files/15215226/E2-.Analisis.de.capacidad.pdf)



## Como ejecutar la aplicacion

### Prerequisitos
1. Cuenta de GCP, y 3 maquinas virtuales linux (Rabbit, Worker y WebApp)
2. Docker instalado en las 3 maquinas virtuales (Rabbit, Worker y WebApp)
3. Git instalado en las 3 maquinas virtuales (Rabbit, Worker y WebApp)
4. Base de datos postgres pre-existente
5. Crear servicio de bucket storage
6. Cuenta de servicio de GCP (ServiceAccount) con acceso al bucket storage

### Ejecucion
1.  Dentro de las maquinas virtuales (Rabbit, Worker y WebApp), Clonar repo  -> sudo git clone https://github.com/ramirez-alejo/AppsEnLaNube.git
2. Ir a la carpeta de la aplicacion (Rabbit, Worker y WebApp) -> cd AppsEnLaNube/
3. Ir a la branch donde se encuentra el codigo configurado para el despliegue independiente (Rabbit, Worker y WebApp) -> sudo git checkout IsolatedComponentsScaling
4. Actualizar el archivo del ambiente con la ip o direccion de la base de datos y usuario, contraseña y la ip del servidor de rabbit y las credenciales del "Secvice Account" (Worker y WebApp) -> sudo vi .env
5. Iniciar la aplicacion WebApp-> sudo docker componse up app-drones ( se dene iniciar para que las imagenenes creadas a partir de esta siempre inicien la app automaticamente)
5. Detener el WebApp y Generar un "instance group" a partir de la imagen del WebApp
5. Crear un abalanceador de carga que apunte al "instance group" y tome nota de la ip publica.
6.Iniciar la aplicacion (Rabbit, Worker) -> sudo docker componse up <nombre de la app> (remplace <nombre de la app> por "rabbit" o "app-drones-worker")
Importe la coleccion de Postman "Apps en la Nube.postman_collection" presente en la raiz del repositorio
8. En postman use el llamado "signup" corespondiente al endpoint/api/auth/signup, registre un usuario de su preferencia
9. En postman use el llamado "login" corespondiente al endpoint/api/auth/login con las mimas credenciales utilizadas en el paso anterior (email y password)  para autenticarse
10. En postman use el llamado "Crear task" correspondiente al endpoint /api/tasks para cargar un video mp4, puede descarga videos de prueba de sitios web como "https://sample-videos.com/", la respuesta de este endpoint le indicara un numero de tarea que se ha creado
11. En postman use el llamado "Get Task" correspondiente al endpoint /api/tasks/:id, reemplazando el id por el que obtuvo en el paso anterior; Repita esta paso hasta que la respuesta indique que el procesamiento sea a completado (status=completed)
12. En postman use el llamado "Tasks" correspondiente al endpoint /api/tasks para obtener la lista de todas las tareas para el usuario

## Video de demostración
[Video](https://drive.google.com/file/d/1FFp9egH-sO1F8YsSC02HP5z-0J3U7h-0/view?usp=sharing)
