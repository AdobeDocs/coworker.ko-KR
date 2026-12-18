---
title: 동료의 크레딧 관리
description: Adobe CX Enterprise Coworker에서 신용 사용을 보고, 사용자에 대한 월별 신용 한도를 설정하고, 경고를 이해하는 방법에 대해 알아봅니다. 조직의 소비를 모니터링하고 지출을 제어합니다.
last-substantial-update: 2026-12-18
level: Beginner
role: Admin
product_v2:
  - id: fdae8433-07cd-42e7-acce-738afe63f6bb
    internal-label: Coworker
feature_v2:
  - id: 581cd6ce-99bf-5c0a-91a6-4c785bc9bf93
    internal-label: Admin settings
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 477028ca0c75dc784c285cbf48ac4e327ed1006d
workflow-type: tm+mt
source-wordcount: '1436'
ht-degree: 0%
---
<!--
DRAFT. Sources: product demo transcript and the Monetization PRD (December release).
Remove this comment and all FLAG and TODO comments before commit.

OUT OF SCOPE FOR THIS PAGE (internal, later phases, or hidden at the December release):
rate card and tiers, credits by action, flat 25 credits per prompt, limits for user groups,
agent limits and human-vs-agent split, request-more-credits flow, audit of limit changes,
org-level alerts, runaway-prompt cap, per-user own-usage view. Do not add them until they ship.
-->
# 동료의 크레딧 관리 {#manage-credits}

Adobe CX Enterprise Coworker의 Credit Management를 사용하여 귀사와 각 사용자가 소비한 크레딧의 수를 확인하고 사용자에 대한 월별 크레딧 제한을 설정합니다. 크레딧 제한을 통해 라이선스 내에서 동료의 사용 내역을 유지할 수 있습니다.

>[!NOTE]
>
>신용 관리가 점차 확대되고 있다. **[!UICONTROL 관리자 설정]**&#x200B;에 **[!UICONTROL 학점]**&#x200B;이 표시되지 않으면 조직에 아직 없습니다.

<!-- FLAG: PRD says the Credits page is shown only to allowlisted orgs (feature flag). Confirm the customer-facing wording of this note. -->

## 시작하기에 앞서 {#before-you-begin}

신용 사용을 조회하거나 신용 한도를 설정하려면 동료 관리자여야 합니다. 신용 관리를 사용하기 위해 Adobe Experience Platform 라이선스는 필요하지 않습니다.

* 조직에 크레딧이 포함된 Coworker 라이센스가 있어야 합니다.
* 조직의 **[!UICONTROL 시스템 관리자]** 또는 [!DNL Adobe Admin Console]의 [!DNL Adobe Experience Platform]의 **[!UICONTROL 제품 관리자]**&#x200B;여야 합니다. 자세한 내용은 [Coworker에 대한 액세스 제어](./access-control.md#add-coworker-admins)를 참조하십시오.

관리자가 아닌 사용자에게는 **[!UICONTROL 관리자 설정]**&#x200B;이 표시되지 않습니다.

## 신용 관리 작동 방식 {#how-credits-work}

각 조직은 연간 라이선스 기간에 대한 총 라이선스 크레딧 수를 보유하고 있습니다. 동료는 사람들이 크레딧을 사용할 때 크레딧을 사용합니다. 신용 관리는 관리자에게 다음과 같은 제어 권한을 제공합니다.

* **가시성:** 조직의 라이선스, 사용량 및 사용 가능한 크레딧, 시간 경과에 따른 사용량 및 각 사용자의 사용량을 확인합니다.
* **제한:** 각 사용자에 대해 월별 크레딧 제한을 설정합니다.
* **경고:** 사용자와 관리자는 사용량이 한도에 가까워지면 알림을 받습니다.
* **적용:** 사용자가 한도에 도달하면 Coworker는 한도가 재설정되거나 사용자가 이를 올릴 때까지 해당 사용자의 새 프롬프트를 차단합니다.

제한은 기본적으로 해제되어 있습니다. 제한을 설정할 때까지 사용자에 대해 아무것도 변경되지 않습니다. 크레딧 제한은 개인 사용자에게 적용됩니다. 사용자 그룹에 대한 제한은 아직 사용할 수 없습니다.

## 미결 신용 관리 {#open-credit-management}

