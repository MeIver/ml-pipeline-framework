# API 文档

## 模型训练接口
### Pipeline 类
```python
class Pipeline:
    def __init__(self, config: dict):
        """初始化流水线"""
        pass
    
    def train(self, data: DataFrame) -> Model:
        """训练模型"""
        pass
```

## 配置参数
主要配置文件位于 `config/pipeline.yaml`。