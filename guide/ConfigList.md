# LaLaPadGen2 で設定可能なコンフィグ一覧

LaLaPadGen2 は **DYA Studio**（キーマップ・スリープ設定）および **IQS9151 Trackpad Studio**（トラックパッド専用 Web UI）に対応しており、日常的な設定変更は**ファームウェアを再ビルドすることなく Web ブラウザ（USB / BLE）から完結**できます。

---

## 1. Web UI から変更できる設定（ビルド不要・推奨）

### 1-1. IQS9151 Trackpad Studio（トラックパッド全 57 項目）

トラックパッドに関するすべての調整は、専用 Web UI（`https://shininet.github.io/zmk-driver-iqs9151/`、または DYA Studio の `Subsystems` タブからリンク起動）で行います。

- **左右連動 / 個別設定**: 上部の切替ボタンから **「全ノード連動 (All)」**（左右へ同時反映）、**「Central」**（標準：右手側）、**「Peripheral 1」**（標準：左手側）を選択できます（※左手セントラル構成では `Central` が左手、`Peripheral 1` が右手になります）。
- **保存フロー**: スライダーやトグルを動かすと即座に **RAM（一時反映）** されて実機で試せます。確定したら **`Flash へ保存 (Save)`**、取り消す場合は **`変更を破棄 (Discard)`**、初期値へ戻す場合は **`初期化 (Reset)`** を押します。
- ※ DYA Studio の `Settings` → `Advanced Settings` → `shininet__iqs9151` からも同じ 57 項目を直接編集可能です。

#### A. ポインター・スクロール・回転（`ptr_*` — 7 項目）

| 設定キー名 | 型 / 範囲 | 既定値 | 概要 |
| --- | --- | --- | --- |
| `ptr_cursor_speed` | `10..300` (%) | `100` | カーソル感度倍率 |
| `ptr_scroll_speed` | `10..300` (%) | `100` | 2本指スクロール速度倍率 |
| `ptr_rotation_deg` | `-180..180` (°) | `0` | 座標回転角度（親指の角度やテンティングに合わせて 1° 単位で調整可） |
| `ptr_cursor_inv_x` | ON / OFF | `OFF` | カーソル X 軸反転 |
| `ptr_cursor_inv_y` | ON / OFF | `OFF` | カーソル Y 軸反転 |
| `ptr_scroll_inv_y` | ON / OFF | `OFF` | 縦スクロール反転（ナチュラルスクロール） |
| `ptr_scroll_inv_x` | ON / OFF | `OFF` | 横スクロール反転 |

#### A-2. 1本指 カーソル加速度（`ptr_cursor_accel_*` — 基本 3 項目 ＋ 詳細 2 項目）

指の速さに応じて 1F カーソル倍率を滑らかに変化させます（OS 側ポインター加速との二重加速を避けるため既定は `OFF`）。低速側倍率を `100%` 未満にすると、キーを押さなくてもゆっくり動かすだけで精密操作しやすくなります。

| 区分 | 設定キー名 | 型 / 範囲 | 既定値 | 概要 |
| --- | --- | --- | --- | --- |
| 基本 | `ptr_cursor_accel_enable` | ON / OFF | `OFF` | 1本指カーソル加速度 ON/OFF |
| 基本 | `ptr_cursor_accel_min_pct` | `10..100` (%) | `50` | 低速側倍率（精密操作時のゲイン） |
| 基本 | `ptr_cursor_accel_max_pct` | `100..300` (%) | `160` | 高速側倍率（素早く弾いたときの最大ゲイン） |
| 詳細 | `ptr_cursor_accel_min_speed` | `1..500` (`cnt/10ms`) | `20` | 加速開始しきい速度（この速度以下は低速側倍率で一定） |
| 詳細 | `ptr_cursor_accel_max_speed` | `2..1000` (`cnt/10ms`) | `160` | 最大加速しきい速度（この速度以上は高速側倍率で一定） |

#### B. 慣性（IQS9151 ドライバ内蔵 / `in_*` — 基本 4 項目 ＋ 詳細 8 項目）

