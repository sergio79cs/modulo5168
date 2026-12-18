# UT03 · Despliegue de la nueva versión: dependencias, instalación e integración

Hasta ahora el pipeline sabía preparar el entorno: validaba los parámetros, obtenía la configuración de cada entorno y comprobaba que el despliegue terminaba bien. Pero una aplicación casi nunca vive sola. La nuestra necesita un Redis para guardar su contador, y cuando se publica una versión nueva hay que instalarla sin romper lo que ya funciona, asegurarse de que se conecta a todo lo que necesita y demostrarlo con pruebas que se ejecutan solas.

En esta unidad aprenderás a desplegar **la nueva versión** sobre un entorno que ya existe. Primero el pipeline instalará, antes que la aplicación, todo lo que esta necesita para funcionar. Después instalará la versión nueva con una estrategia que no deja el servicio sin respuesta, junto con los elementos que la conectan con el resto de sistemas, y ejecutará un script que valida la instalación. Por último ejecutará pruebas de integración que confirman, sin que nadie las lance a mano, que la aplicación sigue hablando con sus dependencias. Al terminar, tendrás un pipeline capaz de desplegar una versión en un entorno para que se pueda validar antes de ponerla en funcionamiento, que es justo lo que pide el resultado de aprendizaje.

## Resultado de aprendizaje

**RA3** · Despliega la nueva versión del software en el entorno definido por la persona responsable de versiones, utilizando el paquete creado por el pipeline, para que se pueda validar antes de la puesta en funcionamiento.

La unidad tiene 8 sesiones y cada bloque de sesiones trabaja uno de sus criterios de evaluación:

| Criterio | En resumen                                                                                                                                                       | Sesiones |
|----------|------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------|
| a        | Instalar como parte del paquete las aplicaciones adicionales previas al despliegue o, si son algo estático, asegurar que se puede acceder al repositorio del software para instalarlas | 1 a 3    |
| b        | Instalar la nueva versión y los artefactos necesarios para integrarla con otros sistemas, ejecutando un script de validación de la instalación                   | 4 a 6    |
| c        | Comprobar el software desplegado con scripts de prueba que garantizan que se integra de manera automática con el resto de aplicaciones de la solución            | 7        |
| a–c      | Práctica integradora: los tres criterios en un único pipeline                                                                                                    | 8        |

Los tres criterios forman una cadena que se lee de izquierda a derecha, y cada eslabón necesita al anterior:

`a · Dependencias previas (Redis) → b · Nueva versión + script de validación → c · Pruebas de integración`

## El laboratorio y la aplicación

Seguimos con **el mismo laboratorio, la misma máquina virtual y la misma aplicación** de las unidades anteriores. No hay que instalar nada: todo lo que se usa está ya en la VM y en el proyecto `modulo5168-lab` de tu Gitea (consulta la [guía del laboratorio](../laboratorio/), apartados 11bis y 14, si algo no arranca).

| Ruta del proyecto               | Qué contiene                                                                         | Sesiones  |
|---------------------------------|--------------------------------------------------------------------------------------|-----------|
| `lab/k8s/redis-deployment.yaml` | El Deployment de Redis, la aplicación adicional previa                               | 1, 2 y 3  |
| `lab/k8s/redis-service.yaml`    | El Service que da a Redis un nombre estable dentro del clúster                       | 1 y 5     |
| `lab/k8s/deployment.yaml`       | El Deployment de la aplicación: estrategia de actualización, sondas y conexión a Redis | 4 y 5     |
| `lab/k8s/render.sh`             | Sustituye en el Deployment la imagen y las réplicas de cada entorno                  | 4         |
| `lab/app/server.js`             | La aplicación, con los endpoints `/health`, `/version` y `/counter`                  | 4, 5 y 8  |
| `lab/scripts/validar-instalacion.sh` | El script que valida la instalación                                             | 6         |
| `lab/scripts/test-integracion.sh`    | La prueba de integración entre la aplicación y Redis                            | 7         |
| `lab/Jenkinsfile`               | El pipeline, con las etapas de la unidad: instalar Redis, desplegar, validar y probar | Todas     |

