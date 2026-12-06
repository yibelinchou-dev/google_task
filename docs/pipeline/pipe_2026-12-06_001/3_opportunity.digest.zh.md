# Stage 3 — 用户研究（中文版）

**Pipeline**: `pipe_2026-12-06_001`  
**研究时间**: 2026-12-06T01:42:13Z  
**建议**: **建议验证**（置信度：中）

## 面向 Google Tasks 难民的多列表任务管理器

> 让多列表重度用户一键切换列表、归档/搜索历史，并低摩擦迁离 Google Tasks iOS 回退。

## 市场规模（美元）

- **TAM（总市场）**: $5,000,000,000
- **SAM（可服务市场）**: $800,000,000
- **SOM（首年现实目标）**: $15,000,000

## 目标用户

### 长期 Google Tasks 重度用户（多列表）

痛点强度 8/10 · 付费意愿 7/10 · 约 500,000 人

- 「我现在必须另找替代，因为这已经不再高效」
- 「我非常讨厌那个用来切换众多列表的小汉堡菜单被拿掉」

### 多列表 iPad/iPhone 切换者

痛点强度 7/10 · 付费意愿 6/10 · 约 800,000 人

- 「左下角菜单里的分类列表去哪了？」
- 「我像傻瓜一样还在点 iPad 屏幕中间原来按钮的位置」

### 归档/搜索难民

痛点强度 7/10 · 付费意愿 6/10 · 约 600,000 人

- 「浏览器版能关键词搜索，App 却不行」
- 「两个版本都不能把已完成任务归档备查」

## 现有方案与弱点

| 方案 | 定价 | 主要弱点 |
|------|------|----------|
| Todoist | $0–$5/user/mo (Pro) | 多列表从 Google Tasks 迁移仍摩擦大 · 未定位为一键导入的 Tasks 替代 |
| Apple 提醒事项 / Things 3 | Free / $49.99 one-time | 提醒事项弱于多列表重度工作流 · Things 仅 Apple 且日历对等不足 |
| gTasks（第三方客户端） | Freemium / IAP | 仍依赖 Google Tasks 后端与 API 限额 · 无法解决 Google 服务端砍功能 |

## 产品假设

6–8 周 MVP：iOS 优先任务 App，多列表侧栏（恢复被砍汉堡 UX）、全文搜索、带时间戳归档、Google Tasks 导入 + Google 日历重复同步、迁移清单。以列表菜单回退与切换意愿评论获客；Pro $4–8/月或 $40/年。产品简称 TaskRefuge。

## 商业判断（V2）

**机会分数**: **3360**（高机会）

| 维度 | 分数 | 说明 |
|------|-----:|------|
| 痛点强度 | 8/10 | |
| 频率 | 8/10 | |
| ROI / 经济影响 | 5/10 | 主要是多列表导航与重复日历同步的每日摩擦分钟，非直接 B2B 收入损失。若迁移可信，重度用户 WTP 约 $3–8/月。 |
| 迁移意愿 | 7/10 | 迁移成本=7/10 |
| 付费主体存在 | 8/10 | 付款人：同一人用个人 App Store/订阅卡付款 |
| 持续性 | 6/10 | 未知 |
| 竞争（除） | 8/10 | |
| 替代方案质量（除） | 4/10 | |

### 迁移成本

长列表历史与个人参考数据带来高沉没成本与谷歌生态锁定；若导入可用，学习另一任务 App 曲线中等。预填把切换意愿写成 1（漏检切换话术）——据「现在就要另找」原话上调为 7。

### 用户现有替代方案

- 多列表横向滑动
- 用浏览器版 Google Tasks 搜索
- gTasks 等仍挂 Google 后端的第三方客户端
- 手工迁到 Todoist/Things/提醒事项

变通笨拙；浏览器搜索有帮助但移动端回退仍在；gTasks 不能去掉对 Google 的依赖。

### 付费主体映射

- **使用者**：每天泡在 Google Tasks 的个人重度用户
- **受益者**：同一人（个人效率/参考系统）
- **付款人**：同一人用个人 App Store/订阅卡付款
- **推动者**：公开写 1★ 切换意愿评论的长期用户

## 外部信号（Phase 2c）

**模式**：全市场 broad · 聚类 `misc@google_tasks_get_things_done`

**GitHub 持续性预填**：7/10 — Cluster persistence_hint=structural; no GitHub lifecycle data.

**建议分数（启发式）**：迁移意愿=1 替代方案÷=1 持续性=7


## 置信度依据

- 来源数：1 · 产品数：1 · 跨 run：True
- 有明确切换意愿：True
- 有付费/损失信号：False
- 依据：10 条 Google Tasks App Store 评论共享多列表 UX 回退与切换话术；与 pipe_2026-11-01_001 同簇。仍是单商店/单产品——中等置信度，validate 而非 build+high。本跑 GitHub 因未认证限流不可用。

## 证据账本

### [强] 汉堡/列表导航回退在多列表用户中产生明确切换意愿

- `app_store` · Google Tasks: 「I need to find a new now because this is no longer efficient」
- `app_store` · Google Tasks: 「I absolutely despise that the little hamburger menu was taken away to flip through the many lists I have」

仍需假设：
- 若导入+更好列表 UX，用户会付费而非等 Google 恢复

### [中] 分类/列表菜单移除被视作相对肌肉记忆的降级

- `app_store` · Google Tasks: 「Where is the list of categories that used to be in the lower left hand menu button?- where have they gone with the new version」

仍需假设：
- 恢复侧栏 UX 足以相对 Todoist 差异化

### [中] 应用内缺搜索与归档导致 Completed 堆积，不如浏览器体验

- `app_store` · Google Tasks: 「Browser version works better because you can key word search, but not in the app」
- `app_store` · Google Tasks: 「Neither version let you archive completed tasks for future reference」

仍需假设：
- 搜索+归档是付费重度用户的表项

### [中] 重复任务跨更新仍不同步到 Google 日历加深锁定挫败

- `app_store` · Google Tasks: 「There have been 2 updates and this issue still hasn’t been fixed. How do I put in an actual support ticket?」

仍需假设：
- 可靠日历同步是 Pro 转化杠杆

## 尚未验证的假设

- 仅靠列表 UX 就能从 Todoist/Things 抢走付费转化。
- Google 不会在一个版本周期内恢复多列表下拉。
- 用户会把长年个人参考数据托付给独立开发者。

## 下一步验证

1. **[高] 私信 30 位提到列表/汉堡菜单/切换的 Google Tasks 1★ 评论用户，提供免费引导导入 + $39/年创始价 waitlist** — ≥8 回复；≥5 加入 waitlist；≥3 完成导入试用
2. **[高] 做出多列表侧栏 + 搜索/归档可点击原型；对 5 位 20+ 列表用户做可用性测试** — ≥4/5 表示若导入可用会在 30 天内切换

## 研究结论

12月6日 fullest 重扫（HN+App Store 实抓；GitHub 未认证 403 限流；PH/Reddit 无 token 跳过）再次出现 Google Tasks App Store 回声：14 条合并帖中 10 条在 misc@google_tasks_get_things_done。Stage2 绿灯 2 条（324 多列表、280 菜单降级）。HN 最高为微软支持锁定（ICE 168）但易度差。注意单产品回声、红海、Google 可能恢复 UI。与 11-01/10-30 同主题跨跑。下一步：访谈切换意愿评论者并测付费导入 waitlist。
