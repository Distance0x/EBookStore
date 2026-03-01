# 📚 EBookstore — Frontend

> 基于 React + Vite 构建的电子书商城前端，提供图书浏览、购物车、订单管理及管理后台等完整功能界面。
> 配合 [ebookstore-backend](../ebookstore-backend) 使用。

---

## 技术栈

| 分类 | 技术 |
|------|------|
| 框架 | React 19 |
| 构建工具 | Vite |
| 路由 | React Router |
| 请求 | Fetch API（Cookie 会话） |

---

## 核心功能

- **首页 & 搜索**：图书列表、关键字实时搜索
- **图书详情**：封面、简介、加入购物车
- **购物车 & 结算**：数量管理、库存提示、余额不足弹窗
- **订单中心**：创建、支付、取消、历史订单查询
- **统计页面**：个人消费排行 / 销量统计图表
- **管理后台**：图书 CRUD、用户管理、订单管理（管理员路由守卫保护）

---

## 快速开始

**前置条件**：Node.js LTS

```bash
# 安装依赖
npm install

# 启动开发服务器（默认端口 5173）
npm run dev
```

> 后端服务需运行于 `http://localhost:8080`，如需修改请编辑 `src/service/api.jsx` 中的 `API_BASE_URL`。

---

## 其他脚本

```bash
npm run build    # 生产构建
npm run preview  # 预览构建产物
npm run lint     # 代码检查
```

---

## 项目结构

```
src/
├── components/   # 通用 UI 组件
├── pages/        # 路由页面
├── service/      # API 请求封装
├── router/       # 路由定义 & 守卫
├── hooks/        # 自定义 Hook（会话检查等）
└── utils/        # 全局上下文
```

