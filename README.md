# Finanzas

App web de finanzas personales para el iPhone. Se instala como ícono en la pantalla de inicio y funciona sin señal.

Dirección: https://leonardochile-apps.github.io/finanzas-leo/

## Cómo instalarla en el iPhone

1. Abre la dirección en **Safari**.
2. Toca el botón **Compartir** y elige **Agregar a pantalla de inicio**.
3. Abre la app desde el ícono y toca **Importar mi Excel** (o **Cargar mi Excel** en Resumen) para traer tus datos.

## Qué hace

- **Resumen del mes:** ingresos por fuente (esperado y recibido), gastos fijos y variables, reserva para impuestos sobre ingresos sin boleta, disponible real, tasa de ahorro, dependencia del sueldo, estado del mes y avance del fondo de emergencia.
- **Movimientos:** registro de gastos, ingresos y traspasos entre cuentas. Carga de los gastos fijos del mes desde una plantilla.
- **Cuentas:** saldo actual de cada cuenta (saldo inicial + entradas − salidas desde una fecha).
- **Año:** ingresos, gastos y saldo por mes y por trimestre.
- **Ajustes:** tasa de reserva, meta del fondo, montos esperados, saldos iniciales, plantilla de fijos.
- **Datos:** importar la planilla Excel, exportar respaldo (JSON), exportar a Excel (CSV) y restaurar un respaldo.

## Dónde quedan los datos

Los datos **no están en este repositorio** ni en ningún servidor. Cada teléfono guarda los suyos en el almacenamiento del navegador. Si se borran los datos de Safari o se elimina la app, se pierden: exporta un respaldo al menos una vez al mes.

Importar el Excel reemplaza lo que haya en la app.

## Archivos

- `index.html`: la app completa, sin compilación.
- `xlsx.full.min.js`: lector de Excel (SheetJS 0.18.5), incluido para que funcione sin señal.
- `sw.js`: guarda la app en el teléfono. Al cambiar cualquier archivo, sube el número de `VERSION`.
- `manifest.webmanifest` e `icons/`: nombre e ícono de la app.

## Nota sobre impuestos

La reserva de impuestos es una aproximación; valida el porcentaje con tu contador. Referencia SII: la retención de boletas de honorarios es 15,25% en 2026 y 16% en 2027.
