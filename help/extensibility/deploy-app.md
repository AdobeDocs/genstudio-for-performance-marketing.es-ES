---
title: Implemente su aplicación de App Builder
description: Implemente su aplicación de App Builder o complemento para GenStudio for Performance Marketing.
feature: Extensibility
exl-id: 51888ab7-7772-4ac8-838d-26db3019e9b0
TQID: 'https://experienceleague.adobe.com/7Z4Fb-jPi4FHrTeOgHxxO4fl982sqri-7uEDoylFF-s'
product_v2:
  - id: c4f2e613-b6a1-4be6-b2fc-6021190d498d
    internal-label: GenStudio for Performance Marketing
feature_v2:
  - id: ad3738c7-91ac-48ed-a914-fd0b03f89396
    internal-label: Compliance
  - id: bfaa655b-e017-428d-80d0-09de2183b296
    internal-label: Extensions
  - id: cd5564d5-2a4e-4a5a-8064-57a804f6fd3a
    internal-label: Create
  - id: e0aa398c-6185-4e77-8cf7-2561c578c181
    internal-label: Integrations
subfeature_v2:
  - id: d1558755-1618-43a0-bf5d-134ebe62e93b
    internal-label: Extensibility
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: da3860b0-d637-47df-bef0-273751180266
    internal-label: Digital asset management
source-git-commit: 4d35c796d2968255c3e1f525215cfe71434f8e23
workflow-type: tm+mt
source-wordcount: '622'
ht-degree: 0%
---
# Implemente la aplicación

La ejecución de la aplicación ofrece una instantánea preliminar del comportamiento del complemento antes de implementarlo. Esto puede ayudar con la depuración.

## Ejecute la aplicación

Ejecutar la aplicación en `https://localhost:9080`:

```bash
aio app run
```

## Implemente la aplicación

1. Vaya al espacio de trabajo de implementación:

   ```bash
   aio app use -w [deployment_workspace]
   ```

2. Implemente la aplicación:

   ```bash
   aio app deploy
   ```

## Forzar reimplementación

Puede forzar una compilación e implementación de su aplicación sin volver a enviarla para su aprobación.

>[!NOTE]
>
>Forzar una compilación e implementación sobrescribe la implementación existente. **Primero pruebe exhaustivamente su aplicación** en un entorno de prueba.

```bash
aio app build --force-build
```

```bash
aio app deploy --force-deploy
```

## Generar e implementar al mismo tiempo

```bash
aio app deploy --force-build --force-deploy
```

## Encuentre su nueva aplicación

Después de la implementación, puede ver la nueva aplicación en GenStudio for Performance Marketing.

### Ver con una dirección URL

Vea la nueva aplicación agregando un parámetro `query` a la dirección URL de GenStudio for Performance Marketing:

```txt
https://experience.adobe.com/?ext=https://<my-deployed-add-on>.adobeio-static.net/index.html#/@<ims-org>/genstudio/create
```

### Ver en la interfaz de usuario

Las nuevas extensiones se encuentran en diferentes ubicaciones de la interfaz de usuario, según el tipo de extensión que haya implementado. Los puntos de extensión disponibles actualmente son:

* Extensión de cumplimiento, que incluye:
  * [*solicitar puntos de extensión*](#find-prompt-extensions), que permiten a los clientes agregar contexto adicional a la generación de LLM, y
  * [*puntos de extensión de validación*](#find-validation-extensions), que permiten a los clientes validar el contenido generado desde LLM. La validación suele ir acompañada de la extensión Prompt para garantizar que el contenido generado con una solicitud ampliada se ajuste a los requisitos del cliente (por ejemplo, reclamaciones de medicamentos médicos o reclamaciones legales)
* [Extensión de administración de activos digitales (DAM)](#find-dam-extensions)
* [Extensión de plantilla](#find-template-extensions)
* [Extensión de traducción](#find-translation-extensions)
* [Extensión de fragmento de contenido](#find-content-fragment-extension)

### Buscar extensiones de mensajes

Las extensiones Prompt se encuentran en el menú desplegable **Complementos**, en la sección **parámetros** de una plantilla.

![Extensiones de mensajes](./select-prompt-ext.png){width="600" zoomable="yes"}

Se abrirá el cuadro de diálogo del complemento, que le permite seleccionar el contexto adicional que desea añadir para la generación LLM.

![Menú desplegable de extensión del mensaje](./select-prompt-dropdown.png){width="600" zoomable="yes"}

### Buscar extensiones de validación

Las extensiones de validación se pueden encontrar después de una generación de mensajes, en el lado derecho se muestra con los resultados.

![Extensiones de validación](./validation-ext.png){width="600" zoomable="yes"}

Ejecute la extensión seleccionada para validar el contenido generado.

![Validación válida](./validation-valid.png){width="600" zoomable="yes"}

Cuando haya errores, puede utilizar la extensión para actualizar la copia de experiencias mediante programación. Al hacer clic en el botón **[!UICONTROL Copiar]**, se copiará el texto sugerido en el portapapeles. Al hacer clic en el botón **[!UICONTROL Aplicar]**, se aplicará el texto a un cuadro de texto específico de la experiencia generada.

![Error de validación que muestra los botones Copiar y Aplicar](./validation-copy-apply.png){width="600" zoomable="yes"}

### Buscar extensiones DAM

Las extensiones de administración de activos digitales (DAM) se encuentran al seleccionar contenido en la **sección de parámetros** de una plantilla. Consulte la parte inferior del menú desplegable **Ubicación de Select** para ver los complementos.

![Extensiones DAM](./dam-ext.png){width="600" zoomable="yes"}

### Buscar extensiones de plantilla

Las extensiones de plantilla se encuentran en la ficha **Aplicación de plantilla externa** al seleccionar una plantilla. Esta pestaña solo aparece cuando hay aplicaciones de plantilla para seleccionar.

![Extensiones de plantilla](./template-ext.png){width="600" zoomable="yes"}

### Buscar extensiones de traducción

Utilice los puntos de extensión de traducción para traer su propio servicio de traducción a través de un proxy en lugar de utilizar la traducción predeterminada de GenStudio.
No hay ninguna ubicación de interfaz de usuario para estas extensiones.

Si la extensión está registrada, se utiliza el servicio de traducción proporcionado. De lo contrario, se utiliza el servicio de traducción predeterminado de GenStudio.

### Buscar extensión de fragmento de contenido

La extensión de fragmento de contenido de [!DNL GenStudio for Performance Marketing] reemplaza el texto de las experiencias de correo electrónico generadas en el lienzo [!DNL Create] por las entradas de un repositorio de terceros (3P) conectado. Después de configurar e implementar la extensión, se intercambia la copia del lienzo sin abandonar el flujo de trabajo.

>[!NOTE]
>
>El intercambio de extensión de fragmento de contenido está disponible para las experiencias de **correo electrónico** en el lienzo hoy. La compatibilidad con el canal **Horizon** estará disponible próximamente.

**Para intercambiar texto con la extensión de fragmento de contenido**:

1. En el lienzo, haga clic en un campo de texto editable de una variante de correo electrónico generada.
1. Haga clic en **[!UICONTROL Intercambiar]**.
   ![Intercambiar texto](./subject-line-swap.png){width="400" zoomable="yes"}
1. Select es su repositorio de terceros. Su organización controla qué repositorios aparecen y cómo se comporta la interfaz de usuario del repositorio.
1. Select utiliza la notificación que desea utilizar como texto de reemplazo para el campo.

Si está satisfecho con el complemento, está listo para distribuirlo sin el parámetro `query`.

Ahora puedes [distribuir tu aplicación](distribute-app.md).
