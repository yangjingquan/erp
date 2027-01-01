# ERP 管理系统

基于 Vue 3 + Vite + Element Plus + Vue Router 4 + Pinia + ECharts，以及 Python FastAPI + SQLAlchemy ORM + MySQL 8.0 的私有化企业 ERP 工程。

当前实现顺序为：一期核心 → 二期生产/CRM/质检/人事 → 三期高级功能底座。当前工作区已完成一期可运行主链路；二期生产制造、高级库存（WMS）、质量闭环、成本、人事薪资、CRM 等模块已形成业务闭环；三期集团化、BI、OCR、AI 预警、低代码等仅搭建底座骨架，模块注册表中默认未启用。

## 1. 环境要求

- macOS/Linux/Windows 均可部署。
- Python 3.11 或更高版本。
- Node.js 20 或更高版本，npm 10 或更高版本。
- Docker Desktop，以及本地 MySQL 8.0 容器 `shop-mysql`，监听 127.0.0.1:3306。
- 不要求宿主机安装 mysql/mysqldump 客户端，初始化、备份和恢复均通过容器执行。

## 2. 固定配置

~~~text
数据库地址：127.0.0.1:3306
数据库名称：erp
数据库账号：root
数据库密码：changeme_root
后端端口：8085
前端端口：5176
~~~

生产环境请修改 backend/.env.example 中的 JWT_SECRET_KEY，并复制为 backend/.env。数据库账号密码也可以通过 DATABASE_URL 修改，但默认配置与 database/init.sql 保持一致。

## 3. 初始化数据库

确认 Docker 容器已启动后执行：

~~~bash
docker start shop-mysql 2>/dev/null || true
docker exec -i shop-mysql mysql --user=root --password=changeme_root --default-character-set=utf8mb4 < database/init.sql
~~~

脚本会自动创建 erp 数据库、一期业务表、配置表、日志表和二三期扩展基座，并写入默认权限与编号规则。脚本可重复执行。

已有数据库不需要重跑完整初始化脚本，可按顺序执行版本化迁移：

~~~bash
docker exec -i shop-mysql mysql --user=root --password=changeme_root --default-character-set=utf8mb4 < database/migrations/001_platform_workbench.sql
docker exec -i shop-mysql mysql --user=root --password=changeme_root --default-character-set=utf8mb4 < database/migrations/002_document_department_scope.sql
docker exec -i shop-mysql mysql --user=root --password=changeme_root --default-character-set=utf8mb4 < database/migrations/003_event_outbox_compatibility.sql
docker exec -i shop-mysql mysql --user=root --password=changeme_root --default-character-set=utf8mb4 < database/migrations/005_quality_capa.sql
docker exec -i shop-mysql mysql --user=root --password=changeme_root --default-character-set=utf8mb4 < database/migrations/006_production_routing_capacity.sql
docker exec -i shop-mysql mysql --user=root --password=changeme_root --default-character-set=utf8mb4 < database/migrations/006_spc_closed_loop.sql
docker exec -i shop-mysql mysql --user=root --password=changeme_root --default-character-set=utf8mb4 < database/migrations/007_finance_ledger_production_cost.sql
docker exec -i shop-mysql mysql --user=root --password=changeme_root --default-character-set=utf8mb4 < database/migrations/008_unified_document_operations.sql
docker exec -i shop-mysql mysql --user=root --password=changeme_root --default-character-set=utf8mb4 < database/migrations/009_p1_control_loops.sql
docker exec -i shop-mysql mysql --user=root --password=changeme_root --default-character-set=utf8mb4 < database/migrations/010_p2_multi_org_platform_currency.sql
docker exec -i shop-mysql mysql --user=root --password=changeme_root --default-character-set=utf8mb4 < database/migrations/011_p3_bi_reports.sql
docker exec -i shop-mysql mysql --user=root --password=changeme_root --default-character-set=utf8mb4 < database/migrations/012_p0_execution_controls.sql
docker exec -i shop-mysql mysql --user=root --password=changeme_root --default-character-set=utf8mb4 < database/migrations/013_p0_page_catalog.sql
docker exec -i shop-mysql mysql --user=root --password=changeme_root --default-character-set=utf8mb4 < database/migrations/014_p0_completion.sql
docker exec -i shop-mysql mysql --user=root --password=changeme_root --default-character-set=utf8mb4 < database/migrations/015_p1_p2_extensions.sql
docker exec -i shop-mysql mysql --user=root --password=changeme_root --default-character-set=utf8mb4 < database/migrations/016_supplier_quality_closed_loop.sql
docker exec -i shop-mysql mysql --user=root --password=changeme_root --default-character-set=utf8mb4 < database/migrations/017_supplier_quality_source_snapshot.sql
docker exec -i shop-mysql mysql --user=root --password=changeme_root --default-character-set=utf8mb4 < database/migrations/018_quality_cost_closed_loop.sql
docker exec -i shop-mysql mysql --user=root --password=changeme_root --default-character-set=utf8mb4 < database/migrations/019_customer_claim_closed_loop.sql
docker exec -i shop-mysql mysql --user=root --password=changeme_root --default-character-set=utf8mb4 < database/migrations/020_eam_service_closed_loop.sql
docker exec -i shop-mysql mysql --user=root --password=changeme_root --default-character-set=utf8mb4 < database/migrations/021_tax_rate_bounds.sql
docker exec -i shop-mysql mysql --user=root --password=changeme_root --default-character-set=utf8mb4 < database/migrations/022_p0_inventory_integrity.sql
docker exec -i shop-mysql mysql --user=root --password=changeme_root --default-character-set=utf8mb4 < database/migrations/023_p0_voucher_integrity.sql
docker exec -i shop-mysql mysql --user=root --password=changeme_root --default-character-set=utf8mb4 < database/migrations/024_p0_workflow_integrity.sql
docker exec -i shop-mysql mysql --user=root --password=changeme_root --default-character-set=utf8mb4 < database/migrations/025_p1_fiscal_period_integrity.sql
docker exec -i shop-mysql mysql --user=root --password=changeme_root --default-character-set=utf8mb4 < database/migrations/026_organization_number_rules.sql
docker exec -i shop-mysql mysql --user=root --password=changeme_root --default-character-set=utf8mb4 < database/migrations/027_all_org_number_rules.sql
docker exec -i shop-mysql mysql --user=root --password=changeme_root --default-character-set=utf8mb4 < database/migrations/028_extended_document_number_rules.sql
~~~

