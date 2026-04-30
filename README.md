# AI 自动阅卷工具

一个基于 Python + PyQt5 的桌面端 AI 自动阅卷工具。  
支持截图识别、AI 评分、自动填分、自动提交/下一题、题目与参考答案输入、亮色/暗色主题切换和右上角小窗运行。

## 功能特性

- 可视化界面，模块按 Tab 分区
- 支持 OpenAI 兼容接口
- 支持自定义 API Key、接口地址、模型 ID
- 支持选择学生答题截图区域
- 支持记录分数输入框位置
- 支持记录下一题/提交按钮位置
- 支持题目文字输入
- 支持题目图片上传
- 支持参考答案文字输入
- 支持参考答案图片上传
- 支持评分说明输入
- 支持自动截图、AI 评分、自动填分
- 支持自动点击下一题/提交
- 支持等待页面刷新后再继续批改
- 支持停止后阻止后续填分、提交和下一题操作
- 支持亮色、暗色、自动主题
- 支持右上角小窗模式
- 支持显示已批数量和剩余数量
- 支持保存配置，下次打开自动恢复
- 支持作者二维码展示

## 环境要求

- Windows 10 / Windows 11
- Python 3.9+
- 网络环境可访问你的 AI 接口
- 支持视觉输入的模型接口

## 安装依赖

```bat
python -m pip install PyQt5 requests pyautogui pillow
```

如果安装较慢，可以使用清华源：

```bat
python -m pip install PyQt5 requests pyautogui pillow -i https://pypi.tuna.tsinghua.edu.cn/simple
```

也可以创建 `requirements.txt`：

```txt
PyQt5
requests
pyautogui
pillow
```

然后执行：

```bat
python -m pip install -r requirements.txt
```

## 运行

```bat
python auto_grader_gui.py
```

## 使用方法

### 1. 配置 API

在 `API` 页填写：

```text
API Key
接口地址 Base URL
模型 ID
```

接口地址填写 Base URL 即可，例如：

```text
https://api.example.com/v1
```

程序会自动拼接：

```text
/chat/completions
```

最终请求地址为：

```text
https://api.example.com/v1/chat/completions
```

新注册阿里云用户有免费额度：

```text
https://help.aliyun.com/zh/model-studio/new-free-quota
```

填写完成后点击 `测试接口`，确认接口可用。

### 2. 设置阅卷参数

在 `阅卷参数` 页依次设置：

```text
答题截图区域
分数输入框
下一题/提交按钮
批改次数
刷新等待
变化阈值
```

说明：

- `答题截图区域`：框选学生答案所在区域
- `分数输入框`：记录网页中输入分数的位置
- `下一题/提交按钮`：记录提交或下一题按钮的位置
- `批改次数`：设置为 `0` 表示无限循环
- `刷新等待`：点击下一题后最多等待页面刷新多少秒
- `变化阈值`：判断下一份是否刷新成功的图片差异阈值，建议 `1.0 ~ 3.0`

### 3. 输入题目和参考答案

在 `题目与答案` 页可以填写：

```text
题目文字
参考答案文字
题目图片
参考答案图片
```

文字和图片都可以同时提供。模型会综合题目、参考答案、评分说明和学生作答截图进行评分。

### 4. 输入评分说明

在 `评分说明` 页填写评分细则，例如：

```text
本题满分 5 分。
1. 答出核心含义得 2 分。
2. 结合原文分析得 2 分。
3. 表达清楚、语言通顺得 1 分。
意思相近可酌情给分。
```

评分说明越明确，模型打分越稳定。

### 5. 开始阅卷

点击 `开始阅卷` 后，程序会自动缩到右上角小窗。

右上角小窗会显示：

```text
状态：阅卷中 | 已批：3 | 剩余：7
```

如果批改次数为 `0`，剩余会显示：

```text
剩余：无限
```

小窗按钮：

```text
展开
停止
```

### 6. 停止阅卷

点击 `停止` 后，程序会阻止后续操作：

- 不再截图
- 不再调用下一轮 AI
- 不再填分
- 不再点击提交
- 不再点击下一题

如果停止时已经发出 API 请求，程序不会强制中断该请求，但请求返回后会丢弃结果，不再填分和提交。


## 常见问题

### ModuleNotFoundError: No module named 'requests'

执行：

```bat
python -m pip install requests
```

或一次安装所有依赖：

```bat
python -m pip install PyQt5 requests pyautogui pillow
```

### ModuleNotFoundError: No module named 'pyautogui'

执行：

```bat
python -m pip install pyautogui
```

### 下一份还没刷新就开始打分

在 `阅卷参数` 页调整：

```text
刷新等待：调大，例如 20 或 25 秒
变化阈值：调低，例如 1.2 或 1.5
```

### API 测试失败

检查：

```text
API Key 是否正确
接口地址是否正确
模型 ID 是否正确
模型是否支持图片输入
接口是否兼容 /chat/completions
网络是否能访问接口
```

## 注意事项

1. 本工具通过屏幕截图和模拟鼠标键盘完成自动批改，请在使用前确认网页位置稳定。
2. 批量运行前建议先设置批改次数为 `1`，测试一份确认正确后再批量运行。
3. 模型评分结果仅供辅助，应由使用者自行确认评分规则和结果准确性。
4. 不同阅卷网站的界面刷新速度不同，需要根据实际情况调整刷新等待和变化阈值。

## License

仅供学习和个人使用。若用于实际批改场景，请自行确认数据安全、平台规则和评分责任。
