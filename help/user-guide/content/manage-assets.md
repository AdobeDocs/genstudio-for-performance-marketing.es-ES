---
title: Administración de Assets y experiencias
description: Simplifique y mejore la administración de los recursos aprobados por la marca para usarlos y reutilizarlos en su recorrido de marketing digital.
feature: Content Management, Content Attributes
exl-id: e2ce8797-6d3b-46d4-b12f-f5f80e26c669
TQID: 'https://experienceleague.adobe.com/G9pgYplVoU0cVTOveP57W7MtUehg1E5GAiuGzjL8wRc'
product_v2:
  - id: c4f2e613-b6a1-4be6-b2fc-6021190d498d
    internal-label: GenStudio for Performance Marketing
feature_v2:
  - id: bffd9bc2-7f41-4bf6-9f08-f14cbd37afd7
    internal-label: Campaigns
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
  - id: a98e0185-3180-4e8c-8f31-f72af4cc21a2
    internal-label: Assets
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
source-git-commit: 4341ae8f03a44401315cc3935571ee46699db4c0
workflow-type: tm+mt
source-wordcount: '1592'
ht-degree: 1%
---
# Administración de recursos y experiencias

Adobe GenStudio for Performance Marketing [!DNL Content] simplifica y mejora la administración de los recursos aprobados por la marca para su uso y reutilización en el recorrido de marketing digital.

Si el control de acceso basado en proyectos está habilitado, [seleccione el proyecto deseado](/help/user-guide/work-with-projects.md) antes de cargar o administrar el contenido de ámbito de proyecto. Confirme el acceso al elemento antes de editarlo o eliminarlo. La selección de un repositorio externo es una operación independiente de la selección de un proyecto; siga los requisitos de acceso de ese repositorio.

## [!DNL Content] galería

La galería muestra un inventario de recursos, experiencias o plantillas aprobados según la vista seleccionada. La opción de filtro (funnel) situada encima de la parte izquierda de la tabla abre el menú **[!UICONTROL Filtro]**, en el que puede seleccionar entre muchas categorías para filtrar el contenido mostrado en la galería. En la vista _[!UICONTROL Assets]_, haga clic en el icono de búsqueda (lupa) para usar una palabra clave para encontrar un recurso.

A continuación se muestra una búsqueda del término `space` en la galería [!UICONTROL Assets]:

![Vista de Assets con búsqueda en el espacio](/help/assets/content-assets-filter.png "Buscando recursos con atributo de espacio")

### Buscar contenido

La interfaz de filtro y búsqueda es rápida y adaptable, y proporciona una experiencia productiva de búsqueda en primer lugar. Cada vista de [!DNL Content] proporciona opciones de filtro para restringir la búsqueda del recurso, la experiencia o la plantilla ideales. Para los recursos y las experiencias, puede seleccionar una campaña y directrices específicas, como el contenido creado para un producto específico.

