[← Sesión 2](sesion2.md) · [Índice de la UT03](./) · [Sesión 4 →](sesion4.md)

# Módulo 5168 Definición de flujos de procesos de despliegue continuo · Sesión 3 — Dependencias estáticas y repositorios del software

**Criterio RA3.a: lo que se instala viene de algún sitio, y ese sitio tiene que responder**

| Dato | Detalle |
|---|---|
| **Criterio** | RA3.a: si la dependencia es algo estático, se puede acceder al repositorio del software para proceder a su instalación |
| **Herramienta** | `docker` (pull, tag, push), el registro del laboratorio (`localhost:5000`), `kubectl` y Jenkins |
| **Entregable** | Espejo de Redis en el registro del laboratorio, manifiesto que lo usa y etapa de comprobación previa funcionando |

---

# Parte 1. Teoría

## 1. La otra mitad del criterio

El texto del criterio RA3.a tiene dos supuestos:

> Se han instalado como parte del paquete las aplicaciones adicionales relacionadas y previas al despliegue **o, en caso de ser algo estático, de modo que se pueda acceder al repositorio del software para proceder a su instalación**.

En las dos sesiones anteriores trabajaste el primero: una dependencia que es una aplicación en marcha (Redis) y que el pipeline instala y espera. Hoy trabajas el segundo. Una dependencia **estática** no es un servicio que arranca y se queda corriendo, sino algo que se **obtiene de un repositorio y se instala**: una librería, un binario, una imagen base, un fichero de configuración o de datos, unas plantillas, el contenido de una web.

La idea común a las dos mitades es la misma: **el pipeline no puede dar por supuesto que todo lo que necesita ya está en su sitio**. O lo instala él, o se asegura de poder llegar a donde está para instalarlo.

## 2. Qué es «estático» en nuestro laboratorio

Hay más dependencias estáticas de las que parece. Si miras con atención, el despliegue del laboratorio obtiene cosas de repositorios en cuatro momentos distintos:

| Momento | Qué se obtiene | De dónde | Quién lo pide |
|---|---|---|---|
| Al construir la imagen | Las librerías `express` y `redis` | El repositorio de paquetes npm (`registry.npmjs.org`) | `npm ci` en el Dockerfile |
| Al construir la imagen | La imagen base `node:20-alpine` | Docker Hub | La instrucción `FROM` del Dockerfile |
| Al instalar Redis | La imagen `redis:7-alpine` | Docker Hub | El nodo de Kubernetes, al crear el Pod |
| Al desplegar la aplicación | La imagen `modulo5168-app:N` | El registro del laboratorio (`localhost:5000`) | El nodo de Kubernetes, al crear el Pod |

Fíjate en la imagen de Redis. Cuando está **ejecutándose**, es una aplicación adicional (sesiones 1 y 2). Cuando se **descarga**, es un artefacto estático obtenido de un repositorio. Es la misma cosa vista en dos momentos distintos, y los dos importan: aunque el manifiesto esté perfecto y la sonda de preparación bien escrita, si el repositorio no responde, el Pod no arranca.

## 3. Tipos de repositorio de software

Un repositorio es un sitio al que se le pide un artefacto por nombre y versión.

| Tipo | Qué guarda | Ejemplos | En el laboratorio |
|---|---|---|---|
| **De paquetes de un lenguaje** | Librerías | npm, PyPI, Maven Central | `registry.npmjs.org` |
| **De imágenes de contenedor** (registro) | Imágenes | Docker Hub, GitHub Container Registry, un registro propio | Docker Hub y `localhost:5000` |
| **De artefactos** | Cualquier fichero versionado (binarios, `.jar`, `.zip`) | Nexus, Artifactory | No hay |
| **De código fuente** | Repositorios Git | GitHub, Gitea | Gitea (`localhost:3000`) |
| **Del sistema operativo** | Paquetes del sistema | `apt`, `apk` | Los de las imágenes base |

Y cada uno puede ser **público** (cualquiera descarga) o **privado** (hace falta autenticarse). Los públicos son cómodos pero no los controlas tú. Los privados (o un espejo de los públicos) son tuyos y se comportan como tú decidas.

