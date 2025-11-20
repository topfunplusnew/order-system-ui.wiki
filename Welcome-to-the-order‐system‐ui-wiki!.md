# 订单管理系统 - 项目Wiki文档

## 📋 项目概述

订单管理系统是一个基于 Vue 2 的企业级前端应用，采用 Monorepo 架构管理多个包。系统主要用于管理订单、库存、财务、发票等企业核心业务数据。

**项目版本**: 3.8.8  
**作者**: 0434实验室  
**许可证**: MIT  
**Node版本要求**: >=18.20.6

---

## 🏗️ 项目架构

### Monorepo 结构

项目采用 Yarn Workspaces 管理的 Monorepo 架构，包含以下包：

```
order-UI/
├── packages/
│   ├── order-system/        # 主应用 - 订单管理系统核心业务
│   ├── shared/              # 共享代码（工具函数、常量、类型）
│   ├── ui-components/      # 共享UI组件库
│   └── config/             # 共享配置文件（ESLint、Babel、Prettier）
├── package.json            # 根目录配置
└── README.md               # 项目说明
```

### 技术栈

#### 核心框架
- **Vue**: 2.6.12
- **Vue Router**: 3.4.9
- **Vuex**: 3.6.0
- **Element UI**: 2.15.14
- **Ant Design Vue**: 1.7.8 (部分组件)

#### 构建工具
- **Vue CLI**: 4.4.6
- **Webpack**: 5.97.1
- **Babel**: 7.15.0
- **Sass**: 1.32.13

#### 工具库
- **Axios**: 0.28.1 (HTTP请求)
- **ECharts**: 5.4.0 (数据可视化)
- **Quill**: 1.3.7 (富文本编辑器)
- **XLSX**: 0.18.5 (Excel处理)
- **Lodash**: 4.17.21 (工具函数)
- **Day.js**: 1.11.18 (日期处理)

#### 其他重要依赖
- **jsencrypt**: 3.0.0-rc.1 (加密)
- **vue-virtual-scroller**: 1.1.2 (虚拟滚动)
- **umy-ui**: 1.1.7 (表格组件)
- **vform-builds**: 2.2.9 (表单生成器)
- **vue-tour**: 2.0.0 (用户引导)

---

## 📁 目录结构详解

### 主应用 (packages/order-system)

```
src/
├── api/                    # API接口定义
│   ├── system/            # 系统业务API（76个文件）
│   │   ├── goodsOrder.js  # 订单管理
│   │   ├── payment.js     # 付款管理
│   │   ├── inventory.js   # 库存管理
│   │   ├── invoiceIn.js   # 进项发票
│   │   ├── invoiceOut.js  # 销项发票
│   │   └── ...            # 其他业务模块
│   ├── tool/              # 工具类API
│   ├── monitor/           # 监控相关API
│   └── indexdb.js         # IndexedDB封装
├── assets/                # 静态资源
│   ├── icons/            # SVG图标（87个文件）
│   ├── images/           # 图片资源
│   └── styles/           # 全局样式
├── components/           # 业务组件（50+个组件）
│   ├── Pagination/       # 分页组件
│   ├── FileUpload/       # 文件上传
│   ├── ImageUpload/      # 图片上传
│   ├── Editor/           # 富文本编辑器
│   ├── DictTag/          # 字典标签
│   └── ...               # 其他组件
├── views/                # 页面视图
│   ├── dashboard/        # 仪表盘（145个文件）
│   │   ├── components/   # 业务组件
│   │   ├── mixins/       # 混入逻辑
│   │   └── directive/    # 指令
│   ├── system/           # 系统管理（183个文件）
│   ├── monitor/          # 系统监控
│   ├── login.vue         # 登录页
│   └── index.vue         # 首页
├── router/               # 路由配置
├── store/                # Vuex状态管理
│   ├── modules/          # 模块化store
│   │   ├── order.js      # 订单状态
│   │   ├── payment.js    # 付款状态
│   │   ├── inventory.js  # 库存状态
│   │   └── ...           # 其他模块
│   └── getters.js        # 全局getters
├── utils/                # 工具函数
│   ├── request.js        # Axios封装
│   ├── auth.js           # 认证工具
│   ├── dict/             # 字典工具
│   └── order/            # 订单工具
├── plugins/               # 插件
│   ├── auth.js           # 认证插件
│   ├── cache.js          # 缓存插件
│   └── modal.js          # 弹窗插件
├── directive/            # 自定义指令
├── mixins/               # 全局混入
└── main.js               # 入口文件
```

---

## 🎯 核心业务模块

