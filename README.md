# GPT · 白龙少女

一只在 Codex 桌面陪你工作的白龙。她会跟着指针转头，跑起来时把翅膀收在身后，工作时戴上圆眼镜，坐在卷起的尾巴旁敲键盘。

<p align="center">
  <img src="media/actions.gif" height="218" alt="GPT 九种动作和十六个环视方向">
  <img src="media/typing-16.gif" height="218" alt="GPT 戴着圆眼镜看电脑打字">
</p>

**[安装包](GPT.zip) · [离线互动预览](GPT.html) · [角色立绘](media/GPT.png) · [全部动作视频](media/actions.mp4)**

## 安装

1. 下载 `GPT.zip`，解压得到 `gpt` 文件夹。若已下载整个仓库，也可以直接使用 [pet/gpt](pet/gpt)。
2. 把 `gpt` 放进 Codex 的 `pets` 目录。在 Windows 上，默认位置为 `%USERPROFILE%\.codex\pets\gpt\`。如果自定义了 `CODEX_HOME`，请使用该目录下的 `pets\gpt\`。已有同名桌宠时，先按需备份。
3. 确认 `pet.json` 和 `spritesheet-extended.png` 直接位于 `gpt` 内。打开 Codex 的智能伙伴设置，选择 **GPT**。若列表还没更新，重启 Codex 后再查看。

建议从 **175 像素**宽度开始试用。安装包只包含角色描述和透明图集，保留客户端原有的大小设置。

## 预览

单独下载 `GPT.html`，用浏览器打开即可离线播放。选择「自动演示」查看全部动作，或选择「环视」后在角色周围移动指针。页面支持浅色和深色背景、暂停、逐帧查看与放大。独立 16 帧动画在首次选择时才解码。

| 动画 | 播放方式 | 一轮时长 |
| --- | --- | --- |
| [原生打字](media/typing.gif) | Codex v2 工作动画，6 帧 | 0.82 秒 |
| [独立打字](media/typing-16.gif) | 预览页「独立 16 帧」、[视频](media/typing-16.mp4) 或 [透明图集](media/typing-16.png) | 1.28 秒 |

两个循环都只让敲键的手活动。头发、眼镜、衣纹和电脑沿用同一张底图，避免打字时细线闪动。独立图集按从左到右、从上到下的顺序排列，每格 314 × 314 像素，每帧 80 毫秒。

## 角色文件

[原生图集](pet/gpt/spritesheet-extended.png) 使用 v2 格式，尺寸为 1536 × 2288 像素，分成 8 列、11 行，每格 192 × 208 像素。前九行依次为待机、右跑、左跑、挥手、跳跃、受挫、等待、工作和检查。最后两行是从正上方开始、顺时针排列的 16 个注视方向。

角色造型参考 [ZipZipPipe 的《龙娘三视图》](https://www.bilibili.com/opus/1238613841710940181) 中的 GPT 白龙，改绘为小比例桌宠。图像由 AI 辅助生成。本项目为非官方同人作品，与 OpenAI 无隶属关系。