## 4. Qué puede fallar en un repositorio

Un pipeline que obtiene algo de fuera tiene que contar con que esa obtención falle, y por razones muy distintas:

| Fallo | Qué pasa | Ejemplo realista |
|---|---|---|
| **El repositorio no responde** | Caída del servicio o de la red | El aula pierde Internet; falla el DNS (algo que ya ocurrió en el laboratorio) |
| **Límite de descargas** | El repositorio rechaza tantas peticiones seguidas | Docker Hub limita las descargas anónimas por dirección IP: una clase entera descargando a la vez puede agotarlo |
| **El artefacto ya no está** | Lo han retirado o cambiado de nombre | Una versión de una librería que el autor borra |
| **La versión «se mueve»** | La misma etiqueta apunta ahora a otro contenido | `redis:7-alpine` hoy es 7.2.4 y mañana 7.4.1 |
| **Credenciales caducadas** | Un repositorio privado rechaza la petición | Un token que expiró |
| **Contenido manipulado** | Alguien ha publicado una versión maliciosa | Ataques a la **cadena de suministro** (*supply chain*) |

La respuesta a todo esto es la misma: **no dejar que una dependencia externa decida cuándo falla tu despliegue**. Hay cuatro herramientas para ello: fijar las versiones (apartado 5), tener una copia propia (apartado 6), comprobar la disponibilidad antes de empezar (apartado 8) y vigilar lo que se descarga (apartado 9).

## 5. Fijar las versiones: reproducibilidad

Si construyes dos veces el mismo código y obtienes resultados distintos, no puedes ni depurar ni volver atrás. La fuente más habitual de esa diferencia son las dependencias que «se mueven».

### 5.1 En las librerías: rango frente a versión exacta

Abre `lab/app/package.json`. Verás:

```json
"dependencies": {
  "express": "^4.19.2",
  "redis": "^4.7.0"
}
```

El símbolo `^` significa «cualquier versión compatible a partir de esta»: `^4.7.0` acepta 4.7.0, 4.7.1, 4.9.3, pero no 5.0.0. Es un **rango**. Hoy resolverá a una versión y dentro de un año a otra.

Para que eso no ocurra, npm guarda en `package-lock.json` las versiones **exactas** que se resolvieron la última vez, junto con la dirección de descarga y una huella criptográfica (`integrity`):

```json
"node_modules/redis": {
  "version": "4.7.1",
  "resolved": "https://registry.npmjs.org/redis/-/redis-4.7.1.tgz",
  "integrity": "sha512-…"
}
```

| Orden | Qué hace | Cuándo usarla |
|---|---|---|
| `npm install` | Resuelve los rangos de `package.json`, **puede cambiar** versiones y reescribe el lock | En el ordenador de quien desarrolla, cuando quiere actualizar |
| `npm ci` | Instala **exactamente** lo que dice el lock; si no coincide con `package.json`, falla | **En construcciones automáticas**: es reproducible |

Por eso el Dockerfile del laboratorio usa `npm ci --omit=dev`. La huella `integrity` añade una garantía más: si el contenido descargado no coincide con el que se resolvió, la instalación falla. Es una defensa contra paquetes manipulados.

### 5.2 En las imágenes: etiqueta frente a *digest*

Una imagen se puede nombrar de dos formas:

| Forma | Ejemplo | ¿Se mueve? |
|---|---|---|
| **Por etiqueta** (*tag*) | `redis:7-alpine` | **Sí.** La etiqueta es un puntero que quien publica puede cambiar |
| **Por huella** (*digest*) | `redis@sha256:3f4a…` | **No.** Es el hash del contenido: otra imagen tendría otro hash |

Las etiquetas del laboratorio (`7-alpine`) se mueven poco, pero se mueven. En producción, donde se exige reproducibilidad estricta, se usa el *digest* o se copia la imagen a un registro propio con una etiqueta que **tú** controlas. Eso nos lleva al apartado siguiente.

## 6. Un espejo propio

Un **espejo** (*mirror*) es una copia, en un repositorio que controlas, de lo que necesitas de uno que no controlas. Para imágenes de contenedor son tres órdenes:

