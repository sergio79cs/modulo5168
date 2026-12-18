[← Sesión 5](sesion5.md) · [Índice de la UT03](./) · [Sesión 7 →](sesion7.md)

# Módulo 5168 Definición de flujos de procesos de despliegue continuo · Sesión 6 — El script de validación de la instalación

**Criterio RA3.b: comprobar, justo después de instalar, que lo instalado es lo que debía ser y funciona**

| Dato | Detalle |
|---|---|
| **Criterio** | RA3.b: se ha ejecutado un script de validación de la instalación |
| **Herramienta** | Bash, `curl`, códigos de salida, etapa *Validar instalación* de Jenkins |
| **Entregable** | `lab/scripts/validar-instalacion.sh` mejorado (v2), evidencias de que detecta una versión equivocada y la caída de Redis, y su integración en el pipeline |

---

# Parte 1. Teoría

## 1. Para qué sirve un script de validación

En la sesión 4 vimos que Kubernetes da por buena una actualización cuando los Pods pasan sus sondas. En la sesión 5, que esa señal es parcial. Un **script de validación de la instalación** es la comprobación que escribe **el equipo** (no la plataforma) para contestar a la pregunta que de verdad importa:

> *¿Lo que hay ahora desplegado es la versión que quería desplegar, y funciona?*

Se ejecuta **inmediatamente después de instalar** y **antes de dar la versión por buena**. Es una barrera de seguridad entre «he aplicado los manifiestos» y «he terminado». No sustituye a las pruebas completas (las veremos en la sesión 7 y en la UT04); es rápida, pequeña y se pregunta por lo esencial. En la jerga se le llama **prueba de humo** (*smoke test*): se enciende el aparato y se mira si sale humo.

### 1.1 Qué debe comprobar una validación de instalación

| Pregunta | Por qué importa | Cómo se comprueba |
|---|---|---|
| ¿Responde la aplicación? | Si no, nada más tiene sentido | `GET /health` |
| ¿Es la **versión** esperada? | Un despliegue «correcto» de la versión equivocada es un fallo | `GET /version` frente a `EXPECTED_VERSION` |
| ¿Puede atender lo que necesita sus dependencias? | Detecta artefactos de integración rotos | `GET /ready` |
| ¿Responden **todas** las réplicas con lo esperado? | Durante una actualización puede haber una mezcla | Varias peticiones seguidas |

Una validación **no debe** modificar el estado de lo que valida. Si la comprobación escribe datos (por ejemplo, incrementa un contador de producción), cada validación deja huella, y una validación que se repite al reintentar un build acaba falseando las cifras reales. Es un principio: **validar es leer, no escribir.**

## 2. El contrato de un script en un pipeline

Jenkins no entiende el texto que imprime un script. Entiende **una sola cosa**: el código de salida.

| Código de salida | Lo que interpreta Jenkins |
|---|---|
| `0` | La etapa ha ido bien |
| Distinto de `0` | La etapa ha fallado: se interrumpe el pipeline (y aquí salta `conRollback`) |

El texto sirve para **personas** (el diagnóstico en el *Console Output*); el código sirve para **la máquina**. Un script que imprima «FALLO» pero termine con `exit 0` es un script que engaña al pipeline. Por eso las reglas de un buen script de validación son:

1. **Un código de salida honesto.** `0` solo si todo está bien. `1` en cuanto algo falla.
2. **Solo lectura.** No cambia nada de lo que comprueba.
3. **Reintentos y tiempos con tope.** Una aplicación recién arrancada puede tardar; reintentar unas veces es razonable, pero **siempre con un límite**, y cada petición con su **tiempo máximo**. Sin él, una conexión que no recibe respuesta puede dejar al script esperando más de dos minutos (en el laboratorio se ha medido justo después de una actualización, cuando aún se está retirando el Pod viejo).
4. **Mensajes que diagnostican.** «Falló» no ayuda; «se esperaba la versión 47 y responde 46» sí.
5. **Configurable por variables**, no por valores escritos en el código (la dirección, la versión esperada).
6. **Rápido.** Si tarda mucho, la gente deja de ejecutarlo.

### 2.1 Herramientas de Bash para un script robusto

