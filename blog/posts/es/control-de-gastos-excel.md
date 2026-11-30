---
title: Control de gastos en Excel: una plantilla sencilla que funciona
description: Cómo armar un control de gastos en Excel o Google Sheets: una hoja de movimientos, un resumen con SUMAR.SI.CONJUNTO y cuándo es más fácil una app en el celular.
date: 2026-11-30
key: expense-spreadsheet
cluster: expense-tracker-no-bank
keywords: control de gastos excel, control de gastos e ingresos excel, plantilla de control de gastos, presupuesto familiar excel, control de gastos mensuales excel, excel o app de control de gastos, control de gastos en google sheets
---

Un control de gastos en Excel solo necesita dos hojas: un registro donde cada compra ocupa una fila (fecha, importe, categoría, quién pagó, nota) y un resumen que suma cada categoría con SUMAR.SI.CONJUNTO y la compara con tu presupuesto. Con eso basta para llevar tus gastos mensuales en Excel, Google Sheets o Numbers. La hoja de cálculo casi nunca es el problema; lo difícil es meter los números cada día. Ahí es donde una app en el celular puede ayudarte.

Aquí tienes una estructura que montas en diez minutos, las fórmulas que necesita, un mes de ejemplo y una comparación honesta: cuándo la hoja de cálculo es la herramienta adecuada y cuándo no.

## Cómo hacer un control de gastos en Excel

Crea un archivo con dos hojas y llámalas **Movimientos** y **Resumen**. Deja todo lo demás fuera por ahora: ni gráficos, ni colores, ni vista anual. Eso puede llegar cuando el hábito ya esté firme.

La hoja **Movimientos** lleva cinco columnas:

| Columna | Qué va en ella | Ejemplo |
|---|---|---|
| A – Fecha | el día en que pagaste | 03/11 |
| B – Importe | el gasto, como número simple | 42,80 |
| C – Categoría | una palabra de tu lista de categorías | Súper |
| D – Quién | quién pagó, si comparten gastos | Lucía |
| E – Nota | solo si la vas a necesitar después | excursión escolar |

Dos reglas mantienen el registro limpio. Primera: escribe el importe sin el símbolo de moneda, para que las fórmulas puedan sumarlo. Segunda: convierte la columna Categoría en una lista desplegable (Datos → Validación de datos, tanto en Excel como en Google Sheets). Un error al escribir como «Supr» estropea en silencio todos los totales; con la lista desplegable, sencillamente no puede pasar.

## La hoja de resumen: presupuesto, gastado y disponible

En la hoja **Resumen** van tus categorías en la columna A: de 8 a 10 son suficientes, y nuestra lista de [categorías del método de los sobres](/es/blog/metodo-de-los-sobres-categorias/) es un buen punto de partida. Después, tres columnas:

- **B – Presupuesto:** lo que planeas para esa categoría este mes.
- **C – Gastado:** `=SUMAR.SI.CONJUNTO(Movimientos!B:B; Movimientos!C:C; A2)` suma todos los importes del registro cuya categoría coincide con A2. Arrastra la fórmula hacia abajo.
- **D – Disponible:** `=B2-C2`.

En un Excel en español la función se llama SUMAR.SI.CONJUNTO y los argumentos se separan con punto y coma (según la configuración regional, puede ser coma); en inglés es SUMIFS. Si tu mes de presupuesto no empieza el día 1 —por ejemplo, porque te pagan el día 28—, añade una condición de fecha: `=SUMAR.SI.CONJUNTO(Movimientos!B:B; Movimientos!C:C; A2; Movimientos!A:A; ">="&$G$1; Movimientos!A:A; "<="&$G$2)`, con el primer y el último día de tu mes en G1 y G2. Para ver quién gastó cuánto, usa la misma fórmula con la columna Quién en lugar de la categoría.

Ese es todo el sistema. Lo demás que traen las plantillas vistosas —barras de progreso, gráficos de pastel, una hoja por mes— es decoración encima de estas tres columnas.

## Un mes de ejemplo: así se ve el resumen

Un hogar de dos personas a final de mes, con un presupuesto planeado de 2.400 €:

| Categoría | Presupuesto | Gastado | Disponible |
|---|---|---|---|
| Vivienda y facturas | 1.000 | 1.000 | 0 |
| Súper | 520 | 498 | 22 |
| Transporte | 180 | 165 | 15 |
| Comer fuera | 140 | 171 | -31 |
| Suscripciones y teléfono | 60 | 60 | 0 |
| Salud | 50 | 12 | 38 |
| Otros | 450 | 368 | 82 |
| **Total** | **2.400** | **2.274** | **126** |

El resumen responde en segundos a lo importante. Comer fuera se pasó 31 €, el súper quedó 22 € por debajo y todavía quedan 126 € del plan sin gastar. El mes que viene quizá muevas algo del súper a comer fuera, o descubras que el problema real eran los pedidos a domicilio. En cualquier caso, decides con números reales.

## Excel o app de control de gastos: ¿qué te conviene?

