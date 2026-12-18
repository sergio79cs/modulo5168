[← Sesión 3](sesion3.md) · [Índice de la UT03](./) · [Sesión 5 →](sesion5.md)

# Módulo 5168 Definición de flujos de procesos de despliegue continuo · Sesión 4 — Instalar la nueva versión: estrategias de despliegue

**Criterio RA3.b: cambiar una versión por otra sin dejar el servicio parado**

| Dato | Detalle |
|---|---|
| **Criterio** | RA3.b: se ha instalado la nueva versión del software en el entorno definido por la persona responsable de versiones |
| **Herramienta** | Jenkins, `kubectl` (`rollout`, `get`, `annotate`) y el Deployment de la aplicación |
| **Entregable** | Capturas de la actualización sin cortes (`RollingUpdate`) y con cortes (`Recreate`), y del historial de versiones con su causa |

---

# Parte 1. Teoría

## 1. Qué es «una nueva versión»

Hasta ahora la mayoría de nuestros despliegues eran los primeros de cada entorno, o repeticiones del mismo. Hoy el caso es otro: **ya hay una versión funcionando y hay que sustituirla por otra**. Es la situación habitual de un equipo que despliega todos los días, y es la que exige más cuidado, porque ahora hay algo que se puede romper.

En el laboratorio, una versión nueva es el resultado de combinar tres cosas:

| Qué cambia | Dónde vive | Cómo llega al clúster |
|---|---|---|
| **El código** (la imagen) | `lab/app/` → imagen `localhost:5000/modulo5168-app:N` | La etapa de build la construye y la sube; el número `N` es el del build de Jenkins |
| **La configuración** | `lab/ansible/vars/<entorno>.yml` → ConfigMap `modulo5168-config` | La etapa de Ansible la aplica (UT02) |
| **El manifiesto** | `lab/k8s/deployment.yaml` | La etapa *Desplegar nueva versión* lo completa y lo aplica |

Un cambio en cualquiera de las tres es «una nueva versión» a ojos del pipeline. Las más frecuentes son las del código.

### 1.1 El número de versión como etiqueta inmutable

La imagen se etiqueta con `BUILD_NUMBER`: la 41, la 42, la 43. Cada etiqueta apunta a **una sola imagen para siempre**, a diferencia de `latest` o `stable`, que se mueven. Esto tiene consecuencias útiles:

- Mirando el Deployment sabes **exactamente** qué código hay desplegado.
- Volver a una versión anterior es volver a una etiqueta concreta que sigue existiendo en el registro.
- Dos nodos que descarguen la misma etiqueta obtienen lo mismo, y `imagePullPolicy: IfNotPresent` no engaña (sesión 3).

El número de build no dice nada de lo que hay dentro. En un proyecto real convendría relacionarlo con el versionado semántico (`v1.4.2`) de la UT01 (etiqueta de Git → versión). Para el laboratorio, el número basta.

## 2. El entorno lo decide la persona responsable de versiones

El texto del resultado de aprendizaje dice «en el entorno definido por la persona responsable de versiones». Es un rol, no una herramienta: alguien decide **qué versión va a qué entorno y cuándo**. El pipeline no decide eso; lo ejecuta.

| Decisión | Quién la toma | Cómo se materializa en el laboratorio |
|---|---|---|
| Qué código se despliega | El equipo, al fusionar en una rama | La rama que dispara el build |
| A qué entorno | La persona responsable de versiones | **La rama**: `main` → `production`, cualquier otra → `staging` (etapa *Seleccionar entorno*) |
| Si se despliega ahora | La persona responsable de versiones | La etapa **Aprobación de despliegue a producción**: solo en `main`, pide pulsar *Desplegar* |

Y la frase termina con «para que se pueda validar antes de la puesta en funcionamiento». Es la razón de tener un entorno intermedio. El flujo normal en un equipo real es:

```
rama de trabajo ──► staging ──► (se valida) ──► main ──► production
```

