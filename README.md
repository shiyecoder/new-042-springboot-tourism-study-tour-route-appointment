# 基于SpringBoot+Vue的红色旅游研学路线与讲解预约系统

**项目编号** `NEW-042`  
**技术栈** Spring Boot / Vue / MySQL

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 NEW-042，基于SpringBoot+Vue的红色旅游研学路线与讲解预约系统」。具体材料以回复为准。

## 项目简介

提供路线发布、讲解员排班与预约、团体报名、讲解评价与研学证书，路线按主题与时长分级，支持学校批量预约与开票。

红色景点多为纪念馆、旧址，团体研学需要讲解员，但讲解员数量有限、排班靠电话。学校组织的研学路线也缺少标准化课程包，讲解质量参差不齐。

#### 适用角色

- **游客/学校**　浏览路线、预约讲解、团体报名。
- **讲解员**　维护档期、接单、上传讲解稿。
- **场馆管理**　路线与点位、讲解员审核、团体接待。

#### 核心功能

**路线与预约**

- **路线浏览**　按主题、时长、学段筛选，展示点位。
- **讲解预约**　选日期与讲解员时段。
- **团体预约**　提交人数与名单，需管理端确认。

**讲解执行**

- **讲解稿**　讲解员可上传，供内部复用。
- **评价**　团体负责人评价讲解质量。

**场馆运营**

- **讲解员审核**　资质与培训记录。
- **档期管理**　批量设置可讲解时段。
- **工作量统计**　按场次与人数统计补贴。

#### 业务流程与规则

**核心业务流程**

场馆发布研学路线（点位、时长、适合学段、讲解主题）。讲解员维护可讲解时段，管理端审核资质。学校或散客选路线与时段预约，团体需提交人数与名单。到场核销，讲解员按路线带团。结束后评价，学校可申请研学证明。按讲解场次统计讲解员工作量与补贴。

**关键业务规则**

团体预约人数超过 50 人需场馆管理确认。同一讲解员同一时段只能接一个团。研学证明仅对已完成核销的团体开具。

#### 系统设计

- **分层约定**　Controller 只做参数校验与协议转换，业务规则全部落在 Service，Mapper 只负责数据访问。跨表事务在 Service 层用 @Transactional 声明，禁止在 Controller 中开启事务。

#### 业务数据

- **研学路线**　相关记录包括路线名、主题、时长分钟、适合学段、点位 JSON、开放、关闭。
- **讲解员**　相关记录包括姓名、电话、讲解等级、擅长主题、评分、待审、可接单、停用。
- **讲解档期**　相关记录包括讲解员、日期、开始、结束、可约、已约。
- **预约单**　相关记录包括预约号、路线、讲解员、档期、散客、团体、团体名称、人数。
- **研学证明**　相关记录包括预约、学生名单、开具时间、证明文件。

#### 技术栈与数据关联

案例采用 Spring Boot、MyBatis-Plus、Vue 3、Element Plus 和 MySQL。前端按角色提供操作页面、详情和查询入口，后端集中处理数据校验和业务状态，数据库保存流程各阶段产生的记录。阅读项目时可以先用研学路线、讲解员、讲解档期定位核心数据，再对照页面操作前后的记录变化。查看业务页面时，可以把当前状态、提交人和处理结果放在一起核对。同一条记录从办理页面进入汇总查询之后，可以继续按对应业务条件回查详情，便于解释统计结果来自哪些操作。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-042/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-042/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-042/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-042/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-042/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-042/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-042/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-042/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-042/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-042/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-042/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-042/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-042/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-042/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-042/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-042/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-042/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-042/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-042/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-042/10.jpg)

### 功能要点

- 路线与预约

- 讲解执行

- 场馆运营

### 演示视频

原项目包含演示视频。联系时发送「领取项目 NEW-042」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
