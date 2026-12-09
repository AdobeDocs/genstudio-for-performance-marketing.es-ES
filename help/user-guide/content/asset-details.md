---
title: Detalles del recurso
description: Adobe GenStudio for Performance Marketing almacena contenido aprobado con metadatos enriquecidos para permitir búsquedas y realizar un seguimiento del rendimiento.
feature: Generative AI, Content Attributes, Content Management
exl-id: 2be5cfee-f315-4ad6-8cf0-a8d3929b9ba3
TQID: 'https://experienceleague.adobe.com/Hm7qcrP6VcXf6IqZ2pYybduNyjjV8kdWj571gcRpglI'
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
  - id: f321b88b-6bb7-49cc-a16a-ae2b665ebd32
    internal-label: Content attributes
  - id: f71bd2fc-e9ca-4cb6-8088-82e250211e32
    internal-label: Guidelines
  - id: c5a86ad9-9158-4ab1-a7ea-9e29985087b8
    internal-label: Content lifecycle
subfeature_v2:
  - id: a8b28c00-da6e-4d27-8667-80f790ad8972
    internal-label: Email experiences
  - id: a98e0185-3180-4e8c-8f31-f72af4cc21a2
    internal-label: Assets
  - id: b03d2162-d906-40a0-9cbd-001391e22d4a
    internal-label: Content performance
  - id: dd48f9df-f2e2-49fe-a918-332a8e240ffe
    internal-label: Channels
  - id: e3878dde-4b87-4290-9e81-ed7ee6eb83fe
    internal-label: Experiences
  - id: ec92a2bc-afe3-4ff0-a985-0c8ef22b4da0
    internal-label: Content management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: 4341ae8f03a44401315cc3935571ee46699db4c0
workflow-type: tm+mt
source-wordcount: '767'
ht-degree: 1%
---
# Detalles del recurso

Adobe GenStudio for Performance Marketing almacena contenido aprobado con metadatos enriquecidos para facilitar la detección y el seguimiento del rendimiento.

Cada recurso (incluidas experiencias y plantillas) tiene _detalles_ asociados (metadatos) que ayudan a identificar, rastrear, utilizar y aprender del rendimiento del contenido.

Si el control de acceso basado en proyectos está habilitado, compruebe el [proyecto activo](/help/user-guide/work-with-projects.md) y su acceso al elemento antes de cambiar sus metadatos editables. La falta de contenido puede indicar un problema de acceso o de contexto del proyecto, en el que no faltan metadatos.

**Para ver los detalles del recurso**:

1. En _[!DNL Content]_, seleccione un recurso, experiencia o plantilla. Al hacer clic en un recurso, se abre una vista enfocada del recurso.

1. En la vista de recursos, revise la sección _[!UICONTROL Detalles]_ a la derecha.

1. Si la sección _[!UICONTROL Detalles]_ no está visible, haga clic en el icono **[!UICONTROL Información]** (i).

