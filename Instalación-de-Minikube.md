En esta sección mostrare como instalar [Minikube](https://v1-17.docs.kubernetes.io/docs/tasks/tools/install-minikube/)  en Docker (ya que estamos trabajando con Virtual Box), aclaro que al momento de hacerlo usaremos la **versión 1.17**

### Instalando Minikube vía descarga directa

Usaremos el siguiente comando:

`curl -Lo minikube https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64 \`
  `&& chmod +x minikube`

Una vez termine utilizaremos el siguiente comando el cual nos moverá la carpeta de Minikube a la carpeta seleccionada:

sudo mv minikube /usr/bin

Confirmación de la instalación, si nos devuelve un vacío significa que esta instalado de forma correcta y no esta corriendo nada.

`minikube status`



