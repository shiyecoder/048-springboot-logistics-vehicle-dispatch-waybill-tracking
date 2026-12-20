# 物流车辆调度与运单跟踪管理系统

**项目编号** `048`  
**技术栈** Spring Boot / Vue / MySQL

**项目源码收费出售。** 需要源码、SQL 或配套资料，请通过[购买说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「购买项目 048，物流车辆调度与运单跟踪管理系统」。具体价格、材料清单与交付方式以双方确认为准。

## 项目简介

面向中小型公路物流企业，管理客户运输需求、运单、车辆和驾驶员资质、人工调度、装卸节点、在途状态、回单、异常费用和线下结算。系统强调可实现的业务台账和调度闭环，不使用自动路径优化、实时 GPS 和大型物流平台接口。

#### 适用角色

- **客户/货主**　提交运输需求、查看运单进度、确认签收和评价服务。
- **调度员**　审核需求、创建运单、选择车辆与驾驶员、调整运输计划。
- **客服/财务人员**　跟进异常、维护费用、登记线下收付款和对账。
- **车队经理/管理员**　管理资源、资质、审批、统计、权限和系统配置。

#### 核心功能

**客户与地址档案**

维护客户名称、联系人、结算周期、信用状态和开票信息。支持按客户查询历史运单、费用、异常和服务评价。

**车辆与驾驶员管理**

维护车辆牌照、车型、核载、容积、能源类型、所属车队和状态。维护驾驶员、驾驶证类型、证件有效期、联系电话和可用状态。

**运输需求与运单**

调度员审核需求，拆分或合并为运单并生成唯一运单编号。运单记录货物要求、计划里程、计划时效和特殊注意事项。

**调度与冲突校验**

调度员为运单选择车辆、驾驶员、计划装货时间和预计到达时间。系统检查车辆核载、车型适配、人员资质、停用状态和时间冲突。调度变更必须填写原因，保留原车辆、原驾驶员和调整时间。

登记实际装货数量、重量、装车时间、现场联系人和货物图片。

**在途节点跟踪**

驾驶员手工上报已装车、已发车、运输中、到达、卸货和签收节点。每个节点记录时间、地点文字、说明和可选图片。客户门户展示运单最新状态和历史节点，不要求实时地图定位。

**异常事件管理**

指定责任人、影响程度、处理时限、处理过程和客户沟通记录。严重货损或延误需车队经理审核处理结果后关闭。

纸质回单可登记寄回、收到、归档状态和存放位置。

**费用与线下结算**

驾驶员提交费用凭证，由调度或财务审核。客户账单按运单汇总。仅登记线下收款、付款和对账状态，不接入在线支付。

**系统管理**

提供用户、角色、菜单、字典、公告、审批参数和日志管理。驾驶员仅查看本人任务，客户仅查看本单位运单，财务不能修改运输节点。

**数据统计需求**

首页展示待调度、运输中、今日到达、异常运单、待回单和当月运费。图表包括运单趋势、客户运量、车辆利用率、准时率、异常类型、线路排行和费用构成。

#### 业务流程与规则

**关键业务流程与规则**

运输需求 → 审核建单 → 车辆驾驶员调度 → 装车发运 → 节点上报 → 签收回单 → 费用对账。车辆载重和容积不得低于货物要求，车辆与驾驶员时间不得冲突。未完成签收复核的运单不能进入最终对账完成状态。

- **主流程**　运单创建→调度配车→装货发车→在途节点→到达签收→费用核对。

#### 系统设计

**技术与运行要求**

统一接口响应、分页、异常、参数校验、时间格式和数据权限。货物、车辆、回单、异常和费用凭证使用文件或图片上传组件。所有列表分页，菜单动态加载，调度和结算关键动作记录日志。

#### 可演示的业务场景

**验收范围**

完成客户需求、运单、资源调度、冲突校验、发运、节点、异常、回单、费用和统计闭环。测试数据覆盖超载拦截、调度冲突、延误、货损、回单退回和跨月结算。不要求 GPS 实时定位、智能路径规划、电子发票、在线支付和大型物流平台对接。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/048/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/048/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/048/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/048/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/048/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/048/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/048/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/048/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/048/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/048/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/048/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/048/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/048/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/048/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/048/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/048/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/048/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/048/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/048/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/048/10.jpg)

### 功能要点

- 客户与地址档案

- 车辆与驾驶员管理

- 运输需求与运单

- 调度与冲突校验

- 装车与发运管理

- 在途节点跟踪

- 异常事件管理

- 回单与签收管理

### 演示视频

原项目包含演示视频。联系时发送「购买项目 048」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
