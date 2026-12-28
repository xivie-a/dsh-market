# 审核记录

每收一个、每下一个，都记一行。这是你唯一的审计线索：
半年后有人问「这个包当初谁看的、看了什么」，答案在这里。

| 日期 | 包名 | 版本 | 结论 | 审查人 | 备注 |
| --- | --- | --- | --- | --- | --- |
| 2026-11-04 | dsh-web-mobile | 3.2.1 | reviewed | 我 | 只调 DOM 布局，无网络请求 |
| 2026-11-04 | dsh-dream-skin | 11.4.0 | new | 我 | 主题类，读取本地设置 |
| 2026-11-04 | misakanet | 3.5.0 | caution | 我 | 会向公共 MCP 服务发查询，注意隐私 |
| 2026-12-28 | dsh-qa-mode | 2.3.0 | new | Congxiang1994（作者自审） | 纯声明式 Agent 预设 + 无依赖 location-context.js：只向 ipip.net / ip-api.com / ipinfo.io 查询公网 IP 归属地（config.location 可关闭），无其它网络、文件或命令；检索能力由宿主 profile 提供 |

## 怎么写

- **结论**：写 `reviewed` / `new` / `caution` 里的一个，和 [`review-policy.md`](review-policy.md) 对应。
- **备注**：一句话说清你确认了什么。例：「只读 package.json 和图标，无网络」「用了 child_process 调用 git，仅限当前工作区」。
- **下架**：结论写 `removed`，备注写原因。
- 版本号写你审核的那个版本；插件发新版不代表审核过，重大更新要重新看。
