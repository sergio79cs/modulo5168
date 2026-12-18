[← Sesión 4](sesion4.md) · [Índice de la UT03](./) · [Sesión 6 →](sesion6.md)

# Módulo 5168 Definición de flujos de procesos de despliegue continuo · Sesión 5 — Artefactos de integración: cómo se conecta la versión nueva con el resto

**Criterio RA3.b: la versión instalada tiene que poder hablar con lo que la rodea**

| Dato | Detalle |
|---|---|
| **Criterio** | RA3.b: se ha instalado la nueva versión del software y los artefactos de integración |
| **Herramienta** | `kubectl` (`describe`, `get endpoints`, `exec`), ConfigMap, Secret, sondas del Deployment |
| **Entregable** | Tabla de artefactos de integración de la aplicación, evidencia de un fallo de integración detectado por la sonda y propuesta de endpoint `/ready` |

---

# Parte 1. Teoría

## 1. Qué es un artefacto de integración

Una aplicación instalada pero aislada no sirve de nada. Para funcionar necesita **saber dónde están** las demás piezas y **poder llegar** hasta ellas. Todo lo que hace posible esa conexión, y que no es el código de la aplicación en sí, lo llamaremos **artefacto de integración**:

| Artefacto | Qué resuelve | En el laboratorio |
|---|---|---|
| **Nombre de servicio** | A quién llamar, sin depender de una IP | Service `redis` (nombre DNS `redis`) |
| **Dirección de conexión** | Cómo se lo dice la aplicación a sí misma | Variable `REDIS_URL=redis://redis:6379` en el Deployment |
| **Configuración** | Valores que cambian por entorno | ConfigMap `modulo5168-config` |
| **Credenciales** | Datos secretos para autenticarse | (aún no hay; se verá un Secret en esta sesión) |
| **Puertos y exposición** | Cómo se llega a la aplicación desde fuera | Service `modulo5168-app`, NodePort 30080 |
| **Sondas** | Cómo sabe la plataforma si todo funciona | `readinessProbe` y `livenessProbe` del Deployment |
| **Permisos y red** | Quién puede hablar con quién | (en el laboratorio, sin restricciones; en producción, NetworkPolicy y RBAC) |

Hay una idea de fondo: **el artefacto de integración se versiona y se despliega junto con la aplicación**. No se configura a mano ni se deja «como estaba». Si cambia la forma de conectar con Redis, ese cambio está en un fichero, pasa por Git, lo aplica el pipeline y queda en el historial. Es lo que se estudió con la configuración como código en la UT02, aplicado ahora a las conexiones.

## 2. El descubrimiento de servicios en Kubernetes

La aplicación se conecta a Redis con la dirección `redis://redis:6379`. La palabra `redis` no es una IP: es un **nombre DNS** que resuelve el DNS interno del clúster (CoreDNS). El recorrido completo de una conexión es:

```
Pod de la app ──► DNS: «redis» ──► IP virtual del Service (ClusterIP)
                                          │
                                          ▼
                                   Endpoints del Service
                                          │
                                          ▼
                                   Pod de Redis (puerto 6379)
```

Hay tres piezas y cada una puede fallar de forma distinta:

| Pieza | Qué es | Si falla |
|---|---|---|
| **Service** | Una IP y un nombre estables delante de un grupo de Pods | El nombre no resuelve (`ENOTFOUND`) |
| **Selector** | La etiqueta con la que el Service elige sus Pods (`app: redis`) | El Service existe pero no encuentra ningún Pod |
| **Endpoints** | La lista real de IP de Pods **listos** detrás del Service | Vacía: el nombre resuelve pero la conexión es rechazada o cae en el vacío |

Dos consecuencias prácticas:

- Un Service puede existir y estar **vacío**. `kubectl get svc` no lo muestra; hay que mirar `kubectl get endpoints redis`.
- Los Pods que **no están listos** se retiran de los endpoints. Es el mecanismo con el que una sonda de preparación protege el tráfico: sin sonda superada, no hay tráfico.

### 2.1 El nombre completo

