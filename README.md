# Tarea Corta I: Docker, Kubernetes y Helm

**Tecnológico de Costa Rica**
Escuela de Ingeniería en Computación
Redes (IC 7602), Verano 2026-2027

**Estudiantes:**

- David Zamora Barrantes
- Diego Zamora Bustos

**Video de la tarea:** https://youtu.be/qV40v63uBac

---

## 1. ¿De qué trata este proyecto?

En esta tarea se aprendió a construir, empaquetar, desplegar y administrar aplicaciones usando Docker, Kubernetes, kubectl y Helm. Se hizo en tres partes:

1. **Docker:** crear dos imágenes (una API en Python con Flask y un programa en C) y subirlas a Docker Hub.
2. **kubectl:** crear pods, un deployment y un service en Kubernetes, y ver cómo se comunican.
3. **Helm:** automatizar los despliegues con tres Helm Charts (`bootstrap`, `persistent` y `app`).

## 2. Estructura del repositorio

```
TC1/
├── README.md
├── RECOMENDACIONES.md           # 10 recomendaciones y conclusiones
└── T1/
    ├── docker/
    │   ├── api/                 # API en Flask
    │   │   ├── Dockerfile
    │   │   └── app/
    │   │       ├── app.py
    │   │       └── requirements.txt
    │   └── c-app/               # Programa en C que imprime la hora
    │       ├── Dockerfile
    │       └── app/app.c
    ├── k8s/                     # Archivos para kubectl
    │   ├── pod1.yaml
    │   ├── pod2.yaml
    │   ├── pod3.yaml
    │   ├── deployment.yaml
    │   └── service.yaml
    └── helm/
        ├── bootstrap/           # Namespaces y operador de Elastic
        ├── persistent/          # Elasticsearch y Kibana
        ├── app/                 # nginx, API y capp
        └── values/nereo.yaml    # Valores para una segunda instalación de app
```

## 3. Prerrequisitos

Se usó Ubuntu 24.04. Hay que tener instalado:

| Herramienta | Versión usada |
|---|---|
| Docker Desktop (con Kubernetes activado) | 4.103.0 |
| kubectl | 1.35 |
| Helm | 4.3.3 |
| Git | cualquiera reciente |
| curl, wget, telnet, Postman | para probar la API |

Además:

- Una cuenta de Docker Hub (el usuario usado fue `dizabu`).
- En Docker Desktop, ir a *Settings → Resources* y subir la **memoria a 8 GB**. Con la memoria por defecto (unos 4.5 GB) Elasticsearch no alcanza a arrancar.
- Activar Kubernetes en *Settings → Kubernetes*.

Para comprobar que Kubernetes está listo:

```bash
kubectl get nodes
```

Debe aparecer el nodo `docker-desktop` con estado `Ready`.

## 4. Cómo ejecutar el proyecto

Primero se clona el repositorio:

```bash
git clone https://github.com/Dizabu/TC1.git
cd TC1
```

### 4.1 Docker (sección 5.1)

**Construir y publicar las imágenes.** Hay que cambiar `dizabu` por el usuario propio de Docker Hub.

```bash
docker login

cd T1/docker/api
docker build -t dizabu/api .
docker push dizabu/api

cd ../c-app
docker build -t dizabu/capp .
docker push dizabu/capp
```

Una imagen es un paquete con el programa y todo lo que necesita para correr. El `Dockerfile` son las instrucciones para armarla.

**Ejecutar la API:**

```bash
docker run --name api -p 8080:8080 dizabu/api:latest
```

La opción `-p 8080:8080` conecta el puerto 8080 de la computadora con el 8080 del contenedor. Si el puerto 8080 ya está ocupado por otro programa, se puede usar otro puerto en el lado izquierdo, por ejemplo `-p 8081:8080`.

Para detenerla se usa `Ctrl+C`. Antes de volver a correrla hay que borrar el contenedor viejo con `docker rm api`.

**Ejecutar el programa en C:**

```bash
docker run --name capp dizabu/capp:latest
```

Imprime la fecha y la hora cada 5 segundos. También se detiene con `Ctrl+C`.

**Probar la API** (con el puerto 8080; si se usó otro, cambiarlo):

```bash
curl "http://localhost:8080/hola?name=Diego"
wget -qO- "http://localhost:8080/hola?name=Diego"
```

También se puede abrir esa dirección en el navegador o hacer la petición GET desde Postman. La respuesta es:

```json
{"mensaje":"Hola Diego desde localhost dice Turing"}
```

Con telnet se escribe la petición a mano:

```bash
telnet 127.0.0.1 8080
```

Al conectar, se escribe la siguiente línea y se presiona Enter **dos veces** (la segunda es una línea en blanco que indica el final de la petición):

