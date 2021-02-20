# 查看模型参数

Created: Feb 20, 2021 7:50 PM
Property: 已整理❤️
Tags: 深度学习, 蒸馏
状态: 已整理❤️
重要性: 重要

```python
import textbrewer
from textbrewer import GeneralDistiller
from textbrewer import TrainingConfig, DistillationConfig

# 展示模型参数量的统计
print("\nteacher_model's parametrers:")
result, _ = textbrewer.utils.display_parameters(teacher_model,max_level=3)
print (result)

print("student_model's parametrers:")
result, _ = textbrewer.utils.display_parameters(student_model,max_level=3)
print (result)
```

[airaria/TextBrewer](https://github.com/airaria/TextBrewer/blob/master/README_ZH.md)