### 1. 订单管理 (GoodsOrder)
- **功能**: 订单创建、编辑、审核、查询
- **相关文件**: 
  - `api/system/goodsOrder.js`
  - `store/modules/order.js`
  - `views/dashboard/components/goodsOrder/`
- **主要特性**:
  - 订单详情管理
  - 订单历史记录
  - 订单审核流程
  - 订单运费管理
  - 订单佣金计算

### 2. 库存管理 (Inventory)
- **功能**: 库存主单、库存明细、出入库管理
- **相关文件**:
  - `api/system/inventory.js`
  - `api/system/inventoryMain.js`
  - `store/modules/inventory.js`
- **主要特性**:
  - 库存主单管理
  - 库存明细查询
  - 出库管理
  - 库存盘点

### 3. 财务管理

#### 3.1 付款管理 (Payment)
- **功能**: 付款申请、付款审核、付款记录
- **相关文件**:
  - `api/system/payment.js`
  - `api/system/paymentApply.js`
  - `store/modules/paymentApply.js`

#### 3.2 收款管理 (ReceiveMoney)
- **功能**: 收款记录、收款对账
- **相关文件**:
  - `api/system/receiveMoney.js`

#### 3.3 借款管理
- **借出款** (BorrowedMoney)
- **借入款** (LendMoney)
- **借出资金回收** (RecoverMoney)
- **贷款还款** (Repayment)

#### 3.4 平账管理 (BalanceAccounts)
- **功能**: 资金平账处理
- **相关文件**:
  - `api/system/BalanceAccounts.js`
  - `store/modules/balanceaccounts.js`

### 4. 发票管理

#### 4.1 进项发票 (InvoiceIn)
- **功能**: 发票购入管理

#### 4.2 销项发票 (InvoiceOut)
- **功能**: 发票售出管理

#### 4.3 其他发票 (InvoiceOther)
- **功能**: 第三方发票管理

### 5. 公司/客户管理 (Company/Customer)
- **功能**: 公司信息、客户信息、供应商管理
- **相关文件**:
  - `api/system/company.js`
  - `api/system/CustomerVisit.js`

### 6. 车辆管理
- **车辆申请** (CarApply)
- **车辆信息** (Cars)
- **车队管理** (Fleet)
- **油卡管理** (OilCard)
  - 油卡充值
  - 油卡消费
  - 油卡资金转移

### 7. 出差管理 (BusinessTrip)
- **功能**: 出差申请、出差报销
- **相关文件**:
  - `api/system/BusinessTrip.js`
  - `api/system/tripReimbursement.js`

### 8. 固定资产管理 (FixedAssets)
- **功能**: 固定资产登记、管理
- **相关文件**:
  - `api/system/fixedAssets.js`
  - `store/modules/fixedassets.js`

### 9. 返利管理 (Rebate)
- **功能**: 订单返利计算和管理

### 10. 银行承兑 (BankAcceptance)
- **功能**: 商业票据管理
- **相关文件**:
  - `api/system/bankAcceptance.js`
  - `store/modules/bankAcceptance.js`

### 11. 系统管理
- **用户管理**: 用户CRUD、角色分配
- **角色管理**: 角色权限配置
- **菜单管理**: 动态菜单配置
- **字典管理**: 数据字典维护
- **参数配置**: 系统参数设置
- **通知公告**: 系统公告管理
- **操作日志**: 操作记录查询
- **登录日志**: 登录记录查询

### 12. 系统监控
- **在线用户**: 在线用户监控
- **定时任务**: 任务调度管理
- **服务监控**: 系统服务状态
- **缓存监控**: 缓存数据管理

---

## 🔧 开发指南

### 环境要求
- **Node.js**: >=18.20.6
- **Yarn**: 推荐使用 Yarn 作为包管理器
- **npm**: >=3.0.0

### 安装依赖

```bash
# 安装所有工作区依赖
yarn install

# 或忽略引擎版本检查
yarn install-order
```

### 开发命令

```bash
# 启动开发服务器（默认端口40080）
yarn order

# 或进入主应用目录
cd packages/order-system
yarn dev
```

### 构建命令

```bash
# 构建测试环境
yarn build
# 或
yarn workspace order-system build:stage

# 构建生产环境
yarn build:prod
# 或
yarn workspace order-system build:prod

# 多版本构建
yarn build:multi          # 测试环境
yarn build:multi:prod    # 生产环境
yarn build:multi:stage   # 预发布环境
```

### 代码规范

#### ESLint
项目使用 ESLint 进行代码检查，配置在 `@order-system/config/eslint-config`

```bash
# 检查代码
yarn lint

# 自动修复
yarn workspace order-system lint:eslint
```

