[← Sesión 6](sesion6.md) · [Índice de la UT03](./) · [Sesión 8 →](sesion8.md)

# Módulo 5168 Definición de flujos de procesos de despliegue continuo · Sesión 7 — Pruebas de integración automáticas

**Criterio RA3.c: comprobar que el software desplegado se integra, de verdad, con el resto de aplicaciones**

| Dato | Detalle |
|---|---|
| **Criterio** | RA3.c: se ha comprobado el software desplegado con scripts de prueba, garantizando la integración automática con el resto de aplicaciones |
| **Herramienta** | Bash, `curl`, `kubectl exec`, etapa *Probar integración* de Jenkins |
| **Entregable** | `lab/scripts/test-integracion.sh` mejorado (v2), pruebas de reinicio, informe archivado por el pipeline |

---

# Parte 1. Teoría

## 1. De «está instalado» a «funciona con lo demás»

La validación de la sesión 6 contesta: *¿lo instalado es lo que quería y responde?* La **prueba de integración** contesta otra pregunta distinta:

> *¿Hace la aplicación, junto con las aplicaciones de las que depende, lo que se espera de ella?*

Una aplicación puede estar bien instalada, responder a `/health`, tener `/ready` en verde, y aun así no cumplir su función: porque escribe en el sitio equivocado, porque lee un dato con otro formato, porque cree que ha guardado y no ha guardado. Esos fallos solo aparecen **cuando las dos piezas se usan juntas**. De ahí la palabra «integración».

El resultado de aprendizaje lo dice así: *garantizando la integración automática con el resto de aplicaciones*. La clave es **automática**: la prueba se escribe una vez y la ejecuta el pipeline en cada despliegue, sin que nadie tenga que acordarse.

### 1.1 Los niveles de prueba

| Nivel | Qué prueba | Con qué | Rapidez | Dónde se hace |
|---|---|---|---|---|
| **Unitaria** | Una función suelta | El código, sin red | Muy rápida | Etapa de *build* (UT01–UT02) |
| **Humo (smoke)** | Que lo esencial responde | Una aplicación desplegada | Rápida | *Validar instalación* (sesión 6) |
| **Integración** | Que dos o más piezas colaboran | La aplicación **y** sus dependencias reales | Media | **Esta sesión** |
| **Extremo a extremo (E2E)** | Un recorrido completo de usuario | Todo el sistema, incluido el navegador | Lenta | Fuera del alcance del laboratorio |
| **Carga y no funcionales** | Rendimiento, resistencia | Tráfico simulado | Variable | Etapa *Validación automática completa* (UT04) |

Se suele dibujar como una **pirámide**: muchas pruebas unitarias, menos de integración, pocas de extremo a extremo. Cuanto más arriba, más cuestan, más tardan y más fallan por motivos ajenos al código. Este equilibrio también ayuda a decidir **dónde** poner cada comprobación: lo que se pueda verificar con una prueba rápida y barata no se verifica con una lenta y cara.

## 2. Qué integración tenemos que probar

La aplicación y Redis colaboran en un único contrato:

> `GET /counter` hace `INCR visitas` en Redis y devuelve el valor resultante como `{"visitas": N}`.

De ese contrato salen las afirmaciones que una prueba de integración puede comprobar:

| Afirmación | Cómo se comprueba | Qué detecta si falla |
|---|---|---|
| El contador **crece** entre dos llamadas | Dos `GET /counter` seguidos: la segunda es mayor | Que no se escribe o no se lee |
| La aplicación escribe **en el Redis correcto** | Comparar el valor de la aplicación con `redis-cli get visitas` dentro de Redis | Que la aplicación habla con otro Redis o con una copia |
| El dato **sobrevive al reinicio de la aplicación** | Borrar el Pod de la aplicación y comprobar que el contador continúa | Que la aplicación guarda estado en su memoria en lugar de en Redis |
| La aplicación **se recupera** si Redis se reinicia | Borrar el Pod de Redis y comprobar que vuelve a funcionar | Que la reconexión no funciona |
| El dato **no sobrevive** al reinicio de Redis (aquí, por diseño) | Contador a 1 tras reiniciar Redis | Es un hecho a conocer, no un fallo: Redis no tiene volumen |

