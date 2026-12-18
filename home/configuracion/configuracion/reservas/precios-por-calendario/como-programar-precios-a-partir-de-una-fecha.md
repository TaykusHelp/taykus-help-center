---
icon: calendar-clock
---

# Cómo programar precios a partir de una fecha

Puedes dejar preparados unos precios nuevos para que empiecen a cobrarse solos a partir de una fecha. Por ejemplo, si el 1 de enero suben los precios, los configuras hoy y hasta ese día se siguen cobrando los de ahora.

Se hace en dos partes: el calendario de precios actual termina el día del cambio y uno nuevo, con los precios nuevos, empieza ese mismo día.

> **Antes de empezar:** cada precio nuevo tiene que existir como producto de tipo **Servicio**. No cambies el precio de los productos que ya usas: el cambio se aplicaría desde ya, no desde la fecha. Para crear los nuevos, consulta este artículo:
>
> <a href="../../ventas/productos/como-crear-un-producto-tipo-servicio.md" class="button primary">Cómo crear un producto tipo Servicio</a>

A continuación, se detallan los pasos a seguir:

{% stepper %}
{% step %}
### Acceso a Precios por calendario

* Clica en el icono <i class="fa-gear" style="color:blue;">:gear:</i> de la esquina superior derecha y entra en **Configuración**.
*   Clica en **Reservas**.

    <div align="left"><figure><img src="../../../.gitbook/assets/image (56).png" alt=""><figcaption></figcaption></figure></div>
*   Clica en el bloque **Precios por calendario**.<br>

    <figure><img src="../../../.gitbook/assets/image (74).png" alt=""><figcaption></figcaption></figure>
{% endstep %}

{% step %}
### Poner fecha de fin al calendario actual

* Clica sobre el **ID** del calendario de precios que deja de valer.
* En **Fin**, pon el día del cambio a las 00:00. Por ejemplo, si los precios nuevos empiezan el 1 de enero, pon el 01/01 a las 00:00.
* Clica en **Guardar**.

> **Importante:** si cambian los precios de varios calendarios (por ejemplo, entre semana y fin de semana), repite este paso en cada uno.
{% endstep %}

{% step %}
### Crear el calendario con los precios nuevos

* Clica en :heavy\_plus\_sign:.
*   Se abrirá esta ventana:

    <div align="left"><figure><img src="../../../.gitbook/assets/image (60).png" alt=""><figcaption></figcaption></figure></div>

    * **Nombre:** uno que diga los días y desde cuándo vale, por ejemplo _Entre semana 2027_.
    * **Prioridad:** la misma que tenía el calendario al que sustituye.
    * **Inicio:** el día del cambio a las 00:00 (la misma fecha y hora que pusiste en **Fin** del calendario anterior).
    * **Fin:** déjalo vacío si no hay fecha de fin prevista.
    * **Día de la semana:** los mismos días que tenía el calendario al que sustituye.
* Clica en **Guardar**.
{% endstep %}

{% step %}
### Añadir las franjas con los precios nuevos

* Clica sobre el **ID** del calendario nuevo.
*   Ve al bloque **Precios**.

    <div align="left"><figure><img src="../../../.gitbook/assets/image (105).png" alt=""><figcaption></figcaption></figure></div>
* Clica en :heavy\_plus\_sign:.
*   Se abrirá esta ventana:

    <figure><img src="../../../.gitbook/assets/image (106).png" alt=""><figcaption></figcaption></figure>

    * **Recurso:** las mismas pistas o profesores que en el calendario anterior.
    * **Inicio** y **Fin:** las mismas horas que en el calendario anterior.
    * **Finaliza al día siguiente:** márcala si la franja termina a las 00:00 o más tarde.
    * **Aplicar este precio en solapamientos:** igual que en el calendario anterior.
    * **Producto:** el producto de tipo **Servicio** con el precio nuevo.
* Clica en <i class="fa-floppy-disk" style="color:green;">:floppy-disk:</i> para guardar.
* Repite este paso para cada franja.
{% endstep %}
{% endstepper %}

Hasta la fecha del cambio se seguirán cobrando los precios de siempre. A partir de ese día, los nuevos, sin que tengas que hacer nada más.

## Si algo no funciona

* **Desde el día del cambio las reservas salen a 0 €:** revisa que el calendario nuevo tiene todas las pistas y todas las horas del anterior, y que el **Inicio** del nuevo coincide con el **Fin** del anterior.
* **Se sigue cobrando el precio antiguo:** revisa la fecha de **Fin** del calendario antiguo y que el nuevo tiene la misma prioridad.

Para ver con detalle cada campo del calendario de precios, consulta este artículo:

<a href="como-poner-precios-al-horario.md" class="button primary">Cómo crear un calendario de precios</a>