En `staging` se instala la versión nueva, se ejecutan la validación y las pruebas, y solo si todo está bien se promociona. Todo lo que estudiamos en esta unidad (validar la instalación, probar la integración) se ejecuta **en el entorno de destino y antes de darlo por bueno**.

> **Una limitación de nuestro laboratorio.** `staging` y `production` comparten el mismo clúster y el mismo Deployment (`modulo5168-app`): el último despliegue sustituye al anterior. En una organización real serían clústeres o espacios de nombres separados. Aun así, el flujo del pipeline es el mismo.

## 3. Instalar la versión nueva: de los ficheros al clúster

La etapa *Desplegar nueva versión* del `Jenkinsfile` hace esto:

```groovy
def replicas = sh(script: "kubectl get configmap modulo5168-config -o jsonpath='{.data.REPLICAS}'",
                  returnStdout: true).trim()
sh "bash lab/k8s/render.sh '${FULL_IMAGE}' '${replicas}' > deployment-resolved.yaml"
sh 'kubectl apply -f deployment-resolved.yaml'
sh 'kubectl apply -f lab/k8s/service.yaml'
```

Paso a paso:

1. **Averigua las réplicas.** Las lee del ConfigMap que acaba de generar Ansible, así que cada entorno recibe las suyas.
2. **Completa el manifiesto.** `lab/k8s/deployment.yaml` contiene dos marcadores (`REGISTRY/modulo5168-app:IMAGE_TAG` y `REPLICAS`) y `render.sh` los sustituye con `sed`, produciendo `deployment-resolved.yaml`.
3. **Lo aplica.** Es el `apply` declarativo de la sesión anterior: si el Deployment existe y la imagen es nueva, Kubernetes inicia una actualización.
4. **Aplica el Service**, que no cambia pero hay que mantener.

Sustituir marcadores con `sed` funciona y se entiende, pero es una forma artesanal de parametrizar. Las herramientas habituales son **Helm** (plantillas con valores) y **Kustomize** (capas de ajustes sobre un manifiesto base). Hacen lo mismo con más garantías: el principio, un manifiesto único que se completa con valores de cada entorno, es el que ya viste con Ansible.

## 4. Qué hace Kubernetes cuando cambia la imagen

Un Deployment no gestiona Pods directamente, sino a través de un objeto intermedio, el **ReplicaSet**:

```
Deployment  ──►  ReplicaSet (versión 41)  ──►  Pods de la versión 41
            ──►  ReplicaSet (versión 42)  ──►  Pods de la versión 42
```

Cada vez que cambia la **plantilla de Pod** del Deployment (la imagen, las variables, las sondas…), Kubernetes crea un ReplicaSet nuevo con esa plantilla y mueve los Pods del viejo al nuevo, siguiendo la **estrategia** configurada. El ReplicaSet viejo no se borra: se queda con cero réplicas, y de ahí sale el historial de versiones y la posibilidad de volver atrás (apartado 8).

Lo puedes ver:

```bash
kubectl get replicaset -l app=modulo5168-app
```

Un cambio que **no** toca la plantilla (por ejemplo, el número de réplicas) no crea ReplicaSet: solo aumenta o reduce los Pods del actual.

## 5. Las estrategias de despliegue

Hay varias formas de pasar de la versión vieja a la nueva. Cada una sacrifica algo distinto.

| Estrategia | Cómo funciona | Corte de servicio | Coste | Cuándo se usa |
|---|---|---|---|---|
| **Recreate** | Para **todos** los Pods viejos y después arranca los nuevos | **Sí**, durante el cambio | El más bajo: nunca hay dos versiones a la vez | Aplicaciones que no admiten dos versiones simultáneas, o que no pueden compartir un recurso |
| **RollingUpdate** | Sustituye los Pods poco a poco: arranca uno nuevo, espera a que esté listo, retira uno viejo | **No**, si las sondas están bien | Hace falta capacidad extra mientras dura el cambio, y conviven las dos versiones | **La estrategia por defecto** de Kubernetes y la del laboratorio |
| **Blue-green** | Se levanta el entorno nuevo completo (*green*) al lado del viejo (*blue*) y se cambia el tráfico de golpe | No | El doble de recursos mientras conviven | Cuando se quiere un cambio instantáneo y un retorno inmediato |
| **Canary** | Se envía a la versión nueva solo una pequeña parte del tráfico y se observa antes de ampliar | No | Necesita medir y herramientas de reparto de tráfico | Cambios arriesgados; se verá la idea de decidir con resultados en la UT04 |

