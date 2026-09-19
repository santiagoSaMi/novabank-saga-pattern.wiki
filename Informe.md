<html><head></head><body><h1>Implementación del Patrón Saga Bancario en NovaBank International</h1>
<p><strong>Integrantes:</strong> Josue David Sarmiento Guarnizo y Santiago Sabogal Millan</p>
<p><strong>Informe técnico académico</strong> · Orquestación, coreografía, compensaciones y observabilidad
Taller de Arquitectura de Software Distribuida y Sistemas Transaccionales
Análisis del proyecto <code>saga-bank-workshop</code> · Septiembre de 2026</p>
<blockquote>
<p><strong>Alcance del informe.</strong> Este documento describe lo que se comprueba al leer el código fuente y la configuración entregados. Los resultados de CP-01 a CP-05 se presentan como comportamiento previsto por los caminos implementados; no se adjuntan mediciones ni registros de una ejecución integral.</p>
</blockquote>
<h2>Contenido</h2>
<ul>
<li><a href="https://claude.ai/chat/5c5198ae-90a3-4b75-80b3-1872aef77cc4#resumen">Resumen</a></li>
<li><a href="https://claude.ai/chat/5c5198ae-90a3-4b75-80b3-1872aef77cc4#1-introducci%C3%B3n">1. Introducción</a></li>
<li><a href="https://claude.ai/chat/5c5198ae-90a3-4b75-80b3-1872aef77cc4#2-objetivos">2. Objetivos</a></li>
<li><a href="https://claude.ai/chat/5c5198ae-90a3-4b75-80b3-1872aef77cc4#3-arquitectura-y-tecnolog%C3%ADas-utilizadas">3. Arquitectura y tecnologías utilizadas</a></li>
<li><a href="https://claude.ai/chat/5c5198ae-90a3-4b75-80b3-1872aef77cc4#4-fundamento-del-patr%C3%B3n-saga">4. Fundamento del Patrón Saga</a></li>
<li><a href="https://claude.ai/chat/5c5198ae-90a3-4b75-80b3-1872aef77cc4#5-implementaci%C3%B3n-de-la-saga-orquestada">5. Implementación de la Saga orquestada</a></li>
<li><a href="https://claude.ai/chat/5c5198ae-90a3-4b75-80b3-1872aef77cc4#6-implementaci%C3%B3n-de-la-saga-coreografiada">6. Implementación de la Saga coreografiada</a></li>
<li><a href="https://claude.ai/chat/5c5198ae-90a3-4b75-80b3-1872aef77cc4#7-comparaci%C3%B3n-t%C3%A9cnica">7. Comparación técnica</a></li>
<li><a href="https://claude.ai/chat/5c5198ae-90a3-4b75-80b3-1872aef77cc4#8-microservicios-datos-e-idempotencia">8. Microservicios, datos e idempotencia</a></li>
<li><a href="https://claude.ai/chat/5c5198ae-90a3-4b75-80b3-1872aef77cc4#9-observabilidad-demoras-y-frontend">9. Observabilidad, demoras y frontend</a></li>
<li><a href="https://claude.ai/chat/5c5198ae-90a3-4b75-80b3-1872aef77cc4#10-casos-de-prueba-cp-01-a-cp-05">10. Casos de prueba CP-01 a CP-05</a></li>
<li><a href="https://claude.ai/chat/5c5198ae-90a3-4b75-80b3-1872aef77cc4#11-ejecuci%C3%B3n-y-despliegue-verificables">11. Ejecución y despliegue verificables</a></li>
<li><a href="https://claude.ai/chat/5c5198ae-90a3-4b75-80b3-1872aef77cc4#12-conclusiones">12. Conclusiones</a></li>
<li><a href="https://claude.ai/chat/5c5198ae-90a3-4b75-80b3-1872aef77cc4#referencias">Referencias</a></li>
</ul>
<hr>
<h2>Resumen</h2>
<p>El proyecto implementa una simulación de transferencias interbancarias mediante el Patrón Saga. Una interfaz React envía operaciones a un API Gateway; tres servicios de dominio gestionan cuenta, riesgo y liquidación simulada, cada uno con SQLite propio. El usuario puede elegir un flujo orquestado por llamadas HTTP o uno coreografiado por eventos RabbitMQ. Un servicio de auditoría guarda transiciones y las transmite por Socket.IO. La lectura del código permite comprobar rutas de éxito, rechazo y compensación, además de protecciones básicas de idempotencia. También revela límites relevantes: en coreografía las compensaciones se activan por difusión del mismo evento sin orden global garantizado, y el estado terminal no se publica como evento de auditoría de saga.</p>
<h2>1. Introducción</h2>
<p>El enunciado plantea reemplazar una transacción distribuida con bloqueo global por transacciones locales capaces de deshacer efectos ya confirmados. El problema es concreto: un débito puede completarse antes de que la evaluación de riesgo o la liquidación falle. Sin una reversa, el saldo de origen quedaría alterado aunque la transferencia no se confirme. El Patrón Saga organiza pasos locales y compensaciones para alcanzar un estado final coherente después de un período transitorio de consistencia eventual [1].</p>
<p>Este informe examina el artefacto entregado [2], contrasta las dos modalidades solicitadas y recorre los cinco casos obligatorios. El análisis se basa en el PDF del taller, el código JavaScript y JSX, la configuración Docker Compose y la documentación del repositorio. No se dispone de evidencia de despliegue o prueba funcional ejecutada en este entorno.</p>
<h2>2. Objetivos</h2>
<ul>
<li>Describir la arquitectura, los datos aislados y el recorrido de una transferencia en ambos modos.</li>
<li>Explicar las transacciones locales, las compensaciones y la consistencia eventual observable.</li>
<li>Examinar idempotencia, seguimiento de estados, demoras y simulación de fallos.</li>
<li>Relacionar CP-01 a CP-05 con el comportamiento verificable en el código y señalar sus límites.</li>
</ul>
<h2>3. Arquitectura y tecnologías utilizadas</h2>
<p>La solución se empaqueta en Docker Compose con una red interna y volúmenes independientes para los datos. El frontend se compila con Vite y se sirve mediante Nginx. Los servicios usan Node.js, Express y JavaScript; RabbitMQ transporta eventos de la coreografía; SQLite conserva saldos, compromisos e historial de auditoría. No aparece Prefect: el dashboard de trazabilidad exigido como alternativa se implementa con el servicio de auditoría y la línea de tiempo de la interfaz.</p>

