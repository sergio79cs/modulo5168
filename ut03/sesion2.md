[← Sesión 1](sesion1.md) · [Índice de la UT03](./) · [Sesión 3 →](sesion3.md)

# Módulo 5168 Definición de flujos de procesos de despliegue continuo · Sesión 2 — Instalar las dependencias desde el pipeline

**Criterio RA3.a: instalada no es lo mismo que lista**

| Dato | Detalle |
|---|---|
| **Criterio** | RA3.a: las aplicaciones adicionales previas se instalan como parte del paquete, antes de desplegar la aplicación |
| **Herramienta** | Jenkins (etapa *Instalar dependencias previas (Redis)* del `lab/Jenkinsfile`) y `kubectl` |
| **Entregable** | Capturas de la instalación desde un entorno vacío, de la ejecución repetida sin cambios y de los dos fallos provocados |

---

# Parte 1. Teoría

## 1. Por qué el orden de las etapas es una decisión de diseño

En la sesión anterior viste que las dependencias forman un grafo y que el orden de las etapas del pipeline tiene que respetarlo. Hoy lo aplicamos a una etapa concreta del `lab/Jenkinsfile`:

```groovy
stage('Instalar dependencias previas (Redis)') {
    // RA3.a — Redis debe estar disponible ANTES que la aplicación
    steps {
        sh 'kubectl apply -f lab/k8s/redis-deployment.yaml -f lab/k8s/redis-service.yaml'
        sh 'kubectl wait --for=condition=ready pod -l app=redis --timeout=90s'
    }
}
```

Hace dos cosas, y las dos importan:

1. **Instala** Redis (`kubectl apply`).
2. **Espera** a que esté lista (`kubectl wait`).

La segunda es la que más se olvida. Si el pipeline solo instalara y siguiera adelante, desplegaría la aplicación mientras Redis todavía se está descargando y arrancando. La aplicación se degradaría (ya sabes cómo), la validación de la instalación podría fallar y el error apuntaría a la aplicación, cuando la causa real es una carrera de tiempos entre dos etapas.

## 2. `kubectl apply` es declarativo e idempotente

Hay dos formas de decirle a Kubernetes que cree algo:

| Forma | Orden | Qué significa | Si ya existe |
|---|---|---|---|
| **Imperativa** | `kubectl create -f fichero.yaml` | «Crea esto» | **Error**: `AlreadyExists` |
| **Declarativa** | `kubectl apply -f fichero.yaml` | «Quiero que el clúster quede **así**» | Compara y cambia solo lo que difiera. Si no hay diferencias, no hace nada |

Una operación es **idempotente** cuando ejecutarla una vez o diez veces deja el sistema en el mismo estado. `apply` lo es, y eso es lo que permite que el pipeline ejecute la misma etapa en un entorno vacío, en uno que ya tiene Redis y en uno donde Redis está a medias, sin escribir un `if` para cada caso. La salida lo muestra:

| Salida de `kubectl apply` | Qué ha pasado |
|---|---|
| `deployment.apps/redis created` | No existía; se ha creado |
| `deployment.apps/redis configured` | Existía y el manifiesto era distinto; se ha actualizado |
| `deployment.apps/redis unchanged` | Existía y era idéntico; no se ha tocado nada |

> **Un matiz importante:** el manifiesto de Git manda. Si alguien escala Redis a cero a mano (`kubectl scale ... --replicas=0`, como hiciste en la sesión anterior), el siguiente `apply` lo vuelve a poner a `replicas: 1`, porque el manifiesto dice uno. Es la idea de la **infraestructura como código**: el estado deseado está en el repositorio, no en la memoria de quien tocó el clúster por última vez.

## 3. Qué significa «instalada»: cuatro estados distintos

La palabra «instalado» esconde varios momentos, y el pipeline tiene que saber en cuál está.

