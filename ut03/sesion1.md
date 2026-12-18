[← Índice de la UT03](./) · [Sesión 2 →](sesion2.md)

# Módulo 5168 Definición de flujos de procesos de despliegue continuo · Sesión 1 — Aplicaciones previas al despliegue

**Criterio RA3.a: la aplicación no se despliega sola, se despliega con lo que necesita**

| Dato | Detalle |
|---|---|
| **Criterio** | RA3.a: se han instalado como parte del paquete las aplicaciones adicionales relacionadas y previas al despliegue |
| **Herramienta** | `kubectl` sobre el Minikube del laboratorio; Redis y la aplicación ya están desplegados desde la UT02 |
| **Entregable** | Tabla de dependencias de la aplicación y capturas del experimento «aplicación sin Redis» |

---

# Parte 1. Teoría

## 1. De la imagen publicada al paquete que se despliega

En la UT01 construiste una imagen, la probaste y la publicaste en un registro. Eso es el **paquete de la aplicación**: lo que cambia de una versión a otra. Pero si copias esa imagen a un entorno vacío y la arrancas, lo más probable es que no sirva de nada. La aplicación del laboratorio, por ejemplo, arranca, responde en `/health`, y aun así `/counter` devuelve un error, porque no encuentra su Redis.

Esto pasa con casi cualquier software real: **el código funciona en el entorno en el que se desarrolló porque ese entorno incluía todo lo demás**. Una base de datos, una caché, una cola de mensajes, un servicio de autenticación. Cuando el despliegue se automatiza, nadie vendrá a «montar lo que falta» a mano, así que ese «lo demás» tiene que formar parte de lo que el pipeline instala.

Por eso el resultado de aprendizaje habla de un paquete que incluye *las aplicaciones adicionales relacionadas y previas al despliegue*. Dos adjetivos importan:

- **Relacionadas**: la aplicación las necesita para hacer su trabajo (no son «otras cosas que corren en el clúster»).
- **Previas**: tienen que estar instaladas **antes** de que la aplicación se despliegue, no después.

## 2. Tipos de dependencia

La palabra «dependencia» se usa para cosas muy distintas. Conviene separarlas porque cada tipo se instala, se comprueba y falla de forma diferente.

| Tipo | Qué es | Ejemplo en el laboratorio | Cuándo se necesita | Quién la resuelve |
|---|---|---|---|---|
| **De construcción** | Código de terceros que se incorpora al construir la imagen | `express` y `redis` (el cliente) en `package.json` | Al ejecutar `docker build` | El Dockerfile (`npm ci`) |
| **De ejecución (servicio)** | Otro programa que debe estar funcionando mientras la aplicación corre | El servidor Redis | Mientras la aplicación está en marcha | **El despliegue** (esta unidad) |
| **De plataforma** | La infraestructura sobre la que se despliega | Kubernetes, el registro de imágenes, la red y el DNS del clúster | Siempre | Quien administra el entorno |
| **De configuración** | Datos que la aplicación lee al arrancar | El ConfigMap `modulo5168-config` | Al arrancar | Ansible (UT02) |

El criterio RA3.a trata sobre todo de la segunda fila: **dependencias de ejecución que son servicios**. La tercera sesión de la unidad trata de las que no se ejecutan, sino que se descargan de un repositorio.

> **Fíjate en la diferencia entre `redis` y Redis.** Son dos dependencias distintas. El paquete `redis` de `package.json` es una **librería de construcción**: un cliente en JavaScript que sabe hablar con un servidor. El servidor Redis es una **aplicación adicional de ejecución**: un programa que tiene que estar corriendo. Se puede tener la primera perfectamente instalada y no tener la segunda.

## 3. Qué es una aplicación adicional previa

Es un programa distinto del tuyo, que no escribes tú, pero sin el cual el tuyo no cumple su función. Ejemplos habituales:

- Una **base de datos** (PostgreSQL, MySQL, MongoDB).
- Una **caché o almacén clave-valor** (Redis, Memcached): es nuestro caso.
- Un **broker de mensajes** (RabbitMQ, Kafka).
- Un **proxy inverso** o una *puerta de entrada* (Nginx, Traefik).
- Una **tarea previa que prepara datos**: un *job* que crea el esquema de la base de datos antes de que arranque la aplicación.

Observa que el último caso no es un servicio permanente, sino algo que se ejecuta una vez y termina. También es una «aplicación previa» y también tiene que haber terminado bien antes de desplegar. Lo veremos de pasada: el laboratorio solo tiene Redis, pero el principio es el mismo.

