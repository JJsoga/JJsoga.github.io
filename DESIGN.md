# Personal website design

Updated 2026-12-07. This light theme replaces the earlier dark project panels and decorative editorial labels. The goal is a readable student homepage; research facts and interactive behavior are independent of its presentation.

## Color roles

| Role | CSS variable | Color |
|---|---|---|
| Page paper | `--paper` | `#f5f5f1` |
| Project cards / selected surfaces | `--card` | `#e9dfd0` |
| Diagrams / controls | `--surface` | `#f8f3ea` |
| Main text | `--ink` | `#302b25` |
| Supporting text | `--muted` | `#62584c` |
| Links / focus / control boundary | `--accent` | `#795b3f` |
| Decorative separators | `--rule` | `#cbbba8` |
| Meaningful diagram lines / control boundaries | `--line` | `#8b7358` |

Semantic branches use rust `#895039` and solid borders. Acoustic branches use ochre `#766038` and dashed borders. Both retain their written names and frequencies. Hover fills remain light (`#eedacc`, `#e8dfc4`, `#eee3d1`). Recording uses a pale warm surface with dark red text; no dark button fills. The existing HC favicon and image samples are retained artwork, not recolored page surfaces.

## Type and spacing

- System sans serif for navigation, project titles, body, institutions, diagram nodes and controls. The stack explicitly supports Segoe UI, PingFang SC and Microsoft YaHei; it does not pretend that Inter is downloaded.
- English name: existing serif stack, maximum 76 px; phone 48 px. Chinese name: existing local LXGW WenKai. WenKai is not the Chinese body face.
- Section titles 24–28 px; project titles 22 px on phones, 26 px on larger screens; project subtitles 15–16 px. Body 16–17 px, institutions 15–16 px, topic terms 15 px, diagram notes 14 px, graph nodes 15 px. These are rem-based roles and may reflow when enlarged.
- One 1180 px maximum content width, common outer edges and 16 px phone gutters. Projects switch from two columns to one below 1000 px. Cards use 28 px padding, or 16 px on phones. Section spacing is 64 px / 40 px; no full-viewport hero minimum height.
- Titles fit because their display copy is short. Do not force `nowrap`, ellipsis, clipping, condensed transforms or shrinking algorithms. Browser/text enlargement may wrap titles.
- Project facts use ordinary sentences and inline field names. Do not reintroduce decorative numbers, uppercase letterspacing, institution micro-labels, or “Primary project / Current work / Academic standing”.

## Diagrams and Play

Research diagrams use HTML text nodes at real CSS font sizes; only connector geometry scales. Keep every source node, directed relationship, rate, note and accessible description. Hover is optional feedback; the entire graph remains readable without it. Reduced motion disables animation.

Play inherits the same paper, surfaces and control colors. Keep input and audio engines separate from appearance. Music pitch still determines shape and a distinct warm color; note names, instrument stroke/shadow distinctions, lanes and duration extensions remain. The musical timeline intentionally scrolls horizontally for time, independently of the page. Do not hide controls to pass responsive checks.

## Content boundaries

`title` and `descriptor` retain full research names/explanations in data; `displayTitle` and `displaySubtitle` are presentation fields. Full names and the underlying research explanation are visible in normal prose. The third project's ongoing status is stated in its description. All research fields, institutions, course lists, awards, GPA, rank and years remain authoritative profile data.

English contact: “Feel free to chat with me about life, research, and other things.”

Chinese contact: “欢迎随时和我聊聊生活、研究，或其他有意思的事。”

Publication of this reviewed iteration was explicitly authorized on 2026-12-07. Deploy through the existing `main` branch GitHub Pages workflow. Future publication requires an explicit user request. For local preview, use `npm run dev -- --background --host 127.0.0.1 --port 4321`, then `npm run dev -- status`, `npm run dev -- logs`, or `npm run dev -- stop`.