Dentro de un espacio de nombres basta `redis`. El nombre completo es `redis.<espacio-de-nombres>.svc.cluster.local`, y sirve para llamar a un servicio de **otro** espacio de nombres. En un clúster con varios entornos (`staging`, `production`) en espacios distintos, la misma aplicación usaría el mismo nombre corto y cada entorno resolvería su propio Redis.

## 3. Dónde viven las direcciones y los secretos

Hay tres sitios posibles para un dato de conexión. No son equivalentes:

| Dónde | Para qué | Problema si se usa mal |
|---|---|---|
| **En el código** (`const url = "redis://..."`) | Valores por defecto razonables | Cambiar de entorno obliga a reconstruir la imagen |
| **En una variable del Deployment o ConfigMap** | Direcciones, niveles de log, número de réplicas | No hay problema, pero los datos son visibles para quien pueda leer el objeto |
| **En un Secret** | Contraseñas, claves, tokens | Si se confunde con un ConfigMap, se publica un secreto en claro |

En el laboratorio, `REDIS_URL` está en el Deployment y el resto de la configuración en el ConfigMap generado por Ansible. La aplicación tiene un valor por defecto que apunta al mismo sitio:

```js
const REDIS_URL = process.env.REDIS_URL || "redis://redis:6379";
```

Un valor por defecto es cómodo en desarrollo, pero tiene una trampa: si alguien escribe mal el nombre de la variable, la aplicación **no falla**, usa el valor por defecto y parece que funciona. Cuanto más sensible es un valor, más conviene que la aplicación **falle al arrancar** si falta, en vez de inventarse un valor.

> **Un Secret no es cifrado.** Kubernetes guarda los Secrets codificados en base64, que cualquiera revierte con una orden. Lo que aporta un Secret es separar la gestión: se pueden dar permisos distintos para leerlos, no se imprimen en los listados por defecto y el sistema puede cifrarlos en reposo si está configurado. Nunca se sube un Secret a Git en claro; lo habitual es crearlo desde el propio pipeline a partir de una credencial de Jenkins (como hace `registry-credentials`) o usar un gestor de secretos.

## 4. Las sondas, el contrato con la plataforma

Una sonda es una comprobación que Kubernetes repite sobre cada Pod. Hay tres tipos de interés y se usan para cosas distintas:

| Sonda | Pregunta que contesta | Si falla |
|---|---|---|
| **liveness** | ¿Está el proceso vivo o se ha quedado colgado? | Kubernetes **reinicia** el contenedor |
| **readiness** | ¿Puede atender tráfico ahora mismo? | Kubernetes **retira** el Pod del Service (no lo reinicia) |
| **startup** | ¿Ha terminado de arrancar? (aplicaciones lentas) | Retrasa las otras dos hasta que pase |

La diferencia entre las dos primeras es central. Reiniciar es una medida drástica y lenta que solo tiene sentido cuando el proceso está roto. Retirar del tráfico es suave y reversible, y es lo que corresponde cuando el Pod funciona pero **todavía no puede** (está arrancando, o le falta una dependencia).

El Deployment del laboratorio usa `/health` para ambas. `/health` solo contesta si el proceso Node responde; no mira Redis. Esto tiene una consecuencia incómoda, que vas a ver con tus propios ojos en la práctica:

> **Con `/health` como readiness, un Pod sin Redis se considera «listo».** El proceso funciona, así que la plataforma envía tráfico. La parte de la aplicación que depende de Redis (`/counter`) devuelve 503, pero el despliegue se da por correcto. Hace falta una **segunda barrera** (el script de validación de la sesión 6) que detecte el problema, y después una vuelta atrás.

### 4.1 El dilema de la sonda con dependencias

La solución evidente es que la sonda de preparación compruebe también Redis, con un endpoint `/ready`:

```js
app.get("/ready", (req, res) => {
  if (client.isReady) {
    return res.status(200).json({ status: "ready", redis: "ok" });
  }
  res.status(503).json({ status: "not ready", redis: "no disponible" });
});
```

