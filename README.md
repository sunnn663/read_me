# 联系人管理系统

一个基于 FastAPI 构建的现代化联系人管理应用，支持完整的联系人增删改查功能，多种联系方式管理，以及 Excel 导入导出功能。

## 技术栈

### 后端
- **FastAPI**: 高性能的 Python Web 框架，提供自动生成的 API 文档
- **SQLAlchemy**: Python SQL 工具包和 ORM
- **SQLite**: 轻量级关系型数据库，数据存储在 `data.sqlite` 文件中
- **Pydantic**: 数据验证和设置管理
- **OpenPyXL**: Excel 文件处理库，用于导入导出功能

### 前端
- **HTML5/CSS3/JavaScript**: 纯前端技术实现的用户界面
- **响应式设计**: 支持不同屏幕尺寸

## 项目结构

```
pythonProject/
├── app/                  # 应用主目录
│   ├── __init__.py
│   ├── main.py          # 应用入口和配置
│   ├── database.py      # 数据库连接和配置
│   ├── models.py        # 数据库模型定义
│   ├── schemas.py       # Pydantic 数据模型
│   ├── crud.py          # 数据库操作函数
│   ├── routers/         # API 路由
│   │   ├── __init__.py
│   │   ├── contacts.py  # 联系人管理 API
│   │   └── import_export.py  # 导入导出 API
│   └── static/          # 静态文件
├── static/              # 额外静态文件
│   └── contacts/        # 前端应用
│       └── index.html
├── data.sqlite          # SQLite 数据库文件
└── requirements.txt     # 项目依赖
```

## 快速开始

### 1. 安装依赖

```bash
# 使用 pip 安装依赖
pip install -r requirements.txt
```

### 2. 启动应用

```bash
# 启动开发服务器
uvicorn app.main:app --reload
```

应用将在 `http://127.0.0.1:8000` 启动。

### 3. 访问应用

- **前端应用**: `http://127.0.0.1:8000/static/contacts/index.html`
- **API 文档**: `http://127.0.0.1:8000/docs`

## 功能说明

### 核心功能

1. **联系人管理**
   - 添加、查看、编辑、删除联系人
   - 支持设置收藏联系人
   - 按姓名或手机号搜索联系人
   - 筛选收藏联系人

2. **多种联系方式**
   - 支持添加电话、邮箱、社交账号、地址等多种联系方式
   - 可为每种联系方式设置标签（如工作、家庭等）
   - 可设置优先联系方式

3. **导入导出**
   - 导出联系人为 Excel 文件
   - 从 Excel 文件导入联系人（支持批量创建和更新）

### API 端点

#### 联系人管理
- `GET /contacts` - 获取联系人列表（支持搜索和筛选）
- `POST /contacts` - 创建新联系人
- `GET /contacts/{contact_id}` - 获取单个联系人详情
- `PUT /contacts/{contact_id}` - 更新联系人信息
- `DELETE /contacts/{contact_id}` - 删除联系人
- `POST /contacts/{contact_id}/favorite` - 标记/取消标记收藏

#### 联系方式管理
- `POST /contacts/{contact_id}/methods` - 添加联系方式
- `PUT /methods/{method_id}` - 更新联系方式
- `DELETE /methods/{method_id}` - 删除联系方式

#### 导入导出
- `GET /io/export` - 导出联系人为 Excel 文件
- `POST /io/import` - 从 Excel 文件导入联系人

## 数据库模型

### Contact (联系人)
- `id`: 唯一标识符
- `name`: 姓名
- `primary_email`: 主要邮箱
- `primary_phone`: 主要电话
- `is_favorite`: 是否收藏
- `created_at`: 创建时间
- `methods`: 关联的联系方式列表

### ContactMethod (联系方式)
- `id`: 唯一标识符
- `contact_id`: 所属联系人 ID
- `type`: 类型（phone/email/social/address/other）
- `value`: 值
- `label`: 标签
- `preferred`: 是否优先

## 导入导出格式

Excel 文件格式要求：

| id | name | primary_email | primary_phone | is_favorite | methods(type:value;...) |
|----|------|---------------|---------------|-------------|-------------------------|
| 1  | 张三 | zhang@example.com | 13812345678 | TRUE | phone:13987654321(工作);email:zs@work.com |

- `methods` 列格式：`type:value(标签);type:value(标签);...`
- `is_favorite` 可以是 TRUE/FALSE 或 1/0

## 配置说明

- 数据库默认使用 SQLite，存储在 `data.sqlite` 文件中
- API 支持跨域请求（CORS）
- 默认分页大小为 1000，最大支持 2000

## 开发说明

### 依赖管理

依赖项列在 `requirements.txt` 文件中，可使用以下命令安装：

```bash
pip install -r requirements.txt
```

### 代码结构

- **main.py**: 应用入口，配置 FastAPI 应用和中间件
- **database.py**: 数据库连接配置和会话管理
- **models.py**: SQLAlchemy 数据库模型定义
- **schemas.py**: Pydantic 数据验证模型
- **crud.py**: 数据库操作函数
- **routers/**: API 路由定义

## 测试

应用包含健康检查端点：

- `GET /contacts/__health__` - 检查联系人 API 健康状态

## 许可证

[MIT License](LICENSE)
