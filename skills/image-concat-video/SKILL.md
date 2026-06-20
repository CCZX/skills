# 图片合并生成视频

将文件夹内的图片按命名规则（如 `mm-ss.PNG`）依次处理，生成幻灯片视频。

## 触发条件

当用户想要将图片合并生成视频时使用，例如：
- "把图片合并成视频"
- "生成幻灯片视频"
- "图片转视频"

## 输入参数

| 参数 | 说明 | 默认值 |
|------|------|--------|
| `folder` | 图片所在文件夹路径 | 必填 |
| `output` | 输出视频文件名 | `output.mp4` |
| `fps` | 帧率 | `30` |
| `resolution` | 分辨率，如 `1920x1080` | 原图尺寸 |

## 交互流程

### 第一步：检查环境

确认 `ffmpeg` 已安装：
```bash
which ffmpeg
```

### 第二步：解析图片命名

图片命名格式为 `mm-ss.PNG`，表示该图片在 `mm:ss` 到下一个时间戳之间显示。

例如 `00-08.PNG` 表示在 0s-8s 显示该图片。

**时间计算规则**：
- 文件名 `mm-ss.PNG` 中的 `mm-ss` 是**结束时间**
- 起始时间 = 上一个文件的结束时间
- 第一张图片从 0s 开始

### 第三步：创建视频片段

对每张图片执行：
```bash
ffmpeg -y -loop 1 -i "{image}" -t {duration} -r {fps} -s {resolution} -pix_fmt yuv420p -c:v libx264 -preset ultrafast "temp{index}.mp4"
```

参数说明：
- `-loop 1`: 循环播放图片直到达到指定时长
- `-t {duration}`: 该片段持续秒数
- `-preset ultrafast`: 快速编码

### 第四步：合并视频

创建拼接文件：
```bash
printf "file 'temp0.mp4'\nfile 'temp1.mp4'\n..." > concat.txt
```

合并：
```bash
ffmpeg -y -f concat -safe 0 -i concat.txt -c copy "{output}"
```

### 第五步：验证视频

```bash
ffprobe -v error -show_entries format=duration,size -show_entries stream=width,height,codec_name -of default=noprint_wrappers=1 "{output}"
```

### 第六步：清理临时文件

```bash
rm -f temp*.mp4 concat.txt
```

---

## 输出格式

```
【视频生成完成】
输入文件夹：{folder}
输出文件：{output}
时长：{duration} 秒
分辨率：{width}x{height}
编码：{codec}
大小：{size}
```

---

## 时间线表格

| 时间段 | 图片文件 |
|--------|----------|
| 0s-{duration1}s | {file1} |
| {duration1}s-{duration2}s | {file2} |
| ... | ... |

---

## 注意事项

- 图片格式支持：PNG、JPG、JPEG
- 所有图片会被缩放到统一分辨率
- 每张图片的显示时长由文件名中的时间戳差值决定
- 建议图片命名连续无跳跃，如 `00-08`, `08-16`, `16-25`
- 如遇编码问题，ffmpeg 会自动选择兼容的像素格式

---

## 错误处理

| 错误 | 解决方案 |
|------|----------|
| `ffmpeg: command not found` | 提示用户安装 ffmpeg |
| `No such file or directory` | 检查文件夹路径是否正确 |
| `Invalid data found` | 检查图片格式是否支持 |