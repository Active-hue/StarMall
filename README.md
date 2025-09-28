# StarMall 电商网站

基于 Vue3 + TypeScript + Element Plus 构建的现代电商网站，提供优质的购物体验。

## 项目特点

- 🎨 支持主题色个性化定制
- 🌓 深色/浅色模式切换
- 💾 购物车数据本地持久化
- ⚡️ 基于 Webpack 的服务端渲染
- 🔐 用户认证与授权系统
- 📱 响应式布局设计

## 主要功能

- 商品展示与搜索
- 购物车管理
- 用户注册与登录
- 订单结算
- 个人中心
- 主题定制

## 首页预览

![预览图](./public/preview.png)


## 多种主题配色，任君挑选
![主题配色](./public/d8dac609885705d8e5a33c69e8ecb29.png)


## 技术栈

### 前端技术栈
- **前端框架：** Vue 3.3.4 (Composition API)
- **类型支持：** TypeScript 5.x
- **UI 框架：** Element Plus 2.3.12
- **状态管理：** Pinia 2.1.6
- **路由管理：** Vue Router 4.2.4
- **HTTP 客户端：** 自定义 API 封装 (基于 Fetch API)
- **服务端渲染：** @vue/server-renderer
- **构建工具：** Webpack 5
- **样式处理：** Sass/SCSS
- **图标库：** Element Plus Icons

### 后端技术栈
- **运行环境：** Node.js
- **Web 框架：** Express.js
- **数据库：** MySQL 8.0
- **身份认证：** JWT (JSON Web Token)
- **密码加密：** 明文存储 (开发环境)
- **数据验证：** Validator.js
- **跨域处理：** CORS 中间件
- **API 设计：** RESTful API

### 开发工具
- **包管理：** npm
- **代码规范：** ESLint + Prettier
- **版本控制：** Git
- **开发环境：** Vite (开发) + Webpack (生产)


## 项目结构

```
├── public/                    # 静态资源
│   ├── favicon.ico           # 网站图标
│   └── preview.png           # 预览图片
├── server-new/               # 后端服务
│   ├── config.js            # 数据库配置
│   ├── database.sql         # 数据库结构和数据
│   ├── middleware/          # 中间件
│   │   ├── auth.js         # JWT认证中间件
│   │   └── validation.js   # 数据验证中间件
│   ├── routes/              # API路由
│   │   ├── users.js        # 用户相关API
│   │   ├── products.js     # 商品相关API
│   │   ├── cart.js         # 购物车API
│   │   ├── orders.js       # 订单API
│   │   ├── addresses.js    # 地址管理API
│   │   └── favorites.js    # 收藏功能API
│   └── server.js           # 服务器入口文件
├── src/                      # 前端源码
│   ├── assets/              # 项目资源文件
│   │   ├── images/         # 图片资源
│   │   └── styles/         # 全局样式
│   ├── components/          # 公共组件
│   │   ├── DebugPanel.vue  # 调试面板
│   │   └── GlobalSidebar.vue # 全局侧边栏
│   ├── data/               # 静态数据
│   │   └── regions.ts      # 省市区数据
│   ├── router/             # 路由配置
│   │   └── index.ts        # 路由定义
│   ├── stores/             # Pinia状态管理
│   │   ├── cart.ts         # 购物车状态
│   │   ├── theme.ts        # 主题状态
│   │   └── user.ts         # 用户状态
│   ├── types/              # TypeScript类型定义
│   │   ├── product.ts      # 商品类型
│   │   └── user.ts         # 用户类型
│   ├── utils/              # 工具函数
│   │   └── api.ts          # API封装
│   ├── views/              # 页面组件
│   │   ├── Home.vue        # 首页
│   │   ├── ProductList.vue # 商品列表
│   │   ├── ProductDetail.vue # 商品详情
│   │   ├── Cart.vue        # 购物车
│   │   ├── Checkout.vue    # 结算页面
│   │   ├── Login.vue       # 登录页面
│   │   ├── Register.vue    # 注册页面
│   │   ├── UserCenter.vue  # 个人中心
│   │   └── NotFound.vue    # 404页面
│   ├── App.vue             # 根组件
│   └── main.ts             # 入口文件
├── webpack.config.js        # Webpack配置
├── tsconfig.json           # TypeScript配置
└── package.json            # 项目配置文件
```

