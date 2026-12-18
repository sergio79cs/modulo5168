[← Sesión 7](sesion7.md) · [Índice de la UT03](./) · [UT04 →](../ut04/)

# Módulo 5168 Definición de flujos de procesos de despliegue continuo · Sesión 8 — Práctica integradora y cierre de la UT03

**Criterios RA3.a, RA3.b y RA3.c: del clúster vacío a una versión validada, probada e integrada**

| Dato | Detalle |
|---|---|
| **Criterios** | RA3.a (aplicaciones previas), RA3.b (instalación y validación), RA3.c (integración) |
| **Herramienta** | Todo el laboratorio: Gitea, Jenkins, Kubernetes, Redis |
| **Entregable** | Documento de evidencias de las tres fases, con capturas, comandos y explicaciones |

---

# Parte 1. Planteamiento

Esta sesión no trae teoría nueva. Recoge lo trabajado en la unidad y lo pone a prueba en tres situaciones reales, de menor a mayor dificultad. Se trabaja **individualmente**, en la rama `feature/ut03`. La rama `main` **no se toca** en toda la unidad.

## Qué se evalúa

| Fase | Criterio | Qué demuestras |
|---|---|---|
| Fase 1 | RA3.a | Que sabes dejar listas las aplicaciones previas desde cero y que reaccionas bien si una falla |
| Fase 2 | RA3.b | Que instalas una versión nueva, la validas y el pipeline revierte cuando algo no cuadra |
| Fase 3 | RA3.c | Que localizas un fallo de integración que solo detecta la prueba de integración |

## Cómo se trabaja

- **Cada acción importante, en un commit propio**, con un mensaje que diga qué se pretendía.
- **Cada fallo provocado se deshace con `git revert`**, nunca reescribiendo el historial.
- **Antes de cada experimento**, anota cómo está el sistema (`kubectl get pods`, `/version`). Después, compáralo.
- **No hay una única solución**: lo que se valora es que expliques qué ha pasado y por qué, no que copies órdenes.

## Preparación

```bash
cd ~/modulo5168-lab
git switch feature/ut03 && git pull
export APP_URL=http://192.168.49.2:30080
kubectl get deployment,svc,pods
curl -s $APP_URL/version; echo
git log --oneline | head -20
```

Debes partir de un build verde y con los cambios de las sesiones anteriores (`/ready`, validación v2, prueba v2) ya subidos. Si algo falta, termínalo antes de empezar.

---

# Parte 2. Fases

## Fase 1. Instalar desde cero y sobrevivir a un fallo de dependencia (RA3.a)

**Situación.** Te dan un clúster sin Redis y sin aplicación. Tu pipeline debe dejar todo listo.

### 1.1 Instalar desde cero

Deja el clúster vacío:

```bash
kubectl delete deployment modulo5168-app redis --ignore-not-found
kubectl delete svc modulo5168-app redis --ignore-not-found
kubectl delete configmap modulo5168-config --ignore-not-found
kubectl get all
```

Lanza un build (`git commit --allow-empty -m "fase 1: instalación desde cero"` y push). Responde con evidencias:

1. ¿En qué orden se han creado las piezas y qué etapa instaló cada una?
2. ¿Por qué Redis debe estar listo **antes** de desplegar la aplicación?
3. ¿Qué garantiza que el pipeline no avance hasta que Redis esté listo?

### 1.2 Fallo en una dependencia con el sistema vacío

Repite el vaciado, pero estropea antes la imagen de Redis (`redis:7-alpine-noexiste` en `lab/k8s/redis-deployment.yaml`), con un commit propio. Lanza el build.

Explica con el *Console Output*:

- ¿En qué etapa falla y con qué mensaje?
- ¿Qué información de diagnóstico imprime el pipeline (sesión 2)?
- ¿Qué ha ocurrido con la aplicación? ¿Se llegó a desplegar? ¿Por qué es lo correcto?

Deshaz el fallo con `git revert` y comprueba que vuelve a funcionar.

### 1.3 Entregable de la fase