## 4. El inventario de dependencias

Antes de poder instalar las dependencias hay que saber cuáles son. No siempre están documentadas, y a veces la única fuente de verdad es el propio código. Se averiguan de varias formas:

1. **Leer el código.** Buscar las conexiones a otros sistemas: clientes (`createClient`, `mysql.connect`), URLs, nombres de host, variables de entorno que se leen.
2. **Leer los manifiestos de despliegue.** Las variables de entorno del Deployment suelen delatar las dependencias (`REDIS_URL`, `DB_HOST`).
3. **Leer los ficheros de dependencias** (`package.json`, `requirements.txt`, `pom.xml`): dan las de construcción y a veces insinúan las de ejecución (si hay un cliente de Redis, hay un Redis).
4. **Arrancar la aplicación sin la dependencia y mirar el log.** Un mensaje como `Redis no disponible` es una confesión.
5. **Preguntar a quien la desarrolló.** Y escribir la respuesta.

El resultado se recoge en una tabla de inventario. Es el primer entregable de la sesión, y conviene que tenga siempre estas columnas:

| Dependencia | Tipo | Qué ocurre si falta | Quién la instala | Cómo se sabe que está lista |
|---|---|---|---|---|
| Redis | Ejecución (servicio) | `/counter` devuelve 503 | El pipeline | `redis-cli ping` responde `PONG` |

La última columna es la más importante y la que más se olvida. «Instalada» no es «lista»; lo veremos a fondo en la sesión 2.

## 5. El orden de instalación

Las dependencias forman un **grafo**: unas necesitan a otras. La aplicación necesita Redis; Redis no necesita nada de la aplicación. Eso fija un orden: primero Redis, después la aplicación.

```
Redis  ──►  Aplicación  ──►  Pruebas
```

Con una sola dependencia el orden es trivial, pero la idea se generaliza: si la aplicación necesitara una base de datos y la base de datos un volumen de almacenamiento, el orden sería volumen, base de datos, aplicación. Dos reglas prácticas:

- **Las flechas no pueden formar un ciclo.** Si A necesita B y B necesita A, hay un fallo de diseño que ninguna herramienta de despliegue puede arreglar.
- **El orden en el pipeline es el orden del grafo.** Cada `stage` de Jenkins es un eslabón. Si pones la etapa de la aplicación antes que la de Redis, estás escribiendo un pipeline que falla a veces: cuando Redis ya estaba de antes funciona, y cuando el entorno está vacío no.

### 5.1 Qué hace la aplicación si falta la dependencia

Hay dos filosofías, y las dos son legítimas:

| Estrategia | Qué hace la aplicación | Ventaja | Inconveniente |
|---|---|---|---|
| **Morir pronto** (*fail fast*) | Si no puede conectar al arrancar, termina con error. Kubernetes la reinicia (`CrashLoopBackOff`) hasta que la dependencia aparece | Un fallo evidente: el Pod aparece en rojo | Muchos reinicios mientras se instala todo |
| **Degradarse** | Arranca igualmente, atiende lo que puede y reintenta la conexión en segundo plano | Se recupera sola cuando la dependencia vuelve | El Pod parece sano (`Running`) estando a medias |

La aplicación del laboratorio elige la segunda. En `server.js`:

```js
const client = createClient({ url: REDIS_URL });
client.on("error", (err) => console.error("Redis:", err.message));
client.connect().catch((err) => console.error("Redis no disponible:", err.message));
```

y en `/counter`:

```js
if (!client.isReady) {
  return res.status(503).json({ error: "Redis no disponible" });
}
```

**Consecuencia importante para el pipeline:** como la aplicación se degrada en lugar de morir, un Pod en `Running` no demuestra nada sobre Redis. Un pipeline que solo mirase «¿arrancó el Pod?» daría por bueno un despliegue roto. Es la razón por la que hacen falta las etapas de validación y de pruebas de integración de esta unidad.

## 6. Quién instala la dependencia: tres modelos

No siempre es el pipeline de la aplicación quien instala lo que esta necesita. Hay tres modelos habituales, y elegir el correcto es una decisión de diseño.