| Estado | Qué significa | Cómo se ve | Quién lo da por bueno |
|---|---|---|---|
| **1. Aceptado** | Kubernetes ha guardado el objeto | `kubectl apply` termina sin error | `apply` |
| **2. Programado** | Hay un Pod asignado a un nodo | `kubectl get pods`: `ContainerCreating` | El planificador |
| **3. En ejecución** | El contenedor está arrancado | `STATUS: Running` | El motor de contenedores |
| **4. Listo** | El programa responde y puede recibir tráfico | `READY: 1/1` | **La sonda de preparación** (*readiness probe*) |

Entre el estado 3 y el 4 puede haber mucho tiempo. Un Redis `Running` puede estar todavía cargando datos; una base de datos `Running` puede estar recuperándose de un cierre brusco. Solo el estado 4 permite desplegar encima. Por eso el pipeline espera a «listo» y no a «en ejecución».

## 4. La sonda de preparación de Redis

La sonda de la sesión anterior, ahora con todos sus campos:

```yaml
readinessProbe:
  exec:
    command: ["redis-cli", "ping"]
  initialDelaySeconds: 2
  periodSeconds: 5
```

| Campo | Qué hace |
|---|---|
| `exec.command` | Kubernetes ejecuta ese comando **dentro del contenedor**. Si termina con código 0, la sonda pasa |
| `initialDelaySeconds: 2` | No empieza a sondear hasta 2 segundos después de arrancar el contenedor |
| `periodSeconds: 5` | Repite la sonda cada 5 segundos |
| `failureThreshold` (por defecto 3) | Cuántos fallos seguidos hacen que el Pod se marque como **no listo** |
| `successThreshold` (por defecto 1) | Cuántos éxitos seguidos hacen que vuelva a estar listo |

`redis-cli ping` es una buena sonda porque comprueba lo que importa: no que el proceso exista, sino que **Redis responde `PONG`**.

Hay otros dos tipos de sonda, que ya habrás visto en el Deployment de la aplicación:

| Sonda | Pregunta | Si falla |
|---|---|---|
| **Readiness** (preparación) | «¿Puedes recibir tráfico ahora?» | El Pod sale de los destinos del Service. **No se reinicia** |
| **Liveness** (vida) | «¿Sigues vivo o te has quedado colgado?» | Kubernetes **reinicia** el contenedor |
| **Startup** (arranque) | «¿Has terminado de arrancar?» | Retrasa las otras dos hasta que pase. Útil para programas de arranque lento |

La readiness es la que decide si un Pod aparece en la lista de destinos de un Service. Un Pod no listo no recibe tráfico. En la sesión 5 sacaremos partido de ello.

## 5. Cómo espera el pipeline: `kubectl wait`

```bash
kubectl wait --for=condition=ready pod -l app=redis --timeout=90s
```

| Parte | Significado |
|---|---|
| `--for=condition=ready` | Espera a que la condición `Ready` de los Pods sea verdadera, es decir, a que pase la sonda de preparación |
| `pod -l app=redis` | Sobre los Pods que tengan la etiqueta `app=redis` |
| `--timeout=90s` | Si pasan 90 segundos sin conseguirlo, se rinde |

Si se cumple, imprime `pod/redis-… condition met` y termina con código 0. Si no, imprime `error: timed out waiting for the condition on pods/redis-…` y termina con código distinto de 0, con lo que **el `sh` de Jenkins falla y el pipeline se detiene**. Es el mismo contrato de código de salida que usas en cualquier script.

### 5.1 Una alternativa más robusta: `rollout status`

`kubectl wait` sobre Pods tiene dos puntos débiles:

- **Una carrera.** Justo después de `apply`, el Deployment ya existe pero sus Pods quizá todavía no. Si `wait` se ejecuta en ese instante, no encuentra ningún Pod y falla de inmediato (`no matching resources found`). Casi nunca ocurre, pero ocurre.
- **Mezcla Pods viejos y nuevos.** Si el Deployment se está actualizando, el selector `-l app=redis` coincide con ambos, y se espera a que **todos** estén listos, incluido el que está terminando. Si borras Redis y lo vuelves a instalar de inmediato, el Pod anterior aparece como `Terminating` y `kubectl wait` acaba con `timed out waiting for the condition on pods/…` aunque el Pod nuevo funcione bien. `rollout status`, en cambio, termina con `successfully rolled out`.

