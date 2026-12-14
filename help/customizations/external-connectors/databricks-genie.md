---
title: Databricks Genie One 외부 커넥터
description: CX Enterprise Coworker에서 1인당 OAuth 로그인 및 데이터 액세스에 필요한 범위를 사용하여 Databricks Genie One 외부 커넥터를 구성하는 방법을 알아봅니다.
role: Admin, User
level: Beginner
badgeBeta: label="Beta" type="Informative" tooltip="이 커넥터는 베타 버전입니다."
product_v2:
  - id: fdae8433-07cd-42e7-acce-738afe63f6bb
    internal-label: CX Enterprise Coworker
hide: true
source-git-commit: 9c24cd8766626644c0f4bdd55935bef29f838878
workflow-type: tm+mt
source-wordcount: '1105'
ht-degree: 1%
---

# Databricks Genie One 외부 커넥터 {#databricks-genie}

[!DNL Databricks Genie One] 외부 커넥터를 사용하여 Adobe CX Enterprise Coworker에서 [!DNL Databricks] 데이터에 대해 일반 언어로 질문할 수 있습니다. [!DNL Genie One]이(가) SQL을 쓰고 채팅에서 답변을 반환합니다. 커넥터는 Coworker를 [!DNL Databricks] 작업 영역의 [!DNL Genie One] MCP(Model Context Protocol) 서버에 연결합니다.

>[!AVAILABILITY]
>
>[!DNL Databricks Genie One] 외부 커넥터가 Beta 버전입니다. 설명서 및 기능은 변경될 수 있습니다.

## 커넥터 구성 {#connector-configuration}

커넥터 구성 프로세스에는 두 개의 별도 부품이 있습니다.

* **조직 설정:** 관리자가 Coworker를 [!DNL Databricks] 작업 영역에 연결하고 OAuth 앱 연결을 구성합니다.
* **구성원 액세스:** 각 구성원은 자신의 [!DNL Databricks] ID로 로그인합니다. 액세스는 해당 사용자의 권한을 따릅니다.

각 사용자는 자신의 계정으로 로그인합니다. 커넥터는 OAuth U2M(사용자-기계) 인증을 사용합니다. 조직 서비스 사용자 로그인이 지원되지 않습니다.

동료가 추가 [!DNL Databricks] 권한을 부여하지 않습니다. [!DNL Databricks]은(는) 로그인한 사용자의 ID를 사용하여 모든 요청에 [!DNL Unity Catalog] 권한을 적용합니다.

## 사전 요구 사항 {#prerequisites}

이 커넥터는 [!DNL Databricks Genie One]에서 작동합니다. 레거시 [!DNL Genie] 공간 MCP URL을 지원하지 않습니다. [!DNL Databricks SQL] 서버와 같은 다른 [!DNL Databricks] MCP 서버를 연결하려면 별도로 통합으로 추가하십시오.

시작하기 전에 다음을 확인하십시오.

* **조직 설정의 경우:** Coworker에서 조직 커넥터를 관리할 수 있는 권한이 있는 계정입니다.
* **[!DNL Databricks] 작업 영역의 경우:** [!DNL Genie One]을(를) 사용할 수 있는 작업 영역의 호스트 이름입니다. 사용자 지정 또는 기존 지역 URL을 통해 연결할 때도 작업 공간 ID가 필요합니다.
* **사용자당 로그인:** [!DNL Databricks] OAuth 앱 연결 및 해당 클라이언트 ID. Coworker 리디렉션 URL을 등록할 수 있는 [!DNL Databricks] 관리자도 필요합니다.
* **OAuth 범위의 경우:** [!DNL Genie One] 액세스에 대한 `ai-gateway` 범위 및 새로 고침 토큰에 대한 `offline_access`입니다.
* **[!DNL Databricks]에 대한 액세스:** Workspace, [!DNL Genie] 및 각 구성원에 대한 데이터 사용 권한. 동료는 이러한 권한을 부여하지 않습니다.

>[!IMPORTANT]
>
>스크린샷, 채팅 또는 지원 티켓에서 클라이언트 암호, 액세스 토큰 또는 기타 자격 증명을 공유하지 마십시오.

지침은 다음 [!DNL Databricks] 설명서를 참조하십시오.

