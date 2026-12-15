# 基于SpringBoot+Vue的基于SpringBoot制造企业保密管理体系构建

**项目编号** `A-097`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-097，基于SpringBoot+Vue的基于SpringBoot制造企业保密管理体系构建」。具体材料以回复为准。

## 项目简介

随着制造业信息化程度不断提升，企业内部涉密信息的安全管理面临严峻挑战。本系统基于 SpringBoot + Vue 前后端分离架构，构建一套覆盖终端安全、文件保密、流程审批、零信任防护等多维度的企业保密管理体系，为制造企业提供全方位的安全管理解决方案。

为管理员提供流程、申请、用户、公共、文件、菜单等后台管理能力，保证基础数据可维护、业务记录可追溯。

#### 适用角色

- **系统管理员**　拥有全部权限，管理用户、设备、系统配置、防护策略。
- **审批人**　负责各类流程的审批操作。
- **普通用户**　使用终端功能，发起流程申请，查看个人相关数据。

#### 核心功能

待办流程数（从 workflow_task 表统计当前用户 task_status=0 的数量）。

**设备列表与详情**

- **功能描述**　以列表形式展示所有受管设备的基本信息和在线状态。
- 后端定时任务（@Scheduled，每60秒执行一次）扫描设备表，超过90秒未收到心跳的设备自动标记为"离线"。

- **功能描述**　展示被系统检测并隔离的病毒文件列表，支持恢复和删除操作。

- **功能描述**　展示系统安全相关的审计日志，支持多条件查询和导出。

**故障诊断**

- **功能描述**　对客户端和网络进行一键诊断，检测各项服务是否正常。
- **系统环境**　检查JDK版本、操作系统信息（System.getProperty()），校验是否满足最低要求。
- **虚拟网卡服务**　通过 NetworkInterface.getNetworkInterfaces() 检查本机网卡列表是否正常。
- **访问控制网关地址**　通过 InetAddress.getByName(gatewayIp).isReachable(3000) 真实ping配置的网关地址。

- **访问应用服务器**　通过 HttpURLConnection 请求本系统后端健康检查接口 /actuator/health。

- **功能描述**　用户对需要外发的文件发起制作申请，经审批后方可外发。

- **下载防护开启时**　文件上传接口额外执行文件类型黑名单校验（.exe/.bat/.cmd/.vbs等）。

- **功能描述**　管理员统一管理各终端的防护策略模板，并下发到指定设备。

#### 业务流程与规则

- **填写访客信息**　到访公司、访客类型（供应商/客户）、来访单位、进入区域（车间/外围设施/弱电间/天台夹层/机房）、是否进入量产车间、开放原因。

**新建流程 — 门禁权限申请审批**

- **填写申请信息**　填单人姓名、联系电话、填单人公司、申请人类型（员工/供应商）、门禁类型（弱电间/其它门禁/天台夹层/考勤打卡权限/机房/厂房权限申请）。
- **数据表**　access_apply（门禁权限申请表）。

- **功能描述**　发起特权账号权限申请或变更审批流程。

- **填写申请信息**　申请人姓名、部门、电话、公司、提货人、发货地、总件数、车牌、物品去向（厂内/厂外）、放行审批人、是否包含存储介质、出厂原因、厂外地点。

- **功能描述**　管理员查询所有流程实例，普通用户仅查询自己相关的。

#### 系统设计

- **数据表**　diagnose_config（诊断配置表 — 存储网关地址等可配置项）。

请求自上而下穿过各层，返回值再自下而上封装。跨域、登录态校验等横切逻辑放在拦截器 / 中间件中统一处理，避免在每个接口里重复编写。

## 界面截图

[![演示视频 00:10](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-097/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-097/01.jpg)
[![演示视频 00:12](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-097/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-097/02.jpg)

[![演示视频 00:17](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-097/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-097/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-097/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-097/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-097/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-097/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-097/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-097/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-097/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-097/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-097/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-097/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-097/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-097/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-097/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-097/10.jpg)

图片来自项目原始截图、演示视频截帧。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-097」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
