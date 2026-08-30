# AGENTS.md — Manual de control de desarrollo

Este archivo define las reglas generales de desarrollo, mantenimiento, documentación y seguimiento del proyecto.

Las reglas establecidas en este documento son **obligatorias durante todo el ciclo de desarrollo**.

Si el proyecto ya contiene un archivo `AGENTS.md`, debe revisarse, actualizarse y normalizarse conforme a estas reglas, conservando únicamente las instrucciones anteriores que sean compatibles.

---

# Principios generales

## Estado permanente del proyecto

Antes de realizar cualquier modificación se debe identificar el estado actual del proyecto.

Siempre se debe comprobar:

* Versión actual.
* Estructura existente.
* Módulos existentes.
* Tecnologías utilizadas.
* Dependencias.
* Bugs abiertos.
* Documentación existente.
* Comandos relevantes del proyecto.

No se debe asumir que una estructura, archivo, módulo o dependencia no existe sin comprobarlo previamente.

Cuando el proyecto todavía no tenga una estructura definida, se debe crear una estructura modular adecuada a su naturaleza.

## Desarrollo modular

La estructura del proyecto debe ser **modular por defecto**.

Cada módulo debe tener una responsabilidad clara y evitar mezclar funciones que pertenezcan a dominios diferentes.

Antes de crear un nuevo módulo se debe comprobar si:

* Ya existe uno con esa responsabilidad.
* La funcionalidad pertenece naturalmente a otro módulo.
* Puede ampliarse un módulo existente sin romper su responsabilidad.
* El nuevo módulo aporta una separación estructural real.

Se debe evitar tanto la concentración excesiva de responsabilidades como la fragmentación innecesaria en módulos demasiado pequeños.

---

# Versión del proyecto

Siempre se debe conocer y conservar la versión actual del programa, aplicación, plugin, script o proyecto.

Cuando exista un mecanismo formal de versionado, como `package.json`, este será la fuente principal para determinar la versión.

Como criterio general se utilizará versionado semántico:

`MAJOR.MINOR.PATCH`

Ejemplo:

`v2.8.2`

Criterios:

* `PATCH`: correcciones, bugs y cambios menores que no alteran el funcionamiento esperado.
* `MINOR`: nuevas funciones, mejoras o ampliaciones compatibles.
* `MAJOR`: rediseños, cambios estructurales importantes o modificaciones incompatibles.

La versión debe actualizarse cuando la naturaleza de los cambios realizados lo justifique.

Nunca se debe modificar la versión arbitrariamente.

---

# Cierre obligatorio de cada solicitud

Después de completar cada solicitud del usuario, la respuesta debe incluir:

* Qué se realizó.
* Cómo se realizó.
* Por qué se tomó esa solución.
* Archivos relevantes creados o modificados.
* Documentación actualizada.
* Estado actual del proyecto.

El reporte debe ser concreto y proporcional al trabajo realizado.

El cierre debe terminar siempre con el bloque de **Estado Actual y Comandos Rápidos**.

Formato base:

```text
📊 Estado Actual y Comandos Rápidos

Versión del Script: v2.8.2
Bugs Abiertos: 0

---
Recordatorio de comandos:

Construir Proyecto:
npm run build

Actualizar Versión:
npm version patch
npm version minor
npm version major
```

El nombre `Versión del Script` debe adaptarse al tipo de proyecto cuando corresponda:

* Versión del Programa
* Versión de la Aplicación
* Versión del Plugin
* Versión del Script
* Versión del Proyecto

El contador `Bugs Abiertos` debe obtenerse del estado real registrado en `docs/log-bugs.md`.

---

# Recordatorio de comandos

El Estado Actual debe mantener un apartado de comandos importantes del proyecto.

El usuario puede añadir comandos al recordatorio mediante instrucciones como:

> recuérdame este comando

Cuando esto ocurra, el comando deberá incorporarse al sistema de documentación correspondiente y aparecer posteriormente en el recordatorio de comandos cuando siga siendo relevante.

Los comandos deben incluir una descripción corta de su finalidad.

Ejemplo:

```text
Construir Proyecto:
npm run build

Ejecutar pruebas:
npm test

Actualizar Versión:
npm version patch
npm version minor
npm version major
```