| Modelo | Quién instala la dependencia | Qué hace el pipeline de la aplicación | Cuándo encaja |
|---|---|---|---|
| **1. Parte del paquete** | El propio pipeline, en cada despliegue | La instala (si ya existe, no cambia nada) y espera a que esté lista | Entornos de pruebas, laboratorios, aplicaciones autocontenidas. **Es el del laboratorio** |
| **2. Servicio existente o gestionado** | Otro equipo, o un servicio de la nube (una base de datos gestionada) | **Solo comprueba** que existe y responde antes de seguir (comprobación previa o *pre-flight*) | Producción con datos que no se pueden perder |
| **3. Instalada una vez por la plataforma** | Un operador o una herramienta (Helm, un *operator*) fuera del pipeline de la aplicación | Comprueba que está, y falla con un mensaje claro si no | Dependencias compartidas por muchas aplicaciones |

El criterio RA3.a evalúa el modelo 1: instalar la dependencia **como parte del paquete**. Pero un profesional tiene que saber que en producción es frecuente el modelo 2, y que en ese caso la etapa no se llama «Instalar» sino «Comprobar», con la misma lógica de esperar hasta que esté lista.

> **Ojo con los datos.** Instalar con `apply` una dependencia con datos, en cada despliegue, es seguro mientras no cambie nada. Pero si alguien la modifica en el manifiesto de forma descuidada, el siguiente despliegue puede reiniciarla y perder lo que contiene. Es una de las razones por las que las bases de datos de producción casi nunca se gestionan con el mismo pipeline que la aplicación.

## 7. Cómo está instalado Redis en el laboratorio

Son dos objetos de Kubernetes. Léelos con calma, porque en las próximas sesiones los vas a tocar.

**`lab/k8s/redis-deployment.yaml`**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: redis
  labels:
    app: redis
spec:
  replicas: 1
  selector:
    matchLabels:
      app: redis
  template:
    metadata:
      labels:
        app: redis
    spec:
      containers:
        - name: redis
          image: redis:7-alpine
          ports:
            - containerPort: 6379
          readinessProbe:
            exec:
              command: ["redis-cli", "ping"]
            initialDelaySeconds: 2
            periodSeconds: 5
```

| Campo | Qué significa |
|---|---|
| `kind: Deployment` | «Quiero que haya siempre este número de copias de este Pod, y si una muere, créala otra vez» |
| `replicas: 1` | Una sola copia. Redis, tal como está instalado, no admite varias (no son un clúster de Redis, serían varios Redis independientes) |
| `selector.matchLabels` y `template.metadata.labels` | **Deben coincidir.** Así es como el Deployment sabe cuáles son «sus» Pods |
| `image: redis:7-alpine` | La imagen y su etiqueta: Redis 7, sobre Alpine Linux (pequeña) |
| `containerPort: 6379` | Informativo: documenta el puerto, no abre nada |
| `readinessProbe` | La sonda que decide cuándo el Pod está **listo**. Aquí ejecuta `redis-cli ping` dentro del contenedor cada 5 segundos |

**`lab/k8s/redis-service.yaml`**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: redis
spec:
  selector:
    app: redis
  ports:
    - port: 6379
      targetPort: 6379
```

Un Pod tiene una IP, pero esa IP **cambia cada vez que el Pod se recrea**. Nadie puede escribir una IP así en la configuración de una aplicación. El **Service** resuelve el problema: es un punto de entrada estable (una IP virtual y, sobre todo, un **nombre DNS**) que reparte el tráfico entre los Pods que cumplan su `selector`.

El nombre del Service es `redis`, y por eso la aplicación se conecta con `REDIS_URL=redis://redis:6379`: el primer `redis` es el protocolo; el segundo, el nombre del Service. Dentro del clúster, cualquier Pod que pida la dirección `redis` obtiene la IP del Service. En la sesión 5 se estudia cómo funciona ese DNS.

## 8. Una dependencia sin volumen: qué pasa con sus datos

Fíjate en lo que **no** hay en el Deployment de Redis: ningún volumen. Los datos que Redis guarda viven en el sistema de ficheros del contenedor, que **desaparece con el Pod**. Si el Pod se reinicia, el contador de la aplicación vuelve a empezar desde cero.

Esto no es un descuido: para un laboratorio es lo más sencillo, y para una caché es incluso lo correcto (si se pierde, se vuelve a calcular). Pero hay que decidirlo conscientemente. La pregunta de diseño es:

> ¿Lo que guarda esta dependencia se puede perder? Si sí, no hace falta volumen. Si no, hace falta un volumen persistente, y la dependencia pasa a ser *con estado* (*stateful*), con todo lo que eso complica.

