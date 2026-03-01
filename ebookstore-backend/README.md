# 📚 EBookstore — Backend

> 基于 Spring Boot 的电子书城 REST API 服务，提供用户认证、图书管理、购物车、订单处理及多维统计功能。
> 配合 [ebookstore-frontend](../ebookstore-frontend) 使用。

---

## 技术栈

| 分类 | 技术 |
|------|------|
| 语言 / 框架 | Java 17、Spring Boot 3.4.5 |
| 数据访问 | Spring Data JPA、Spring Data JDBC |
| 数据库 | MySQL |
| 构建工具 | Maven（内置 mvnw）|

---

## 核心功能

- **用户 & 认证**：注册、登录/登出、基于 Session + Cookie 的会话管理
- **图书管理**：分页浏览、关键字搜索、软删除（管理员）
- **购物车**：增/改/删条目，含库存校验
- **订单**：创建、支付、取消、状态管理
- **统计**：用户消费排行、书籍销量排行，支持分页 + 全局指标聚合
- **管理后台**：用户启用/禁用、图书 CRUD、全局订单管理

---

## 快速开始

**前置条件**：JDK 17+、MySQL

```bash
# 1. 克隆仓库后，修改数据库配置
# src/main/resources/application.properties
spring.datasource.url=jdbc:mysql://localhost:3306/ebookstore?useSSL=false&serverTimezone=UTC
spring.datasource.username=your_username
spring.datasource.password=your_password

# 2. 启动服务（首次运行会自动建表）
./mvnw spring-boot:run        # macOS / Linux
mvnw.cmd spring-boot:run      # Windows
```

> 可选：将 `src/sql/data.sql` 手动导入数据库以获得演示数据。

服务默认运行于 **http://localhost:8080**

---

## 项目结构

```
src/main/java/com/ebookstore/ebookstorebackend/
├── controller/      # REST 控制器
├── service/         # 业务逻辑接口与实现
├── repository/      # Spring Data JPA Repository
├── entity/          # JPA 实体
├── dto/             # 数据传输对象
└── interceptor/     # 会话 / 权限拦截器
```

---

## API 概览

| 模块 | 路径前缀 |
|------|----------|
| 用户 & 会话 | `/api/users` |
| 图书（用户） | `/api/books` |
| 购物车 | `/api/cart` |
| 订单（用户） | `/api/orders` |
| 管理后台 | `/api/admin` |

> 所有需要登录的接口在未认证时返回 `401`，管理员专属接口对普通用户返回 `403`。

## 技术栈

- Java 17，Spring Boot 3.4.5
- Spring Web, Spring Data JPA, Spring Data JDBC
- MySQL（生产/开发数据库）
- Maven 构建（自带 mvnw/mvnw.cmd）

## 快速开始

1) 准备环境
- 安装 JDK 17（或更高兼容版本）
- 安装并启动 MySQL，创建数据库 schema（默认名称 ebookstore，可自定义）

2) 配置数据库连接
- 修改 `src/main/resources/application.properties`（详见后文“配置说明”），将用户名/密码替换为你本地的数据库凭据；建议使用环境变量或本地覆盖配置，避免在仓库中提交明文密码。

3) 启动服务
- 使用 Maven Wrapper 在开发模式启动（Windows 可直接使用 `mvnw.cmd`）：执行 Spring Boot 启动任务即可；首次启动会根据实体自动建表（`spring.jpa.hibernate.ddl-auto=update`）。
- 也可打包为可执行 JAR 后再运行。

4) 初始化数据（可选）
- 仓库根目录下提供了示例 SQL：`sql/data.sql`。如需演示数据，可将其导入到你的 MySQL 数据库（注意该文件位置不在 Spring Boot 默认的 `src/main/resources/data.sql` 下，须手动导入）。

## 配置说明（application.properties）

关键配置项（已设默认值，按需调整）：

- spring.application.name=ebookstore-backend
- 数据源：
	- spring.datasource.url=jdbc:mysql://localhost:3306/ebookstore?useSSL=false&serverTimezone=UTC&allowPublicKeyRetrieval=true
	- spring.datasource.username=你的用户名
	- spring.datasource.password=你的密码
	- spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
- JPA/Hibernate：
	- spring.jpa.database-platform=org.hibernate.dialect.MySQLDialect
	- spring.jpa.hibernate.ddl-auto=update（开发环境便于演示，生产建议使用受控迁移）
	- spring.jpa.show-sql=true（开发模式下便于调试）
- Server：
	- server.port=8080
	- server.error.include-message=always
	- server.error.include-binding-errors=always
- 会话与 Cookie：
	- server.servlet.session.timeout=1h
	- server.servlet.session.cookie.name=EBOOKSESSION
	- server.servlet.session.cookie.http-only=true
	- server.servlet.session.cookie.secure=false
	- server.servlet.session.cookie.max-age=3600
	- server.servlet.session.cookie.path=/
