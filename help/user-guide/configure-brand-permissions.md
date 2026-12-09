---
title: Configurar permisos de marca
description: Obtenga información acerca de la asignación de derechos para creadores y editores de GenStudio for Performance Marketing [!DNL Brand].
level: Intermediate
feature: Brand Personalization, Generative AI
exl-id: fc33ecd3-4403-4045-87af-012a0377226c
TQID: 'https://experienceleague.adobe.com/13RaDoLWSm8KjpzgsMkxAUOULez15KTUj6xF3QSb3vE'
product_v2:
  - id: c4f2e613-b6a1-4be6-b2fc-6021190d498d
    internal-label: GenStudio for Performance Marketing
feature_v2:
  - id: c7c3a4ab-6b96-4f2f-8931-4d2b360c3d12
    internal-label: Generative AI
  - id: cd5564d5-2a4e-4a5a-8064-57a804f6fd3a
    internal-label: Create
  - id: f71bd2fc-e9ca-4cb6-8088-82e250211e32
    internal-label: Guidelines
subfeature_v2:
  - id: fee2c7a9-112e-463c-b451-44aaecaa6966
    internal-label: Brand personalization
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 4341ae8f03a44401315cc3935571ee46699db4c0
workflow-type: tm+mt
source-wordcount: '801'
ht-degree: 4%
---
# Asignar permisos de [!DNL Brand]

>[!IMPORTANT]
>
>Este procedimiento y su vídeo están obsoletos para organizaciones con control de acceso basado en proyectos. Los pasos de configuración independientes de permisos de marca que se indican a continuación ya no son necesarios para ese modelo.

Con el control de acceso basado en proyectos en [!DNL GenStudio for Performance Marketing], los administradores del sistema pueden crear y publicar directrices de marca en cualquier proyecto al que tengan acceso. Los usuarios pueden ver las marcas publicadas en todos los proyectos a los que están invitados.

