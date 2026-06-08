# 文件夹结构

这是一个通用结构，可以按个人情况增删目录。

```text
00_LifeOS/
├── 00_Self/
│   ├── 01_Values/
│   ├── 02_Yearly_Theme/
│   ├── 03_Life_Review/
│   ├── 04_State_Journal/
│   └── 05_Operating_System/
├── 01_Health/
│   ├── 01_Exercise/
│   ├── 02_Sleep/
│   ├── 03_Checkups/
│   └── 04_Nutrition/
├── 02_Relationships/
│   ├── 01_Family/
│   ├── 02_Partner/
│   ├── 03_Children/
│   └── 04_Close_Friends/
├── 03_Finance/
│   ├── 01_Personal_Finance/
│   ├── 02_Assets/
│   └── 03_Passive_Income/
├── 04_Growth/
│   ├── 01_Reading_Notes/
│   ├── 02_Courses/
│   └── 03_Learning_Projects/
├── 05_Experience/
│   ├── 01_Travel/
│   ├── 02_Hobbies/
│   └── 03_Bucket_List/
└── 10_Work_and_Creation/
    ├── 00_Command_Center/
    │   ├── 01_Strategy/
    │   ├── 02_Progress/
    │   │   ├── 01_Milestones_and_OKRs/
    │   │   ├── 02_Weekly_Plan/
    │   │   └── 03_Current_Mainline/
    │   ├── 03_Reviews/
    │   │   ├── 01_Weekly_Review/
    │   │   ├── 02_Monthly_Review/
    │   │   └── 03_Decision_Log/
    │   └── 04_Strategy_Discussions/
    ├── 01_Ideas_Research_Learning/
    │   ├── 01_Idea_Backlog/
    │   ├── 02_Industry_Insights/
    │   ├── 03_Research_Projects/
    │   ├── 04_Learning_Notes/
    │   └── 05_Quick_Captures/
    ├── 02_Content/
    │   ├── 01_Drafts/
    │   ├── 02_Published/
    │   └── 03_Content_Templates/
    ├── 03_Audience_and_Community/
    │   ├── 01_Platform_Data/
    │   ├── 02_Community/
    │   └── 03_Growth_Campaigns/
    ├── 04_Products_and_Conversion/
    │   ├── 01_Product_System/
    │   ├── 02_Sales_Materials/
    │   └── 03_Conversion_Data/
    ├── 05_Products_and_Delivery/
    │   ├── 01_Programs/
    │   ├── 02_Courses/
    │   └── 03_Product_Assets/
    ├── 06_Projects/
    │   ├── 01_Active/
    │   └── 02_Closed/
    ├── 07_Contacts/
    │   ├── 01_Participants/
    │   ├── 02_Leads/
    │   ├── 03_Partners/
    │   └── 04_Key_Relationships/
    ├── 08_Brand_Assets/
    │   ├── 01_Visual_Guidelines/
    │   ├── 02_Bio_and_Profile/
    │   └── 03_Media_Assets/
    ├── 09_Process_and_Tools/
    │   ├── 01_SOPs/
    │   └── 02_Tool_Library/
    │       ├── 01_Problems_and_Products/
    │       ├── 02_Research/
    │       ├── 03_Content_Production/
    │       ├── 04_Publishing_and_Conversion/
    │       └── 05_Material_Processing/
    ├── 10_Contracts_and_Finance/
    │   ├── 01_Contracts_Register/
    │   ├── 02_Payments_and_Invoices/
    │   ├── 03_Revenue_Sharing/
    │   └── 04_Tax/
    ├── 11_Team_Collaboration/
    │   ├── 01_Meeting_Notes/
    │   ├── 02_Partner_Collaboration/
    │   ├── 03_Recruiting/
    │   └── 04_Roles_and_Responsibilities/
    └── 99_Inbox/
```

## 结构原则

| 原则 | 说明 |
|---|---|
| 人生先于工作 | 工作和创作只占一个分区，不是整个人生。 |
| 连续 vs 一次性 | 持续运营的事情放入职能库；有始有终的事情放入项目。 |
| 项目留结果，方法进库 | 项目结束后，把可复用的方法、话术、模板、工具沉淀到 `09_Process_and_Tools/`。 |
| 隐私默认收紧 | 情绪、关系、财务等文件夹不进入自动扫描。 |

## 项目内部结构

每个项目建议使用四段式：

```text
06_Projects/
└── 01_Active/
    └── 01_2026_Client_Project/
        ├── 01_Pursue/
        ├── 02_Plan/
        ├── 03_Deliver/
        └── 04_Close/
```

| 文件夹 | 放什么 |
|---|---|
| `01_Pursue/` | 背景调研、需求理解、提案、报价、商务往来、合同副本 |
| `02_Plan/` | SOW、排期、里程碑、变更记录、会议纪要 |
| `03_Deliver/` | 交付物、过程文档、阶段成果、客户确认件 |
| `04_Close/` | 结项总结、反馈、验收、收款确认、可沉淀清单 |
