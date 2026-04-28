# 坦克大战 - Battle City

经典坦克大战游戏的 HTML5/Canvas 实现。纯前端，无需安装，打开浏览器即可游玩。

## 试玩

通过 GitHub Pages 游玩：`https://<你的用户名>.github.io/tank-battle/`

（将仓库 push 到 GitHub 后，在 Settings > Pages 中启用即可）

## 操作说明

| 按键 | 功能 |
|------|------|
| `W` / `↑` | 向上移动 |
| `S` / `↓` | 向下移动 |
| `A` / `←` | 向左移动 |
| `D` / `→` | 向右移动 |
| `空格` / `J` | 射击 |
| `Enter` | 开始/重新开始游戏 |

## 游戏规则

- 控制黄色坦克，消灭所有红色敌方坦克
- 保护基地（金色鹰标）不被摧毁
- 己方坦克有 3 条命
- 每消灭一个敌人得 100 分
- 消灭所有敌人后进入下一关

## 特点

- ✅ 平滑的坦克移动和转向（经典对齐机制）
- ✅ AI 敌方坦克，会追击基地
- ✅ 可摧毁的砖墙、坚固的钢墙
- ✅ 水面障碍和森林隐蔽
- ✅ 爆炸粒子特效
- ✅ 计分和最高分记录（localStorage）
- ✅ 无限关卡 progression

## 文件结构

```
├── index.html    # 完整游戏（HTML + CSS + JavaScript）
└── README.md     # 本文件
```

## 技术栈

- HTML5 Canvas
- 原生 JavaScript（ES6+）
- CSS3
- 无外部依赖

## 许可

MIT License
