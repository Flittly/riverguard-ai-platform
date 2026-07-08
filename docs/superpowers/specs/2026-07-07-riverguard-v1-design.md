# RiverGuard AI Platform v1.0 — 设计文档

> 日期：2026-07-07  
> 项目：长江重点岸段崩岸监测预警智能体  
> 框架底座：TerraSentry Framework（提取中）

---

## 一、项目概述

### 1.1 仓库组织

```
GitHub Org: riverguard-ai
├── riverguard-ai-platform/     ← 元仓库（设计文档、docker-compose、架构图）
├── riverguard-ai-server/       ← Java 后端（多模块单体）
└── riverguard-ai-web/          ← React 前端
```

### 1.2 技术选型

| 层级 | 技术 | 版本 |
|------|------|------|
| 后端语言 | Java | 21 LTS |
| 框架 | Spring Boot | 4.0.x |
| 安全 | Spring Security + JWT | — |
| ORM | MyBatis-Plus | 3.5.17 (`mybatis-plus-spring-boot4-starter`) |
| 数据库 | PostgreSQL | — |
| 构建 | Maven | — |
| 前端语言 | TypeScript | — |
| 前端框架 | React | 19 |
| UI 库 | Ant Design | 5 |
| 状态管理 | Zustand | — |
| 路由 | React Router | 7 |
| 构建工具 | Vite | — |
| UI 风格 | Glassmorphism (frosted glass) | — |

---

## 二、后端架构

### 2.1 多模块结构

```
riverguard-ai-server/
├── pom.xml                              # 父 POM
├── riverguard-common/                   # 共享层
│   └── src/main/java/io/riverguard/common/
│       ├── result/                      # R<T>, PageResult<T>
│       ├── enums/                       # 业务枚举
│       ├── exception/                   # BusinessException, GlobalExceptionHandler
│       └── entity/                      # BaseEntity（@TableId 雪花 + @TableLogic）
├── riverguard-module-system/            # 系统管理域
│   └── src/main/java/io/riverguard/module/system/
│       ├── controller/
│       ├── service/ + impl/
│       ├── mapper/ + resources/mapper/  # MyBatis XML
│       ├── entity/
│       ├── dto/
│       └── config/                      # SecurityConfig, JwtConfig
├── riverguard-server/                   # 启动模块
│   └── src/main/java/io/riverguard/
│       ├── RiverGuardApplication.java
│       └── resources/
│           ├── application.yml
│           └── application-dev.yml
└── docs/sql/                            # 数据库 DDL
```

**依赖方向（单向无循环）：** `server → module-system → common`

### 2.2 API 设计

#### 统一返回体

```json
{ "code": 200, "message": "success", "data": {} }
```

分页：`{ "code": 200, "data": { "records": [...], "total": 100, "page": 1, "size": 20 } }`

#### 认证模块

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | `/api/auth/login` | 登录，返回 JWT |
| POST | `/api/auth/logout` | 登出，token 加入黑名单 |
| GET | `/api/auth/me` | 获取当前用户信息及角色范围 |

#### 用户管理

| 方法 | 路径 | 说明 | 权限 |
|------|------|------|------|
| GET | `/api/users` | 分页列表 | SUPER_ADMIN / ADMIN |
| GET | `/api/users/{id}` | 详情 | SUPER_ADMIN / ADMIN |
| POST | `/api/users` | 新增 | SUPER_ADMIN / ADMIN |
| PUT | `/api/users/{id}` | 修改 | SUPER_ADMIN / ADMIN |
| DELETE | `/api/users/{id}` | 逻辑删除 | SUPER_ADMIN / ADMIN |
| PUT | `/api/users/{id}/roles` | 分配角色 | 需 role_scope 校验 |

#### 角色管理

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/api/roles` | 角色列表 |
| GET | `/api/roles/scopes` | 当前用户可管理的角色范围 |

### 2.3 鉴权方式

使用 `@PreAuthorize` 注解：

```java
@PreAuthorize("hasAnyRole('SUPER_ADMIN', 'ADMIN')")
@GetMapping("/api/users")
public R<PageResult<UserVO>> listUsers() { ... }

@PreAuthorize("hasAnyRole('SUPER_ADMIN', 'ADMIN')")
@PutMapping("/api/users/{id}/roles")
public R<Void> assignRoles(@PathVariable Long id, @RequestBody AssignRoleDTO dto) {
    // Service 层再校验 sys_role_scope
}
```

### 2.4 JWT Token 设计

| 字段 | 说明 |
|------|------|
| userId | 用户 ID |
| username | 用户名 |
| roles | 角色编码列表 |
| iat / exp | 签发/过期时间 |
| jti | 唯一 ID（登出黑名单用） |

### 2.5 异常处理流程

```
Controller → throw BusinessException(ResultCode.XXX)
    → GlobalExceptionHandler 捕获 → 转 R.fail(code, msg)
        → 前端拦截 code≠200 → message.error()