La tercera es la que más enseña: una aplicación «sin estado» (*stateless*) guarda **todo** lo importante fuera de sí misma, y por eso se puede destruir y recrear a voluntad. Es lo que hace posibles las actualizaciones progresivas de la sesión 4.

## 3. Análisis de la prueba original

```bash
V1=$(curl -s --connect-timeout 3 --max-time 5 --retry 3 --retry-delay 2 --retry-all-errors "${APP_URL}/counter" | grep -o '[0-9]*')
V2=$(curl -s --connect-timeout 3 --max-time 5 --retry 3 --retry-delay 2 --retry-all-errors "${APP_URL}/counter" | grep -o '[0-9]*')

if [ -n "$V1" ] && [ -n "$V2" ] && [ "$V2" -eq $((V1 + 1)) ]; then
  echo "PASS: el contador se incrementa correctamente vía Redis ($V1 -> $V2)"
else
  echo "FAIL: la integración con Redis no funciona como se espera"
  exit 1
fi
```

Tiene la idea correcta (leer dos veces y comparar) y dos defectos:

| # | Defecto | Cuándo se nota |
|---|---|---|
| 1 | `V2 == V1 + 1` exige que **nadie más** haya llamado a `/counter` entre las dos lecturas | Con tráfico concurrente (la carga de la etapa *Validación automática*, un compañero con `curl`, los monitores): la prueba falla **sin haber ningún error real** |
| 2 | `grep -o '[0-9]*'` extrae **cualquier** secuencia de dígitos de la respuesta | Si el formato de la respuesta cambiara (`{"version":2,"visitas":5}`), mezclaría números y daría resultados inesperados; y si hay varios números en una línea, `V1` tendría saltos de línea |

El primero es el más grave porque produce el peor tipo de fallo en un pipeline: la **prueba inestable** (*flaky test*), que a veces pasa y a veces no, sin que cambie el código.

### 3.1 La prueba inestable cuesta más que no tener prueba

Una prueba que falla de vez en cuando por motivos ajenos al código tiene tres efectos, todos malos:

1. **El equipo deja de fiarse** del rojo: «seguro que es la prueba que falla a veces», y se relanza el build sin mirar.
2. **Se pierde el tiempo** con falsas alarmas.
3. Un fallo **real** pasa desapercibido porque se confunde con el ruido.

Con la vuelta atrás automática el daño es mayor: un fallo falso **revierte un despliegue correcto**. La regla es que una prueba debe fallar **solo** cuando hay un error, y para ello debe comprobar **lo que garantiza el contrato** y nada más. El contrato es «el contador crece» (más grande), no «crece exactamente en uno».

## 4. Versión 2 de la prueba

```bash
#!/bin/bash
# Prueba de integración app + Redis (v2).
# El contador debe crecer entre dos llamadas seguidas: si crece, la app escribe en Redis
# y lo lee de vuelta. No exige que crezca exactamente en uno (puede haber más tráfico).
APP_URL="${APP_URL:-http://192.168.49.2:30080}"

leer_contador() {
  curl -s --connect-timeout 3 --max-time 5 --retry 3 --retry-delay 2 --retry-all-errors "${APP_URL}/counter" | sed -n 's/.*"visitas":\([0-9]*\).*/\1/p'
}

V1=$(leer_contador)
V2=$(leer_contador)

if [ -n "$V1" ] && [ -n "$V2" ] && [ "$V2" -gt "$V1" ]; then
  echo "PASS: el contador crece vía Redis ($V1 -> $V2)"
else
  echo "FAIL: la integración con Redis no funciona (primera lectura: '${V1}', segunda: '${V2}')"
  exit 1
fi
```

