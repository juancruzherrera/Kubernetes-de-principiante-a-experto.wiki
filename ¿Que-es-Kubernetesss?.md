**Lo primordial es tener un buen manejo de Docker**

Es una herramienta que nos permite administrar contenedores (Orquestador). Cuenta con un ecosistema grande y de rápido crecimiento.

¿Qué puede hacer Kubernetes?

Si un contenedor muere, otro debería iniciar
Service Discovery: para poder descubrir los contenedores del backend, y que el front haga una petición a un solo punto, el cual será el encargado de trasmitir la información a todos los contenedores

Rollouts and Rollbacks: es como hacer un despliegue de una nueva versión sin Down-time, y como hacer un rollback, como volver a la versión anterior si nuestro roll-out haya salido mal. K8S nos permite hacer rollouts SIN down-time y hacer rollback a una versión X en el tiempo, de manera rápida.

Optimización de recursos en los nodos: significa que cuando k8s va a colocar un contenedor en alguna VM, este la va a escanear para ver cual es la maquina menos estresada, mejor calificada, con menos carga, con mas recursos disponibles, etc. Este trabajo lo hace K8S por si mismo.

Self-Healing: este es el hecho de crear un contenedor nuevo cuando se muera un contenedor.

Todo esto es a grandes rasgos lo que puede hacer K8S, pero ofrece mas posibilidades.
