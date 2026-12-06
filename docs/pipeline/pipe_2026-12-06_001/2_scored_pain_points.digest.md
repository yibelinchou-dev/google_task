# Stage 2 — Score Pain 摘要

**Pipeline**: `pipe_2026-12-06_001`  
**Scored at**: 2026-12-06T01:40:35Z  
**Input**: `runs/pipe_2026-12-06_001/1_pain_points.json`  
**Count**: 14 条

## 评分分布

- 🟢 **值得认真考虑** (total ≥ 200): **2 条**
- 🟡 **观察名单** (100 ≤ total < 200): 8 条
- ⚪ **基本可丢弃** (total < 100): 4 条

## Pain clusters (V2 pre-screen)

| cluster | size | persistence hint | single-source echo |
|---------|-----:|------------------|--------------------|
| `misc@google_tasks_get_things_done` | 10 | structural | True |
| `misc@ask_hn` | 2 | structural | False |
| `payment_hold@ask_hn` | 2 | structural | False |

## 🟢 值得认真考虑 (2 条)

### 1. No Longer Efficient for Multiple Lists

**ICE**: I=9 × C=6 × E=6 = **324**

**理由**: Hamburger removed; side-scroll for many lists; explicit 'I need to find a new now' switch intent. Strongest commercial signal in this run's Tasks cluster despite single-source echo dampening.

**Red flags**: `High switching cost of decades of lists` · `Todoist/Things already compete` · `single-source echo`

### 2. New version is a downgrade

**ICE**: I=8 × C=5 × E=7 = **280**

**理由**: Lower-left category/list menu removed in new version—core multi-list navigation regression matching Nov 1 cluster. High confidence this is the Tasks refugee spine.

**Red flags**: `Single-source App Store` · `Incumbent may restore menu`

## 🟡 观察名单 (8 条)

| total | I·C·E | title | red flags |
|------:|:------|-------|-----------|
| 196 | 7·4·7 | basic search function missing | Single-product App Store echo, Todoist/Reminders already searchable |
| 192 | 8·4·6 | Needs improvement. | Google may iterate, Crowded task-app market |
| 168 | 7·8·3 | Ask HN: How do I reach a human being at Microsoft to fi | Microsoft-controlled support, Enterprise sales cycles |
| 168 | 6·4·7 | Moved the + button for no reason | Google could revert, Single-surface complaint |
| 140 | 7·4·5 | Repeating tasks no longer show up in Google Calendar | Depends on Google Calendar APIs, Support-ticket meta pain |
| 120 | 5·6·4 | Ask HN: YC startup not paying for a take-home. What to  | Low frequency per user, Legal/social dynamics |
| 108 | 6·3·6 | Needs badges | OS notification permission complexity, Single app reviews |
| 100 | 5·5·4 | Ask HN: How do independent engineers make a living from | Career advice not product, Crowded content market |

## ⚪ 基本可丢弃 (4 条)

被压低的主要原因(top red flags):

- `Niche foldable users`: 1
- `Google may ship Duo layout`: 1
- `One-time purchase advice`: 1
- `Not a SaaS workflow`: 1
- `Generic UX complaint`: 1
- `Not a business wedge`: 1
- `Very short review`: 1
- `Device niche`: 1

## 全部 Red flags 频次 (>= 2)