Componente | Función y tecnología | Persistencia o interfaz
-- | -- | --
Frontend | React y Vite; formulario, simulador de caos y línea de tiempo | Nginx, puerto 3000
API Gateway | Express; valida entrada, crea sagaId y usa/genera idempotencyKey | HTTP, puerto 4000
Orquestador | Express y Axios; secuencia llamadas y compensaciones | HTTP, puerto 4001
Cuentas | Débito, crédito, reintegro y consulta de saldo | account.db, puerto 4002
Riesgo | Fraude simulado y límite de importe; anulación de aprobación | risk.db, puerto 4003
Clearing | Liquidación externa simulada y anulación lógica | clearing.db, puerto 4004
Auditoría | Registro de eventos y emisión por Socket.IO | audit.db, puerto 4005
RabbitMQ | Exchange topic saga.events para coreografía | AMQP 5672; panel 15672


<p>Para observar CP-02 en una cuenta nueva conviene usar un importe superior a 5.000.000; si se desea aislar el rechazo de fondos del control de riesgo, puede elegirse uno inferior o igual a 50.000.000. Los saldos deben compararse antes y después de que termine cada Saga, porque durante el procesamiento se espera un estado transitorio.</p>
<h2>11. Ejecución y despliegue verificables</h2>
<p>El repositorio incluye <code>Dockerfile</code> para frontend y servicios y <code>docker-compose.yml</code> con puertos, variables, dependencias y volúmenes. Según esos archivos, en la carpeta raíz del proyecto se ejecuta «<code>docker compose up --build</code>» y se abre <code>http://localhost:3000</code>. Los endpoints de salud declarados son <code>/api/health</code> en el gateway (4000) y <code>/health</code> en orquestador (4001), cuentas (4002), riesgo (4003), clearing (4004) y auditoría (4005). El panel RabbitMQ queda configurado en <code>http://localhost:15672</code>. Estas instrucciones se verificaron en la configuración y el código, pero no se ejecutó el despliegue en este análisis.</p>
<p>El README propone «<code>docker compose down -v</code>» para detener y limpiar. La opción <code>-v</code> elimina los volúmenes declarados y por tanto los datos persistidos; debe emplearse solo cuando se quiera reiniciar el laboratorio. Para una comprobación de CP-01 a CP-05, se puede seleccionar cada modo en la interfaz, enviar la operación, esperar las demoras y consultar la línea de tiempo y los saldos. La bitácora persistida admite consulta por <code>GET /events/:sagaId</code> en el servicio de auditoría.</p>
<h2>12. Conclusiones</h2>
<p>La implementación cumple la estructura central del taller: dos mecanismos de coordinación sobre la misma lógica de dominio, tres microservicios bancarios con datos aislados, compensaciones explícitas, idempotencia básica y una interfaz que permite forzar fallos y observar pasos. La ruta orquestada codifica claramente las compensaciones de CP-03 y CP-04 en reversa; el flujo coreografiado implementa compensaciones autónomas, aunque su difusión simultánea no asegura el orden inverso exigido por la rúbrica. La evidencia disponible permite explicar el comportamiento previsto de CP-01 a CP-05, pero no certificar resultados ejecutados.</p>
<p>Como trabajo técnico pendiente para una garantía más fuerte de consistencia, el proyecto necesitaría coordinar la reversa coreografiada, persistir un estado terminal de saga para ambos modos, hacer atómicos movimiento e idempotencia, y definir recuperación de mensajes y compensaciones ante errores de infraestructura. Estos puntos son límites observados del código, no funcionalidades atribuidas al entregable.</p>
<h2>Referencias</h2>
<p>[1] Taller Práctico: Implementación del Patrón Saga Bancario, Coreografía vs. Orquestación y Observabilidad. PDF entregado con la actividad, pp. 1–5.</p>
<p>[2] saga-bank-workshop. Código fuente entregado: <code>README.md</code>, <code>docker-compose.yml</code>, servicios, frontend y <code>docs/orquestacion-vs-coreografia.md</code>. Consulta estática realizada en septiembre de 2026.</p></body></html># Implementación del Patrón Saga Bancario en NovaBank International

