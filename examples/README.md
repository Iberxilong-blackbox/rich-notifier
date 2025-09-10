# Rich Notifier 使用示例

这个目录包含了 Rich Notifier 的各种使用示例，展示了在不同场景下如何使用这个库。

## 📁 示例文件

### 1. `basic_usage.py` - 基础功能演示
展示所有基本的通知功能：
- 四种消息类型（info、success、warning、error）
- 信息面板的使用
- 不同颜色边框的面板

**运行方式：**
```bash
python basic_usage.py
```

### 2. `data_processing.py` - 数据处理场景
模拟完整的数据分析流程：
- 数据加载和验证
- 数据分析和统计
- 报告生成
- 错误处理和恢复

**运行方式：**
```bash
python data_processing.py
```

### 3. `api_client.py` - API客户端场景
演示与远程API交互的完整流程：
- API认证
- 多端点数据获取
- 数据处理
- 结果上传
- 网络错误处理

**运行方式：**
```bash
python api_client.py
```

### 4. `comprehensive_demo.py` - 综合功能演示
展示所有功能的完整示例：
- 所有消息类型的展示
- 各种颜色的面板
- 真实世界应用场景
- 进度处理模拟

**运行方式：**
```bash
python comprehensive_demo.py
```

## 🎨 视觉效果预览

运行这些示例时，您将看到：

- **彩色文本输出**：绿色成功消息、黄色警告、红色错误
- **美观的面板**：带有彩色边框的信息面板
- **结构化数据展示**：键值对的整齐排列
- **实时进度反馈**：模拟真实应用场景的输出

## 📋 运行所有示例

您可以创建一个简单的脚本来依次运行所有示例：

```bash
# 运行所有示例（每个示例之间暂停）
python basic_usage.py
echo "按回车键继续下一个示例..."
read
python data_processing.py  
echo "按回车键继续下一个示例..."
read
python api_client.py
echo "按回车键继续下一个示例..."
read
python comprehensive_demo.py
```

## 💡 自定义示例

您可以基于这些示例创建自己的通知脚本：

1. 选择最接近您使用场景的示例
2. 复制相关代码片段
3. 根据您的需求修改消息内容和面板数据
4. 调整颜色和样式以匹配您的应用主题

## 🔧 依赖要求

运行这些示例需要：
- Python 3.8+
- rich >= 10.0.0
- rich-notifier（本库）

## 📝 注意事项

- 这些示例使用了 `time.sleep()` 来模拟真实的处理时间，您可以根据需要调整或移除
- 某些示例包含随机元素来模拟不同的执行结果
- 在生产环境中使用时，请确保适当处理异常和错误情况