La alternativa es preguntarle al **Deployment**, no a sus Pods:

```bash
kubectl rollout status deployment/redis --timeout=90s
```

Espera a que el despliegue haya terminado: que los Pods nuevos estén listos y los antiguos retirados. Es lo que usa el pipeline para la aplicación (UT02, sesión 9). Aquí lo cambiaremos en la práctica.

## 6. Los tiempos de espera

Todo `wait` necesita un límite. Si no lo tiene, un fallo se convierte en un pipeline colgado para siempre. Elegirlo es un equilibrio:

| Límite demasiado corto | Límite demasiado largo |
|---|---|
| Falsos fallos: en la **primera** instalación hay que descargar la imagen, y eso tarda mucho más que en una ejecución normal | Un fallo real tarda mucho en notarse. El feedback llega tarde y el agente de Jenkins se queda ocupado |

La regla práctica: **estimar el caso más lento que sea normal** (descarga de imagen incluida) y añadir un margen. Jenkins ofrece una segunda capa de protección independiente de `kubectl`, el paso `timeout`, que mata el bloque si se pasa del tiempo aunque `kubectl` se cuelgue:

```groovy
timeout(time: 3, unit: 'MINUTES') {
    sh 'kubectl rollout status deployment/redis --timeout=90s'
}
```

Los dos límites no se contradicen: el de `kubectl` es el normal y da un mensaje claro; el de Jenkins es la red de seguridad.

## 7. Cuando la instalación falla

Una dependencia puede no instalarse por varios motivos, y el estado que aparece en `kubectl get pods` los delata:

| Estado del Pod | Qué ha pasado | Dónde se ve la causa |
|---|---|---|
| `ErrImagePull` / `ImagePullBackOff` | No se puede descargar la imagen (nombre o etiqueta incorrectos, el registro no responde, no hay red) | `kubectl describe pod` → *Events* |
| `Pending` | No hay sitio en el nodo (memoria o CPU) | `describe pod` → *Events*: `Insufficient memory` |
| `CrashLoopBackOff` | El contenedor arranca y termina con error, una y otra vez | `kubectl logs` y `kubectl logs --previous` |
| `Running` con `0/1` | El contenedor funciona, pero la sonda de preparación no pasa | `describe pod` → *Events*: `Readiness probe failed` |

La herramienta de diagnóstico es siempre la misma pareja: **`describe` para lo que le ha pasado al Pod desde fuera, `logs` para lo que ha dicho el programa desde dentro**.

### 7.1 Qué queda en el clúster tras un fallo

Aquí hay una decisión de diseño que conviene mirar de cerca. En la UT02 aprendiste a limpiar lo que una ejecución fallida deja a medias (`limpiarSiPrimeraInstalacion`). Sin embargo, la etapa de Redis **no** llama a esa limpieza. ¿Es un error del pipeline?

No necesariamente. Redis no es «un objeto de esta ejecución»: es una dependencia que **sobrevive a las versiones de la aplicación**, y que puede contener datos. Si el pipeline la borrase cada vez que algo sale mal, un fallo en el despliegue de la aplicación se llevaría por delante los datos de la versión que sí funcionaba. Lo más prudente es dejar Redis como está y que el pipeline informe con claridad de lo que ha fallado.

Lo que sí necesita el pipeline es **dejar pistas**. Un fallo del tipo `error: timed out waiting for the condition` no dice nada sobre la causa. Un bloque `post { failure { ... } }` en la etapa puede volcar al log el estado de los Pods y sus eventos, de modo que quien lea el Console Output no tenga que conectarse al clúster para saber por qué. Lo escribirás en la práctica.

## 8. Qué dice cada fallo sobre el diseño