Con eso, un Pod que no puede llegar a Redis **no pasa la sonda**, no recibe tráfico y, en una actualización progresiva, **la actualización se detiene** antes de retirar los Pods viejos. El problema se detecta en *Verificar despliegue* y no más tarde.

Pero hay un riesgo real que hay que conocer y enseñar con honestidad:

| Decisión | Ventaja | Riesgo |
|---|---|---|
| Readiness **sin** mirar dependencias (`/health`) | Si Redis cae, la aplicación sigue atendiendo lo que no lo necesita | El despliegue puede dar por bueno un Pod que no sirve |
| Readiness **mirando** dependencias (`/ready`) | La actualización se detiene si falta una dependencia | Si Redis cae, **todos** los Pods se marcan no listos a la vez y el servicio entero desaparece, incluso lo que no necesita Redis |

No hay una respuesta única. Depende de si la aplicación es útil sin su dependencia. Para este laboratorio, donde `/counter` es una parte pequeña de la aplicación, ambas posturas son defendibles. Lo que importa es que la decisión sea **consciente y esté escrita**, no que ocurra por accidente. Una regla práctica: la sonda de **liveness** nunca debe mirar dependencias externas (si Redis cae, reiniciar los Pods de la aplicación no lo arregla y además agrava el problema).

> **Lo que `/ready` comprueba y lo que no.** El endpoint de arriba contesta «hay una conexión abierta con Redis». No comprueba que la aplicación **pueda usarla**: si Redis exigiera una contraseña que la aplicación no tiene, la conexión se abre, `/ready` dice 200 y `/counter` falla con 503. Una sonda es una aproximación; la prueba de integración de la sesión 7 es la que comprueba el funcionamiento real.

## 5. Cuando la actualización se queda atascada

Combinemos lo anterior con la estrategia de la sesión 4. Imaginemos que la versión nueva trae un error en `REDIS_URL` (una letra mal escrita):

| Con readiness = `/health` | Con readiness = `/ready` |
|---|---|
| El Pod nuevo arranca, pasa la sonda y entra en el Service | El Pod nuevo arranca, **no pasa la sonda** y no entra |
| Se retira el Pod viejo, que funcionaba | El Pod viejo **sigue atendiendo**; no se retira |
| `rollout status` termina bien | `rollout status` se queda esperando y termina con error al agotar el plazo |
| La aplicación está en producción con `/counter` roto | La versión nueva nunca llegó a recibir tráfico |
| Lo detecta la validación posterior y se revierte, **con ya un periodo de daño** | Lo detecta *Verificar despliegue* y se revierte, **sin daño** |

Esta tabla es el resumen de la sesión: un buen artefacto de integración (aquí, una sonda que mira lo que importa) **convierte un fallo en producción en un fallo en el despliegue**. Se puede ver en un registro de Jenkins como un build rojo, que es mucho más barato que un incidente.

## 6. Qué evalúa el criterio RA3.b en esta sesión

- El alumnado **identifica los artefactos de integración** de la aplicación y dice dónde se definen.
- **Explica el recorrido** de una conexión (DNS, Service, endpoints, Pod).
- **Provoca y diagnostica** un fallo de integración y distingue entre «el proceso funciona» y «la aplicación sirve».
- **Argumenta** la elección de la sonda de preparación y sus riesgos.

## 7. Ideas clave para la pizarra

1. Un artefacto de integración es todo lo que conecta la aplicación con su entorno, y se despliega como código.
2. Nombre DNS → Service → endpoints → Pod: cuatro eslabones, cuatro formas de fallar.
3. Un Service puede existir y estar vacío: mira los endpoints.
4. `liveness` reinicia; `readiness` retira del tráfico. No son intercambiables.
5. Con `/health` como readiness, un Pod sin Redis parece correcto.
6. Con `/ready`, la actualización se detiene antes de retirar lo que funcionaba… pero una caída de Redis retira todos los Pods a la vez.
7. Los secretos en un Secret, nunca en Git; y base64 no es cifrado.

---

# Parte 2. Práctica

Trabajo individual en la VM, en `feature/ut03`.

## Bloque 0. Estado de partida