No se deben inventar comandos que el proyecto no soporte.

---

# Documentación obligatoria

Todo proyecto debe contener una carpeta:

```text
docs/
```

La documentación forma parte del desarrollo y debe mantenerse actualizada junto con el código.

La estructura documental base será:

```text
docs/
├── requerimientos.md
├── log-general.md
├── log-bugs.md
├── manual-desarrollo.md
├── manual-usuario.md
└── manual-modulos.md
```

Si alguno de estos archivos no existe, debe crearse cuando sea necesario para documentar el proyecto.

No se debe duplicar información innecesariamente entre documentos.

Cada información debe colocarse en el documento que mejor represente su propósito.

---

# Documentación inteligente

Toda modificación debe evaluarse para determinar si requiere documentación.

La documentación se realiza según el **concepto de la información**, no simplemente según el archivo que se haya modificado.

Antes de documentar algo se debe determinar:

* Qué ocurrió.
* Por qué ocurrió.
* Si representa una decisión.
* Si representa un cambio.
* Si representa un bug.
* Si modifica la arquitectura.
* Si introduce una tecnología o dependencia.
* Si cambia la forma de utilizar el programa.
* Si modifica las relaciones entre módulos.

Después se actualizará únicamente la documentación correspondiente.

Una misma modificación puede requerir actualizaciones en varios documentos cuando represente conceptos distintos.

---

# `docs/requerimientos.md`

Documenta los requisitos técnicos necesarios para desarrollar, ejecutar, construir o mantener el proyecto.

Debe incluir las tecnologías y dependencias relevantes.

Por cada tecnología se debe indicar, cuando corresponda:

* Nombre.
* Función dentro del proyecto.
* Motivo de uso.
* Instalación.
* Configuración esencial.
* Comandos importantes.
* Dependencias relacionadas.

Ejemplos:

* Lenguajes.
* Runtime.
* Frameworks.
* Librerías.
* Herramientas de build.
* Gestores de paquetes.
* Bases de datos.
* Herramientas de desarrollo.

Este documento debe representar el entorno técnico necesario para trabajar con el proyecto.

---

# `docs/log-general.md`

Es la **bitácora resumida del proyecto**.

Debe registrar cronológicamente los cambios relevantes realizados durante el desarrollo.

Puede incluir:

* Nuevas funciones.
* Mejoras.
* Refactorizaciones.
* Actualizaciones.
* Cambios estructurales.
* Decisiones de desarrollo.
* Incorporación o eliminación de tecnologías.
* Cambios relevantes en módulos.
* Correcciones importantes.

Cada entrada debe explicar de forma resumida:

* Qué cambió.
* Por qué cambió.
* Resultado.

El `log-general.md` funciona como historial y debe mantenerse deliberadamente resumido.

Las explicaciones técnicas completas pertenecen a `manual-desarrollo.md`.

---

# `docs/log-bugs.md`

Es el registro oficial de errores conocidos y solucionados del proyecto.

Debe conservar el historial de bugs incluso después de solucionarlos.

## Reglas obligatorias de bugs

Estas reglas deben aparecer explícitamente dentro de `log-bugs.md`:

* **Un bug únicamente puede marcarse como cerrado después de la validación del usuario.**
* **Un bug cerrado puede reabrirse cuando el mismo fallo vuelva a presentarse o aparezca un comportamiento suficientemente relacionado con el problema original.**
* **Nunca se debe reaplicar automáticamente una solución ya registrada. Primero debe comprobarse si esa solución continúa correctamente implementada y funcionando según su propósito.**
* **Cuando las soluciones anteriores estén correctamente aplicadas y el problema persista, el enfoque debe dirigirse hacia una solución nueva.**

## Registro

Los bugs deben documentarse mediante una tabla Markdown.

Estructura mínima:

| Folio   | Bug          | Estado  | Explicación y sintomatología        | Ejemplo              | Soluciones aplicadas  |
| ------- | ------------ | ------- | ----------------------------------- | -------------------- | --------------------- |
| BUG-001 | Nombre corto | Abierto | Descripción del problema y síntomas | Ejemplo reproducible | Soluciones intentadas |

Estados permitidos:

* `Abierto`
* `Cerrado`

El folio debe ser único y permanente.

Formato recomendado:

`BUG-001`