| Recurso | Qué hace | Ejemplo |
|---|---|---|
| `curl -f` | Devuelve error si el servidor responde con 4xx o 5xx (sin `-f`, `curl` considera «éxito» un 503) | `curl -sf URL` |
| `curl --retry N` | Reintenta ante errores transitorios | `--retry 5 --retry-delay 2` |
| `--retry-connrefused` | Reintenta también si la conexión es rechazada (aplicación aún arrancando) | |
| `--retry-all-errors` | Reintenta también ante tiempos agotados y otros errores | `--retry 5 --retry-all-errors` |
| `--connect-timeout` y `--max-time` | Tiempo máximo para conectar y para toda la petición, en segundos | `--connect-timeout 3 --max-time 5` |
| `${VAR:-valor}` | Valor por defecto si la variable no existe | `${APP_URL:-http://...}` |
| `||` | Ejecuta lo siguiente solo si lo anterior falló | `curl ... || fallo "mensaje"` |
| `exit N` | Termina con el código N | `exit 1` |
| `set -e` | Termina al primer comando que falla | (ver abajo) |

`curl` sin `-f` es el error clásico: una página de error 503 es una respuesta correcta desde el punto de vista del protocolo, y `curl` terminaría con código 0. **Siempre `-f`** en comprobaciones.

## 3. Análisis del script original

El script que trae el laboratorio es este:

```bash
#!/bin/bash
APP_URL="${APP_URL:-http://192.168.49.2:30080}"

echo "Comprobando que la app responde en ${APP_URL}..."
curl -sf --retry 5 --retry-delay 2 --retry-connrefused "${APP_URL}/health" > /dev/null \
  || { echo "FALLO: la app no responde"; exit 1; }

echo "Comprobando conexión con Redis..."
RESPUESTA=$(curl -s --retry 3 --retry-delay 2 "${APP_URL}/counter")
echo "$RESPUESTA" | grep -q visitas \
  || { echo "FALLO: no se puede conectar a Redis"; exit 1; }

echo "Instalación validada correctamente."
```

Hace lo básico bien: tiene variable de entorno, reintentos acotados, `-f`, mensajes y códigos de salida honestos. Pero tiene **tres defectos** que se encuentran leyéndolo con la pregunta del apartado 1.1:

| # | Defecto | Consecuencia | Pregunta 1.1 que no contesta |
|---|---|---|---|
| 1 | Comprueba Redis llamando a `/counter` | **Escribe**: cada validación incrementa el contador de visitas | «validar es leer» |
| 2 | **No comprueba la versión** | Si por cualquier razón sigue desplegada la versión anterior, el script da «validado» | ¿Es la versión esperada? |
| 3 | Termina en el **primer** fallo | Con varios problemas, solo se ve el primero y hacen falta varios ciclos para encontrarlos todos | Diagnóstico completo |

El defecto 2 es el más grave. Hay un caso muy realista en el que el script da un falso positivo: una actualización se queda a medias, Kubernetes **revierte** a la versión anterior (o una vuelta atrás manual la deja ahí), y el script, que solo mira si la aplicación responde, dice «instalación validada» sobre un código que **no es el que se quería desplegar**. Lo reproducirás en la práctica.

## 4. Diseño de la versión 2

Corregimos los tres defectos:

1. **Redis se comprueba con `/ready`**, que solo lee el estado de la conexión (sesión 5).
2. **Se compara la versión** que dice `/version` con la que se espera (`EXPECTED_VERSION`). En el pipeline, esa versión es `BUILD_NUMBER`.
3. **Se acumulan los fallos** en vez de salir al primero: se cuentan y se sale con `1` al final si hay alguno.

```bash
#!/bin/bash
# Validación de la instalación (v2).
# Variables:
#   APP_URL           dirección de la app
#   EXPECTED_VERSION  versión que debe estar desplegada (si no se define, esa comprobación se omite)
# Código de salida: 0 si todo está bien, 1 si falla alguna comprobación.
APP_URL="${APP_URL:-http://192.168.49.2:30080}"
FALLOS=0

fallo() { echo "FALLO: $1"; FALLOS=$((FALLOS + 1)); }

echo "1/3 La app responde en ${APP_URL}..."
curl -sf --connect-timeout 3 --max-time 5 --retry 5 --retry-delay 2 --retry-all-errors "${APP_URL}/health" > /dev/null \
  || fallo "la app no responde en /health"

echo "2/3 La app está conectada a Redis..."
curl -sf --connect-timeout 3 --max-time 5 --retry 3 --retry-delay 2 --retry-all-errors "${APP_URL}/ready" > /dev/null \
  || fallo "la app no está lista: no ve a Redis (/ready)"

echo "3/3 Las peticiones sirven la versión esperada..."
if [ -n "${EXPECTED_VERSION:-}" ]; then
  for i in 1 2 3 4 5 6; do
    VERSION=$(curl -s --connect-timeout 3 --max-time 5 "${APP_URL}/version" | sed -n 's/.*"version":"\([^"]*\)".*/\1/p')
    if [ "$VERSION" != "$EXPECTED_VERSION" ]; then
      fallo "se esperaba la versión '${EXPECTED_VERSION}' y la app responde '${VERSION}'"
      break
    fi
  done
else
  echo "   EXPECTED_VERSION sin definir: se omite esta comprobación"
fi

if [ "$FALLOS" -gt 0 ]; then
  echo "Instalación NO validada: ${FALLOS} fallo(s)"
  exit 1
fi
echo "Instalación validada correctamente."
```

