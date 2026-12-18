---
icon: calendar-clock
---

# Cómo programar precios a partir de una fecha

Puedes dejar preparados unos precios nuevos para que empiecen a cobrarse solos a partir de una fecha. Por ejemplo, si el 1 de enero suben los precios, los configuras hoy y hasta ese día se siguen cobrando los de ahora.

Se hace duplicando el calendario de precios actual: el actual termina el día del cambio y la copia, con los precios nuevos, empieza ese mismo día.

A continuación, se detallan los pasos a seguir:

{% stepper %}
{% step %}
### Crear los precios nuevos

Lo primero es crear los precios nuevos. Cada precio nuevo tiene que ser un producto de tipo **Servicio**. Para saber cómo crearlo, consulta este artículo:

<a href="../../ventas/productos/como-crear-un-producto-tipo-servicio.md" class="button primary">Cómo crear un producto tipo Servicio</a>

> **Importante:** no cambies el precio de los productos que ya usas. El cambio se aplicaría desde ya, no desde la fecha que quieres.
{% endstep %}

{% step %}
### Acceso a Precios por calendario

* Clica en el icono <i class="fa-gear" style="color:blue;">:gear:</i> de la esquina superior derecha y entra en **Configuración**.
*   Clica en **Reservas**.

    <div align="left"><figure><img src="../../../.gitbook/assets/image (56).png" alt=""><figcaption></figcaption></figure></div>
*   Clica en el bloque **Precios por calendario**.<br>

    <figure><img src="../../../.gitbook/assets/image (74).png" alt=""><figcaption></figcaption></figure>
{% endstep %}

{% step %}
### Duplicar el calendario actual

* En la lista, marca la casilla del calendario de precios que va a cambiar.
*   Clica en **Duplicar Calendario**, arriba a la izquierda.

    <div align="left"><figure><img src="../../../.gitbook/assets/precios-calendario-duplicar.png" alt=""><figcaption></figcaption></figure></div>
* La copia aparece al final de la lista, con el mismo nombre y **(Copia)** al final. Trae todo lo del original: las franjas de precio, las excepciones y las fechas.
* Clica sobre el **ID** de la copia para abrirla.
* En la copia, cambia estos campos:
  * **Nombre:** uno que diga los días y desde cuándo vale, por ejemplo _Lunes a Viernes 2027_. Así no se confunde con el anterior.
  * **Inicio:** el día del cambio a las 00:00. Por ejemplo, si los precios nuevos empiezan el 1 de enero, pon 01/01/2027 00:00.
  * **Fin:** déjalo vacío si no hay fecha de fin prevista.
  * **Prioridad:** deja la misma que el calendario anterior.
* Clica en **Guardar**.
{% endstep %}

{% step %}
### Cambiar los precios de la copia

Puedes hacerlo de dos formas. Elige la que te resulte más cómoda.

**Opción 1: cambiar el producto de cada franja**

* En la copia, ve a la pestaña **Precios**.
* Ensancha la columna **Productos** arrastrando su borde hacia la derecha.
*   En cada franja, clica en el espacio en blanco señalado.<br>

    <figure><img src="../../../.gitbook/assets/image (2).png" alt=""><figcaption></figcaption></figure>
*   Clica en la **X** para quitar el producto actual.<br>

    <div align="left"><figure><img src="../../../.gitbook/assets/image (3).png" alt=""><figcaption></figcaption></figure></div>
* Busca el producto con el precio nuevo, selecciónalo y pulsa **Enter**.
* Repite en cada franja.

**Opción 2: borrar las franjas copiadas y crearlas de nuevo**

* En la copia, ve a la pestaña **Precios**.
* Marca la casilla de las franjas copiadas. Para marcarlas todas a la vez, usa la casilla de la cabecera, junto a **Id**.
* Clica en la papelera.
*   Se abrirá la ventana **Borrar**. Clica en **OK**.

    <div align="left"><figure><img src="../../../.gitbook/assets/precios-franjas-borrar.png" alt=""><figcaption></figcaption></figure></div>
* Crea las franjas con los precios nuevos. Se hace igual que en cualquier calendario de precios: sigue el paso **Añadir las franjas de precio** de este artículo:

  <a href="como-poner-precios-al-horario.md" class="button primary">Cómo crear un calendario de precios</a>
{% endstep %}

{% step %}
### Poner fecha de fin al calendario actual

* Vuelve a **Precios por calendario** y clica sobre el **ID** del calendario de precios **antiguo**.
* En **Fin**, pon la misma fecha y hora que el **Inicio** de la copia.

    <div align="left"><figure><img src="../../../.gitbook/assets/precios-calendario-fin.png" alt=""><figcaption></figcaption></figure></div>
* Clica en **Guardar**.

> **Importante:** el calendario antiguo cobra hasta justo esa fecha y hora. Con **Fin** 01/01/2027 00:00, el último día con los precios antiguos es el 31 de diciembre.
{% endstep %}
{% endstepper %}

Hasta la fecha del cambio se seguirán cobrando los precios de siempre. A partir de ese día, los nuevos, sin que tengas que hacer nada más.

Si cambian los precios de varios calendarios (por ejemplo, entre semana y fin de semana), repite los pasos con cada uno.

> **Importante:** las reservas que ya estén hechas para después del cambio se quedan con el precio antiguo.
>
> * Las hechas desde el panel del club puedes actualizarlas a mano, abriendo la reserva y pulsando **Actualizar precio**.
> * Las hechas por los jugadores desde la web o la app no se pueden actualizar.

## Si algo no funciona

* **Desde el día del cambio las reservas salen a 0 €:** revisa que la copia tiene todas las franjas y que su **Inicio** coincide con el **Fin** del calendario antiguo.
* **Se sigue cobrando el precio antiguo:** revisa la fecha de **Fin** del calendario antiguo y que la copia tiene la misma prioridad.

Para ver con detalle cada campo del calendario de precios, consulta este artículo:

<a href="como-poner-precios-al-horario.md" class="button primary">Cómo crear un calendario de precios</a>