```

---

## 三、数据库设计

### 3.1 表结构

**sys_user**

| 字段 | 类型 | 说明 |
|------|------|------|
| id | BIGINT PK | 雪花算法（ASSIGN_ID） |
| username | VARCHAR(64) UNIQUE | 用户名 |
| password | VARCHAR(256) | BCrypt |
| nickname | VARCHAR(64) | 昵称 |
| phone | VARCHAR(20) | 手机号 |
| email | VARCHAR(128) | 邮箱 |
| status | TINYINT | 0=禁用 1=启用 |
| create_time | TIMESTAMP | — |
| update_time | TIMESTAMP | — |
| deleted | TINYINT | 逻辑删除（@TableLogic） |

**sys_role**

| 字段 | 类型 | 说明 |
|------|------|------|
| id | BIGINT PK | — |
| code | VARCHAR(32) UNIQUE | SUPER_ADMIN / ADMIN / USER |
| name | VARCHAR(64) | 角色名称 |
| description | VARCHAR(256) | 描述 |
| create_time | TIMESTAMP | — |

**sys_user_role**

| 字段 | 类型 | 说明 |
|------|------|------|
| id | BIGINT PK | — |
| user_id | BIGINT FK | — |
| role_id | BIGINT FK | — |
| UNIQUE(user_id, role_id) | — | — |

**sys_role_scope（可配置权限）**

| 字段 | 类型 | 说明 |
|------|------|------|
| id | BIGINT PK | — |
| role_id | BIGINT FK | 当前角色 |
| manageable_role_id | BIGINT FK | 可管理的角色 |

### 3.2 角色层级

| 角色 | code | 可管理角色 |
|------|------|-----------|
| 超级管理员 | SUPER_ADMIN | SUPER_ADMIN + ADMIN + USER |
| 管理员 | ADMIN | USER |
| 普通用户 | USER | — |

权限判断通过查询 `sys_role_scope` 表实现，非硬编码。

---

## 四、前端设计

### 4.1 页面规划（v1.0）

1. **登录页** `/login` — 居中玻璃卡片 + 表单
2. **主布局** `/` — Glass 导航栏 + 侧边栏 + 内容区
3. **用户管理** `/system/user` — CRUD 表格（仅 SUPER_ADMIN / ADMIN 可见）
4. **个人中心** `/profile` — 当前用户信息 + 修改密码

### 4.2 路由守卫

```
<Routes>
  /login          → LoginPage
  AuthGuard:      // token 不存在 → 跳 /login; 过期 → 跳 /login
    MainLayout:
      /           → HomePage
      /system/user → UserPage
      /profile    → ProfilePage
  *               → NotFound
</Routes>
```

### 4.3 状态管理（Zustand）

```typescript
authStore:
  token: string | null
  userInfo: UserInfo | null
  permissions: string[]           // JWT 解析 + /api/auth/me
  manageableRoles: string[]       // /api/roles/scopes
  login() / logout() / fetchUserInfo()
```

### 4.4 Axios 封装

- 请求拦截：附加 `Authorization: Bearer <token>`
- 响应拦截：`code===200` → 返回 data；`code!==200` → message.error() + reject
- 401 自动清除 token → 跳 `/login`
- catch → message.error("网络异常")

### 4.5 Glassmorphism 样式

参照技能 `glassmorphism-ui`，核心：

- 页面背景 `#eef1f6`
- 玻璃面板 `background: rgba(255,255,255,0.15)` + `backdrop-filter: blur(16px)`
- 玻璃卡片：径向渐变光斑 + 多层阴影 + `border-radius: 22px`
- 玻璃按钮：渐变 + 磨砂 + 金色边框
- 侧边栏：`+` 蓝色模糊光斑伪元素装饰
- 禁止嵌套 `backdrop-filter`，伪元素必须 CSS 文件

### 4.6 目录结构

```
src/
├── api/system/           # auth.ts, user.ts, role.ts
├── assets/styles/        # global.css (glassmorphism)
├── components/auth/      # AuthGuard
├── layouts/main-layout/  # 侧边栏 + 顶部栏
├── router/index.tsx
├── stores/authStore.ts
├── types/common.ts
├── views/                # login/, home/, system/user/, profile/
├── App.tsx
└── main.tsx
```

---

## 五、编码规范

### 5.1 关键规则（来源于 java-dev / frontend-dev）

| 规则 | 说明 |
|------|------|
| Lombok 全覆盖 | DTO/VO/Entity → `@Data`，Service → `@RequiredArgsConstructor` |
| 构造器注入 | 禁止 `@Autowired` 字段注入 |
| `@Valid` 必加 | 所有 `@RequestBody` 参数必须 `@Valid` |
| 分页上限 | `size` 必须 `@Max(100)` |
| N+1 禁止 | 循环内绝不调 Mapper，一律批量查 + Map 转 |
| 原子更新 | 禁止 read-modify-write |
| 参数化日志 | `log.info("xxx: {}", var)` |
| 前端请求完整 | UI 可选字段必须全部传入请求体 |
| 前端错误提示 | 非 200 响应必须 `message.error()` |
| 类型复用 | 通用类型放 `types/common.ts`，禁止重复定义 |
| 禁止 emoji | UI 文案一律不使用 emoji |

---

## 六、测试策略

| 层级 | 工具 | 覆盖要求 |
|------|------|---------|
| 单元测试 | JUnit 5 + Mockito | Service 核心方法：正常 + 至少 1 边界/异常 |
| 集成测试 | Spring Boot Test + H2 + MockMvc | Controller：200 + 400 两种响应 |
| Mapper | 集成测试中顺带覆盖 | 不单独写测试 |
| E2E | 暂不做 | — |

---

## 七、第一个迭代目标

搭建三个空仓库 + 实现**用户管理（RBAC 三级角色）**：

1. 创建项目骨架（pom.xml 多模块 + 前端 Vite 脚手架）
2. 数据库建表 DDL
3. 实现登录接口（`POST /api/auth/login`）+ JWT 签发
4. 实现用户 CRUD（`GET/POST/PUT/DELETE /api/users`）
5. 实现角色范围校验（`sys_role_scope`）
6. 前端登录页 + 用户管理页 + 路由守卫
7. 集成测试通过

---

## 八、后续规划

1. 字典管理模块（`riverguard-module-dict`）
2. 操作日志与审计
3. 提取 `terrasentry-starter-security`（权限 + 审计自动配置）
4. 提取 `terrasentry-plugin-api`（插件扩展点标准）
5. 引入 PostGIS 空间数据支持
6. 引入预警规则引擎