Lo comprobarás en la práctica y volveremos sobre ello en la sesión 7.

## 9. Fijar la versión de la dependencia

`redis:7-alpine` fija la versión mayor (7) y el sistema base (Alpine), pero no la versión menor: hoy puede ser la 7.2.4 y dentro de un año la 7.4.1. Para un laboratorio es razonable. Para producción se fijaría más (`redis:7.2.4-alpine`) o incluso se usaría el *digest* de la imagen. La regla ya la viste en la UT02, sesión 4, con `latest`: **una etiqueta que se puede mover hace que dos despliegues iguales produzcan resultados distintos**.

También hay que comprobar la **compatibilidad entre versiones**: el cliente `redis` de la aplicación (`^4.7.0`) es compatible con servidores Redis 7, y lo sería con 6 y con 5. Si una dependencia actualiza su versión mayor, el pipeline de la aplicación puede romperse sin que el código haya cambiado. Esta es una razón más para instalar la dependencia con una versión controlada por vosotros.

## 10. Lo que evalúa el criterio RA3.a

El alumnado debe demostrar que:

- **Sabe qué necesita** la aplicación para funcionar (el inventario), y distingue entre dependencias de construcción, de ejecución y de plataforma.
- **Sabe quién instala qué**, y que el pipeline instala la dependencia **antes** que la aplicación.
- **Entiende que un Pod en `Running` no demuestra que la dependencia funcione**, porque esta aplicación se degrada en lugar de morir.

## 11. Ideas clave para la pizarra

1. Una imagen publicada no es un despliegue: la aplicación necesita su entorno.
2. `redis` (librería) y Redis (servidor) son dependencias distintas.
3. Las dependencias forman un grafo; el orden de las etapas es el orden del grafo.
4. Una aplicación que se degrada parece sana aunque no lo esté: «Running» no significa «funciona».
5. El nombre de un Service es la dirección estable de una dependencia; la IP de un Pod no lo es.
6. Lo que no tiene volumen se pierde al reiniciar: hay que decidir si eso es aceptable.

---

# Parte 2. Práctica

Trabajo individual en la VM del laboratorio, desde `~/modulo5168-lab`. Cada bloque indica qué debe verse; si no coincide, mira los errores frecuentes del final.

## Bloque 0. Preparar la rama de trabajo de la unidad

Toda la UT03 se hace en una rama propia, para no tocar `main`. Créala ahora:

```bash
cd ~/modulo5168-lab
git switch main && git pull
git switch -c feature/ut03
```

En la UT02 viste que, en una VM pequeña, la prueba de carga de un build puede empeorar un 20 % respecto a la del anterior sin que hayas hecho nada, y hacer fallar el pipeline. Para que eso no tape lo que vas a practicar, abre `lab/Jenkinsfile`, busca la llamada a `comparar-rendimiento.sh` (termina en `test-results/carga-anterior.txt 20`) y cambia el `20` por `100`. Es el único cambio que se mantiene durante toda la unidad en la parte de rendimiento.

```bash
git add lab/Jenkinsfile
git commit -m "ut03: umbral de rendimiento al 100 %"
git push -u origin feature/ut03
```

En Jenkins, entra en el job `modulo5168-multibranch` y pulsa **Scan Repository Now**. Aparece la rama `feature/ut03` y se construye sola.

**Punto de control:** el build de `feature/ut03` termina en verde y `kubectl get deployment modulo5168-app redis` muestra los dos Deployments con `READY` completo.

## Bloque 1. El inventario de dependencias

Abre `lab/app/server.js` y `lab/app/package.json`, y responde en el cuaderno de prácticas:

1. ¿Qué librerías de terceros importa `server.js`? ¿Cuál de ellas implica que existe un servicio externo?
2. ¿De dónde lee la dirección de Redis y qué valor usa si no está definida?
3. ¿Qué hace la aplicación si Redis no está disponible al arrancar? Localiza las líneas exactas.
4. En `lab/k8s/deployment.yaml`, ¿qué variables de entorno hacen referencia a otro sistema?

Con esto, rellena la **tabla de inventario** de la aplicación (plantilla en el apartado 4 de la teoría). Debe tener, como mínimo: Redis (ejecución), `express` y `redis` (construcción), Kubernetes y el registro de imágenes (plataforma) y el ConfigMap (configuración).

## Bloque 2. Mirar cómo está instalado Redis