Fíjate en dos decisiones:

- **No hay `set -e`**. Con `set -e`, el script terminaría en el primer comando que falla, y no podríamos acumular fallos. Para un script de validación que quiere **informar de todo**, se prefiere gestionar los errores a mano con una función (`fallo`). En un script que instala cosas se prefiere lo contrario.
- **Seis peticiones a `/version`**, no una. El Service reparte las peticiones entre las réplicas; con una sola petición podrías dar por bueno un conjunto en el que otra réplica sirve aún la versión vieja. Seis peticiones dan una confianza razonable (no una garantía: la elección de réplica es aleatoria).

### 4.1 El truco de `sed` para leer el JSON

`/version` devuelve `{"version":"47"}`. Para extraer el valor sin instalar herramientas se usa `sed`:

```bash
sed -n 's/.*"version":"\([^"]*\)".*/\1/p'
```

Se lee: en cada línea, busca cualquier cosa, luego `"version":"`, captura lo que no sea una comilla, y el resto; sustituye todo por la captura y muestra solo las líneas que casaron (`-n` y `p`). Es frágil (depende del formato exacto) y para un laboratorio sirve. En un proyecto real se usa `jq`, que entiende JSON de verdad: `curl -s URL | jq -r .version`.

## 5. Dónde se invoca y qué le pasa el pipeline

En el `Jenkinsfile`, la etapa es:

```groovy
stage('Validar instalación') {
    steps {
        script {
            conRollback {
                sh 'bash lab/scripts/validar-instalacion.sh'
            }
        }
    }
}
```

`conRollback` ejecuta el bloque y, si falla, revierte el despliegue (o limpia, si era la primera instalación) y vuelve a fallar para que el build quede en rojo. El script de la v2 necesita saber qué versión debe haber; el pipeline se la pasa por variable de entorno:

```groovy
sh "EXPECTED_VERSION='${env.IMAGE_TAG}' bash lab/scripts/validar-instalacion.sh"
```

Con eso, la validación comprueba **exactamente el build que acaba de instalarse**. Si algo deja la versión anterior en marcha, el script falla y se activa la vuelta atrás.

> **Un detalle:** el script se ejecuta dentro del contenedor de Jenkins, que alcanza la aplicación por la IP de Minikube (`192.168.49.2:30080`). Es la dirección que lleva por defecto. Es el mismo punto de vista que ya vimos en la sesión 3: lo que es `localhost` o una IP depende de **quién** ejecuta la comprobación.

## 6. Qué evalúa el criterio RA3.b en esta sesión

- **Analiza** un script de validación y encuentra sus defectos.
- **Escribe** un script con código de salida honesto, solo lectura, reintentos acotados y diagnóstico.
- **Demuestra** que detecta los fallos que debe (versión equivocada, Redis caído) y que da por buena una instalación correcta.
- **Lo integra** en el pipeline y hace que un fallo active la vuelta atrás.

## 7. Ideas clave para la pizarra

1. Validar la instalación = contestar «¿es la versión que quería y funciona?» justo después de instalar.
2. Jenkins solo entiende el código de salida: `0` bien, distinto de `0` mal.
3. Validar es leer, no escribir: una validación no cambia el estado.
4. `curl -f` siempre; sin él, un 503 parece un éxito.
5. Reintentos, sí; infinitos o sin tiempo máximo por petición, nunca.
6. Comprobar la versión evita el falso positivo de «la aplicación responde, pero es la anterior».
7. Acumular los fallos da un diagnóstico completo en una sola ejecución.

---

# Parte 2. Práctica

Trabajo individual en la VM, en `feature/ut03`. Parte de un despliegue sano de `feature/ut03` (con `/ready` de la sesión 5).

## Bloque 0. Estado de partida

```bash
cd ~/modulo5168-lab
git switch feature/ut03 && git pull
export APP_URL=http://192.168.49.2:30080
curl -s $APP_URL/version; echo
curl -s $APP_URL/ready; echo
```

Comprueba que `/ready` existe (si da 404, repasa la sesión 5, Bloque 4).

