---
title: Aprovisionar Adobe GenStudio for Performance Marketing
description: Obtenga información sobre el aprovisionamiento del producto GenStudio for Performance Marketing.
level: Beginner
feature: Generative AI
role: Admin
exl-id: 7a9f8de1-79e7-455c-ae0f-e7646febc483
TQID: https://experienceleague.adobe.com/cAOdJx0J4GtlITBp0dd-gJqDwM55ynoZNfN2eYWd5SI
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
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: 4341ae8f03a44401315cc3935571ee46699db4c0
workflow-type: tm+mt
source-wordcount: '595'
ht-degree: 1%
---
# Aprovisionar Adobe GenStudio for Performance Marketing

Un administrador del sistema de Adobe realiza tareas de aprovisionamiento iniciales en [Adobe Admin Console](https://helpx.adobe.com/es/enterprise/using/admin-console.html#Overview). Desde Admin Console, un administrador del sistema de Adobe puede acceder al perfil de producto de GenStudio y asignar las licencias de producto disponibles a los usuarios.

>[!NOTE]
>
>Solo los administradores del sistema de Adobe pueden implementar tareas de habilitación que requieran acceso a Adobe Admin Console.

>[!IMPORTANT]
>
>No agregue perfiles de producto nuevos ni edite ni elimine los existentes. Modificar los perfiles de producto predeterminados puede afectar gravemente a la implementación de GenStudio for Performance Marketing.

## Paso 1: Acceso al perfil de producto en Adobe Admin Console

Dentro de Admin Console, el perfil de producto define reglas y perfiles de usuario únicos para la creación y administración de marcas y campañas dentro de GenStudio for Performance Marketing.

**Para tener acceso al perfil de producto de GenStudio**

1. Haga clic en el vínculo **Introducción** del correo electrónico de bienvenida para ir a [Adobe Admin Console](https://helpx.adobe.com/es/enterprise/using/admin-console.html#Overview).

1. Inicie sesión en Admin Console con su Adobe ID.

   Una vez que inicie sesión correctamente, verá la ficha _Información general_ de Adobe Admin Console.

1. Vaya a la ficha _Productos_. Esta pestaña muestra todos los productos de Adobe que ha adquirido su organización.

1. Select **[!UICONTROL GenStudio]** de la lista de productos. La consola muestra el perfil de producto de GenStudio, que contiene información clave sobre las licencias de productos que ha adquirido su organización. También proporciona opciones para administrar estas licencias.

Ya está listo para asignar licencias a usuarios (de aprovisionamiento) de GenStudio for Performance Marketing. Si ha iniciado sesión en la organización incorrecta, cambie a la organización correcta antes de intentar asignar derechos a los usuarios. Para cambiar tu organización, haz clic en el nombre de la organización en la esquina superior derecha y elige la organización **GenStudio**.

## Paso 2: Aprovisionar usuarios

El aprovisionamiento de usuarios en Admin Console es el proceso de asignación de licencias de producto a los usuarios. Estos usuarios deben pertenecer a la organización de IMS especificada en el perfil del producto. Puede aprovisionar usuarios a su organización de GenStudio for Performance Marketing del mismo modo que aprovisiona usuarios a otros productos de Adobe. Puede agregar usuarios manualmente o importar usuarios de forma masiva.

>[!TIP]
>
>Asigne sus derechos de administrador del sistema de GenStudio para realizar tareas de administración del sistema en GenStudio for Performance Marketing.

**Requisitos previos**:

Prepare el aprovisionamiento identificando primero la información básica:

* Nombre y apellidos
* Dirección de correo electrónico corporativa
* Tipo de derechos para asignar usuarios

Consulte [Funciones de usuario y permisos](user-roles.md) para obtener instrucciones sobre cómo asignar funciones de usuario de GenStudio for Performance Marketing.

Puede agregar usuarios individualmente o importar información de la cuenta de varios usuarios:

* [Administrar usuarios individualmente](https://helpx.adobe.com/es/enterprise/using/manage-users-individually.html#add-users)

* [Administración de varios usuarios/carga masiva de CSV](https://helpx.adobe.com/es/enterprise/using/bulk-upload-users.html)

Una vez que incorpore usuarios al GenStudio for Performance Marketing de su organización, un administrador del sistema de GenStudio puede [configurar las directrices de marca y medios de su organización](get-started.md).

## Control de acceso basado en proyectos

Para las organizaciones que realizan la transición al control de acceso basado en el proyecto, coordine la configuración del proyecto y las comprobaciones de acceso con el equipo de la cuenta de Adobe. El aprovisionamiento de productos es solo una parte de la preparación de su organización para el trabajo basado en proyectos.

Consulte [Migrar al control de acceso basado en proyectos](migrate-project-access-control.md) para la preparación del administrador y [Trabajar con proyectos](work-with-projects.md) para la selección diaria de proyectos. Continúe utilizando los perfiles de producto estándar descritos anteriormente.

Al revisar un grupo de usuarios en Admin Console, use **[!UICONTROL Perfiles de productos asignados]** para comprobar su asignación de perfiles. Este ejemplo muestra un perfil de producto de los colaboradores asignado al grupo de colaboradores del proyecto A. Un nombre de grupo no puede sustituir a la comprobación de sus asignaciones reales.

![Ficha de perfiles de producto asignados a colaboradores del proyecto A que muestran el perfil de colaboradores de Adobe GenStudio](/help/assets/project-access-group-product-profile.png){width="700" zoomable="yes"}