* [지니원](https://docs.databricks.com/aws/en/agents/mcp-tools/genie-mcp){target="_blank"}
* [파트너 OAuth 애플리케이션 활성화 또는 비활성화](https://docs.databricks.com/aws/en/integrations/enable-disable-oauth){target="_blank"}
* [OAuth를 통해 데이터베이스에 대한 사용자 액세스 권한 인증](https://docs.databricks.com/aws/en/dev-tools/auth/oauth-u2m){target="_blank"}

## 조직을 위한 커넥터 구성 {#configure-organization}

관리자는 조직의 모든 사용자가 [!DNL Databricks Genie One] 커넥터를 사용할 수 있도록 합니다. 조직 페이지의 변경 사항은 조직의 모든 사용자에게 적용됩니다. 조직 관리자만 이 연결을 추가할 수 있습니다. 구성원은 **[!UICONTROL 사용자]** 보기에서 구성할 수 없습니다.

1. **[!UICONTROL 사용자 지정]**&#x200B;을 열고 **[!UICONTROL 조직]**&#x200B;을 선택한 다음 **[!UICONTROL 외부 커넥터]**&#x200B;를 선택합니다. **[!UICONTROL Databricks Genie One]** 카드에서 **[!UICONTROL 구성]**&#x200B;을 선택합니다.

1. **[!UICONTROL Databricks Genie One 구성]** 대화 상자에서 **[!UICONTROL 연결 설정]**&#x200B;을 완료합니다.

   | 설정 | 설명 |
   | --- | --- |
   | **[!UICONTROL Workspace 호스트 이름]** | 필수 여부. 작업 영역 호스트 이름(예: `<workspace>.cloud.databricks.com`, `<workspace>.gcp.databricks.com` 또는 `<workspace>.azuredatabricks.net`). |
   | **[!UICONTROL Workspace ID]** | 작업 영역별 URL의 경우 선택 사항입니다. [!DNL Databricks] 사용자 지정 또는 레거시 지역 URL을 통해 연결할 때 필요합니다. |

   동료가 작업 영역 설정에서 **[!UICONTROL 서버 URL]**&#x200B;을(를) 자동으로 채웁니다. 레거시 [!DNL Genie] 공간 MCP URL을 입력하지 마십시오.

1. **[!UICONTROL Authentication]**&#x200B;에서 작업 영역 OAuth 응용 프로그램에 대한 자격 증명을 입력하십시오. 각 구성원은 자신의 [!DNL Databricks] ID로 앱을 인증합니다.

   | 설정 | 설명 |
   | --- | --- |
   | **[!UICONTROL 클라이언트 ID]** | 필수 여부. 앱 연결을 만든 후 [!DNL Databricks]에 표시되는 클라이언트 ID입니다. 동료는 이 필드를 사용하여 각 사용자를 [!DNL Databricks] 로그인 페이지로 보냅니다. |
   | **[!UICONTROL 클라이언트 암호]** | 선택 사항입니다. 비밀 클라이언트로 앱 연결을 만든 경우에만 암호를 입력합니다. 클라이언트 암호가 없으면 앱은 공개 클라이언트 구성을 사용합니다. |

   커넥터가 [!DNL Genie One] 액세스에 대한 `ai-gateway` 범위와 새로 고침 토큰에 대한 `offline_access`을(를) 요청합니다. 범위가 `genie`인 토큰이 [!DNL Genie One]에서 HTTP 403을 반환합니다. `ai-gateway` 대신 `genie`을(를) 사용하지 마십시오.

   등록 지침을 보려면 **[!UICONTROL Workspace OAuth 앱 설정]**&#x200B;을 선택하십시오. OAuth 앱에 대한 조직의 승인 프로세스와 OAuth 앱이 요청하는 액세스를 따르십시오.

   ![자동으로 생성된 서버 URL, 작업 영역 호스트 이름 및 작업 영역 ID 필드, 사용자별 OAuth 클라이언트 자격 증명, MCP 프로토콜 및 300초 읽기 시간 초과로 Databricks Genie One 대화 상자를 구성합니다.](./assets/databricks-genie/databricks-genie-one-org.png){width="594" zoomable="yes"}

1. **[!UICONTROL 연결 세부 정보]**&#x200B;를 검토한 다음 **[!UICONTROL 연결 저장]**&#x200B;을 선택하십시오. 프로토콜은 MCP이고, 읽기 시간 제한은 300초이다.

1. 저장된 연결 구성을 열어 로그인하고 해당 도구를 테스트합니다.

커넥터는 다음 도구를 제공합니다.

| 도구 | 설명 |
| --- | --- |
| `genie_ask` | [!DNL Genie]에게 질문합니다. |
| `genie_poll_response` | 아직 진행 중인 응답의 상태를 확인합니다. |
| `genie_get_query_result` | 쿼리 결과를 검색합니다. |
| `genie_cancel_response` | 응답을 취소합니다. |

테스트를 완료해도 각 구성원에 필요한 [!DNL Databricks] 권한이 있는지 확인되지 않습니다.

## 커넥터를 멤버로 사용 {#use-as-member}

관리자가 커넥터를 구성한 후 자신의 **[!UICONTROL 사용자 지정]** 보기에서 엽니다. 구성원은 연결을 보고 테스트할 수 있지만 변경하거나 제거할 수는 없습니다.

1. **[!UICONTROL 사용자 지정]**&#x200B;을 열고 **[!UICONTROL 사용자]**&#x200B;을 선택한 다음 **[!UICONTROL 외부 커넥터]**&#x200B;를 선택합니다.

1. **[!UICONTROL Databricks Genie One]** 카드를 찾습니다. 조직에서 커넥터를 구성하지 않은 경우 카드에 **[!UICONTROL 구성되지 않음]** 및 **[!UICONTROL 아직 사용할 수 없음&rbrace;이 표시됩니다. 관리자가 이를 설정해야 합니다.]** 구성원에 대한 **[!UICONTROL 구성]** 단추가 없으므로 관리자에게 [커넥터 구성](#configure-organization)을 요청하십시오.

1. 카드에 **[!UICONTROL 로그인 필요]**&#x200B;가 표시되면 커넥터를 열고 로그인을 시작한 다음 원하는 계정으로 [!DNL Databricks]에 로그인하세요. 필요한 SSO(Single Sign-On) 또는 MFA(Multi-Factor Authentication) 단계를 완료합니다.

1. Coworker로 돌아간 후 커넥터에 **[!UICONTROL 연결됨]**&#x200B;이 표시되는지 확인하십시오. 관리자가 사용하도록 설정한 도구를 검토하고 필요한 경우 **[!UICONTROL 연결 테스트]**&#x200B;를 선택하십시오.

   테스트가 성공하면 **[!UICONTROL 연결 성공]** 및 사용 가능한 도구 수가 표시됩니다.

구성원 보기는 읽기 전용입니다. 연결 상태 및 관리자가 활성화한 도구가 표시됩니다. 조직의 OAuth 클라이언트 암호를 입력하거나 도구 선택을 변경하지 않습니다. 연결에 실패하면 커넥터 세부 사항에 오류 및 기술 세부 사항이 표시됩니다. 기술 세부 정보를 복사하여 관리자와 공유합니다.

연결된 상태는 특정 데이터에 대한 액세스를 보장하지 않습니다. [!DNL Databricks] 작업 영역, [!DNL Genie] 및 데이터 권한이 계속 적용됩니다.

## 액세스 문제 해결 {#troubleshoot-access}

설정, 로그인 또는 액세스가 실패할 경우 관리자에게 다음 사항을 확인하십시오.

| 문제 | 확인할 사항 |
| --- | --- |
| 서버 URL이 확인되지 않습니다. | 올바른 작업 영역 호스트 이름을 입력합니다. 사용자 지정 또는 기존 지역 URL을 사용할 때 작업 공간 ID를 포함합니다. Coworker는 이러한 설정에서 서버 URL을 생성합니다. |
| OAuth 로그인이 실패하거나 리디렉션 URL이 일치하지 않음 | [!DNL Databricks] OAuth 앱 연결에 의도한 Coworker 환경에 대해 등록된 리디렉션 URL이 있습니다. 클라이언트 ID와 클라이언트 암호(사용하는 경우)가 올바릅니다. |
| [!DNL Genie One]에서 HTTP 403을 반환합니다. | OAuth 토큰에 `genie` 범위가 아닌 `ai-gateway` 범위가 있습니다. 커넥터가 토큰 새로 고침을 위해 `offline_access`도 요청합니다. |
| 로그인에 성공했지만 [!DNL Genie]개의 요청이 실패했습니다. | 로그인한 구성원에 필요한 작업 영역, [!DNL Genie] 및 데이터 권한이 있습니다. 관리자는 기술 세부 사항 및 활성화된 도구를 검토할 수 있습니다. |
| 구성원이 커넥터를 보거나 구성할 수 없습니다. | 관리자는 먼저 **[!UICONTROL 조직]** 보기에서 [!DNL Databricks Genie One]을(를) 구성해야 합니다. 구성원이 이 연결을 만들 수 없습니다. |