指の離れ判定と直前フレーム速度を用いる IQS9151 ドライバ内蔵の慣性処理です。専用 Web UI では基本 4 項目が常時表示され、詳細ゲート 8 項目は「詳細ゲート設定」に折りたたまれています。

| 区分 | 設定キー名 | 型 / 範囲 | 既定値 | 概要 |
| --- | --- | --- | --- | --- |
| 基本 | `in_cursor_enable` | ON / OFF | `ON` | 1本指カーソル慣性 ON/OFF |
| 基本 | `in_cursor_decay` | `0..1000` | `950` | カーソル慣性の伸び（大きいほど長く滑る） |
| 基本 | `in_scroll_enable` | ON / OFF | `ON` | 2本指スクロール慣性 ON/OFF |
| 基本 | `in_scroll_decay` | `0..1000` | `980` | スクロール慣性の伸び（大きいほど長く滑る） |
| 詳細 | `in_cursor_window_ms` | `1..500` (ms) | `60` | カーソル慣性の初速計算ウィンドウ |
| 詳細 | `in_cursor_stale_ms` | `1..500` (ms) | `35` | カーソル最終移動から指離れまでの最大許容時間 |
| 詳細 | `in_cursor_min_samples` | `1..12` | `2` | カーソル慣性開始に必要な直近フレーム数 |
| 詳細 | `in_cursor_min_speed` | `1..500` | `10` | カーソル慣性開始に必要な最小平均速度 |
| 詳細 | `in_scroll_window_ms` | `1..500` (ms) | `60` | スクロール慣性の初速計算ウィンドウ |
| 詳細 | `in_scroll_stale_ms` | `1..500` (ms) | `35` | スクロール最終移動から指離れまでの最大許容時間 |
| 詳細 | `in_scroll_min_samples` | `1..12` | `1` | スクロール慣性開始に必要な直近フレーム数 |
| 詳細 | `in_scroll_min_speed` | `1..500` | `4` | スクロール慣性開始に必要な最小平均速度 |

#### C. 1本指ジェスチャー（`1f_*` — 8 項目）

| 設定キー名 | 型 / 範囲 | 既定値 | 概要 |
| --- | --- | --- | --- |
| `1f_tap_enable` | ON / OFF | `ON` | 1本指タップ（既定：左クリック） |
| `1f_tap_drag_enable` | ON / OFF | `ON` | 1本指 TapDrag（タップ＆ドラッグ保持） |
| `1f_tap_max_ms` | `1..1000` (ms) | `250` | 1本指タップ判定の最大時間 |
| `1f_tap_move` | `1..1000` | `50` | 1本指タップ中の許容ブレ量 |
| `1f_tap_drag_gap_ms` | `1..1000` (ms) | `160` | 1本指 TapDrag の 2 回目タッチ受付猶予 |
| `1f_drag_lock_enable` | ON / OFF | `OFF` | 1本指 TapDrag ロック（長押しでドラッグ保持、1〜3Fタップで解除） |
| `1f_drag_lock_ms` | `100..3000` (ms) | `1000` | ドラッグロックが発動する 2 回目タッチ継続時間（移動中も可） |
| `1f_drag_lock_timeout_ms` | `0..30000` (ms) | `0` | ロック中の無操作自動解除タイムアウト（**`0` で無効**） |

#### D. 2本指ジェスチャー（`2f_*` — 16 項目）