```bash
docker pull redis:7-alpine                             # descargar del repositorio original
docker tag  redis:7-alpine localhost:5000/redis:7-alpine   # ponerle el nombre del registro propio
docker push localhost:5000/redis:7-alpine              # subirla al registro propio
```

Las ventajas:

- **Disponibilidad**: el despliegue ya no depende de Docker Hub ni de que el aula tenga Internet.
- **Control de versiones**: la etiqueta de tu espejo la mueves tú, no otra persona.
- **Sin límites de descarga** de un tercero.
- **Una sola descarga externa** para toda la organización, que se puede revisar (escanear con Trivy, por ejemplo) antes de que nadie la use.

El coste: hay que mantener el espejo al día y decidir cuándo se actualiza.

### 6.1 Cómo se lee el nombre de una imagen

```
localhost:5000 / redis : 7-alpine
└── registro ─┘   └─ repositorio ─┘ └─ etiqueta ─┘
```

Si el nombre **no incluye** registro (como `redis:7-alpine`), Kubernetes entiende `docker.io/library/redis:7-alpine`, es decir, Docker Hub. Por eso para cambiar el origen de una imagen basta con cambiar su nombre en el manifiesto: el nodo irá a buscarla al registro que figure delante.

### 6.2 Cuándo vuelve a descargar el nodo una imagen: `imagePullPolicy`

| Política | Qué hace | Es la que se aplica por defecto cuando… |
|---|---|---|
| `IfNotPresent` | Descarga solo si el nodo no la tiene | La imagen lleva una etiqueta concreta (`7-alpine`, `42`) |
| `Always` | Consulta al registro cada vez que crea un Pod | La etiqueta es `latest` o no hay etiqueta |
| `Never` | No descarga nunca; usa lo que haya en el nodo | Hay que indicarla expresamente |

Es otra razón para usar etiquetas concretas: con `IfNotPresent`, si el nodo ya tiene la imagen, el despliegue funciona **aunque el repositorio esté caído**. Y a la inversa: una imagen que se llama igual pero cambió de contenido **no se vuelve a descargar** y el nodo seguirá usando la antigua. Es una trampa clásica que se evita usando etiquetas inmutables, como el número de build de la aplicación.

En el laboratorio, además, existe `minikube image load`, que copia una imagen de tu Docker al nodo sin pasar por ningún registro. Es un atajo cómodo en un portátil, pero no es un repositorio: nadie más puede obtener esa imagen, y no queda ninguna constancia en el pipeline de que existe.

## 7. Quién ve qué: la trampa de `localhost`

La palabra `localhost` significa «esta misma máquina», y **cada actor tiene la suya**. El registro del laboratorio se llama `localhost:5000`, y eso funciona porque lo ven así tanto tu VM como el nodo de Minikube. Pero hay un tercer actor al que engaña:

| Actor | ¿Qué es su `localhost:5000`? | ¿Funciona? |
|---|---|---|
| **La VM** (tu terminal: `docker`, `curl`) | El registro, a través de un reenvío del puerto 5000 | Sí |
| **El nodo de Minikube** (descarga las imágenes de los Pods) | El registro, que Minikube expone en el propio nodo | Sí |
| **El contenedor de Jenkins** (`curl`, `wget`…) | **El propio contenedor de Jenkins**, que no tiene nada en el 5000 | **No** |
| **El contenedor de Jenkins, usando la orden `docker`** | El `localhost` **de la VM**, porque `docker` habla con el motor de Docker de la VM a través del *socket* | Sí |

La última fila es la clave. Cuando el `Jenkinsfile` hace `docker push localhost:5000/...`, funciona, porque quien realmente empuja la imagen es el Docker de la VM. Pero si en Jenkins escribieras `curl http://localhost:5000/v2/_catalog`, fallaría. Por eso la comprobación previa de la práctica usa `docker pull` y no `curl`: es la forma que sabemos que funciona desde dentro de Jenkins.

> **Regla práctica:** cuando algo funciona en tu terminal y falla en Jenkins (o al revés), lo primero que hay que preguntarse es si la dirección significa lo mismo para los dos.

