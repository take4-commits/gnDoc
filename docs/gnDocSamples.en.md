# gnDoc samples (English)

Every figure on this page is drawn from **plain Markdown text**. Nothing here is a pasted image.
Press 📝 in the bar at the bottom (or `Ctrl+Shift+V`) to open the editor and see the text that draws each one.
You can insert the same blocks from the right-click menu (📄 / 📐 …) and change them to fit your document.

> [!TIP]
> gnDoc's own syntax words can be written in English (`dir=tb`, `{blue}`, `dashed`, `milestone`, `{theme=blue}` and so on).
> To have an AI write a document like this, give it the Markdown made with ❓ → "🤖 Summary spec" first.

## 1. KPI cards

```kpi
Defect rate | 0.12% | ↓ vs last month
Uptime | 94.5% | → flat
On-time delivery | 98% | ↑ target met
Days of stock | 12 days
```

## 2. Flow diagram

Boxes are joined with `->`. The line at the bottom draws a dashed line back from the 3rd box to the 1st.

```flow{dir=tb}
[Received]{blue}
->
[Review]
->
[Approved]{green}

3 -> 1 {"Send back" dashed}
```

## 3. Chart from CSV

Write `|bar` or `|line` after a column name. A second axis is added automatically.

```csv-chart
type: bar
title: Visitors and conversion rate
---
Month, Visitors|bar, Conversion (%)|line
Apr, 320, 18
May, 410, 22
Jun, 380, 25
```

## 4. Timeline

```timeline
2024-01 | Requirements start
2024-03 | Prototype done | milestone
2025-01 | Revision v2 | important
2025-06 | Audit finding | caution
2025-09 | Shipped | done
```

## 5. SWOT (2 × 2)

```matrix{swot}
S
Deep field know-how
W
Staff shortage
O
Growing demand for audits
T
Competitors are ahead
```

## 6. Memory map

```memmap
0x0000_0000 + 256 KB | ROM         | blue   | Program
0x2000_0000 + 32 KB  | RAM         | green
  + 4 KB             | .data
  + 8 KB             | .bss
  + 16 KB            | Heap ↑
  + 4 KB             | Stack ↓
0x4000_0000 + 64 KB  | Peripherals | orange | Register range
0xE000_0000 + 1 MB   | Reserved    | gray
```

## 7. Timing chart (WaveDrom)

```wavedrom
{ "signal": [
  { "name": "CLK",  "wave": "p......." },
  { "name": "OSSD", "wave": "1.01.01." },
  { "name": "DATA", "wave": "x.345x..", "data": ["CMD", "ADDR", "DATA"] }
]}
```

## 8. Mermaid

```mermaid
graph TD
    A[Received] --> B{Check}
    B -->|OK| C[Process]
    B -->|NG| D[Send back]
```

## 9. Math

The energy of a mass $m$ is $E = mc^2$.

$$
\int_0^\infty e^{-x^2}\,dx = \frac{\sqrt{\pi}}{2}
$$

## 10. Table colors, frames, and notes

{theme=blue border=grid}
| Check item | Result |
| ---------- | ------ |
| Emergency stop | OK |
| Lock | OK |

```decoBd{"Safety notes" red}
- Check the **emergency stop** every day
- Do not forget to check the locks
```

> [!WARNING]
> Turn off the power before working

Text can be {red:red}, {blue:blue}, or {green:green}, and ==highlighted==.

---

[Back to the English guide](../README.en.md)