Las dos primeras las incorpora Kubernetes en el Deployment. Las dos últimas se construyen encima (con varios Deployments, Services o herramientas como Argo Rollouts o un *service mesh*) y no las practicaremos, pero hay que conocerlas porque son el vocabulario de cualquier conversación sobre despliegues.

## 6. `RollingUpdate` por dentro

El Deployment de la aplicación declara:

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxUnavailable: 0
    maxSurge: 1
```

| Parámetro | Significado | Valor del laboratorio |
|---|---|---|
| `maxSurge` | Cuántos Pods **por encima** del número de réplicas se permiten durante el cambio | 1 |
| `maxUnavailable` | Cuántos Pods pueden estar **no disponibles** durante el cambio | 0 |

Los valores pueden ser números o porcentajes del total de réplicas. Con `maxUnavailable: 0` se prohíbe quedarse por debajo de la capacidad actual, y con `maxSurge: 1` se permite una réplica de más para conseguirlo. Veamos qué ocurre en cada entorno.

**Staging** (1 réplica). Se permite como máximo 1 + 1 = 2 Pods, y siempre debe haber 1 disponible:

| Paso | Pods viejos | Pods nuevos | Disponibles |
|---|---|---|---|
| Inicio | v41 `1/1` | — | 1 |
| Se arranca el nuevo | v41 `1/1` | v42 `0/1` (arrancando) | 1 |
| El nuevo pasa su sonda | v41 `1/1` | v42 `1/1` | 2 |
| Se retira el viejo | — | v42 `1/1` | 1 |

**Production** (2 réplicas). Máximo 3 Pods, siempre al menos 2 disponibles:

| Paso | Viejos | Nuevos | Disponibles |
|---|---|---|---|
| Inicio | 2 | 0 | 2 |
| Arranca el primer nuevo | 2 | 1 (arrancando) | 2 |
| Pasa la sonda; se retira un viejo | 1 | 1 | 2 |
| Arranca el segundo nuevo | 1 | 2 (uno arrancando) | 2 |
| Pasa la sonda; se retira el último viejo | 0 | 2 | 2 |

En ambos casos el número de Pods disponibles **nunca baja del que había**. Es lo que significa «sin cortes». Y no hay que olvidar su coste: durante el cambio hace falta sitio para un Pod más (el Deployment reserva `100m` de CPU y `128Mi` de memoria por Pod).

### 6.1 La actualización solo es tan buena como la sonda

`RollingUpdate` decide que un Pod nuevo está bien cuando **pasa la sonda de preparación**. Si la sonda no comprueba lo que de verdad importa, Kubernetes retirará los Pods viejos (que funcionaban) a favor de unos nuevos que tal vez no funcionen. Dos ideas:

- **Sin sonda de preparación**, un Pod se considera listo en cuanto arranca su proceso: el tráfico llega antes de que la aplicación pueda atenderlo.
- **Con una sonda que mira poco** (como `/health`, que no comprueba Redis), el cambio puede dar por bueno un Pod que no sirve. Es el tema de la sesión 5.

Otros dos parámetros del Deployment controlan los tiempos del cambio:

| Parámetro | Qué hace | Valor por defecto |
|---|---|---|
| `minReadySeconds` | Segundos que un Pod debe estar listo, sin caerse, antes de contar como disponible | 0 |
| `progressDeadlineSeconds` | Tiempo máximo que puede pasar sin avances antes de marcar el cambio como fallido | 600 |

Cuando se agota el plazo, `kubectl rollout status` termina con error. Es lo que detecta el pipeline en la etapa *Verificar despliegue sin errores* para activar la vuelta atrás.

## 7. `Recreate`: cuándo y por qué se corta el servicio

```yaml
strategy:
  type: Recreate
