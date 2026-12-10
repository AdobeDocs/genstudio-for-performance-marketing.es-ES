---
title: Migrar a control de acceso basado en proyectos
description: Obtenga información sobre cómo los administradores preparan el acceso al proyecto, coordinan la transición con Adobe, revisan las dependencias de recursos y validan el acceso después de la migración.
level: Intermediate
role: Admin
feature: Content Management
source-git-commit: 7cc0712af8eb648d4981d1cc0030bc60038796e9
workflow-type: tm+mt
source-wordcount: '1512'
ht-degree: 0%
---
# Migrar a control de acceso basado en proyectos

El control de acceso basado en proyectos organiza el trabajo en [!DNL GenStudio for Performance Marketing] en torno a los proyectos a los que los usuarios pueden tener acceso. Para una organización existente, planifique tanto la transición inicial como cualquier reorganización posterior del contenido.

>[!NOTE]
>
>Coordine la habilitación y el enfoque de migración con su equipo de cuenta de Adobe. Esta guía se aplica a las organizaciones existentes que realizan la transición al control de acceso basado en proyectos, no a todas las implementaciones nuevas.

Para obtener instrucciones sobre la selección diaria de proyectos, la asignación de borradores y [!DNL Insights], consulte [Trabajar con proyectos](work-with-projects.md). Para obtener acceso al producto en una nueva implementación, comience con [Aprovisionamiento de productos](product-provisioning.md).

## Responsabilidades de configuración inicial y migración {#bootstrap-and-migration-responsibilities}

La transición consta de dos partes con diferentes propietarios:

| Fase | Propietario | Objetivo |
| --- | --- | --- |
| Configuración inicial | Adobe, en coordinación con los administradores | Establezca el Proyecto predeterminado y el acceso inicial para una organización existente antes de habilitar el control de acceso basado en el proyecto. |
| Reorganización | Sus administradores y propietarios de recursos, con la orientación de Adobe que necesite | Establezca la estructura del proyecto deseada, conceda acceso y reorganice los recursos admitidos después de comprobar las dependencias. |

El proyecto predeterminado es un contexto de trabajo inicial, no un requisito para mover todos los objetos inmediatamente. No hay ningún plazo para vaciarlo. Puede conservar el trabajo allí y cambiarle el nombre para adaptarlo a las necesidades de su organización.

No dé por hecho que todos los tipos de objetos se mueven físicamente durante la configuración inicial. Confirme el tratamiento de los recursos de su organización con Adobe y valide el acceso después de la activación.

La lista de proyectos de Admin Console le ayuda a revisar los proyectos existentes junto con la estructura de destino. Este ejemplo incluye un proyecto predeterminado y proyectos de equipo independientes. Los nombres mostrados son ejemplos, no nombres obligatorios; el proyecto de marcas heredadas no es un nuevo requisito de configuración.

![Lista de proyectos de Admin Console que muestra los valores predeterminados de GenStudio, el proyecto A y el proyecto B](/help/assets/project-access-admin-console-projects.png){width="700" zoomable="yes"}

## Preparación de la organización

Antes de la activación, identifique las personas, los recursos y los límites de acceso implicados.

Elija proyectos en torno a los equipos y trabajos que necesitan acceso independiente. Un proyecto puede contener trabajo para un cliente, unidad de negocio, marca o región. Planifique la pertenencia al proyecto de forma independiente de las marcas y otros recursos que utilicen los usuarios.

1. Confirme los identificadores de organización de Adobe con el equipo de la cuenta de Adobe.
1. Asigne un nombre al administrador del sistema de Adobe y al administrador del sistema [!DNL GenStudio for Performance Marketing] que coordinarán la transición.
1. Defina la estructura del proyecto de destino, como proyectos por marca, cliente o región.
1. Enumere los usuarios y grupos que necesitan cada proyecto, incluidos los socios externos.
1. Inventario de marcas, productos, personalidades, campañas, activos, experiencias, plantillas, borradores y conexiones de medios de pago existentes.
1. Identifique las dependencias entre esos recursos y asigne propietarios para comprobarlas.
1. Acuerde la ventana de habilitación y el método de validación con Adobe.

Incluya a un administrador de Workfront cuando su organización utilice Workfront Planning. Si no es así, pídale al equipo de su cuenta de Adobe que confirme el método de configuración y migración aplicable antes de reestructurar los recursos de planificación.

## Planificar el acceso al producto y la afiliación al proyecto