No hay herramientas nuevas. Lo que cambia es que se miran por dentro piezas que hasta ahora solo se usaban:

| Pieza                                  | Qué aprenderás sobre ella                                                              | Desde    |
|----------------------------------------|----------------------------------------------------------------------------------------|----------|
| Deployment y Service de Kubernetes     | Cómo se instala una dependencia y cómo la encuentra la aplicación por su nombre        | Sesión 1 |
| Sondas de salud (*probes*)             | Qué significa que algo esté «listo» y cómo lo usa el pipeline para esperar             | Sesión 2 |
| Repositorios de software e imágenes    | De dónde sale cada pieza y qué pasa si ese sitio no responde                           | Sesión 3 |
| Estrategia de actualización            | Cómo se sustituye una versión por otra sin dejar el servicio parado                    | Sesión 4 |
| Variables, Services y Secrets          | Los elementos que conectan la nueva versión con el resto de sistemas                   | Sesión 5 |
| Scripts de validación y de prueba      | Cómo se escribe un script en el que el pipeline pueda confiar                             | 6 y 7    |

Trabajaremos con los **mismos dos entornos** de la UT02, `staging` y `production`, y con la misma regla: la rama `main` despliega en `production` y cualquier otra en `staging`. En esta unidad todo el trabajo se hace en una rama propia (`feature/ut03`), así que se despliega en `staging` y la rama `main` queda como estaba.

## Sesiones

### Sesión 1 · Aplicaciones previas al despliegue · RA3.a

Una imagen publicada en el registro no basta para que algo funcione: la aplicación necesita su entorno de ejecución. Aprenderás a distinguir los distintos tipos de dependencia (de construcción, de ejecución y de plataforma), a hacer el inventario de lo que necesita una aplicación y a decidir quién instala cada cosa. Verás por dentro cómo está instalado Redis en el laboratorio, cómo lo encuentra la aplicación por su nombre y qué ocurre cuando falta.

📄 [Ir a la sesión 1](sesion1.md)

### Sesión 2 · Instalar las dependencias desde el pipeline · RA3.a

La dependencia tiene que estar instalada **y lista** antes de desplegar la aplicación. Estudiarás qué significa «lista» en Kubernetes, por qué `kubectl apply` es idempotente y cómo espera el pipeline a que Redis responda. Provocarás dos fallos de instalación distintos, uno sobre un entorno vacío y otro sobre uno que ya funcionaba, para ver qué deja cada uno y cómo se diagnostican.

📄 [Ir a la sesión 2](sesion2.md)

### Sesión 3 · Dependencias estáticas y repositorios del software · RA3.a

No todo lo que se instala es un servicio que arranca. Las librerías, los binarios y las imágenes base se descargan de un repositorio, y el despliegue depende de que ese repositorio esté disponible. Verás por qué se fijan las versiones, qué es un espejo (*mirror*) de imágenes y cómo se comprueba, antes de desplegar, que todo lo necesario se puede obtener. Montarás el espejo de Redis en el registro del laboratorio.

📄 [Ir a la sesión 3](sesion3.md)

### Sesión 4 · Instalar la nueva versión: estrategias de despliegue · RA3.b

Instalar una versión nueva sobre una que está funcionando exige elegir cómo se hace el cambio. Compararás la estrategia `Recreate` con `RollingUpdate`, medirás con tus propios ojos cuándo deja el servicio sin respuesta una y cuándo no, y entenderás qué papel tienen las réplicas, las sondas y el historial de versiones. Publicarás una versión nueva de la aplicación y la verás sustituir a la anterior.

📄 [Ir a la sesión 4](sesion4.md)

### Sesión 5 · Artefactos de integración · RA3.b

Una versión nueva solo sirve si sigue conectada con lo que la rodea: la dirección de Redis, el nombre del Service, las variables, los secretos y las sondas. Aprenderás cómo se descubren los servicios dentro de Kubernetes, dónde debe vivir cada dato de conexión y cómo hacer que la sonda de salud refleje de verdad si la aplicación puede trabajar. Romperás la conexión a propósito para ver en qué etapa se detecta.

📄 [Ir a la sesión 5](sesion5.md)