Cambios: se extrae el valor de `"visitas"` por su nombre (no cualquier número), se compara con `-gt` en lugar de `-eq` y el mensaje de fallo dice qué se leyó, que es lo que necesitará quien tenga que diagnosticarlo.

### 4.1 Una prueba con efectos secundarios

A diferencia de la validación, **esta prueba escribe** (el contador sube). Es inevitable: la integración consiste precisamente en que la escritura llegue a Redis. Pero eso obliga a decidir **dónde se ejecuta**:

| Entorno | ¿Es aceptable que la prueba escriba? |
|---|---|
| Desarrollo y staging | Sí: los datos son de prueba |
| Producción | Con cuidado: un contador de visitas real no debería inflarse con cada despliegue |

En un sistema real se usan **datos de prueba marcados** (una clave específica, un usuario de prueba) o un modo de solo lectura. Para esta aplicación, el efecto es un contador, y lo asumimos conscientemente; lo importante es **saber** que existe y decirlo.

## 5. La comprobación por los dos lados

Una mejora importante: no creernos solo lo que dice la aplicación. Si la aplicación afirma que el contador vale 7, **Redis** debe decir lo mismo:

```bash
kubectl exec deploy/redis -- redis-cli get visitas
```

Es una comprobación **desde los dos extremos**: «la aplicación dice X» y «la otra aplicación tiene X». Si coinciden, la integración es real. Si no, hay un problema (la aplicación escribe en otro sitio, o el valor se transforma por el camino).

Esto exige que el pipeline pueda usar `kubectl exec`, que sí puede (tiene el kubeconfig `kubeconfig-aula`), y deja claro un matiz: la prueba de integración tiene más permisos que una petición externa, porque entra en el clúster.

## 6. Dónde se ejecuta y cómo se conservan los resultados

Un `echo "PASS"` en el registro de Jenkins es una evidencia débil: está mezclado con cientos de líneas. Para guardarlo como **informe del build** se archiva la salida:

```groovy
sh '''
  mkdir -p test-results
  bash -o pipefail -c "bash lab/scripts/test-integracion.sh | tee test-results/integracion-${BUILD_NUMBER}.txt"
'''
archiveArtifacts artifacts: 'test-results/*.txt', allowEmptyArchive: true
```

Dos puntos delicados:

- **`tee` oculta el fallo.** En una tubería (`a | b`), el código de salida es el del **último** comando; si el script falla pero `tee` funciona, la tubería sale con 0. `pipefail` hace que la tubería falle si **cualquier** parte falla. Sin él, la prueba puede estar rota y el pipeline en verde.
- **`archiveArtifacts`** guarda el fichero con el build para descargarlo después. Es lo que permite, semanas más tarde, ver qué se probó en cada versión: trazabilidad de las pruebas.

## 7. Pruebas que rompen cosas a propósito

Algunas comprobaciones de integración consisten en **provocar un fallo** y ver cómo reacciona el sistema. A esto se le llama a veces ingeniería del caos en su versión más pequeña:

- Matar el Pod de la aplicación y ver que Kubernetes lo recrea y el contador continúa.
- Matar el Pod de Redis y ver que la aplicación se recupera sola.

Son pruebas valiosas, pero **no son para ejecutar en cada despliegue de producción**: interrumpen el servicio. Se hacen a mano, en entornos de pruebas, o en ventanas controladas. En esta sesión las harás a mano para entender qué garantiza la arquitectura.

## 8. Qué evalúa el criterio RA3.c en esta sesión

- **Distingue** entre validar la instalación y probar la integración.
- **Escribe** una prueba de integración que falle solo cuando hay un error real.
- **Comprueba** por los dos lados y explica qué demuestra cada comprobación.
- **Demuestra** el comportamiento de la aplicación ante reinicios y lo relaciona con que sea *stateless*.
- **Conserva** las evidencias de la prueba en el pipeline.

## 9. Ideas clave para la pizarra