Dos fallos de instalación con la misma causa (una imagen que no existe) se comportan de forma muy distinta según el estado de partida del clúster:

| | Entorno vacío (primera instalación) | Entorno con Redis ya funcionando |
|---|---|---|
| Qué crea `apply` | Un Deployment nuevo con un Pod que no arranca | Un **segundo** Pod (el nuevo), que no arranca; el antiguo sigue ahí |
| Pods de Redis | 1, en `ImagePullBackOff` | 2: el antiguo `1/1` y el nuevo en `ImagePullBackOff` |
| ¿Hay Redis funcionando? | No | **Sí**, el antiguo |
| ¿Funciona la aplicación? | No se llega a desplegar | Sigue funcionando con el Redis antiguo |
| Resultado del pipeline | Rojo | Rojo |

Es la misma enseñanza de la UT02: **un fallo sobre un entorno ya desplegado no tiene por qué afectar al servicio**, siempre que la estrategia de actualización lo proteja. En el segundo caso, Kubernetes no retira el Pod antiguo hasta que el nuevo está listo, y por eso el servicio no se cae. La sesión 4 estudia esa estrategia.

## 9. Otras herramientas de Jenkins para esta etapa

| Paso | Para qué sirve | Ejemplo |
|---|---|---|
| `retry(n)` | Repite el bloque hasta `n` veces si falla | `retry(2) { sh '...' }` |
| `timeout` | Corta el bloque si supera el tiempo | Ver apartado 6 |
| `post { failure {} }` en una etapa | Código que solo se ejecuta si **esa** etapa falla | Volcar el estado de los Pods |
| `post { always {} }` | Se ejecuta siempre, pase lo que pase | Recoger registros |

> **Cuidado con `retry`.** Reintentar es útil contra fallos pasajeros (una red que parpadea) y perjudicial contra fallos permanentes (una imagen que no existe): repites lo mismo y tardas el doble en enterarte. No lo uses para tapar un fallo que no entiendes.

## 10. Lo que evalúa el criterio RA3.a en esta sesión

- El pipeline **instala la dependencia antes** que la aplicación.
- **Espera a que esté lista**, no solo a que esté creada.
- Si la instalación falla, el pipeline **se detiene antes de desplegar la aplicación** y deja información para diagnosticar.

## 11. Ideas clave para la pizarra

1. Instalar y esperar son dos cosas distintas, y las dos van en la etapa.
2. `apply` es declarativo e idempotente: funciona igual en un entorno vacío que en uno ya desplegado.
3. «Listo» (`1/1`) no es lo mismo que «en ejecución» (`Running`).
4. Todo `wait` lleva un límite, y el límite se elige con la primera instalación en mente.
5. La causa de un fallo está en `describe` (el Pod desde fuera) y en `logs` (el programa desde dentro).
6. Una dependencia con datos no se borra al fallar: se informa.

---

# Parte 2. Práctica

Trabajo individual en la VM, sobre la rama `feature/ut03` creada en la sesión 1. Cada cambio se hace en el repositorio y se sube con `git push`; Jenkins construye la rama solo (o con **Scan Repository Now**). Mantén abierta una terminal con `kubectl get pods -w` para ver el clúster mientras Jenkins trabaja.

## Bloque 0. Estado de partida

```bash
cd ~/modulo5168-lab
git switch feature/ut03 && git pull
kubectl get deployment modulo5168-app redis
```

Deben aparecer los dos Deployments, con `READY` completo. Si no, lanza un build de la rama y espera al verde antes de seguir.

## Bloque 1. Leer la etapa

Abre `lab/Jenkinsfile` y localiza la etapa **Instalar dependencias previas (Redis)**. Responde en el cuaderno:

1. ¿Qué dos órdenes `sh` contiene y qué hace cada una?
2. ¿Qué etapa va justo antes y cuál justo después? ¿Podrías intercambiar el orden de esta con la que la sigue? ¿Por qué?
3. ¿Qué pasa con el pipeline si el `kubectl wait` termina con error?

