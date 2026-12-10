---
title: Roles y permisos de usuarios de Adobe GenStudio for Performance Marketing
description: Obtenga información sobre las funciones de usuario y los permisos de GenStudio for Performance Marketing.
level: Beginner
feature: Generative AI, Guidelines
role: Admin
exl-id: 33ebcf9c-e5f8-4011-b449-5f73d151f221
TQID: https://experienceleague.adobe.com/H1MbYm5RniRbZBous-F4nBi-2h5RD1AG4IgydlP22-c
product_v2:
  - id: c4f2e613-b6a1-4be6-b2fc-6021190d498d
    internal-label: GenStudio for Performance Marketing
feature_v2:
  - id: bffd9bc2-7f41-4bf6-9f08-f14cbd37afd7
    internal-label: Campaigns
  - id: c7c3a4ab-6b96-4f2f-8931-4d2b360c3d12
    internal-label: Generative AI
  - id: c95c94c1-727b-457a-9184-a4dda4c95ab2
    internal-label: Insights
  - id: cd5564d5-2a4e-4a5a-8064-57a804f6fd3a
    internal-label: Create
  - id: f71bd2fc-e9ca-4cb6-8088-82e250211e32
    internal-label: Guidelines
subfeature_v2:
  - id: a98e0185-3180-4e8c-8f31-f72af4cc21a2
    internal-label: Assets
  - id: e3878dde-4b87-4290-9e81-ed7ee6eb83fe
    internal-label: Experiences
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 4341ae8f03a44401315cc3935571ee46699db4c0
workflow-type: tm+mt
source-wordcount: '1366'
ht-degree: 8%
---
# Funciones de usuario y permisos

La creación e implementación de campañas de marketing modernas requieren la colaboración entre partes interesadas con diversas responsabilidades y conjuntos de habilidades. _Las funciones de usuario_ controlan el acceso de las partes interesadas a las numerosas funcionalidades de GenStudio for Performance Marketing. La función de usuario asignada determina las tareas que puede realizar con esta plataforma. Un administrador del sistema de Adobe le asigna una función en el perfil de producto de GenStudio en Adobe Admin Console. El correo electrónico de bienvenida identifica su función asignada.