1. Humo: «¿responde?». Integración: «¿colabora con lo demás?».
2. Una prueba debe comprobar lo que garantiza el contrato, y nada más: `-gt`, no `-eq`.
3. Una prueba inestable es peor que no tener prueba.
4. Comprobar por los dos lados: lo que dice la aplicación y lo que tiene la otra pieza.
5. *Stateless*: el estado vive fuera; la aplicación se puede destruir sin perder datos.
6. Redis sin volumen es una decisión conocida: se pierde el dato si Redis se reinicia.
7. `tee` sin `pipefail` oculta fallos.

---

# Parte 2. Práctica

Trabajo individual en la VM, en `feature/ut03`.

## Bloque 0. Estado de partida

```bash
cd ~/modulo5168-lab
git switch feature/ut03 && git pull
export APP_URL=http://192.168.49.2:30080
kubectl get pods
bash lab/scripts/test-integracion.sh; echo "rc=$?"
```

La prueba original debe pasar en un clúster tranquilo. Anota el resultado.

## Bloque 1. Hacer fallar la prueba original sin ningún error real

Vas a reproducir el defecto 1. Abre **dos terminales**.

**Terminal A (tráfico de fondo que simula otros usuarios):**

```bash
export APP_URL=http://192.168.49.2:30080
while true; do curl -s -o /dev/null $APP_URL/counter; sleep 0.1; done
```

**Terminal B (la prueba, varias veces):**

```bash
export APP_URL=http://192.168.49.2:30080
for i in 1 2 3 4 5 6 7 8; do bash lab/scripts/test-integracion.sh; done
```

Anota cuántas veces pasa y cuántas falla. La aplicación funciona perfectamente en todo momento, y aun así la prueba falla de forma intermitente. Eso es una prueba inestable. **Deja la terminal A en marcha** para el siguiente bloque.

## Bloque 2. Escribir la versión 2

Edita `lab/scripts/test-integracion.sh` y sustituye su contenido por el del apartado 4 de la teoría. Con la terminal A todavía en marcha, repite el bucle de ocho ejecuciones. Ahora deben pasar siempre. Después detén el tráfico de fondo con `Ctrl+C`.

| | Original | Versión 2 |
|---|---|---|
| Ejecuciones con tráfico de fondo | 8 | 8 |
| Pasan | | |
| Fallan | | |

Comprueba también que la v2 **sigue detectando un fallo real**: apaga Redis y ejecútala.

```bash
kubectl scale deployment redis --replicas=0
sleep 8
bash lab/scripts/test-integracion.sh; echo "rc=$?"
kubectl scale deployment redis --replicas=1
kubectl rollout status deployment/redis
```

Debe devolver `rc=1`. Espera a que la aplicación vuelva a estar `1/1` (con la sonda `/ready` tarda unos instantes en recuperarse).

## Bloque 3. Comprobar por los dos lados

Una comparación del tipo «el valor de Redis es igual o mayor que el de la aplicación» es débil: si Redis ya tenía un valor alto de antes, aprobaría aunque la aplicación escribiera en otro sitio. Es más sólido medir **lo que cambia en Redis por culpa de nuestras dos llamadas**:

1. Antes de llamar a la aplicación, lee el valor de Redis (si la clave no existe, es 0).
2. Llama dos veces a `/counter` (como ya hace la prueba).
3. Después, lee de nuevo el valor de Redis.
4. Exige que Redis haya subido **al menos 2** (nuestras dos llamadas; si hay más tráfico, subirá más).

Un esquema de partida, que debes integrar tú en `lab/scripts/test-integracion.sh` (la lectura inicial va antes de leer `V1`, y la final después de `V2`):

