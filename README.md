# /xiaohongshu — 小红书爆款文案生成器

一个 Claude Code Skill，把你的 idea 变成小红书爆款文案。

## 功能

从一个模糊的想法到可直接发布的完整文案，全流程引导：

```
💡 你的 idea → 📋 3个选题方向 → 📐 内容结构 → 📝 完整文案 → 🎨 封面标题 + 标签
```

### 流程

1. **收集信息** — 目标人群、主题、风格（干货/情绪/故事/口播）
2. **生成选题** — 3个有传播力的方向，你来选
3. **内容结构** — 开头钩子 + 中间节奏 + 结尾互动
4. **完整文案** — 口语化，300-800字，直接可用
5. **封面 + 标签** — 3个封面标题建议 + 关键词标签

## 安装

```bash
git clone https://github.com/你的用户名/xiaohongshu-skill.git
cd xiaohongshu-skill
bash install.sh
```

或者手动复制：

```bash
cp xiaohongshu.md ~/.claude/commands/
```

## 使用

在 Claude Code 中：

```
/xiaohongshu                          # 进入引导流程
/xiaohongshu 职场穿搭，目标25-35上班族   # 带参数直接开始
```

## 示例

```
> /xiaohongshu AI时代full-stack builder的文案

🔥 方向 1：AI时代最值钱的人：Full-Stack Builder（不是程序员）
🔥 方向 2：还在只做螺丝钉？一个人用AI做出完整产品的5个能力层
🔥 方向 3：我用Claude Code一周做出了一个完整App

> 2

📐 内容结构 → 📝 完整文案 → 🎨 封面建议 + 标签
```

## 适用风格

| 风格 | 特点 |
|------|------|
| 🧠 干货型 | 高信息密度，清单式，让人收藏 |
| 💭 情绪型 | 共鸣感强，说出读者心声 |
| 📖 故事型 | 个人经历，有起伏转折 |
| 🎤 口播型 | 口语化，适合出镜讲述 |

## License

MIT