```bash
cd ~/modulo5168-lab
git switch feature/ut03 && git pull
export APP_URL=http://192.168.49.2:30080
kubectl get deployment,svc,pods
curl -s $APP_URL/counter; echo
```

Todo en verde, y `/counter` devolviendo un número.

## Bloque 1. Inventario de artefactos de integración

Recorre estos comandos y rellena la tabla de más abajo.

```bash
# 1. Variables que recibe la aplicación
kubectl exec deploy/modulo5168-app -- env | grep -E 'REDIS_URL|TARGET_ENV|APP_VERSION|LOG_LEVEL'

# 2. El Service de Redis y a quién apunta
kubectl describe svc redis
kubectl get endpoints redis

# 3. El Service de la aplicación
kubectl describe svc modulo5168-app

# 4. Las sondas del Deployment
kubectl get deployment modulo5168-app -o jsonpath='{.spec.template.spec.containers[0].readinessProbe}'; echo
kubectl get deployment modulo5168-app -o jsonpath='{.spec.template.spec.containers[0].livenessProbe}'; echo

# 5. Origen de cada variable
kubectl get configmap modulo5168-config -o yaml
grep -n -A3 'REDIS_URL' lab/k8s/deployment.yaml
```

Si `kubectl exec deploy/...` te da un aviso sobre el contenedor elegido, es normal; usa la salida de todas formas.

| Artefacto | Valor | ¿Dónde se define (fichero)? | ¿Quién lo aplica? |
|---|---|---|---|
| `REDIS_URL` | | | |
| Nombre y puerto del Service de Redis | | | |
| Selector del Service de Redis | | | |
| Endpoint de la sonda de readiness | | | |
| Endpoint de la sonda de liveness | | | |
| `TARGET_ENV`, `LOG_LEVEL`, `REPLICAS` | | | |

**Pregunta:** ¿qué parte de esos artefactos cambia entre `staging` y `production`, y cuál es igual?

## Bloque 2. Seguir una conexión de punta a punta

Comprueba desde dentro del Pod cada eslabón del recorrido:

```bash
# ¿Resuelve el nombre?
kubectl exec deploy/modulo5168-app -- getent hosts redis

# ¿Contesta Redis desde el Pod de la aplicación? (la imagen no trae redis-cli: usamos Node)
kubectl exec deploy/modulo5168-app -- node -e "
const net=require('net');
const s=net.connect(6379,'redis',()=>{console.log('conexión TCP abierta');s.end()});
s.on('error',e=>{console.log('error:',e.message);process.exit(1)});
"
```

Después rompe un eslabón a propósito para ver cómo se manifiesta (cada rotura se deshace antes de la siguiente):

```bash
# Rotura A: el Service sin Pods (se quita la etiqueta del Pod de Redis)
REDIS_POD=$(kubectl get pod -l app=redis -o name)
kubectl label $REDIS_POD app-
kubectl get endpoints redis
kubectl exec deploy/modulo5168-app -- getent hosts redis
curl -s -w ' [%{http_code}]\n' $APP_URL/counter
```

Observa que el nombre **sigue resolviendo** y que los endpoints aparecen vacíos (`<none>`). Es posible que `/counter` **todavía responda** `200`: la aplicación mantiene abierta la conexión que ya tenía con el Pod huérfano, que sigue vivo. Pero cualquier conexión nueva (por ejemplo, un Pod de la aplicación recién arrancado) no encontraría a nadie. Este es el motivo de que «funciona ahora» no demuestre que la integración esté sana. Además, el Deployment de Redis ha creado otro Pod, porque el que perdió la etiqueta ya no le cuenta. Deshazlo borrando el Pod huérfano:

```bash
kubectl delete $REDIS_POD
kubectl rollout status deployment/redis
kubectl get endpoints redis
```

El contador de visitas vuelve a empezar, porque Redis no tiene volumen.

Rellena: ¿qué eslabón se rompió?, ¿qué comando lo reveló?, ¿qué comando **no** lo habría revelado (`kubectl get svc`)?

## Bloque 3. Fallo de integración con la sonda actual (`/health`)

