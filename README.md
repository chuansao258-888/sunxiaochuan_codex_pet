# 孙笑川·带带川（大脸版）

一个穿着深色西装、戴着眼镜、抱着双臂的 Codex 自定义桌面宠物。严肃的表情配上大头小身子的造型，让带带川陪你写代码、看任务。

<p align="center">
  <img src="images/idle.gif" alt="带带川待机动画" width="192">
</p>

## 宠物预览

动画素材里有待机、走动、挥手等姿态，以及不同的表情和动作。实际展示哪些动作、何时播放，由 Codex 客户端控制。

![带带川的几种动作预览](images/actions.png)

## 安装

1. 下载本仓库，将 `pet.json` 和 `spritesheet.webp` 放进同一个名为 `daidai-chuan` 的文件夹。
2. 将文件夹放到宠物目录：
   - Windows：`%USERPROFILE%\.codex\pets\daidai-chuan\`
   - macOS / Linux：`~/.codex/pets/daidai-chuan/`
3. 在 Codex 的宠物设置中刷新列表，选择 **孙笑川·带带川（大脸版）**。

安装后的目录结构：

```text
daidai-chuan/
├── pet.json
└── spritesheet.webp
```

## 文件说明

| 文件 | 用途 |
| --- | --- |
| `pet.json` | 宠物 ID、名称、描述和素材配置 |
| `spritesheet.webp` | 第 2 版宠物动画精灵图 |
| `images/` | README 使用的预览图片，无需复制到宠物目录 |

预览图由仓库内的精灵图生成。当前版本是独立人物造型，没有小米粥铁桶窝。