- 日志：
	- logging.level.com.ebookstore.ebookstorebackend.interceptor=DEBUG

跨域：各控制器上配置了 `@CrossOrigin(origins = "http://localhost:5173", allowCredentials = "true")`，便于与前端本地开发联调。

## 项目结构（关键包）

`src/main/java/com/ebookstore/ebookstorebackend/`

- controller/：REST 控制器
- service/ 与 serviceimpl/：业务接口与实现
- dao/ 与 daoimpl/：数据访问封装（如有）
- repository/：Spring Data JPA Repository 接口
- dto/：各类数据传输对象（含统计 DTO 与分页包装 DTO）
- entity/：JPA 实体
- interceptor/：拦截器（如会话/权限）
- config/、utils/：配置/工具类

## 分页与排序约定

- 统一参数：
	- page：从 0 开始的页码（注意与前端 1 开始的差异）
	- size：每页数量（默认 10，部分接口默认 8/10）
	- sortBy：排序字段（如 createTime、id、revenue、totalSpent 等）
	- sortDir：asc 或 desc（默认 desc）

## 认证与会话

- 基于服务端会话（Session）与 Cookie（名称：EBOOKSESSION）。
- 登录成功后在 Session 中持久化：
	- isLoggedIn=true
	- userAccount=用户名
	- user=User 实体（含角色等信息）
- 前端请求需携带 Cookie（`withCredentials: true`）以维持会话。
- 管理员接口会校验 `user.role == admin`，普通用户无权访问。

## 统计与全局指标

为确保分页列表中的统计“卡片”显示为全局统计，同时列表排名按全局顺序递增，提供了统一的分页包装 DTO：

- `StatisticsPageResponseDTO<T>`：
	- page：Page<T> 数据（当前页）
	- globalStats：全局统计汇总（例如：totalOrderCount、totalBooksSold、totalRevenue、totalBookTypes / totalSpent 等）

同时保留了仅返回 Page<T> 的分页接口，供简单场景使用；建议前端优先使用带“-with-global”的接口以获得正确的全局统计与全局排名。

## 主要 API（按模块）

说明：以下仅列出关键端点及参数，详细字段请参考对应 DTO 类（位于 `dto/`）。所有需要会话的端点在未登录时返回 401/403。

### 用户与会话（/api/users）
- POST /login：Body { username, password }，登录并创建会话；禁用用户登录返回 403。
- GET /check-session：检查当前会话状态与用户信息。
- GET /login：使用 query 进行登录（测试用途）。
- POST /logout：登出并销毁会话。
- GET /profile/{account}：获取用户资料。
- PUT /profile/{account}：更新用户资料（Body 为 UserDTO）。
- POST /register：注册（校验用户名、密码强度、邮箱格式与唯一性）。
- GET /check-username/{username}：检查用户名是否已存在。

### 购物车（/api/cart）
- GET /：获取购物车条目。
- POST /add：Body { bookId, quantity }，加入购物车（含库存校验）。
- PUT /update：Body { bookId, quantity }，更新购物车数量（含库存校验）。
- DELETE /remove?bookId：移除单个条目。
- DELETE /clear：清空购物车。
- GET /check-deleted：检测购物车中是否包含已删除图书，并返回是否允许结算。
- DELETE /remove-deleted：清理购物车中的已删除图书。
- GET /check-stock：检查购物车库存状态（用于前端在结算前统一校验）。

### 图书（用户侧 /api/books）
- GET /：获取所有在售图书（未删除）。
- GET /page：分页获取在售图书，参数：page、size、sortBy、sortDir。
- GET /{id}：按 ID 获取单本图书（未删除）。
- GET /search?keyword：按关键字搜索（未删除）。
- GET /cart/{id}：按 ID 获取图书（包含已删除，购物车/订单场景使用）。
- POST /cart/batch：Body 为 ID 列表，批量获取（包含已删除）。

### 图书（管理员）
管理员图书接口有两组：
- 建议使用统一前缀的管理员端点：`/api/admin/books`：
	- POST /api/admin/books：创建图书（Body 为 BookDTO）。
	- PUT /api/admin/books/{id}：更新图书。
	- DELETE /api/admin/books/{id}：删除图书（实现为软删除）。
- 兼容的另一组端点：`/api/books/admin/...`（功能相同，便于历史兼容）。