```
GET /hola?name=Nereo HTTP/1.1
```

### 4.2 kubectl (sección 5.2)

```bash
kubectl create namespace ns1
kubectl create namespace ns2
kubectl create namespace ns3

kubectl apply -f T1/k8s/pod1.yaml
kubectl apply -f T1/k8s/pod2.yaml
kubectl apply -f T1/k8s/pod3.yaml
kubectl get pods -n ns1
kubectl get pods -n ns2
kubectl get pods -n ns3
```

**Nota sobre `pod2.yaml`:** la imagen `centos:latest` ya no existe en Docker Hub y el pod queda con el error `ImagePullBackOff`. Se arregla cambiando la imagen a `centos:7` y volviendo a aplicar el archivo. El archivo del repositorio ya tiene `centos:7`.

**Probar la comunicación entre pods.** Se entra a un pod y se instalan las herramientas de red:

```bash
kubectl exec --stdin -n ns1 --tty pod -- /bin/bash
apt-get update -y && apt-get install -y iputils-ping dnsutils traceroute iproute2 curl
ip addr
```

Con `ip addr` se ve la IP del pod. Desde un pod se hace `ping` a la IP del otro (por ejemplo, del pod de `ns1` al de `ns3`). Si responde, los pods se comunican aunque estén en namespaces distintos.

**Deployment y service:**

```bash
kubectl apply -f T1/k8s/deployment.yaml
kubectl get pods -n ns1
kubectl apply -f T1/k8s/service.yaml
kubectl get svc -n ns1
kubectl describe svc -n ns1 nginx-service
```

El deployment crea 10 pods de nginx y el service reparte el tráfico entre ellos. En `service.yaml` el tipo está en `NodePort`, así que se puede entrar con el puerto alto que muestre `kubectl get svc` (por ejemplo `http://127.0.0.1:32253`). Para probar sin NodePort se puede usar un `port-forward`:

```bash
kubectl port-forward -n ns1 svc/nginx-service 8000:80
```

Desde dentro de un pod de otro namespace se llega al servicio con su nombre completo:

```bash
curl nginx-service.ns1.svc.cluster.local
```

**Limpiar:**

```bash
kubectl delete -f T1/k8s/pod1.yaml
kubectl delete -f T1/k8s/pod2.yaml
kubectl delete -f T1/k8s/pod3.yaml
kubectl delete -f T1/k8s/deployment.yaml
kubectl delete -f T1/k8s/service.yaml
```

### 4.3 Helm (sección 5.3)

```bash
cd T1/helm

helm dependency update bootstrap
helm install bootstrap bootstrap
kubectl get pods
kubectl get namespaces
```

El chart `bootstrap` crea los namespaces `turing-ns1` a `turing-ns4` e instala el operador de Elastic. Hay que esperar a que `elastic-operator-0` esté en `Running` antes de seguir.

```bash
helm install persistent persistent
kubectl get pods -n turing-ns4
```

Esto crea Elasticsearch y Kibana en `turing-ns4`. Tardan varios minutos porque descargan imágenes grandes. Luego se instala la aplicación:

```bash
helm install app app
kubectl get pods
```

**Entrar a Kibana y Elasticsearch.** Los servicios son de tipo `ClusterIP`, así que hay que abrir un túnel con `port-forward` (cada uno en su propia terminal):

```bash
kubectl port-forward -n turing-ns4 svc/default-kb-http 5601:5601
kubectl port-forward -n turing-ns4 svc/default-es-http 9200:9200
```

La contraseña se guarda en un Secret de Kubernetes y se obtiene así. El usuario es `elastic`:

```bash
kubectl get secret default-es-elastic-user -n turing-ns4 -o jsonpath='{.data.elastic}' | base64 -d
```

Luego se abre `http://localhost:5601` (Kibana) y `http://localhost:9200` (Elasticsearch) en el navegador.

**Segunda instalación del mismo chart con otros valores:**

```bash
helm install app-nereo app -f values/nereo.yaml
kubectl get pods -n turing-ns1
kubectl get services -n turing-ns1
```

El archivo `values/nereo.yaml` cambia el nombre, el namespace y las réplicas (5 de nginx y 7 de la API). Para ver los logs de `capp`:

```bash
kubectl logs -n turing-ns1 NOMBRE-DEL-POD-capp
```

**Desinstalar todo:**

```bash
helm list
helm uninstall app
helm uninstall app-nereo
helm uninstall persistent
helm uninstall bootstrap
```

## 5. Recomendaciones y conclusiones

Las 10 recomendaciones y conclusiones de la tarea están en [RECOMENDACIONES.md](RECOMENDACIONES.md).