Revise el aprovisionamiento de productos y la pertenencia a proyectos al planificar el trabajo basado en proyectos. Registre la función del producto y el acceso al proyecto destinados a cada usuario.

Planifique grupos de usuarios para personas con las mismas necesidades de acceso. Revise los perfiles y proyectos de producto deseados con el administrador, incluidas las asignaciones directas de usuarios y las suscripciones a grupos. Confirme la configuración admitida para la implementación antes de cambiar el acceso.

Prepare una asignación de grupos de usuarios, perfiles de producto, proyectos y tareas previstas. Incluya un usuario representativo para cada patrón de acceso. No deduzca que una función de proyecto por sí sola habilita cada capacidad de producto.

Los administradores del sistema pueden crear y publicar directrices de marca en cualquier proyecto al que tengan acceso. Los usuarios pueden examinar las marcas publicadas en los proyectos a los que están invitados. La exploración entre proyectos no agrega automáticamente una referencia de marca al proyecto actual.

Consulte [Aprovisionamiento de productos](product-provisioning.md), [Funciones de usuario y permisos](user-roles.md) y [Administrar proyectos en el almacenamiento empresarial](https://helpx.adobe.com/es/enterprise/using/projects-in-business-storage.html) para ver las tareas de administración correspondientes.

En el cuadro de diálogo **[!UICONTROL Invitar a personas]**, compruebe el grupo y la función del proyecto seleccionados antes de enviar una invitación. Los siguientes ejemplos muestran una invitación de Editor y una invitación de Comentario.

![Invitar al diálogo de personas con los editores del proyecto A seleccionados y el botón Invitar como editor](/help/assets/project-access-invite-editor-group.png){width="600" zoomable="yes"}

![Invitar al diálogo de personas con los colaboradores del proyecto A seleccionados y el botón Invitar como comentarista](/help/assets/project-access-invite-commenter-group.png){width="600" zoomable="yes"}

Estos ejemplos ilustran las invitaciones a proyectos, no una matriz completa de permisos de productos. Confirme con su administrador el perfil de producto deseado y el acceso al proyecto por separado.

## Habilitación de coordenadas

Acepte el ámbito de la configuración inicial liderada por Adobe antes de cambiar la organización existente.

1. Revise los usuarios, grupos, perfiles de producto e inventario de recursos existentes con Adobe.
1. Confirme el acceso y la propiedad planeados del proyecto predeterminado.
1. Breves usuarios sobre la selección de proyectos y el tratamiento de los borradores existentes: los borradores del lienzo de Adobe Express se conservan, pero los borradores de las experiencias creadas con las plantillas de HTML no.
1. Una vez que Adobe confirme la activación, compruebe los usuarios representativos y los flujos de trabajo antes de iniciar una reorganización más amplia.

No considere el acceso de administrador correcto como una prueba de que los usuarios normales tienen los permisos correctos. Realice pruebas con usuarios representativos que no tienen funciones administrativas.

## Revisión de recursos antes de reorganizar

Los distintos recursos tienen diferentes requisitos de almacenamiento y dependencia. Confirme la operación admitida y los permisos necesarios para cada tipo de objeto antes de moverlo.

| Recurso | Preparación y comprobaciones |
| --- | --- |
| Usuarios y grupos | Establezca el acceso al proyecto de destino antes de reorganizar los recursos. Revise quién debe conservar el acceso al proyecto predeterminado. |
| Marcas | Identifique los proyectos y usuarios que necesitan cada marca publicada. Use [Agregar referencia](work-with-projects.md#share-a-brand-with-the-current-project) del proyecto de destino para compartir una marca accesible sin moverla. Compruebe los borradores y las experiencias dependientes antes de cambiar la ubicación o las referencias de la marca. |
| Productos, perfiles, campañas y esquemas | Para implementaciones de Workfront Planning, coordine el espacio de trabajo y registre la reestructuración con el administrador de Workfront y Adobe. No suponga que un movimiento de contenido también migra registros de planificación vinculados. |
| Assets y experiencias | Compruebe el acceso al proyecto de destino y a los recursos de marca y planificación necesarios. Compruebe el contenido y sus metadatos después de cualquier movimiento admitido. |
| Plantillas | Compruebe la disponibilidad en el flujo de trabajo de creación previsto. No suponga que al mover una experiencia también se mueve su plantilla o se cambia el uso compartido de plantillas. |
| Borradores | Los borradores existentes en el lienzo de Adobe Express se conservan durante la migración del almacenamiento y pueden necesitar la asignación de proyectos. Los borradores existentes de experiencias creadas con plantillas de HTML no se conservan y ya no están disponibles después de la migración de almacenamiento. |
| Cuentas conectadas | Compruebe las cuentas conectadas asignadas al proyecto o disponibles en [!DNL GenStudio for Performance Marketing]. [Las asignaciones de cuenta conectadas](work-with-projects.md#connected-accounts-across-projects) se aplican tanto a Insights como a Activate. No dé por hecho que al mover contenido se transfiere el acceso a la cuenta conectada o el historial de informes. |

### Comprobar un movimiento propuesto

Antes de mover una marca o contenido, registre su ubicación actual y el destino deseado. Confirme el método admitido con el administrador o con el equipo de la cuenta de Adobe.

Compruebe que:

* El proyecto de destino existe y los usuarios y grupos deseados pueden acceder a él.
* La persona que realiza la operación tiene los permisos necesarios para ese tipo de objeto.
* Las marcas, plantillas, productos, personalidades y registros de campaña requeridos están disponibles para los usuarios deseados.
* Los propietarios han identificado borradores y experiencias dependientes.
* Se comprenden los efectos de la operación admitida en el uso compartido, las referencias, los metadatos y las marcas de tiempo.
* Ha acordado un enfoque de recuperación antes de cambiar recursos importantes.

Comience con un conjunto pequeño y representativo y valide antes de continuar. No dé por hecho que un movimiento en masa admite todos los tipos de objeto, conserva todas las dependencias o siempre se puede invertir. Una campaña y sus recursos relacionados no son necesariamente una sola unidad móvil.

### Ayudar a los usuarios con borradores existentes

Indique a los propietarios de los borradores retenidos en el lienzo de Adobe Express qué proyecto elegir para cada equipo o campaña. Si un borrador retenido aparece como **[!UICONTROL Sin asignar]** en **[!UICONTROL Recientes]**, su propietario debe seguir [Asignar un borrador existente a un proyecto](work-with-projects.md#assign-an-existing-draft-to-a-project).

Los borradores existentes de experiencias creadas con plantillas de HTML no se conservan y ya no están disponibles después de la migración de almacenamiento. El procedimiento de asignación no se aplica a esos borradores.

Pida a los propietarios que comprueben el proyecto llamado en el cuadro de diálogo de asignación antes de confirmarlo. Coordine cualquier cambio en la disponibilidad de la marca con los propietarios de los borradores en vuelo.

## Validación de acceso y flujos de trabajo

Valide la configuración inicial basada en Adobe y cada reorganización posterior basada en el cliente con respecto al diseño de acceso deseado.

1. Confirme que los usuarios representativos pueden iniciar sesión y ver los proyectos que necesitan.
1. Compruebe que los usuarios no puedan acceder a los proyectos que estén fuera del ámbito deseado.
1. Compruebe que los usuarios pueden examinar las marcas publicadas en los proyectos a los que están invitados, sin exponer las marcas de proyectos inaccesibles.
1. Compruebe que las referencias de marca requeridas se añadan a los proyectos de destino deseados.
1. Confirme que los usuarios pueden encontrar el contenido, las plantillas y los recursos de planificación esperados.
1. Pruebe la creación de contenido, abriendo un borrador retenido en el lienzo de Adobe Express, solicitando una revisión y guardando el contenido aprobado.
1. Pruebe una activación representativa y las vistas [!DNL Insights] disponibles con ámbito de proyecto con cuentas conectadas asignadas al proyecto o disponibles en [!DNL GenStudio for Performance Marketing].
1. Compare recuentos de recursos, metadatos, vínculos y acceso con el inventario, según corresponda.
1. Confirme que los recursos y los usuarios que quedan en el proyecto predeterminado son intencionales.

Compruebe las dos tareas que los usuarios deben poder realizar y las tareas que no deben poder realizar. Registre los problemas de acceso antes de ampliar la migración a más equipos.

## Obtener ayuda

Póngase en contacto con el equipo de su cuenta de Adobe para ver las preguntas de configuración inicial, las operaciones no admitidas o los recursos que faltan después de la transición. Incluya el proyecto, el tipo de recurso y el flujo de trabajo afectados.

Los usuarios que no puedan acceder a un proyecto requerido deben ponerse en contacto con el administrador de su organización. Un administrador debe comprobar el aprovisionamiento de productos y la pertenencia a proyectos antes de cambiar o volver a crear contenido.
