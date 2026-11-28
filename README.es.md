# Búsqueda laboral — Tracker

[English](README.md) · [Español](README.es.md)

Llevar el seguimiento de postulaciones en una planilla común implica copiar, pegar y dar formato a mano una y otra vez. Este tracker suma un formulario lateral que escribe en la hoja y un dashboard que se calcula solo a partir de lo ya cargado. Sirve para una persona organizando su búsqueda o para un equipo coordinando varios candidatos. Google Apps Script colorea los estados, arma tarjetas y barras por estado y canal, lista las próximas entrevistas y te avisa al abrir si tenés una en menos de 48 horas. Se instala en unos 3 minutos sobre una planilla vacía y el resultado son dos pestañas movidas por Apps Script, Sheets y HTML.

## Qué hace

- **Postulaciones**: una fila por postulación con empresa, puesto, fecha, canal, estado, salarios, próxima entrevista y notas. Los estados se colorean solos y hay filtros automáticos.
- **Dashboard**: 4 tarjetas (total, este mes, en proceso, próximas entrevistas), barras por estado y canal, y las entrevistas de los próximos 7 días.
- **Aviso automático**: al abrir la planilla salta una alerta si hay una entrevista dentro de las 48 horas.
- **Formulario lateral**: el menú `🚀 Búsqueda ▸ ➕ Nueva postulación` abre un formulario sin tocar la hoja.

> Versión simplificada: se eliminaron las pestañas Calendario, Ayuda y Entrevistas. Todo vive en 2 pestañas.

## Archivos

| Archivo | Qué hace |
| --- | --- |
| `Code.gs` | Menús, setup, dashboard, alertas y API del formulario |
| `postulacion.html` | Formulario lateral de postulaciones |
| `index.html` | Vista previa local de la planilla |

## Instalación (unos 3 minutos)

1. Creá una planilla en [sheets.new](https://sheets.new) y llamala "Búsqueda laboral".
2. Andá a **Extensiones ▸ Apps Script**.
3. Reemplazá `Code.gs` por el de este repo.
4. Click en **+ ▸ HTML**, nombrá el archivo `postulacion` (sin extensión) y pegá `postulacion.html`.
5. Guardá y ejecutá una sola vez `setupBuscador`. Autorizá cuando lo pida.
6. Volvé a la planilla: ya tenés las dos pestañas listas.

> **Importante:** ejecutar `setupBuscador` borra las hojas existentes. Correlo solo sobre una planilla nueva.

[Read in English](README.md)