上述列出的迁移可直接重复执行。系统业务时区默认为 `Asia/Shanghai`，MySQL 会话固定为 `+08:00`。仅当已确认旧库所有 `DATETIME` 都是 UTC 并完成备份后，才执行 `database/migrations/004_local_timezone.sql`；它会且只会一次性将历史时间平移 8 小时，不能用于混合存储了 UTC 和本地时间的数据库。业务附件存储在 `backend/var/attachments`，数据库保存受组织权限保护的元数据与文件键。

默认超级管理员：

~~~text
用户名：admin
密码：Admin@123
~~~

密码只以 bcrypt 哈希存储。首次登录后请立即修改密码。

如果数据库未初始化，后端日志会输出：

~~~text
ERP 数据库未初始化，请先执行 database/init.sql
~~~

## 4. 启动后端

~~~bash
cd backend
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
python -m uvicorn app.main:app --host 127.0.0.1 --port 8085 --reload
~~~

接口文档：http://127.0.0.1:8085/docs

健康检查：http://127.0.0.1:8085/api/health

启动时会检查 MySQL 连接和核心 schema。数据库暂时不可用时 API 进程仍能启动，但会在日志中给出明确提示；业务请求需要数据库可用。

## 5. 启动前端

~~~bash
cd frontend
npm install
cp .env.example .env
npm run dev
~~~

打开 http://127.0.0.1:5176。

前端通过 Axios 自动向 API 请求添加 JWT；Token 失效后清理本地登录状态并返回登录页。开发环境使用相对路径 `/api`，由代理转发到 8085。生产构建必须设置 `VITE_API_BASE_URL`（完整的 http/https 地址），构建门禁会拒绝缺失配置以及 `localhost`/`127.0.0.1` 地址，并扫描最终 bundle。

## 6. 功能总览

按业务域列出系统当前实际具备的功能。后端约 400+ 接口、27 个路由模块；前端 76 个业务页面，按 22 个业务域分组。各模块的闭环程度见第 10 节。

### 平台与系统