```bash
leer_redis() {
  R=$(kubectl exec deploy/redis -- redis-cli get visitas 2>/dev/null | tr -d '\r')
  echo "${R:-0}"
}

R_ANTES=$(leer_redis)
# ... aquí V1 y V2, como antes ...
R_DESPUES=$(leer_redis)

if [ $((R_DESPUES - R_ANTES)) -lt 2 ]; then
  echo "FAIL: la app ha hecho 2 llamadas pero Redis solo ha subido $((R_DESPUES - R_ANTES)) (${R_ANTES} -> ${R_DESPUES})"
  exit 1
fi
echo "PASS: la app y Redis coinciden (Redis ${R_ANTES} -> ${R_DESPUES})"
```

Pruébalo con el código sano (debe pasar). Después comprueba que **detecta una aplicación que escribe en otro sitio**: en una copia local, o en la Fase 3 de la sesión 8, cambiando la clave que usa `/counter` por otra. La aplicación seguirá diciendo que el contador crece, pero Redis (la clave `visitas`) no se moverá, y la prueba fallará.

Responde por escrito: ¿qué fallo detecta esta comprobación que no detecta `V2 > V1`? ¿Qué fallo seguiría sin detectar? (Pista: alguien que cambie el valor de `visitas` en Redis por detrás.)

## Bloque 4. Reiniciar la aplicación: el estado vive fuera

```bash
curl -s $APP_URL/counter; echo
kubectl delete pod -l app=modulo5168-app
kubectl rollout status deployment/modulo5168-app
curl -s $APP_URL/counter; echo
```

El contador **continúa**, no vuelve a cero: el valor está en Redis, no en el Pod de la aplicación. Explica por qué eso es lo que permite que la sesión 4 pueda destruir y crear Pods sin miedo.

## Bloque 5. Reiniciar Redis: el estado se pierde

```bash
curl -s $APP_URL/counter; echo
kubectl delete pod -l app=redis
kubectl rollout status deployment/redis
sleep 5
curl -s -w ' [%{http_code}]\n' $APP_URL/counter
curl -s -w ' [%{http_code}]\n' $APP_URL/counter
```

Observa tres cosas: la aplicación **se recupera sola** (reconecta sin ayuda); durante unos instantes `/counter` puede dar 503; y el contador vuelve a empezar desde 1 porque Redis no tiene volumen.

**Pregunta:** si esta aplicación guardara pedidos reales en Redis, ¿qué cambiarías en los manifiestos de Redis? (Pista: un PersistentVolumeClaim y la opción de persistencia de Redis. No hace falta implementarlo.)

## Bloque 6. Conservar la evidencia en el pipeline

Edita la etapa *Probar integración* de `lab/Jenkinsfile`:

```groovy
stage('Probar integración') {
    steps {
        script {
            conRollback {
                sh '''
                  mkdir -p test-results
                  bash -o pipefail -c "bash lab/scripts/test-integracion.sh | tee test-results/integracion-${BUILD_NUMBER}.txt"
                '''
            }
        }
        archiveArtifacts artifacts: 'test-results/*.txt', allowEmptyArchive: true
    }
}
```

Respeta las otras líneas de la etapa (condición `when`, etc.) si las hubiera. Sube el cambio:

```bash
git add lab/scripts/test-integracion.sh lab/Jenkinsfile
git commit -m "ut03: prueba de integración v2 y archivo del informe"
git push
```

Cuando termine el build, abre su página en Jenkins y localiza el informe en los artefactos del build.

Después comprueba por qué importa `pipefail`: en una terminal de la VM ejecuta

```bash
bash -c "false | tee /tmp/t.txt"; echo "sin pipefail: rc=$?"
bash -o pipefail -c "false | tee /tmp/t.txt"; echo "con pipefail: rc=$?"
```

## Bloque 7. Un fallo de integración que solo esta prueba detecta

Aquí vas a introducir un error que **no rompe** ni `/health`, ni `/ready`, ni la validación de versión, y ver cómo la prueba de integración lo atrapa. En `lab/app/server.js`, en el endpoint `/counter`, cambia la operación de Redis de incrementar a **leer**:

```js
const visitas = await client.get("visitas");
```