>[!NOTE]
>
>Las descripciones administrativas y las tablas de permisos predeterminadas de esta página describen organizaciones sin control de acceso basado en proyectos. Para las organizaciones habilitadas, revise también [Contexto del proyecto y acceso](#project-access). No utilice las descripciones heredadas como modelo de autorización completo con ámbito de proyecto.

>[!NOTE]
>
>Antes de aprovisionar usuarios en estas funciones, se debe designar un administrador del sistema de Adobe en Adobe Admin Console para que realice tareas de configuración únicas. Esta función de administrador de Adobe solo funciona en el contexto de Adobe Admin Console. No tiene función en la interfaz de la plataforma GenStudio for Performance Marketing. Un administrador del sistema de Adobe que necesite derechos de administrador del sistema debe aprovisionarse como administrador del sistema de GenStudio en Adobe Admin Console. Consulte [Aprovisionar GenStudio for Performance Marketing](product-provisioning.md).

## Administrador del sistema de Adobe frente a administrador del sistema de GenStudio

Estos títulos de funciones de usuario pueden parecer similares, pero identifican funciones únicas que proporcionan autorizaciones en entornos diferentes.

**Los administradores del sistema de Adobe** tienen privilegios de usuario avanzado en Adobe Admin Console y realizan todas las tareas de administración de usuarios, como agregar o eliminar usuarios. Esta función de administrador del sistema no proporciona privilegios en la aplicación de GenStudio for Performance Marketing, lo que explica por qué los administradores del sistema de Adobe no necesitan una licencia para GenStudio. Los administradores del sistema de Adobe suelen utilizar Admin Console para agregar y eliminar cuentas de usuario de implementaciones de GenStudio y asignar o quitar derechos o permisos de usuarios individuales o grupos de usuarios.

**Los administradores del sistema de GenStudio** son usuarios avanzados dentro de GenStudio for Performance Marketing, pero no tienen permiso para realizar tareas en Adobe Admin Console. Esta función de administrador del sistema requiere una licencia de producto de GenStudio y corresponde a un usuario avanzado en la [descripción del producto de Adobe GenStudio for Performance Marketing](https://helpx.adobe.com/es/legal/product-descriptions/adobe-genstudio-for-performance-marketing---product-description.html). Los administradores del sistema de GenStudio tienen derecho total a las funciones de GenStudio for Performance Marketing, incluidas [!DNL Brands], [!DNL Persona] y [!DNL Product], creación, eliminación, actualización y publicación. [Descripción del producto Adobe GenStudio for Performance Marketing](https://helpx.adobe.com/es/legal/product-descriptions/adobe-genstudio-for-performance-marketing---product-description.html) explica cómo se relacionan las funciones de usuario de GenStudio con las licencias de productos.

Consulte [Funciones administrativas](https://helpx.adobe.com/es/enterprise/using/admin-roles.html#enterprise) en la _Guía de administración de empresas y equipos_.

## Derechos

_Derechos_ conceden permiso para realizar tareas específicas y acceder a recursos protegidos. Los derechos o permisos se definen en la función de usuario dentro del perfil del producto y los usuarios reciben estos derechos cuando se les asigna esa función.

>[!IMPORTANT]
>
>No agregue perfiles de producto nuevos ni edite ni elimine los existentes. Modificar los perfiles de producto predeterminados puede afectar gravemente a la implementación de GenStudio for Performance Marketing.

## Funciones de los usuarios

Existen tres tipos de funciones de usuario de GenStudio for Performance Marketing que admiten esta diversidad de funciones organizativas. Los derechos se adaptan a cada uno de estos tipos de usuarios y respaldan las responsabilidades de cada usuario en la organización de marketing. Estos tres tipos de funciones de usuario son:

* **editores de GenStudio** usan [!DNL GenStudio for Performance Marketing] para crear recursos de campañas de marketing, solicitar revisión y aprobación de contenido y publicar borradores aprobados de este contenido. En organizaciones con control de acceso basado en proyectos, guardar un recurso en [!DNL Content] no lo pone a disposición de todos los usuarios de la organización. Los editores son usuarios avanzados en [!DNL GenStudio for Performance Marketing].

* **Los colaboradores de GenStudio** son la gama más amplia de usuarios de GenStudio for Performance Marketing. Los colaboradores pueden ver y aprobar contenido, y son una parte esencial del flujo de trabajo, que garantiza que el contenido que genere coincida con las necesidades y los estándares de su organización. Los colaboradores de GenStudio son _usuarios colaboradores_ en GenStudio for Performance Marketing.

* **Administradores del sistema de GenStudio** tienen el conjunto más amplio de derechos o permisos dentro de GenStudio for Performance Marketing. Los administradores de sistemas realizan la tarea de incorporación esencial de establecer las barreras fundamentales para la creación y la implementación de recursos de la campaña. Los administradores del sistema implementan estas protecciones cargando información específica de la marca y de la organización, como [directrices de marca](./guidelines/overview.md). Los administradores del sistema tienen permiso para crear y publicar [!DNL Brands], pero no tienen privilegios de administración de usuarios. Los administradores de sistemas de GenStudio son usuarios avanzados en GenStudio for Performance Marketing.

### Editores de GenStudio

_Los editores_, o los creadores de contenido, utilizan las directrices de marca y los recursos de campaña para crear recursos y experiencias de marketing. La función de producto no concede permisos de creación o publicación de marcas. [!DNL GenStudio for Performance Marketing] admite la creación rápida de cientos de fragmentos de contenido. Estos usuarios pueden generar fragmentos de contenido o experiencias completas que organicen contenido aprobado para campañas de marketing específicas.

Los editores interactúan con las tecnologías de IA generativa de GenStudio for Performance Marketing mediante _mensajes_. El cajón de mensajes del lienzo proporciona herramientas para colocar mensajes en el contexto de las directrices de una campaña específica. Como resultado, la calidad y el éxito del contenido generado dependen parcialmente de la calidad de las directrices de marca que su organización ha cargado y de la especificidad del mensaje. Consulte [Escribir mensajes efectivos](effective-prompts.md).

La siguiente tabla muestra los permisos de editor predeterminados:

| Función | Crear | Actualizar | Eliminar | Ver |
|-----------|----------------|----------------|----------------|----------------|
| [!DNL Brands] | no | no | no | sí |
| [!DNL Campaigns] | sí | sí | sí | sí |
| [!DNL Content] | sí | sí | sí | sí |
| [!DNL Create] | sí | sí | sí | sí |
| [!DNL Insights] | solo puede configurar conectores |    |     | sí |
| [!DNL Personas] | sí | sí | sí | sí |
| [!DNL Products] | sí | sí | sí | sí |
| [!DNL Reviews and approvals] | sí | sí | sí | sí |
| [!DNL Templates] | no | no | no | sí |

En organizaciones sin control de acceso basado en proyectos, los administradores del sistema de GenStudio pueden dar permiso a los editores para editar y eliminar un(a) [!DNL Brand].

### Colaboradores de GenStudio

_Los colaboradores_ pueden ver los recursos en GenStudio for Performance Marketing, pero no crearlos, editarlos o eliminarlos. Por ejemplo, los colaboradores ven el mensaje &quot;*No tiene acceso a este contenido*&quot; cuando intentan obtener acceso a [[!DNL Create]](/help/user-guide/create/overview.md).

Los colaboradores incluyen partes interesadas que son esenciales para el éxito del proceso de revisión y aprobación del contenido, pero que no necesitan crear ni editar contenido directamente. Los expertos legales y los gerentes de creativos son ejemplos de colaboradores potenciales. Los colaboradores de GenStudio for Performance Marketing pueden tener permiso para crear y ver recursos en otros productos de Creative Cloud.

En la tabla siguiente se muestran los permisos de colaborador predeterminados:

| Función | Crear | Actualizar | Eliminar | Ver |
|-----------|----------------|----------------|----------------|----------------|
| [!DNL Brands] | no | no | no | sí |
| [!DNL Campaigns] | sí | sí | sí | sí |
| [!DNL Content] | no | no | no | sí |
| [!DNL Create] | no | no | no | sí |
| [!DNL Insights] | no | no | no | sí |
| [!DNL Personas] | sí | sí | sí | sí |
| [!DNL Products] | sí | sí | sí | sí |
| [!DNL Reviews and approvals] | no | no | no | sí |
| [!DNL Templates] | no | no | no | sí |

### administradores del sistema de GenStudio

_Administradores del sistema de GenStudio_ tienen el conjunto más potente de permisos dentro de GenStudio for Performance Marketing. Estos usuarios avanzados realizan la tarea de incorporación esencial de establecer las barreras fundamentales para la creación y la implementación de recursos de la campaña. Los administradores del sistema implementan estas protecciones cargando información específica de la marca y de la organización, como [directrices de marca](./guidelines/overview.md). Los administradores del sistema tienen permiso para crear y publicar [!DNL Brands], pero no tienen privilegios de administración de usuarios.

En la tabla siguiente se muestran los permisos predeterminados del administrador del sistema:

| Función | Crear | Actualizar | Eliminar | Ver |
|-----------|----------------|----------------|----------------|----------------|
| [!DNL Brands] | sí | sí | sí | sí |
| [!DNL Campaigns] | sí | sí | sí | sí |
| [!DNL Content] | sí | sí | sí | sí |
| [!DNL Insights] | sí | sí | sí | sí |
| [!DNL Personas] | sí | sí | sí | sí |
| [!DNL Products] | sí | sí | sí | sí |
| [!DNL Reviews and approvals] | sí | sí | sí | sí |
| [!DNL Templates] | sí | sí | sí | sí |

Los administradores del sistema también pueden cargar plantillas.

Consulte [Introducción a Adobe GenStudio for Performance Marketing](get-started.md) para obtener una descripción general de las tareas de configuración preliminares.

## Contexto y acceso del proyecto {#project-access}

Para las organizaciones con el control de acceso basado en proyectos habilitado, distinga la función del producto del acceso a un proyecto o a un elemento en particular. La función producto describe las capacidades del producto; el acceso a proyectos y elementos proporciona el contexto para el trabajo que puede realizar. No utilice las tablas predeterminadas anteriores como una descripción completa de los permisos de ámbito de proyecto.

Revise estos conceptos de acceso distintos con el administrador:

| Concepto | Qué comprobar |
| --- | --- |
| Derechos de producto | Indica si el usuario tiene acceso a [!DNL GenStudio for Performance Marketing]. |
| Función del producto | La función Administrador del sistema, Editor o Colaborador del usuario. |
| Acceso y función del proyecto | Los proyectos a los que el usuario puede acceder y los permisos que pretende en cada proyecto. |
| Acceso a elementos | Acceso al recurso en particular necesario para la tarea. |

Los administradores del sistema pueden crear y publicar directrices de marca en cualquier proyecto al que tengan acceso. Los usuarios pueden ver las marcas publicadas en todos los proyectos a los que están invitados. Esto no hace que las marcas estén disponibles para los usuarios que no están en esos proyectos.

Si un proyecto, elemento o tarea no está disponible, pídale al administrador que compruebe el acceso aplicable. Consulte [Trabajar con proyectos](work-with-projects.md) para obtener instrucciones diarias y [Migrar al control de acceso basado en proyectos](migrate-project-access-control.md) para la preparación del administrador.
