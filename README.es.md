# Marea

[English](README.md) · [Español](README.es.md)

**Marea** es un tracker de búsqueda laboral para Google Sheets. Te ayuda a llevar tus postulaciones sin perder el ritmo: un formulario lateral carga los datos y un dashboard se arma solo con lo que ya registraste.

La idea: que buscar trabajo se sienta más ordenado y menos pesado. Constancia tranquila, un paso a la vez.

## Qué hace

- **Postulaciones**: una fila por postulación con empresa, puesto, fecha, canal, estado, salarios, próxima entrevista y notas. Los estados se colorean solos y hay filtros automáticos.
- **Dashboard**: tarjetas (total, este mes, en proceso, próximas entrevistas), barras por estado y canal, y las entrevistas de los próximos 7 días.
- **Aviso automático**: al abrir la planilla salta una alerta si hay una entrevista dentro de las 48 horas.
- **Formulario lateral**: el menú `🌊 Marea → ➕ Nueva postulación` abre un formulario sin tocar la hoja.

## Estilo

Estética playera / calma: paleta mar, arena y sol, tipografía redondeada, y una interfaz amigable (sin perder claridad).

## Archivos

| Archivo | Qué hace |
| --- | --- |
| `Code.gs` | Menús, setup, dashboard, alertas y API del formulario |
| `postulacion.html` | Formulario lateral de postulaciones |
| `index.html` / `VISTA-PREVIA.html` | Vista previa local de la planilla |

## Instalación (unos 3 minutos)

1. Creá una planilla en [sheets.new](https://sheets.new) y llamala "Marea".
2. Andá a **Extensiones → Apps Script**.
3. Reemplazá `Code.gs` por el de este repo.
4. Click en **+ → HTML**, nombrá el archivo `postulacion` (sin extensión) y pegá `postulacion.html`.
5. Guardá y ejecutá una sola vez `setupBuscador`. Autorizá cuando lo pida.
6. Volvé a la planilla: ya tenés las dos pestañas listas.

> **Importante:** ejecutar `setupBuscador` borra las hojas existentes. Correlo solo sobre una planilla nueva.

## Propiedad y uso

Copyright (c) 2027 Iara Carrero. Todos los derechos reservados.

Este proyecto y su contenido son propiedad de Iara Carrero. No se permite su copia, modificación, redistribución ni uso sin autorización escrita previa.
