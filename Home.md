## Integrantes

| Integrante | Email | Usuario de Github |
|----------|----------|----------|
| David Caycedo Dajud   | d.caycedod@uniandes.edu.co   | DavidCdajud  | 
| Jhosmary Alarcón   | ja.alarcon2@uniandes.edu.co   | jhosalarcon  |
| Erik Olier   | e.olierq@uniandes.edu.co   | Erikolierq   | 
| Javier Acevedo   | ja.acevedob1@uniandes.edu.co  | Javier-andres-dev|

***

# Semana 2

### * Tecnologías + SLAs detrás de un servicio de nube

- [Documento](https://uniandes-my.sharepoint.com/:b:/g/personal/d_caycedod_uniandes_edu_co/EYb_LVgmnVJFsTef0ccTDKoB1NzskpH_aGI--uxgUI4AcA?e=qKbBfz)

- [Presentación PPT](https://uniandes-my.sharepoint.com/:b:/g/personal/ja_alarcon2_uniandes_edu_co/EXaQWai0G8FIoAnUK1qBxGcBClnBpJNbIpPitok8UEEHiw?e=2YGCni)

- [Sustentación en vídeo](https://ugc.padletcdn.com/uploads/padlet-uploads/2415529495/6a354640c50a038e4633505f06148609/Epic_Games.mp4?expiry_token=5WaHZRdGG3LkUVQGy3SZ-zdRtq89aJeottSBaF_Hii8EGDVBG-vnLc5ZfL_2GiKosWMOCkHArMcc8LorETHcZ5FFphkTzj0jxbAW1zdG7n1hK3owclc9PVipduZJ7r7Q0fZ1hpIjCQ_ufVpeQC__wcdz4HYxH2ErMixh2yBbMHnS0cGMldNAg12J1n2lMZLl2FBXkDqElC6oLuUf64_z_g==)

### * Análisis de capacidad

- [Documento](https://uniandes-my.sharepoint.com/:b:/g/personal/ja_alarcon2_uniandes_edu_co/ET2P9qh8atVHvGDlvKdLHDoBjgbssizDGXjh_vpDlUBTfg?e=STPyfj)

### * Arquitectura 
![imagen](https://github.com/Erikolierq/MISW4204_BackEndRest_24/assets/9093509/0720d49e-81c1-428f-a94b-33632d3e1e32)

### * Documentación de postman
[Documentacion en Postman](https://uniandes-my.sharepoint.com/:u:/g/personal/ja_alarcon2_uniandes_edu_co/ESg2Ypp_RbhMjJJce9ZrpEwBnfGCZWSGKPSOdTR3f1i8LQ?e=uHyipL )

### * Sustentación semana 2: Presentada en vivo al tutor el jueves 18 abril 3:30pm 


***

# API REST- Flask (VideoApp)
API REST - Flask. Esta es una API básica que proporciona varios endpoints, para autenticar y registrar usuarios ,ademas de la posibilidad de carga de videos que deseen sus usuarios Esta aplicación está desarrollada para el curso de Desarrollo de Soluciones Cloud. 

# VM de despliegue 

* Se debera contar con una maquina que tenga las siguientes especificaciones 
> *  ```OS : Ubuntu 20.04```
> *  ```Vcpu : 3```
> *  ```Ram  : 8 gb```
> *  ```HDD : 25gb```

* El ambiente deberá contar con las siguientes parametros instalados 
> *  ```Python 3.8.2 o superior```
> *  ```Pip```
> *  ```Git```
> *  ```venv```

* Descargar el proyecto de Git 
> * ```$ git clone https://github.com/Erikolierq/MISW4204_BackEndRest_24.git``` 


Para ejecutar la aplicación siga las siguientes instrucciones: 

## Instalar dependecias de proyecto
> * ```$ python3 -m venv nuevo_ambiente```
> * ```$ source nuevo_ambiente/bin/activate```
> * ```$ cd flaskr```
> * ```$ pip install -r requirements.txt```
> * ```$ mkdir videos```

## Ejecutar
> * ```$ flask run -h 0.0.0.0```

## Consumir los servicios
* Utilice Postman (o una herramienta equivalente) para realizar solicitudes post a los endpoints disponibles. 
> * Ruta Endpoint 1 [POST]: ```http://ip_servidor:5000/api/auth/singup```
> * Ruta Endpoint 2 [POST]: ```http://ip_servidor:5000/api/auth/login```
> * Ruta Endpoint 3 [POST]: ```http://ip_servidor:5000/api/tasks```
> * Ruta Endpoint 4 [GET]: ```http://ip_servidor:5000/api/tasks```
> * Ruta Endpoint 5 [POST]: ```http://ip_servidor:5000/api/task/id```
> * Ruta Endpoint 6 [DEL]:```http://ip_servidor:5000/api/task/id```

***

# Semana 3

### Sustentación semana 3:

[Video](https://uniandes-my.sharepoint.com/:v:/g/personal/d_caycedod_uniandes_edu_co/ES4T6DfQxnFOu0wOe4Ntn6wBopvtje5d0TIlzpp_NjXmAw?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=4fgdfa)

### Reporte de performance

[E1-Análisis de capacidad.pdf](https://github.com/Erikolierq/MISW4204_BackEndRest_24/files/15056547/E1-Analisis.de.capacidad.pdf)

### Arquitectura APP

[E2-Arquitectura de la aplicación.pdf](https://github.com/Erikolierq/MISW4204_BackEndRest_24/files/15057180/E2-Arquitectura.de.la.aplicacion.pdf)

***
# Semana 5

### Sustentación semana 5: 

[Video](https://uniandes-my.sharepoint.com/:v:/g/personal/ja_alarcon2_uniandes_edu_co/EbgHdjcCnw1Nq7WjHM5ee0MB1iqVtPIwPCwY77gTAPGfMQ?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=Y0R1cm)

### Reporte de performance con escalabilidad y comparación: 

[E2-Análisis de capacidad.pdf](https://github.com/Erikolierq/MISW4204_BackEndRest_24/files/15215596/E2-Analisis.de.capacidad.pdf)

### Arquitectura APP:
[E3-Arquitectura de la aplicación.pdf](https://github.com/Erikolierq/MISW4204_BackEndRest_24/files/15215666/E3-Arquitectura.de.la.aplicacion.pdf)

***

# Semana 6

### Sustentación semana 6: 

[Video](https://uniandes-my.sharepoint.com/:v:/r/personal/e_olierq_uniandes_edu_co/Documents/Grabaciones/MISO-202412-20240512_204126-Grabaci%C3%B3n%20de%20la%20reuni%C3%B3n.mp4?csf=1&web=1&e=CpvxJH)

### Análisis de capacidad

[E4-Analisis.de.capacidad.pdf](https://github.com/Erikolierq/MISW4204_BackEndRest_24/files/15288842/E4-Analisis.de.capacidad.pdf)


### Arquitectura APP:

[E4-Arquitectura de la aplicación.pdf](https://github.com/Erikolierq/MISW4204_BackEndRest_24/files/15288825/E4-Arquitectura.de.la.aplicacion.pdf)


# Semana 8

### Sustentación semana 8: 

[Video](https://uniandes-my.sharepoint.com/:v:/g/personal/ja_alarcon2_uniandes_edu_co/EW_Ms92Y5zJImf0pEBZ9U0sBpCG22W--1kazVISzZUriew?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=OID7gk)

### Análisis de capacidad

[E5-Analisis de capacidad.pdf](https://github.com/Erikolierq/MISW4204_BackEndRest_24/files/15450014/E5-Analisis.de.capacidad.pdf)



### Arquitectura APP:

Arquitectura de la aplicación

[E5-Arquitectura de la aplicación.pdf](https://github.com/Erikolierq/MISW4204_BackEndRest_24/files/15450430/E5-Arquitectura.de.la.aplicacion.pdf)

