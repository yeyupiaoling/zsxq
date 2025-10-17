# 《FunASR语音识别GUI界面应用》

# 前言

本文将介绍一个基于FunASR开发的语音识别界面应用，这个应用可以选择本地音频，也可以录音识别。支持多种音频格式和视频格式，可以对识别的结果加上时间戳做成字幕。

# 安装环境

1. 安装Pytorch，根据自己机器的情况可以选择安装CPU版本或者GPU版本的Pytorch。
```shell
# 安装CPU版本的Pytorch
conda install pytorch torchvision torchaudio cpuonly -c pytorch
# 安装GPU版本的Pytorch
conda install pytorch torchvision torchaudio pytorch-cuda=11.8 -c pytorch -c nvidia
```

2. 安装ffmpeg和pyaudio。
```shell
conda install ffmpeg pyaudio
```

3. 安装其他依赖库。
```shell
pip install -r requirements.txt -i https://pypi.tuna.tsinghua.edu.cn/simple
```

# 使用

执行`main.py`即可启动程序，一共有四个功能，分别是短语音识别、长语音识别、录音识别、播放音频。

1. 短音频识别，可以选择一个较短的音频或者视频，便可得到结果，这个长度没有固定的限制，一般把小于30秒或者50秒的作为短音频。
![](/images/cf8d4bfead6a5b0d1e23556bf320eef9.jpeg)

2. 长音频识别，长音频识别有两种模型，第一种是不添加时间戳的，全部结果拼接起来。长音频识别的方式其实就是使用VAD模型把长音频裁剪成多段的短音频，然后再识别的。
![](/images/87cfaea98078c788691a7ed533d4d254.png)

3. 长音频识别（时间戳），第二种是显示时间戳，可以知道每句话开始的时间和结束的时间，可以用于制作字幕。
![](/images/adea48a69eee5e7baa0e385b6f826ce2.png)

4. 录音识别，录音识别是一边说话一边出结果，这种识别方式是流式的。当点击停止录音之后，是使用全部的录音再次执行识别，提高最终的准确率。
![](/images/5c98bcbf8f7ca1cf434c14baa953b816.png)

5. 播放音频，当选择了音频或者录音识别了，可以点击播放音频按钮播放音频，只能播放音频格式，不支持播放视频格式。
![](/images/186dcf845edcb3d5020c961d9036de54.png)



**扫码入知识星球，搜索【FunASR语音识别GUI界面应用】获取源码**

<div align="center">
  <img src="https://yeyupiaoling.cn/zsxq.png" alt="知识星球" width="400">
</div>

