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
source-git-commit: b48085c8209c0802f6f2d321865bd1a1ee786139
workflow-type: tm+mt
source-wordcount: '324'
ht-degree: 9%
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

### Pipelines no nível da Web para o AEM Managed Services {#web-tier-pipelines}

O Cloud Manager agora oferece suporte a Pipelines de camada da Web dedicados para programas AMS, permitindo que as equipes implantem configurações de nível da Dispatcher e da Web independentemente de implantações de pilha completa. Isso permite uma iteração mais rápida em alterações no nível da Web, ao mesmo tempo que reduz execuções desnecessárias de pipeline completo.

Quando um Pipeline no nível da Web é configurado, os pipelines de pilha completa ignoram automaticamente a implantação no nível da Web desse ambiente para evitar conflitos de implantação. A remoção do Pipeline no nível da Web restaura o comportamento de implantação padrão automaticamente. <!-- CMGR-27553 -->

Consulte [Pipelines de configuração no nível da Web](/help/overview/ci-cd-pipelines.md#web-tier-config-pipelines).

## Programas do Beta {#beta-program}

Não há oportunidades de programa beta disponíveis no momento.

<!--
To get exclusive access to upcoming features before their general release, participate in Cloud Manager's beta programs.

>[!IMPORTANT]
>
>Beta releases contain issues and are provided without warranty of any kind. Adobe has no obligation to maintain, correct, update, change, modify or otherwise support (through Adobe Support Services or otherwise) the beta releases. Customers use beta releases at their own risk. Do not rely on the correct functioning or performance of beta releases, or on any accompanying documentation or materials. Features and APIs in beta are subject to change without notice. Any use of the beta releases is entirely at the customer's own risk.

The following beta program opportunity is currently available:
-->

## Correções de erros {#bug-fixes}


* A verificação de qualidade do código falha em projetos grandes. A verificação de qualidade do código (SonarQube) gera registros de depuração de vários gigabytes e é interrompida ao verificar determinadas bibliotecas agrupadas, falhando na criação. A verificação foi corrigida e é concluída normalmente em projetos afetados. (CMGR-80025)

* A exportação de CSV de uso de sites mostrava rótulos de mês deslocados em um mês. Na página Licença > Detalhes de uso do site, a exportação CSV mostra rótulos de mês alternados um mês antes para usuários em fusos horários atrás de UTC. A exportação agora mostra os rótulos de mês corretos, independentemente do fuso horário do usuário. (CMGR-80903)

* A reutilização de um nome de token de acesso não substitui mais o token existente. A reutilização de um nome de token de acesso existente em um programa substitui o token compartilhado e cria segredos de acesso duplicados. O Cloud Manager agora lida corretamente com a reutilização de nomes de token, evitando substituições e duplicações acidentais. (CMGR-81236)


<!--
Known Issues {#known-issues}
-->