## 核心功能实现

### 1. 前端架构设计
- **组件化开发：** 基于 Vue 3 Composition API，采用组合式函数提高代码复用性
- **类型安全：** 全面使用 TypeScript，提供完整的类型检查和智能提示
- **状态管理：** 使用 Pinia 进行全局状态管理，支持数据持久化
- **响应式设计：** 基于 Element Plus 组件库，适配多种设备尺寸

### 2. 后端API设计
- **RESTful架构：** 遵循 REST 设计原则，提供清晰的 API 接口
- **JWT认证：** 实现无状态的用户身份验证机制
- **数据库设计：** MySQL 关系型数据库，支持商品、用户、订单等核心业务
- **中间件系统：** 统一的认证、验证和错误处理机制

### 3. 核心业务逻辑

#### 用户系统
- 用户注册/登录/退出
- JWT token 自动刷新
- 个人信息管理（头像、昵称、邮箱、手机号等）
- 密码修改和安全设置

#### 商品系统
- 商品分类展示
- 搜索和筛选功能
- 商品详情查看
- 收藏功能

#### 购物车系统
- 添加/删除商品
- 数量调整
- 本地数据持久化
- 结算功能

#### 订单系统
- 订单创建和支付
- 订单状态管理
- 订单历史查询
- 地址管理

### 4. 技术亮点

#### 前端特色
- **主题定制：** 支持多种主题色和深色模式切换
- **数据持久化：** 购物车和用户信息本地存储
- **错误边界：** 完善的错误处理和用户提示
- **性能优化：** 懒加载、组件复用、状态缓存

#### 后端特色
- **自动端口检测：** 智能检测可用端口，提高开发体验
- **统一响应格式：** 标准化的 API 响应结构
- **参数验证：** 完整的输入数据验证机制
- **错误处理：** 统一的错误捕获和处理

### 5. 安全机制
- **身份验证：** JWT token 验证用户身份
- **数据验证：** 前后端双重数据验证
- **SQL注入防护：** 使用参数化查询
- **XSS防护：** 输入数据过滤和转义

## 开发环境搭建

### 环境要求
- Node.js >= 16.0.0
- npm >= 8.0.0
- MySQL >= 8.0

### 快速开始

1. **进入项目**
```bash

cd vueshopping
```

2. **安装前端依赖**
```bash
npm install
```

3. **安装后端依赖**
```bash
cd server-new
npm install
cd ..
```

4. **配置数据库**
```bash
# 创建MySQL数据库
mysql -u root -p
CREATE DATABASE vueshopping CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

# 导入数据库结构和数据
mysql -u root -p vueshopping < server-new/database.sql
```

5. **配置环境变量**
```bash
# 复制环境变量模板
cd server-new
cp env.example .env

# 编辑 .env 文件，配置数据库连接信息
# DB_HOST=localhost
# DB_USER=root
# DB_PASSWORD=your_password
# DB_NAME=vueshopping
# JWT_SECRET=your_jwt_secret
```

6. **启动后端服务**
```bash
# 在 server-new 目录下
npm start
# 或者使用 nodemon 进行开发
npm run dev
```

7. **启动前端开发服务器**
```bash
# 在项目根目录下
npm run dev
```

8. **访问应用**
- 前端地址：http://localhost:3000
- 后端API：http://localhost:3002/api

### Windows 用户注意
如果在 Windows PowerShell 中遇到 `&&` 语法错误，请使用以下命令：
```powershell
# 启动后端
cd server-new
npm start

# 新开一个终端窗口启动前端
cd vueshopping
npm run dev
```