### Sesión 6 · Script de validación de la instalación · RA3.b

El pipeline necesita una respuesta sin ambigüedad a «¿se ha instalado bien?». Leerás línea a línea el script de validación del laboratorio, descubrirás tres defectos que lo hacen poco fiable (modifica datos, no comprueba la versión y se detiene en el primer fallo) y escribirás una versión mejor. Después la integrarás en el pipeline y comprobarás que, si falla, el entorno vuelve a la versión anterior.

📄 [Ir a la sesión 6](sesion6.md)

### Sesión 7 · Pruebas de integración automáticas · RA3.c

Una aplicación puede estar encendida, responder y aun así no estar integrada con nadie. Estudiarás qué se prueba en una prueba de integración, por qué una prueba puede fallar a veces sin que haya ningún error (*flakiness*) y cómo se comprueba una integración mirándola desde los dos lados. Reescribirás la prueba del laboratorio y verificarás qué ocurre con los datos cuando se reinicia la aplicación y cuando se reinicia Redis.

📄 [Ir a la sesión 7](sesion7.md)

### Sesión 8 · Práctica integradora y cierre · RA3.a–c

No hay contenido nuevo: se trata de recorrer el flujo completo sobre tu propio pipeline. Instalarás las dependencias en un entorno vacío (a), desplegarás una versión nueva y la validarás (b), y harás que una prueba de integración detecte un error que el resto de comprobaciones no ven (c). Se revisa en el momento contra la rúbrica de esta página.

📄 [Ir a la sesión 8](sesion8.md)

## Cómo se evalúa

Cada sesión práctica termina con un **entregable** (capturas del Console Output, del clúster o de los scripts) asociado a su criterio del RA3. Se valora que funcione, pero también que sepas explicar qué hace cada etapa, por qué está donde está y qué pasaría si fallara. La práctica integradora de la sesión 8 recoge los tres criterios y se evalúa con esta rúbrica:

| Criterio                                              | Insuficiente                                                  | Suficiente                                                              | Notable                                                                                                 |
|-------------------------------------------------------|---------------------------------------------------------------|-------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|
| **a) Dependencias previas o acceso al repositorio**   | La aplicación se despliega sin comprobar que su dependencia existe | La dependencia se instala antes que la aplicación, pero no se espera a que esté lista | La dependencia se instala y se espera a que esté lista, y el pipeline comprueba antes que el repositorio de software responde |
| **b) Nueva versión y validación de la instalación**   | Se instala a mano o sin validar                               | Se instala con el pipeline y se ejecuta un script de validación         | La validación comprueba la versión desplegada y la dependencia, es de solo lectura y, si falla, el entorno vuelve a la versión anterior |
| **c) Integración automática con el resto de aplicaciones** | Se comprueba a mano o solo que la aplicación responde    | Un script de prueba comprueba la integración dentro del pipeline        | La prueba es fiable (no falla por azar), mira la integración desde los dos lados y detecta un error real |

## Antes de empezar

- La UT02 terminada. El pipeline `modulo5168-multibranch` está en verde en `main`, y existen los dos Deployments: `kubectl get deployment modulo5168-app redis`.
- El laboratorio funcionando: Docker, Gitea y Jenkins arrancados, y el repositorio `modulo5168-lab` en `~/modulo5168-lab` con la rama `main` al día.
- Minikube arrancado (`minikube status`). Si está parado, `minikube start`.
- El registry del laboratorio respondiendo en `localhost:5000`: `curl -s http://localhost:5000/v2/_catalog` debe devolver `modulo5168-app`.
- La imagen `redis:7-alpine` disponible en el nodo de Minikube (si no, `minikube image load redis:7-alpine`, como se explica en el apartado 11bis de la guía del laboratorio).
- Una rama propia para toda la unidad. En la sesión 1 se crea con estos comandos, que sirven de referencia:

        cd ~/modulo5168-lab
        git switch main && git pull
        git switch -c feature/ut03
        git push -u origin feature/ut03

- Dos terminales abiertos en la VM (por SSH o desde la consola de VirtualBox): uno para lanzar comandos y otro para observar el clúster mientras Jenkins trabaja.
