<h1 align="center">Hi, I'm Azalia 👋</h1>
<h3 align="center">Product Analyst in progress · SQL & Python · Big Data · ML</h3>

<p align="center">
  <a href="https://t.me/AzaliaAlisheva"><img src="https://img.shields.io/badge/Telegram-@AzaliaAlisheva-26A5E4?style=flat&logo=telegram&logoColor=white"></a>
  <a href="mailto:azalia.alischeva@gmail.com"><img src="https://img.shields.io/badge/Email-write_me-EA4335?style=flat&logo=gmail&logoColor=white"></a>
  <img src="https://img.shields.io/badge/Open_to-Relocation_%26_Remote-6C63FF?style=flat">
</p>

---

## 🔎 ```SELECT * FROM data_scientists WHERE name = 'Azalia Alisheva';```

| Field                   | Value                                                                             |
| ----------------------- | --------------------------------------------------------------------------------- |
| 👩‍💻 **Name**          | Azalia Alisheva                                                                   |
| 📍 **Location**         | Kazan, Russia · open to relocation / remote                                       |
| 🎯 **Target role**      | Product / Data Analyst                                                            |
| 🧰 **Stack**            | `SQL` · `Python` (pandas, numpy, PySpark) · `PostgreSQL` · `Docker` · `Git`       |
| 📊 **BI**               | Apache Superset (hands-on in pet-projects)                                        |
| 🧪 **Product toolkit**  | A/B testing (theory) · metrics, cohorts, unit-econ - *currently leveling up*      |
| 🏆 **Highlights**       | Hackathon 3rd place '24 · ICPC '24, '25 & '26' · Mentored 11-grader to 75+ on ЕГЭ |
| 🥏 **Off the keyboard** | Ultimate frisbee · clean eating · books                                           |

> 📌 **TL;DR** I turn messy data into decisions. 4 pet-projects shipped end-to-end.

---

