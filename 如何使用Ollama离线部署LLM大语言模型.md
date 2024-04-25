
# 如果你没有离线部署 LLM 模型的需求，请直接查看[如何在线添加模型](https://github.com/1Panel-dev/MaxKB/wiki/2.3-%E6%A8%A1%E5%9E%8B%E7%AE%A1%E7%90%86)

本文以在 Ollama 中 **离线部署**  qwen:0.5b 模型为例。
## 1. 下载模型
访问 huggingface 下载 qwen1_5-0_5b-chat-q5_k_m.gguf 模型。
```
https://huggingface.co/Qwen/Qwen1.5-0.5B-Chat-GGUF/tree/main
```
<image width='800px' hight='450px' src='https://github.com/1Panel-dev/MaxKB/assets/52996290/f554554f-a12e-42f9-9740-c20337945d45'></image>


## 2. 上传 Qwen1.5-0.5B-Chat-GGUF 模型离线文件到 Ollama 所在服务器

## 3. 创建Ollama Modelfile

创建一个名为 Modelfile 的文件，内容如下：
```
FROM ./qwen1_5-0_5b-chat-q5_k_m.gguf

TEMPLATE """{{ if .System }}<|im_start|>system
{{ .System }}<|im_end|>{{ end }}<|im_start|>user
{{ .Prompt }}<|im_end|>
<|im_start|>assistant
"""

PARAMETER stop "<|im_start|>"
PARAMETER stop "<|im_end|>"
```
说明：不同模型的 Modelfile 内容不同，可参考 Ollama 官网 [参数设置](https://ollama.com/library/qwen:0.5b) 。
<image width='800px' hight='450px' src='https://github.com/1Panel-dev/MaxKB/assets/52996290/c67da913-01e3-492c-ac1e-7d7ed32638ff'></image>


## 4. 在Ollama中创建模型
执行以下命令，创建模型：
```
ollama create qwen:0.5b -f Modelfile
```
执行以下命令，确认模型存在：
```
ollama list
```
<img width="629" alt="image" src="https://github.com/1Panel-dev/MaxKB/assets/52996290/8ae1a5cd-d7ea-472d-8949-cea7f5912c12">

## 5. 在 MaxKB中 添加 Ollama 模型 对接上面创建的 qwen:0.5b 模型

<image width='800px' hight='450px' src='https://github.com/1Panel-dev/MaxKB/assets/52996290/01a61609-e678-4eb3-8833-4bcdaa79a775'></image>