- 登录（滑块验证码）、JWT 双 Token、多组织切换、个人中心改密。
- 菜单/按钮/行级数据权限（RBAC + 数据范围）；部门、角色、用户、菜单管理。
- 可配置多级审批流引擎与"我的待办"任务。
- 统一单据工作台与单据中心：后端分页筛选、状态统计、动态状态动作、上下游关联、流程时间线、评论和真实附件，覆盖销售、采购、库存、生产、质量和财务核心单据，支持 URL 筛选、保存视图、批量状态操作和后台 CSV 导出。
- 顶部通知中心（未读与业务跳转）、全局关键词检索、Dashboard 经营看板、BI 报表中心。
- 配置化编号规则、字段定义、打印模板（含渲染）和全局参数。
- 操作日志、登录日志、数据库备份恢复。
- API 客户端（OpenAPI）与事件订阅（Webhook 推送、事件发件箱重试）。
- 前端写请求自动携带 `Idempotency-Key`，后端保存 24 小时幂等响应；错误响应提供 `message`、`field_errors` 和 `trace_id`。
- 浅色/暗黑主题、侧栏收起、移动端响应式界面和 ECharts 看板。

### 基础资料

- 物料、客户、供应商、仓库、单位、税率档案；Excel 导入导出和重复编码/名称校验。

### 销售

- 销售报价（可转订单）、销售订单（提交/审批/反审批）、销售出库、销售退货（红字回写）、应收和收款核销。

### 采购

- 采购申请（可转订单）、采购订单、采购入库、采购退货、应付和付款核销。

### 库存

- 基础：库存台账、库存流水、调拨、盘点、安全库存预警；库存余额按流水重算，不允许直接修改。
- 高级（WMS）：库位、批次、FIFO 成本层出入库、预留/释放（ATP 可用量）、批次追溯、移动扫码作业、仓库作业任务（可由单据生成）、拣选波次、呆滞料分析。

### 生产制造

- 基础数据：BOM（多层展开、导入、审批）、工艺路线、工作中心、产能日历与负荷分析。
- 计划：MPS 主生产计划、MRP 运算（净需求 = 毛需求 - 库存 - 在途 + 安全库存）、计划订单确认（含批量）、计划运行对比、计划异常处理、计划控制塔。
- 执行：生产工单全生命周期（创建/发布/齐套检查/领退料/报工/完工/取消/成本归集，完工自动结转并记录标准成本差异）、委外订单、工序排程、替代料、工单异常处置。

### 质量管理

- 质检方案与检验（含按计划抽检）、缺陷目录。
- 不合格 NCR/CAPA 闭环：责任人和期限、调查、根因与处置、纠正/预防措施、完成证据、逾期提示和关闭校验。
- SPC 失控异常闭环（遏制→根因→措施→复测→恢复）。
- 供应商质量（含来源快照）、质量成本、客户投诉与索赔追溯。

### 财务

- 总账：会计科目、核算维度、会计期间（含关账清单）、手工凭证记账/冲销、按单据源自动生成凭证、凭证完整性校验。
- 资金：应收/应付/账龄、收款付款核销、银行账户、银行对账单导入与自动对账、往来对账单。
- 费用报销（联动审批流）、固定资产与月度折旧、预算、资金预测。
- 多币种与汇率换算、财务控制中心。

### 成本

- 费用分摊（按数量/金额/工时分摊到项目并过账）、项目成本归集、成本期间关账与重开（与总账期间联动）。

### CRM

- 线索管理（转化）、商机管理（阶段流转、输单原因、跟进记录、赢单回写订单）、客户 360 视图。

### 人事

- 员工档案、考勤、请假（状态流转）、薪资核算（按考勤/请假计算 → 审批 → 发放 → 自动凭证）。
- 招聘、绩效、福利为骨架级 CRUD。

### 扩展域（二/三期骨架，闭环程度不一）

- PLM 工程变更（产品版本生命周期、变更影响分析）、SRM 询价/报价对比/供应商评分、项目 WBS/里程碑/成本归集看板、EAM 设备资产/维修工单/保养计划（自动生成工单）、售后服务合同/服务工单（SLA、满意度）、税务与发票。
- 集团成员与内部交易、低代码对象定义（发布）、指标与指标解释、AI 预警（规则式扫描）、BI 报表定义与运行、运输单、OCR 发票（模拟识别，存储识别结果与置信度）——目前为底座骨架，模块注册表中默认未启用。

### 核心业务链路

销售完整业务链路：

~~~text
销售订单 → 审核 → 销售出库 → 库存减少 → 应收形成 → 收款核销 → 自动凭证
~~~

采购完整业务链路：

~~~text
采购订单 → 审核 → 采购入库 → 库存增加 → 应付形成 → 付款核销 → 自动凭证
~~~

生产闭环业务链路：

~~~text
BOM/工艺/产能 → MPS → MRP → 计划订单确认 → 工单执行（领料/报工/齐套） → 完工结转 → 委外
~~~

## 7. 备份与恢复