### 订单（用户侧 /api/orders）
- POST /create：从购物车创建订单，Query：shippingAddress、contactPhone。
- GET /{orderId}：获取订单详情。
- GET /{orderId}/items：获取订单明细项。
- PUT /{orderId}/status?status=...：更新订单状态。
- PUT /{orderId}/cancel：取消订单。
- PUT /{orderId}/contact：更新联系人信息，Body { address, phone }。
- DELETE /{orderId}：删除订单。
- DELETE /items/{orderItemId}：删除单个订单项。
- DELETE /user/all：删除当前用户全部订单。
- POST /{orderId}/pay：支付订单。
- GET /user：获取当前用户全部订单（不分页）。
- GET /：分页获取当前用户订单（page/size/sortBy/sortDir）。
- GET /search：按书名与时间范围搜索（不分页）。
- GET /search/page：按书名与时间范围搜索（分页）。
- 统计：
	- GET /statistics：获取用户购买统计（不分页）。
	- GET /statistics/page：分页获取用户购买统计（返回 Page<PurchaseStatisticsDTO>）。
	- GET /purchase-statistics-with-global：分页 + 全局统计包装（返回 StatisticsPageResponseDTO<PurchaseStatisticsDTO>）。

### 订单（管理员 /api/admin）
- GET /orders：获取全部订单（不分页）。
- GET /orders/page：分页获取全部订单。
- GET /orders/search：按书名/时间范围搜索（不分页）。
- GET /orders/search/page：按书名/时间范围搜索（分页）。
- PUT /orders/{orderId}/status?status=...：更新订单状态。
- 用户管理：
	- GET /users：获取全部用户（不分页）。
	- GET /users/page：分页获取用户。
	- PUT /users/{userId}/status：启用/禁用用户（Body { status: "ACTIVE" | "DISABLED" }）。
- 统计：
	- GET /statistics/books：热门书籍销量统计（不分页，汇总）。
	- GET /statistics/books/page：热门书籍销量统计（分页）。
	- GET /statistics/users：用户消费统计（不分页，汇总）。
	- GET /statistics/users/page：用户消费统计（分页）。
	- GET /statistics/books-sales-with-global：书籍销量统计（分页 + 全局统计）。
	- GET /statistics/user-consumption-with-global：用户消费统计（分页 + 全局统计）。

## 软删除与库存校验

- 图书删除为“软删除”，被删除的图书不会出现在用户侧的浏览/搜索结果中，但在购物车/订单场景可按需读取（用于提示/清理）。
- 购物车增加和更新数量均进行库存校验；库存不足时会返回错误并在前端禁用结算。

## 返回与错误约定

- 正常返回：通常为 JSON 对象或分页结构（Page<T>），统计接口在“-with-global”变体中返回 `StatisticsPageResponseDTO<T>`。
- 认证失败：401 Unauthorized。
- 权限不足：403 Forbidden（例如非管理员调用管理员端点）。
- 业务校验失败：400 Bad Request（例如库存不足、参数非法）。
- 服务端异常：500 Internal Server Error。
- 一些接口使用统一结构：{ success: boolean, message?: string, data?: any }；也有返回 { error: string } 的场景，保持向后兼容。

## 构建与部署

- 开发调试：使用 Maven Wrapper 启动 Spring Boot 应用。
- 生产部署：使用 Maven 进行打包，生成可执行 JAR；通过 `JAVA_OPTS`/外部化配置覆盖数据库与端口等敏感参数。

## 常见问题（FAQ）

1) 启动后数据库表未生成？
- 确认 `spring.jpa.hibernate.ddl-auto=update` 生效；数据库连接信息正确；数据库已创建且账号拥有 DDL 权限。

2) 前端请求报 401/未登录？
- 前端需开启 `withCredentials: true` 携带会话 Cookie；后端已配置 `@CrossOrigin(..., allowCredentials = "true")`。

3) 统计排行榜分页后名次没有连续递增？
- 前端应使用带全局统计的接口（“-with-global”）并按全量顺序计算名次；后端已提供对应包装 DTO。

4) data.sql 没有自动执行？
- 示例数据位于 `ebookstore-backend/sql/data.sql`，非 Spring Boot 默认路径；请手动导入，或移至 `src/main/resources/data.sql` 后按需启用。

## 变更要点（本次重构/增强）

- 统一分页参数与排序策略（page/size/sortBy/sortDir），前后端行为一致。
- 新增统计接口的全局汇总包装（StatisticsPageResponseDTO<T>），确保统计卡片为全局指标、表格名次全局递增。
- 购物车库存校验（新增/更新均校验）；库存不足时禁用结算与友好提示；提供“刷新库存/检查库存”接口。
- 管理员权限校验与用户禁用策略：禁用用户无法登录；管理员端新增统一的用户启用/禁用接口。
- 图书删除采用软删除；购物车/订单保留读取能力以便提示与清理。

---

如需更多详细说明（DTO 字段、查询条件细节、排序字段可选值等），请直接查阅对应的 Controller/Service/DTO 源码（`src/main/java/com/ebookstore/ebookstorebackend/`）。

