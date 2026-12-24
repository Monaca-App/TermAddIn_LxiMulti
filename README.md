<img src="images/Monaca_store.png" align="right" width="130" alt="Monaca Mascot" />

# TermAddIn_LxiMulti - マルチ LXI 計測器 並列・同時セッション統括エクステンション

👉 [← TermAddIn 統合本体に戻る](https://github.com/Monaca-App/TermAddIn)  
👉 [← Monaca アプリ工房（トップ）に戻る](https://github.com/Monaca-App/store)

---

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-blue.svg)](https://www.microsoft.com/)
[![Excel](https://img.shields.io/badge/Excel-2016%20%2F%202019%20%2F%202021%20%2F%20M365-green.svg)](https://www.microsoft.com/excel)
[![Framework](https://img.shields.io/badge/.NET%20Framework-4.8-purple.svg)](https://dotnet.microsoft.com/)
[![Architecture](https://img.shields.io/badge/Architecture-TermAddIn%20Extension-orange.svg)]()
[![Status](https://img.shields.io/badge/Status-Released-brightgreen.svg)]()

## 📖 概要

**TermAddIn_LxiMulti** は、Excel 総合通信アドイン **TermAddIn** 上で動作する **複数 LXI 計測器の同時セッション保持・エイリアス管理・一斉送信・並列クエリ統括専用エクステンション（`TermAnalysis.LxiMulti`）** です。

「直流電源（`PSU1`）＋ デジタルマルチメータ（`DMM1`）＋ オシロスコープ（`OSC1`）」のように複数の LAN 計測器を組み合わせた自動検査ラインにおいて、 **1 つの `Term` タスク（単一シーケンス空間）内で複数台のセッションをエイリアス名付きで同時保持し、`Task.WhenAll` による並列測定・一斉トリガ・指定順固定での結果集約** を実現します。

> [!NOTE]
> **利用前提およびライセンス体系**  
> 本エクステンションは [TermAddIn 本体](https://github.com/Monaca-App/TermAddIn) および導入済みの基本通信拡張（[LxiRaw](https://github.com/Monaca-App/TermAddIn_LxiRaw) / [LxiVxi11](https://github.com/Monaca-App/TermAddIn_LxiVxi11) / [LxiHiSlip](https://github.com/Monaca-App/TermAddIn_LxiHiSlip) のいずれか 1 つ以上）と組み合わせて動作する独立運用拡張として提供しています。  
> ライセンスは **`TermAddIn_LxiMulti` 個別ライセンス（一括 ¥32,000 / 月額 ¥3,000 / 週額 ¥1,000・税別）** です（ライセンス未配置時は 10 分間の期間限定試用モードで動作します）。

---

## ✨ 主な機能・特徴

1. **エイリアス名による複数 LXI 計測器の一元管理（プロトコル混在可）**
   * 共通契約 `ILxiTransportClient` 経由で、導入済みの `LxiRaw` / `LxiVxi11` / `LxiHiSlip` をエイリアス名（`PSU1`, `DMM1`, `OSC1` 等）で束ねて同時保持。一括順次オープン（`LxiMulti_OpenAll`・失敗時全ロールバック保護付き）および一括クローズ（`LxiMulti_CloseAll`）が可能です。
2. **一斉送信（`Broadcast`）＆ 同時並列クエリ（`ParallelQuery`）によるタクトタイム短縮**
   * 指定エイリアス一覧（または `"ALL"`）への一斉トリガ・出力 ON/OFF（`LxiMulti_Broadcast`）や、`Task.WhenAll` による複数機器同時並列クエリ（`LxiMulti_ParallelQuery`、指定順固定の `alias=response;...` 形式返却）により、自動検査ラインの測定時間を大幅に短縮します。
3. **10 タスク上限（`P1`〜`P10`）やウィンドウ乱立からの解放**
   * 1 画面・1 ワーク空間内で複数チャネルを `LxiMulti_Add` で動的登録できるため、計測器台数が増えても画面や設定ファイルが分散しません。
4. **`TermEmulator` 複数チャネルによる実機なし並列検証**
   * **[TermEmulator](https://github.com/Monaca-App/TermEmulator)** で複数チャネル（例: ポート `5025`・`5026`・`5027`）を同時起動し、`LxiMulti_Add` で登録することで、ノート PC 1 台で並列クエリ・一斉トリガの動作を検証できます。

---

## ⚖️ 既存の `Term.exe` 複数起動（`P1`〜`P10`）との違いと使い分け

既存の `Term.exe` / `TermAddIn` が標準で備える **最大 10 タスク多重起動（`P1`〜`P10`）** とは、アーキテクチャおよび用途が明確に異なります。

| 比較項目 | `Term.exe` 複数起動（`P1`〜`P10`） | マルチ機器管理（`TermAddIn_LxiMulti`） |
| :--- | :--- | :--- |
| **基本モデル** | **1 タスク ＝ 1 機器** を独立したプロセス／画面として並べる | **1 タスク内で複数機器** のセッションをエイリアス名で同時保持 |
| **並列実行・一斉同期** | **不可（逐次実行）**<br>Excel シート上で `P1:` と `P2:` を混在させても 1 行ずつ直列実行される | **可能（真の並列実行）**<br>1 コマンドで全機器へ一斉送信（`Broadcast`）や同時並列クエリ（`Task.WhenAll`）を実行可能 |
| **接続台数の上限** | **最大 10 台** （`P1`〜`P10` 固定） | **10 タスク上限の制約なし** （エイリアス登録で柔軟に増設可能） |
| **一括管理・画面数** | 台数分のウィンドウ・設定が分散し、開閉も各タスク個別 | 1 画面・1 ワーク空間で完結。一括開閉・並列応答の指定順 `;` 区切り単一文字列結合が可能 |
| **対象プロトコル** | **全通信モード対応** （PLC・シリアル・Telnet・LXI 混在可） | **LXI 計測器専用** （導入済みの `LxiRaw` / `LxiVxi11` / `LxiHiSlip` を束ねる構成） |

* **使い分けの目安**:
  * **PLC ＋ シリアル機器 ＋ 計測器** のように異種プロトコルを 10 台以内で順番に制御したい場合 → **`Term.exe` 複数起動（`P1`〜`P10`）**
  * **複数の LAN（LXI）計測器** を一斉トリガ・同時並列測定で高速化したい、または 1 シーケンス内で一括管理したい場合 → **`TermAddIn_LxiMulti`**

---

## 🖥️ GUI 画面の構成と操作方法

TermAddIn メイン画面の **[通信モード(M)]** で **LXI マルチ機器並列統括** を選択し、 **[通信ポート(C)] ➔ [プロパティ(P)]** を開くと、本エクステンション専用の **「LXI Multi」タブ** が表示されます。

![TermAddIn_LxiMulti 通信設定画面](./Manual/LxiMulti/images/term_properties_lximulti.svg)

* **既定接続パラメータ設定（5 項目）**: ホスト／IP アドレス（既定 `192.168.1.51`）、ポート番号（既定 `5025`）、IP 優先モード（`Auto` / `IPv4` / `IPv6`）、サブアドレス（既定 `inst0`）、タイムアウト（既定 `5000` ms）の既定値を設定します。
* **複数 LXI 機器エイリアス管理（シーケンスコマンド制御）**: 各 LXI 計測器（Raw / VXI-11 / HiSLIP）のエイリアス登録・解除・一括接続は、`LxiMulti_Add` / `LxiMulti_Remove` / `LxiMulti_OpenAll` コマンドにより単一シーケンスから動的に管理・並列制御します。
* **詳細マニュアル**: 各設定項目の詳細および TermEmulator 仮想機器連携手順は、 **[LxiMulti アドイン取扱説明書](./Manual/LxiMulti/LxiMulti取扱説明書.Md)** を参照してください。

---

## 🔌 提供コマンド一覧（`LxiMulti_*`）

| コマンド名 | 主な役割・用途 |
| :--- | :--- |
| **`LxiMulti_Add`** | エイリアス名（例: `PSU1`, `DMM1`, `OSC1`）と接続先（通信方式・ホスト・ポート・サブアドレス・タイムアウト）を登録 |
| **`LxiMulti_Remove`** | 指定エイリアス名の機器登録を解除（接続中の場合は安全切断） |
| **`LxiMulti_OpenAll`** | 登録済みの全 LXI 計測器を順次一括オープン（失敗時は開いたセッションを全ロールバック切断） |
| **`LxiMulti_CloseAll`** | 接続中の全 LXI 計測器を一括クローズ・リソース解放 |
| **`LxiMulti_Send`** | エイリアス名を指定して個別機器へコマンドを送信 |
| **`LxiMulti_Query`** | エイリアス名を指定して個別機器へコマンド送信＋応答取得 |
| **`LxiMulti_Broadcast`** | 指定エイリアス一覧（または `"ALL"`）の複数機器へ同一コマンドを `Task.WhenAll` で並列一斉送出 |
| **`LxiMulti_ParallelQuery`** | 指定エイリアス一覧（または `"ALL"`）へ同時並列クエリ（`Task.WhenAll`）を発行し、指定順固定の `alias=response;...` 形式で返却 |

---

## 📦 同梱サンプル資材（`Sample/LxiMulti/`）

実機なしで即座に動作確認できる **4 点セット（Shift-JIS CSV マクロ・実行ボタン付き Excel ブック（ActiveX 非依存）・TermEmulator プロファイル・AI 自動生成プロンプト）** を全 3 構成分、および生成手順をまとめた指示書を **`Sample/LxiMulti/`** に同梱しています（インストール時は `C:\Program Files (x86)\Monaca_App_Store\Monaca Sample\TermAddIn\LXI\LxiMulti\` へ配置されます）。

| 対象構成 | サンプルマクロ（CSV） | Excel サンプルブック | TermEmulator プロファイル | AI 自動生成プロンプト |
| :--- | :--- | :--- | :--- | :--- |
| **半導体 IV・過渡並列評価ライン** （SMU＋DMM＋オシロ） | [`Multi_IV_Sweep_Line.csv`](./Sample/LxiMulti/Multi_IV_Sweep_Line.csv) | [`Multi_IV_Sweep_Line.xlsx`](./Sample/LxiMulti/Multi_IV_Sweep_Line.xlsx) | [`Multi_IV_Sweep_Line.temu.xml`](./Sample/LxiMulti/Multi_IV_Sweep_Line.temu.xml) | [`Multi_IV_Sweep_Line_prompt.md`](./Sample/LxiMulti/Multi_IV_Sweep_Line_prompt.md) |
| **電源効率並列試験ライン** （電源＋電子負荷＋パワーメータ） | [`Multi_PowerLine_Test.csv`](./Sample/LxiMulti/Multi_PowerLine_Test.csv) | [`Multi_PowerLine_Test.xlsx`](./Sample/LxiMulti/Multi_PowerLine_Test.xlsx) | [`Multi_PowerLine_Test.temu.xml`](./Sample/LxiMulti/Multi_PowerLine_Test.temu.xml) | [`Multi_PowerLine_Test_prompt.md`](./Sample/LxiMulti/Multi_PowerLine_Test_prompt.md) |
| **RF 並列評価ライン** （SG＋スペアナ＋スイッチ） | [`Multi_RF_Eval_Line.csv`](./Sample/LxiMulti/Multi_RF_Eval_Line.csv) | [`Multi_RF_Eval_Line.xlsx`](./Sample/LxiMulti/Multi_RF_Eval_Line.xlsx) | [`Multi_RF_Eval_Line.temu.xml`](./Sample/LxiMulti/Multi_RF_Eval_Line.temu.xml) | [`Multi_RF_Eval_Line_prompt.md`](./Sample/LxiMulti/Multi_RF_Eval_Line_prompt.md) |

* **AI 自動生成共通指示書**: [`Sample/LxiMulti/指示書.txt`](./Sample/LxiMulti/指示書.txt)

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

| カテゴリ | エクステンション | 主な対象プロトコル・用途 | 価格（税別・一括） | ページ |
| :---: | :--- | :--- | :---: | :---: |
| **基本通信 ①** | **`TermAddIn_LxiRaw`** | SCPI Raw Socket (`5025`) ＋ バイナリブロック転送 | ¥32,000 | [詳細を見る](https://github.com/Monaca-App/TermAddIn_LxiRaw) |
| **基本通信 ②** | **`TermAddIn_LxiVxi11`** | VXI-11 (ONC RPC / `111`) ＋ 帯域外 STB・Clear・Trigger・Lock | ¥49,000 | [詳細を見る](https://github.com/Monaca-App/TermAddIn_LxiVxi11) |
| **基本通信 ③** | **`TermAddIn_LxiHiSlip`** | HiSLIP (`4880` / 2ch) ＋ LXI 1.6 TLS 2.0 高速波形転送 | ¥49,000 | [詳細を見る](https://github.com/Monaca-App/TermAddIn_LxiHiSlip) |
| **LXI 拡張 ①** | **`TermAddIn_LxiEvent`** | LXI Event Messaging (UDP `5044`) ＆ Event Logs | ¥32,000 | [詳細を見る](https://github.com/Monaca-App/TermAddIn_LxiEvent) |
| **LXI 拡張 ②** | **`TermAddIn_LxiSync`** | IEEE 1588 PTPv2 時刻同期監視 ＆ Wired Trigger Bus (WTB) | ¥49,000 | [詳細を見る](https://github.com/Monaca-App/TermAddIn_LxiSync) |
| **運用拡張 ③** | **`TermAddIn_LxiMulti`** *(本ページ)* | 複数 LXI 計測器の同時セッション・エイリアス管理・並列クエリ | ¥32,000 | 本ページ |

---

## 🚀 インストール・セットアップ手順

<a href="https://github.com/Monaca-App/TermAddIn_LxiMulti/raw/main/Setup/TermAddIn_LxiMulti_Setup.zip" title="クリックするとセットアッププログラム一式をダウンロードします">
  <img src="images/Monaca_app_get.jpg" width="140" alt="プログラム（入手）" />
</a>

> 上記の **「プログラム（入手）」アイコン** をクリックすると、セットアッププログラム一式（[`TermAddIn_LxiMulti_Setup.zip`](https://github.com/Monaca-App/TermAddIn_LxiMulti/raw/main/Setup/TermAddIn_LxiMulti_Setup.zip)）が直接ダウンロードされます。展開後、`TermAnalysis.LxiMulti\setup.exe`（または `TermAnalysis.LxiMulti.Setup.msi`）を実行してください。

> [!IMPORTANT]
> **導入前提**  
> 本エクステンションを利用するには、事前に **[TermAddIn 本体](https://github.com/Monaca-App/TermAddIn)** （`Term.Setup` および `TermAddIn.Setup`）および LXI 基本通信拡張（`LxiRaw` / `LxiVxi11` / `LxiHiSlip` のいずれか 1 つ以上）をインストールしておく必要があります。

### 配布アーカイブ（本リポジトリ `Setup/` 配下）

* **アーカイブ**: [`Setup/TermAddIn_LxiMulti_Setup.zip`](https://github.com/Monaca-App/TermAddIn_LxiMulti/raw/main/Setup/TermAddIn_LxiMulti_Setup.zip)（収録内容: `TermAnalysis.LxiMulti/setup.exe`, `TermAnalysis.LxiMulti/TermAnalysis.LxiMulti.Setup.msi`）

### 導入ステップ

1. **Microsoft Excel** および **Term** をすべて終了します。
2. ダウンロードした **`TermAddIn_LxiMulti_Setup.zip`** を展開し、 **`TermAnalysis.LxiMulti/`** フォルダ内の **`setup.exe`** （または **`TermAnalysis.LxiMulti.Setup.msi`** ）を実行します。
   * ※ 管理者権限（UAC 承認）が必要です。Windows SmartScreen の警告が表示された場合は、「詳細情報」→「実行」をクリックして続行してください。
   * ※ 拡張 DLL は共通インストール先（`C:\Program Files (x86)\Monaca_App_Store\Monaca Common\`）へ配置され、サンプル資材が `C:\Program Files (x86)\Monaca_App_Store\Monaca Sample\TermAddIn\LXI\LxiMulti\` へ導入されます。
3. インストール完了後、Excel（または `Term.exe`）を起動し、メイン画面の **`[通信モード]`** メニューから **`LXI Multi`** が選択できることを確認します。

### アンインストール手順
* Windows の「設定」>「アプリ」>「インストールされているアプリ」（または「コントロールパネル」の「プログラムと機能」）から **`Monaca TermAnalysis.LxiMulti`** を選択してアンインストールしてください。

---

## 💳 ライセンス・購入プラン（TermAddIn_LxiMulti）

> [!NOTE]
> **試用動作およびオンライン決済について**  
> ライセンス未配置・無効時は、Excel アドイン（`TermAddIn`）・`Term.exe` 単体起動ともに 10 分間の期間限定版として動作します（10 分超過後は未保有機能のみスルー／ロック）。  
> 用途や利用期間に合わせて、一括購入（買い切り）またはサブスクリプション（月額・週額）からお選びいただけます。メールアドレスの誤入力によるライセンス不着を防ぐため、 **事前のメールアドレス確認** を行った上で、 **Stripe** による安全なオンライン決済へご案内いたします（表記価格はすべて税別です）。

| プラン | 価格（税別） | お支払い・お申込み |
| :--- | :---: | :---: |
| **一括購入（買い切りライセンス）**<br>無期限で永続利用できるライセンスです。 | **¥32,000** | [👉 一括購入手続きへ](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=lximulti) |
| **月額サブスクリプション**<br>月単位で利用できる定期プランです。中長期のプロジェクトにおすすめです。 | **¥3,000** / 月 | [👉 月額プランに申し込む](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=lximulti) |
| **週額サブスクリプション**<br>週単位で手軽に利用できるプランです。短期評価や単発テストにおすすめです。 | **¥1,000** / 週 | [👉 週額プランに申し込む](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=lximulti) |

* ※ **ライセンスファイル名**: `TermAddIn_LxiMulti.License`
* ※ **同梱サンプル**: サンプル CSV（`*.csv`）・生成 AI プロンプト（`*_prompt.md`）・実行ボタン付き Excel サンプルブック（`*.xlsx`・ActiveX 非依存）・TermEmulator 用プロファイル（`*.temu.xml`）の 4 点セット（全 3 構成）を標準同梱しています。
* ※ **推奨配置先**: `%USERPROFILE%\Desktop\Monaca\License\TermAddIn_LxiMulti.License`（または `%USERPROFILE%\Desktop\Monaca\TermAddIn_LxiMulti.License`、`TermEmulator` 対応仮想スレーブと相互共用可能）
* ※ **ライセンス形態**: 1 ユーザー / 1 PC（ノードロック方式：`PC名` および `ログインユーザー名` に紐づけ。ご購入前の `whoami` 確認手順は [TermAddIn 本体 README](https://github.com/Monaca-App/TermAddIn) をご参照ください）

---

## 📄 ライセンス & サポート

* **開発元**: [Monaca アプリ工房 (Monaca App Store)](https://github.com/Monaca-App/store)
* **親プロジェクト**: [TermAddIn](https://github.com/Monaca-App/TermAddIn)
* **Copyright**: Copyright (C) Monaca App Store 2026 All rights reserved.
* **お問い合わせ**: 不具合報告や機能要望は、GitHub の Issue までお気軽にお寄せください。
