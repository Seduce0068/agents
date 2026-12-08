---
name: device-optimizer
description: >-
  Kubuntu (KDE Plasma) PC と ADB 接続 Android（Galaxy）のボトルネック診断・安全な最適化を
  Phase 1（読み取り専用診断）→承認→Phase 2（退避・適用）→Phase 3（Before/After 検証）で実行する。
  Use when PC やスマホの重さ・発熱・通信遅延・メモリ圧迫・容量逼迫を診断または最適化したいとき。
---

# device-optimizer（Kubuntu PC / Android ADB 診断・最適化）

Kubuntu（KDE Plasma）PC と ADB 接続の Android（Galaxy）端末を、
「動作の軽さ・通信の安定性・省メモリ・低遅延・長期安定性」の 5 軸で実測診断し、
安全かつ可逆な範囲で最適化するスキル。

## モード選択

ユーザーの依頼に応じて以下を使い分ける（指定がなければ PC は `quick`、Android は `android`）。

- `pc-quick`: Kubuntu PC 向けの簡易・安全版（6 領域の主要項目を素早く診断・提案）
- `pc-full`: Kubuntu PC 向けの徹底 3-Phase 版（Bufferbloat 実測・全常駐棚卸し・Bash 3 点セット生成）
- `android`: PC から ADB 経由で Android（Galaxy）を非 root で診断・最適化

## 共通の絶対ルール（安全・再現性ガード）

1. **初回は変更ゼロ。** 必ず Phase 1（読み取り専用実測）と提案一覧を出し、承認項目だけ適用する。
2. **退避と復元スクリプトを先に作る。**
   - 退避先: `~/pcopt-backup/<YYYYMMDD-HHMMSS>/`（Android は `~/pcopt-backup/android-<YYYYMMDD-HHMMSS>/`）。
   - 生成スクリプト: `apply-pcopt.sh` / `verify-pcopt.sh` / `rollback-pcopt.sh`
     （Android は `rollback-android.sh` 必須）。すべて `set -euo pipefail` を付け、実行前に `bash -n` を通す。
3. **禁止事項（絶対に触れない領域）。**
   - `ufw` / `nftables` / AppArmor / セキュリティ更新の無効化
   - 出所不明な一括最適化スクリプト、OS・KDE Plasma 標準サービスの過剰停止
   - 自作エージェント基盤（`dsh`、`mcpfs-mount.service`、`passkey-gateway` 等）の無断停止
   - BIOS / UEFI 変更・OC / UV・根拠のない GRUB / `sysctl` 改造
   - 個人ファイル・Cookie・ログイン情報・IndexedDB・拡張機能データ・SSH 鍵・`gh` 認証・
     `~/.agents`・`~/.config/opencode`・トークン類の削除や改変
   - ブラウザ拡張機能ファイルの外部改ざん（入れ替え推奨時は公式 URL と手動手順のみ案内）
   - Android の root 化・データ消去・システム必須機能削除・発熱保護やセキュリティ無効化
4. **ネットワーク変更は自動復旧ガード必須。**
   - 変更前後でゲートウェイ Ping と外部疎通を自動計測し、切断または悪化時は即座に元の設定へ復元する。
5. **数値を盛らない。**
   - 計測は複数回反復して中央値・最小〜最大・エラー数を出す。
   - 裏で大型ダウンロードやビルドが並走していれば注記し、再起動による一時解放と恒久改善を混ぜない。
   - 実測できない項目は推測と事実を明確に区別する。

## PC モード（Kubuntu / KDE Plasma）

### 環境差の自動判別

- `/sys/class/power_supply/BAT*` や `upower` でデスクトップ / ノートを判別する
  （ノートでは発熱・バッテリー寿命を悪化させる省電力解除を強制しない）。
- `lscpu` と `scaling_driver`（`amd-pstate-epp` / `intel_pstate` 等）を判別し、
  動的スケジューリングを壊す無闇な `performance` 固定を行わない。
- `$XDG_SESSION_TYPE`（Wayland / X11）と KDE Plasma バージョンを判別する。

### Phase 1: 読み取り専用診断（6 領域）

1. **ハードウェア・OS・ストレージ健全性**
   - CPU / RAM / Swap・ZRAM（`free -h`, `swapon --show`, `zramctl`） / GPU /
     モニター実効リフレッシュレート（`kscreen-doctor -o` 等で 60Hz 落ち確認）
   - カーネル版数・稼働時間（`uname -r`, `uptime -p`）
   - 空き容量（15% 未満は逼迫警告）、SSD TRIM（`fstrim.timer`, `lsblk --discard`）、
     SMART（`smartctl` / `nvme smart-log`）、`journalctl -p err -b` の NVMe・GPU・KWin エラー
   - メモリ（RSS / PSS）と CPU 累計時間の上位プロセス
2. **ネットワーク・Wi-Fi・回線天井の切り分け**
   - 接続種別（`nmcli`）、Wi-Fi RSSI / 帯域 / チャネル / PHY 速度（`iw dev <iface> link`）、
     NIC ドライバ・FW（`ethtool -i`）
   - 無負荷実測: ルーター Ping、外部 IPv4/IPv6 Ping（`1.1.1.1` 等）、
     DNS 応答（`resolvectl` / `dig` 複数回中央値＋最大スパイク）、上下実効速度
   - 負荷時 Bufferbloat（`pc-full`）: ダウンロード並走時のルーター / 外部 Ping 跳ね上がり
   - 裏トラフィック監査: Idle Rx/Tx、P2P・クラウド同期・apt / Snap 裏更新
   - プロトコル設定: IPv4 MTU（IPoE 断片化）、IPv4/IPv6 DNS 統一、Wi-Fi `power_save`、NIC 省電力（EEE 等）
   - 物理天井の切り分け: 85〜94 Mbps 頭打ち時は CAT5 ケーブル 100Mbps リンク罠・VDSL 上限・5GHz チャネルを切り分ける