Use [roles de usuario y permisos](user-roles.md#project-access), [Trabajar con proyectos](work-with-projects.md) y [Marcas](guidelines/brands.md) para obtener orientación actual basada en proyectos. Para ver la transición de una organización existente, consulte [Migrar al control de acceso basado en proyectos](migrate-project-access-control.md).

Los pasos restantes describen la configuración heredada antes del control de acceso basado en proyectos. No los utilice para una organización habilitada. Si su organización no ha realizado la transición, confirme la configuración aplicable con el equipo de la cuenta de Adobe.

Añadir usuarios y grupos de usuarios son tareas básicas comunes a todos los productos de Adobe con autorizaciones que se administran mediante Admin Console. Consulte [Usuarios de Adobe Admin Console](https://helpx.adobe.com/es/enterprise/using/users.html) en la _Guía de administración de equipos y empresas_ para obtener una descripción general de la administración de usuarios y los procedimientos para agregar usuarios y grupos de usuarios.

El vídeo obsoleto ya no está incrustado aquí. En su lugar, utilice la guía basada en proyectos vinculada.

## Paso 1: Crear un grupo de usuarios

**Para crear un grupo de usuarios**:

1. Inicie sesión en Admin Console y vaya a **[!UICONTROL Usuarios]** > **[!UICONTROL Grupos de usuarios]**.

1. Haga clic en **[!UICONTROL Nuevo grupo de usuarios]**. Se abre la ventana emergente _Crear un nuevo grupo de usuarios_.

1. Agregue un nombre de grupo de usuarios informativo al campo **[!UICONTROL Nombre de grupo de usuarios]** para identificar el propósito del nuevo grupo. Por ejemplo, &quot;Administradores de marca&quot;.

1. Opcionalmente, añada una descripción del grupo y su propósito.

1. Haga clic en **[!UICONTROL Guardar]**. Admin Console abre la ventana emergente _Nuevo grupo_ con el nombre del grupo recién creado.

Consulte [Administrar grupos de usuarios](https://helpx.adobe.com/es/enterprise/using/user-groups.html) en la _Guía de administración de empresas y equipos_.

## Paso 2: Asignar un perfil de administrador del sistema de GenStudio al grupo de usuarios

Una vez que haya creado un nuevo grupo de usuarios y agregado usuarios, puede asignar el perfil **Adobe GenStudio system manager** a este grupo. La asignación de derechos asociada al perfil asignado otorga a todos los usuarios de este grupo de GenStudio [!DNL Brands] permisos (crear, actualizar y eliminar marcas).

**Para asignar un perfil al grupo de usuarios**:

1. Vaya al grupo de usuarios recién creado y haga clic en la ficha _Perfiles de producto asignados_.

1. En la ficha _Perfiles de producto asignados_, haga clic en **[!UICONTROL Asignar perfil]**. Se abre la ventana emergente _Asignar productos y perfiles_.

1. Select `Adobe GenStudio` de la lista de _productos de Select_.

1. Haga clic en **[!UICONTROL Aplicar]**. Se abre la ventana emergente _perfiles de producto de Select_, que muestra los perfiles de producto asociados con Adobe GenStudio.

1. Seleccionar `Adobe GenStudio system manager`.

1. Haga clic en **[!UICONTROL Aplicar]**. Se abre la ventana emergente _Asignar productos y perfiles_, que muestra el perfil de producto para el grupo de usuarios recién creado.

1. Haga clic en **[!UICONTROL Guardar]**.

Consulte [Asignar perfiles de producto a grupos de usuarios](https://helpx.adobe.com/es/enterprise/using/user-groups.html) en la _Guía de administración de empresas y equipos_.

## Paso 3: Agregar usuarios al grupo de usuarios

Para asignar a los usuarios el permiso para crear, editar y publicar [!DNL Brands], agréguelos al grupo de usuarios recién creado.

>[!NOTE]
>
>Debe agregar al menos un usuario a este grupo de usuarios antes de agregar el grupo a su proyecto.

**Para agregar usuarios al grupo de usuarios**:

1. En _Admin Console_, vaya a **[!UICONTROL Usuarios]** > **[!UICONTROL Grupos de usuarios]**.

1. Select es el nombre del grupo de usuarios que creó anteriormente. Se abre la ventana emergente _Agregar usuarios a este grupo de usuarios_.

1. Agregue un usuario nuevo o existente por nombre de usuario o dirección de correo electrónico. Cuando introduce un nombre o una dirección de correo electrónico para un usuario existente, este campo se rellena automáticamente con nombres coincidentes para usuarios conocidos que pertenecen a esta organización de IMS. Obtenga información acerca de la administración de grupos de usuarios en [Administrar grupos de usuarios](https://helpx.adobe.com/es/enterprise/using/user-groups.html) en la _Guía de administración de empresas y equipos_.

A los usuarios se les conceden los permisos de creación, edición y publicación de [!DNL Brand] de los administradores del sistema de Adobe GenStudio cuando se agregan al grupo. Los usuarios también reciben una invitación automatizada por correo electrónico para editar el proyecto de Adobe GenStudio for Performance Marketing [!DNL Brands].

## Paso 4: Crear un proyecto [!DNL Brands]

Un _proyecto_ proporciona una ubicación de almacenamiento donde determinados usuarios pueden guardar recursos, en este caso, [!DNL Brands] recursos.

**Para crear un proyecto [!DNL Brands] desde la ficha _Almacenamiento_**:

1. Vaya a la ficha _Almacenamiento_ en Admin Console.

1. Haga clic en **[!UICONTROL Proyectos]** en la navegación lateral. Se abre la pestaña _Proyectos_.

1. Haga clic en **[!UICONTROL Crear proyecto]**. Se abre la ventana emergente _Nuevo proyecto_.

1. Escriba `Adobe GenStudio Brands` en el campo de nombre de proyecto. Escriba este nombre de proyecto exactamente como se muestra aquí. No incluya espacios adicionales ni cambie las mayúsculas y minúsculas de las letras.

1. Haga clic en **[!UICONTROL Crear]**. Se abre la ventana emergente _Invitar al proyecto_.

Consulte [Administrar proyectos](https://helpx.adobe.com/es/enterprise/using/projects-in-business-storage.html) en la _Guía de administración de empresas y equipos_.

## Paso 5: Invitar al grupo de usuarios al proyecto

Ya está listo para agregar el grupo de usuarios que acaba de crear al proyecto `Adobe GenStudio [!DNL Brands]`.

**Para invitar al grupo de usuarios al proyecto recién creado**:

1. En la ventana emergente _Invitar al proyecto_, agregue el grupo de usuarios que acaba de crear a este proyecto.

1. Elija la opción de permisos **Puede editar**.

1. Haga clic en **[!UICONTROL Invitar]**.
