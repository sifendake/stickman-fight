# 🔥 火柴人大战 - Stickman Fight

一款双人对战火柴人搏斗游戏，使用纯 HTML5 Canvas 制作。

## 🎮 游戏截图

![stickman-fight](screenshot.png)

## 🕹️ 操作说明

| 操作 | 玩家 1 | 玩家 2 |
|------|--------|--------|
| 移动 | W/A/S/D | ↑/←/↓/→ |
| 跳跃 | W | ↑ |
| 拳击 | F | . (句号) |
| 踢击 | G | / (斜杠) |
| 格挡 | S | ↓ |
| 重新开始 | R | R |

## 🎯 游戏规则

- **三局两胜制**：先赢两局者获胜
- 每局 99 秒，时间结束时血量多者胜
- 拳击伤害 7 点，踢击伤害 12 点
- 连击有额外伤害加成
- 格挡可以完全防御攻击

## 🚀 运行方式

直接在浏览器中打开 `index.html` 即可开始游戏。

或者使用任意 HTTP 服务器：

```bash
python -m http.server 8000
# 访问 http://localhost:8000
```

## 🛠️ 技术栈

- HTML5 Canvas
- 纯 JavaScript（无框架）
- CSS3 动画

## 📄 许可

MIT License
