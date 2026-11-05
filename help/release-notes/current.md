---
title: Notas de versão do Cloud Manager 2026.11.0
description: Saiba mais sobre o lançamento do Cloud Manager 2026.11.0 no Adobe Managed Services.
feature: Release Information
exl-id: cc1dc94b-129d-4de7-8e57-8fc5dcba7d9f
TQID: 'https://experienceleague.adobe.com/4zfTpSYuFwrJZ-oeL1SObT14v2Rd--Z1hKn5JllHAro'
product_v2:
  - id: c68cd75e-5bca-4bc3-a60e-9e183f816441
    internal-label: Experience Manager Cloud Manager
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
feature_v2:
  - id: ed762d86-a04b-452b-a08f-86359bb8ff27
    internal-label: Configuration and operations
subfeature_v2:
  - id: c21ccc2b-e0c8-4853-bf41-f12259ed93f8
    internal-label: Release information
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: 772379fc5c641fcde07165a2beb2d49e964b481d
workflow-type: tm+mt
source-wordcount: '358'
ht-degree: 8%
---

# Notas de versão do Cloud Manager 2026.11.0 no Adobe Managed Services {#release-notes}

<!-- add "hold: true" to metadata above to be able to commit/merge to Main WITHOUT Publishig -->

<!-- RELEASE WIKI  https://wiki.corp.adobe.com/display/DMSArchitecture/Cloud+Manager+2025.04.0+Release -->

Saiba mais sobre a versão do [!UICONTROL Cloud Manager] 2026.11.0 no Adobe Managed Services.

Consulte também as [notas de versão atuais do Adobe Experience Manager as a Cloud Service](https://experienceleague.adobe.com/pt-br/docs/experience-manager-cloud-service/content/release-notes/home).

## Datas de lançamento {#release-date}

A data de lançamento do [!UICONTROL Cloud Manager] 2026.11.0 é quinta-feira, 5 de novembro de 2026.
<!-- There are no significant new features or bug fixes in the May Cloud Manager release. -->

A próxima versão planejada é quinta-feira, 3 de dezembro de 2026.

<!-- SAVE FOR FUTURE POSSIBLE USE There are no significant new features or bug fixes in the May Cloud Manager release. -->

## Novos recursos {#new-features}

Não há novos recursos significativos na versão de novembro de 2026 do Cloud Manager no AMS.


## Programas do Beta {#beta-program}

Para obter acesso exclusivo aos recursos futuros antes do lançamento geral, participe dos programas beta da Cloud Manager.

>[!IMPORTANT]
>
>As versões do Beta contêm problemas e são fornecidas sem garantia de nenhum tipo. A Adobe não tem nenhuma obrigação de manter, corrigir, atualizar, alterar, modificar ou oferecer suporte (por meio dos Serviços de suporte da Adobe ou de outra forma) às versões beta. Os clientes usam versões beta por sua conta e risco. Não confie no funcionamento ou no desempenho correto das versões beta, nem em qualquer documentação ou material que as acompanhe. Os recursos e as APIs na versão beta estão sujeitos a alterações sem aviso prévio. Qualquer uso das versões beta é totalmente de responsabilidade do cliente.

A seguinte oportunidade de programa beta está disponível no momento:

### Pipelines no nível da Web para o AEM Managed Services {#web-tier-pipelines}

O Cloud Manager agora oferece suporte a Pipelines de camada da Web dedicados para programas AMS, permitindo que as equipes implantem configurações de nível da Dispatcher e da Web independentemente de implantações de pilha completa. Isso permite uma iteração mais rápida em alterações no nível da Web, ao mesmo tempo que reduz execuções desnecessárias de pipeline completo. Quando um Pipeline no nível da Web é configurado, os pipelines de pilha completa ignoram automaticamente a implantação no nível da Web desse ambiente para evitar conflitos de implantação. A remoção do Pipeline no nível da Web restaura o comportamento de implantação padrão automaticamente.

Para participar da Beta, entre em contato com o engenheiro de sucesso do cliente da Adobe para saber mais.


## Correções de erros {#bug-fixes}

* O teste de segurança pós-implantação falha intermitentemente. Em programas do Adobe Managed Services, a verificação de configuração SSL do teste de segurança pós-implantação falha intermitentemente em muitos programas e, em seguida, passa por nova tentativa, causando falhas desnecessárias de pipeline. A verificação foi atualizada para que não falhe mais incorretamente. (CMGR-79870)

<!--
Known Issues {#known-issues}
-->