Hay filtros basados en [directrices](/help/user-guide/guidelines/overview.md), [palabras clave](asset-details.md#user-defined-metadata) y [categorías de atributos](/help/user-guide/insights/attributes.md#categories) para reducir los resultados de búsqueda. Por ejemplo: es posible que desee encontrar un recurso de un tipo de archivo o tema en particular para que le ayude a crear una nueva experiencia para su campaña. O puede filtrar el contenido en función de su nombre de usuario o el nombre de un miembro del equipo:

- **[!UICONTROL Cargado por]**: limita la lista de _[!UICONTROL Assets]_ para mostrar solamente los recursos cargados por usted o por una persona específica.
- **[!UICONTROL Creado por]**: limita la lista de _[!UICONTROL Experiencias]_ para mostrar únicamente las experiencias creadas por usted o por una persona específica.
- **[!UICONTROL Plantilla]**: limita la lista _[!UICONTROL Experiencias]_ para mostrar solo las experiencias creadas con la plantilla seleccionada.

Si determinadas opciones de filtro no están visibles, indica que ninguna plantilla del repositorio coincide con los criterios de metadatos correspondientes. Asegúrese de que las plantillas estén etiquetadas correctamente con los metadatos para que se puedan detectar a través de estos filtros.

**Para buscar contenido para reutilizarlo**:

1. En _[!DNL Content]_, seleccione la sección **[!UICONTROL Assets]**.

1. Select un repositorio de recursos de la lista **[!UICONTROL Ubicación]**, o verifique que está viendo el repositorio de recursos correcto. `GenStudio assets` es el repositorio predeterminado.

   >[!IMPORTANT]
   >
   >La lista _Ubicación_ solo está disponible cuando [se conecta a un repositorio de AEM](connect-aem-repo.md).

1. Haga clic en **[!UICONTROL Buscar]** (lupa) para escribir una palabra clave o descripción.

1. Reduzca la búsqueda seleccionando una categoría de la lista _[!UICONTROL Filtro]_. Por ejemplo, si está buscando un archivo PNG, haga clic en **[!UICONTROL Formato de archivo]** y elija **PNG**.

   Cuanto más limitada sea la búsqueda, menos opciones de filtro estarán disponibles. Haga clic en **[!UICONTROL Borrar todo]** para eliminar todos los filtros.

1. Select usa un recurso para obtener una vista completa y una lista de detalles.

   Haga clic en **[!UICONTROL Descargar]** (flecha abajo) para usar el recurso en la estación de trabajo local.

### Ubicación

De manera predeterminada, los recursos que agrega a [!DNL Content] a través del proceso [!DNL Create] o de la carga se almacenan en el repositorio `GenStudio assets`. El repositorio `GenStudio assets` es de lectura y escritura en GenStudio for Performance Marketing. Esto significa que puede guardar, editar y eliminar recursos en el repositorio `GenStudio assets`.

La lista **[!UICONTROL Ubicación]** sobre la galería _[!UICONTROL Assets]_ a la derecha permite seleccionar entre repositorios de Adobe Experience Manager (AEM) conectados [!DNL Assets Content Hub].

![Lista de ubicaciones de repositorios](/help/assets/content-location-selection.png "Select es un repositorio de contenido"){width="350"}

Al seleccionar un repositorio de AEM, la galería muestra un inventario de los recursos de ese repositorio, lo que le permite aprovechar los recursos aprobados de estos repositorios como entradas para la creación de contenido. Las opciones de filtro cambian para reflejar las categorías configuradas en [!DNL AEM Assets Content Hub].

Consulte [Conectar un repositorio de AEM](connect-aem-repo.md) para obtener instrucciones sobre cómo agregar el repositorio [!DNL AEM Assets Content Hub] a GenStudio for Performance Marketing.

El repositorio de AEM es de solo lectura, lo que significa que puede acceder al contenido, pero no puede guardar borradores, nuevos recursos ni metadatos en el repositorio de AEM. Todos los borradores y las actualizaciones finales de los recursos, las experiencias y las plantillas se guardan en el repositorio `GenStudio assets` con los nuevos [metadatos del sistema](asset-details.md#system-metadata).

{{note-aem-assets}}

Un repositorio de AEM puede aplicar ciertos requisitos de licencia, como la caducidad de los recursos. Es posible que estos recursos no estén disponibles para su uso en [!DNL Create] flujos de trabajo. Es posible que haya que renovar o reemplazar los recursos caducados para mantener la continuidad de los proyectos. Consulte a su administrador de [!DNL AEM Assets Content Hub] para obtener ayuda con estos recursos.

## Administración de Assets

En [!UICONTROL Contenido], puede almacenar, recuperar y administrar fácilmente sus recursos digitales. Al aprovechar el repositorio `GenStudio assets` y los repositorios de AEM, puede asegurarse de que los recursos estén bien organizados y sean accesibles para diversas campañas de marketing. Este enfoque de varios repositorios proporciona flexibilidad y control sobre el uso de los recursos en todos los entornos, lo que garantiza que solo se utilicen recursos aprobados y actualizados en las actividades de marketing.

En la tabla siguiente se enumeran las tareas de administración disponibles para los recursos, las experiencias y las plantillas:

| Tareas | Assets | Experiencias | Plantillas |
| --------------------------------------------------------- | :----: | :---------: | :-------: |
| [Ver detalles](/help/user-guide/content/asset-details.md) | ✓ | ✓ | ✓ |
| [Crear experiencia](/help/user-guide/create/overview.md) |        |             | ✓ |
| [Editar en Adobe Express](#edit-in-express) | ✓ |             |           |
| [Exportar experiencias](#export-experiences) |        | ✓ |           |
| [Actualizar](/help/user-guide/templates/use-templates.md#refresh-template) |   |      | ✓ |
| [Descargar](#download-assets) | ✓ |             | ✓ |
| [Eliminar](#delete-assets) | ✓ | ✓ | ✓ |

### Añadir recursos

Al agregar recursos a [!DNL Content], se almacenan en el repositorio `GenStudio assets` de forma predeterminada. El botón _[!UICONTROL Agregar recursos]_ solo está disponible cuando la _[!UICONTROL ubicación]_ es el repositorio `GenStudio assets`.

![Campo de ubicación](/help/assets/content-location.png "Campo de ubicación"){width="350"}

**Para agregar uno o más recursos**:

1. En _[!DNL Content]_, haga clic en **[!UICONTROL Agregar recursos]**.

2. En la vista _Agregar los recursos aprobados_, suelte uno o varios archivos en el espacio de colocación. Opcionalmente, puede seleccionar entre archivos locales mediante **[!UICONTROL Examinar]** o importar archivos desde Dropbox o Microsoft OneDrive.

3. En la sección _Agregar detalles_, seleccione un **[!UICONTROL nombre de campaña]** o escriba un nombre nuevo.

4. Para permitir la detección, agregue detalles opcionales como _Nombre de marca_, _Personas_, _Región_ y _Palabras clave_ en la sección **Más detalles**.

   Cuantos más detalles proporcione, más experimentará las sólidas capacidades de GenStudio for Performance Marketing. Select uno o más detalles de la lista o introduzca uno nuevo cuando corresponda, por ejemplo, con palabras clave. Cada detalle que agregue aparecerá debajo de la lista. Haga clic **`x`** para eliminar un detalle.

   Los detalles que agregue se aplicarán a todos los recursos agregados en esta acción.

   Ver [detalles de metadatos](/help/user-guide/content/asset-details.md#system-metadata).

5. Haga clic en **[!UICONTROL Agregar recursos]**.

6. Cuando finalice la carga del recurso, haga clic en **Listo**.

7. Para ver los nuevos recursos que has cargado, haz clic en **[!UICONTROL Actualizar]** en la notificación _Nuevos recursos disponibles_ que aparece en la parte inferior del lienzo.

### Descarga de recursos

**Para descargar un recurso**:

1. En _[!DNL Content]_, seleccione un recurso o una plantilla. Al hacer clic en un recurso, se abre una vista enfocada del recurso.

1. En la vista de recursos, haga clic en el icono **[!UICONTROL Descargar]** (flecha hacia abajo) en la esquina superior derecha.

1. La descarga comienza a colocar una copia del recurso en la ubicación de descarga predeterminada.

### Eliminar recursos

**Para eliminar un recurso**:

1. En _[!DNL Content]_, seleccione un recurso, experiencia o plantilla. Al hacer clic en un recurso, se abre una vista enfocada del recurso.

1. En la vista de recursos, haga clic en **[!UICONTROL Eliminar]** (papelera) en la esquina superior derecha.

1. En la ventana emergente _Eliminar recurso_, verifique el recurso y haga clic en **[!UICONTROL Eliminar]**.

## Traducir experiencias

Puede traducir una experiencia aprobada a uno o más idiomas desde la galería de _[!UICONTROL Experiencias]_ o desde una vista de detalles de experiencia. Ver [Traducir y localizar experiencias](/help/user-guide/create/translate-experiences.md#translate-from-content).

## Exportar experiencias

Puede seleccionar una o varias experiencias aprobadas para descargarlas en un formato compatible con el canal de destino. El nombre del archivo descargado se indica mediante la fecha de exportación: `2025-06-15-export.zip`. Al descomprimir el archivo, existe una carpeta para cada tipo de canal que incluye los recursos exportados en los formatos seleccionados. Cada recurso exportado conserva su nombre de recurso original como nombre de archivo.

>[!WARNING]
>
>Los recursos recuperados no se pueden mostrar sin saneamiento. Todos los usuarios deben gestionar scripts entre sitios (XSS) desde las plantillas mediante técnicas de saneamiento de entrada en su extremo.

**Para exportar o descargar experiencias**:

1. En _[!DNL Content]_, seleccione una o más experiencias.

   Aparece un banner con el número de experiencias seleccionadas a la izquierda y las opciones [!UICONTROL Activar], [!UICONTROL Descargar] o [!UICONTROL Eliminar] a la derecha.

2. (Opcional) Si elige activar, es posible que se le pida que seleccione una plataforma y continúe con el flujo de trabajo [!DNL Activate]. Consulte [Activar](/help/user-guide/activation/overview.md).

3. Haga clic en **[!UICONTROL Descargar]**.

4. En la ventana emergente _Descargar_, seleccione uno de los formatos disponibles.

   Si ha seleccionado varias experiencias de diferentes canales, tiene la oportunidad de seleccionar el formato para cada tipo de canal.

   - Correo electrónico, LinkedIn: `HTML`, `CSV`, `PDF`
   - Meta, titular y anuncio en pantalla: `HTML`, `JPEG`, `PNG`, `PDF`


## Editar en Express

Puede editar recursos de imagen (JPG o PNG) directamente en GenStudio for Performance Marketing mediante Adobe Express. El lienzo _[!UICONTROL Powered by Adobe Express]_ proporciona funciones prácticas para mejorar tus imágenes sin salir de la aplicación GenStudio. Puede quitar fondos fácilmente, aplicar rellenos generativos, ajustar efectos y recortar imágenes.

>[!BEGINSHADEBOX]

Criterios para mejorar imágenes con la característica [!DNL Edit in Adobe Express]:

- Los tipos MIME admitidos son `image/png` y `image/jpeg`
- Las dimensiones mínimas de la imagen son de 50 x 50 píxeles
- Las dimensiones máximas de la imagen son de 8000 x 8000 píxeles
- El tamaño máximo es 40 MB (40 000 000 bytes)

>[!ENDSHADEBOX]

**Para editar un recurso con Express**:

1. En _[!DNL Content]_, seleccione un recurso de imagen. Al hacer clic en un recurso, se abre una vista enfocada del recurso.

1. En la vista de recursos, haga clic en el icono **[!UICONTROL Editar en Adobe Express]** en la esquina superior derecha.

1. En el lienzo _[!UICONTROL Powered by Adobe Express]_, usa los controles Express del panel izquierdo para mejorar tu imagen.

1. Cuando esté satisfecho con la imagen actualizada, haga clic en **[!UICONTROL Guardar una copia]** en la esquina superior derecha.

1. Select el formato de archivo (JPG o PNG) y haga clic en **[!UICONTROL Guardar una copia]**.

1. En la ventana emergente _[!UICONTROL Guardar una copia del recurso]_, actualice **[!UICONTROL Nombre del recurso]**.

   - Select **[!UICONTROL Los mismos detalles que el recurso original]** para transferir los detalles del recurso a la nueva imagen.

   - Expanda la sección **[!UICONTROL Más detalles]** para actualizar las directrices y otros metadatos.

   >[!TIP]
   >
   >Cuantos más detalles proporcione, más experimentará las sólidas capacidades de GenStudio for Performance Marketing. Select uno o más detalles de la lista o introduzca uno nuevo cuando corresponda, por ejemplo, con palabras clave. Cada detalle que agregue aparecerá debajo de la lista. Haga clic **`x`** para eliminar un detalle.

1. Haga clic en **[!UICONTROL Guardar]**.