## API 接口文档

### 用户相关接口
- `POST /api/users/register` - 用户注册
- `POST /api/users/login` - 用户登录
- `GET /api/users/profile` - 获取用户信息
- `PUT /api/users/profile` - 更新用户信息
- `PUT /api/users/password` - 修改密码
- `PUT /api/users/phone` - 修改手机号
- `PUT /api/users/email` - 修改邮箱

### 商品相关接口
- `GET /api/products` - 获取商品列表
- `GET /api/products/:id` - 获取商品详情
- `GET /api/products/categories/list` - 获取商品分类

### 购物车接口
- `GET /api/cart` - 获取购物车
- `POST /api/cart` - 添加商品到购物车
- `PUT /api/cart/:id` - 更新购物车商品
- `DELETE /api/cart/:id` - 删除购物车商品

### 订单接口
- `GET /api/orders` - 获取订单列表
- `POST /api/orders` - 创建订单
- `POST /api/orders/:id/pay` - 支付订单
- `PUT /api/orders/:id/cancel` - 取消订单

### 地址管理接口
- `GET /api/addresses` - 获取地址列表
- `POST /api/addresses` - 添加地址
- `PUT /api/addresses/:id` - 更新地址
- `DELETE /api/addresses/:id` - 删除地址

### 收藏功能接口
- `GET /api/favorites` - 获取收藏列表
- `POST /api/favorites` - 添加收藏
- `DELETE /api/favorites/:id` - 取消收藏

## 生产环境部署

1. **构建前端资源**
```bash
npm run build
```

2. **配置生产环境数据库**
```bash
# 修改 server-new/config.js 中的数据库配置
# 使用生产环境的数据库连接信息
```

3. **启动生产服务器**
```bash
cd server-new
npm start
```

4. **使用 PM2 进行进程管理（推荐）**
```bash
npm install -g pm2
pm2 start server-new/server.js --name "vueshopping-api"
pm2 startup
pm2 save
```

## 项目特色功能

### 🎨 主题定制系统
- 支持 8 种预设主题色
- 深色/浅色模式切换
- 实时主题预览
- 主题配置持久化存储

### 🛒 智能购物车
- 本地数据持久化
- 实时价格计算
- 批量操作支持
- 库存状态检查

### 👤 完整用户系统
- JWT 身份认证
- 个人信息管理
- 密码安全修改
- 多地址管理
- 订单历史追踪

### 📱 响应式设计
- 移动端适配
- 触摸手势支持
- 自适应布局
- 跨设备数据同步

## 开发规范

### 代码规范
- 使用 ESLint + Prettier 进行代码格式化
- 遵循 Vue 3 Composition API 最佳实践
- TypeScript 严格模式开发
- 组件和函数命名采用驼峰命名法

### Git 提交规范
```
feat: 新功能
fix: 修复bug
docs: 文档更新
style: 代码格式调整
refactor: 代码重构
test: 测试相关
chore: 构建过程或辅助工具的变动
```

### 目录命名规范
- 组件文件使用 PascalCase (如: UserCenter.vue)
- 工具函数文件使用 camelCase (如: api.ts)
- 常量文件使用 UPPER_CASE (如: CONSTANTS.ts)

## 浏览器支持

- Chrome >= 87
- Firefox >= 78
- Safari >= 14
- Edge >= 88

## 常见问题

### Q: 启动时提示端口被占用怎么办？
A: 后端服务支持自动端口检测，会自动尝试 3002、3001、3003 等端口。

### Q: 数据库连接失败怎么办？
A: 请检查 `server-new/config.js` 中的数据库配置是否正确，确保 MySQL 服务正在运行。

### Q: 如何重置数据库到初始状态？
A: 重新导入 `server-new/database.sql` 文件即可重置所有数据。

### Q: 如何添加新的商品分类？
A: 直接在数据库的 `products` 表中添加新商品，系统会自动识别新的分类。