Rompe la dirección de Redis en el manifiesto. En `lab/k8s/deployment.yaml` cambia:

```yaml
- name: REDIS_URL
  value: "redis://redis-typo:6379"
```

Prepara la observación (terminal A: `kubectl get pods -l app=modulo5168-app -w`; terminal B: `while true; do curl -s -o /dev/null -w '%{http_code} ' -m 1 $APP_URL/counter; sleep 1; done`) y sube el cambio en un commit propio:

```bash
git add lab/k8s/deployment.yaml
git commit -m "ut03: REDIS_URL erróneo (prueba, con readiness /health)"
git push
```

Observa:

- ¿El Pod nuevo pasa a `1/1` aunque no encuentre Redis?
- ¿Qué códigos salen en la terminal B cuando se retira el Pod viejo?
- ¿En qué etapa del pipeline se detecta el problema y qué hace el pipeline después? (En Jenkins, abre el *Console Output* y localiza la etapa en rojo y los mensajes de vuelta atrás.)

Cuando termine, vuelve al estado correcto con `git revert HEAD --no-edit && git push`, espera al build verde y confirma que `/counter` responde con un número.

**Punto de control:** captura de la terminal B con los 503 y de la etapa que detectó el fallo.

## Bloque 4. Una sonda que mire la dependencia

Añade el endpoint `/ready` a `lab/app/server.js`, justo después de `/health`:

```js
app.get("/ready", (req, res) => {
  if (client.isReady) {
    return res.status(200).json({ status: "ready", redis: "ok" });
  }
  res.status(503).json({ status: "not ready", redis: "no disponible" });
});
```

Cambia la sonda de **preparación** (y solo ella) en `lab/k8s/deployment.yaml`: la ruta del `readinessProbe` pasa de `/health` a `/ready`. La de **liveness** se queda en `/health`.

Súbelo:

```bash
git add lab/app/server.js lab/k8s/deployment.yaml
git commit -m "ut03: sonda de readiness que comprueba Redis"
git push
```

Cuando el build termine en verde, comprueba:

```bash
curl -s -w ' [%{http_code}]\n' $APP_URL/ready
kubectl get deployment modulo5168-app -o jsonpath='{.spec.template.spec.containers[0].readinessProbe.httpGet.path}'; echo
```

## Bloque 5. Repetir el fallo con la sonda nueva

Con la terminal A y la B preparadas como en el Bloque 3, vuelve a poner el valor erróneo `redis://redis-typo:6379`, haz commit y push.

Compara con el Bloque 3 rellenando:

| | Con `/health` | Con `/ready` |
|---|---|---|
| ¿El Pod nuevo llegó a `1/1`? | | |
| ¿Cuántos 503 vio el usuario (terminal B)? | | |
| ¿Qué Pod atendió el tráfico durante el cambio? | | |
| ¿En qué etapa falló el pipeline? | | |
| ¿Se retiró el Pod viejo? | | |

Deshaz el fallo con `git revert HEAD --no-edit && git push` y espera al build verde.

> Si en este bloque el build tarda en fallar, es normal: *Verificar despliegue* espera su plazo completo antes de darse por vencido.

## Bloque 6. El coste de la sonda nueva

Ahora la otra cara. Con el despliegue sano, simula la caída de Redis:

```bash
kubectl scale deployment redis --replicas=0
sleep 10
kubectl get pods -l app=modulo5168-app
kubectl get endpoints modulo5168-app
curl -s -o /dev/null -w '%{http_code}\n' -m 2 $APP_URL/health
```

Observa cómo el Pod de la aplicación pasa a `0/1`, el Service se queda sin endpoints y **todo** el servicio deja de responder, también `/` y `/health`. Recupera Redis:

```bash
kubectl scale deployment redis --replicas=1
kubectl rollout status deployment/redis
```

y espera a que la aplicación vuelva a `1/1` por sí sola.

Responde por escrito (cinco o seis líneas): para esta aplicación, ¿qué prefieres, `/health` o `/ready` como readiness? Defiende tu decisión indicando qué parte de la aplicación sigue siendo útil sin Redis.