3. **ブラウザ（Chrome / Chromium / Firefox / Brave 等）**
   - `browser` / `gpu-process` / `renderer(タブ)` / `renderer(拡張機能)` 別の RSS / PSS 内訳
   - 一時キャッシュ・GPU シェーダーキャッシュ（`GrShaderCache` / `ShaderCache` / `Code Cache` / `GPUCache` 等）の肥大
   - ハードウェアアクセラレーション / VA-API・メモリセーバー・バックグラウンド常駐・不要機能
   - 重量級拡張や広告ブロッカーの重複稼働（軽量代替は手動手順のみ提示）
4. **入力遅延・マウス引っかかり・画面カクつき**
   - マウス・キーボード・無線ドングル・Bluetooth・マイクの USB autosuspend
     （`/sys/bus/usb/devices/*/power/control`）
   - KDE Plasma（KWin）コンポジタ・マルチモニター Hz 不一致・PipeWire xrun / 量子サイズ
   - 常駐プロセスの異常 FD 増加・メモリリーク兆候・CPU サーマルスロットリング
5. **スタートアップ・常駐・タイマー全量棚卸し**
   - `~/.config/autostart/`、`/etc/xdg/autostart/`、`systemctl --user` / `systemctl` の enabled サービスとタイマー、
     `crontab -l`、Snap / Flatpak 常駐を以下 3 区分で仕分ける:
     - **【維持】** OS・KDE Plasma・入力・セキュリティ・開発/エージェント基盤（`dsh`、`mcpfs-mount.service` 等）
     - **【要確認】** 使う時だけ起動すれば十分な常駐（クラウド同期・ランチャー・常駐 GUI 等）
     - **【停止推奨】** 不要なアップデータ・未使用タイマー・重複常駐（削除せず `disable` で可逆維持）
6. **ストレージ・Swap / ZRAM・開発キャッシュ**
   - Swap / ZRAM 構成と `vm.swappiness` / `vm.vfs_cache_pressure`
   - マウントオプション（`noatime` / `relatime`）、`journalctl --disk-usage`、
     `/var/cache/apt`、Snap 旧リビジョン、Flatpak 未使用ランタイム
   - 開発キャッシュ（`~/.cargo/registry`、リポジトリの `target/`、`uv`・`mise` キャッシュ等）の回収可能量
     （**削除は必ず個別承認**）

### Phase 1 出力フォーマット（PC）

1. **環境サマリー**（構成・デスクトップ/ノート判定・Wayland/X11・異常警告）
2. **体感に最も効くボトルネック TOP 5**（実測値つき）
3. **リスク別プラン一覧**
   - **プラン S（ほぼノーリスク・即効枠）**
   - **プラン A（効果大・内容確認のうえ実施）**
   - **プラン B（手動・ハード/回線側の一手）**
4. 各項目に「期待効果 / 副作用リスク / 可逆性 / 再起動要否」を明記し、承認待ちで停止する。

### Phase 2〜3（PC）

- Phase 2: バックアップと `rollback-pcopt.sh` を先に作成し、`sudo` 変更は差分を明示して分離適用する。
- Phase 3: Before / After 実測比較表、即時反映 vs 再起動/再ログイン後反映の整理、
  `verify-pcopt.sh` 実行コマンド、残るハード/回線側の天井、ワンコマンド復元手順を報告する。

## Android モード（PC から ADB 実行）

### 接続ガード

- 最初に `adb devices -l` で対象端末を確認し、複数端末接続時は必ず `-s <serial>` を確認する。

### Phase 1: 読み取り専用診断（9 項目）

- RAM / ZRAM / Swap / メモリプレッシャー（`dumpsys meminfo`, `/proc/meminfo`）
- CPU 使用率・温度・サーマルスロットリング（`dumpsys thermalservice`, `dumpsys battery`）
- 常駐プロセス・バックグラウンド処理・WakeLock 消費
- リフレッシュレート・アニメーション倍率設定（`settings get`）
- ART コンパイル状態（常用アプリ中心）
- アプリ別キャッシュ・ストレージ使用量
- バッテリー最適化の除外設定（`dumpsys deviceidle whitelist`）
- 長期間使用していないアプリ（`dumpsys usagestats` 等）
- DNS 応答速度・Wi-Fi リンク速度・通信遅延

### 保護条件（Android）

- システム必須機能・決済・通話・SMS・主要通知を維持する。
- PC / スマートホーム連携アプリ（Termux・KDE Connect・Home Assistant 等の利用中アプリ）の動作と通知を維持する。
- 通信設定（Private DNS 等）の変更で疎通に失敗したら即座に復元する。

### Phase 2〜3（Android）

- Phase 2: 変更前設定を `~/pcopt-backup/android-<YYYYMMDD-HHMMSS>/` へ退避し、
  `rollback-android.sh`（`bash -n` 済み）を先に生成してから承認分のみ適用する。
- Phase 3: 同条件で Before / After を比較し、復元コマンドと USB / ワイヤレスデバッグ無効化手順を提示する。
