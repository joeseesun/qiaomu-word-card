# HTML 骨架与可用区块

## 设计理念

不做固定模板，而是提供**一套基础骨架 + 若干可组装区块**。AI 根据内容深度自由组合。

基础骨架提供：字体、纸张纹理、配色变量、卡片容器。
内容区块按需插入，每个区块有独立 CSS 类。

---

## 基础骨架（每个卡片必须包含）

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=600">
  <style>
  @font-face {
    font-family: 'TsangerJinKai';
    src: url('file:///Users/joe/.claude/skills/qiaomu-word-card/assets/TsangerJinKai02-W04.ttf') format('truetype');
    font-weight: normal; font-style: normal; font-display: block;
  }
  @font-face {
    font-family: 'NotoSerifSC';
    src: url('file:///Users/joe/.claude/skills/qiaomu-word-card/assets/NotoSerifSC-Regular.ttf') format('truetype');
    font-weight: normal; font-style: normal; font-display: block;
  }
  :root {
    --color-bg: #f5f3ed;
    --color-text: #1a1a1a;
    --color-accent: #c0392b;  /* 根据内容调色 */
    --color-muted: #555;
    --font-title: 'TsangerJinKai', serif;
    --font-body: 'TsangerJinKai', serif;
    --font-label: 'TsangerJinKai', sans-serif;
    --font-serif: 'NotoSerifSC', serif;
  }
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body { margin: 0; background: var(--color-bg); }
  .card {
    width: 600px; background: var(--color-bg); padding: 40px;
    display: flex; flex-direction: column;
    min-height: 600px; position: relative; overflow: hidden;
  }
  .card::before {
    content: ''; position: absolute; inset: 0;
    background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)' opacity='0.04'/%3E%3C/svg%3E");
    pointer-events: none; z-index: 0;
  }
  .card > * { position: relative; z-index: 1; }
  </style>
</head>
<body>
<div class="card">
  <!-- 按需插入区块 -->

  <!-- 页脚（始终在最后） -->
  <div class="footer">@vista8 · 向阳乔木推荐看</div>
</div>
</body>
</html>
```

---

## 可用区块样式

以下每个区块都有 CSS 和 HTML 示例。按需插入 `<style>` 和对应 HTML。

### 区块：系列标签

```css
.series-label {
  font-family: var(--font-label); font-size: 14px;
  letter-spacing: 0.15em; color: var(--color-accent); opacity: 0.8;
}
```
```html
<div class="series-label">小众词典 · VOL.01</div>
```

### 区块：中文主词

```css
.headword-zh {
  font-family: var(--font-title); font-size: 80px; font-weight: normal;
  line-height: 1.1; color: var(--color-text); letter-spacing: 0.04em;
  margin-top: 20px;
}
.pinyin {
  font-family: var(--font-serif); font-size: 20px; color: var(--color-muted);
  letter-spacing: 0.03em; margin-top: 6px;
}
```
```html
<div class="headword-zh">见微知著</div>
<div class="pinyin">jiàn wēi zhī zhù</div>
```

### 区块：英文/外文主词

```css
.headword-en {
  font-family: var(--font-serif); font-size: 64px; font-weight: normal;
  line-height: 1.1; color: var(--color-text); letter-spacing: -0.01em;
  margin-top: 20px;
}
.ipa {
  font-family: var(--font-serif); font-size: 20px; color: var(--color-muted);
  letter-spacing: 0.02em; margin-top: 6px;
}
.pos-tag {
  font-family: var(--font-label); font-size: 13px; color: var(--color-accent);
  letter-spacing: 0.08em; margin-top: 2px; opacity: 0.7;
}
```
```html
<div class="headword-en">sonder</div>
<div class="ipa">/ˈsɒndər/</div>
<div class="pos-tag">noun</div>
```

### 区块：分隔线

```css
.divider {
  height: 2px; background: var(--color-accent); opacity: 0.3;
  margin: 20px 0; width: 60px;
}
```

### 区块：释义

```css
.meaning {
  font-family: var(--font-title); font-size: 28-36px; font-weight: normal;
  line-height: 1.4; color: var(--color-text);
}
.meaning-en {
  font-family: var(--font-serif); font-size: 18px; line-height: 1.6;
  color: var(--color-muted); margin-top: 8px;
}
```
```html
<div class="meaning">看到微小的细节，就能推知显著的趋势。</div>
<div class="meaning-en">From one small clue, one can see what is coming.</div>
```

### 区块：典故/故事（成语必加）

```css
.story {
  font-family: var(--font-body); font-size: 18px; line-height: 1.8;
  color: var(--color-text); margin-top: 20px;
  padding: 16px 20px;
  background: rgba(0,0,0,0.025);
  border-left: 3px solid var(--color-accent);
}
```
```html
<div class="story">
  相传商纣王命人做了一双象牙筷子。箕子见后叹息：用了象牙筷子，就不会再用陶碗，必然要配玉杯；
  有了玉杯象牙筷，就不会再吃粗茶淡饭……从这个小小的筷子，便能看到亡国的征兆。