```

Para todos los Pods viejos, espera a que desaparezcan y entonces crea los nuevos. Durante ese intervalo **no hay ningún Pod**, y el Service no tiene a quién enviar el tráfico: las peticiones se rechazan. Parece una mala idea, y para un servicio web casi siempre lo es. Pero tiene su sitio:

- Cuando **no pueden convivir dos versiones**: por ejemplo, si la versión nueva cambia el formato de los datos y la vieja no los entendería.
- Cuando dos Pods **no pueden compartir** un recurso (un volumen que solo se monta una vez, una licencia por instancia).
- Cuando se prefiere una ventana de mantenimiento corta y bien definida a la complejidad de la convivencia.

> **Dos versiones a la vez.** Una consecuencia de `RollingUpdate` que se olvida: mientras dura el cambio, **las dos versiones atienden peticiones**. La versión nueva debe ser compatible con los datos y las llamadas de la antigua (y la antigua con lo que escriba la nueva). Es la razón de que los cambios de formato de datos se hagan en varias fases: primero se ensancha (se acepta lo nuevo y lo viejo) y después se estrecha (se retira lo viejo).

## 8. Historial, trazabilidad y causa de cada versión

Cada ReplicaSet es una **revisión**, y Kubernetes guarda las últimas (`revisionHistoryLimit`, 10 por defecto):

```bash
kubectl rollout history deployment/modulo5168-app
```

```
REVISION  CHANGE-CAUSE
41        <none>
42        <none>
```

Los números de revisión dicen *cuántas* versiones ha habido, pero no *por qué*. La columna `CHANGE-CAUSE` se rellena con la anotación `kubernetes.io/change-cause` del Deployment. Si el pipeline la escribe en cada despliegue, el historial se convierte en una traza útil: qué build, en qué entorno, qué imagen. Es la **trazabilidad** que pedía el resultado de aprendizaje 1, ahora en el lado del despliegue.

Ese mismo historial es la base de la vuelta atrás: `kubectl rollout undo` devuelve el Deployment a la revisión anterior. Es lo que usa la función `revertirOLimpiar` de la UT02, y la UT04 lo estudiará a fondo.

## 9. Parar un Pod sin perder peticiones

Cuando Kubernetes retira un Pod viejo le envía la señal `SIGTERM` y le da un plazo (`terminationGracePeriodSeconds`, 30 segundos por defecto) antes de matarlo a la fuerza. Una aplicación bien escrita **aprovecha ese plazo para terminar las peticiones en curso**. La de este laboratorio lo hace:

```js
process.on("SIGTERM", () => {
  server.close(() => process.exit(0));
});
```

`server.close` deja de aceptar conexiones nuevas y espera a que acaben las abiertas. Sin esto, cada actualización cortaría las peticiones en vuelo. Existe un detalle adicional: Kubernetes avisa al Pod y retira su dirección del Service **a la vez**, así que durante un instante puede llegar tráfico a un Pod que ya está terminando. En sistemas muy exigentes se añade una pausa corta antes de parar (`preStop`); en el laboratorio no hace falta.

## 10. Qué evalúa el criterio RA3.b en esta sesión

- El alumnado **instala una versión nueva** mediante el pipeline y comprueba que sustituye a la anterior.
- **Explica la estrategia de actualización** y demuestra su efecto: sin cortes con `RollingUpdate`, con cortes con `Recreate`.
- Entiende que **el entorno de destino lo decide la persona responsable**, y que el pipeline lo respeta.
- **Deja trazabilidad** de lo desplegado.

## 11. Ideas clave para la pizarra

1. Una nueva versión es código, configuración o manifiesto; el despliegue las combina.
2. La etiqueta inmutable (el número de build) dice exactamente qué hay desplegado.
3. Cada cambio de plantilla de Pod crea un ReplicaSet: ahí nace el historial.
4. `RollingUpdate` conserva la capacidad; `Recreate` la corta.
5. `maxUnavailable: 0` y `maxSurge: 1` significan «nunca menos de los que había, y uno de más si hace falta».
6. La actualización solo es tan buena como la sonda que decide cuándo un Pod está listo.
7. El pipeline ejecuta; la persona responsable decide qué entorno.

---

# Parte 2. Práctica

Trabajo individual en la VM, en `feature/ut03`. Necesitarás tres terminales: una para observar los Pods, otra para medir el servicio y otra para los comandos de Git.

## Bloque 0. Estado de partida

```bash
cd ~/modulo5168-lab
git switch feature/ut03 && git pull
export APP_URL=http://192.168.49.2:30080
kubectl get deployment modulo5168-app -o wide
kubectl get replicaset -l app=modulo5168-app
kubectl rollout history deployment/modulo5168-app
curl -s $APP_URL/; echo
curl -s $APP_URL/version; echo
```

Anota la versión desplegada, el número de ReplicaSets y qué dice la columna `CHANGE-CAUSE`. El último build de la rama debe estar en verde.

## Bloque 1. Publicar una versión nueva y verla entrar sin cortes

Vas a cambiar el código para que la respuesta de `/` lo refleje. En `lab/app/server.js` cambia la línea de la ruta `/`:

```js
res.send(`Hola desde el módulo 5168 · versión ${VERSION} · UT03`);
```

(Se mantiene la palabra «Hola», que comprueba la prueba funcional.)

Antes de subir el cambio, prepara la observación.

**Terminal A (Pods):**

```bash
kubectl get pods -l app=modulo5168-app -w
```

**Terminal B (el servicio, medido cada medio segundo):**

```bash
export APP_URL=http://192.168.49.2:30080
while true; do printf "%s " "$(curl -s -o /dev/null -m 1 -w '%{http_code}' $APP_URL/health)"; sleep 0.5; done
```

Esa terminal escribe un código de estado por cada petición: `200` si el servicio responde y `000` si no consigue conexión. Déjala corriendo.

**Terminal C (Git):**

```bash
git add lab/app/server.js
git commit -m "ut03: nueva versión de la aplicación"
git push
```

Mientras Jenkins construye y despliega, observa:

- En la terminal A, el Pod nuevo aparece (`ContainerCreating`, después `Running 0/1`, después `1/1`) **antes** de que desaparezca el viejo.
- En la terminal B, la fila de `200` no se interrumpe.

Cuando termine, comprueba la versión y el historial:

```bash
curl -s $APP_URL/; echo
curl -s $APP_URL/version; echo
kubectl get replicaset -l app=modulo5168-app
kubectl rollout history deployment/modulo5168-app
```

Debe responder el texto nuevo, `/version` debe mostrar el número del último build, y el ReplicaSet anterior debe seguir existiendo con `0` réplicas.

**Punto de control:** captura de las terminales A y B durante el cambio (sin `000`) y de los ReplicaSets al final.

## Bloque 2. La misma actualización con `Recreate`

Cambia la estrategia para ver la diferencia. En `lab/k8s/deployment.yaml` sustituye el bloque `strategy` entero por este (hay que **quitar** también el bloque `rollingUpdate`, porque `Recreate` no admite esos parámetros):

```yaml
  strategy:
    type: Recreate