## Bloque 1. Ejecutar el script original y medir su efecto

```bash
cat lab/scripts/validar-instalacion.sh
echo "contador antes:"; curl -s $APP_URL/counter; echo
bash lab/scripts/validar-instalacion.sh; echo "código de salida: $?"
bash lab/scripts/validar-instalacion.sh; echo "código de salida: $?"
echo "contador después:"; curl -s $APP_URL/counter; echo
```

Anota cuánto ha subido el contador. Cada ejecución del script de validación ha modificado el estado de Redis.

## Bloque 2. Probar el script cuando falla Redis

```bash
kubectl scale deployment redis --replicas=0
sleep 8
bash lab/scripts/validar-instalacion.sh; echo "código de salida: $?"
kubectl scale deployment redis --replicas=1
kubectl rollout status deployment/redis
```

Con la sonda de la sesión 5, la aplicación puede estar fuera del Service durante este experimento y el script fallar ya en `/health`: anota en cuál de sus comprobaciones falla, y compara con lo que ocurriría con `/health` como readiness. Espera a que la aplicación vuelva a estar `1/1` antes de seguir.

## Bloque 3. El falso positivo: la versión que nadie comprueba

Aquí vas a reproducir el defecto 2. Con un despliegue sano, haz que la aplicación vuelva a la revisión anterior **sin pasar por el pipeline**:

```bash
kubectl rollout history deployment/modulo5168-app
kubectl rollout undo deployment/modulo5168-app
kubectl rollout status deployment/modulo5168-app
curl -s $APP_URL/version; echo
bash lab/scripts/validar-instalacion.sh; echo "código de salida: $?"
```

El script **da «validado»** sobre una versión anterior a la que acabas de instalar. Esto es un falso positivo: el script verifica que la aplicación responde, pero no que sea la que se pretendía desplegar.

Deja el clúster como estaba lanzando un build nuevo (`git commit --allow-empty -m "ut03: restaurar" && git push`) y esperando al verde.

## Bloque 4. Escribir la versión 2

Edita `lab/scripts/validar-instalacion.sh` y construye el script paso a paso. No copies el bloque del apartado 4 de golpe; escríbelo por partes y pruébalo en cada una.

**Paso 1.** Esqueleto con la función `fallo`:

```bash
#!/bin/bash
APP_URL="${APP_URL:-http://192.168.49.2:30080}"
FALLOS=0
fallo() { echo "FALLO: $1"; FALLOS=$((FALLOS + 1)); }

if [ "$FALLOS" -gt 0 ]; then
  echo "Instalación NO validada: ${FALLOS} fallo(s)"
  exit 1
fi
echo "Instalación validada correctamente."
```

Pruébalo: debe validar siempre (aún no comprueba nada).

**Paso 2.** Añade la comprobación de `/health`, encima del `if` final:

```bash
echo "1/3 La app responde en ${APP_URL}..."
curl -sf --connect-timeout 3 --max-time 5 --retry 5 --retry-delay 2 --retry-all-errors "${APP_URL}/health" > /dev/null \
  || fallo "la app no responde en /health"
```

Pruébalo con `APP_URL=http://192.168.49.2:9999 bash lab/scripts/validar-instalacion.sh` (un puerto inexistente): debe fallar con código 1.

**Paso 3.** Añade la comprobación de `/ready` (la que sustituye a la llamada a `/counter`).

**Paso 4.** Añade la comprobación de versión con el bucle y `sed` del apartado 4.

**Paso 5.** Pruébalo con los cuatro escenarios:

```bash
export APP_URL=http://192.168.49.2:30080
VER=$(curl -s $APP_URL/version | sed -n 's/.*"version":"\([^"]*\)".*/\1/p')

EXPECTED_VERSION=$VER bash lab/scripts/validar-instalacion.sh; echo "rc=$?"     # debe pasar
EXPECTED_VERSION=999 bash lab/scripts/validar-instalacion.sh; echo "rc=$?"       # debe fallar (versión)
bash lab/scripts/validar-instalacion.sh; echo "rc=$?"                            # debe pasar y avisar de que omite la versión
APP_URL=http://192.168.49.2:9999 EXPECTED_VERSION=$VER bash lab/scripts/validar-instalacion.sh; echo "rc=$?"   # debe acumular fallos
```

Comprueba además que ya **no modifica el contador**: lee `/counter` antes y después de ejecutar el script varias veces.

| Escenario | Código de salida esperado | Código obtenido | Mensajes |
|---|---|---|---|
| Versión correcta | 0 | | |
| Versión equivocada (`999`) | 1 | | |
| Sin `EXPECTED_VERSION` | 0 | | |
| Puerto equivocado | 1 | | |