| Evidencia | Descripción |
|---|---|
| Captura | `kubectl get all` antes y después de 1.1 |
| Texto | Respuestas a las tres preguntas de 1.1 |
| Captura y texto | Etapa que falla y diagnóstico de 1.2 |
| Reflexión | ¿Qué cambiarías para que la instalación de la dependencia fuera más rápida o más informativa? |

## Fase 2. Versión nueva, validación y vuelta atrás (RA3.b)

**Situación.** Con el sistema sano, despliegas una versión nueva. Después, otra que no debería llegar a producción.

### 2.1 Versión correcta, observada

Cambia el mensaje de `/` en `lab/app/server.js` (manteniendo «Hola»). Con una terminal que muestre los Pods en vivo y otra con el bucle de `curl` a `/health` de la sesión 4, sube el cambio.

Evidencias:

- Capturas de las dos terminales durante el cambio, sin cortes.
- El historial `kubectl rollout history` con la causa de cada revisión.
- El *Console Output* con los tres mensajes `1/3`, `2/3` y `3/3` de la validación.

### 2.2 Versión que no debe quedarse

Provoca **dos** fallos distintos, uno por uno, cada uno con su commit y su `revert`:

| Fallo | Cómo provocarlo | Qué debe detectarlo |
|---|---|---|
| A. Configuración de conexión errónea | `REDIS_URL` con un nombre mal escrito | La sonda `/ready` (*Verificar despliegue*) |
| B. La versión desplegada no es la esperada | `EXPECTED_VERSION='999'` en el `Jenkinsfile` | El script de validación |

Para cada fallo rellena:

| Pregunta | Fallo A | Fallo B |
|---|---|---|
| ¿Qué etapa falló? | | |
| ¿Quién lo detectó: plataforma o script? | | |
| ¿Hubo usuarios afectados (503)? | | |
| ¿Qué hizo el pipeline después? | | |
| ¿Qué versión sirve la aplicación al terminar? | | |

### 2.3 Entregable de la fase

Evidencias de 2.1, la tabla de 2.2 y una respuesta razonada a: *«¿Por qué conviene tener a la vez una sonda de readiness y un script de validación, en lugar de solo uno?»*

## Fase 3. Un fallo de integración que nadie más ve (RA3.c)

**Situación.** Un compañero ha hecho un cambio «inocente» en el endpoint del contador. El pipeline debe impedir que llegue a producción.

### 3.1 Dos errores, una sola prueba

Cada uno en su commit, con su `revert`:

| Error | Cambio en `lab/app/server.js` |
|---|---|
| E1 | `client.incr("visitas")` → `client.get("visitas")` (Bloque 7 de la sesión 7) |
| E2 | `client.incr("visitas")` → `client.incr("visitas_prueba")` (la aplicación escribe en otra clave) |

Para cada error responde:

- ¿Pasa *Verificar despliegue*? ¿Y *Validar instalación*?
- ¿Detecta algo la prueba de integración v2 de la sesión 7 (`V2 > V1`)? ¿Y la comprobación por los dos lados?
- ¿Cuál de los dos errores es **más difícil** de detectar y por qué?

> **Nota para el análisis.** E2 sí crece entre las dos lecturas de la aplicación, de modo que la comparación `V2 > V1` por sí sola **no lo detecta**. La que lo detecta es la comprobación por los dos lados de la sesión 7 (Bloque 3): la clave `visitas` de Redis no sube porque la aplicación escribe en otra. Si tu prueba no la incluye, este es el momento de añadirla.

### 3.2 Mejora la prueba

A la vista de lo anterior, ajusta `lab/scripts/test-integracion.sh` para que detecte **ambos** errores sin dar falsos positivos con tráfico de fondo. Documenta qué comprueba cada línea. Después pruébala con tráfico de fondo (el bucle de `curl` de la sesión 7, Bloque 1) para asegurar que sigue siendo estable.

### 3.3 Entregable de la fase

| Evidencia | Descripción |
|---|---|
| Tabla | Resultado de cada etapa con E1 y con E2 |
| Código | `test-integracion.sh` final comentado |
| Capturas | La prueba fallando con cada error, y pasando con el código sano y tráfico de fondo |
| Reflexión | ¿Qué tipo de error no detectaría ninguna de tus pruebas? (Pista: la aplicación y Redis «de acuerdo» pero con una lógica de negocio equivocada.) |