## Bloque 2. Instalación desde un entorno vacío

Vas a simular el primer despliegue: un clúster sin Redis ni aplicación. Borra los dos Deployments y el Service de Redis (el ConfigMap y el Service de la aplicación pueden quedar; los recreará el pipeline):

```bash
kubectl delete deployment modulo5168-app redis --ignore-not-found
kubectl delete service redis --ignore-not-found
kubectl get deployment,pods
```

Debe indicar `No resources found` para Deployments y Pods. Ahora lanza un build sin cambiar ningún fichero:

```bash
git commit --allow-empty -m "ut03: instalación desde cero"
git push
```

En la terminal con `kubectl get pods -w`, observa la secuencia de los Pods de Redis: `ContainerCreating`, después `Running` con `0/1` y, por último, `Running` con `1/1`. En el **Console Output** del build localiza:

- Las líneas `deployment.apps/redis created` y `service/redis created`.
- La línea `pod/redis-… condition met`.
- Que la etapa **Desplegar nueva versión** empieza **después** de esa línea.

**Punto de control:** captura del Console Output con las tres cosas anteriores visibles, y de `kubectl get pods` con Redis y la aplicación en `1/1`.

## Bloque 3. Idempotencia: lo mismo, dos veces

Sin tocar nada, vuelve a lanzar un build (otra confirmación vacía). En el Console Output de la etapa de Redis, anota qué dice ahora:

```
deployment.apps/redis unchanged
service/redis unchanged
```

Compruébalo también a mano, y mira la diferencia con la forma imperativa:

```bash
kubectl apply -f lab/k8s/redis-deployment.yaml -f lab/k8s/redis-service.yaml
kubectl create -f lab/k8s/redis-deployment.yaml
```

El `apply` termina bien (y repite `unchanged`). El `create` falla con `Error from server (AlreadyExists)`.

**Pregunta:** si la etapa del pipeline usara `kubectl create`, ¿qué pasaría en el segundo despliegue?

## Bloque 4. Fallo de instalación sobre un entorno vacío

Vas a hacer que la imagen de Redis no se pueda descargar. Primero, para no esperar 90 segundos en cada intento, baja el límite de la espera: en `lab/Jenkinsfile`, en la etapa de Redis, cambia `--timeout=90s` por `--timeout=30s`, y súbelo **en su propio commit** (este cambio sí se queda):

```bash
git add lab/Jenkinsfile
git commit -m "ut03: espera de Redis a 30 segundos"
git push
```

Espera a que ese build termine en verde. Después vuelve a dejar el clúster vacío:

```bash
kubectl delete deployment modulo5168-app redis --ignore-not-found
kubectl delete service redis --ignore-not-found
```

En `lab/k8s/redis-deployment.yaml` cambia la imagen por una etiqueta que no existe:

```yaml
image: redis:7-alpine-noexiste
```

Y súbelo en **otro commit distinto**, para poder deshacerlo después sin tocar el anterior:

```bash
git add lab/k8s/redis-deployment.yaml
git commit -m "ut03: provoco fallo de imagen en Redis (entorno vacío)"
git push
```

Espera a que Jenkins termine. Debe quedar en **rojo** en la etapa de Redis. Comprueba:

```bash
kubectl get pods -l app=redis
kubectl describe pod -l app=redis | tail -n 15
kubectl get deployment modulo5168-app
```

Debes ver:

- El Pod de Redis en `ErrImagePull` o `ImagePullBackOff`, y en *Events* un mensaje que dice que no se ha podido descargar `redis:7-alpine-noexiste`.
- En el Console Output, `error: timed out waiting for the condition`: no dice la causa, solo que se agotó el tiempo.
- `kubectl get deployment modulo5168-app` responde `NotFound`: **la aplicación no se ha desplegado**, que es justo lo que queríamos. El pipeline no ha construido una aplicación sobre una dependencia rota.

Responde en el cuaderno: ¿qué objetos ha dejado esta ejecución en el clúster? (pista: `kubectl get all,configmap`). ¿Por qué el pipeline no los limpia?

