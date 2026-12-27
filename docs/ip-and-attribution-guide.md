# IP, Licensing & Attribution Guide / 开源许可、版本继承与署名指南

> Organization-wide reference for all `OpenRDHub` repositories. This is a community collaboration guide, **not legal advice**; consult legal counsel for commercial agreements, patents, or formal foundation stewardship.
>
> 面向 `OpenRDHub` 全组织的通用协作指南。**不构成正式法律意见**；涉及商业化、专利或基金会托管条款时，请由法务审定。

---

## 1. Quick Decision Table / 30 秒判定表

| Prior Work / 前一代状态 | Intended Use / 后一代用途 | Extra Written Consent? / 需另签书面授权？ | Required Action / 必须怎么做 |
|---|---|---|---|
| Already open-sourced (e.g. `CC BY-NC 4.0`, `MIT`) | Non-commercial adaptation / docs | **No** | Preserve **TASL** (Title, Author, Source, License + state changes); keep compatible license |
| Internal / unconfirmed deliverable (company or university) | Publishing to any public repo (org or personal) | **Yes** | **Sharing with a team ≠ consent to open-source.** Confirm public scope, license & credit in writing first (non-exclusive license suffices; copyright transfer is not required) |
| Open or internal work | Commercial sale, paid manufacturing, relicensing, or patent filing | **Yes** | Separate written agreement required (`CC BY-NC` does **not** cover commercial use; never unilaterally relicense) |
| Problem statement / needs only (code & design written from scratch) | Separate repo / contest project | Usually no | Keep separate from mainline; credit the community/source of the problem statement |

---

## 2. Three-Line Inheritance Statement / 3 行「继承声明」模板

When building on a previous version or external solution, include these 3 lines at the top of your `README.md`:

```markdown
- **Derived from / 沿用自**: <prior version / repo URL / files; or "from scratch">
- **Changes / 本次改动**: <what you changed>
- **License & Credit / 许可与署名**: <original author credited & license preserved; written confirmation obtained if using unconfirmed external work>
```

---

## 3. Six Common Pitfalls / 最容易踩的 6 个坑

1. **Sharing ≠ open-sourcing** / 发到群里或交给项目组，不等于同意上传到公开 GitHub（含个人仓）。
2. **License ≠ copyright transfer** / 协作通常只需非独占开源许可，无需强求版权转让。
3. **No license laundering** / 不能把 `CC BY-NC 4.0` 作品改几个参数就换成允许商用的 `MIT`。
4. **Standards ≠ engineering work** / 公开国标/公开数据本身人人可用，但他人基于它们完成的计算、选型与工程文档仍须授权与署名。
5. **Open license ≠ privacy/portrait consent** / 开源协议不自动授权转载患者隐私、聊天截图或人物肖像。
6. **External storytelling** / 公众号、采访、BP 引用他人成果时须以项目 `CONTRIBUTORS.md` 为准，涉及合作方成果建议提前 **3 个工作日**确认署名。

---

## 4. Handling Disputes Calmly / 冲突处理 4 步

1. **Pause & snapshot** — stop spreading, save URLs/commits, avoid blaming labels.
2. **Verify facts** — clarify who delivered, who edited, and what was committed (commit account ≠ sole author).
3. **Offer clear written options** — credit correction with change log, or removal of unconfirmed sections.
4. **Record & prevent** — keep before/after records and update `CONTRIBUTORS.md` / `NOTICE.md`.
