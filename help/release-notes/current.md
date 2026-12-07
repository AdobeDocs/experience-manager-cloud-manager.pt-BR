---
title: Notas de versão do Cloud Manager 2026.12.0
description: Saiba mais sobre o lançamento do Cloud Manager 2026.12.0 no Adobe Managed Services.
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
source-git-commit: f8852a4adcf4193b69455834e9bcc8ffb518993a
workflow-type: tm+mt
source-wordcount: '299'
ht-degree: 10%
---

# Notas de versão do Cloud Manager 2026.12.0 no Adobe Managed Services {#release-notes}

<!-- add "hold: true" to metadata above to be able to commit/merge to Main WITHOUT Publishig -->

<!-- RELEASE WIKI  https://wiki.corp.adobe.com/display/DMSArchitecture/Cloud+Manager+2025.04.0+Release -->

Saiba mais sobre a versão do [!UICONTROL Cloud Manager] 2026.12.0 no Adobe Managed Services.

Consulte também as [notas de versão atuais do Adobe Experience Manager as a Cloud Service](https://experienceleague.adobe.com/pt-br/docs/experience-manager-cloud-service/content/release-notes/home).

## Datas de lançamento {#release-date}

A data de lançamento do [!UICONTROL Cloud Manager] 2026.12.0 é quinta-feira, 3 de dezembro de 2026.
<!-- There are no significant new features or bug fixes in the May Cloud Manager release. -->

A próxima versão planejada é quinta-feira, 21 de janeiro de 2027.

<!-- SAVE FOR FUTURE POSSIBLE USE There are no significant new features or bug fixes in the May Cloud Manager release. -->

## Novos recursos {#new-features}

Não há novos recursos na versão deste mês do Cloud Manager.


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

* A interrupção de uma implantação de produção agendada retornou um erro. Falha ao cancelar uma implantação de produção na etapa Agendar com um erro HTTP 500 porque o comando cancel foi interpretado incorretamente internamente. A interrupção de uma implantação de produção programada agora funciona corretamente. (CMGR-82228)
* Os detalhes de execução do pipeline não abriram além da primeira página de resultados. A abertura dos detalhes de execução de um pipeline que não estava na página atual redirecionou incorretamente e não pôde ser carregada. O pipeline selecionado agora é carregado e os detalhes de execução são abertos de forma confiável, independentemente de quantos pipelines um programa tem. (CMGR-82574)
* Falha nos envios por push do Git maiores que 1 MB por meio do proxy Git. Um push Git cujo pacote excedeu aproximadamente 1 MB falhou porque um cabeçalho HTTP foi encaminhado incorretamente no upstream. Envios grandes agora são concluídos com êxito por meio do proxy Git do Cloud Manager. (CMGR-82704)
* Os erros de nome de token de acesso não eram exibidos ao criar ou renomear tokens. Ao criar ou renomear um token de acesso do repositório, erros como um nome já em uso ou um nome reservado não foram exibidos na interface do usuário, deixando os usuários sem feedback. Essas mensagens de validação agora são exibidas corretamente. (CMGR-81582)


<!-- There are no significant bug fixes in the December 2027 Cloud Manager release. -->

<!-- ## Known issues {#known-issues} -->


