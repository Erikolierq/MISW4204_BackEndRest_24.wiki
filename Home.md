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

***

# API REST- Flask (VideoApp)
API REST - Flask. Esta es una API básica que proporciona varios endpoints, para autenticar y registrar usuarios ,ademas de la posibilidad de carga de videos que deseen sus usuarios Esta aplicación está desarrollada para el curso de Desarrollo de Soluciones Cloud. 

# VM de despliegue 

* Se debera contar con una maquina que tenga las siguientes especificaciones 
> * * OS : Ubuntu 20.04
> * * Vcpu : 3
> * * Ram  : 8 gb
> * * HDD : 25gb

* El ambiente deberá contar con las siguientes parametros instalados 
> *  Python 3.8.2 o superior
> *  Pip
> *  Git

* Descargar el proyecto de Git 
> * ```$ git clone https://github.com/Erikolierq/MISW4204_BackEndRest_24.git``` 


Para ejecutar la aplicación siga las siguientes instrucciones: 

## Instalar dependecias de proyecto

* ```$ python3 -m venv nuevo_ambiente```
* ```$ source nuevo_ambiente/bin/activate```

## Instalar las dependencias
* ```$ pip install flask``` 
* ```$ pip install flask-restful```
* ```$ pip install flask-marshmallow```

## Configurar variables de entorno
* ```$ export FLASK_APP=app.py```
* ```$ export FLASK_DEBUG=1```
* ```$ export FLASK_ENV=development```

## Ejecutar
* ```$ flask run -h 0.0.0.0```

## Consumir los servicios
* Utilice Postman (o una herramienta equivalente) para realizar solicitudes post a los endpoints disponibles. 
* Ruta Endpoint 1 [POST]: ```http://ip_servidor:5000/cipher```
* Ruta Endpoint 2 [POST]: ```http://ip_servidor:5000/decipher```
* Ambos Endpoints requieren un JSON con el siguiente formato:  
```{"message" : "Texto a Cifrar/Descifrar", "key": "llave para Cifrar/Descifrar"}```

## Pruebas de Carga (Básicas)
### Instalar Apache Benchmark
* ```$ sudo apt-get install apache2-utils```  
### Crear archivos JSON
* Crear un archivo JSON de ejemplo (En el repositorio encontrará un par de ejemplos disponibles):  
```{"message" : "Texto a Cifrar/Descifrar", "key": "llave para Cifrar/Descifrar"}```
### Ejecución del comando 
* ```$ ab -n 1000 -c 100 -p data-cifrar.json -T application/json -rk http://ip_servidor:5000/cipher```
* ```$ ab -n 1000 -c 100 -p data-descifrar.json -T application/json -rk http://ip_servidor:5000/decipher```  

donde:
* ```-k (keepAlive)```. Realizar múltiples solicitudes dentro de una sesión HTTP, funcionalidad de los navegadores por la naturaleza
* ```-r (flag)```. Indica que la conexión (socket) no se cierra al recibir errores
* ```-n (requests)```. Número total de solicitudes para ejecutar
* ```-c (concurrency)```. Cantidad de conexiones concurrentes
* ```-p (file.json)```. JSON que se envia en el cuerpo del request
* ```-T application/json```. Especifica la estructura de datos del body


# Cifrado RC4 basado en el proyecto:
* [https://github.com/g2jun/RC4-Python](https://github.com/g2jun/RC4-Python)
