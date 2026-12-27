# Capacitar.ai para Claude

Administrá tu campus de Capacitar.ai conversando con Claude: cargar cursos, sumar alumnos, armar cupones, ver ventas y avances. No hay que copiar tokens ni editar archivos: entrás con tu usuario del Backoffice y elegís qué le permitís hacer.

*[English below](#english)*

## Cómo se usa

1. Agregá el plugin en Claude. Si te enviaron el archivo `capacitar-ai.zip`: **Personalizar → Plugins → Agregar → Subir plugin**.
2. En la pestaña **Conectores** del plugin, conectá Capacitar.ai.
3. Entrá con tu usuario del Backoffice, revisá el campus y tocá **Permitir**.

Necesitás un usuario del Backoffice con acceso a una organización o campus, y un plan pago de Claude. Con el plan gratis se puede agregar sólo el conector, con la dirección `https://api.capacitar.ai/mcp`. En los planes Team y Enterprise, lo agrega primero quien administra la organización.

## Para empezar

- «¿Qué alumnos empezaron un curso y no avanzaron en las últimas dos semanas?»
- «Creá un cupón del 20 % para el curso de ventas, a nombre de ana@example.com.»
- «Convertí este manual en un curso de tres módulos para empleados nuevos y dejalo en borrador.»

## Qué contiene y qué datos usa

El plugin contiene dos guías de texto, `administrar-campus` y `crear-curso`, y la dirección del conector. No ejecuta programas en tu computadora ni guarda datos.

Los pedidos sobre tu campus se envían a `api.capacitar.ai`, con tu usuario y los permisos que autorizaste. El conector puede consultar datos de tus alumnos, crear o modificar contenido, enviar correos e invitaciones, y borrar o quitar accesos. No cobra, no cambia credenciales y no genera audio ni video.

Podés cortar la conexión cuando quieras desde Claude o desde el Backoffice, en **Configuración → Conectar tu asistente**.

[Documentación y solución de problemas](https://capacitar.ai/mcp) · [Privacidad](https://capacitar.ai/policy) · Ayuda: info@capacitar.ai

## English

Manage your Capacitar.ai campus by talking to Claude: load courses, add students, create coupons, and check sales and progress. Sign in with your Backoffice account and choose what Claude may do; there are no tokens to copy.

The plugin contains two text guides and the address of the Capacitar.ai connector. It runs no programs on your computer and stores no data. Requests go to `api.capacitar.ai` under your account and the permissions you approved. The connector can read student data, create or change content, send emails and invitations, and delete items or remove access. It does not charge payments, change credentials, or generate audio or video.

You need a Backoffice account with access to an organization or campus. [Documentation](https://capacitar.ai/en/mcp) · [Privacy](https://capacitar.ai/en/policy) · Support: info@capacitar.ai