---

# Parte 3. Cierre

## Documento de evidencias

Un único documento (PDF o Markdown) con esta estructura:

1. **Portada**: nombre, rama, fecha, número del último build verde.
2. **Fase 1**: evidencias y respuestas (RA3.a).
3. **Fase 2**: evidencias y tabla (RA3.b).
4. **Fase 3**: evidencias, código final y reflexión (RA3.c).
5. **Estado final**: `kubectl get all`, `/version`, y el historial de commits (`git log --oneline`) que muestre cada experimento con su `revert`.
6. **Conclusiones**: qué parte de la unidad te ha resultado más difícil y qué mejorarías del laboratorio.

## Preguntas orales (preparación para la defensa)

1. ¿Qué diferencia hay entre una dependencia dinámica y una estática y cómo se instala cada una?
2. ¿Qué pasa si Redis no está listo cuando se despliega la aplicación?
3. ¿Qué hace `kubectl rollout status` que no haga `kubectl apply`?
4. ¿Por qué una actualización `RollingUpdate` con `maxUnavailable: 0` aún puede dejar a los usuarios sin servicio?
5. ¿Qué detecta cada barrera: la sonda, el script de validación y la prueba de integración?
6. ¿Por qué una prueba que a veces falla es peor que no tener prueba?
7. ¿Qué significa que la aplicación sea *stateless* y qué efectos tiene en un despliegue?
8. ¿Por qué `main` no se toca en esta unidad?

**Respuestas modelo:**

1. Las dinámicas son aplicaciones que se ejecutan (se aplican con manifiestos y se espera a que estén listas); las estáticas son ficheros o imágenes que se obtienen de un repositorio, y se fija su versión (etiqueta o resumen).
2. La aplicación degrada (`/counter` da 503) y se recupera sola cuando Redis llega; por eso el pipeline instala Redis antes y espera a que esté listo.
3. Espera a que el despliegue termine y falla si no lo consigue en el plazo; `apply` solo registra la intención.
4. Porque la actualización solo es tan buena como la sonda: si da por listo un Pod que no sirve, se retira el que funcionaba.
5. La sonda: que el Pod puede atender. El script de validación: que es la versión esperada y está lista. La prueba de integración: que la aplicación y su dependencia cumplen el contrato.
6. Porque el equipo deja de fiarse del rojo, se pierde tiempo con falsas alarmas y un fallo real pasa desapercibido.
7. Que su estado está fuera (en Redis); se puede destruir y recrear sin perder datos, lo que hace posibles las actualizaciones.
8. Porque es la rama que despliega en producción; experimentar con fallos allí tendría consecuencias reales.

## Indicadores de logro de la unidad

| Criterio | Básico | Notable | Sobresaliente |
|---|---|---|---|
| **RA3.a** | Instala la dependencia desde el pipeline | Espera su disponibilidad, controla el fallo y explica el orden | Gestiona dependencias estáticas con versión fija y comprobación previa |
| **RA3.b** | Despliega una versión nueva y ejecuta el script | Escribe una validación que comprueba la versión y revierte ante el fallo | Compara estrategias y sondas con evidencias y razona sus riesgos |
| **RA3.c** | Ejecuta la prueba de integración | La hace estable y comprueba por los dos lados | Detecta fallos que solo la integración ve y conserva el informe |

## Qué viene después: la UT04

La UT04 (RA4) toma lo que aquí está desplegado y validado y se pregunta: *¿cómo se comporta en el tiempo y qué hacemos cuando no es lo esperado?* Verás:

- La **validación no funcional** (rendimiento y carga) y cómo decide el pipeline con sus resultados.
- La **vuelta atrás** como mecanismo planificado, no como reacción.
- El **repositorio de versiones** y la promoción de `stable`.
- La **monitorización** de lo desplegado.

Todo ello sobre el mismo laboratorio, la misma máquina virtual y el mismo `Jenkinsfile`.

---

[← Sesión 7](sesion7.md) · [Índice de la UT03](./) · [UT04 →](../ut04/)