## 8. Comprobar el repositorio antes de tocar el clúster

En la UT02 aprendiste *fail fast*: comprobar lo comprobable antes de producir efectos. Aplicado a los repositorios: **antes de modificar nada en el clúster, el pipeline comprueba que puede obtener lo que va a necesitar**.

La diferencia con no hacerlo se ve en el Bloque 5 de la práctica:

| Sin comprobación previa | Con comprobación previa |
|---|---|
| El pipeline modifica el clúster, y el Pod no arranca | El pipeline se detiene sin haber tocado el clúster |
| El error aparece tras agotarse la espera (`timed out waiting for the condition`) | El error aparece al instante y dice qué imagen no se pudo obtener |
| Hay que mirar `describe` para saber la causa | La causa está en el log del pipeline |
| Puede quedar un Pod a medias | Nada a medias |

Cómo se comprueba que una imagen existe:

| Método | Ventaja | Inconveniente |
|---|---|---|
| `docker pull imagen` | Es lo que hará el nodo; descarga de verdad | Descarga la imagen entera (la primera vez) |
| `docker manifest inspect imagen` | No descarga, solo consulta | Puede fallar con registros sin HTTPS; en el laboratorio dio problemas |
| Llamar a la API del registro (`curl .../v2/<repo>/manifests/<tag>`) | Ligero | Solo desde donde se alcance el registro (ver apartado 7) |

En el laboratorio usaremos `docker pull`, que además deja la imagen en la caché del motor.

## 9. La cadena de suministro

Cada cosa que descargas es código de otros que vas a ejecutar. Medidas elementales:

- **Origen conocido**: imágenes oficiales o de una organización de confianza, no de usuarios anónimos.
- **Versión fija y verificable**: lock con `integrity`, *digest* de imagen.
- **Imágenes pequeñas**: cuanto menos contiene una imagen, menos puede fallar o ser atacado (por eso Alpine).
- **Análisis de vulnerabilidades**: el pipeline del laboratorio tiene una etapa con Trivy. Hasta ahora aparecía como «no instalado, se omite»; en un pipeline real, esa etapa debería ser obligatoria.
- **Firma**: existen herramientas (como Cosign) que permiten comprobar que una imagen la ha publicado quien dice haberla publicado.

No vamos a profundizar en ellas, pero es importante saber que el criterio de «tener acceso al repositorio» no es solo de disponibilidad: también lo es de **confianza**.

## 10. Lo que evalúa el criterio RA3.a en esta sesión

- El alumnado **reconoce las dependencias estáticas** de la aplicación y de dónde sale cada una.
- Sabe **fijar versiones** (lock, etiqueta o *digest*) y por qué.
- Sabe **montar un espejo** y apuntar el manifiesto a él.
- El pipeline **comprueba que el repositorio responde antes de desplegar**, y falla con un mensaje claro si no.

## 11. Ideas clave para la pizarra

1. Dependencia estática = algo que se obtiene de un repositorio y se instala.
2. Una misma imagen es una aplicación cuando corre y una dependencia estática cuando se descarga.
3. `^4.7.0` es un rango; el lock es la versión exacta; `npm ci` usa el lock.
4. Una etiqueta se puede mover; un *digest* no.
5. Un espejo propio hace que tu despliegue no dependa de un tercero.
6. `localhost` significa algo distinto para cada actor.
7. Se comprueba el repositorio antes de tocar el clúster.

---

# Parte 2. Práctica

Trabajo individual en la VM, sobre la rama `feature/ut03`. Las pruebas de la VM se hacen en tu terminal; los cambios del repositorio, con `git push`.

## Bloque 0. Estado de partida

```bash
cd ~/modulo5168-lab
git switch feature/ut03 && git pull
kubectl get deployment modulo5168-app redis
curl -s http://localhost:5000/v2/_catalog
```

Debes ver los dos Deployments en `READY` completo y el catálogo del registro con `modulo5168-app`. El último build de la rama debe estar en verde.

## Bloque 1. Rango frente a versión exacta

Compara lo que pide el proyecto con lo que realmente se instala:

```bash
grep -n -A2 '"redis"' lab/app/package.json
grep -n -A3 '"node_modules/redis": {' lab/app/package-lock.json
grep -c '"integrity"' lab/app/package-lock.json
grep -n 'npm ci' lab/app/Dockerfile
```

Responde en el cuaderno:

1. ¿Qué rango pide `package.json` para `redis`? ¿Qué versión exacta fija el lock?
2. ¿Cuántas dependencias tienen huella `integrity`?
3. Si dentro de un año sale la versión 4.9.0 de `redis`, ¿qué versión instalará el Dockerfile? ¿Y si el Dockerfile usara `npm install` en lugar de `npm ci`?
4. ¿Por qué el `.dockerignore` excluye `node_modules`? (pista: ¿qué se estaría copiando a la imagen?)

## Bloque 2. De dónde sale cada cosa

Haz el inventario de procedencias. Para las imágenes que corren en el clúster:

```bash
kubectl get pods -A -o custom-columns=NAMESPACE:.metadata.namespace,POD:.metadata.name,IMAGE:.spec.containers[*].image
```

Para las imágenes que usa el Dockerfile de la aplicación:

```bash
grep -n '^FROM' lab/app/Dockerfile
```

Para lo que hay en el registro del laboratorio:

```bash
curl -s http://localhost:5000/v2/_catalog
curl -s http://localhost:5000/v2/modulo5168-app/tags/list
```

Rellena la tabla de procedencias:

| Imagen o paquete | Tipo | Repositorio de origen | ¿Etiqueta fija o móvil? | ¿Quién controla ese repositorio? |
|---|---|---|---|---|
| `node:20-alpine` | Imagen base | | | |
| `redis:7-alpine` | Imagen de la dependencia | | | |
| `localhost:5000/modulo5168-app:N` | Imagen de la aplicación | | | |
| `express` / `redis` (npm) | Librería | | | |

Una pregunta para pensar: de todo lo que aparece en la tabla, **¿qué piezas dejarían de poder descargarse si la VM perdiera Internet?**

## Bloque 3. Crear el espejo de Redis

Copia la imagen de Redis a tu registro. Primero, comprueba si ya la tienes en el Docker de la VM y, si no, descárgala:

```bash
docker image inspect redis:7-alpine > /dev/null 2>&1 || docker pull redis:7-alpine
docker tag redis:7-alpine localhost:5000/redis:7-alpine
docker push localhost:5000/redis:7-alpine
```

Comprueba que está en el registro:

```bash
curl -s http://localhost:5000/v2/_catalog
curl -s http://localhost:5000/v2/redis/tags/list
```

El catálogo debe incluir ahora `redis` y las etiquetas, `7-alpine`.

**Punto de control:** captura del catálogo con `modulo5168-app` y `redis`.

## Bloque 4. Usar el espejo

Cambia la imagen en `lab/k8s/redis-deployment.yaml` para que el nodo la obtenga de tu registro:

```yaml
image: localhost:5000/redis:7-alpine
```

Sube el cambio y deja que Jenkins lo despliegue:

```bash
git add lab/k8s/redis-deployment.yaml
git commit -m "ut03: Redis desde el registro del laboratorio"
git push
```

Cuando el build esté en verde, comprueba de dónde ha salido la imagen:

```bash
kubectl get pods -l app=redis -o custom-columns=POD:.metadata.name,IMAGE:.spec.containers[*].image
kubectl describe pod -l app=redis | grep -E "Image:|Pulling|Pulled"
```

Debes ver la imagen `localhost:5000/redis:7-alpine` y, en los eventos, `Pulling image "localhost:5000/redis:7-alpine"` y `Successfully pulled image`. Si no aparecen los eventos, es que el Pod ya existía y se ha reutilizado: borra el Pod (`kubectl delete pod -l app=redis`) para que Kubernetes cree otro y lo repita.

Comprueba también que Redis y la aplicación funcionan: `curl -s http://192.168.49.2:30080/counter`.

**Punto de control:** captura de los eventos del Pod con la imagen descargada del registro propio.

## Bloque 5. Cuando el repositorio no tiene lo que se pide

