---
title: 安装Commerce Optimizer连接器并验证同步
description: 使用Adobe CX Enterprise Coworker在Commerce PaaS上安装Commerce Optimizer连接器、启用集成并验证初始目录同步。
feature:
  - Paas
  - Install
  - Integration
  - Catalog Management
topic: Commerce
role: Admin, User
level: Intermediate
doc-type: Technical Video
duration: 328
last-substantial-update: 2026-12-14
jira: KT-23401
product_v2:
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
  - id: d0a3eab4-7b10-4d96-a71e-6c0f8e7b7c87
    internal-label: CX Enterprise
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: ef0c45ae-6bee-4821-a65e-e1e118e8a01c
    internal-label: Commerce Optimizer
  - id: fdae8433-07cd-42e7-acce-738afe63f6bb
    internal-label: Coworker
feature_v2:
  - id: 00451af3-7b97-5414-9992-3a6c269e413f
    internal-label: Paas
  - id: 5a951749-fac9-5bc7-9a98-ebe4ff066437
    internal-label: Cloud
  - id: 6388cf7b-8a81-5248-a1e4-7bb57bbe250f
    internal-label: Install
  - id: bcd8874c-7b93-5596-bdaa-22660e84df14
    internal-label: Deploy
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
  - id: cc04bd17-78d5-5120-8c3d-1b8a57e49280
    internal-label: Integration
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
TQID: https://experienceleague.adobe.com/nryhlpvV5S1RIrVY2wpG7i0vNmt0EMwCsN0IFEX6sC4
source-git-commit: 784cb93358e13c078cb3b29ebcf723c2cc0e10d6
workflow-type: tm+mt
source-wordcount: '229'
ht-degree: 0%
---
# 安装Commerce Optimizer连接器并验证同步

了解Adobe CX Enterprise Coworker如何指导您在云基础架构(PaaS)上的Adobe Commerce上安装Adobe Commerce Optimizer连接器、启用集成以及验证初始目录同步。 此会话在收集连接详细信息和API凭据之后继续系列。

## 此视频面向谁？

* Adobe Commerce管理员
* 设置同事协助的Commerce Optimizer与Commerce后端集成的用户

## 视频内容

* 在VS Code中使用同事的Composer命令和Copilot安装连接器，验证本地更改，并将它们部署到Commerce Cloud环境。
* 使用为连接收集的组织ID、租户ID、客户端ID和客户端密钥，启用与`bin/magento aco:config:init`的集成。 租户ID是Commerce Optimizer实例ID。
* 验证Commerce管理员中的&#x200B;**系统>数据传输>数据馈送同步状态**&#x200B;和Commerce Optimizer中的&#x200B;**数据同步**&#x200B;中的初始同步。

将API凭据设为私人，尤其是客户端密钥。 此连接器演练适用于Adobe Commerce Cloud或自托管的Commerce后端；如果您使用其他Commerce后端，请跳过它。

安装连接器并验证目录同步后，请返回到Co-worker以执行实施的下一个步骤。

>[!VIDEO](https://video.tv.adobe.com/v/3510547?captions=chi_hans&learn=on)