备份使用 `shop-mysql` 容器，并输出到宿主机文件：

~~~bash
mkdir -p backend/var/backups
docker exec shop-mysql mysqldump --user=root --password=changeme_root --single-transaction --routines --triggers --databases erp > backend/var/backups/erp-$(date +%Y%m%d%H%M%S).sql
~~~

恢复必须经过二次确认，并使用有效 .sql 文件：

~~~bash
docker exec -i shop-mysql mysql --user=root --password=changeme_root erp < backend/var/backups/erp-YYYYMMDDHHMMSS.sql
~~~

管理端备份/恢复入口会调用后端安全校验。恢复会覆盖当前数据库，执行前应确认备份文件、目标环境和当前业务是否已停止。

## 8. 测试与验证

后端：

~~~bash
cd backend
source .venv/bin/activate
pytest -q
python -m compileall -q app
~~~

前端：

~~~bash
cd frontend
npm test
npm run typecheck
npm run build
~~~

测试覆盖认证、部门/个人数据范围、主数据重复校验和 Excel、编号规则、审批节点、销售/采购状态流及报价/采购申请、库存台账、应收应付、自动凭证、单据全链路追溯、附件/评论/通知、写接口幂等、Dashboard、搜索、备份恢复和一期端到端链路；GAP/DEF 回归用例进一步锁定报价退回商机、退货红字、薪资凭证、扫码收货应付、移动平均成本、费用审批流、往来单位名称、会计期间与单据状态等业务闭环缺口。

## 9. 目录结构

~~~text
backend/
  app/
    api/             FastAPI 路由
    core/            配置、数据库、安全、统一响应
    models/          SQLAlchemy ORM 模型
    schemas/         Pydantic 请求模型
    services/        业务服务与状态流
    repositories/    通用数据访问
    middleware/      请求上下文和异常处理
  tests/
  requirements.txt
frontend/
  src/
    api/             Axios API（25 个模块，与后端路由一一对应）
    components/      通用组件（单据工作台、通知中心、权限按钮、滑块验证码等）
    layouts/         管理布局（权限过滤菜单、全局搜索、主题切换）
    router/          Vue Router 静态路由与权限守卫
    stores/          Pinia 状态（认证、权限、主题）
    views/           业务页面（76 个，按 sales/purchase/inventory/production/
                     quality/finance/cost/crm/hr/plm/srm/eam/projects/analytics/
                     platform/system/settings/workflow 等 22 个业务域分组）
database/init.sql   MySQL 初始化脚本（150+ 张表）
database/migrations/ 版本化迁移脚本
design-qa.md        设计走查记录
deploy/             部署相关
~~~

## 10. 各期完成状态

- 一期（已完成，闭环完整且有测试锁定）：登录权限、基础资料、销售、采购、库存基础、财务总账、审批流、单据中台、系统配置与运维。
- 二期（大部分已形成业务闭环）：生产制造（BOM/MPS/MRP/工单/委外）、高级库存 WMS（库位/FIFO/批次/扫码/波次）、质量闭环（NCR/CAPA/SPC/供应商质量/质量成本/客诉）、成本分摊与期间关账、人事薪资、CRM、多组织与多币种、开放平台（API 客户端与事件订阅）均已实现；PLM、SRM、项目管理、EAM、售后服务、税务合规为有状态机的基础闭环；BI 报表中心为轻量实现。
- 三期（仅底座，未启用）：集团多组织内部交易、BI 框架增强、OCR 发票识别、AI 预警、低代码表单引擎、APS/MES/WMS/SRM 对接层——目前只有表结构与基础 CRUD 骨架，`ext_module_registry` 模块注册表中标记为未启用（enabled=0）。

后续方向：二期剩余深化（呆滞库存策略、移动作业全场景、成本月结增强、经营看板增强）与三期能力逐步启用。

## 11. 当前验证状态

当前环境已使用 Docker `shop-mysql`（MySQL 8.0.46）完成真实数据库初始化、ORM 字段契约检查、列表接口回归和 SQL 备份验证。自动化业务测试仍使用 SQLite 内存数据库，以保持测试快速、可重复；启动后端时会额外检查真实 MySQL 连通性和核心 schema。

后端启动时还会执行运行时兼容迁移（自动补齐新增列、表和编号规则等，见 `app/services/runtime_migrations.py`），因此旧库在多数情况下无需手工执行全部迁移脚本。第 6、10 节的功能与完成度描述基于当前代码盘点；各扩展模块的实际闭环程度以对应服务层实现和测试覆盖为准。