Comprueba lo que has leído en la teoría contra el clúster real:

```bash
kubectl get deployment,pods,service -l app=redis
kubectl get endpoints redis
kubectl describe service redis
```

Anota:

- El estado del Pod de Redis (`READY` y `STATUS`).
- La IP del Pod y la IP del Service (`ClusterIP`). Son distintas.
- En `describe service`, la línea `Endpoints`: debe contener la IP del Pod de Redis y el puerto `6379`. Ese es el vínculo entre el Service y el Pod.

Ahora comprueba qué ve la aplicación:

```bash
kubectl exec deploy/modulo5168-app -- env | grep REDIS
```

Debe aparecer `REDIS_URL=redis://redis:6379`. Y la prueba de que el nombre se resuelve **desde dentro de un Pod de la aplicación**:

```bash
kubectl exec deploy/modulo5168-app -- nslookup redis
```

Debe mostrar una dirección (la del Service), la de `Name: redis.default.svc.cluster.local`. Verás también varias líneas `server can't find redis.svc.cluster.local: NXDOMAIN` y el comando terminará con `command terminated with exit code 1`. **No es un fallo**: el Pod prueba primero varios sufijos de búsqueda (`search domains`) que no existen y solo después acierta con el nombre completo. Lo que importa es que aparezca la línea `Name` con una `Address`. Si prefieres una salida limpia, usa `kubectl exec deploy/modulo5168-app -- getent hosts redis`, que devuelve la dirección y código de salida 0.

**Punto de control:** captura de `describe service redis` con el `Endpoints` visible.

## Bloque 3. Redis sin aplicación, aplicación sin Redis

Es el experimento central de la sesión. Vas a quitar Redis y mirar qué ve cada parte. Abre dos terminales: en uno observa los Pods, en el otro lanza los comandos.

**Terminal A (observar):**

```bash
kubectl get pods -w
```

**Terminal B (actuar):**

```bash
export APP_URL=http://192.168.49.2:30080
curl -s $APP_URL/counter; echo
curl -s $APP_URL/counter; echo
```

Debe salir `{"visitas":N}` y a continuación `{"visitas":N+1}`. Ahora quita Redis:

```bash
kubectl scale deployment redis --replicas=0
```

Espera a que su Pod desaparezca en la terminal A y repite las peticiones, anotando el resultado de cada una:

```bash
curl -s -i $APP_URL/health | head -1
curl -s -i $APP_URL/counter | head -1
curl -s $APP_URL/counter; echo
```

Después mira la aplicación por fuera y por dentro:

```bash
kubectl get pods -l app=modulo5168-app
kubectl logs deploy/modulo5168-app --tail=5
```

Rellena la tabla con lo que observas:

| Observación | Con Redis | Sin Redis |
|---|---|---|
| `/health` responde | | |
| `/counter` responde | | |
| Estado (`READY`, `STATUS`) del Pod de la aplicación | | |
| Qué dice el log de la aplicación | | |

Ahora restaura Redis y comprueba que la aplicación **se recupera sola**, sin reiniciarla:

```bash
kubectl scale deployment redis --replicas=1
kubectl wait --for=condition=ready pod -l app=redis --timeout=60s
curl -s $APP_URL/counter; echo
```

Fíjate en el número que devuelve el contador: **no continúa donde estaba**, sino que empieza de nuevo. Es la consecuencia de no tener volumen (apartado 8 de la teoría).

> **Para la puesta en común:** el Pod de la aplicación estuvo todo el tiempo en `Running` y `1/1`, y sin embargo la aplicación no funcionaba. ¿Qué habría pensado un pipeline que solo comprobara `kubectl get pods`?

## Bloque 4. Hablar con Redis a mano

Para entender qué ve la aplicación, habla tú con Redis con su propia herramienta de línea de comandos, que viene dentro de la imagen:

```bash
kubectl exec deploy/redis -- redis-cli ping
kubectl exec deploy/redis -- redis-cli set saludo hola
kubectl exec deploy/redis -- redis-cli get saludo
```

Debe responder `PONG`, `OK` y `"hola"`. Ahora comprueba que la aplicación y tú estáis mirando el mismo almacén:

```bash
curl -s $APP_URL/counter; echo
kubectl exec deploy/redis -- redis-cli get visitas
```

El valor de `visitas` en Redis coincide con el que devolvió la aplicación. Es la prueba más sencilla de que **la aplicación está integrada con Redis**: lo que ella escribe, lo ves tú al otro lado. Esta idea es la base de la sesión 7.

