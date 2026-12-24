# Recomendaciones y conclusiones

**Tarea Corta I: Docker, Kubernetes y Helm**
Redes (IC 7602), Verano 2026-2027 · Tecnológico de Costa Rica

**Estudiantes:** David Zamora Barrantes y Diego Zamora Bustos
**Profesor:** Gerardo Nereo Campos Araya

---

A continuación se describen 10 recomendaciones y conclusiones relacionadas con la Tarea Corta I, basadas en lo que
se hizo y en los problemas que aparecieron durante el desarrollo.

1. **La indentación en YAML importa mucho.** Un solo nivel mal puesto cambia el significado del archivo o lo hace
   inválido. Conviene usar siempre 2 espacios y validar con `helm lint`, `helm template` o
   `kubectl apply --dry-run=client` antes de instalar.

2. **Los errores se diagnostican leyéndolos.** Comandos como `kubectl describe pod` y `kubectl logs` muestran la
   causa real. El error `ImagePullBackOff` de `centos:latest` se entendió al ver en los eventos que la imagen no
   existía.

3. **Una imagen de Docker hace que la aplicación corra igual en cualquier lugar.** Con el `Dockerfile` la
   aplicación lleva su lenguaje y sus librerías, y no depende de lo que tenga instalado cada computadora. Subirla a
   Docker Hub permite que Kubernetes la descargue.

4. **Hay que revisar que los puertos estén libres.** Si dos programas usan el mismo puerto de la computadora, uno
   falla. En `-p 8081:8080`, el número de la izquierda es el de la computadora y el de la derecha el del
   contenedor, y solo el primero se puede cambiar sin tocar la aplicación.

5. **Los namespaces ordenan los nombres, pero no aíslan la red.** Dos pods con el mismo nombre en `ns1` y `ns3`
   conviven sin problema y se pueden hacer `ping` por su IP. Para bloquear el tráfico entre ellos harían falta
   políticas de red.

6. **Kubernetes trabaja con el estado deseado.** En el deployment se dice cuántas réplicas se quieren, y
   Kubernetes crea o borra pods hasta lograrlo. Se cambió de 3 a 10 réplicas con solo editar un número y aplicar
   el archivo.

7. **Los Services dan una dirección estable.** Los pods cambian de IP cuando se reinician, pero el service los
   encuentra por etiqueta y reparte el tráfico. `ClusterIP` solo sirve dentro del cluster y `NodePort` abre un
   puerto en el nodo. `port-forward` es solo un túnel temporal para probar.

8. **Helm evita repetir archivos.** Un chart separa las plantillas de los valores, así que el mismo chart `app` se
   instaló dos veces, con `values.yaml` y con `nereo.yaml`, y creó dos copias distintas sin duplicar código.

9. **Los recursos de la computadora cuentan.** Elasticsearch pide 2 GB de memoria y Docker Desktop traía solo
   4.5 GB, así que hubo que subirlo a 8 GB. También se llenó el disco y Docker dejó de responder. Conviene revisar
   memoria y espacio antes de instalar servicios pesados.

10. **Las credenciales no se suben al repositorio y se guardan en Secrets.** La contraseña de Elasticsearch está
    en un Secret de Kubernetes, pero base64 no es cifrado: cualquiera con acceso puede decodificarla. Además, es
    buena práctica hacer un commit por cada parte terminada, con un mensaje que explique qué se hizo.

## Conclusión general

Docker permite empaquetar aplicaciones, Kubernetes las ejecuta y las mantiene funcionando, y Helm automatiza todo
el despliegue. Juntos permiten instalar una aplicación completa, incluso con varios servicios, con unos pocos
comandos y de forma repetible.