Deshaz solo el cambio de la imagen (el de los 30 segundos se queda: en una primera instalación real convendría más margen, pero aquí queremos feedback rápido):

```bash
git revert HEAD --no-edit
git push
```

Espera al build. Debe terminar en **verde** y dejar de nuevo Redis y la aplicación en `1/1`.

**Punto de control:** captura del build en rojo con el `timed out`, y de `kubectl describe pod` con el evento de la imagen.

## Bloque 5. Fallo de instalación sobre un entorno que ya funciona

Con Redis y la aplicación funcionando (build anterior en verde), repite el cambio de imagen, esta vez **sin vaciar el clúster**:

```bash
sed -i 's#image: redis:7-alpine#image: redis:7-alpine-noexiste#' lab/k8s/redis-deployment.yaml
git add lab/k8s/redis-deployment.yaml
git commit -m "ut03: provoco fallo de imagen en Redis (entorno desplegado)"
git push
```

Cuando el build esté en rojo, mira el estado y comprueba si la aplicación sigue funcionando:

```bash
kubectl get pods -l app=redis
kubectl get pods -l app=modulo5168-app
export APP_URL=http://192.168.49.2:30080
curl -s $APP_URL/counter; echo
```

Esta vez hay **dos** Pods de Redis: el antiguo, en `1/1`, y el nuevo, en `ImagePullBackOff`. Y `/counter` **sigue funcionando**, con el contador intacto, porque el Service solo envía tráfico a los Pods listos.

Rellena la tabla comparando con el Bloque 4:

| | Entorno vacío | Entorno con Redis funcionando |
|---|---|---|
| Resultado del build | | |
| Pods de Redis | | |
| ¿Responde `/counter`? | | |
| ¿Se despliega la aplicación? | | |

Deshaz el cambio:

```bash
git revert HEAD --no-edit
git push
```

Debe volver al verde, y el Pod en error desaparece cuando Kubernetes completa la actualización.

**Punto de control:** la tabla rellena y la captura de `kubectl get pods -l app=redis` con los dos Pods.

## Bloque 6. Mejorar la etapa: esperar mejor y dejar pistas

Vas a corregir los dos puntos débiles de la etapa: la espera y la falta de diagnóstico. Sustituye en `lab/Jenkinsfile` la etapa **Instalar dependencias previas (Redis)** por esta:

```groovy
stage('Instalar dependencias previas (Redis)') {
    // RA3.a — Redis debe estar instalado y LISTO antes que la aplicación
    steps {
        sh 'kubectl apply -f lab/k8s/redis-deployment.yaml -f lab/k8s/redis-service.yaml'
        timeout(time: 3, unit: 'MINUTES') {
            sh 'kubectl rollout status deployment/redis --timeout=90s'
        }
    }
    post {
        failure {
            echo 'No se ha podido instalar Redis. Estado de sus Pods y eventos:'
            sh 'kubectl get pods -l app=redis || true'
            sh 'kubectl describe pods -l app=redis | tail -n 20 || true'
        }
    }
}
```

Observa tres cosas: se pregunta por el **Deployment** (`rollout status`) y no por los Pods; hay una red de seguridad de Jenkins (`timeout`) además del límite de `kubectl`; y el bloque `post { failure }` vuelca el diagnóstico al log. El `|| true` evita que un fallo del propio diagnóstico oculte el error original.

Sube el cambio y comprueba que el build queda en verde. Después **comprueba que la mejora sirve**: repite el fallo del Bloque 5 (cambia la imagen de Redis por `redis:7-alpine-noexiste` y súbelo). Ahora, en el Console Output, justo después del `timed out`, aparecen los Pods y los eventos con el motivo (`Failed to pull image`). Quien lea el log ya no necesita entrar en el clúster para saber qué ha pasado.

Revierte el cambio de imagen (`git revert HEAD --no-edit` y `git push`) y deja el build en verde, con la etapa mejorada.