| 設定キー名 | 型 / 範囲 | 既定値 | 概要 |
| --- | --- | --- | --- |
| `2f_tap_enable` | ON / OFF | `ON` | 2本指タップ（既定：右クリック） |
| `2f_tap_drag_enable` | ON / OFF | `ON` | 2本指 TapDrag |
| `2f_tap_max_ms` | `1..1000` (ms) | `250` | 2本指タップ判定の最大時間 |
| `2f_tap_move` | `1..1000` | `50` | 2本指タップ中の許容ブレ量（重心・距離） |
| `2f_tap_drag_gap_ms` | `1..1000` (ms) | `200` | 2本指 TapDrag の 2 回目タッチ受付猶予 |
| `2f_drag_lock_enable` | ON / OFF | `OFF` | 2本指 TapDrag ロック（長押しで 2F ドラッグ保持、1〜3Fタップで解除） |
| `2f_drag_lock_ms` | `100..3000` (ms) | `1000` | 2F ドラッグロックが発動する 2 回目タッチ通算継続時間（`2→1` 含む） |
| `2f_drag_lock_timeout_ms` | `0..30000` (ms) | `0` | 2F ロック中の無操作自動解除タイムアウト（**`0` で無効**） |
| `2f_scroll_v_enable` | ON / OFF | `ON` | 2本指 縦スクロール |
| `2f_scroll_h_enable` | ON / OFF | `ON` | 2本指 横スクロール |
| `2f_scroll_start_move` | `1..2000` | `50` | 2本指スクロール開始しきい値 |
| `2f_scroll_snap_enable` | ON / OFF | `OFF` | 2本指スクロール X/Y 軸スナップ（開始時軸ロック） |
| `2f_scroll_snap_angle` | `1..45` (°) | `20` | 軸スナップ角度しきい値（`45` で斜め完全禁止・強制 XY スナップ） |
| `2f_pinch_enable` | ON / OFF | `ON` | 2本指ピンチ（ピンチ修飾キー＋ホイール） |
| `2f_pinch_start_dist` | `1..2000` | `100` | 2本指ピンチ開始しきい値 |
| `2f_pinch_wheel_gain` | `1..100` (`x0.1`) | `40` | 2本指ピンチのホイール出力倍率（`10` = 1.0x） |

#### E. 3本指ジェスチャー（`3f_*` — 9 項目）

| 設定キー名 | 型 / 範囲 | 既定値 | 概要 |
| --- | --- | --- | --- |
| `3f_tap_enable` | ON / OFF | `ON` | 3本指タップ（既定：中クリック） |
| `3f_tap_drag_enable` | ON / OFF | `ON` | 3本指 TapDrag |
| `3f_tap_max_ms` | `1..1000` (ms) | `200` | 3本指タップ判定の最大時間 |
| `3f_tap_move` | `1..1000` | `35` | 3本指タップ中の許容ブレ量 |
| `3f_tap_drag_gap_ms` | `1..1000` (ms) | `200` | 3本指 TapDrag の 2 回目タッチ受付猶予 |
| `3f_drag_lock_enable` | ON / OFF | `OFF` | 3本指 TapDrag ロック（長押しで 3F ドラッグ保持、1〜3Fタップで解除） |
| `3f_drag_lock_ms` | `100..3000` (ms) | `1000` | 3F ドラッグロックが発動する 2 回目タッチ通算継続時間（`3→2/1` 含む） |
| `3f_drag_lock_timeout_ms` | `0..30000` (ms) | `0` | 3F ロック中の無操作自動解除タイムアウト（**`0` で無効**） |
| `3f_swipe_threshold` | `0..1000` | `200` | 3本指スワイプ（上下左右）発動距離（**`0` で無効化**） |

---

### 1-2. DYA Studio（キーマップ・スリープ設定）

- **Keymap タブ**: 全キー・5Way スイッチ・トラックパッド操作割り当てキー（`Touch Pad` 下段 8 マス）の編集（プレビューに左右トラックパッドも表示）。明示的にトラックパッドを減速させたい場合は、任意のキー／コンボへ **`Trackpad Slow`**（`&tp_slow <Cursor %> <Scroll %>`、各 `10..100%`、例：`33`, `30`）を割り当てて使用します。
- **Settings タブ → Power Management**: アイドル／ディープスリープ時間の変更（既定: 5 分 / 60 分）

---

## 2. ファームウェアの Kconfig で設定する項目（基板固定・ビルド時設定）