Borra la clave de prueba para no dejar restos:

```bash
kubectl exec deploy/redis -- redis-cli del saludo
```

## Bloque 5. Reconocer dónde se instala hoy Redis

Localiza en `lab/Jenkinsfile` la etapa **Instalar dependencias previas (Redis)**, y responde:

1. ¿Qué órdenes ejecuta?
2. ¿Va antes o después de la etapa que despliega la aplicación? ¿Por qué tiene que ser así?
3. ¿Qué ocurriría si el entorno estuviera vacío y esa etapa no existiera?

No hay que modificarla todavía: la sesión siguiente la estudia a fondo.

## Bloque 6. Entregable

1. **Tabla de inventario** de dependencias, completa (Bloque 1).
2. **Captura de `kubectl describe service redis`** con la línea `Endpoints` visible (Bloque 2).
3. **Tabla «con Redis / sin Redis»** rellenada, y una captura de `kubectl get pods` mientras Redis está a cero y la aplicación sigue en `Running` (Bloque 3).
4. Respuesta, en dos líneas, a la pregunta de la puesta en común del Bloque 3.

---

# Parte 3. Cierre

## Preguntas para la puesta en común

1. ¿Qué diferencia hay entre el paquete `redis` de `package.json` y el servidor Redis? ¿Cuál de las dos se instala en el despliegue?
2. La aplicación arranca aunque no haya Redis. ¿Qué ventaja tiene y qué riesgo introduce para un pipeline?
3. ¿Por qué la aplicación usa `redis://redis:6379` y no la IP del Pod de Redis?
4. Redis no tiene volumen. ¿En qué caso te parecería aceptable y en cuál no?
5. En producción, la base de datos suele ser un servicio gestionado que ya existe. ¿Qué cambia en la etapa del pipeline respecto a «Instalar dependencias previas»?

**Respuestas modelo:**

1. El primero es una librería de construcción que ya va dentro de la imagen; el segundo es un servicio de ejecución que hay que instalar aparte. Se instala el servidor; el cliente ya viene en la imagen.
2. Ventaja: se recupera sola cuando Redis vuelve. Riesgo: un Pod `Running` parece sano estando a medias, así que hace falta validar la integración con pruebas.
3. Porque la IP del Pod cambia cada vez que se recrea; el nombre del Service es estable.
4. Aceptable para una caché o un laboratorio, donde se puede recalcular. No aceptable si guarda datos que no se pueden perder: entonces hace falta un volumen persistente.
5. La etapa ya no instala, solo **comprueba** que el servicio existe y responde antes de seguir, y falla con un mensaje claro si no.

## Errores frecuentes del alumnado

| Síntoma | Causa probable | Qué hacer |
|---|---|---|
| `kubectl: connection refused` | Minikube parado | `minikube status` y `minikube start` |
| El build de la rama no aparece | Falta el escaneo del job multibranch | **Scan Repository Now** |
| `kubectl exec deploy/redis` da `error: unable to upgrade connection` | El Pod de Redis no está `Running` | `kubectl get pods -l app=redis` y espera |
| `nslookup` muestra `NXDOMAIN` y termina con código 1 | Prueba antes los dominios de búsqueda; es normal si al final aparece `Name` y `Address` | Usa `getent hosts redis` para una salida limpia |
| Tras `scale --replicas=0` el Pod de Redis sigue un rato | El Pod termina de forma ordenada | Espera a que desaparezca en `kubectl get pods -w` |
| `curl` no devuelve nada al usar `$APP_URL` | La variable no está definida en esta terminal | Repite el `export APP_URL=...` en cada terminal nueva |
| El build vuelve a poner Redis a uno al lanzarse | `kubectl apply` restaura `replicas: 1` del manifiesto | Es lo esperado: la fuente de verdad es el manifiesto de Git |

## Indicadores de logro para RA3.a (orientativos)

| Nivel | Criterio |
|---|---|
| **Básico** | Identifica Redis como dependencia de la aplicación y sabe que debe estar instalada antes que ella |
| **Notable** | Completa el inventario distinguiendo tipos de dependencia y demuestra con el experimento que la aplicación se degrada sin Redis |
| **Sobresaliente** | Además explica el papel del Service, el efecto de no tener volumen y la diferencia entre instalar y comprobar una dependencia |

---

[← Índice de la UT03](./) · [Sesión 2 →](sesion2.md)