**Informe técnico académico** · Orquestación, coreografía, compensaciones y observabilidad
Taller de Arquitectura de Software Distribuida y Sistemas Transaccionales
Análisis del proyecto `saga-bank-workshop` · Septiembre de 2026

> **Alcance del informe.** Este documento describe lo que se comprueba al leer el código fuente y la configuración entregados. Los resultados de CP-01 a CP-05 se presentan como comportamiento previsto por los caminos implementados; no se adjuntan mediciones ni registros de una ejecución integral.

## Contenido

- [[Resumen](https://claude.ai/chat/5c5198ae-90a3-4b75-80b3-1872aef77cc4#resumen)](#resumen)
- [[1. Introducción](https://claude.ai/chat/5c5198ae-90a3-4b75-80b3-1872aef77cc4#1-introducci%C3%B3n)](#1-introducción)
- [[2. Objetivos](https://claude.ai/chat/5c5198ae-90a3-4b75-80b3-1872aef77cc4#2-objetivos)](#2-objetivos)
- [[3. Arquitectura y tecnologías utilizadas](https://claude.ai/chat/5c5198ae-90a3-4b75-80b3-1872aef77cc4#3-arquitectura-y-tecnolog%C3%ADas-utilizadas)](#3-arquitectura-y-tecnologías-utilizadas)
- [[4. Fundamento del Patrón Saga](https://claude.ai/chat/5c5198ae-90a3-4b75-80b3-1872aef77cc4#4-fundamento-del-patr%C3%B3n-saga)](#4-fundamento-del-patrón-saga)
- [[5. Implementación de la Saga orquestada](https://claude.ai/chat/5c5198ae-90a3-4b75-80b3-1872aef77cc4#5-implementaci%C3%B3n-de-la-saga-orquestada)](#5-implementación-de-la-saga-orquestada)
- [[6. Implementación de la Saga coreografiada](https://claude.ai/chat/5c5198ae-90a3-4b75-80b3-1872aef77cc4#6-implementaci%C3%B3n-de-la-saga-coreografiada)](#6-implementación-de-la-saga-coreografiada)
- [[7. Comparación técnica](https://claude.ai/chat/5c5198ae-90a3-4b75-80b3-1872aef77cc4#7-comparaci%C3%B3n-t%C3%A9cnica)](#7-comparación-técnica)
- [[8. Microservicios, datos e idempotencia](https://claude.ai/chat/5c5198ae-90a3-4b75-80b3-1872aef77cc4#8-microservicios-datos-e-idempotencia)](#8-microservicios-datos-e-idempotencia)
- [[9. Observabilidad, demoras y frontend](https://claude.ai/chat/5c5198ae-90a3-4b75-80b3-1872aef77cc4#9-observabilidad-demoras-y-frontend)](#9-observabilidad-demoras-y-frontend)
- [[10. Casos de prueba CP-01 a CP-05](https://claude.ai/chat/5c5198ae-90a3-4b75-80b3-1872aef77cc4#10-casos-de-prueba-cp-01-a-cp-05)](#10-casos-de-prueba-cp-01-a-cp-05)
- [[11. Ejecución y despliegue verificables](https://claude.ai/chat/5c5198ae-90a3-4b75-80b3-1872aef77cc4#11-ejecuci%C3%B3n-y-despliegue-verificables)](#11-ejecución-y-despliegue-verificables)
- [[12. Conclusiones](https://claude.ai/chat/5c5198ae-90a3-4b75-80b3-1872aef77cc4#12-conclusiones)](#12-conclusiones)
- [[Referencias](https://claude.ai/chat/5c5198ae-90a3-4b75-80b3-1872aef77cc4#referencias)](#referencias)

---

## Resumen

El proyecto implementa una simulación de transferencias interbancarias mediante el Patrón Saga. Una interfaz React envía operaciones a un API Gateway; tres servicios de dominio gestionan cuenta, riesgo y liquidación simulada, cada uno con SQLite propio. El usuario puede elegir un flujo orquestado por llamadas HTTP o uno coreografiado por eventos RabbitMQ. Un servicio de auditoría guarda transiciones y las transmite por Socket.IO. La lectura del código permite comprobar rutas de éxito, rechazo y compensación, además de protecciones básicas de idempotencia. También revela límites relevantes: en coreografía las compensaciones se activan por difusión del mismo evento sin orden global garantizado, y el estado terminal no se publica como evento de auditoría de saga.

## 1. Introducción

El enunciado plantea reemplazar una transacción distribuida con bloqueo global por transacciones locales capaces de deshacer efectos ya confirmados. El problema es concreto: un débito puede completarse antes de que la evaluación de riesgo o la liquidación falle. Sin una reversa, el saldo de origen quedaría alterado aunque la transferencia no se confirme. El Patrón Saga organiza pasos locales y compensaciones para alcanzar un estado final coherente después de un período transitorio de consistencia eventual [1].

Este informe examina el artefacto entregado [2], contrasta las dos modalidades solicitadas y recorre los cinco casos obligatorios. El análisis se basa en el PDF del taller, el código JavaScript y JSX, la configuración Docker Compose y la documentación del repositorio. No se dispone de evidencia de despliegue o prueba funcional ejecutada en este entorno.

## 2. Objetivos

* Describir la arquitectura, los datos aislados y el recorrido de una transferencia en ambos modos.
* Explicar las transacciones locales, las compensaciones y la consistencia eventual observable.
* Examinar idempotencia, seguimiento de estados, demoras y simulación de fallos.
* Relacionar CP-01 a CP-05 con el comportamiento verificable en el código y señalar sus límites.

## 3. Arquitectura y tecnologías utilizadas

La solución se empaqueta en Docker Compose con una red interna y volúmenes independientes para los datos. El frontend se compila con Vite y se sirve mediante Nginx. Los servicios usan Node.js, Express y JavaScript; RabbitMQ transporta eventos de la coreografía; SQLite conserva saldos, compromisos e historial de auditoría. No aparece Prefect: el dashboard de trazabilidad exigido como alternativa se implementa con el servicio de auditoría y la línea de tiempo de la interfaz.

| **Componente** | **Función y tecnología** | **Persistencia o interfaz** |
| --- | --- | --- |
| Frontend | React y Vite; formulario, simulador de caos y línea de tiempo | Nginx, puerto 3000 |
| API Gateway | Express; valida entrada, crea `sagaId` y usa/genera `idempotencyKey` | HTTP, puerto 4000 |
| Orquestador | Express y Axios; secuencia llamadas y compensaciones | HTTP, puerto 4001 |
| Cuentas | Débito, crédito, reintegro y consulta de saldo | `account.db`, puerto 4002 |
| Riesgo | Fraude simulado y límite de importe; anulación de aprobación | `risk.db`, puerto 4003 |
| Clearing | Liquidación externa simulada y anulación lógica | `clearing.db`, puerto 4004 |
| Auditoría | Registro de eventos y emisión por Socket.IO | `audit.db`, puerto 4005 |
| RabbitMQ | Exchange topic `saga.events` para coreografía | AMQP 5672; panel 15672 |

**Figura 1. Recorridos lógicos de la transferencia**

```
Frontend → API Gateway → Orquestador → Cuentas → Riesgo → Clearing → Cuentas
Frontend → API Gateway → RabbitMQ     → Cuentas → Riesgo → Clearing → Cuentas
Servicios de dominio y orquestador → Auditoría → Socket.IO → Frontend
```

## 4. Fundamento del Patrón Saga

Una Saga descompone una operación de negocio en transacciones locales. En este proyecto la secuencia esperada es debitar origen, aprobar riesgo, liquidar y acreditar destino. Cada servicio confirma en su propia base; no existe una transacción ACID común. Mientras se ejecutan los pasos, el estado puede ser temporalmente parcial. Si un paso falla, una compensación semántica restituye el efecto de los pasos anteriores cuando corresponde. Esta es la consistencia eventual del modelo BASE descrito por el taller [1].

La reversa contable está en `compensateDebit`: agrega al saldo de origen el importe debitado y marca el compromiso como compensado. La aprobación de riesgo y la liquidación simulada se anulan marcando sus compromisos; esas dos acciones no mueven dinero. En el flujo normal, `performCredit` suma el importe al destino. El servicio de cuentas no implementa una compensación del crédito, pero el crédito es el último paso y no hay una fase posterior de negocio en la secuencia actual.

## 5. Implementación de la Saga orquestada

El gateway recibe `POST /api/transfer`, valida origen, destino, importe positivo y modo, asigna un `sagaId` nuevo y entrega al orquestador el `idempotencyKey` recibido o generado. La respuesta HTTP 202 se emite antes de terminar la Saga. En `runOrchestratedSaga`, el orquestador invoca por REST `/debit`, `/validate`, `/settle` y `/credit` en ese orden. Las funciones de dominio registran eventos de inicio y término y aplican una espera aleatoria antes de decidir el resultado.

| **Fallo detectado** | **Acción del orquestador** | **Estado retornado** |
| --- | --- | --- |
| Débito | No llama compensaciones: todavía no hay efecto confirmado. | `RECHAZADO_FONDOS` |
| Riesgo | Invoca compensación de débito. | `RECHAZADO_RIESGO` |
| Liquidación | Anula aprobación de riesgo y después reintegra débito. | `RECHAZADO_RED` |
| Crédito | Anula liquidación, riesgo y débito, en ese orden. | `RECHAZADO_ERROR_CREDITO` |

En las ramas explícitas de rechazo, la secuencia anterior muestra reversa en orden inverso. El código no conserva un registro durable del estado global del orquestador ni reintentos automáticos de compensaciones ante excepciones de red. Si Axios lanza una excepción fuera de una respuesta de negocio con `ok=false`, el manejador exterior solo registra un fallo de auditoría; no reconstruye y revierte los compromisos ya realizados. Por ello, el cumplimiento de la reversa no puede extenderse a todos los fallos técnicos posibles.

## 6. Implementación de la Saga coreografiada

El gateway publica `TransferenciaSolicitada` en el exchange `saga.events`. Cuentas lo consume y emite `SaldoDebitado` o `TransferenciaFallida`. Riesgo reacciona al débito y emite `RiesgoAprobado` o fallo. Clearing reacciona a la aprobación y emite `LiquidacionConfirmada` o fallo. Cuentas acredita el destino al recibir la confirmación de liquidación y publica `SagaConfirmada`. Los tres servicios reutilizan las mismas funciones `domain.js` que emplean sus endpoints REST.

Ante `TransferenciaFallida`, Cuentas, Riesgo y Clearing consultan su tabla local `saga_commits` y compensan el compromiso propio si existe y sigue activo. Esto implementa reacción autónoma sin un coordinador central. La publicación de un solo evento de fallo a suscripciones separadas no encadena las compensaciones: para CP-04 pueden iniciarse la anulación de riesgo y el reintegro del débito sin una dependencia que imponga primero riesgo y luego cuentas. En consecuencia, el orden inverso estricto está codificado en la orquestación, pero no queda demostrado en la coreografía.

El bus usa un exchange no durable y colas exclusivas temporales. Los consumidores hacen ack al finalizar el manejador y nack sin reencolado ante error. Esta configuración sirve para la simulación, pero no garantiza recuperación de mensajes tras caídas ni reintentos durables. `SagaConfirmada` y `TransferenciaFallida` son eventos de dominio; el código coreografiado no crea un evento de auditoría con `step=saga` y estado terminal, por lo que la píldora de estado global de la interfaz no refleja de forma completa el término de ese modo.

## 7. Comparación técnica

| **Criterio** | **Orquestación** | **Coreografía** |
| --- | --- | --- |
| Control | Una función central define orden y decisiones. | Cada servicio reacciona a eventos de dominio. |
| Acoplamiento | El orquestador conoce URLs y contratos HTTP. | Los servicios conocen tipos y estructura de eventos. |
| Compensación | Llamadas explícitas secuenciales en orden inverso. | Cada servicio compensa al recibir `TransferenciaFallida`; sin orden global garantizado. |
| Trazabilidad | El orquestador emite estados globales de saga. | Auditoría por pasos locales; sin estado global terminal registrado. |
| Evolución | Añadir un paso exige cambiar el orquestador. | Exige adaptar productores/consumidores y la secuencia de eventos. |

## 8. Microservicios, datos e idempotencia

Cuentas, Riesgo y Clearing usan archivos SQLite distintos, ubicados en volúmenes Docker separados. Cuentas conserva accounts, idempotency y `saga_commits`; los otros dos conservan idempotency y `saga_commits`. Auditoría almacena events en un cuarto archivo. No hay consulta cruzada directa a las bases de otros servicios. El saldo inicial de una cuenta nueva es 5.000.000 según `DEFAULT_BALANCE`; el umbral de riesgo configurado como `DAILY_LIMIT` es 50.000.000 por operación. El código compara el importe con ese valor, pero no acumula movimientos diarios.

Cada operación de dominio consulta una clave compuesta por `idempotencyKey` y tipo de operación. Si encuentra un resultado previo, devuelve ese resultado sin repetir el movimiento y registra estado idempotente. Crédito usa una derivación de la clave original con el sufijo `-credito`. Las compensaciones consultan `saga_commits` y evitan repetir una reversa ya marcada. En el gateway, cada reenvío recibe un `sagaId` nuevo aunque conserve `idempotencyKey`; por ello CP-05 es una deduplicación local de efectos y no una devolución del mismo identificador o del estado final de la Saga original.

La consulta de idempotencia, el ajuste del saldo, el registro de compromiso y la escritura del resultado son operaciones separadas. El código no las agrupa en una transacción única ni presenta una barrera para solicitudes concurrentes con la misma clave. La protección observable por lectura secuencial no prueba ausencia de doble débito bajo concurrencia o fallos entre escrituras. Además, el gateway no valida que una clave reutilizada corresponda a los mismos datos de transferencia.

## 9. Observabilidad, demoras y frontend

Cada dominio envía al audit-service eventos con `sagaId`, modo, servicio, paso, estado, mensaje y marca de tiempo. El servicio persiste los eventos y los emite por Socket.IO a la sala de ese `sagaId`. La interfaz muestra una línea de tiempo con running, success, failed, compensated e idempotente. Las funciones de dominio insertan un delay aleatorio configurable con `DELAY_MIN_MS` y `DELAY_MAX_MS`; Docker Compose fija 2.000 y 4.000 ms. El retraso afecta también a las compensaciones implementadas.

El formulario permite introducir cuentas e importe, elegir el modo y activar switches de fraude y caída de red. Un botón reenvía el mismo `idempotencyKey`. El panel consulta saldos mediante el gateway y permite actualizar manualmente; además, la aplicación programa refrescos a los 6, 12 y 18 segundos. Esto no equivale a una suscripción continua al saldo. La interfaz se une a la sala Socket.IO después de recibir el HTTP 202; si un evento se produce antes de esa unión, no hay recuperación automática desde `GET /events/:sagaId` en el frontend. La bitácora HTTP sí conserva eventos para consulta.

## 10. Casos de prueba CP-01 a CP-05

La tabla documenta entradas, ruta de código y resultado previsto. Es evidencia de inspección estática; no constituye un acta de ejecución. Los saldos expresados toman cuentas nuevas con 5.000.000 iniciales y una transferencia de 150.000, salvo CP-02.

| **Caso y estímulo** | **Resultado previsto por el código** | **Evidencia y límite** |
| --- | --- | --- |
| CP-01 Normal, sin switches | Débito 150.000; riesgo aprobado; liquidación confirmada; crédito 150.000. Origen 4.850.000 y destino 5.150.000. | Orquestación registra saga success y retorna `CONFIRMADO`. Coreografía emite `SagaConfirmada`, sin auditoría global terminal. |
| CP-02 Importe > 5.000.000 | Débito rechazado por fondos; saldos intactos; ninguna compensación efectiva. | Orquestación retorna `RECHAZADO_FONDOS`. Coreografía emite `TransferenciaFallida`; las compensaciones se omiten por falta de compromisos. |
| CP-03 simulateFraud=true | Tras el débito, riesgo devuelve `RIESGO_RECHAZADO`; se reintegra origen. | Orquestación retorna `RECHAZADO_RIESGO`. Coreografía difunde fallo y Cuentas compensa su débito. |
| CP-04 simulateNetworkFailure=true | Después del débito y aprobación, Clearing devuelve `RED_FALLO`; se anula riesgo y se reintegra origen. | Orquestación retorna `RECHAZADO_RED` y fija orden riesgo→débito. En coreografía ambas compensaciones reaccionan sin orden global. |
| CP-05 Reenvío con misma clave | Las funciones devuelven resultados idempotentes; un reenvío secuencial exitoso no repite débito ni crédito. | El gateway crea otro `sagaId`. La ausencia de atomicidad y control de concurrencia limita la garantía. |

Para observar CP-02 en una cuenta nueva conviene usar un importe superior a 5.000.000; si se desea aislar el rechazo de fondos del control de riesgo, puede elegirse uno inferior o igual a 50.000.000. Los saldos deben compararse antes y después de que termine cada Saga, porque durante el procesamiento se espera un estado transitorio.

## 11. Ejecución y despliegue verificables

El repositorio incluye `Dockerfile` para frontend y servicios y `docker-compose.yml` con puertos, variables, dependencias y volúmenes. Según esos archivos, en la carpeta raíz del proyecto se ejecuta «`docker compose up --build`» y se abre `http://localhost:3000`. Los endpoints de salud declarados son `/api/health` en el gateway (4000) y `/health` en orquestador (4001), cuentas (4002), riesgo (4003), clearing (4004) y auditoría (4005). El panel RabbitMQ queda configurado en `http://localhost:15672`. Estas instrucciones se verificaron en la configuración y el código, pero no se ejecutó el despliegue en este análisis.

El README propone «`docker compose down -v`» para detener y limpiar. La opción `-v` elimina los volúmenes declarados y por tanto los datos persistidos; debe emplearse solo cuando se quiera reiniciar el laboratorio. Para una comprobación de CP-01 a CP-05, se puede seleccionar cada modo en la interfaz, enviar la operación, esperar las demoras y consultar la línea de tiempo y los saldos. La bitácora persistida admite consulta por `GET /events/:sagaId` en el servicio de auditoría.

## 12. Conclusiones

La implementación cumple la estructura central del taller: dos mecanismos de coordinación sobre la misma lógica de dominio, tres microservicios bancarios con datos aislados, compensaciones explícitas, idempotencia básica y una interfaz que permite forzar fallos y observar pasos. La ruta orquestada codifica claramente las compensaciones de CP-03 y CP-04 en reversa; el flujo coreografiado implementa compensaciones autónomas, aunque su difusión simultánea no asegura el orden inverso exigido por la rúbrica. La evidencia disponible permite explicar el comportamiento previsto de CP-01 a CP-05, pero no certificar resultados ejecutados.

Como trabajo técnico pendiente para una garantía más fuerte de consistencia, el proyecto necesitaría coordinar la reversa coreografiada, persistir un estado terminal de saga para ambos modos, hacer atómicos movimiento e idempotencia, y definir recuperación de mensajes y compensaciones ante errores de infraestructura. Estos puntos son límites observados del código, no funcionalidades atribuidas al entregable.

## Referencias

[1] Taller Práctico: Implementación del Patrón Saga Bancario, Coreografía vs. Orquestación y Observabilidad. PDF entregado con la actividad, pp. 1–5.

[2] saga-bank-workshop. Código fuente entregado: `README.md`, `docker-compose.yml`, servicios, frontend y `docs/orquestacion-vs-coreografia.md`. Consulta estática realizada en septiembre de 2026.
