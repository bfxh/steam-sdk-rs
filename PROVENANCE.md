# PROVENANCE — 上游来源与改动范围

本仓 `steamworks-rs`（https://github.com/bfxh/steam-sdk-rs）是 **fork 后独立开发**，不是从零重写。
按本仓 [NOTICE.md](NOTICE.md) §1 的口径，这一类来源**必须**显著标注，本文件就是那份标注。

## 1. 上游

| 项 | 值 |
|---|---|
| 上游仓 | [`Noxime/steamworks-rs`](https://github.com/Noxime/steamworks-rs) |
| 上游许可 | `MIT OR Apache-2.0`（双许可，用者任选其一） |
| 本仓选择的许可 | **MIT**（见 [LICENSE](LICENSE)） |
| 上游署名 | Thinkofname 及 Noxime/steamworks-rs 其他贡献者 |
| 引入时间 | 2026-10-13，首个提交 `1167b7d`「Initial import: docs + steamworks-rs submodule」 |
| 引入方式 | 先以 submodule 指向自管 fork，同日 `320dbf4` 移除 submodule 残留，改为单仓（无 submodule） |

## 2. 上游版权声明的保留位置

MIT 要求"上述版权声明与许可声明应包含在本软件的所有副本中"，因此：

- `LICENSE` 第 4–5 行保留上游版权行（`Portions copyright (c) the Noxime/steamworks-rs contributors`）；
- `README.md` 首段写明 "forked from Noxime/steamworks-rs and developed independently"；
- `CHANGELOG.md` 逐条记录本仓相对上游的每个改动。

删改这三处中的任何一处，等于让本仓失去 MIT 授权（见 NOTICE.md §2、§5）。

## 3. 本仓新增/修改的范围

以 `CHANGELOG.md` 为准，摘要：`Inventory`、`Http`、`SafeUgcUpdate`、`CallbackStream`（`futures`
特性）、`ParentalSettings`、`RemoteStorage` 一次性 I/O 等上游未绑定的接口封装，以及 CI 与发布自动化。
`steamworks-sys/lib/steam/` 下的文件是 Valve Steamworks SDK 的再分发库，**不适用**本仓 MIT，
按 Valve 的 SDK 条款处理。

## 4. 为什么写这个文件

本仓可以主张的是"在 MIT 上游基础上独立开发的增量"，**不能**主张"从零自研的 Steam 绑定"。
两者在对外表述上必须区分——这正是 NOTICE.md §1 要禁止的那类混淆。