en lugar de `await client.incr("visitas");`. La respuesta sigue siendo un JSON con `visitas` (ahora con el valor entre comillas, o `null`), y todo lo demás sigue funcionando.

Sube el cambio y observa el build:

| Etapa | ¿Pasó? |
|---|---|
| Verificar despliegue | |
| Validar instalación | |
| Probar integración | |

La aplicación está desplegada, está lista, responde con la versión correcta… y **no cuenta nada**. Solo la prueba de integración lo detecta, porque es la única que usa el contrato. Observa también qué hace el pipeline después, y revierte el cambio (`git revert HEAD --no-edit && git push`).

## Bloque 8. Entregable

1. Resultado del Bloque 1 (cuántas veces falló la prueba original sin error real).
2. `test-integracion.sh` v2 y la tabla del Bloque 2.
3. Explicaciones de los Bloques 3, 4 y 5.
4. Capturas del informe archivado (Bloque 6) y de la prueba que detecta el fallo (Bloque 7).
5. Respuesta a: *«¿Por qué `humo` y `integración` no son lo mismo? Pon un ejemplo del laboratorio de un fallo que pase el primero y no el segundo.»*

---

# Parte 3. Cierre

## Preguntas para la puesta en común

1. ¿Qué diferencia hay entre validar la instalación y probar la integración?
2. ¿Por qué `-gt` es mejor que `-eq` en la prueba del contador?
3. ¿Qué significa que una aplicación sea *stateless* y qué ventaja te da?
4. ¿Qué hace `pipefail` y por qué importa con `tee`?
5. ¿Por qué no se ejecutan las pruebas que rompen cosas en cada despliegue a producción?

**Respuestas modelo:**

1. La validación comprueba lo esencial (responde, es la versión, está lista); la integración comprueba que colabora con sus dependencias cumpliendo el contrato.
2. Porque el contrato garantiza que crece, no que crezca en uno; con tráfico concurrente `-eq` produce falsos fallos.
3. Que su estado vive fuera de ella; puede destruirse y recrearse sin perder datos.
4. Hace que una tubería falle si cualquiera de sus partes falla; sin él, `tee` oculta el fallo del script.
5. Porque interrumpen el servicio; son para entornos de prueba o ventanas controladas.

## Errores frecuentes del alumnado

| Síntoma | Causa probable | Qué hacer |
|---|---|---|
| La prueba v2 falla con `[: : integer expression expected` | Alguna lectura salió vacía | Mira el mensaje: `V1` o `V2` vacío significa que `/counter` no devolvió JSON |
| `kubectl exec` pide contenedor | El Pod tiene varios contenedores | Añade `-c redis` o ignora el aviso |
| `tr -d '\r'` olvidado | `redis-cli` devuelve fin de línea de Windows en algunas versiones | Mantén el `tr` |
| El informe no aparece en Jenkins | El `archiveArtifacts` quedó fuera de la etapa o la ruta es otra | Comprueba que `test-results/` está bajo el espacio de trabajo |
| La prueba pasa en el Bloque 7 | Se cambió `INCR` en otra rama o la imagen no se reconstruyó | Comprueba `/version` y el contenido de `server.js` |
| El Bloque 5 falla: 503 persistente | Redis aún no está listo | Espera al `rollout status` y repite |
| El pipeline queda en verde con el script roto | `tee` sin `pipefail` | Usa `bash -o pipefail -c` como en el enunciado |

## Indicadores de logro para RA3.c (orientativos)

| Nivel | Criterio |
|---|---|
| **Básico** | Ejecuta la prueba de integración y explica qué comprueba |
| **Notable** | Demuestra que la prueba original es inestable y escribe una versión robusta; explica el comportamiento ante reinicios |
| **Sobresaliente** | Además comprueba por los dos lados, archiva evidencias con `pipefail` y demuestra un fallo que solo la prueba de integración detecta |

---

[← Sesión 6](sesion6.md) · [Índice de la UT03](./) · [Sesión 8 →](sesion8.md)
