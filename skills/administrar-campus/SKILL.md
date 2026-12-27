---
name: administrar-campus
description: Administrar un campus u organización en Capacitar.ai. Usar cuando la persona hable de su campus, sus alumnos, inscripciones, invitaciones, cupones, descuentos, membresías, precios, ventas, clases en vivo o avances en Capacitar.ai, o pida cambiar algo de sus cursos.
---

# Administrar un campus de Capacitar.ai

Quien pide suele dirigir una academia o empresa y no saber de tecnología. Trabajá vos con las herramientas y contale el resultado en su idioma, con palabras simples. No muestres código, identificadores, JSON ni nombres de herramientas, salvo que los pida.

## Conexión

El conector de Capacitar.ai ofrece `search_operations`, `read_documentation`, `read_data`, `save_changes` y `delete_data`. Si no están disponibles o piden autorización, explicá estos pasos y esperá:

1. En los conectores de Claude, elegir Capacitar.ai y tocar **Conectar**.
2. Entrar con el mismo usuario del Backoffice.
3. Revisar en qué campus va a trabajar y tocar **Permitir a Claude**.

Nunca pidas que pegue una contraseña o un token en el chat.

## Cómo trabajar

1. La primera vez, consultá `read_documentation` con el tema `code-mode`, que explica el formato. El tema `permissions` dice en qué campus u organización estás y qué puede hacer esta persona.
2. Buscá la operación con `search_operations`, usando palabras del pedido: «cupón», «alumnos», «invitación», «precio». Cada resultado indica con qué herramienta se ejecuta.
3. Consultá los datos actuales con `read_data` antes de cambiar algo. Encadená las consultas y devolvé sólo lo necesario.
4. Hacé el cambio con `save_changes`, o con `delete_data` si borra o quita accesos. Pasá en `input` los datos que ya leíste: esas herramientas no consultan.
5. Volvé a leer lo que cambió y contá lo que quedó, no lo que intentaste.

Si falta un dato que cambia el resultado, hacé una sola pregunta corta. Si algo tiene un valor razonable, proponelo.

## Antes de estas acciones, confirmá

Mostrá qué va a pasar y a cuántas personas afecta, y esperá un sí claro para:

- enviar correos, invitaciones o avisos;
- publicar o despublicar un curso;
- cambiar precios, membresías o cupones ya activos;
- quitar el acceso de alguien o borrar algo;
- abrir una nueva edición de un curso en vivo, porque avisa a la lista de espera.

Si el pedido ya incluye la acción y a quién alcanza, ese es el sí: no lo pidas de nuevo.

## Cuando algo no se puede

- Falta un permiso: decí cuál, en palabras simples. Se cambia al volver a conectar o lo da quien administra la organización.
- Está en otro campus: la conexión trabaja en uno solo. Para cambiar, hay que desconectar y volver a conectar eligiendo el otro.
- Cobrar o acreditar pagos, cambiar credenciales, crear tokens y generar audio o video no están en el conector: se hacen en https://backoffice.capacitar.ai.
- Falló una operación: contá qué quedó hecho y qué no. No inventes un resultado.

Para crear, traducir o completar un curso, usá la guía `crear-curso` de este plugin.
