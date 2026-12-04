---
name: wangqi
description: 向量语义检索算子：纯标准库实现的语义检索算子，可嵌入智能体检索链路。
---

# 望气（wangqi）· 向量语义检索算子

当用户要在不引入重型向量库依赖的前提下做轻量语义检索时使用。纯标准库单文件算子，带完整测试套件。

## 用法

```bash
from wangqi import WangqiIndex
python3 -m unittest test_wangqi.py -v   # 跑测试套件
```

## 输出说明

检索结果（相似度排序）；接口细节见 README「Usage」。
