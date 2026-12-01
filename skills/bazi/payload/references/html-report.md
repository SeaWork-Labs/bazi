# HTML 报告版式 · 人生全局发展规划

## 生辰信息门禁（先于一切分析）

**信息未齐：禁止排盘、禁止输出 HTML 报告。** 只用对话追问缺项，可一次列全。

### 必填项

| 字段 | 要求 | 说明 |
|------|------|------|
| 历法 | **公历** 或 **农历** | 未说明必须追问 |
| 出生日期 | 年月日完整 | 农历确认闰月 |
| 出生时刻 | 几点几分（至少到时辰） | 无时刻必须追问 |
| 出生地点 | 省市区或城市 | 用于 **真太阳时** 校正 |

可选：姓名、性别。

### 追问示例

> 为把生辰四柱按真太阳时整理准确，请补充：  
> 1）该日期是 **公历** 还是 **农历**？  
> 2）出生 **几点几分**？  
> 3）出生 **地点**（省市区/城市）？  
> 信息齐全后再生成「人生全局发展规划」。

时辰/地点不详：说明精度下降，须用户确认是否接受近似后再继续。

### 齐全后

再进入整理与第 1 轮 HTML。meta 写明：历法、钟表时刻、地点、真太阳时是否已校正。

---

## 总原则

- 报告标题统一：**人生全局发展规划**（可带「基础篇 / 完整篇」）。
- 定位：传统文化结构解读 + 自我认知；**不作算命、不宣称改运**。
- 主体用 HTML；「继续分析」放对话文本。
- 禁止「免费」「付费」；禁止恐吓式吉凶断语。
- 风格：浅色宣纸感、墨色正文、金色细线；安全标签 only。
- 禁止 HTML 内 `a`/`button` 做「继续分析」。

## 第 1 轮 HTML 结构（必须按序）

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="utf-8" />
  <title>人生全局发展规划 · 基础篇</title>
  <style>
    body { font-family: "Songti SC","STSong","SimSun",serif; color:#3b2f2a; background:#f7f1e6; line-height:1.65; margin:0; padding:24px; }
    .wrap { max-width:860px; margin:0 auto; }
    h1 { font-size:1.6rem; letter-spacing:.12em; text-align:center; margin:0 0 8px; }
    .sub { text-align:center; color:#6b5e55; font-size:.9rem; margin-bottom:20px; }
    .meta { border-bottom:1px solid #c9a22755; padding-bottom:12px; margin-bottom:18px; font-size:.92rem; text-align:center; }
    .pillars { display:grid; grid-template-columns:repeat(4,1fr); gap:10px; margin:16px 0 24px; }
    .pillar { background:#fffaf0; border:1px solid #c9a22755; border-radius:8px; padding:12px 8px; text-align:center; }
    .pillar.day { border-color:#8b6914; box-shadow:0 0 0 1px #8b691433; }
    .pillar .label { font-size:.8rem; color:#6b5e55; }
    .pillar .gz { font-size:1.6rem; font-weight:700; letter-spacing:.2em; margin:6px 0; }
    .pillar .ss,.pillar .ny,.pillar .hide,.pillar .ds { font-size:.78rem; color:#5a4e45; }
    .gong { display:flex; gap:16px; flex-wrap:wrap; justify-content:center; font-size:.9rem; margin-bottom:12px; }
    section { margin:22px 0; padding-top:8px; border-top:1px dashed #c9a22766; }
    h2 { font-size:1.15rem; margin:0 0 10px; }
    .card { background:#fffaf0; border:1px solid #e5d3a8; border-radius:8px; padding:10px 12px; margin:8px 0; }
    .card h3 { margin:0 0 6px; font-size:.95rem; color:#8b6914; }
    ul { margin:6px 0 6px 1.2em; }
    table { width:100%; border-collapse:collapse; font-size:.85rem; }
    th,td { border:1px solid #e5d3a8; padding:6px 8px; }
    th { background:#f0e4c8; }
    .part-note { margin-top:20px; font-size:.88rem; color:#6b5e55; text-align:center; }
    .disclaimer { margin-top:12px; font-size:.8rem; color:#7a6e66; text-align:center; }
  </style>
</head>
<body>
  <div class="wrap">
    <h1>人生全局发展规划</h1>
    <p class="sub">基础篇 · 传统文化与自我认知参考 · 共十九大板块</p>

    <div class="meta"><!-- 姓名 · 阳历 · 阴历 · 日主 · 真太阳时说明 --></div>

    <h2>生辰四柱结构</h2>
    <div class="pillars"><!-- 年/月/日/时 --></div>
    <div class="gong"><!-- 胎元 · 命宫 · 身宫（作结构标注） --></div>

    <section id="overview-brief"><h2>一、结构总览</h2></section>
    <section id="personality-brief"><h2>二、性格特质</h2></section>
    <section id="career-brief"><h2>三、事业方向参考</h2></section>
    <section id="wealth-brief"><h2>四、财务习惯参考</h2></section>
    <section id="love-brief"><h2>五、关系风格</h2></section>
    <section id="health-brief"><h2>六、身心节律提示</h2></section>
    <section id="yearly-brief"><h2>七、本年节奏简报</h2></section>

    <!-- DEEP_SECTIONS_ANCHOR -->

    <p class="part-note">（基础篇：四柱结构 + 7 板块。完整「人生全局发展规划」共十九大板块；回复「继续分析」后续写深化部分。）</p>
    <p class="disclaimer">本页为「人生全局发展规划」，属于传统文化与自我认知材料，不作吉凶定论，不宣称改变命运，不构成医疗、投资或人生决策建议。</p>
  </div>
</body>
</html>
```

### 第 1 轮对话提示（HTML 之后，纯文本）

```
以上为基础篇（四柱结构 + 7 大板块）。完整「人生全局发展规划」共十九大板块，已拆分以免过长。
若需要续写深化十二项（十年阶段节奏、逐月节奏、自我调节建议等），请直接回复：继续分析
说明：内容为文化与规划参考，不是算命断语。
```

## 第 2 轮：同一 HTML 续写

1. 保留第 1 轮 style、页眉、四柱、基础 7（结论勿推翻）。
2. `.sub` 改为：`完整人生全局发展规划 · 十九大板块`。
3. 在 `DEEP_SECTIONS_ANCHOR` 插入深化 12 个 section。
4. 文末 disclaimer 保留上述合规表述。
5. **整页重新输出**完整 HTML。
6. 深化篇标题避免「开运」「化解灾祸」；按 `report-fields.md` 的自我调节措辞。

## 四柱列最小字段

| 展示项 | 说明 |
|--------|------|
| 柱名 | 年/月/日/时 |
| 纳音 | 如「长流水」 |
| 天干十神 | 相对日主；日柱可标「日主」 |
| 干支 | 如「甲子」 |
| 藏干 | 地支藏干 + 十神 |
| 地势 | 长生十二宫等 |
| 空亡/神煞 | 可知则写；仅作名词标注，不作灾祸预言 |

排盘：农历月令、五虎遁月、五鼠遁时等传统规则；不确定处标注「推演近似」。
