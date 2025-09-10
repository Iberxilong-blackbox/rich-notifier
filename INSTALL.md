# Rich Notifier 安装和使用指南

## 🚀 快速安装

### 从源码安装 (推荐用于开发)

```bash
# 1. 进入库目录
cd rich-notifier

# 2. 安装依赖
pip install -r requirements.txt

# 3. 以开发模式安装
pip install -e .
```

### 构建和安装包

```bash
# 1. 构建分发包
python -m build

# 2. 安装构建的包
pip install dist/rich_notifier-0.1.0-py3-none-any.whl
```

## 🎨 快速体验

### 运行基础示例
```bash
cd examples
python basic_usage.py
```

### 运行所有演示
```bash
cd examples
python run_all_demos.py
```

### 单独运行特定场景
```bash
# 数据处理场景
python data_processing.py

# 机器学习训练场景  
python ml_training.py

# 系统监控场景
python health_monitor.py
```

## 📦 发布到 PyPI

### 准备发布
```bash
# 1. 安装构建工具
pip install build twine

# 2. 构建包
python -m build

# 3. 检查包
twine check dist/*
```

### 发布到测试 PyPI (可选)
```bash
twine upload --repository testpypi dist/*
```

### 发布到正式 PyPI
```bash
twine upload dist/*
```

## 🔧 开发设置

### 安装开发依赖
```bash
pip install -e ".[dev]"
```

### 代码检查和格式化
```bash
# 代码格式化
black .
isort .

# 代码检查
flake8 .
```

### 运行测试
```bash
pytest
```

## 📚 集成到现有项目

### 1. 安装库
```bash
pip install rich-notifier
```

### 2. 在代码中使用
```python
from rich_notifier import Notifier

# 基本使用
Notifier.info("处理开始...")
Notifier.success("处理完成！")

# 显示详细信息
data = {"状态": "成功", "耗时": "2.3秒"}
Notifier.show_panel("处理结果", data)
```

## 🌟 特色功能演示

这个库包含以下精心设计的演示场景：

- **基础功能** (`basic_usage.py`) - 展示所有基本API
- **数据处理** (`data_processing.py`) - 数据分析流程
- **API客户端** (`api_client.py`) - 网络请求和处理
- **机器学习** (`ml_training.py`) - 模型训练过程
- **批量处理** (`batch_processing.py`) - 文件批处理
- **系统监控** (`health_monitor.py`) - 健康检查
- **任务调度** (`scheduler_demo.py`) - 定时任务
- **综合演示** (`comprehensive_demo.py`) - 所有功能展示

每个演示都展示了美观的彩色输出效果和实用的使用模式！