#### Prettier
项目使用 Prettier 进行代码格式化

```bash
# 格式化所有代码
yarn prettier

# 检查格式
yarn prettier:check
```

#### Git Hooks
项目使用 Husky + lint-staged 在提交前自动检查代码

---

## 📦 包说明

### @order-system/order-system
主应用包，包含完整的订单管理系统功能。

**使用方式**:
```javascript
// 在项目中使用
import { someFunction } from '@/utils/xxx';
```

### @order-system/shared
共享工具函数、常量和类型定义。

**使用方式**:
```javascript
import { getToken, setToken } from '@order-system/shared/utils/auth';
import { API_BASE_URL } from '@order-system/shared/constants';
```

### @order-system/ui-components
共享UI组件库，包含可在多个应用中复用的通用组件。

**使用方式**:
```javascript
import { Pagination } from '@order-system/ui-components';
```

### @order-system/config
共享配置文件，包含 ESLint、Babel、Prettier 等工具的配置。

**使用方式**:
- ESLint: 在 `.eslintrc.js` 中 `extends: ['@order-system/config/eslint-config']`
- Babel: 在 `babel.config.js` 中 `require('@order-system/config/babel-config')`

---

## 🔌 API接口

### 请求封装
项目使用 Axios 进行HTTP请求封装，配置文件位于 `src/utils/request.js`

**特性**:
- 自动添加Token认证
- 请求/响应拦截器
- 防重复提交
- 全屏Loading（可配置排除路径）
- 错误统一处理
- 文件下载支持

### API目录结构
```
api/
├── system/              # 业务API（按模块划分）
│   ├── goodsOrder.js   # 订单相关
│   ├── payment.js      # 付款相关
│   ├── inventory.js    # 库存相关
│   └── ...
├── tool/               # 工具类API
├── monitor/            # 监控API
└── indexdb.js          # IndexedDB封装
```

### 请求示例
```javascript
import request from '@/utils/request';

// GET请求
export function getOrderList(query) {
  return request({
    url: '/system/goodsOrder/list',
    method: 'get',
    params: query
  });
}

// POST请求
export function createOrder(data) {
  return request({
    url: '/system/goodsOrder',
    method: 'post',
    data: data
  });
}
```

---

## 🗄️ 状态管理 (Vuex)

### Store模块
项目使用 Vuex 进行状态管理，采用模块化设计：

- **app**: 应用全局状态（侧边栏、设备类型等）
- **user**: 用户信息
- **permission**: 权限路由
- **tagsView**: 标签页管理
- **dict**: 字典数据缓存
- **settings**: 系统设置
- **order**: 订单相关状态
- **paymentApply**: 付款申请状态
- **inventory**: 库存状态
- **balanceaccounts**: 平账状态
- **fixedassets**: 固定资产状态
- **trash**: 回收站状态
- **excel**: Excel导入导出状态
- **attachments**: 附件管理状态
- **bankAcceptance**: 银行承兑状态

### 使用示例
```javascript
// 在组件中使用
import { mapGetters, mapActions } from 'vuex';

export default {
  computed: {
    ...mapGetters('order', ['orderList'])
  },
  methods: {
    ...mapActions('order', ['fetchOrderList'])
  }
}
```

---

## 🛣️ 路由管理

### 路由配置
路由配置文件位于 `src/router/index.js`

**路由类型**:
- **constantRoutes**: 公共路由（登录、404等）
- **dynamicRoutes**: 动态路由（基于权限加载）

### 路由元信息
```javascript
{
  path: '/system/user',
  component: Layout,
  meta: {
    title: '用户管理',
    icon: 'user',
    roles: ['admin'],
    permissions: ['system:user:list'],
    noCache: false,
    breadcrumb: true
  }
}
```

### 权限控制
- 基于角色的访问控制 (RBAC)
- 基于权限标识的细粒度控制
- 路由守卫自动拦截未授权访问

---

## 🎨 组件库

### 全局组件
以下组件已在 `main.js` 中全局注册：

- **Pagination**: 分页组件
- **RightToolbar**: 表格工具栏
- **Editor**: 富文本编辑器
- **FileUpload**: 文件上传
- **ImageUpload**: 图片上传
- **ImagePreview**: 图片预览
- **DictTag**: 字典标签
- **DialogWrapper**: 通用弹窗包装器
- **CustomTableColumn**: 自定义表格列

### 业务组件
位于 `src/components/` 和 `src/views/dashboard/components/` 目录下

---

## 🔐 权限系统

### 认证机制
- 使用 JWT Token 进行身份认证
- Token存储在 Cookie 中
- 请求自动携带 Token