## Bloque 7. Un Secret (demostración)

Crea un Secret y comprueba qué es:

```bash
kubectl create secret generic redis-demo --from-literal=password='clave-de-prueba'
kubectl get secret redis-demo -o yaml
kubectl get secret redis-demo -o jsonpath='{.data.password}' | base64 -d; echo
kubectl delete secret redis-demo
```

Anota: ¿se ve la contraseña en el `get ... -o yaml`?, ¿qué has necesitado para leerla?, ¿qué conclusión sacas sobre guardar un Secret en Git?

## Bloque 8. Entregable

1. Tabla del Bloque 1 completa.
2. Respuesta del Bloque 2 y evidencias del eslabón roto.
3. Comparación de los Bloques 3 y 5, con las capturas.
4. Texto del Bloque 6 con tu decisión argumentada.
5. Respuesta a: *«¿Por qué la sonda de liveness no debe comprobar Redis?»*

**Ampliación opcional.** Pon contraseña a Redis (`--requirepass` mediante un Secret) y pasa la contraseña a la aplicación en `REDIS_URL`. Comprueba qué ocurre con `/ready` si la aplicación no tiene la clave: la conexión se abre y `/ready` da 200, pero `/counter` da 503. ¿Qué prueba lo detectaría? (Pista: la sesión 7.)

---

# Parte 3. Cierre

## Preguntas para la puesta en común

1. Enumera los eslabones entre un Pod de la aplicación y el Pod de Redis.
2. ¿Qué diferencia hay entre una sonda `liveness` y una `readiness`?
3. ¿Por qué un Service puede «existir» y no funcionar?
4. ¿Qué ventaja tiene `/ready` sobre `/health` en una actualización y qué riesgo introduce?
5. ¿Es un Secret lo mismo que cifrar?

**Respuestas modelo:**

1. Nombre DNS, Service (IP virtual), endpoints y Pod con su puerto.
2. `liveness` reinicia el contenedor cuando el proceso está roto; `readiness` retira el Pod del tráfico sin reiniciarlo cuando no puede atender todavía.
3. Porque puede no tener endpoints (el selector no coincide con ningún Pod listo).
4. Detiene la actualización si la versión nueva no llega a su dependencia; pero si la dependencia cae, retira todos los Pods a la vez.
5. No. Está codificado en base64; la protección viene de los permisos y del cifrado en reposo si está configurado.

## Errores frecuentes del alumnado

| Síntoma | Causa probable | Qué hacer |
|---|---|---|
| `getent: command not found` en el Pod | La imagen es mínima | Usa el bloque de Node del enunciado |
| `/ready` devuelve 404 | La imagen que corre es anterior al cambio del código | Comprueba que el build terminó y que `/version` es el número esperado |
| La actualización no se detiene con `/ready` | La ruta del `readinessProbe` sigue siendo `/health` | Revisa `kubectl get deployment ... -o jsonpath=...` |
| En el Bloque 2 quedan dos Pods de Redis | Es lo esperado: el huérfano sigue vivo | `kubectl delete $REDIS_POD` borra el que perdió la etiqueta |
| Tras `scale redis --replicas=0` la app no vuelve | No se esperó al `rollout status` de Redis | Espera; la aplicación reconecta sola |
| El revert deja `REDIS_URL` mal | Se revirtió el commit equivocado | `git log --oneline` y revierte el que introdujo el error |
| Se sube un Secret a Git | Se confunde base64 con cifrado | Elimínalo del historial y rota la credencial |

## Indicadores de logro para RA3.b (orientativos)

| Nivel | Criterio |
|---|---|
| **Básico** | Identifica los artefactos de integración y los ficheros donde se definen |
| **Notable** | Provoca un fallo de integración, lo diagnostica por eslabones y explica por qué la sonda `/health` no lo detecta |
| **Sobresaliente** | Compara las dos sondas con evidencias, razona el riesgo de `/ready` y distingue qué comprueba una sonda de lo que comprueba una prueba de integración |

---

[← Sesión 4](sesion4.md) · [Índice de la UT03](./) · [Sesión 6 →](sesion6.md)
