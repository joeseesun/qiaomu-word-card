# 词卡视觉规范

## 字体引入

**标题/主词**：仓耳今楷02（TsangerJinKai）
**正文/释义**：仓耳今楷02（统一风格）或 NotoSerifSC（楷宋混排）

```html
<style>
@font-face {
  font-family: 'TsangerJinKai';
  src: url('file:///Users/joe/.claude/skills/qiaomu-word-card/assets/TsangerJinKai02-W04.ttf') format('truetype');
  font-weight: normal;
  font-style: normal;
  font-display: block;
}
@font-face {
  font-family: 'NotoSerifSC';
  src: url('file:///Users/joe/.claude/skills/qiaomu-word-card/assets/NotoSerifSC-Regular.ttf') format('truetype');
  font-weight: normal;
  font-style: normal;
  font-display: block;
}
</style>
```

**字体栈**：
```css
:root {
  --font-title: 'TsangerJinKai', serif;
  --font-body: 'TsangerJinKai', serif;
  --font-label: 'TsangerJinKai', sans-serif;
  --font-serif: 'NotoSerifSC', serif;
  --font-mono: 'SF Mono', 'Menlo', monospace;
}
```

## 字号规范

| 层级 | 600px 固定值 | 说明 |
|------|-------------|------|
| 主词条 | 64-96px | 视觉核心，最大冲击 |
| 音标/拼音 | 20-24px | 清晰可辨 |
| 中文释义 | 28-36px | 仅次于主词的视觉权重 |
| 例句 | 18-20px | 辅助信息 |
| 小注/词源 | 16-17px | 补充说明 |
| 标签 | 14-16px | 系列名、词性 |
| 页脚 | 13-15px | 最小可读 |

## 基础卡片 CSS

```css
:root {
  --color-bg: #f5f3ed;
  --color-text: #1a1a1a;
  --color-accent: #c0392b;
  --color-muted: #555;
}

* { box-sizing: border-box; margin: 0; padding: 0; }

body {
  margin: 0;
  background: var(--color-bg);
}

.card {
  width: 600px;
  background: var(--color-bg);
  padding: 40px;
  display: flex;
  flex-direction: column;
  justify-content: center;
  min-height: 600px;
  position: relative;
  overflow: hidden;
}

/* 纸张噪点纹理 */
.card::before {
  content: '';
  position: absolute;
  inset: 0;
  background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)' opacity='0.04'/%3E%3C/svg%3E");
  pointer-events: none;
  z-index: 0;
}

.card > * { position: relative; z-index: 1; }
```

## 配色方案

| 主题 | accent 颜色 | 适用场景 |
|------|------------|---------|
| 朱砂红 | `#c0392b` | 默认、中文词、复古感 |
| 墨黑 | `#1a1a1a` | 严肃、哲学、极简 |
| 靛蓝 | `#2c3e8c` | 英文词、学术、知识 |
| 古铜 | `#8b6914` | 词源、历史、文化 |
| 墨绿 | `#1a4a3a` | 自然、生命、环保 |
| 紫檀 | `#5b2d8e` | 艺术、情感、诗意 |

**配色选择建议**：
- 中文词 → 朱砂红 或 墨黑
- 英文词 → 靛蓝
- 双语术语 → 朱砂红
- 短句引语 → 根据情感色调选择

## 装饰元素

### 系列标签区（顶部）
```css
.series-label {
  font-family: var(--font-label);
  font-size: 14px;
  letter-spacing: 0.15em;
  text-transform: uppercase;
  color: var(--color-accent);
  opacity: 0.8;
}
```

### 主词条（核心视觉）
```css
.headword {
  font-family: var(--font-title);
  font-size: 72px;
  font-weight: normal;
  line-height: 1.1;
  color: var(--color-text);
  letter-spacing: 0.02em;
}
```

### 发音/音标
```css
.pronunciation {
  font-family: var(--font-serif);
  font-size: 22px;
  color: var(--color-muted);
  letter-spacing: 0.03em;
  margin-top: 8px;
}
```

### 释义区
```css
.meaning {
  font-family: var(--font-body);
  font-size: 32px;
  font-weight: normal;
  line-height: 1.4;
  color: var(--color-text);
  margin-top: 24px;
}
```

### 例句
```css
.example {
  font-family: var(--font-body);
  font-size: 18px;
  line-height: 1.7;
  color: var(--color-muted);
  font-style: italic;
  margin-top: 16px;
  padding-left: 20px;
  border-left: 3px solid var(--color-accent);
  opacity: 0.85;
}
```

### 分隔线
```css
.divider {
  height: 2px;
  background: var(--color-accent);
  opacity: 0.3;
  margin: 20px 0;
}
```

### 页脚
```css
.footer {
  font-family: var(--font-label);
  font-size: 13px;
  color: #999;
  letter-spacing: 0.1em;
  margin-top: auto;
  padding-top: 20px;
}
```

## 卡片宽度方案

| 宽度 | viewport | device_scale_factor | 输出 PNG 宽度 | 适用场景 |
|------|----------|---------------------|-------------|---------|
| 600px | width=600 | 2x | 1200px | 手机（默认） |
| 800px | width=800 | 2x | 1600px | 桌面/博客 |

切换触发词：「桌面」「电脑看」「博客」「PPT」「iPad」「宽一点」→ 自动用 800px。