基板特性・IC 初期化パラメータおよびファクトリーリセット時の初期値を変更したい場合は、以下の `.conf` を編集してビルドします。
（※ 上記 1-1 の 57 項目すべてにも対応する `CONFIG_INPUT_IQS9151_*` が存在し、`.conf` で指定すると Web UI 側のデフォルト値／Reset 復帰値になります。全 Kconfig 一覧は [`zmk-driver-iqs9151` の Kconfig Reference](https://github.com/ShiniNet/zmk-driver-iqs9151/blob/main/documents/iqs9151_kconfig_reference.md) を参照してください。）

- `zmk-config-LalaPadGen2/config/lalapadgen2.conf`（左右・全構成共通：IQS9151 ハードウェア値・デフォルト設定含む）
- `zmk-config-LalaPadGen2/boards/shields/lalapadgen2/Kconfig.defconfig`（Central 共通の DYA Studio 設定 / Peripheral 共通のリレー設定）
- `zmk-config-LalaPadGen2/boards/shields/lalapadgen2/lalapadgen2_*_{central,peripheral}.conf`（ZMK コア既定値の最小上書き）

### 2-1. Driver Core / Web 連携

| Kconfig名 | 既定値 | 入力値 | 概要 |
| --- | --- | --- | --- |
| `CONFIG_INPUT_IQS9151` | `y` | `y / n` | IQS9151 ドライバ有効化 |
| `CONFIG_INPUT_IQS9151_REPORT_TOUCH` | `n` | `y / n` | 最初の指の接触で `INPUT_BTN_TOUCH` 押下、最後の指の離脱で解放を出力（Input Processor 連携向け・通常は無効） |
| `CONFIG_INPUT_IQS9151_CUSTOM_SETTINGS` | `y`（LaLaPadGen2） | `y / n` | `shininet__iqs9151`（57 項目）の Web 設定公開と NVS 永続化 |
| `CONFIG_INPUT_IQS9151_LOG_LEVEL` | `INPUT_LOG_LEVEL` / `0` | `0..4` | ドライバログレベル |
| `CONFIG_INPUT_IQS9151_INIT_PRIORITY` | `80` | `整数` | ドライバ初期化優先度 |

> [!CAUTION]
> ZMK v0.4 標準の Input Listener は `INPUT_BTN_TOUCH` をマウス左クリックとして扱うため、`CONFIG_INPUT_IQS9151_REPORT_TOUCH=y` をそのまま有効化するとトラックパッドに触れている間ずっと左クリックが押された状態になります。タッチ中レイヤー切替や慣性停止などの用途で使う場合は、Input Processor で `INPUT_BTN_TOUCH` を消費または別コードへ変換してご利用ください。

### 2-2. IC レジスタ・ハードウェア固定値

> [!WARNING]
> 以下の項目はトラックパッド基板・電極特性に依存し起動時の IC 初期化（ATI）で使用されるため、通常は変更不要です。角度補正を行いたい場合は専用 Web UI の `ptr_rotation_deg` をご利用ください。

| Kconfig名 | 既定値 | 入力値 | 概要 |
| --- | --- | --- | --- |
| `CONFIG_INPUT_IQS9151_ROTATE_0` / `_90` / `_180` / `_270` | `ROTATE_0=y` | choice | IC 側の 90° 単位ハードウェア座標回転 |
| `CONFIG_INPUT_IQS9151_RESOLUTION_X` | `2457` | `0..4095` | X 解像度設定（`0x11E6`） |
| `CONFIG_INPUT_IQS9151_RESOLUTION_Y` | `3072` | `0..4095` | Y 解像度設定（`0x11E8`） |
| `CONFIG_INPUT_IQS9151_ATI_TARGETCOUNT` | `400` | `0..1000` | Trackpad ATI ターゲット（`0x119A`） |
| `CONFIG_INPUT_IQS9151_DYNAMIC_FILTER_BOTTOM_SPEED` | `30` | `0..2047` | Dynamic Filter Bottom Speed（`0x11EA`） |
| `CONFIG_INPUT_IQS9151_DYNAMIC_FILTER_TOP_SPEED` | `511` | `0..2047` | Dynamic Filter Top Speed（`0x11EC`） |
| `CONFIG_INPUT_IQS9151_DYNAMIC_FILTER_BOTTOM_BETA` | `20` | `0..255` | Dynamic Filter Bottom Beta（`0x11EE`） |
