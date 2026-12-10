---
title: Conectar una cuenta de medios de pago
description: Conecte una cuenta de medios de pago para activar y supervisar sus anuncios y medios con Adobe GenStudio for Performance Marketing.
level: Intermediate
role: Admin, Developer
feature: Reporting and Insights, Delivery and Activation
exl-id: e699041e-b462-45b3-8c4c-4de0d52cf0e6
TQID: 'https://experienceleague.adobe.com/bRZULjpCSNLeF7gVMmP1Kzm2OiWhRZwQ-X-1Z-a7IpY'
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
  - id: c5a86ad9-9158-4ab1-a7ea-9e29985087b8
    internal-label: Content lifecycle
subfeature_v2:
  - id: a98e0185-3180-4e8c-8f31-f72af4cc21a2
    internal-label: Assets
  - id: dd48f9df-f2e2-49fe-a918-332a8e240ffe
    internal-label: Channels
  - id: e61505eb-ae0c-4fa0-a6cc-9f95313d4431
    internal-label: Reporting and insights
  - id: ee346811-ac0a-4c8b-a4ad-0e52218e112c
    internal-label: Delivery and activation
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 7cc0712af8eb648d4981d1cc0030bc60038796e9
workflow-type: tm+mt
source-wordcount: '333'
ht-degree: 0%
---
# Conectar una cuenta de medios de pago

Una _cuenta de medios de pago_ se refiere a una cuenta en una plataforma de publicidad de terceros donde las empresas administran y ejecutan campañas de publicidad de pago. Estas cuentas se utilizan para promocionar productos, servicios o marcas a través de canales de pago, como plataformas de medios sociales y redes de visualización. Al conectar una cuenta de medios de pago a GenStudio for Performance Marketing, puedes optimizar el intercambio de datos, [supervisar el rendimiento de la campaña en Insights](/help/user-guide/insights/overview.md) y [entregar nuevas ubicaciones de anuncios con Activate](/help/user-guide/activation/overview.md).

Si el control de acceso basado en proyectos está habilitado, compruebe el [proyecto activo](/help/user-guide/work-with-projects.md) y la cuenta conectada a la que va dirigido. Las cuentas conectadas se pueden asignar a uno o más proyectos o estar disponibles en [!DNL GenStudio for Performance Marketing]. Estas asignaciones se aplican tanto a Insights como a Activate. Ver [Asignar una cuenta conectada a los proyectos](/help/user-guide/work-with-projects.md#assign-a-connected-account-to-projects). Si la cuenta conectada esperada no está disponible, pídale al administrador que compruebe el acceso.

## Ingesta de datos

Inicialmente, GenStudio for Performance Marketing importa los últimos seis meses de datos históricos. Esto garantiza que tenga perspectivas relevantes para analizar tendencias, evaluar el rendimiento y tomar decisiones informadas. El proceso completo de incorporación de datos puede tardar entre uno y cinco días según el volumen de datos de la cuenta.

>[!BEGINSHADEBOX]

**Directiva de retención e ingesta de datos**

GenStudio for Performance Marketing retiene los datos de canal durante 13 meses. Esta política de retención incluye los seis meses de datos introducidos durante la conexión inicial, lo que garantiza un análisis y unos informes de datos históricos completos.

>[!ENDSHADEBOX]


## Conexión a una cuenta de medios de pago

1. Haga clic en los puntos suspensivos **[!UICONTROL ... Más]** en la navegación inferior izquierda.

1. Select **[!UICONTROL Settings]** con el icono de engranaje.

1. En _[!UICONTROL Configuración]_, elija un tipo de conector en la sección _[!UICONTROL Conectores de datos]_ y haga clic en **[!UICONTROL Conectar]**.

   De manera opcional, si ya existen cuentas conectadas, puede hacer clic en _cuentas conectadas_ para ver una lista de nombres, detalles y estados de las cuentas.

1. Select el tipo de conector. Revise la página de directrices específicas del tipo de conector que ha seleccionado para los requisitos previos y para completar los pasos de conexión:

   - [Administrador de Google Campaign 360](google-cm360.md)
   - [LinkedIn](linkedin-ads.md)
   - [Meta Ads](meta-ads.md)