### 权限控制
- **路由权限**: 基于角色和权限标识
- **按钮权限**: 使用 `v-hasPermi` 指令
- **菜单权限**: 动态生成菜单

### 权限指令
```vue
<!-- 按钮权限 -->
<el-button v-hasPermi="['system:user:add']">新增</el-button>

<!-- 角色权限 -->
<el-button v-hasRole="['admin']">管理员操作</el-button>
```

---

## 📝 开发规范

### 命名规范
- **组件**: PascalCase (如 `OrderTable.vue`)
- **文件**: kebab-case (如 `order-table.vue`) 或 camelCase
- **变量/函数**: camelCase
- **常量**: UPPER_SNAKE_CASE

### 目录规范
- `src/views/`: 页面视图（结构保持不变）
- `src/components/`: 业务组件（可逐步迁移到 ui-components）
- `packages/shared/`: 通用工具和常量
- `packages/ui-components/`: 通用UI组件

### 代码规范
- 使用 ESLint 进行代码检查
- 使用 Prettier 进行代码格式化
- 提交前自动运行 lint-staged 检查

---

## 🚀 部署说明

### 开发环境
- **端口**: 40080
- **代理**: 配置在 `vue.config.js` 的 `devServer.proxy`
- **默认代理地址**: `https://devlop.order.project.k3s.ixuni.win/`

### 生产环境构建
```bash
# 构建生产版本
yarn build:prod

# 构建产物位于
packages/order-system/dist/
```

### Docker部署
项目包含 `Dockerfile` 和 `nginx.conf` 配置文件，支持容器化部署。

### 多版本构建
项目支持多版本构建，通过 `build-multi-version.js` 脚本实现。

---

## 🔍 工具和插件

### 已集成的工具
- **版本检查**: 自动检测系统版本更新 (`utils/versionChecker.js`)
- **WebSocket**: WebSocket连接管理 (`utils/websocket.js`)
- **IndexedDB**: 浏览器数据库封装 (`api/indexdb.js`)
- **日志系统**: 日志记录工具 (`utils/order/logger.js`)
- **表格固定列修复**: 自动修复表格固定列错行问题
- **虚拟滚动**: 支持大数据量表格虚拟滚动

### 全局混入 (Mixins)
- **keepAliveDialog**: 弹窗keep-alive支持
- **common_dialog**: 通用弹窗混入
- **columnVisibilityMixin**: 列显隐控制

### 自定义指令
- **v-el-drag-dialog**: 弹窗拖拽
- **v-el-relen-dialog**: 弹窗位置重算
- **v-hasPermi**: 权限判断
- **v-hasRole**: 角色判断

---

## 📊 业务模块详细说明

### 订单模块 (GoodsOrder)
**核心功能**:
- 订单创建、编辑、删除
- 订单审核流程
- 订单详情管理
- 订单历史记录查询
- 订单运费管理
- 订单佣金计算
- 订单发票关联

**相关Store**: `store/modules/order.js`  
**主要组件**: `views/dashboard/components/goodsOrder/`

### 库存模块 (Inventory)
**核心功能**:
- 库存主单管理
- 库存明细查询
- 入库管理
- 出库管理
- 库存盘点
- 库存调整

**相关Store**: `store/modules/inventory.js`  
**主要组件**: `views/dashboard/components/inventory/`

### 财务模块
**付款申请流程**:
1. 创建付款申请
2. 提交审核
3. 审核通过/驳回
4. 付款执行
5. 付款记录

**相关Store**: `store/modules/paymentApply.js`

---

## 🐛 常见问题

### 1. 依赖安装失败
```bash
# 清除缓存重新安装
rm -rf node_modules yarn.lock
yarn install --ignore-engines
```

### 2. 端口被占用
修改 `vue.config.js` 中的 `port` 配置

### 3. 代理配置
修改 `vue.config.js` 中的 `devServer.proxy.target`

### 4. 构建失败
检查 Node 版本是否符合要求（>=18.20.6）

---

## 📚 相关文档

- **README.md**: 项目基本说明
- **REFACTORING.md**: 重构说明文档
- **MIGRATION.md**: 迁移指南
- **attament.md**: 系统服务接口汇总表

---

## 🔄 版本历史

- **v3.8.8**: 当前版本
- 基于 RuoYi-Vue 框架开发
- 采用 Monorepo 架构重构

---

## 👥 团队信息

**开发团队**: 0434实验室  
**仓库地址**: https://gitee.com/y_project/RuoYi-Vue.git

---

## 📄 许可证

MIT License

---

*最后更新时间: 2024年*

