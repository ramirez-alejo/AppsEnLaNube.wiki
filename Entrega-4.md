# APLICACION WORKER ESCALABLE EN UN ENTORNO NUBE

## Diseño de la aplicación
### Diagrama de contexto
![Contexto](https://github.com/ramirez-alejo/AppsEnLaNube/assets/142316821/a3bada39-2af5-4334-b05b-63b699d3f0ca)

### Diagrma componente-conector
![componentes](https://github.com/ramirez-alejo/AppsEnLaNube/assets/142316821/4795a2ae-2d1c-4148-aac2-adbfb9537183)

### Diagrama de información
![informacion](https://github.com/ramirez-alejo/AppsEnLaNube/assets/142316821/64f9870c-0ba1-4672-a9bf-35231e869a8e)

### Diagrama de despliegue
![Despliegue](https://github.com/ramirez-alejo/AppsEnLaNube/assets/142316821/35e3dd80-bd6e-4040-b378-35fb9f50473e)




## Plan y ejecución de pruebas (Análisis de capacidad)

[E4- Análisis de capacidad.pdf](https://github.com/ramirez-alejo/AppsEnLaNube/files/15443654/E4-.Analisis.de.capacidad.pdf)



## Como ejecutar la aplicacion

### Prerequisitos
1. Cuenta de GCP, y 2 maquinas virtuales linux (Worker y WebApp)
2. Docker instalado en las 2 maquinas virtuales (Worker y WebApp)
3. Git instalado en las 2 maquinas virtuales (Worker y WebApp)
4. Base de datos postgres pre-existente
5. Crear servicio de bucket storage
6. Crear servicio de Pub/Sub 
6. Cuenta de servicio de GCP (ServiceAccount) con acceso al bucket storage y al Pub/Sub

### Ejecucion
1.  Dentro de las maquinas virtuales (Worker y WebApp), Clonar repo  -> sudo git clone https://github.com/ramirez-alejo/AppsEnLaNube.git
2. Ir a la carpeta de la aplicacion (Worker y WebApp) -> cd AppsEnLaNube/
3. Actualizar el archivo del ambiente con la ip o direccion de la base de datos y usuario, contraseña y las credenciales del "Secvice Account" (Worker y WebApp) -> sudo vi .env
4. Iniciar la aplicacion WebApp-> sudo docker componse up app-drones ( se dene iniciar para que las imagenenes creadas a partir de esta siempre inicien la app automaticamente)
4. Iniciar la aplicacion Worker-> sudo docker componse up app-drones 
5. Detener el WebApp y Generar un "instance group" a partir de la imagen del WebApp
5. Detener el Worker y Generar un "instance group" a partir de la imagen del Worker
6. Crear un balanceador de carga que apunte al "instance group" WebApp y tome nota de la ip publica.
7. Importe la coleccion de Postman "Apps en la Nube.postman_collection" presente en la raiz del repositorio
8. En postman use el llamado "signup" corespondiente al endpoint/api/auth/signup, registre un usuario de su preferencia
9. En postman use el llamado "login" corespondiente al endpoint/api/auth/login con las mimas credenciales utilizadas en el paso anterior (email y password)  para autenticarse
10. En postman use el llamado "Crear task" correspondiente al endpoint /api/tasks para cargar un video mp4, puede descarga videos de prueba de sitios web como "https://sample-videos.com/", la respuesta de este endpoint le indicara un numero de tarea que se ha creado
11. En postman use el llamado "Get Task" correspondiente al endpoint /api/tasks/:id, reemplazando el id por el que obtuvo en el paso anterior; Repita esta paso hasta que la respuesta indique que el procesamiento sea a completado (status=completed)
12. En postman use el llamado "Tasks" correspondiente al endpoint /api/tasks para obtener la lista de todas las tareas para el usuario

## Video de demostración
[Video](https://drive.google.com/file/d/129E6vDgllqNY_f1fgOho6tvCVnHcft9q/view?usp=sharing)