1. 동료 경험을 엽니다. 자세한 내용은 [Coworker에 로그인](/help/chat/ui-guide.md#sign-in)을 참조하십시오.
1. 프로필 메뉴를 열고 **[!UICONTROL 관리자 설정]**&#x200B;을 클릭합니다.
1. **[!UICONTROL 점수]**&#x200B;를 클릭하세요.

   **[!UICONTROL 크레딧]** 페이지가 두 개의 탭으로 열립니다. **[!UICONTROL 개요]** 및 **[!UICONTROL 할당]**.

   <!-- TODO: Add screenshot of Admin settings with the Credits card highlighted. -->

## 크레딧 사용 보기 {#view-credit-usage}

사용량 보기를 사용하여 조직 및 각 사용자의 사용량을 모니터링합니다. 사용 데이터는 2시간 이내에 새로 고침되므로 최근 활동이 아직 표시되지 않을 수 있습니다.

1. [신용 관리 열기](#open-credit-management).

   ![선택한 기간에 사용된 크레딧, 선택한 기간에 사용된 크레딧 및 사용 차트를 보여 주는 크레딧 페이지입니다.](./assets/credits-overview.png)

1. [!UICONTROL 학점] 페이지에서 **[!UICONTROL 개요]**&#x200B;를 클릭합니다.
1. 첫 번째 드롭다운 메뉴에서 기간 유형을 선택합니다(예: **[!UICONTROL Month]**).
1. 화살표 또는 두 번째 드롭다운 메뉴를 사용하여 기간을 선택합니다.

   모든 날짜는 UTC로 표시됩니다. 페이지에 데이터가 실행되는 날짜가 표시됩니다.

1. **[!UICONTROL 사용한 크레딧]**&#x200B;과, 선택한 기간에 대한 사용량을 보여 주는 그 옆이나 아래에 표시된 날짜 범위를 검토하십시오. 예를 들어, **[!UICONTROL 크레딧 사용 · 12월 1일 - 12월 18일]**.

   * 진행률 표시줄에는 총 연간 라이선스 크레딧 중 사용된 크레딧과 남아 있는 크레딧이 표시됩니다.
   * 상태 표시기는 한도 내에 있는지 여부를 표시합니다(예: **[!UICONTROL 한도 내]**).
   * 데이터 원본(**[!UICONTROL 라이선스 사용량]**) 및 마지막 업데이트 날짜와 시간이 진행률 표시줄 아래에 나타납니다.

1. 선택한 기간에 대한 요약 카드를 검토합니다.

   * **[!UICONTROL 월]** 보기에서 두 번째 카드는 **[!UICONTROL 짝수 월간 분할]**&#x200B;입니다. 연간 라이선스 크레딧에서 파생된 제안된 월별 금액을 보여 줍니다. 이 금액은 한도가 아니라 제안 사항입니다.
   * **[!UICONTROL 사용됨]**&#x200B;은(는) 선택한 기간에 사용된 크레딧을 이전 기간과 비교하여 표시합니다. **[!UICONTROL 년]** 보기에서 이 카드는 일일 평균 사용량도 보여 줍니다.
   * **[!UICONTROL 월]** 보기에서 **[!UICONTROL 이번 달 남음]**&#x200B;은(는) 선택한 달에 남아 있는 크레딧을 보여줍니다.

   크레딧은 매년 라이센스가 부여됩니다. **[!UICONTROL 월]** 및 **[!UICONTROL 분기]** 보기에서 배너는 월별 금액이 균등 분할이며 한도가 아닌 제안일 뿐이라고 설명합니다. 배너를 사용하여 선택한 기간의 남은 금액을 해석합니다. 이는 신용 한도를 나타내지 않습니다.

   라이선스 시작일 기념일에 소비된 크레딧이 재설정되었습니다. 미사용 학점은 이월되지 않습니다.

1. 사용 차트를 검토합니다.

   * **[!UICONTROL 누적 사용]**&#x200B;은(는) 선택한 기간에 사용된 크레딧의 총 실행 횟수를 보여줍니다.
   * **[!UICONTROL 일별 사용]**&#x200B;은(는) 선택한 기간에 매일 사용되는 크레딧을 표시합니다. 파선은 일별 평균을 보여 줍니다.
   * **[!UICONTROL 월별 합계]**&#x200B;는 연간 라이선스 기간의 각 달에 사용된 크레딧을 보여 줍니다. 조회할 월을 선택합니다. 첫 번째 달은 라이선스 기간이 두 달 남짓 시작되는 경우 그 달의 일부만 포함할 수 있습니다.

   <!-- FLAG: Confirm the other period types in the first dropdown menu and whether "Used" compares to the same days of the previous month. -->

1. **[!UICONTROL 할당]**&#x200B;을 클릭합니다.
1. 사용자 표를 검토합니다.

   이 페이지에는 사용이 재설정되는 날짜와 제한이 마지막으로 업데이트된 날짜와 시간이 표시됩니다. 이 테이블에는 다음 열이 있습니다.

   * **[!UICONTROL 사용자]**&#x200B;이(가) 각 사용자의 이름과 전자 메일 주소를 표시합니다. 열 머리글을 클릭하여 테이블을 정렬합니다.
   * **[!UICONTROL 이번 달 크레딧]**&#x200B;은 사용자가 이번 달에 사용한 크레딧을 보여 줍니다.
   * **[!UICONTROL 월별 제한]**&#x200B;은 사용자의 제한을 보여주거나 사용자가 면제될 경우 **[!UICONTROL 제한 없음]**&#x200B;을 보여줍니다.
   * **[!UICONTROL % 제한]**&#x200B;은(는) 진행률 표시줄에 사용자가 사용한 제한의 백분율을 보여줍니다.
   * **[!UICONTROL 상태]**&#x200B;은(는) 사용자가 **[!UICONTROL 활성]**, **[!UICONTROL 비활성]**&#x200B;인지 또는 한도(**[!UICONTROL 한도 도달]**)에 도달했는지 여부를 표시합니다.

   표 위의 카운터는 나열된 사용자 수를 보여줍니다(예: 126명 중 50명). 사용자를 찾으려면 **[!UICONTROL 검색]**&#x200B;에 이름 또는 전자 메일 주소를 입력하세요.

   <!-- FLAG: Confirm whether the table can be filtered or exported as a CSV file (PRD V1), and whether the 50 of 126 counter means paging or a loaded subset. Groups aren't in the December release. -->

   <!-- TODO: Add screenshot of the usage view with data. A production-like environment is needed. -->

제한 설정으로 이동하려면 **[!UICONTROL 개요]** 탭에서 **[!UICONTROL 제한 관리]**&#x200B;를 클릭합니다.

<!-- FLAG: Confirm where Manage limits leads. -->

>[!NOTE]
>
>동료에 표시된 점수는 동료의 점수만 계산합니다. [!DNL Adobe Experience Platform] 라이선스 사용의 총 AI 크레딧에는 [!DNL Adobe Experience Manager]의 크레딧과 같은 다른 에이전트의 크레딧도 포함됩니다. 그 이유로 두 숫자는 다르다.

## 월별 크레딧 제한 설정 {#set-credit-limits}

월별 크레딧 한도를 설정하여 각 사용자가 소비할 수 있는 크레딧의 수를 제어합니다. 한 사용자, 선택한 사용자 또는 모든 사용자에 대한 제한을 설정할 수 있습니다. 연간 라이선스 기간에 관계없이 각 UTC(달력 월)의 시작 시 제한이 재설정됩니다. **[!UICONTROL 할당]** 탭에는 다음 재설정 날짜가 표시됩니다.

1. [신용 관리 열기](#open-credit-management).
1. **[!UICONTROL 할당]**&#x200B;을 클릭합니다.

   ![월별 한도와 모든 사용자에 대한 제한 설정 단추가 있는 사용자 테이블을 표시하는 할당 탭입니다.](./assets/credits-allocation.png)

   이 표에는 Coworker에 액세스할 수 있는 사용자와 기술(서비스) 계정이 나와 있습니다. 동료로부터 차단된 사용자는 자격이 없으며 크레딧을 받지 못합니다.

   <!-- FLAG: PRD says technical accounts are IMS users, are eligible, and get no special experience in Phase 1. -->

1. 제한을 설정할 사용자를 선택하십시오.

   * 한 명의 사용자를 선택하려면 해당 사용자의 행에서 편집 아이콘을 클릭합니다.
   * 여러 사용자를 선택하려면 각 사용자 옆의 확인란을 선택한 다음 **[!UICONTROL 제한 설정]**&#x200B;을 클릭합니다. 사용자를 찾으려면 **[!UICONTROL 검색]**&#x200B;에 이름 또는 전자 메일 주소를 입력하세요.
   * 모든 사용자를 선택하려면 **[!UICONTROL 모든 사용자에 대한 제한 설정]**&#x200B;을 클릭하세요.

   <!-- FLAG: The screenshot shows the row edit icon, the row checkboxes, and Set limit for all users, but not the dialog that opens or a Set limit button after you select rows. Confirm the labels and flow for each entry point. -->

1. 다음 옵션 중 하나를 선택합니다.

   * **[!UICONTROL 사용자 지정 제한]:** 선택한 사용자가 매달 사용할 수 있는 크레딧 수를 입력합니다. 예를 들어 선택한 50명의 사용자를 매월 100학점으로 제한하려면 100을 입력합니다. 사용자가 Coworker를 열 수 있도록 허용하지만 프롬프트를 제출하지 못하도록 차단하려면 0을 입력합니다.
   * **[!UICONTROL 제한 없음]:** 선택한 사용자를 제한에서 제외합니다. 사용은 계속 추적됩니다. 경영진 또는 관리자와 같이 동료가 수행할 수 있는 작업을 탐색해야 하는 사용자에게 이 옵션을 사용합니다.

   <!-- FLAG: The demo noted this interface is still being revised. Confirm the button and option labels. PRD describes a default rule for all users with an option "Overwrite existing custom limits" (custom limits are kept unless selected), and a 1x to 10x multiplier. Confirm whether these appear in the December UI. -->

1. 선택 사항의 요약을 검토합니다.
1. **[!UICONTROL 적용]**&#x200B;을 클릭합니다.

   이제 사용자 목록에 선택한 각 사용자에 대한 월별 제한이 표시됩니다.

   <!-- TODO: Add screenshot of the limit options and review summary. -->

## 경고 및 제한 이해 {#alerts-and-enforcement}

Coworker는 사용량이 월 제한에 근접하면 사용자와 관리자에게 알리고 사용자가 해당 제한에 도달하면 제한을 적용합니다. 경고는 제한을 설정한 후에만 시작됩니다.

| 사용 | 사용자에게 표시되는 항목 | 관리자가 받는 항목 |
| --- | --- | --- |
| 한도의 80% 또는 90% | 매월 임계값당 한 번씩 프롬프트 막대 및 알림 위의 경고. | 조직의 첫 번째 사용자가 80%에 도달하면 관리자는 즉시 알림을 받습니다. 이후 사용자는 주간 요약에 표시됩니다. |
| 한도의 100% | 새 프롬프트가 차단됩니다. 프롬프트 바가 비활성화되고 연락할 사람이 있는 메시지가 표시됩니다. | 주별 요약에는 제한에 도달한 사용자가 포함됩니다. |

다음 사항에 주의하십시오.

* 이미 시작된 프롬프트는 사용자가 한도를 초과하더라도 항상 완료됩니다. 동료는 각 프롬프트가 시작되기 전에 한도를 확인합니다.
* 블록은 사용자가 제한을 초과한 후 최대 20분 후에 적용될 수 있습니다.
* 주간 요약은 월요일 09:00 UTC에 전송됩니다. 개인 이름이 없는 사용자의 수가 한도의 80% 이상이고 수가 100%로 표시됩니다. 요일이나 시간은 변경할 수 없습니다.
* 알림은 각 개인이 알림 기본 설정에서 선택한 채널로 이동합니다. 사용자 및 관리자는 전용 이메일을 받지 못합니다.
* 조직 수준의 경고(예: 전체 조직이 라이선스 크레딧의 80%에 도달했을 때)는 아직 사용할 수 없습니다.

<!-- FLAG: PRD A4 and E1. Confirm the blocked-user message text (PRD: under review), and that the Monday 09:00 UTC default is customer-facing. -->

사용자가 차단되면 조직의 관리자 및 해당 사용자의 이름과 이메일 주소가 나열된 대화 상자를 열 수 있습니다. 사용자가 계속 사용할 수 있도록 하려면 [월별 제한을 높이거나 제거하십시오](#set-credit-limits).

<!-- FLAG: Confirm that raising or removing the limit takes effect immediately (PRD notes up to 20 minutes of lead time for enforcement). -->

## 이 주제에 대한 추가 도움말 {#more-help}

* [동료에 대한 액세스 제어](./access-control.md)
* [동료가 이벤트 감사](./audit.md)
