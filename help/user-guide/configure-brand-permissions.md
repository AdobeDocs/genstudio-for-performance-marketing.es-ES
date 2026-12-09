---
title: Configurar permisos de marca
description: Obtenga información sobre cómo configurar el acceso al Editor de proyectos y el perfil de producto de System Manager para que los usuarios puedan crear, editar y publicar marcas en los proyectos deseados.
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
source-git-commit: a0d4a8acdaa8d6af9530ef03e8121a92627ef831
workflow-type: tm+mt
source-wordcount: '776'
ht-degree: 3%
---
# Asignar permisos de [!DNL Brand]

Con el control de acceso basado en el proyecto en [!DNL GenStudio for Performance Marketing], un proyecto puede contener una o más marcas. Los usuarios que cumplan ambos requisitos a continuación pueden crear marcas en cualquier proyecto al que estén invitados como editores. No se requiere un proyecto independiente denominado `Adobe GenStudio Brands`.

Para crear, editar y publicar marcas en un proyecto, un usuario necesita lo siguiente:

* Una invitación al proyecto con el permiso de proyecto **[!UICONTROL Editor]**.
* Pertenencia a un grupo de usuarios asignado al perfil de producto **[!UICONTROL Adobe GenStudio system manager]**.

El perfil de producto y el permiso de proyecto tienen diferentes propósitos. La asignación del perfil de producto de System Manager no sustituye la invitación al usuario o a su grupo al proyecto previsto como editor.

>[!NOTE]
>
>Esta guía se aplica a las organizaciones con el control de acceso basado en proyectos habilitado. Si su organización no ha realizado la transición, confirme la configuración aplicable con el equipo de la cuenta de Adobe.

Un administrador del sistema de Adobe administra grupos de usuarios y perfiles de productos en [Adobe Admin Console](https://helpx.adobe.com/es/enterprise/using/admin-console.html#Overview). Siga los pasos a continuación para preparar un grupo y dar a sus miembros acceso al proyecto donde administrarán las marcas.

## Paso 1: Crear un grupo de usuarios

Utilice un grupo de usuarios existente para los administradores de marca o cree uno para las personas que necesitan el mismo perfil de producto y acceso al proyecto.

**Para crear un grupo de usuarios**:

1. Inicie sesión en Admin Console y vaya a **[!UICONTROL Usuarios]** > **[!UICONTROL Grupos de usuarios]**.

1. Haga clic en **[!UICONTROL Nuevo grupo de usuarios]**. Se abre la ventana emergente _Crear un nuevo grupo de usuarios_.

1. Agregue un nombre de grupo de usuarios informativo al campo **[!UICONTROL Nombre de grupo de usuarios]** para identificar el propósito del nuevo grupo. Por ejemplo, `Brand managers`.

1. Opcionalmente, añada una descripción del grupo y su propósito.

1. Haga clic en **[!UICONTROL Guardar]**. Admin Console abre la ventana emergente _Nuevo grupo_ con el nombre del grupo recién creado.

Consulte [Administrar grupos de usuarios](https://helpx.adobe.com/es/enterprise/using/user-groups.html) en la _Guía de administración de empresas y equipos_.

## Paso 2: Asignar el perfil de producto al grupo de usuarios {#step-2-assign-a-genstudio-system-manager-profile-to-the-user-group}

Asigne el perfil de producto **[!UICONTROL Adobe GenStudio system manager]** al grupo de usuarios. Los miembros también necesitan acceso de Editor al proyecto deseado para poder crear, editar y publicar marcas allí.

**Para asignar un perfil al grupo de usuarios**:

1. Vaya al grupo de usuarios y seleccione la pestaña **[!UICONTROL Perfiles de producto asignados]**.

1. Select **[!UICONTROL Asignar perfil]**. Se abre la ventana emergente **[!UICONTROL Asignar productos y perfiles]**.

1. Select **[!UICONTROL Adobe GenStudio]** de la lista de **[!UICONTROL productos de Select]**.

1. Seleccione **[!UICONTROL Aplicar]**. Se abre la ventana emergente **[!UICONTROL perfiles de producto de Select]**.

1. Select **[!UICONTROL administrador del sistema de Adobe GenStudio]**.

1. Seleccione **[!UICONTROL Aplicar]**. La ventana emergente **[!UICONTROL Asignar productos y perfiles]** muestra el perfil de producto seleccionado.

1. Haga clic en **[!UICONTROL Guardar]**.

Consulte [Asignar perfiles de producto a grupos de usuarios](https://helpx.adobe.com/es/enterprise/using/user-groups.html) en la _Guía de administración de empresas y equipos_.

## Paso 3: Agregar usuarios al grupo de usuarios

Agregue los usuarios que administrarán las marcas al grupo con el perfil de producto de System Manager. La pertenencia al grupo proporciona el perfil de producto; el acceso al proyecto se configura por separado.

**Para agregar usuarios al grupo de usuarios**:

1. En _Admin Console_, vaya a **[!UICONTROL Usuarios]** > **[!UICONTROL Grupos de usuarios]**.

1. Select especifica el nombre del grupo de usuarios. Se abre la ventana emergente _Agregar usuarios a este grupo de usuarios_.

1. Agregue un usuario nuevo o existente por nombre de usuario o dirección de correo electrónico. Cuando se introduce un nombre o una dirección de correo electrónico para un usuario existente, este campo se rellena automáticamente con nombres coincidentes para usuarios conocidos que pertenecen a esta organización de Adobe. Obtenga información acerca de la administración de grupos de usuarios en [Administrar grupos de usuarios](https://helpx.adobe.com/es/enterprise/using/user-groups.html) en la _Guía de administración de empresas y equipos_.

Añadir usuarios al grupo no reemplaza la invitación del proyecto del paso 5.

## Paso 4: Elegir el proyecto {#step-4-create-a-brands-project}

Elija el proyecto que contendrá las marcas. Utilice un proyecto existente o cree un proyecto para el trabajo de su equipo si es necesario. No se requiere un nombre de proyecto específico.

Consulte [Administrar proyectos](https://helpx.adobe.com/es/enterprise/using/projects-in-business-storage.html) en la _Guía de administración de empresas y equipos_.

## Paso 5: Invitar al grupo de usuarios al proyecto

Invite al grupo con el perfil de producto de System Manager al proyecto donde sus miembros crearán, editarán y publicarán marcas. También puede invitar a miembros individuales del grupo al proyecto como editores.

**Para invitar al grupo de usuarios al proyecto**:

1. Abra el cuadro de diálogo **[!UICONTROL Invitar a personas]** del proyecto deseado.

1. Agregar el grupo de usuarios con el perfil de producto de System Manager.

1. Select **[!UICONTROL Editor]** como permiso de proyecto.

1. Select **[!UICONTROL Invitar como editor]**.

Confirme que los usuarios deseados pertenecen al grupo y que tienen acceso de editor al proyecto correcto. Luego pueden seleccionar ese proyecto en [!DNL GenStudio for Performance Marketing] para crear, editar y publicar marcas.

Consulte [Trabajar con proyectos](work-with-projects.md) para la selección de proyectos, [Marcas](guidelines/brands.md) para obtener orientación de marca y [Funciones de usuario y permisos](user-roles.md#project-access) para la distinción entre funciones de productos y acceso a proyectos.