## 🧠 Skill map
```aura width=760 height=700
(() => {
  // ───────────── EDIT ME ─────────────
  const WIDTH = 760, HEIGHT = 700;
  const maxValue = 10;
  const ringEvery = 2;                 // a grid ring every N points
  const accent = "#6c63ff";
 
  // Add, remove or reorder skills freely — the axes are spaced evenly.
  // `name` can be a list to split a label over several lines.
  const skills = [
    { name: "SQL",                          value: 8 },
    { name: "Python",                       value: 8 },
    { name: ["Big Data", "(Hadoop/Spark)"], value: 5 },
    { name: ["Docker", "& Git"],            value: 7 },
    { name: "Data Viz",                     value: 6 },
    { name: "ML basics",                    value: 7 },
  ];
 
  // layout (pixels)
  const cx = 380, cy = 350;            // centre of the chart
  const radius = 281;                  // radius of the outer ring (= maxValue)
 
  // ───────────── helpers (no need to edit) ─────────────
  const rules = [];                       // CSS rules collected while building
  let textCount = 0;
  const COLORS = { ink: "var(--ink)", muted: "var(--muted)" };   // adapt to light/dark theme
 
  // animate("#some-id", "keyframesName", { delay: 1, duration: 0.5, origin: [x, y] })
  //   origin = the point (in picture pixels) that scale/rotate animations pivot around
  const animate = (selector, name, { duration = 0.6, delay = 0, easing = "ease-out", repeat = 1, origin, extra = "" } = {}) =>
    rules.push(`${selector}{animation:${name} ${duration}s ${easing} ${delay}s ${repeat} both;` +
      (origin ? `transform-box:view-box;transform-origin:${origin[0]}px ${origin[1]}px;` : "") + extra + "}");
 
  // text({ content: "Hello", x: 100, y: 50, size: 16 })
  //   x, y     = anchor point; align: start | center | end; valign: top | middle | bottom
  //   color    = "ink" | "muted" | any css colour;  animation = name of a @keyframes below
  // (Satori can't animate text directly, so each text gets a unique near-black colour
  //  which the generated CSS uses to find it and apply the real colour + animation.)
  const text = ({ content, x, y, size = 16, weight = 400, color = "ink", align = "center", valign = "middle", animation, delay = 0, duration = 0.6 }) => {
    const tag = "#" + (0x010100 + ++textCount).toString(16).padStart(6, "0");
    const target = `path[fill="${tag}"]`;
    rules.push(`${target}{fill:${COLORS[color] || color}}`);
    if (animation) animate(target, animation, { delay, duration, origin: [x, y] });
    const lines = [].concat(content);                 // a list = several lines
    const W = 600, H = size * 1.4 * lines.length + 20;
    const h = { start: "flex-start", center: "center", end: "flex-end" };
    const v = { top: "flex-start", middle: "center", bottom: "flex-end" };
    return (
      <div style={{
        position: "absolute", display: "flex", flexDirection: "column",
        left: align === "center" ? x - W / 2 : align === "end" ? x - W : x,
        top: valign === "middle" ? y - H / 2 : valign === "bottom" ? y - H : y,
        width: W, height: H, justifyContent: v[valign], alignItems: h[align],
        fontSize: size, fontWeight: weight, lineHeight: 1.4, color: tag,
      }}>
        {lines.map((line) => <div style={{ display: "flex" }}>{line}</div>)}
      </div>
    );
  };
 
  const BASE_CSS = `
    :root{--ink:#161616;--grid:#e3e3e3;--muted:#8a8a8a}
    @media (prefers-color-scheme:dark){:root{--ink:#f1f1f1;--grid:#3a3a3a;--muted:#a0a0a0}}
    @media (prefers-reduced-motion:reduce){*{animation:none!important}}
  `;
 
  // ───────────── build ─────────────
  const n = skills.length;
  const angleOf = (i) => (i * 360) / n;                        // degrees, counter-clockwise from "3 o'clock"
  const pointAt = (value, angle) => {                          // value -> x, y on the chart
    const r = (value / maxValue) * radius, a = (angle * Math.PI) / 180;
    return { x: cx + r * Math.cos(a), y: cy - r * Math.sin(a) };
  };
  const points = skills.map((s, i) => pointAt(s.value, angleOf(i)));
  const rings = Array.from({ length: maxValue / ringEvery }, (_, k) => (k + 1) * ringEvery);
 
  const shapes = [], labels = [];
 
  // static grid
  rings.forEach((v) => {
    shapes.push(<circle cx={cx} cy={cy} r={(v / maxValue) * radius} fill="none" stroke="var(--grid)" strokeWidth={1.2} />);
    const p = pointAt(v, 22);
    labels.push(text({ content: String(v), x: p.x + 4, y: p.y, size: 11, color: "muted", align: "start" }));
  });
  skills.forEach((_, i) => {
    const p = pointAt(maxValue, angleOf(i));
    shapes.push(<line x1={cx} y1={cy} x2={p.x} y2={p.y} stroke="var(--grid)" strokeWidth={1.2} />);
  });
 
  // skill names, placed just outside the outer ring
  skills.forEach((s, i) => {
    const a = (angleOf(i) * Math.PI) / 180, cos = Math.cos(a), sin = Math.sin(a);
    const p = pointAt(maxValue, angleOf(i));
    labels.push(text({
      content: s.name,
      x: p.x + cos * 16, y: p.y - sin * 16,
      size: 17,
      align: cos > 0.3 ? "start" : cos < -0.3 ? "end" : "center",
      valign: sin > 0.3 ? "bottom" : sin < -0.3 ? "top" : "middle",
      animation: "fadeIn", delay: 1.4 + i * 0.12,
    }));
  });
 
  // animations
  animate("#shape", "spin", { duration: 1.6, delay: 0.3, easing: "cubic-bezier(.2,.9,.25,1.1)", origin: [cx, cy] });
  animate("#fill", "breathe", { duration: 4, delay: 2, easing: "ease-in-out", repeat: "infinite", extra: "animation-direction:alternate;" });
  points.forEach((p, i) => animate(`#pulse-${i}`, "pulse", { duration: 2.6, delay: 2 + i * 0.35, repeat: "infinite", origin: [p.x, p.y] }));
 
  const polygon = points.map((p) => `${p.x},${p.y}`).join(" ");
 
  return (
    <div style={{ display: "flex", position: "relative", width: WIDTH, height: HEIGHT }}>
      <style>{`${BASE_CSS}
        @keyframes spin{from{opacity:0;transform:scale(.05) rotate(-50deg)}to{opacity:1;transform:none}}
        @keyframes fadeIn{from{opacity:0}to{opacity:1}}
        @keyframes pulse{0%{opacity:0;transform:scale(1)}8%{opacity:.7}100%{opacity:0;transform:scale(3)}}
        @keyframes breathe{from{opacity:.14}to{opacity:.3}}
        ${rules.join("")}`}</style>
 
      <svg width={WIDTH} height={HEIGHT} viewBox={`0 0 ${WIDTH} ${HEIGHT}`} style={{ position: "absolute", left: 0, top: 0 }}>
        {shapes}
        <g id="shape">
          <polygon id="fill" points={polygon} fill={accent} opacity={0.2} />
          <polygon points={polygon} fill="none" stroke={accent} strokeWidth={3} strokeLinejoin="round" />
          {points.map((p) => <circle cx={p.x} cy={p.y} r={7} fill={accent} stroke="#fff" strokeWidth={2.5} />)}
        </g>
        {points.map((p, i) => <circle id={`pulse-${i}`} cx={p.x} cy={p.y} r={7} fill="none" stroke={accent} strokeWidth={2} />)}
      </svg>
 
      {labels}
    </div>
  );
})()
```
---

## 📈 Numbers I'm proud of

<p align="center">
  <img src="https://img.shields.io/badge/Records_processed-3.7M+-6C63FF?style=for-the-badge">
  <img src="https://img.shields.io/badge/Model_AUC-0.95-FF6584?style=for-the-badge">
  <img src="https://img.shields.io/badge/Storage_reduction-99.7%25-6C63FF?style=for-the-badge">
  <img src="https://img.shields.io/badge/Vacancies_scraped-1000+-FF6584?style=for-the-badge">
</p>

---

## 🗺️ My Journey
```aura width=1024 height=600
(() => {
  // ───────────── EDIT ME ─────────────
  const WIDTH = 1024, HEIGHT = 600;
  const drawSeconds = 5.5;        // how long the dashed line takes to draw itself
 
  // The dashed line. M = start, H/V = horizontal/vertical line, Q = rounded corner.
  const route = "M205 100H960Q984 100 984 120V270Q984 290 964 290H160Q76 290 76 310V460Q76 480 96 480H962";
 
  // One entry per milestone.
  //   x, y      = centre of the date pill        color = pill + label colour
  //   progress  = 0..1, how far along the line it appears (0 = start, 1 = end)
  //   notes     = text lines under the pill
  //   trophy / pulse = optional extras
  const milestones = [
    { date: "Sep 2023", x: 230, y: 100, color: "#dcc8fa", progress: 0.0,   notes: ["Became IU student", "Started the Data journey"] },
    { date: "Apr 2024", x: 520, y: 100, color: "#ecc4f7", progress: 0.11, notes: ["Hackathon 3rd place"], trophy: true },
    { date: "Oct 2024", x: 790, y: 100, color: "#ffb8dc", progress: 0.22, notes: ["ICPC Regionals"] },
    { date: "May 2025", x: 940, y: 290, color: "#ffd0c0", progress: 0.33, notes: ["Vacancies Dashboard"] },
    { date: "Oct 2025", x: 660, y: 290, color: "#ffda68", progress: 0.41, notes: ["ICPC Regionals"] },
    { date: "Nov 2025", x: 380, y: 290, color: "#ade466", progress: 0.47,  notes: ["Sellebra startup"] },
    { date: "Apr 2026", x: 100, y: 290, color: "#89e2e8", progress: 0.55,  notes: ["BM25 Search Engine"] },
    { date: "May 2026", x: 230, y: 480, color: "#8aa4f0", progress: 0.63, notes: ["Job Rec System", "AUC 0.95"]},
    { date: "Oct 2026", x: 520, y: 480, color: "#dcc8fa", progress: 0.73, notes: ["HH Analytics School start"]},
    { date: "Nov 2026", x: 790, y: 480, color: "#ecc0f8", progress: 0.83, notes: ["ICPC Regionals"], pulse: true },
  ];
 
  // ───────────── helpers (no need to edit) ─────────────
  const rules = [];                       // CSS rules collected while building
  let textCount = 0;
  const COLORS = { ink: "var(--ink)", muted: "var(--muted)" };   // adapt to light/dark theme
 
  // animate("#some-id", "keyframesName", { delay: 1, duration: 0.5, origin: [x, y] })
  //   origin = the point (in picture pixels) that scale/rotate animations pivot around
  const animate = (selector, name, { duration = 0.6, delay = 0, easing = "ease-out", repeat = 1, origin, extra = "" } = {}) =>
    rules.push(`${selector}{animation:${name} ${duration}s ${easing} ${delay}s ${repeat} both;` +
      (origin ? `transform-box:view-box;transform-origin:${origin[0]}px ${origin[1]}px;` : "") + extra + "}");
 
  // text({ content: "Hello", x: 100, y: 50, size: 16 })
  //   x, y     = anchor point; align: start | center | end; valign: top | middle | bottom
  //   color    = "ink" | "muted" | any css colour;  animation = name of a @keyframes below
  // (Satori can't animate text directly, so each text gets a unique near-black colour
  //  which the generated CSS uses to find it and apply the real colour + animation.)
  const text = ({ content, x, y, size = 16, weight = 400, color = "ink", align = "center", valign = "middle", animation, delay = 0, duration = 0.6 }) => {
    const tag = "#" + (0x010100 + ++textCount).toString(16).padStart(6, "0");
    const target = `path[fill="${tag}"]`;
    rules.push(`${target}{fill:${COLORS[color] || color}}`);
    if (animation) animate(target, animation, { delay, duration, origin: [x, y] });
    const lines = [].concat(content);                 // a list = several lines
    const W = 600, H = size * 1.4 * lines.length + 20;
    const h = { start: "flex-start", center: "center", end: "flex-end" };
    const v = { top: "flex-start", middle: "center", bottom: "flex-end" };
    return (
      <div style={{
        position: "absolute", display: "flex", flexDirection: "column",
        left: align === "center" ? x - W / 2 : align === "end" ? x - W : x,
        top: valign === "middle" ? y - H / 2 : valign === "bottom" ? y - H : y,
        width: W, height: H, justifyContent: v[valign], alignItems: h[align],
        fontSize: size, fontWeight: weight, lineHeight: 1.4, color: tag,
      }}>
        {lines.map((line) => <div style={{ display: "flex" }}>{line}</div>)}
      </div>
    );
  };
 
  const BASE_CSS = `
    :root{--ink:#161616;--grid:#e3e3e3;--muted:#8a8a8a}
    @media (prefers-color-scheme:dark){:root{--ink:#f1f1f1;--grid:#3a3a3a;--muted:#a0a0a0}}
    @media (prefers-reduced-motion:reduce){*{animation:none!important}}
  `;
 
  // ───────────── build ─────────────
  const startDelay = 0.3;
  const chipWidth = (s) => s.length * 7.7 + 22;     // rough width of a note chip
  const shapes = [];   // raw SVG elements
  const labels = [];   // text
 
  animate("#reveal-line", "drawLine", { duration: drawSeconds, delay: startDelay, easing: "cubic-bezier(.45,.05,.4,1)" });
  animate("#arrow", "fadeUp", { duration: 0.4, delay: startDelay + drawSeconds * 0.97 });
  animate("#arrow-nudge", "nudge", { duration: 1.2, delay: startDelay + drawSeconds + 0.5, easing: "ease-in-out", repeat: "infinite", extra: "animation-direction:alternate;" });
 
  milestones.forEach((m, i) => {
    const delay = startDelay + drawSeconds * m.progress;
 
    // date pill
    if (m.pulse) {
      shapes.push(<rect id={`ring-${i}`} x={m.x - 49} y={m.y - 19} width={98} height={38} rx={19} fill="none" stroke={m.color} strokeWidth={3} />);
      animate(`#ring-${i}`, "ring", { duration: 2.4, delay: delay + 0.8, repeat: "infinite", origin: [m.x, m.y] });
    }
    shapes.push(<rect id={`pill-${i}`} x={m.x - 49} y={m.y - 19} width={98} height={38} rx={19} fill={m.color} stroke="var(--ink)" strokeWidth={2} />);
    animate(`#pill-${i}`, "pop", { duration: 0.55, delay, easing: "cubic-bezier(.2,1.5,.4,1)", origin: [m.x, m.y] });
    labels.push(text({ content: m.date, x: m.x, y: m.y, size: 15, weight: 700, color: "#161616", animation: "pop", delay, duration: 0.55 }));
 
    // note chips under the pill
    m.notes.forEach((note, j) => {
      const w = chipWidth(note), cy = m.y + 46 + j * 17, d = delay + 0.25 + j * 0.7;
      shapes.push(<rect id={`chip-${i}-${j}`} x={m.x - w / 2} y={cy - 11} width={w} height={22} rx={6} fill={m.color} opacity={0.85} />);
      animate(`#chip-${i}-${j}`, "fadeUp", { delay: d });
      labels.push(text({ content: note, x: m.x, y: cy, size: 14, weight: 700, color: "#161616", animation: "fadeUp", delay: d }));
 
      if (m.trophy && j === 0) {          // little gold trophy next to the first note
        const tx = m.x + w / 2 + 16, ty = cy + 5;     // trophy position
        shapes.push(
          <g id={`trophy-in-${i}`}><g id={`trophy-${i}`}>
            <path d={`M${tx - 6} ${ty - 15}H${tx + 6}V${ty - 9}Q${tx + 6} ${ty - 2} ${tx} ${ty - 1}Q${tx - 6} ${ty - 2} ${tx - 6} ${ty - 9}Z`} fill="#f5b800" />
            <path d={`M${tx - 6} ${ty - 13}H${tx - 10}Q${tx - 10} ${ty - 6} ${tx - 5} ${ty - 6}M${tx + 6} ${ty - 13}H${tx + 10}Q${tx + 10} ${ty - 6} ${tx + 5} ${ty - 6}`} fill="none" stroke="#f5b800" strokeWidth={1.8} />
            <rect x={tx - 1.5} y={ty - 1} width={3} height={4} fill="#e0a000" />
            <rect x={tx - 5} y={ty + 3} width={10} height={3} rx={1} fill="#e0a000" />
          </g></g>
        );
        animate(`#trophy-in-${i}`, "fadeUp", { delay: d });
        animate(`#trophy-${i}`, "wiggle", { duration: 2.6, delay: d + 1, easing: "ease-in-out", repeat: "infinite", origin: [tx, ty - 5] });
      }
    });
  });
 
  return (
    <div style={{ display: "flex", position: "relative", width: WIDTH, height: HEIGHT }}>
      <style>{`${BASE_CSS}
        #reveal-line{stroke-dasharray:1}
        @keyframes drawLine{from{stroke-dashoffset:1}to{stroke-dashoffset:0}}
        @keyframes pop{from{opacity:0;transform:scale(.5)}to{opacity:1;transform:scale(1)}}
        @keyframes fadeUp{from{opacity:0;transform:translateY(8px)}to{opacity:1;transform:none}}
        @keyframes ring{0%{opacity:0;transform:scale(1)}8%{opacity:.7}100%{opacity:0;transform:scale(1.45,1.9)}}
        @keyframes wiggle{0%,60%,100%{transform:rotate(0)}70%{transform:rotate(-16deg)}80%{transform:rotate(14deg)}90%{transform:rotate(-8deg)}}
        @keyframes nudge{from{transform:translateX(-3px)}to{transform:translateX(4px)}}
        ${rules.join("")}`}</style>
 
      <svg width={WIDTH} height={HEIGHT} viewBox={`0 0 ${WIDTH} ${HEIGHT}`} style={{ position: "absolute", left: 0, top: 0 }}>
        <mask id="reveal" maskUnits="userSpaceOnUse" x={0} y={0} width={WIDTH} height={HEIGHT}>
          <path id="reveal-line" d={route} pathLength={1} fill="none" stroke="#fff" strokeWidth={8} strokeLinecap="round" />
        </mask>
        <path d={route} fill="none" stroke="var(--ink)" strokeWidth={3} strokeDasharray="9 9" mask="url(#reveal)" />
        <g id="arrow"><g id="arrow-nudge">
          <path d="M950 470L970 480L950 490" fill="none" stroke="var(--ink)" strokeWidth={3} strokeLinecap="round" strokeLinejoin="round" />
        </g></g>
        {shapes}
      </svg>
 
      {labels}
    </div>
  );
})()
```

---

## 📚 Currently leveling up

- 📐 **Product metrics**: retention, LTV, ARPU, DAU/MAU, North Star
- 🧪 **A/B testing**: from theory to real experiments (sample size, MDE, p-value traps)
- 🧩 **Cohort analysis** & **unit economics**
- ⚡ **SQL optimization**: window functions, indexes, EXPLAIN
- 📖 Open to writing a **research paper** one day

> *I'm honest about what I don't know yet and I'm shipping my way there.*

---

## 💯 Life skills
```aura width=1200 height=550
(() => {
  // ───────────── EDIT ME ─────────────
  const WIDTH = 1200, HEIGHT = 550;
  const axisTitle = "Score (out of 10)";
  const maxScore = 10;
  const tickEvery = 2;            // grid line every N points
 
  const skills = [
    { label: "Googling instead of asking a human",         score: 10, color: "#ff6584" },
    { label: "Answering 'how are you?' honestly",          score: 2,  color: "#d9639f" },
    { label: "Arriving early instead of right on time",    score: 6,  color: "#b366c2" },
    { label: "Sleeping on a bus / in a car",               score: 8,  color: "#9066e0" },
    { label: "Remembering a name 5 seconds after meeting", score: 3,  color: "#6c63ff" },
  ];
 
  // layout (pixels)
  const chartLeft = 413;          // x where the bars start
  const chartWidth = 690;         // width of a full 10/10 bar
  const firstRowY = 69;           // y centre of the first bar
  const rowSpacing = 83;          // distance between bars
  const barHeight = 50;
  const gridTop = 48, gridBottom = 470;
  // animation
  const rowStagger = 0.35;        // seconds between bars starting
  const growPerPoint = 0.1;       // extra grow time per score point
 
  // ───────────── helpers (no need to edit) ─────────────
  const rules = [];                       // CSS rules collected while building
  let textCount = 0;
  const COLORS = { ink: "var(--ink)", muted: "var(--muted)" };   // adapt to light/dark theme
 
  // animate("#some-id", "keyframesName", { delay: 1, duration: 0.5, origin: [x, y] })
  //   origin = the point (in picture pixels) that scale/rotate animations pivot around
  const animate = (selector, name, { duration = 0.6, delay = 0, easing = "ease-out", repeat = 1, origin, extra = "" } = {}) =>
    rules.push(`${selector}{animation:${name} ${duration}s ${easing} ${delay}s ${repeat} both;` +
      (origin ? `transform-box:view-box;transform-origin:${origin[0]}px ${origin[1]}px;` : "") + extra + "}");
 
  // text({ content: "Hello", x: 100, y: 50, size: 16 })
  //   x, y     = anchor point; align: start | center | end; valign: top | middle | bottom
  //   color    = "ink" | "muted" | any css colour;  animation = name of a @keyframes below
  // (Satori can't animate text directly, so each text gets a unique near-black colour
  //  which the generated CSS uses to find it and apply the real colour + animation.)
  const text = ({ content, x, y, size = 16, weight = 400, color = "ink", align = "center", valign = "middle", animation, delay = 0, duration = 0.6 }) => {
    const tag = "#" + (0x010100 + ++textCount).toString(16).padStart(6, "0");
    const target = `path[fill="${tag}"]`;
    rules.push(`${target}{fill:${COLORS[color] || color}}`);
    if (animation) animate(target, animation, { delay, duration, origin: [x, y] });
    const lines = [].concat(content);                 // a list = several lines
    const W = 600, H = size * 1.4 * lines.length + 20;
    const h = { start: "flex-start", center: "center", end: "flex-end" };
    const v = { top: "flex-start", middle: "center", bottom: "flex-end" };
    return (
      <div style={{
        position: "absolute", display: "flex", flexDirection: "column",
        left: align === "center" ? x - W / 2 : align === "end" ? x - W : x,
        top: valign === "middle" ? y - H / 2 : valign === "bottom" ? y - H : y,
        width: W, height: H, justifyContent: v[valign], alignItems: h[align],
        fontSize: size, fontWeight: weight, lineHeight: 1.4, color: tag,
      }}>
        {lines.map((line) => <div style={{ display: "flex" }}>{line}</div>)}
      </div>
    );
  };
 
  const BASE_CSS = `
    :root{--ink:#161616;--grid:#e3e3e3;--muted:#8a8a8a}
    @media (prefers-color-scheme:dark){:root{--ink:#f1f1f1;--grid:#3a3a3a;--muted:#a0a0a0}}
    @media (prefers-reduced-motion:reduce){*{animation:none!important}}
  `;
 
  // ───────────── build ─────────────
  const unit = chartWidth / maxScore;
  const ticks = Array.from({ length: maxScore / tickEvery + 1 }, (_, k) => k * tickEvery);
  const shapes = [];
  const labels = [];
 
  ticks.forEach((t) => {
    const x = chartLeft + t * unit;
    shapes.push(<line x1={x} y1={gridTop} x2={x} y2={gridBottom} stroke="var(--grid)" strokeWidth={1.2} />);
    labels.push(text({ content: String(t), x, y: 480, size: 13, color: "muted" }));
  });
  labels.push(text({ content: axisTitle, x: chartLeft + chartWidth / 2, y: 510, size: 14, color: "muted" }));
 
  skills.forEach((s, i) => {
    const y = firstRowY + i * rowSpacing;
    const barWidth = s.score * unit;
    const start = 0.2 + i * rowStagger;
    const growTime = 0.35 + s.score * growPerPoint;
    const end = start + growTime;
 
    shapes.push(<rect id={`bar-${i}`} x={chartLeft} y={y - barHeight / 2} width={barWidth} height={barHeight} fill={s.color} />);
    animate(`#bar-${i}`, "grow", { duration: growTime, delay: start, easing: "cubic-bezier(.2,.9,.25,1.12)", origin: [chartLeft, y] });
 
    // light sheen that sweeps across the bar now and then
    shapes.push(<clipPath id={`clip-${i}`}><rect x={chartLeft} y={y - barHeight / 2} width={barWidth} height={barHeight} /></clipPath>);
    shapes.push(<g clipPath={`url(#clip-${i})`}><rect id={`sheen-${i}`} x={chartLeft} y={y - barHeight / 2} width={60} height={barHeight} fill="url(#sheen)" opacity={0} /></g>);
    animate(`#sheen-${i}`, "sheen", { duration: 4, delay: end + 1 + i * 0.4, easing: "ease-in-out", repeat: "infinite" });
 
    labels.push(text({ content: s.label, x: chartLeft - 8, y, size: 16.5, align: "end", animation: "fadeIn", delay: start }));
    labels.push(text({ content: `${s.score}/${maxScore}`, x: chartLeft + barWidth + 12, y, size: 19, weight: 700, align: "start", animation: "fadeRight", delay: end - 0.1, duration: 0.5 }));
  });
 
  return (
    <div style={{ display: "flex", position: "relative", width: WIDTH, height: HEIGHT }}>
      <style>{`${BASE_CSS}
        @keyframes grow{from{transform:scaleX(0)}to{transform:scaleX(1)}}
        @keyframes fadeIn{from{opacity:0}to{opacity:1}}
        @keyframes fadeRight{from{opacity:0;transform:translateX(-10px)}to{opacity:1;transform:none}}
        @keyframes sheen{0%,55%{transform:translateX(-120px);opacity:0}65%{opacity:.55}100%{transform:translateX(900px);opacity:0}}
        ${rules.join("")}`}</style>
 
      <svg width={WIDTH} height={HEIGHT} viewBox={`0 0 ${WIDTH} ${HEIGHT}`} style={{ position: "absolute", left: 0, top: 0 }}>
        <defs>
          <linearGradient id="sheen" x1="0" y1="0" x2="1" y2="0">
            <stop offset="0" stopColor="#fff" stopOpacity={0} />
            <stop offset="0.5" stopColor="#fff" stopOpacity={0.8} />
            <stop offset="1" stopColor="#fff" stopOpacity={0} />
          </linearGradient>
        </defs>
        {shapes}
      </svg>
      {labels}
    </div>
  );
})()
```

---

## 📬 Let's talk

- 💬 Telegram: [@AzaliaAlisheva](https://t.me/your_handle)
- ✉️ Email: `azalia.alischeva@gmail.com`
- 📄 CV: [download PDF](./CV_Data_Dcientist_Azalia_Alisheva.pdf)

<p align="center"><i>Open to Product Analyst roles — remote or with relocation. Let's build something measurable. 📊</i></p>