```

Para que el cambio tenga efecto, el build tiene que crear una versión nueva; como cada build usa un número de imagen nuevo, se cumple solo. Deja las terminales A y B corriendo y sube el cambio:

```bash
git add lab/k8s/deployment.yaml
git commit -m "ut03: estrategia Recreate"
git push
```

Esta vez, en el cambio:

- En la terminal A, el Pod viejo pasa a `Terminating` y desaparece **antes** de que el nuevo esté listo.
- En la terminal B aparecen uno o varios `000`: el servicio no ha respondido durante un intervalo.

Anota cuántos `000` han salido y rellena la tabla:

| | `RollingUpdate` (Bloque 1) | `Recreate` (Bloque 2) |
|---|---|---|
| ¿Hubo un instante sin Pods listos? | | |
| ¿Cuántos `000` salieron? | | |
| ¿Hubo dos versiones a la vez? | | |

Después **devuelve la estrategia** a como estaba, con `git revert HEAD --no-edit` y `git push`, y comprueba que el Deployment vuelve a `RollingUpdate` con `kubectl get deployment modulo5168-app -o jsonpath='{.spec.strategy}'; echo`.

**Punto de control:** captura de la terminal B con los `000` durante `Recreate`.

## Bloque 3. Más réplicas, más Pods durante el cambio (production)

En `production` hay dos réplicas. No vas a desplegar en `main`, pero puedes ver lo mismo en tu rama cambiando las réplicas de `staging`. Edita `lab/ansible/vars/staging.yml`:

```yaml
replicas: 2
```

Sube el cambio:

```bash
git add lab/ansible/vars/staging.yml
git commit -m "ut03: dos réplicas en staging"
git push
```

Cuando el build termine, comprueba con `kubectl get pods -l app=modulo5168-app` que ahora hay dos Pods. Ahora provoca **una actualización con dos réplicas**: deja la terminal A observando y lanza un build nuevo sin cambiar ningún fichero. Como cada build usa una etiqueta de imagen nueva, el Deployment se actualiza igualmente:

```bash
git commit --allow-empty -m "ut03: actualización con dos réplicas"
git push
```

Verás la secuencia de la tabla de la teoría, con **tres Pods como máximo** y siempre dos disponibles. Después deja las réplicas como estaban: revierte el commit de las réplicas (`git revert <hash> --no-edit`, con el identificador que muestra `git log --oneline`) y súbelo.

Responde: durante el cambio, ¿cuál es el número máximo de Pods que has visto a la vez? ¿Coincide con `réplicas + maxSurge`?

## Bloque 4. Dejar la causa de cada versión en el historial

Edita `lab/Jenkinsfile`. En la etapa **Desplegar nueva versión**, dentro del bloque `try`, después de `sh 'kubectl apply -f lab/k8s/service.yaml'`, añade:

```groovy
sh "kubectl annotate deployment/modulo5168-app kubernetes.io/change-cause='build ${env.BUILD_NUMBER} en ${env.TARGET_ENV}: ${env.FULL_IMAGE}' --overwrite"
```

Sube el cambio y, cuando el build termine, mira el historial:

```bash
kubectl rollout history deployment/modulo5168-app
```

La última revisión tiene ahora una causa legible, del tipo `build 47 en staging: localhost:5000/modulo5168-app:47`. Lanza un build más (un commit vacío) y comprueba que aparece otra revisión con su causa.

**Pregunta:** si alguien te pregunta qué versión se desplegó hace tres semanas en `production` y por qué, ¿qué información de este historial te sirve y cuál no?

## Bloque 5. Quién decide el entorno

No se despliega en `main` en esta unidad, así que este bloque es de lectura. Abre `lab/Jenkinsfile` y localiza las etapas **Seleccionar entorno** y **Aprobación de despliegue a producción**. Rellena:

| Pregunta | Respuesta |
|---|---|
| ¿De qué depende el valor de `TARGET_ENV`? | |
| ¿Qué rama despliega en `production`? | |
| ¿Qué pide la etapa de aprobación y en qué ramas se ejecuta? | |
| ¿Quién representa, en este pipeline, a «la persona responsable de versiones»? | |
| ¿Qué pasaría si cualquier alumno pudiera hacer `git push` a `main`? | |

Mira también, en el Console Output de uno de tus builds, la línea `Entorno de destino: staging` y comprueba que coincide con el ConfigMap:

```bash
kubectl get configmap modulo5168-config -o jsonpath='{.data.TARGET_ENV}'; echo
```

## Bloque 6. Entregable

1. Capturas de los Bloques 1 y 2 (el cambio sin cortes y con cortes) y la tabla comparativa.
2. Captura de `kubectl rollout history` con las causas (Bloque 4) y el código de la anotación.
3. Respuesta a las preguntas del Bloque 3 y del Bloque 5.
4. Respuesta a: *«¿Por qué `RollingUpdate` con `maxUnavailable: 0` no garantiza por sí solo que no haya cortes?»* (pista: ¿qué decide que un Pod está listo?)

---

# Parte 3. Cierre

## Preguntas para la puesta en común

1. ¿Qué crea Kubernetes cuando cambias la imagen de un Deployment, y qué pasa con lo anterior?
2. Con 2 réplicas, `maxSurge: 1` y `maxUnavailable: 0`, ¿cuántos Pods puede haber como máximo y cuántos disponibles como mínimo?
3. ¿En qué caso elegirías `Recreate`?
4. ¿Por qué hay que tener cuidado con los datos cuando conviven dos versiones?
5. ¿Qué aporta la anotación `change-cause`?

**Respuestas modelo:**

1. Un ReplicaSet nuevo con la plantilla nueva; el antiguo se queda con cero réplicas y forma el historial.
2. Como máximo 3 Pods y como mínimo 2 disponibles.
3. Cuando no pueden convivir dos versiones, o cuando dos Pods no pueden compartir un recurso, y se acepta una ventana de corte corta.
4. Porque durante el cambio las dos versiones leen y escriben a la vez: la nueva debe entender lo que escribe la vieja y la vieja lo que escribe la nueva.
5. Trazabilidad: queda escrito qué build, en qué entorno y con qué imagen se desplegó cada revisión.

## Errores frecuentes del alumnado

| Síntoma | Causa probable | Qué hacer |
|---|---|---|
| El Deployment no acepta `Recreate` | Se dejó el bloque `rollingUpdate` | Quítalo entero; `Recreate` no admite sus parámetros |
| No salen `000` en el Bloque 2 | El corte fue más corto que el intervalo entre peticiones | Repite con `sleep 0.2` en el bucle |
| Siguen saliendo `000` con `RollingUpdate` | La sonda da por listo un Pod que aún no responde, o la VM va justa de recursos | Mira `kubectl describe pod` y revisa los recursos disponibles |
| El `CHANGE-CAUSE` sigue en `<none>` | La anotación se ha añadido fuera del `try` o antes del `apply` | Debe ir después de `kubectl apply -f deployment-resolved.yaml` |
| `kubectl annotate` falla con comillas | Las comillas simples dentro de una cadena de Groovy | Copia el bloque tal cual del enunciado |
| El build falla en el Bloque 3 al subir réplicas | La VM no tiene memoria para tres Pods más Redis | Sube a 2 réplicas solo mientras dura la prueba y revierte |
| El `git revert` da conflicto | Se han mezclado cambios en un mismo commit | `git status`, resuelve a mano y `git revert --continue` |

## Indicadores de logro para RA3.b (orientativos)

| Nivel | Criterio |
|---|---|
| **Básico** | Despliega una versión nueva con el pipeline y comprueba que sustituye a la anterior |
| **Notable** | Demuestra la diferencia de comportamiento entre `RollingUpdate` y `Recreate` con la medición, y explica `maxSurge` y `maxUnavailable` |
| **Sobresaliente** | Además deja trazabilidad con `change-cause`, razona el papel de las sondas en la actualización y distingue quién decide el entorno de quién ejecuta el despliegue |

---

[← Sesión 3](sesion3.md) · [Índice de la UT03](./) · [Sesión 5 →](sesion5.md)