Los detalles del recurso incluyen los metadatos aplicados durante el proceso de creación o carga. Los tipos de metadatos de recursos incluyen [metadatos del sistema](#system-metadata) y [metadatos definidos por el usuario](#user-defined-metadata).

El siguiente recurso de imagen contiene metadatos del sistema que describen el tipo de archivo, el tamaño y otras características, una palabra clave definida por el usuario y varios atributos y colores detectados por IA.

![detalles de un recurso con varias etiquetas](/help/assets/content-asset-details.png)

>[!NOTE]
>
>Assets de repositorios de AEM muestra metadatos diferentes. Consulte [Configurar la visibilidad de los recursos](connect-aem-repo.md#step-4-configure-asset-visibility) para obtener información sobre cómo configurar [!DNL AEM Assets Content Hub] detalles de recursos.

## Metadatos del sistema

Algunos metadatos de recursos se recopilan automáticamente cuando se carga un recurso, como el tipo de archivo, el tamaño, las dimensiones, el origen y mucho más. Excepto por el nombre de archivo, no se pueden editar los metadatos predeterminados del sistema.

### Etiquetas generadas

Cuando almacena un recurso aprobado en [!DNL Content], GenStudio for Performance Marketing utiliza la IA de Adobe y las capacidades de aprendizaje automático para estudiar el recurso y aplicar etiquetas basadas en las funciones del recurso. Por ejemplo, la imagen de un gato puede generar etiquetas de atributos como `pet photography` o `cat`, y etiquetas de color que identifican colores dominantes en la imagen. No se pueden editar las etiquetas que se detectan y aplican automáticamente.

Consulte [!DNL Insights] [Categorías de atributos](/help/user-guide/insights/attributes.md#categories) para obtener listas detalladas de las características de imagen, vídeo y texto.

### Metadatos de contenido generados

La información utilizada para generar un nuevo recurso o experiencia se convierte en metadatos, como el mensaje que se utilizó. No puede editar el mensaje una vez aprobado el contenido, pero puede utilizarlo como punto de partida para generar algo nuevo.

## Metadatos definidos por el usuario

Los metadatos definidos por el usuario añaden contexto de marketing al contenido del recurso, lo que permite a los especialistas en marketing comprender cómo utilizar el recurso y interactuar con él.

Al [cargar un recurso](/help/user-guide/content/manage-assets.md#add-assets), puede definir un conjunto de detalles de recurso opcionales que existen en GenStudio for Performance Marketing como metadatos. Incluir más detalles puede mejorar la identificación de recursos en las búsquedas y el filtrado.

**Para editar los metadatos definidos por el usuario**:

1. En _[!DNL Content]_, seleccione un recurso, experiencia o plantilla. Al hacer clic en un recurso, se abre una vista enfocada del recurso.

1. En la vista de recursos, revise la sección _[!UICONTROL Detalles]_ a la derecha.

1. Haga clic en **[!UICONTROL Editar detalles]** (lápiz) para editar metadatos de recursos, experiencias o plantillas.

   Cuantos más detalles proporcione, más experimentará las sólidas capacidades de GenStudio for Performance Marketing. Select uno o más detalles de la lista o introduzca uno nuevo cuando corresponda, por ejemplo, con palabras clave. Cada detalle que agregue aparecerá debajo de la lista. Haga clic **`x`** para eliminar un detalle.

### Detalles de metadatos

La siguiente tabla detalla los metadatos (detalles del recurso) que puede definir al crear un recurso.

| Campo | Descripción |
| -------------- | ----------- |
| Título | Nombre del recurso; el título predeterminado puede ser el nombre de archivo original |
| [!DNL Campaigns] | [[!DNL Campaigns]](/help/user-guide/campaigns/overview.md) incluye contenido promocional con mensajes coherentes para lograr un objetivo comercial<br>Al hacer clic en un vínculo de campaña, accederá a la página de información general de la campaña |
| [!DNL Brands] | [[!DNL Brands]](/help/user-guide/guidelines/brands.md) se agregó a GenStudio for Performance Marketing y se publicó para su uso |
| [!DNL Products] | [[!DNL Products]](/help/user-guide/guidelines/products.md) se agregó a GenStudio for Performance Marketing para su uso |
| [!DNL Personas] | [[!DNL Personas]](/help/user-guide/guidelines/personas.md) se agregó a GenStudio for Performance Marketing para su uso |
| Canales | Plataformas para distribuir ciertos tipos de contenido, como correo electrónico y banners y anuncios en pantalla |
| [!UICONTROL Periodo De Tiempo] | Lapso de tiempo para el que se utiliza el recurso, como trimestre, temporada, año, etc. Ejemplo: `Winter 2023` |
| Región | Regiones para las que se utiliza el recurso. Ejemplos: `North America`, `APAC`, `Italy` |
| Idioma | Idiomas para los que se utiliza el recurso. Ejemplo: `Spanish` |
| Keywords | Las palabras clave definidas por el usuario se utilizan para una mayor identificación de las características y el propósito del recurso |

>[!TIP]
>
>Haga clic en **[!UICONTROL Editar detalles]** (lápiz) para editar los metadatos del recurso. Por ejemplo, puede cambiar el nombre del recurso o agregar o quitar palabras clave.

## Contexto generador

La sección [!UICONTROL Contexto generador] muestra qué información se utilizó para generar la experiencia, como la `Prompt` utilizada durante el proceso [!DNL Create]. Esta insight puede ayudarle a crear variantes aún más exitosas.

La información puede incluir:

- `Brand`, `Product` y `Persona` parámetros seleccionados durante el proceso [!DNL Create]
- `Subject line` y `Preheader` para experiencias de correo electrónico
- `Headline` y `Body` para anuncios de Meta

## Historia

Expanda la sección _[!UICONTROL Historial]_ de una experiencia para ver una cronología de aprobaciones y actividad. Por ejemplo, una experiencia aprobada muestra la fecha, la hora y el aprobador de la aprobación:

```
Approved

December 10, 2024 at 6:00 PM by Username
```
