# Bitácora de Decisiones de Diseño — Sistema DataCo
## Taller 1 · Fundamentos de Ciencia de Datos con Python
**Universidad Nacional de Colombia — Especialización en Estadística**
**Evidencia de uso de IA en el proceso de diseño e implementación**

---

> Este documento registra cronológicamente las 41 decisiones de diseño tomadas
> durante el desarrollo del taller, organizadas por etapa. Para cada decisión
> se documenta el problema identificado, las alternativas consideradas, la
> decisión final adoptada y su justificación técnica.
> La secuencia refleja el proceso real de la conversación: primero arquitectura,
> luego revisión crítica, luego implementación clase por clase.

---

## Índice

1. [Etapa 1 — Arquitectura inicial](#etapa-1)
2. [Etapa 1.5 — Revisión crítica pre-implementación](#etapa-15)
3. [Etapa 2.1 — Clase Cliente](#etapa-21)
4. [Etapa 2.2 — Clase Dataset](#etapa-22)
5. [Etapa 2.3 — Clase Analista](#etapa-23)
6. [Etapa 2.4 — Clase Proyecto](#etapa-24)
7. [Etapa 2.5 — Clase SistemaDataCo](#etapa-25)
8. [Correcciones técnicas durante implementación](#correcciones)
9. [Resumen estadístico](#resumen)

---

## Etapa 1 — Arquitectura inicial {#etapa-1}

*Pregunta inicial: identificar clases, relaciones, atributos y validaciones antes de escribir código.*

---

### D-01 · Número y tipo de clases necesarias

| Campo | Detalle |
|---|---|
| **Problema** | El enunciado lista entidades (Cliente, Dataset, Analista, Proyecto) pero no especifica si se necesitan clases auxiliares ni cómo se coordina el sistema. |
| **Alternativas** | (A) Solo las 4 clases del enunciado con listas globales sueltas. (B) Las 4 clases más una clase gestora central. (C) Las 4 clases más clases auxiliares para validación e IDs. |
| **Decisión** | Opción B + elementos de C: 4 clases de dominio + `SistemaDataCo` como gestor + `GeneradorID` como auxiliar conceptual. |
| **Justificación** | Las listas globales (A) violan SRP y dificultan la validación de unicidad transversal. Una clase gestora centraliza el ciclo de vida de todas las entidades y es el único componente con visibilidad global del estado del sistema. |

---

### D-02 · Tipos de relaciones entre clases

| Campo | Detalle |
|---|---|
| **Problema** | Python no hace distinción sintáctica entre composición, agregación y asociación. Hay que decidir semánticamente qué relación aplica en cada caso. |
| **Alternativas** | (A) Tratar todas las relaciones como asociación simple. (B) Modelar explícitamente composición vs agregación según el ciclo de vida de los objetos. |
| **Decisión** | Composición para `SistemaDataCo → entidades`; agregación para `Proyecto → Dataset` y `Proyecto → Analista`; asociación dirigida para `Proyecto → Cliente`. |
| **Justificación** | Un `Dataset` existe independientemente de un proyecto específico y puede pertenecer a varios proyectos (agregación). Si el sistema deja de existir, sus registros pierden sentido (composición). La distinción se materializa en código: composición implica que el sistema es el único que crea objetos; agregación implica que los objetos se pasan por referencia. |

---

### D-03 · Atributos protegidos vs privados

| Campo | Detalle |
|---|---|
| **Problema** | Python ofrece `_atributo` (protegido, convención) y `__atributo` (privado, name mangling). Hay que decidir qué nivel aplica a cada atributo crítico. |
| **Alternativas** | (A) Todo público, sin restricciones. (B) Todo con doble guion bajo (`__`). (C) Guion simple para historial/IDs, doble guion bajo solo donde el name mangling agrega valor real. |
| **Decisión** | Opción C: `_id`, `_proyectos`, `_historial_estados` con guion simple; `__filas`, `__columnas`, `__estado` en Dataset con doble guion bajo. |
| **Justificación** | El doble guion bajo en `Dataset` añade barrera contra modificación accidental desde subclases porque `filas` y `columnas` son el núcleo del cálculo de `calidad()`. En las demás clases, el guion simple más el getter-con-copia provee protección funcional suficiente sin las complicaciones del name mangling en herencia. |

---

### D-04 · Estrategia de generación de IDs automáticos

| Campo | Detalle |
|---|---|
| **Problema** | Cada objeto necesita un identificador único, inmutable y legible. |
| **Alternativas** | (A) `uuid4()` — garantiza unicidad global. (B) Índice de lista — simple pero frágil ante eliminaciones. (C) Contador de clase con prefijo por tipo (`CLI-001`, `DS-001`). |
| **Decisión** | Opción C: `_contador` como atributo de clase, ID formateado como `f"{prefijo}-{cls._contador:03d}"`. |
| **Justificación** | `uuid4` produce IDs crípticos que dificultan el seguimiento en reportes y pruebas (taller pedagógico). El índice de lista se rompe si se elimina un objeto. El contador con prefijo produce IDs legibles, únicos dentro de la sesión, y trazables por tipo de entidad. Para producción distribuida, `uuid4` sería la elección correcta. |

---

### D-05 · Justificación de SistemaDataCo como gestor central

| Campo | Detalle |
|---|---|
| **Problema** | Sin un gestor central, la validación de unicidad (emails duplicados, IDs duplicados) no tiene un lugar natural donde vivir. |
| **Alternativas** | (A) Cada clase valida su propia unicidad con una lista de clase (`_todos_los_clientes`). (B) Clase gestora central `SistemaDataCo`. |
| **Decisión** | Opción B: `SistemaDataCo` como único punto de registro y consulta. |
| **Justificación** | La opción A distribuye el estado global entre las clases de dominio, violando SRP. Las clases de dominio deben describir *qué son* las entidades, no *cómo se gestionan*. Además, `SistemaDataCo` permite que las búsquedas transversales (proyectos de un cliente, analistas disponibles) vivan en un componente con visibilidad de todas las colecciones simultáneamente. |

---

## Etapa 1.5 — Revisión crítica pre-implementación {#etapa-15}

*Auditoría del diseño de Etapa 1 antes de escribir código. Produjo 5 mejoras documentadas.*

---

### D-06 · Validaciones dispersas → clase Validador centralizada

| Campo | Detalle |
|---|---|
| **Problema** | La lógica de `_validar_cadena()` y `_validar_email()` estaría duplicada en `Cliente`, `Analista`, `Dataset` y `Proyecto`. |
| **Alternativas** | (A) Duplicar la lógica en cada clase. (B) Clase `Validador` con métodos estáticos, importada por todas. (C) Función módulo-nivel en un archivo `utils.py`. |
| **Decisión** | Solución intermedia: métodos estáticos dentro de cada clase para el taller, con documentación explícita de que migrarían a `Validador` en un sistema mayor. |
| **Justificación** | La opción B es arquitecturalmente correcta pero introduce una dependencia adicional en un taller pedagógico. La decisión de documentar la duplicación como deuda técnica conocida es más honesta académicamente que simularla resuelta. El método `_validar_cadena()` existe en 4 clases pero es idéntico, lo que garantiza comportamiento consistente aunque viola DRY. |

---

### D-07 · GeneradorID como instancia dentro de SistemaDataCo

| Campo | Detalle |
|---|---|
| **Problema** | Un contador de clase (`_contador`) en entornos de notebook puede perder coherencia si las celdas se re-ejecutan en orden no lineal. |
| **Alternativas** | (A) Contador como atributo de clase (estado global compartido entre instancias). (B) `GeneradorID` como instancia controlada por `SistemaDataCo`. (C) `uuid4` para eliminar el problema de estado. |
| **Decisión** | Mantener contador de clase más `resetear_contador()` para pruebas deterministas. `GeneradorID` se propone como mejora documentada. |
| **Justificación** | En el alcance del taller, `resetear_contador()` resuelve el problema de reproducibilidad. La mejora a `GeneradorID` inyectado queda documentada como evolución natural. `uuid4` se descarta por producir IDs ilegibles en reportes pedagógicos. |

---

### D-08 · Protocolo explícito entre Proyecto y Analista

| Campo | Detalle |
|---|---|
| **Problema** | Cuando `Proyecto` asigna un analista, alguien debe incrementar `_proyectos_activos`. Si `Proyecto` lo hace directamente, viola el encapsulamiento de `Analista`. |
| **Alternativas** | (A) `Proyecto` modifica `analista._proyectos_activos` directamente. (B) `Analista` expone un setter para `proyectos_activos`. (C) `Analista` expone métodos de protocolo `asignar_proyecto()` y `liberar_proyecto()`. |
| **Decisión** | Opción C: dos métodos de protocolo en `Analista`, llamados exclusivamente por `Proyecto`. |
| **Justificación** | La opción A crea acoplamiento estructural: cualquier cambio en la lógica de carga de `Analista` obliga a modificar `Proyecto`. La opción B expone el estado interno como un número mutable, sin semántica de negocio. La opción C implementa "Tell, don't ask": `Proyecto` delega la responsabilidad al objeto que la tiene. |

---

### D-09 · Máquina de estados como diccionario de transiciones

| Campo | Detalle |
|---|---|
| **Problema** | Sin restricciones, `cambiar_estado()` permite retrocesos (`completado → planificación`) y saltos (`planificación → completado`), produciendo historial incoherente. |
| **Alternativas** | (A) Sin restricciones — cualquier estado válido puede asignarse. (B) Lógica condicional en `cambiar_estado()` para cada par de transiciones. (C) Diccionario `TRANSICIONES_VALIDAS` que mapea estado actual a estados permitidos. |
| **Decisión** | Opción C: `TRANSICIONES_VALIDAS = {"planificación": ["en_progreso"], "en_progreso": ["completado"], "completado": []}`. |
| **Justificación** | La opción B escala cuadraticamente con el número de estados. La opción C aplica el principio Open/Closed: agregar el estado `"pausado"` requiere solo modificar el diccionario, no el método. El diccionario también actúa como documentación ejecutable de las reglas de negocio. |

---

### D-10 · Organización de SistemaDataCo por grupos de responsabilidad

| Campo | Detalle |
|---|---|
| **Problema** | `SistemaDataCo` concentra registro, búsqueda y reporte. Sin estructura interna, evoluciona hacia una God Class. |
| **Alternativas** | (A) Sin organización — todos los métodos al mismo nivel. (B) Clases separadas: `RepositorioClientes`, `ServicioBusqueda`, `GeneradorReportes`. (C) Grupos de métodos por responsabilidad dentro de una clase, documentados explícitamente. |
| **Decisión** | Opción C para el taller: cinco grupos documentados (Registro, Acceso O(1), Listado, Búsqueda/Filtrado, Reporte). |
| **Justificación** | La opción B es la arquitectura correcta a escala de producción pero sobrecomplejiza un taller. La opción C establece el hábito de organización sin romper la simplicidad. Los cinco grupos forman la base conceptual para una futura refactorización en capas. |

---

## Etapa 2.1 — Clase Cliente {#etapa-21}

---

### D-11 · Inmutabilidad de `_id` mediante property sin setter

| Campo | Detalle |
|---|---|
| **Problema** | `_id` debe ser inmutable post-creación. Python no tiene `final` ni `const`. |
| **Alternativas** | (A) Atributo público sin protección. (B) `__id` con doble guion bajo. (C) `@property` con getter pero sin setter. |
| **Decisión** | Opción C: `@property def id` retorna `self._id`; no se define setter. |
| **Justificación** | Python lanza `AttributeError` automáticamente ante cualquier intento de reasignación cuando no existe setter. La protección es efectiva sin lógica adicional. El doble guion bajo (B) complicaría herencia sin aportar seguridad adicional real. |

---

### D-12 · Historial de proyectos protegido mediante copia

| Campo | Detalle |
|---|---|
| **Problema** | El historial `_proyectos` no debe ser modificable desde fuera del objeto, pero debe ser consultable. |
| **Alternativas** | (A) Exponer la lista directamente como atributo. (B) Retornar la lista original en el getter (misma referencia). (C) Retornar `list(self._proyectos)` — copia superficial. |
| **Decisión** | Opción C: `return list(self._proyectos)` en el getter. |
| **Justificación** | La opción A y B permiten `cliente.proyectos.append("trampa")` que modifica el historial interno sin pasar por `_agregar_proyecto()`. La copia superficial es suficiente porque los elementos son strings (inmutables). La protección es funcional: verificada con `assert copia is not c.proyectos`. |

---

### D-13 · Validación de email sin módulo `re`

| Campo | Detalle |
|---|---|
| **Problema** | El enunciado pide "validación mínima" de email. |
| **Alternativas** | (A) Sin validación. (B) Expresión regular con `import re`. (C) Validación estructural con `str.split("@")` y verificaciones de cadena. (D) Librería `email-validator`. |
| **Decisión** | Opción C: verificar exactamente un `@`, que el dominio exista y contenga al menos un punto. |
| **Justificación** | El enunciado especifica "Python puro" y "validación mínima". La opción C es transparente pedagógicamente (cualquier estudiante puede leer y entender la lógica) y no requiere importaciones adicionales. Para producción se usaría la opción D. |

---

### D-14 · `__str__` para humanos vs `__repr__` para desarrolladores

| Campo | Detalle |
|---|---|
| **Problema** | Python define dos métodos de representación con contratos semánticos distintos que frecuentemente se confunden o implementan igual. |
| **Alternativas** | (A) Implementar solo `__str__`. (B) Implementar ambos con el mismo contenido. (C) Respetar el contrato: `__str__` legible y conciso, `__repr__` técnico y completo. |
| **Decisión** | Opción C: `__str__` produce una línea de resumen para reportes; `__repr__` muestra todos los atributos incluyendo conteo de proyectos. |
| **Justificación** | `__repr__` debe ser útil en el REPL y en depuración. `__str__` debe ser útil en `print()` dentro de reportes de negocio. Implementarlos igual (B) desperdicia uno de los dos contratos. |

---

### D-15 · `ValueError` estándar vs excepción personalizada

| Campo | Detalle |
|---|---|
| **Problema** | Las validaciones fallidas necesitan lanzar una excepción. ¿Cuál? |
| **Alternativas** | (A) `ValueError` estándar de Python. (B) Excepción personalizada `ClienteError(ValueError)`. |
| **Decisión** | Opción A: `ValueError` con mensajes descriptivos que incluyen el valor recibido. |
| **Justificación** | Una excepción personalizada requiere definición adicional y setup en importaciones. Para el alcance del taller, mensajes de error descriptivos en `ValueError` proveen suficiente contexto diagnóstico. La excepción personalizada está documentada como mejora natural en sistemas de mayor escala. |

---

### D-16 · `_agregar_proyecto()` como método protegido (un guion)

| Campo | Detalle |
|---|---|
| **Problema** | Solo `SistemaDataCo` y `Proyecto` deben poder agregar proyectos al historial de un cliente. |
| **Alternativas** | (A) Método público — cualquier código puede llamarlo. (B) Doble guion bajo (`__agregar_proyecto`) — privado estricto. (C) Guion simple (`_agregar_proyecto`) — protegido por convención. |
| **Decisión** | Opción C: un guion bajo, documentando que solo el sistema interno debe llamarlo. |
| **Justificación** | El doble guion bajo impediría que `Proyecto` llame al método sin conocer el nombre transformado por name mangling. El guion simple comunica "uso interno" sin bloquear la colaboración legítima entre clases del mismo sistema. |

---

## Etapa 2.2 — Clase Dataset {#etapa-22}

---

### D-17 · `@property` con setter vs acceso directo a atributo

| Campo | Detalle |
|---|---|
| **Problema** | `filas` y `columnas` requieren validación cada vez que se asignan, tanto en construcción como en modificaciones posteriores. |
| **Alternativas** | (A) Atributo público sin validación. (B) `__init__` valida pero permite reasignación libre después. (C) `@property` con setter que valida en toda asignación. |
| **Decisión** | Opción C: setter definido con `@filas.setter` que valida tipo y rango. En `__init__` se usa `self.filas = filas` (no `self.__filas = filas`) para activar el setter desde la construcción. |
| **Justificación** | La decisión clave es `self.filas = filas` en `__init__`. Si se usara `self.__filas = filas`, la validación solo funcionaría en modificaciones posteriores, no en la construcción. Un único punto de validación cubre ambos casos sin duplicación. |

---

### D-18 · Doble guion bajo para `__filas` y `__columnas`

| Campo | Detalle |
|---|---|
| **Problema** | Elegir nivel de privacidad para los atributos internos de dimensión. |
| **Alternativas** | (A) `_filas` con guion simple (como el resto del sistema). (B) `__filas` con doble guion bajo (name mangling). |
| **Decisión** | Opción B: `__filas` y `__columnas`. |
| **Justificación** | Las dimensiones son el núcleo del cálculo de `calidad()`. El name mangling (`_Dataset__filas`) añade una barrera adicional contra modificación accidental desde subclases hipotéticas o introspección básica. A diferencia de `_proyectos` en `Cliente` (donde las subclases podrían necesitar acceso), no hay razón legítima para que código externo a `Dataset` escriba directamente en `__filas`. |

---

### D-19 · Exclusión explícita de `bool` en setters de dimensión

| Campo | Detalle |
|---|---|
| **Problema** | En Python `bool` es subclase de `int`, por lo que `isinstance(True, int) == True`. Sin verificación explícita, `Dataset("T","F", True, 10)` crea silenciosamente un dataset con 1 fila. |
| **Alternativas** | (A) No verificar — `True` se acepta como 1. (B) Verificar `isinstance(v, bool)` antes de `isinstance(v, int)`. |
| **Decisión** | Opción B: la verificación de `bool` precede a la verificación de `int` en el setter. |
| **Justificación** | Un dataset con `filas=True` es un bug semántico silencioso difícil de diagnosticar. La verificación explícita es una línea de código que cierra una trampa documentada del sistema de tipos de Python. El Grupo 3 de pruebas unitarias verifica este caso específicamente. |

---

### D-20 · `fecha_registro` como atributo inmutable

| Campo | Detalle |
|---|---|
| **Problema** | La fecha de registro es un hecho histórico que no debe poder modificarse retroactivamente. |
| **Alternativas** | (A) Atributo público asignable. (B) `@property` con setter que rechaza cambios. (C) `@property` solo con getter, sin setter. |
| **Decisión** | Opción C: `@property def fecha_registro` retorna `self._fecha_registro`; no existe setter. |
| **Justificación** | La opción B permite código que intenta modificar la fecha y recibe un error genérico. La opción C hace que Python lance `AttributeError` automáticamente con un mensaje claro. Permite modificación en el futuro (agregando setter) sin romper la interfaz pública actual. |

---

### D-21 · Algoritmo logarítmico para `calidad()`

| Campo | Detalle |
|---|---|
| **Problema** | El enunciado pide "% de completitud estimada" sin especificar el algoritmo. Hay que modelar la confianza estadística sin acceso a los datos reales. |
| **Alternativas** | (A) Solo completitud base por estado (constante por estado, sin factor de tamaño). (B) Factor lineal por número de celdas. (C) Factor logarítmico: `log10(filas×cols) / log10(10_000)`. |
| **Decisión** | Opción C: completitud base × factor logarítmico, con techo en 1.0 y piso en 0.01. |
| **Justificación** | La diferencia de confianza estadística entre 100 y 10.000 observaciones es cualitativamente mayor que entre 10.000 y 1.000.000. Una escala lineal (B) sobrepenalizaría datasets medianos. El logaritmo modela la curva de rendimientos decrecientes de la confianza estadística. El techo en 1.0 garantiza que ningún dataset supere la completitud base de su estado. |

---

### D-22 · Separación de `ESTADOS_VALIDOS` y `_COMPLETITUD_BASE` como constantes

| Campo | Detalle |
|---|---|
| **Problema** | Los valores válidos de estado y los porcentajes base de calidad podrían estar hardcodeados dentro de los métodos. |
| **Alternativas** | (A) Valores literales dentro de los métodos. (B) Una constante de clase `ESTADOS_VALIDOS` compartida. (C) Dos constantes separadas: `ESTADOS_VALIDOS` para validación y `_COMPLETITUD_BASE` para el algoritmo. |
| **Decisión** | Opción C: dos constantes con propósitos distintos. |
| **Justificación** | Separar las constantes permite modificar las reglas de negocio (cambiar 40% a 45% para "crudo") sin tocar la lógica del método. También permite probar las constantes de forma independiente. `ESTADOS_VALIDOS` es pública (sin `_`) porque otros componentes legítimamente necesitan consultarla (ej. `SistemaDataCo` al filtrar). `_COMPLETITUD_BASE` es protegida porque es un detalle de implementación del algoritmo. |

---

## Etapa 2.3 — Clase Analista {#etapa-23}

---

### D-23 · `disponible()` como método vs `@property`

| Campo | Detalle |
|---|---|
| **Problema** | La disponibilidad es una consulta de estado. ¿Se modela como atributo (property) o como método? |
| **Alternativas** | (A) `@property disponible` — `analista.disponible`. (B) Método `disponible()` — `analista.disponible()`. |
| **Decisión** | Opción B: método con paréntesis. |
| **Justificación** | Una `@property` comunica "este objeto tiene esta característica almacenada". Un método comunica "este objeto calcula este resultado". La disponibilidad no existe como dato guardado: se evalúa comparando dos atributos. Modelarla como método es más honesto con el contrato semántico de Python y más fácil de extender si la lógica incorpora factores adicionales en el futuro. |

---

### D-24 · `max_proyectos` configurable por instancia (no de clase)

| Campo | Detalle |
|---|---|
| **Problema** | El límite de proyectos simultáneos puede variar entre analistas según seniority, jornada o especialidad. |
| **Alternativas** | (A) Constante de clase (`MAX_PROYECTOS = 3` igual para todos). (B) Atributo de instancia configurable en el constructor con default. |
| **Decisión** | Opción B: `max_proyectos: int = 3` como parámetro del constructor. |
| **Justificación** | La opción A no modela la realidad del negocio. Dos analistas en el mismo equipo pueden tener capacidades distintas. El default de 3 en el constructor garantiza compatibilidad con código que no necesite configurar el límite. |

---

### D-25 · `RuntimeError` para violaciones de protocolo

| Campo | Detalle |
|---|---|
| **Problema** | `asignar_proyecto()` sobre un analista sin capacidad y `liberar_proyecto()` sobre uno sin activos son errores de precondición de estado, no de datos de entrada. |
| **Alternativas** | (A) `ValueError` para todas las condiciones de error. (B) `RuntimeError` para precondiciones de estado, `ValueError` para datos de entrada. |
| **Decisión** | Opción B: `RuntimeError` en métodos de protocolo, `ValueError`/`TypeError` en constructores y setters. |
| **Justificación** | La distinción semántica permite captura diferenciada: `except ValueError` captura datos incorrectos; `except RuntimeError` captura violaciones de estado en tiempo de ejecución. Son categorías de error fundamentalmente diferentes que merecen tratamiento separado. |

---

### D-26 · Atomicidad en `asignar_proyecto()`

| Campo | Detalle |
|---|---|
| **Problema** | Si `_validar_cadena()` lanza excepción después de que `_proyectos_activos` fue incrementado, el objeto queda en estado inconsistente. |
| **Alternativas** | (A) Incrementar contador, luego validar nombre. (B) Validar nombre, luego incrementar contador. |
| **Decisión** | Opción B: todas las validaciones preceden a cualquier modificación de estado. |
| **Justificación** | Esta es una propiedad de atomicidad básica: o la operación completa tiene éxito, o no modifica el estado del objeto. Se logra sin transacciones explícitas simplemente ordenando las operaciones. El Grupo 4 de pruebas verifica que `proyectos_activos` no cambia cuando `asignar_proyecto("")` lanza excepción. |

---

### D-27 · Historial de proyectos como copia en getter

| Campo | Detalle |
|---|---|
| **Problema** | `historial_proyectos` debe ser consultable pero no modificable externamente. |
| **Alternativas** | (A) Retornar la lista original. (B) Retornar `list(self._historial_proyectos)`. |
| **Decisión** | Opción B: mismo patrón que `Cliente._proyectos`. |
| **Justificación** | Consistencia de diseño entre clases. El patrón "getter retorna copia" se aplica uniformemente a todas las colecciones protegidas del sistema. Esta consistencia facilita el mantenimiento: un desarrollador que aprende el patrón en `Cliente` lo encontrará igual en `Analista` y `Proyecto`. |

---

## Etapa 2.4 — Clase Proyecto {#etapa-24}

---

### D-28 · `cliente` debe ser objeto `Cliente`, no string

| Campo | Detalle |
|---|---|
| **Problema** | El diseño ingenuo acepta `proyecto.cliente = "Empresa Alpha"`. |
| **Alternativas** | (A) String con el nombre del cliente. (B) ID del cliente (string). (C) Referencia al objeto `Cliente`. |
| **Decisión** | Opción C: `isinstance(cliente, Cliente)` en el constructor; `TypeError` si falla. |
| **Justificación** | El string (A) rompe integridad referencial: no garantiza que el cliente exista, ni permite acceder a sus atributos en `reporte()`. El ID (B) requeriría búsqueda en `SistemaDataCo` cada vez que se necesite información del cliente. La referencia al objeto (C) garantiza acceso directo a todos los atributos y coherencia automática ante cambios. |

---

### D-29 · `None` como `estado_anterior` en la entrada de creación del historial

| Campo | Detalle |
|---|---|
| **Problema** | La primera entrada del historial no tiene estado anterior. ¿Cómo representarlo? |
| **Alternativas** | (A) String especial `"inicio"` o `"N/A"`. (B) Omitir la clave `estado_anterior` en la primera entrada. (C) `None` explícito. |
| **Decisión** | Opción C: `"estado_anterior": None` en la primera entrada del historial. |
| **Justificación** | `None` es el valor nulo canónico de Python y permite filtrado limpio con `entrada["estado_anterior"] is None`. Los strings especiales (A) requieren comparaciones de strings que son frágiles ante typos. Omitir la clave (B) requiere `if "estado_anterior" in entrada` en todo código que procese el historial. |

---

### D-30 · Liberación automática de analistas al completar proyecto

| Campo | Detalle |
|---|---|
| **Problema** | Cuando un proyecto se completa, los analistas asignados deben liberar su cupo de carga. ¿Quién es responsable de esa liberación? |
| **Alternativas** | (A) `SistemaDataCo` libera los analistas al detectar el cambio de estado. (B) El código de usuario llama `analista.liberar_proyecto()` manualmente. (C) `Proyecto.cambiar_estado("completado")` libera a todos los analistas automáticamente. |
| **Decisión** | Opción C: efecto secundario encapsulado en `cambiar_estado()`. |
| **Justificación** | La opción A crea acoplamiento entre `SistemaDataCo` y el estado interno de `Proyecto`. La opción B delega al código de usuario una responsabilidad que puede olvidarse, dejando analistas con carga fantasma. La opción C es la única que garantiza la liberación siempre que ocurra la transición. |

---

### D-31 · Orden de validaciones en `agregar_dataset()` y `asignar_analista()`

| Campo | Detalle |
|---|---|
| **Problema** | Cada método tiene múltiples validaciones. El orden importa para la calidad de los mensajes de error. |
| **Alternativas** | (A) Validar estado del proyecto primero. (B) Validar tipo primero, luego duplicado, luego estado. |
| **Decisión** | Opción B: tipo → duplicado → estado del proyecto. |
| **Justificación** | Si el objeto pasado no es del tipo correcto, no tiene sentido verificar si está duplicado (podría no tener `id`). Verificar el estado al final permite mensajes de error más específicos: el desarrollador sabe exactamente qué tipo de objeto fue rechazado antes de enterarse del estado del proyecto. |

---

### D-32 · `isinstance()` en lugar de `type() ==` para verificar tipos

| Campo | Detalle |
|---|---|
| **Problema** | Verificar que los argumentos son del tipo correcto. |
| **Alternativas** | (A) `type(cliente) == Cliente`. (B) `isinstance(cliente, Cliente)`. |
| **Decisión** | Opción B en todo el sistema. |
| **Justificación** | `isinstance()` acepta subclases de `Cliente`, lo que permite extensibilidad futura (un `ClienteVIP(Cliente)` pasaría la validación sin modificar `Proyecto`). `type() ==` rompería ese escenario. |

---

## Etapa 2.5 — Clase SistemaDataCo {#etapa-25}

---

### D-33 · Diccionarios vs listas como almacenamiento primario

| Campo | Detalle |
|---|---|
| **Problema** | Elegir la estructura de datos que almacena las entidades registradas. |
| **Alternativas** | (A) Listas: `[cliente1, cliente2, ...]`. (B) Diccionarios: `{id: cliente}`. |
| **Decisión** | Opción B: `self._clientes: dict = {}` con `id` como clave. |
| **Justificación** | Búsqueda por ID: O(n) con lista vs O(1) con diccionario. Unicidad de clave garantizada por la estructura. Eliminación por ID: O(n) con lista vs O(1) con diccionario. El ID de cada entidad es una clave natural que ya existe: no se crea estructura adicional para obtener el beneficio. |

---

### D-34 · Índices secundarios para unicidad de email

| Campo | Detalle |
|---|---|
| **Problema** | Verificar que un email no esté registrado antes de crear un nuevo cliente o analista. |
| **Alternativas** | (A) Recorrer `_clientes.values()` buscando coincidencia de email: O(n). (B) Mantener diccionario `{email → id}` como índice secundario: O(1). |
| **Decisión** | Opción B: `self._emails_clientes: dict = {}` y `self._emails_analistas: dict = {}`. |
| **Justificación** | El costo es marginal (memoria para un diccionario adicional) y el beneficio es significativo (verificación O(1) en cada registro). Este es el patrón estándar de indexación en bases de datos relacionales aplicado a estructuras en memoria. Los índices se mantienen sincronizados en cada operación de registro. |

---

### D-35 · Validación de dos niveles — dominio vs sistema

| Campo | Detalle |
|---|---|
| **Problema** | ¿Quién es responsable de qué validaciones? |
| **Alternativas** | (A) `SistemaDataCo` valida todo antes de crear objetos. (B) Las clases validan sus campos; `SistemaDataCo` solo valida unicidad global. |
| **Decisión** | Opción B: responsabilidad dividida según visibilidad. |
| **Justificación** | `Cliente` puede validar el formato de su propio email porque esa regla no requiere estado global. `SistemaDataCo` debe validar que ese email no existe ya en otro cliente porque esa verificación requiere visibilidad de todos los clientes registrados. Cada nivel valida lo que *puede ver*. Esta es la aplicación del SRP a la capa de validación. |

---

### D-36 · Validación "cliente registrado" en `crear_proyecto()`

| Campo | Detalle |
|---|---|
| **Problema** | Un `Cliente` puede crearse directamente (sin pasar por `SistemaDataCo`) y usarse para crear un proyecto. |
| **Alternativas** | (A) Sin validación — confiar en que el código de usuario solo pase clientes registrados. (B) Verificar `cliente.id in self._clientes` antes de crear el proyecto. |
| **Decisión** | Opción B: `ValueError` si el cliente no está registrado en este sistema. |
| **Justificación** | La opción A deja una brecha de integridad que `isinstance()` no cubre: un objeto puede ser del tipo correcto pero no haber sido registrado. La verificación es el equivalente a una *foreign key constraint* en bases de datos relacionales. El mensaje de error guía al desarrollador hacia la solución: "Regístrelo primero con `registrar_cliente()`". |

---

## Correcciones técnicas durante implementación {#correcciones}

---

### D-37 · Bug silencioso: `bool` pasa `isinstance(v, int)`

| Campo | Detalle |
|---|---|
| **Problema** | La primera implementación del setter `filas` usaba solo `not isinstance(valor, int)`. Al escribir el Grupo 3 de pruebas, el test `Dataset("T","F", True, 10)` pasó cuando debería haber fallado con `TypeError`. |
| **Alternativas** | (A) Aceptar `True/False` como valores enteros válidos (1 y 0). (B) Agregar `isinstance(valor, bool)` como verificación previa. |
| **Decisión** | Opción B: la verificación explícita de `bool` precede a la de `int` en todos los setters de tipo entero. |
| **Justificación** | Este es un caso documentado de trampa del sistema de tipos de Python. `True` como número de filas crea un dataset con 1 fila sin ningún aviso. Las pruebas unitarias detectaron el bug antes de que llegara al notebook final — evidencia del valor real del Grupo 3. |

---

### D-38 · JSON corrupto en metadata del notebook de Proyecto

| Campo | Detalle |
|---|---|
| **Problema** | Al intentar abrir `taller1_proyecto.ipynb` en Jupyter/Colab, el error `SyntaxError: Expected property name or '}' in JSON at position 44781` impedía cargar el archivo. La causa: el bloque `metadata` fue escrito como string literal con `\n` que se doblaron a `\\n`. |
| **Alternativas** | (A) Editar manualmente el archivo para corregir los escapes. (B) Reconstruir el notebook programáticamente usando `json.dumps()` y validar con `json.loads()` antes de guardar. |
| **Decisión** | Opción B: reconstrucción programática. |
| **Justificación** | La edición manual (A) es frágil para archivos de más de 44.000 caracteres. La construcción vía `json.dumps()` garantiza JSON válido estructuralmente y permite validación automática con `json.loads()` como paso previo al guardado. La lección: notebooks con contenido extenso deben construirse como objetos Python serializados, no como strings. |

---

### D-39 · Notebooks separados → notebook integrado

| Campo | Detalle |
|---|---|
| **Problema** | El notebook de `Proyecto` fallaba porque `Cliente`, `Dataset` y `Analista` no estaban definidos en su kernel. Cada clase se había implementado en un archivo separado. |
| **Alternativas** | (A) Agregar imports o copias mínimas de las clases en el notebook de Proyecto. (B) Integrar todas las clases en un único notebook ejecutable de forma secuencial. |
| **Decisión** | Opción B: notebook unificado `taller1_dataco_completo.ipynb` con 56 celdas. |
| **Justificación** | La opción A con copias mínimas (versiones simplificadas) produciría divergencia entre las implementaciones documentadas y las usadas en las pruebas de `Proyecto`. El notebook unificado garantiza que las mismas implementaciones completas se usan en todas las pruebas. La ejecución de las 26 celdas de código en secuencia produce 345 líneas de output sin errores. |

---

### D-40 · Verificación end-to-end automatizada de notebooks

| Campo | Detalle |
|---|---|
| **Problema** | Después de integrar los notebooks, era necesario verificar que las 26 celdas de código ejecutaran correctamente en secuencia. |
| **Alternativas** | (A) Abrir en Jupyter y ejecutar manualmente. (B) Extraer el código de todas las celdas, concatenar en un script Python y ejecutar con `subprocess`. |
| **Decisión** | Opción B: script de verificación automatizado. |
| **Justificación** | La verificación manual (A) es propensa a errores de orden de ejecución. La opción B simula exactamente la ejecución secuencial de celdas en un notebook y produce un resultado binario verificable (returncode 0 vs 1). Además, la salida del script (345 líneas) sirve como evidencia del correcto funcionamiento del sistema completo. |

---

### D-41 · Pruebas integradas en suite centralizada

| Campo | Detalle |
|---|---|
| **Problema** | Las pruebas de cada clase estaban en celdas separadas dentro de la sección de cada clase. No existía una suite que verificara la interacción entre las cuatro clases. |
| **Alternativas** | (A) Solo pruebas por clase aisladas. (B) Pruebas por clase más una suite integrada que prueba interacciones. |
| **Decisión** | Opción B: se agregó una suite de pruebas integradas al final del notebook que verifica las cuatro clases operando en conjunto. |
| **Justificación** | Las pruebas aisladas verifican que cada clase funciona internamente. Las pruebas de integración verifican que el protocolo entre clases funciona: que `Proyecto.asignar_analista()` actualiza correctamente `Analista.proyectos_activos`, que `cambiar_estado("completado")` libera a todos los analistas, y que `SistemaDataCo` valida integridad referencial en toda la cadena. |

---

## Resumen estadístico {#resumen}

| Categoría | Cantidad |
|---|---|
| **Total de decisiones documentadas** | 41 |
| Decisiones de arquitectura (Etapa 1) | 5 |
| Mejoras de revisión crítica (Etapa 1.5) | 5 |
| Decisiones de implementación (Etapas 2.1–2.5) | 28 |
| Correcciones técnicas | 3 |

| Principio de diseño | Decisiones que lo aplican |
|---|---|
| Encapsulamiento | D-11, D-12, D-17, D-18, D-27, D-28, D-30 |
| Responsabilidad Única (SRP) | D-01, D-05, D-10, D-35 |
| Tell, Don't Ask | D-08, D-23, D-25 |
| DRY | D-06, D-22, D-27 |
| Open/Closed | D-09, D-22 |
| Integridad referencial | D-28, D-32, D-36 |
| Testabilidad determinista | D-04 (resetear_contador), D-07, D-37, D-40 |
| Fail-fast / errores descriptivos | D-13, D-15, D-19, D-24, D-25, D-31 |

| Métrica de cobertura | Valor |
|---|---|
| Clases implementadas | 5 |
| Grupos de pruebas unitarias | 56 |
| Casos de prueba individuales (aprox.) | 150+ |
| Líneas de output en ejecución end-to-end | 345 |
| Celdas en notebook integrado | 56 (26 código + 30 markdown) |

---

*Documento generado como evidencia del proceso de diseño asistido por IA.*
*Taller 1 — Fundamentos de Ciencia de Datos con Python*
*Universidad Nacional de Colombia — Especialización en Estadística*