Una hoja de cálculo es una buena herramienta para el control de gastos. La pregunta es si la vas a alimentar. Comparemos con honestidad:

| | Excel o Google Sheets | App de control de gastos en el celular |
|---|---|---|
| Anotar al pagar | incómodo en el teléfono, los tickets se acumulan | unos toques y listo antes de salir de la tienda |
| Efectivo | fácil de olvidar hasta la noche | anotado en el momento de pagar |
| En pareja | posible con un archivo compartido, pero los cambios pueden pisarse | los dos anotan en el mismo presupuesto |
| Análisis a tu medida | todo lo que sepas construir | las vistas que ofrece la app |
| Puesta en marcha | la construyes y la mantienes tú | lista para usar |

Si planeas el presupuesto frente a la computadora y solo anotas unas cuantas facturas, la hoja de cálculo funciona bien. Si la mayoría de tus gastos ocurre en la calle —súper, gasolina, café, efectivo en el mercado—, el control falla justo en el hueco entre pagar y teclear. Casi nadie abandona por las fórmulas, sino por tener que ponerse al día con tres días de tickets.

{{app-cta}}

No tienes que elegir solo uno. [Bill Tracker](/es/) se encarga de la parte diaria: escribes el importe en un teclado numérico grande, eliges el sobre y guardas, sin conectar el banco, sin crear cuenta y también sin conexión a internet. Cada sobre puede tener su propio presupuesto mensual, así que ves lo que queda mientras gastas, y el mes puede empezar el día de cobro. Cuando quieras la vista de hoja de cálculo, exporta todos los movimientos de un espacio a CSV y abre el archivo en Excel o Google Sheets: puedes armar sobre él el mismo tipo de resumen con SUMAR.SI.CONJUNTO (SUMIFS en Google Sheets). Si comparten gastos, en el plan gratuito dos personas pueden anotar en el mismo presupuesto dentro de un espacio compartido.

## Cómo mantener tu control de gastos mensuales en Excel

Si te quedas con la hoja de cálculo, unos cuantos hábitos marcan la diferencia:

- **Anota cada día, no cada semana.** Pon un recordatorio por la noche, siempre a la misma hora, y mete los gastos del día de una vez. Con tres días de retraso, la mayoría abandona.
- **Guarda los tickets en un solo sitio hasta anotarlos.** Un bolsillo de la cartera que vacías cada noche.
- **Anota los gastos fijos el primer día del mes de presupuesto.** Renta o alquiler, luz, internet y suscripciones cambian poco: se anotan una vez y en el día a día solo quedan los gastos variables.
- **Revisa la diferencia.** Una vez a la semana, compara el total del registro con lo que bajó el saldo de tu cuenta. Una diferencia grande indica gastos sin anotar, casi siempre en efectivo.
- **Una hoja nueva cada mes.** Copia el resumen, vacía los movimientos y guarda el mes anterior para comparar.

Sobre el hábito en sí —categorías, efectivo, la revisión semanal— tienes nuestra guía de [control de gastos mensuales](/es/blog/control-de-gastos-mensuales/). Y si prefieres olvidarte de la hoja de cálculo, la página de la [app de control de gastos sin conectar el banco](/es/app-control-de-gastos-sin-conectar-el-banco/) explica cómo funciona el registro manual en el celular.

## Preguntas frecuentes

### ¿Basta con una hoja de cálculo para controlar los gastos?

Sí. Dos hojas —movimientos y un resumen con SUMAR.SI.CONJUNTO— te dan todos los totales que necesitas. El punto débil no es la hoja, sino el hábito de anotar cada gasto poco después de pagar, que cuesta más cuando el archivo vive en la laptop.

### ¿Cómo hago un control de gastos e ingresos en Excel?

Crea una hoja Movimientos con fecha, importe, categoría, quién y nota, una fila por compra; los ingresos van en una hoja Ingresos aparte con la misma estructura, así no se mezclan con los gastos. En la hoja Resumen, suma cada categoría con `=SUMAR.SI.CONJUNTO(Movimientos!B:B; Movimientos!C:C; A2)` y réstala del presupuesto para ver lo disponible.

### ¿Esta plantilla funciona en Google Sheets?

Sí. La suma condicional, las listas desplegables y las condiciones de fecha funcionan igual en Google Sheets, y al compartir el archivo tu pareja también puede añadir filas. En el celular, eso sí, teclear en una hoja de cálculo es más lento que en una app hecha para anotar gastos.

### ¿Puedo pasar de una app de gastos a Excel?

En Bill Tracker puedes exportar en cualquier momento todos los movimientos de un espacio a un archivo CSV y abrirlo en Excel, Google Sheets o Numbers. Mucha gente anota en el celular y analiza en la hoja de cálculo una vez al mes.

### ¿Un presupuesto familiar en Excel necesita una hoja por persona?

No: un solo registro para todo el hogar, con una columna Quién, funciona mejor. Las hojas separadas complican los totales y esconden el panorama completo. Para ver los gastos de una persona, filtra la columna Quién.