</div>
```

### 区块：词源/背景

```css
.origin {
  font-family: var(--font-serif); font-size: 16px; line-height: 1.7;
  color: #666; margin-top: 16px;
}
.origin-label {
  font-family: var(--font-label); font-size: 12px;
  letter-spacing: 0.1em; color: var(--color-accent); opacity: 0.7;
  margin-bottom: 4px;
}
```
```html
<div class="origin">
  <div class="origin-label">词源</div>
  由作家 John Koenig 在《The Dictionary of Obscure Sorrows》中创造。
</div>
```

### 区块：例句

```css
.example {
  font-family: var(--font-body); font-size: 17px; line-height: 1.7;
  color: var(--color-muted); margin-top: 16px;
  padding-left: 20px; border-left: 3px solid var(--color-accent);
}
.example-en {
  font-family: var(--font-serif); font-size: 16px; line-height: 1.6;
  color: #777; margin-top: 4px; font-style: italic;
}
```
```html
<div class="example">真正的智者，往往见微知著，未雨绸缪。</div>
<div class="example-en">A wise person sees the big picture from the smallest details.</div>
```

### 区块：解读/洞见

```css
.insight {
  font-family: var(--font-body); font-size: 18px; line-height: 1.7;
  color: var(--color-muted); margin-top: 16px;
  padding-top: 16px;
  border-top: 1px solid rgba(0,0,0,0.08);
}
```
```html
<div class="insight">
  在信息爆炸的时代，"见微知著"不是天赋，而是一种刻意练习——
  学会在噪音中捕捉信号，在碎片中拼出全貌。
</div>
```

### 区块：引语（主内容）

```css
.quote-text {
  font-family: var(--font-title); font-size: 34px; font-weight: normal;
  line-height: 1.5; color: var(--color-text); margin-top: 24px;
}
.quote-text-en {
  font-family: var(--font-serif); font-size: 20px; font-weight: normal;
  line-height: 1.5; color: var(--color-muted); margin-top: 14px;
  font-style: italic;
}
.attribution {
  font-family: var(--font-label); font-size: 15px; color: var(--color-accent);
  letter-spacing: 0.08em; margin-top: 16px; opacity: 0.7;
}
```

### 区块：页脚

```css
.footer {
  font-family: var(--font-label); font-size: 13px; color: #999;
  letter-spacing: 0.1em; margin-top: auto; padding-top: 20px;
}
```

---

## 组装示例

### 成语卡：见微知著

```html
<div class="card">
  <div class="series-label">成语故事 · VOL.01</div>
  <div class="headword-zh">见微知著</div>
  <div class="pinyin">jiàn wēi zhī zhù</div>
  <div class="divider"></div>
  <div class="meaning">看到微小的细节，<br>就能推知事物的全貌和发展趋势。</div>
  <div class="story">
    商纣王命人做了一双象牙筷子。箕子见后叹息：<br>
    用了象牙筷，就不会再用陶碗，必配玉杯；<br>
    有了玉杯象牙筷，就不会再吃粗食……<br>
    从一双筷子，便看到了亡国的征兆。
  </div>
  <div class="example">真正的智者，往往见微知著，未雨绸缪。</div>
  <div class="insight">
    "见微知著"不是天赋，而是一种刻意练习——<br>
    在信息爆炸的时代，学会在噪音中捕捉信号。
  </div>
  <div class="footer">@vista8 · 向阳乔木推荐看</div>
</div>
```

### 英文词卡：sonder

```html
<div class="card">
  <div class="series-label">小众词典 · VOL.01</div>
  <div class="headword-en">sonder</div>
  <div class="ipa">/ˈsɒndər/</div>
  <div class="pos-tag">noun</div>
  <div class="divider"></div>
  <div class="meaning">过客意识</div>
  <div class="meaning-en">The realization that each random passerby has a life as vivid and complex as your own.</div>
  <div class="origin">
    <div class="origin-label">词源</div>
    由作家 John Koenig 在《The Dictionary of Obscure Sorrows》中创造，描述一种突然意识到每个陌生人都有着和你一样丰富人生的主观体验。
  </div>
  <div class="example">"I had a moment of sonder at the train station."</div>
  <div class="example-en">我在火车站突然意识到，每个匆匆路过的陌生人都有着和我一样丰富而复杂的人生。</div>
  <div class="footer">@vista8 · 向阳乔木推荐看</div>
</div>
```

---

## AI 组装规则

1. **所有卡片共享基础骨架**（字体、纹理、配色变量、卡片容器）
2. **headword 区块必须有**，其他区块按内容需要插入
3. **成语必须有 story 区块**（典故故事是成语卡的核心价值）
4. **英文词有 origin/词源时必须加**（词源故事增加趣味性）
5. **区块间距**：各区块之间用 `margin-top` 控制节奏，不要全用分隔线
6. **分隔线克制使用**：一张卡片最多 1 条 `.divider`
7. **accent 颜色可变**：成语可用朱砂红，英文词可用靛蓝，引语可用墨黑
8. **字号可微调**：根据内容量调整，但 headword 必须 ≥ 48px，正文 ≥ 16px