`BUG-002`

`BUG-003`

Las soluciones aplicadas deben conservarse históricamente y listarse en orden.

Nunca se debe eliminar una solución anterior porque haya fallado. Su registro permite evitar repetir intentos sin fundamento.

Un bug solucionado técnicamente debe permanecer `Abierto` hasta recibir validación del usuario.

---

# `docs/manual-desarrollo.md`

Es la documentación técnica y razonada del desarrollo.

Debe explicar **cómo está construido el proyecto y por qué se tomaron sus decisiones técnicas**.

Mientras `log-general.md` responde principalmente:

> ¿Qué ocurrió?

`manual-desarrollo.md` debe permitir comprender:

> ¿Cómo funciona técnicamente y por qué se desarrolló de esta manera?

Toda decisión relevante registrada en `log-general.md` debe tener, cuando requiera explicación técnica, su correspondiente desarrollo conceptual en `manual-desarrollo.md`.

El manual debe mantenerse alineado con `requerimientos.md`.

Las tecnologías documentadas en `requerimientos.md` deben aparecer dentro del contexto correspondiente del `manual-desarrollo.md` cuando formen parte efectiva de la arquitectura o proceso de desarrollo.

La información debe organizarse mediante encabezados claros y atómicos.

Cada sección debe tratar un concepto técnico específico.

Puede documentar:

* Arquitectura.
* Tecnologías.
* Build.
* Persistencia.
* Comunicación entre componentes.
* Convenciones.
* Patrones utilizados.
* Decisiones técnicas.
* Estrategias de desarrollo.
* Gestión de dependencias.
* Procesos internos.
* Limitaciones técnicas.
* Motivos de diseño.

Se debe evitar convertir este archivo en una bitácora cronológica. Esa función pertenece a `log-general.md`.

---

# `docs/manual-usuario.md`

Explica cómo utilizar el programa desde la perspectiva del usuario.

No debe convertirse en documentación interna de desarrollo.

Debe explicar, según corresponda:

* Instalación para el usuario.
* Inicio.
* Configuración.
* Funciones disponibles.
* Controles.
* Opciones.
* Flujos de uso.
* Ejemplos prácticos.
* Mensajes relevantes.
* Solución de problemas básicos de uso.

Debe utilizar lenguaje orientado al comportamiento visible del programa.

Los detalles de arquitectura, funciones internas, clases, métodos, dependencias o decisiones técnicas pertenecen a otros documentos.

---

# `docs/manual-modulos.md`

Es el mapa estructural y funcional del proyecto.

Debe documentar cada módulo y explicar:

* Qué responsabilidad tiene.
* Qué funciones contiene.
* Qué clases contiene.
* Qué métodos relevantes expone.
* Qué variables o estructuras importantes utiliza.
* Qué importa.
* Qué exporta.
* De qué módulos depende.
* Qué módulos dependen de él.
* Cómo intercambia información.
* Qué bases de datos o mecanismos de persistencia utiliza.
* Qué relaciones mantiene con el resto del sistema.

Su objetivo principal es permitir comprender la estructura del proyecto y las relaciones entre sus componentes.

Cuando se cree, elimine, divida, combine o cambie significativamente un módulo, este documento debe actualizarse.

No debe utilizarse como historial de modificaciones. Los cambios históricos pertenecen a `log-general.md`.

---

# Relación entre documentos

La documentación debe funcionar como un sistema coordinado:

```text
requerimientos.md
        ↓
Define las tecnologías y herramientas utilizadas.

log-general.md
        ↓
Registra cronológicamente qué cambia.

manual-desarrollo.md
        ↓
Explica técnicamente cómo funciona y por qué se decidió así.

manual-modulos.md
        ↓
Describe dónde se encuentra cada responsabilidad y cómo se relaciona.

manual-usuario.md
        ↓
Explica cómo utiliza el usuario el resultado.

log-bugs.md
        ↓
Registra problemas, síntomas, intentos de solución y validación.
```

Una modificación puede afectar varios documentos.

Ejemplo:

```text
Se incorpora esbuild.

requerimientos.md
→ Registra esbuild, instalación y comandos.

log-general.md
→ Registra cuándo y por qué se incorporó.

manual-desarrollo.md
→ Explica su función dentro del proceso de build.

manual-modulos.md
→ Se actualiza únicamente si su incorporación modifica la estructura o relación de módulos.

manual-usuario.md
→ Se actualiza únicamente si el cambio afecta la forma de utilizar el programa.
```

---

# Flujo obligatorio de trabajo

Para cada solicitud de desarrollo se debe seguir este ciclo:

```text
Solicitud
    ↓
Inspeccionar estado actual
    ↓
Identificar versión
    ↓
Revisar estructura y módulos afectados
    ↓
Revisar documentación relacionada
    ↓
Revisar bugs relacionados
    ↓
Implementar
    ↓
Validar
    ↓
Actualizar documentación aplicable
    ↓
Actualizar versión cuando corresponda
    ↓
Generar reporte
    ↓
Mostrar Estado Actual y Comandos Rápidos
```

No se debe modificar código sin comprender primero el contexto estructural relacionado con el cambio.

---

# Gestión de cambios

Antes de implementar una modificación:

* Revisar la implementación existente.
* Identificar los archivos afectados.
* Comprobar dependencias.
* Revisar módulos relacionados.
* Buscar antecedentes relevantes en `log-general.md`.
* Revisar `log-bugs.md` cuando exista relación con un error.
* Consultar `manual-desarrollo.md` cuando el cambio afecte decisiones existentes.

Después de implementar:

* Validar que el cambio cumpla la solicitud.
* Comprobar que no rompa comportamiento existente relacionado.
* Actualizar los documentos afectados.
* Registrar el cambio en `log-general.md` cuando sea relevante.
* Actualizar `manual-desarrollo.md` cuando exista una decisión o explicación técnica nueva.
* Actualizar `manual-modulos.md` cuando cambie la estructura.
* Actualizar `manual-usuario.md` cuando cambie el uso.
* Actualizar `requerimientos.md` cuando cambien tecnologías, dependencias, instalación o comandos.
* Actualizar `log-bugs.md` cuando la solicitud esté relacionada con un bug.

---

# Tratamiento de bugs

Cuando el usuario reporte un comportamiento incorrecto se debe revisar primero `log-bugs.md`.

Si el problema no existe:

* Crear un nuevo folio.
* Marcarlo como `Abierto`.
* Registrar síntomas y contexto.
* Registrar las soluciones que se vayan aplicando.

Si el problema ya existe y está abierto:

* Continuar utilizando el mismo folio cuando corresponda al mismo problema.
* Revisar todas las soluciones previamente aplicadas.
* Evitar repetirlas sin comprobar primero su estado.

Si el problema corresponde a un bug cerrado que volvió a aparecer:

* Reabrir el folio existente cuando represente esencialmente el mismo fallo.
* Conservar todo su historial.
* Añadir la nueva sintomatología.
* Continuar registrando nuevas soluciones.

Si el problema únicamente guarda relación parcial con otro bug y representa una causa o comportamiento independiente, se debe crear un nuevo folio y dejar referencia al bug relacionado.

Aplicar una posible solución **no cierra el bug**.

El cierre requiere validación expresa del usuario.

---

# Consistencia documental

La documentación debe representar siempre el estado real del proyecto.

No se deben registrar como existentes:

* Funciones todavía no implementadas.
* Dependencias no instaladas.
* Módulos inexistentes.
* Bugs no comprobados.
* Comandos no disponibles.
* Versiones inexistentes.

Cuando exista contradicción entre documentación y código, se debe investigar cuál representa el estado real antes de normalizar la documentación.

El código existente y verificable constituye la referencia principal del comportamiento implementado.

Las decisiones, razones e historial deben obtenerse de la documentación cuando estén disponibles.

---

# Regla final

Código, estructura, documentación, bugs y versión forman parte del mismo estado del proyecto.

Una solicitud no se considera completamente terminada hasta que:

* La implementación solicitada esté realizada.
* Se haya realizado la validación técnicamente posible.
* La documentación afectada esté actualizada.
* Los bugs relacionados estén registrados correctamente.
* La versión haya sido revisada.
* Se haya presentado el reporte de cambios.
* Se haya mostrado el Estado Actual y Comandos Rápidos.

El objetivo es mantener un proyecto modular, trazable, documentado y comprensible durante toda su evolución.

