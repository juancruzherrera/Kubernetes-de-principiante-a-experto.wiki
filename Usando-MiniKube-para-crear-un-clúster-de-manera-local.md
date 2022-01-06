Utilizaremos Minikube, que nos permite simular o crear un clúster muy pequeño de manera local, con este mismo vamos a tener todas las bases para aprender a utilizar k8s. _Solo tendremos un nodo y un master_.

Lo primero que haremos será instalar [Minikube](https://v1-18.docs.kubernetes.io/docs/tasks/tools/install-minikube/), mediante el siguiente enlace:

Lo primero que vamos a ejecutar es el comando, el cual nos va a validar para que tengamos soporte de virtualización, si el output es vacío significa que podemos seguir adelante.

`grep -E --color 'vmx|svm' /proc/cpuinfo`

Para instalar MiniKube, antes que nada debemos instalar **Kubectl**, esta es la herramienta de comando con la que vamos a hablar con la API de k8s. 
Mediante el sig. [enlace](https://v1-18.docs.kubernetes.io/docs/tasks/tools/install-kubectl/#install-kubectl-on-linux) podremos descargarlo.

1. Instalamos con el comando:

`curl -LO "https://storage.googleapis.com/kubernetes-release/release/$(curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt)/bin/linux/amd64/kubectl"`

Lo que va a hacer es descargar el binario de kubectl.

2. Con este comando vamos a darle permisos de ejecución al binario descargado en el paso anterior. 

`chmod +x ./kubectl`

3. Movemos kubctl hacia nuestro path:

`sudo mv ./kubectl /usr/bin/kubectl`

4. Para probar si tenemos instalado de forma correcta kubectl probamos con el siguiente comando:

`kubectl version`

Para saber que funciona correctamente nos aparecerá el mensaje: 

"**Client Version: version.Info{Major:"1", Minor:"22", GitVersion:"v1.22.4", GitCommit:"b695d79d4f967c403a96986f1750a35eb75e75f1", GitTreeState:"clean", BuildDate:"2021-11-17T15:48:33Z", GoVersion:"go1.16.10", Compiler:"gc", Platform:"linux/amd64"}**
**The connection to the server localhost:8080 was refused - did you specify the right host or port?**"

**Instalando Minikube nos encontramos con el siguiente error**

`Exiting due to GUEST_MISSING_CONNTRACK: Sorry, Kubernetes 1.20.2 requires conntrack to be installed in root's path`

Esto se nos dio al utilizar minikube start --vm-driver=none (asignar none para que utilice Docker)

Se reparo con el siguiente comando:

`sudo apt-get install -y conntrack`

Luego de iniciar minikube, para ver si funciona de forma correcta usamos el comando:

`kubectl get nodes `

NAME   STATUS   ROLES                  AGE   VERSION
k8s    Ready    control-plane,master   16m   v1.22.3

Si hicimos todo de forma correcta aparecerá eso. Sino tendremos que volver a revisar las instalaciones.

**Para detener el cluster usamos**

`minikube stop`

## Instalamos [Docker](https://docs.docker.com/engine/install/ubuntu/) (Ubuntu 18.04 LTS)

1. Desinstalamos versiones anteriores con el sig. comando:

`sudo apt-get remove docker docker-engine docker.io containerd runc`

## Instalaremos usando el repositorio

1. Actualizaremos e instalaremos desde el repositorio de Docker

`sudo apt-get update`

`sudo apt-get install \
     ca-certificates \
     curl \
     gnupg \
     lsb-release`

2. Añadimos la key GPG oficial de Docker

`curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg`

3. Le indicaremos a Ubuntu que el respositorio quede estable:

`echo \
"deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu \
$(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null`

Instalamos Docker Engine (-y es para que lo haga sin pedirnos aceptar):

`sudo apt-get install docker-ce docker-ce-cli containerd.io -y`

**Acabamos de instalar Docker en Ubuntu 18.04 LTS**, ahora hacemos unas configuraciones adicionales:

`sudo systemctl start docker`

`sudo systemctl enable docker`

Estos comandos son para que docker se inicie cada vez que la computadora encienda.

Y por ultimo agregamos los usuarios al grupo de docker, de forma que no necesitemos estar en sudo para ejecutar docker:

`sudo usermod -aG docker root`

Y asi con todos los usuarios que queramos.