Provoca el fallo que aparece cuando falta una etiqueta en el repositorio. Pide una versión de Redis que **no has espejado**:

```bash
sed -i 's#localhost:5000/redis:7-alpine#localhost:5000/redis:7.2-alpine#' lab/k8s/redis-deployment.yaml
git add lab/k8s/redis-deployment.yaml
git commit -m "ut03: pido una etiqueta que no está en el espejo"
git push
```

Cuando Jenkins termine (en rojo, tras la espera de la sesión anterior), anota:

1. En qué etapa falla y qué mensaje da el Console Output. ¿Dice qué imagen falta?
2. Qué dice `kubectl describe pod -l app=redis` en *Events* (busca `not found` o `manifest unknown`).
3. Qué estado tiene el clúster: ¿hay dos Pods de Redis? ¿Sigue funcionando `/counter`?

Deshaz el cambio con `git revert HEAD --no-edit` y `git push`, y deja el build en verde antes de seguir.

## Bloque 6. La comprobación previa

Ahora vas a hacer que el pipeline descubra el problema **antes** de tocar el clúster. Añade en `lab/Jenkinsfile` una etapa nueva justo **antes** de **Configurar entorno (Ansible)**, es decir, después de **Comprobar estado previo**:

```groovy
stage('Comprobar repositorio de dependencias') {
    // RA3.a — se comprueba que la dependencia se puede obtener ANTES de tocar el clúster
    steps {
        sh '''
            IMG=$(grep -m1 'image:' lab/k8s/redis-deployment.yaml | awk '{print $2}')
            echo "Comprobando que $IMG se puede obtener del repositorio..."
            if docker pull "$IMG" > /dev/null; then
                echo "OK: $IMG disponible"
            else
                echo "FALLO: no se puede obtener $IMG. Revisa el nombre, la etiqueta o el repositorio"
                exit 1
            fi
        '''
    }
}
```

Léela línea a línea: `grep -m1 'image:'` toma la primera línea con `image:` del manifiesto; `awk '{print $2}'` se queda con el segundo campo (el nombre de la imagen); `docker pull` intenta obtenerla; si falla, el mensaje dice cuál y la etapa termina con `exit 1`, que detiene el pipeline.

Sube el cambio y comprueba que el build queda en verde (en el log aparece `OK: localhost:5000/redis:7-alpine disponible`). Después **repite el fallo del Bloque 5** (la etiqueta `7.2-alpine`) y compara:

| | Sin comprobación previa (Bloque 5) | Con comprobación previa |
|---|---|---|
| Etapa en la que falla | | |
| Qué dice el log | | |
| ¿Se ha modificado el clúster? | | |
| ¿Cuántos Pods de Redis hay? | | |

Revierte el fallo (`git revert HEAD --no-edit`, `git push`) y deja la rama en verde, con la etapa nueva y la imagen del espejo.

**Punto de control:** captura de la etapa nueva en rojo con el mensaje `FALLO: no se puede obtener...`, y de `kubectl get pods -l app=redis` con un solo Pod.

## Bloque 7. Ampliación opcional: que el pipeline cree el espejo

Hasta ahora has espejado Redis a mano, y eso es una trampa: si otra persona despliega en un laboratorio nuevo, el pipeline falla porque el espejo no existe. Una etapa que lo cree resuelve el problema. Añádela antes de la comprobación previa:

```groovy
stage('Espejar dependencias') {
    // RA3.a — copia las imágenes de terceros al registro propio
    steps {
        withCredentials([usernamePassword(credentialsId: 'registry-credentials',
                                           usernameVariable: 'REG_USER',
                                           passwordVariable: 'REG_PASS')]) {
            sh '''
                echo "$REG_PASS" | docker login "$REGISTRY" -u "$REG_USER" --password-stdin
                docker pull redis:7-alpine
                docker tag redis:7-alpine "$REGISTRY/redis:7-alpine"
                docker push "$REGISTRY/redis:7-alpine"
            '''
        }
    }
}
```

