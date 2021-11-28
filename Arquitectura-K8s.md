k8s se divide en:

# Primer Nivel 

## Master: Donde esta el cerebro de k8s (centro de operaciones), la parte que procesa y da las ordenes, este se comunica y controla los Nodos
Dentro de el encontramos la API (aplication programing interface), osea que puedo conectarme a un servicio por medio de una API.

En este caso con K8S con su API. Puedo pedir un contenedor de apache corriendo, y que decida K8s en que nodo correrlo. Nos comunicamos mediante el comando **KUBECTL ** (es el equivalente a Docker).
Dicha API acepta llamados en formato JSON (request)

KUBE-SCHEDULER: el que se encarga de colocar las cosas donde deben ir.

Apoyados en el grafico, enviamos un request a la API pidiendo la creación de algo, este se comunica con el Scheduler para que lo organice en el o los nodos qeu crea conveniente. Si no hay un nodo disponible con las especificaciones pedidas, el sch va a dejar el pedido de la API en pendiente, cuando aparezca un nodo con los recursos necesarios para correr ese contenedor, lo va a ubicar.

## Nodos: estos pueden ser maquinas Virtuales o físicas, maquinas donde podamos correr contenedores.