**Punto de control:** captura de la etapa en rojo con el diagnóstico visible en el log, y del build final en verde.

## Bloque 7. Entregable

1. Captura de la instalación desde un entorno vacío con el orden Redis → aplicación visible (Bloque 2).
2. Salida de `unchanged` en la segunda ejecución y del error de `create` (Bloque 3).
3. Capturas del fallo sobre entorno vacío y sobre entorno funcionando, y la tabla comparativa (Bloques 4 y 5).
4. La etapa mejorada del Bloque 6, funcionando, con el diagnóstico visible en el log.
5. Respuesta a: *«¿Por qué el pipeline no borra Redis cuando falla su instalación?»*

---

# Parte 3. Cierre

## Preguntas para la puesta en común

1. ¿Qué diferencia hay entre un Pod `Running` y uno `1/1`?
2. ¿Qué habría pasado en el Bloque 4 si la etapa de Redis solo hubiera ejecutado `kubectl apply` y no hubiera esperado?
3. ¿Por qué el segundo fallo (Bloque 5) no tumbó la aplicación?
4. ¿Cuándo usarías `retry` en esta etapa y cuándo no?
5. ¿Qué información mínima debería dejar un pipeline en el log cuando una dependencia no se instala?

**Respuestas modelo:**

1. `Running` significa que el contenedor está arrancado; `1/1` en `READY`, que además pasa su sonda de preparación y puede recibir tráfico.
2. Habría continuado y desplegado la aplicación sobre un Redis inexistente. La aplicación habría arrancado degradada y el fallo habría aparecido más tarde, en la validación, apuntando a la aplicación en lugar de a Redis.
3. Porque Kubernetes no retira el Pod antiguo hasta que el nuevo está listo, y el Service solo reparte tráfico entre los Pods listos. El Pod antiguo siguió atendiendo.
4. Útil ante un fallo pasajero (una descarga que se corta por la red). No, ante un fallo permanente como una etiqueta de imagen que no existe: repetirías lo mismo.
5. Qué etapa falló, el estado de los Pods afectados y sus eventos (o los últimos mensajes del log), para identificar la causa sin entrar en el clúster.

## Errores frecuentes del alumnado

| Síntoma | Causa probable | Qué hacer |
|---|---|---|
| Tras borrar los Deployments, el build falla en la etapa de Ansible | El ConfigMap o la rama no están como se esperaba | Mira el Console Output; lanza un build normal antes de repetir la prueba |
| El build tarda más de lo esperado en fallar | El `--timeout` sigue en `90s` | Cámbialo a `30s` como indica el Bloque 4 |
| `ErrImagePull` y no `ImagePullBackOff` (o al revés) | Son dos fases del mismo fallo: primero el error, luego la espera entre reintentos | No hay diferencia en lo que importa: la imagen no se puede descargar |
| La etapa mejorada falla con un error de sintaxis de Groovy | Una llave o una comilla mal cerradas al pegar | Compara con el bloque del enunciado; Jenkins indica la línea |
| El Pod de Redis nuevo sigue en error después de revertir | Kubernetes aún no ha completado la actualización | Espera a que termine el build en verde y mira `kubectl get pods` de nuevo |
| `kubectl describe pod -l app=redis` muestra dos Pods | Es el caso del Bloque 5 | Es lo esperado; lee los eventos del Pod que no está `1/1` |

## Indicadores de logro para RA3.a (orientativos)

| Nivel | Criterio |
|---|---|
| **Básico** | La etapa instala Redis antes que la aplicación y el alumno explica por qué ese orden |
| **Notable** | Distingue «en ejecución» de «listo», demuestra la idempotencia y diagnostica un fallo de imagen con `describe` |
| **Sobresaliente** | Además compara el fallo sobre entorno vacío y sobre entorno funcionando, y mejora la etapa con `rollout status`, `timeout` y diagnóstico en `post` |

---

[← Sesión 1](sesion1.md) · [Índice de la UT03](./) · [Sesión 3 →](sesion3.md)