Compruébala borrando el espejo del Docker de la VM (`docker rmi localhost:5000/redis:7-alpine`) y lanzando un build. Piensa después: esta etapa **vuelve a depender de Docker Hub en cada despliegue**. ¿En qué momento tiene sentido espejar: en cada build o solo cuando cambia la versión de la dependencia? ¿Qué se pierde y qué se gana con cada opción?

## Bloque 8. Entregable

1. Tabla de procedencias rellenada (Bloque 2) y respuestas del Bloque 1.
2. Captura del catálogo del registro con `redis` (Bloque 3) y de los eventos del Pod con la imagen descargada del espejo (Bloque 4).
3. Tabla comparativa «sin / con comprobación previa» (Bloque 6) y capturas de la etapa nueva funcionando y fallando.
4. Respuesta a: *«¿Qué dependencias de este laboratorio dejarían de poder obtenerse sin Internet y cuáles seguirían disponibles?»*

---

# Parte 3. Cierre

## Preguntas para la puesta en común

1. ¿Qué diferencia hay entre un rango (`^4.7.0`) y una versión fija? ¿Cuál garantiza que dos construcciones sean iguales?
2. ¿Por qué `redis:7-alpine` no garantiza, en rigor, el mismo contenido en dos descargas separadas por un año?
3. Si el nodo ya tiene una imagen con la etiqueta pedida, ¿la vuelve a descargar? ¿De qué depende?
4. ¿Por qué una etapa de Jenkins con `curl http://localhost:5000/...` falla mientras que `docker pull localhost:5000/...` funciona?
5. ¿Qué ventajas tiene comprobar el repositorio antes de modificar el clúster?

**Respuestas modelo:**

1. El rango acepta varias versiones, con lo que dos construcciones pueden diferir. La versión fija del lock, usada con `npm ci`, sí garantiza la igualdad.
2. Porque una etiqueta es un puntero que el publicador puede mover. Solo un *digest* identifica un contenido concreto.
3. Depende de la política: con `IfNotPresent` (la habitual con etiqueta concreta) no la descarga; con `Always` consulta al registro siempre.
4. Dentro del contenedor de Jenkins, `localhost` es el propio contenedor. `docker` habla con el motor de la VM, para el que `localhost:5000` sí es el registro.
5. El fallo es inmediato, el mensaje dice qué falta, el clúster no queda modificado ni hay Pods a medias.

## Errores frecuentes del alumnado

| Síntoma | Causa probable | Qué hacer |
|---|---|---|
| `docker pull redis:7-alpine` tarda o falla | Sin Internet o DNS del aula caído | Comprueba `docker image ls redis`: si ya la tienes, sáltate el `pull` y haz el `tag` |
| `docker push` da `connection refused` | El reenvío del registro está parado | Consulta el apartado 12 de la guía del laboratorio (después de reiniciar) |
| `curl .../v2/redis/tags/list` devuelve `NAME_UNKNOWN` | No has hecho el `push` | Repite el Bloque 3 |
| El Pod de Redis sigue con la imagen antigua tras el `push` | El Pod no se ha recreado | `kubectl rollout restart deployment/redis` o borra el Pod |
| La etapa nueva falla siempre con `FALLO` | `grep` toma una línea `image:` que no es la de Redis | Comprueba el manifiesto: debe haber una sola línea `image:` |
| La etapa se ejecuta antes que `Comprobar estado previo` | Se ha colocado en un sitio equivocado | No es grave, pero el orden indicado deja las comprobaciones juntas |
| `Successfully pulled` no aparece en `describe` | El evento ya expiró | Borra el Pod de Redis para generar eventos nuevos |

## Indicadores de logro para RA3.a (orientativos)

| Nivel | Criterio |
|---|---|
| **Básico** | Identifica de qué repositorios obtiene cosas el despliegue y monta el espejo de Redis |
| **Notable** | Apunta el manifiesto al espejo, explica la diferencia entre rango, lock y *digest*, y entiende por qué `localhost` cambia según quién lo mira |
| **Sobresaliente** | Además añade la etapa de comprobación previa, demuestra con la tabla que el fallo se detecta antes de tocar el clúster y analiza cuándo conviene espejar |

---

[← Sesión 2](sesion2.md) · [Índice de la UT03](./) · [Sesión 4 →](sesion4.md)
