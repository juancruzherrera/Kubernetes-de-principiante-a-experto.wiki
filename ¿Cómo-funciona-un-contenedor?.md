Es un proceso que se ejecuta de manera aislada en un **namespace**

## Partes del Contenedor (Es lo que tenemos en Docker):

* IPC 
* Cgroups: controlar los recursos de un contenedor. 
* network: cada contenedor crea su propio namespace de contenedor, podemos decir que tiene su propia red.
* mount: nos permiten montar sistemas de archivos externos.
* uts: nos da la posibilidad de crear un hostname único.
* user
* pid

## Como se crea un POD, ¿Qué es?

Un pod es uno o mas contenedores que comparten namespace entre si, y estos son:

**Network**: el pod tendrá una sola IP porque esta compartiendo el namespace de red con los demás contenedores
Utilizando la IP del pod podemos acceder a los contenedores que posea.

**IPC entre contenedores (inter process com.)**: significa que los contenedores podrán ver los procesos del uno del otro
A vera los de B y viceversa. Esto lo hace de la siguiente manera: Levanta un contenedor dummy, toma el ID del  IPC de este contenedor, y lo comparte
con los contenedores (A y B).

**UTS (Hostname)**: esto significa que cada contenedor tendrá el mismo hostname, K8S lo hace levantando un contenedor temporal, toma el ID del UTS 
y lo comparte con los contenedores A y B (de nuestro ejemplo). 

El resto de las partes de un contenedor son INDEPENDIENTES.

_El pod en si mismo no corre, si los contenedores. El pod es solamente algo que esta alrededor de los contenedores para permitir la interacción_
_y la comunicación entre ellos._

## Crear PRIMER POD

Primero consultamos el estado de minikube con: 

`minikube status`

Si esta detenido lo iniciamos con `minikube start`

`kubectl run NAME --image=image`

Luego para verificar que se haya creado de forma correcta usaremos `kubectl get pods`

**Describe Pods**: este comando nos sirve para ver que sucedió con un objeto en el tiempo

Para poder ver una descripción de nuestro pod utilizamos:

`kubectl describe pod podtest`

## Eliminar PODS (shortname PO)

`kubectl delete pod podtest1`
pod "podtest1" deleted

### Obtener el YAML de un POD
Esto es el manifiesto de k8s, toda la declaración de como se creo el pod en la API de k8s.

`kubectl get pod podtest -o yaml`


## Kubectl exec
Con este comando podremos entrar a los contenedores. Y se compone de la siguiente forma

`kubectl exec -ti podtest -- sh`

Ingresaremos al pod (podtest) y a su vez a la terminal que tiene disponible nginx alpine (sh)

Donde -ti es Interactive y podtest es el nombre de nuestro pod.

**Un pod tiene un contenedor detrás. Cada pod tiene su propio filesystem distinto. Estos también se la pasan muriendo y creándose sucesivamente.**