## Bloque 5. Integrarlo en el pipeline

Edita la etapa *Validar instalación* de `lab/Jenkinsfile` para pasar la versión esperada:

```groovy
sh "EXPECTED_VERSION='${env.IMAGE_TAG}' bash lab/scripts/validar-instalacion.sh"
```

Sube los dos cambios en el mismo commit y comprueba el build:

```bash
git add lab/scripts/validar-instalacion.sh lab/Jenkinsfile
git commit -m "ut03: validación de la instalación v2 (versión y readiness)"
git push
```

En el *Console Output* localiza los mensajes `1/3`, `2/3` y `3/3` y la línea final `Instalación validada correctamente.`

## Bloque 6. Provocar el fallo y ver la vuelta atrás

Cambia temporalmente la versión esperada para simular un despliegue en el que no coincide lo instalado con lo que se esperaba. En el `Jenkinsfile`, cambia **solo** esa línea:

```groovy
sh "EXPECTED_VERSION='999' bash lab/scripts/validar-instalacion.sh"
```

Sube el cambio, observa el build y rellena:

| Pregunta | Respuesta |
|---|---|
| ¿Qué etapa se puso en rojo? | |
| ¿Qué mensaje imprimió el script? | |
| ¿Qué hizo el pipeline después? | |
| ¿Qué versión sirve la aplicación al terminar? (`curl $APP_URL/version`) | |

Restaura la línea con `git revert HEAD --no-edit && git push` y espera al build verde.

## Bloque 7. Entregable

1. Registro del Bloque 1 (cuánto subió el contador) y explicación del defecto.
2. Registro del Bloque 3 que demuestra el falso positivo.
3. `lab/scripts/validar-instalacion.sh` v2 y la tabla del Bloque 4.
4. Capturas de los Bloques 5 y 6.
5. Respuesta a: *«¿Por qué el script no usa `set -e`? ¿En qué caso sí lo usarías?»*

---

# Parte 3. Cierre

## Preguntas para la puesta en común

1. ¿Qué entiende Jenkins de un script y qué no?
2. ¿Por qué una validación no debe escribir datos?
3. ¿Qué pasa con `curl` sin `-f` ante un error 503?
4. ¿Qué defecto tenía el script original que podía dar un falso positivo?
5. ¿Por qué se hacen varias peticiones a `/version`?

**Respuestas modelo:**

1. Solo el código de salida; el texto es para las personas.
2. Porque cada ejecución, incluidos los reintentos del build, cambiaría el estado real que se está validando.
3. Termina con código 0 porque la respuesta HTTP es correcta como protocolo; con `-f` termina con error.
4. No comprobaba la versión: validaba que la aplicación respondiera, no que fuera la que se pretendía desplegar.
5. Porque el Service reparte entre réplicas y una sola petición podría ser atendida por la que sí está bien.

## Errores frecuentes del alumnado

| Síntoma | Causa probable | Qué hacer |
|---|---|---|
| El script da `0` aunque ha impreso `FALLO` | Falta el `exit 1` final o el `if` | Revisa el bloque final del script |
| `command not found: sed` o similares | Se ejecuta con `sh` en lugar de `bash` | Invoca `bash lab/scripts/...` |
| La versión sale vacía | La aplicación no responde o el formato del JSON cambió | `curl -s $APP_URL/version` a mano |
| La validación falla solo a veces | Una réplica tarda en estar lista | Más reintentos en `/ready`, o comprobar el `rollout status` |
| `EXPECTED_VERSION` no llega al script | Comillas mal puestas en Groovy | Usa comillas dobles en el `sh` y simples alrededor del valor, como en el enunciado |
| El build se queda colgado | Reintento sin tope | Todos los `curl` con `--retry N` |
| En el Bloque 3 el script falla | La revisión anterior era la de la sesión 5 sin `/ready` | Repite tras un build nuevo |

## Indicadores de logro para RA3.b (orientativos)

| Nivel | Criterio |
|---|---|
| **Básico** | Ejecuta el script y explica qué comprueba y qué código devuelve |
| **Notable** | Encuentra los defectos del original y escribe la v2 que comprueba la versión y no modifica el estado |
| **Sobresaliente** | Reproduce el falso positivo, integra el script con la versión del build y demuestra la vuelta atrás ante un fallo, justificando sus decisiones de diseño |

---

[← Sesión 5](sesion5.md) · [Índice de la UT03](./) · [Sesión 7 →](sesion7.md)
