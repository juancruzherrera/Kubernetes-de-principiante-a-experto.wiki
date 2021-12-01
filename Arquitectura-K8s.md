k8s se divide en:

# Primer Nivel 

## Master: Donde esta el cerebro de k8s (centro de operaciones), la parte que procesa y da las ordenes, este se comunica y controla los Nodos
Dentro de el encontramos la **API **(aplication programing interface), osea que puedo conectarme a un servicio por medio de una API.

En este caso con K8S con su API. Puedo pedir un contenedor de apache corriendo, y que decida K8s en que nodo correrlo. Nos comunicamos mediante el comando **KUBECTL ** (es el equivalente a Docker).
Dicha API acepta llamados en formato JSON (request)

**KUBE-SCHEDULER**: el que se encarga de colocar las cosas donde deben ir.
Entonces la tarea de este es decidir donde colocar los contenedores dependiendo los recursos de las maquinas.

Apoyados en el grafico, enviamos un request a la API pidiendo la creación de un contenedor (por ej.: Apache, especificando que puertos, con cierta imagen), este se comunica con el Scheduler para que lo organice en el o los nodos que crea conveniente, si tengo miles de nodos, el scheduler toma los 15 primeros y los escanea en busca de nodos con buenos recursos. Si no hay un nodo disponible con las especificaciones pedidas, el scheduler va a dejar el pedido (el contenedor) de la API en pendiente, cuando aparezca un nodo con los recursos necesarios para correr ese contenedor (pod), lo va a ubicar.

## Nodos ##: estos pueden ser maquinas Virtuales o físicas, maquinas donde podamos correr contenedores. Dentro de cada nodo (VM o Física), existe un servicio llamado **KUBELET**, el cual es un servicio que corre en cada una de las maquinas. Este es el responsable de:
1. Recibir información del Master
2. Enviar información del Master

1. Entonces, tenemos armado nuestro contenedor, sabemos a que nodo va, que características posee, que imagen, etc, K8S desde el Master envía esa información al nodo correspondiente, a **KUBELET **y este se encarga de procesarla y hacerla real en el clúster.

2. Por otro lado, envía estadísticas al API Server del Master, indicando su estado, su cantidad de memoria. Podemos decir que es la puerta de comunicación entre el Master y los Nodos.

**KUBE-PROXY**: Es el encargado de la red en K8S dentro de cada nodo, de hacer la comunicación interna entre contenedores.

**CONTAINER-RUNTIME**: Significa el runtime que vamos a utilizar para manejar contenedores, cada nodo debe tenerlo instalado (Docker, Cri-o, RKT)

**KUBE-CONTROLLER**: el controller tiene varias responsabilidades, estar pendiente de que los nodos no se caigan, y si se caen levantar uno nuevo

Dentro de si tiene:

* Node Controller: es el que se encarga de levantar una maquina si se cae.
* Replication Controller: es el encargado de mantener todo lo que sea replica en el clúster
* Endpoint Controller: abarca temas de servicios y pods a nivel de redes.
* Service Account y Tokens Controller (estos dos son para temas de autenticación para cuando hagamos llamados a la API)


**ETCD** Base de datos de K8s

Este es un componente primordial dentro del Master, es una base de datos en donde el clúster almacena los datos, Backups, configuraciones, estado y demás.


_**En K8S no son contenedores, son PODS. Un pod básicamente es un contenedor, pero no lo es, porque en un pod pueden haber varios contenedores**_

**Conclusión de la arquitectura de Kubernetes**






