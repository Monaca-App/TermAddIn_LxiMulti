<img src="images/Monaca_store.png" align="right" width="130" alt="Monaca Mascot" />

# TermAddIn_LxiMulti - マルチ LXI 計測器 並列・同時セッション統括エクステンション

👉 [← TermAddIn 統合本体に戻る](https://github.com/Monaca-App/TermAddIn)  
👉 [← Monaca アプリ工房（トップ）に戻る](https://github.com/Monaca-App/store)

---

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-blue.svg)](https://www.microsoft.com/)
[![Excel](https://img.shields.io/badge/Excel-2016%20%2F%202019%20%2F%202021%20%2F%20M365-green.svg)](https://www.microsoft.com/excel)
[![Framework](https://img.shields.io/badge/.NET%20Framework-4.8-purple.svg)](https://dotnet.microsoft.com/)
[![Architecture](https://img.shields.io/badge/Architecture-TermAddIn%20Extension-orange.svg)]()
[![Status](https://img.shields.io/badge/Status-Planning%20(Phase%203)-yellow.svg)]()

## 📖 概要

**TermAddIn_LxiMulti** は、Excel 総合通信アドイン **TermAddIn** 上で動作する **複数 LXI 計測器の同時セッション保持・エイリアス管理・一斉送信・並列クエリ統括専用エクステンション（`TermAnalysis.LxiMulti`）** です。

「直流電源（`PSU1`）＋ デジタルマルチメータ（`DMM1`）＋ オシロスコープ（`OSC1`）」のように複数の LAN 計測器を組み合わせた自動検査ラインにおいて、 **1 つの `Term` タスク（単一シーケンス空間）内で複数台のセッションをエイリアス名付きで同時保持し、`Task.WhenAll` による真の並列測定・一斉トリガ・結果一括セル展開** を実現します。

> [!NOTE]
> **提供ステータスおよび利用前提（企画中・Phase 3 リリース予定）**  
> 本エクステンションは現在 **企画・設計段階（Phase 3 実装予定）** であり、[TermAddIn 本体](https://github.com/Monaca-App/TermAddIn) および導入済みの基本通信拡張（[LxiRaw](https://github.com/Monaca-App/TermAddIn_LxiRaw) / [LxiVxi11](https://github.com/Monaca-App/TermAddIn_LxiVxi11) / [LxiHiSlip](https://github.com/Monaca-App/TermAddIn_LxiHiSlip) のいずれか 1 つ以上）と組み合わせて動作する独立運用拡張として提供予定です。  
> 予定価格は **`TermAddIn_LxiMulti` 個別ライセンス（一括 ¥32,000 / 月額 ¥3,000 / 週額 ¥1,000・税別・予定）** を想定しています（ライセンス未配置時は 10 分間の期間限定試用モードで動作予定）。

---

## ✨ 主な機能・特徴

1. **エイリアス名による複数 LXI 計測器の一元管理（プロトコル混在可）**
   * 共通契約 `ILxiTransportClient` 経由で、導入済みの `LxiRaw` / `LxiVxi11` / `LxiHiSlip` をエイリアス名（`PSU1`, `DMM1`, `OSC1` 等）で束ねて同時保持。一括並列オープン（`LxiMulti_OpenAll`）および一括クローズ（`LxiMulti_CloseAll`）が可能です。
2. **一斉送信（`Broadcast`）＆ 同時並列クエリ（`ParallelQuery`）によるタクトタイム短縮**
   * 複数機器への一斉トリガ・出力 ON/OFF（`LxiMulti_Broadcast`）や、`Task.WhenAll` による複数機器同時並列クエリ（`LxiMulti_ParallelQuery`）と指定セル範囲への一括展開により、自動検査ラインの測定時間を大幅に短縮します。
3. **10 タスク上限（`P1`〜`P10`）やウィンドウ乱立からの解放**
   * 1 画面・1 ワーク空間内で複数チャネルを動的登録できるため、計測器台数が増えても画面や設定テーブル（`Setting.xml`）が分散しません。
4. **`TermEmulator` マルチ LXI プリセットによる実機なし並列検証**
   * **[TermEmulator](https://github.com/Monaca-App/TermEmulator)** の複数チャネル同時稼働機能（電源 `5025`・DMM `5026`・オシロ `5027` 等のワンクリック同時起動プリセット）により、ノート PC 1 台で並列クエリ・一斉トリガの動作を即座に検証できます。

---

## ⚖️ 既存の `Term.exe` 複数起動（`P1`〜`P10`）との違いと使い分け

既存の `Term.exe` / `TermAddIn` が標準で備える **最大 10 タスク多重起動（`P1`〜`P10`）** とは、アーキテクチャおよび用途が明確に異なります。

| 比較項目 | `Term.exe` 複数起動（`P1`〜`P10`） | マルチ機器管理（`TermAddIn_LxiMulti`） |
| :--- | :--- | :--- |
| **基本モデル** | **1 タスク ＝ 1 機器** を独立したプロセス／画面として並べる | **1 タスク内で複数機器** のセッションをエイリアス名で同時保持 |
| **並列実行・一斉同期** | **不可（逐次実行）**<br>Excel シート上で `P1:` と `P2:` を混在させても 1 行ずつ直列実行される | **可能（真の並列実行）**<br>1 コマンドで全機器へ一斉送信（`Broadcast`）や同時並列クエリ（`Task.WhenAll`）を実行可能 |
| **接続台数の上限** | **最大 10 台** （`P1`〜`P10` 固定） | **10 タスク上限の制約なし** （エイリアス登録で柔軟に増設可能） |
| **一括管理・画面数** | 台数分のウィンドウ・設定が分散し、開閉も各タスク個別 | 1 画面・1 ワーク空間で完結。一括開閉・並列応答の一括セル展開が可能 |
| **対象プロトコル** | **全通信モード対応** （PLC・シリアル・Telnet・LXI 混在可） | **LXI 計測器専用** （導入済みの `LxiRaw` / `LxiVxi11` / `LxiHiSlip` を束ねる構成） |

* **使い分けの目安**:
  * **PLC ＋ シリアル機器 ＋ 計測器** のように異種プロトコルを 10 台以内で順番に制御したい場合 → **`Term.exe` 複数起動（`P1`〜`P10`）**
  * **複数の LAN（LXI）計測器** を一斉トリガ・同時並列測定で高速化したい、または 1 シーケンス内で一括管理したい場合 → **`TermAddIn_LxiMulti`**

---

## 🔌 提供予定コマンド一覧（`LxiMulti_*`）

| コマンド名 | 主な役割・用途 |
| :--- | :--- |
| **`LxiMulti_Add`** | エイリアス名（例: `PSU1`, `DMM1`, `OSC1`）と接続先（IP・ポート・通信方式）を登録 |
| **`LxiMulti_Remove`** | 指定エイリアス名の機器登録を解除（接続中の場合は安全切断） |
| **`LxiMulti_OpenAll`** | 登録済みの全 LXI 計測器を一括で並列オープン |
| **`LxiMulti_CloseAll`** | 接続中の全 LXI 計測器を一括クローズ・リソース解放 |
| **`LxiMulti_Send`** | エイリアス名を指定して個別機器へコマンドを非同期送信 |
| **`LxiMulti_Query`** | エイリアス名を指定して個別機器へコマンド送信＋応答取得 |
| **`LxiMulti_Broadcast`** | グループ指定した複数機器へ同一コマンド（`*TRG`・出力 ON/OFF 等）を一斉送出 |
| **`LxiMulti_ParallelQuery`** | 複数機器へ同時並列クエリ（`Task.WhenAll`）を発行し、全応答を一括回収して指定セル範囲へ展開 |

---

## 💻 動作環境・システム要件

| 項目 | システム要件 |
| :--- | :--- |
| **OS** | Windows 10 / Windows 11 (64bit / 32bit) |
| **対応 Excel** | Microsoft Excel 2016 / 2019 / 2021 / Microsoft 365 (デスクトップ版 32bit / 64bit) |
| **必須アドイン** | [TermAddIn](https://github.com/Monaca-App/TermAddIn) ＋ LXI 基本通信拡張（`LxiRaw` / `LxiVxi11` / `LxiHiSlip` のいずれか 1 つ以上） |
| **ランタイム** | .NET Framework 4.8 / Visual Studio 2010 Tools for Office Runtime（※ NI-VISA / Bonjour 不要） |
| **インターフェース** | Ethernet (TCP/IP / IPv4・IPv6 デュアルスタック対応) |

---

## 🔗 LAN（LXI 規格）独立エクステンション・ラインナップ

| カテゴリ | エクステンション | 主な対象プロトコル・用途 | 予定価格（税別・一括） | ページ |
| :---: | :--- | :--- | :---: | :---: |
| **基本通信 ①** | **`TermAddIn_LxiRaw`** | SCPI Raw Socket (`5025`) ＋ バイナリブロック転送 | ¥32,000 | [詳細を見る](https://github.com/Monaca-App/TermAddIn_LxiRaw) |
| **基本通信 ②** | **`TermAddIn_LxiVxi11`** | VXI-11 (ONC RPC / `111`) ＋ 帯域外 STB・Clear・Trigger・Lock | ¥49,000 | [詳細を見る](https://github.com/Monaca-App/TermAddIn_LxiVxi11) |
| **基本通信 ③** | **`TermAddIn_LxiHiSlip`** | HiSLIP (`4880` / 2ch) ＋ LXI 1.6 TLS 2.0 高速波形転送 | ¥49,000 | [詳細を見る](https://github.com/Monaca-App/TermAddIn_LxiHiSlip) |
| **LXI 拡張 ①** | **`TermAddIn_LxiEvent`** | LXI Event Messaging (UDP `5044` / TCP) ＆ Event Logs | ¥32,000 | [詳細を見る](https://github.com/Monaca-App/TermAddIn_LxiEvent) |
| **LXI 拡張 ②** | **`TermAddIn_LxiSync`** | IEEE 1588 PTPv2 時刻同期監視 ＆ Wired Trigger Bus (WTB) | ¥49,000 | [詳細を見る](https://github.com/Monaca-App/TermAddIn_LxiSync) |
| **運用拡張 ③** | **`TermAddIn_LxiMulti`** *(本ページ)* | 複数 LXI 計測器の同時セッション・エイリアス管理・並列クエリ | ¥32,000 | 本ページ |

---

## 💳 ライセンス・予定価格プラン（TermAddIn_LxiMulti）

> [!NOTE]
> **リリース準備中（予定価格）**  
> 本エクステンションは Phase 3 として開発予定です。以下は設計検討段階の予定価格（税別）であり、正式リリース時にインストーラーおよびオンライン決済リンクを公開します。

| プラン | 予定価格（税別） | ステータス |
| :--- | :---: | :---: |
| **一括購入（買い切りライセンス）**<br>無期限で永続利用できるライセンスです。 | **¥32,000** | 準備中（Phase 3 予定） |
| **月額サブスクリプション**<br>月単位で利用できる定期プランです。 | **¥3,000** / 月 | 準備中（Phase 3 予定） |
| **週額サブスクリプション**<br>短期評価や単発テスト向けのプランです。 | **¥1,000** / 週 | 準備中（Phase 3 予定） |

* ※ **ライセンスファイル名（予定）**: `TermAddIn_LxiMulti.License`
* ※ **配置先**: `%USERPROFILE%\Desktop\Monaca\TermAddIn_LxiMulti.License`
* ※ **ライセンス形態**: 1 ユーザー / 1 PC（ノードロック方式：`PC名` および `ログインユーザー名` に紐づけ）

---

## 📄 ライセンス & サポート

* **開発元**: [Monaca アプリ工房 (Monaca App Store)](https://github.com/Monaca-App/store)
* **親プロジェクト**: [TermAddIn](https://github.com/Monaca-App/TermAddIn)
* **Copyright**: Copyright (C) Monaca App Store 2026 All rights reserved.
* **お問い合わせ**: 不具合報告や機能要望は、GitHub の Issue までお気軽にお寄せください。
