# 销售分析系统

## 项目介绍
这是一个销售分析系统，包含销售订单导入管理、销售分析等功能模块。

## 技术栈
- Python 3.13
- Flask 3.1.1
- Flask-Login 0.6.3
- Flask-Migrate 4.1.0
- MySQL
- Bootstrap 5
- jQuery

## 依赖管理



### 安装依赖


### 依赖文件说明


## 数据库迁移
`
## 运行应用
```bash
# 开发模式
python app.py





## 代码检查
```bash
# 代码格式化检查
black --check .

# 代码排序检查
isort --check .

# 代码风格检查
flake8 .

# 类型检查
mypy .
```

## 项目结构
```
gctest1/
├── app.py                 # 应用入口
├── config.py              # 配置文件
├── models/                # 数据模型
├── blueprints/            # 蓝图目录
├── templates/             # 模板文件
├── static/                # 静态文件
├── migrations/            # 数据库迁移文件
├── requirements.txt       # 生产环境依赖
├── requirements.in        # 生产环境依赖列表
├── requirements-dev.txt   # 开发环境依赖
└── requirements-dev.in    # 开发环境依赖列表
```