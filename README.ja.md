# c4002-python

[![PyPI version](https://img.shields.io/pypi/v/c4002-python.svg)](https://pypi.org/project/c4002-python/)
[![Test & Lint](https://github.com/nobudev7/c4002-python/actions/workflows/test.yml/badge.svg)](https://github.com/nobudev7/c4002-python/actions/workflows/test.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)

[🇺🇸 English](README.md) | [🇯🇵 日本語](README.ja.md)

**DFRobot C4002 (SEN0691) 24GHz ミリ波モーション&静的プレゼンスモジュール**用の Python ドライバおよび CLI ツール。

堅牢な UART パケットフレーミング、リアルタイムテレメトリデコード（人の存在検出、距離、速度、移動方向、照度）、部屋の背景ノイズの自動キャリブレーション、および Raspberry Pi などの Linux システムにおけるオプションのデジタル OUT ピン監視機能を提供します。

---

> [!IMPORTANT]
> **免責事項**: 本ライブラリは独立したオープンソースプロジェクトです。DFRobot 社との提携、同社による保守や推奨を受けているものではありません。すべての製品名、ロゴ、ブランドは各所有者の商標または登録商標です。
>
> DFRobot 公式リポジトリ（[`DFRobot/DFRobot_C4002`](https://github.com/DFRobot/DFRobot_C4002)）の `python/raspberrypi/` 以下にも Raspberry Pi 向け Python コードが含まれていますが、パッケージング・ポータビリティ・API 設計が自身の用途により適しているため、引き続き `c4002-python` を独立して維持・保守しています。詳細な比較は [c4002-python を維持する理由](#c4002-python-を維持する理由) を参照してください。

---

![DFRobot C4002 mmWave Sensor](docs/images/c4002_sensor.jpeg)

## 特長

* **完全なテレメトリデコード**: C4002 センサーからの 32 バイトのバイナリ通知フレームを解析。
  * **静止存在検知（Static Presence）**: 静止している人（呼吸、着席など）を距離 (m) および信号強度（0〜100）とともに検知。
  * **動体トラッキング（Motion Tracking）**: 距離 (m)、速度 (m/s)、信号強度（0〜100）、および移動方向（接近: Approaching / 離脱: Away）を測定。
  * **環境照度（Ambient Light）**: 搭載された照度センサーの強度（Lux）をデコード。
  * **ゲートビットマスクと保持タイマー（Gate Bitmasks & Hold Timers）**: アクティブな検知ゲート番号と存在消失までのカウントダウン機能。
* **自動環境ノイズキャリブレーション**: 部屋の電波反射をサンプリングして背景ノイズ基準値を保存し、誤検知を防止する組み込みルーチン。
* **高信頼なチェックサム検証**: 16ビットパケットチェックサムを検証し、破損データを自動破棄。
* **ハードウェア非依存**: Raspberry Pi Zero W で動作確認済みですが、すべての Raspberry Pi および Linux、macOS、Windows 上の一般的な USB-UART TTL シリアル変換アダプタで動作するはずです。
* **オプションの GPIO 監視**: `RPi.GPIO` によるモジュールのデジタル OUT ピン監視をサポート（GPIO が利用できない環境では自動的にグレースフルフォールバック）。

---

## ハードウェア配線

C4002 は **3.6V 〜 5.5V** の電源、および **3.3V TTL UART ロジックレベル**で動作します。Raspberry Pi の 5V 電源ピンから直接給電できます。

<!-- ![Raspberry Pi 配線図](docs/images/wiring_diagram.png) -->
```
  Raspberry Pi GPIO ヘッダー                DFRobot C4002
 ┌─────────────────────────┐               ┌─────────────┐
 │ Pin 2  [5V]             ├───────────────┤ VIN         │
 │ Pin 6  [GND]            ├───────────────┤ GND         │
 │ Pin 8  [GPIO 14 / TXD]  ├───────────────┤ RX          │
 │ Pin 10 [GPIO 15 / RXD]  ├───────────────┤ TX          │
 │ Pin 11 [GPIO 17]        ├───────────────┤ OUT (opt)   │
 └─────────────────────────┘               └─────────────┘
```

### ピン配置表（Raspberry Pi 40ピンヘッダー）

| C4002 ピン | Raspberry Pi ピン | ヘッダーピン番号 | 説明 |
| :--- | :--- | :--- | :--- |
| **VIN** | 5V 電源 | Pin 2 または 4 | 電源供給 (3.6V 〜 5.5V) |
| **GND** | グランド | Pin 6, 9, または 14 | 共通グランド |
| **TX** | GPIO 15 (RXD0) | Pin 10 | センサー TX $\rightarrow$ Pi RXD |
| **RX** | GPIO 14 (TXD0) | Pin 8 | センサー RX $\leftarrow$ Pi TXD |
| **OUT** *(オプション)* | GPIO 17 | Pin 11 | デジタル存在インジケータ (HIGH = 検知) |


### Raspberry Pi シリアルポートの設定

ハードウェア UART を有効にし、シリアルログインコンソールを無効にする設定を行います:

1. `sudo raspi-config` を実行
2. **Interface Options** $\rightarrow$ **Serial Port** を選択
3. 「Would you like a login shell to be accessible over serial?」（シリアル接続でログインシェルを有効にしますか？） $\rightarrow$ **No** を選択
4. 「Would you like the serial port hardware to be enabled?」（シリアルポートハードウェアを有効にしますか？） $\rightarrow$ **Yes** を選択
5. Raspberry Pi を再起動: `sudo reboot`

プライマリシリアルポートは `/dev/serial0` として利用可能になります。

---

## インストール

### pip によるインストール（推奨）

[PyPI](https://pypi.org/project/c4002-python/) から最新リリースをインストールします:

```bash
# 標準インストール
pip install c4002-python

# Raspberry Pi GPIO サポート（オプション）を含む場合
pip install "c4002-python[gpio]"
```

### GitHub から直接インストール

GitHub から直接開発版をインストールする場合:

```bash
# 標準インストール
pip install git+https://github.com/nobudev7/c4002-python.git

# Raspberry Pi GPIO サポート（オプション）を含む場合
pip install "c4002-python[gpio] @ git+https://github.com/nobudev7/c4002-python.git"
```

### ソースコードからインストール（ローカル開発用）

```bash
git clone https://github.com/nobudev7/c4002-python.git
cd c4002-python
pip install -e .
```

Raspberry Pi GPIO サポート（オプション）を含める場合:

```bash
pip install -e ".[gpio]"
```

---

## クイックスタート

```python
import time
from c4002 import C4002Sensor, TargetState

# デフォルトのシリアルポートとオプションの GPIO 17 でセンサーを初期化
sensor = C4002Sensor(port="/dev/serial0", baudrate=115200, out_pin=17)
sensor.connect()

try:
    while True:
        data = sensor.read_packet()
        if data and not getattr(data, "is_calibrating", False):
            print(f"State: {data.target_state_name} | Light: {data.ambient_light_lux} Lux")
            if data.presence_detected:
                print(f"  Presence: {data.presence_distance_m} m (Energy: {data.presence_energy}/100)")
                if data.target_state == TargetState.MOTION:
                    print(f"  Motion: {data.motion_distance_m} m at {data.motion_speed_m_s} m/s ({data.motion_direction_name})")
        time.sleep(0.5)
except KeyboardInterrupt:
    sensor.close()
```

コンテキストマネージャとしての使用例:

```python
with C4002Sensor(port="/dev/serial0") as sensor:
    data = sensor.read_packet()
    if data:
        print("Presence:", data.presence_detected)
```

---

## オンボード LED 制御（消灯 / ステルスモード）

C4002 モジュールには 2 つのオンボード LED が搭載されています:
* **青色 RUN LED**: 動作 / 電源インジケータ（点滅または青色点灯）。
* **OUT LED**: 検知インジケータ（存在または動体を検知した際に点灯）。

UART 経由のソフトウェア制御で両方の LED を制御または完全に消灯できます:

```python
from c4002 import C4002Sensor, LedMode

with C4002Sensor(port="/dev/serial0") as sensor:
    # 両方の LED を消灯（ステルス / 寝室モード）
    sensor.turn_off_leds()

    # または各 LED を個別に制御:
    sensor.set_run_led(False)       # 青色 RUN LED を消灯
    sensor.set_out_led(False)       # 検知 OUT LED を消灯
    sensor.set_run_led(True)        # 青色 RUN LED を再点灯
    sensor.set_led(run_led=LedMode.OFF, out_led=LedMode.OFF)
```

サンプルスクリプトでは、`--led-off` フラグを指定して実行できます:

```bash
python3 examples/basic_monitor.py --led-off
python3 examples/minute_aggregator.py --led-off
```

> [!NOTE]
> センサーの検知しきい値と同様に、LED の状態はレーダーモジュール上の揮発性メモリに保存されます。センサーの電源が再投入された場合（電源の抜き差しや Raspberry Pi の再起動時など）、モジュールはハードウェアのデフォルト状態（RUN LED 点灯）に戻ります。消灯状態を維持したい場合は、スクリプトやデーモンの起動時に `turn_off_leds()` を呼び出してください。

---

## 環境背景ノイズのキャリブレーション

24GHz レーダー波は微細な動きを検知するため、反射物（金属製家具、扇風機、揺れるカーテンなど）によって無人の部屋でも誤検知が発生することがあります。

本センサーには自動背景ノイズキャリブレーション機能が組み込まれています:

```bash
python3 examples/auto_calibrate.py
```

1. スクリプトを実行します。
2. 10 秒以内に部屋から退出します。
3. センサーが静的な背景反射をサンプリングし動的ノイズしきい値を保存する間、30 秒間部屋を無人の状態に保ちます。

---

## 1分間隔の時系列データロギング（集計）

一時的な移動（例: 誰かが 10 秒間部屋を通り抜けた場合など）を見逃さずに、グラフ描画用の CSV ファイルへ存在データを記録する場合:

```bash
python3 examples/minute_aggregator.py --output presence_1min_timeseries.csv
```

* センサーテレメトリを 1 Hz で継続的にサンプリングし、1 分単位の行に集計します。
* グラフ作成に適したメトリクスを生成します:
  * `occupancy_pct`: 該当する 1 分間における在室率（`0.0% 〜 100.0%`）。
  * `avg_distance_m`: 平均存在距離（存在検知がアクティブな間のみ算出）。
  * `max_motion_energy`: その時間枠内で記録された最大移動エネルギー（`0 〜 100`）。
  * `avg_light_lux`: 平均環境照度。

---

## テレメトリデータリファレンス

`sensor.read_packet()` は以下の属性を持つ `TelemetryData` オブジェクトを返します:

| 属性 | 型 | 単位 / 範囲 | 説明 |
| :--- | :--- | :--- | :--- |
| `target_state` | `TargetState` | Enum (`0`, `1`, `2`) | `NO_TARGET`, `STATIC_PRESENCE`, または `MOTION` |
| `target_state_name` | `str` | 文字列 | 人間が判読可能な状態名 |
| `presence_detected` | `bool` | `True` / `False` | 存在または動体を検知している場合は `True` |
| `ambient_light_lux` | `float` | Lux (0.0 〜 6553.5) | オンボード照度センサーの照度値（注: 0.0〜6553.5 は Python/プロトコル上の値の範囲であり、実際のセンサー感度範囲は約 0〜50 Lux です） |
| `presence_distance_m` | `float` | メートル | 静止存在ターゲットまでの距離 |
| `presence_energy` | `int` | `0` 〜 `100` | 静止ターゲットの反射信号強度 |
| `presence_countdown_s` | `int` | 秒 | 存在フラグがクリアされるまでの遅延カウントダウン |
| `motion_distance_m` | `float` | メートル | 移動ターゲットまでの距離 |
| `motion_speed_m_s` | `float` | m/s | 移動ターゲットの視線方向速度（Radial Speed） |
| `motion_energy` | `int` | `0` 〜 `100` | 移動ターゲットの反射信号強度 |
| `motion_direction` | `MotionDirection` | Enum (`0`, `1`, `2`) | `AWAY`（離脱）, `NO_DIRECTION`（方向なし）, または `APPROACHING`（接近） |
| `gate_bitmask` | `int` | ビットマスク | アクティブな距離ゲートを表すビットフラグ |

---

## 単体テストの実行

記録済みの生テレメトリパケットを使用するため、実際のハードウェアが接続されていなくても単体テストを実行できます:

```bash
# 標準の Python unittest を使用する場合
PYTHONPATH=src python3 -m unittest discover -s tests -p "test_*.py"

# または pytest を使用する場合（インストールされている場合）
PYTHONPATH=src pytest -v tests/
```

---

## c4002-python を維持する理由

DFRobot 公式の [`DFRobot_C4002`](https://github.com/DFRobot/DFRobot_C4002) リポジトリは主に Arduino/C++ 向けであり、`python/raspberrypi/` 以下に Raspberry Pi 用の単体 Python スクリプトも同梱しています。公式リポジトリは低レベルな設定コマンドの網羅性が高い一方、`c4002-python` は再現性の高い Python 3 運用（PyPI / `pip` 配布、ポート指定の柔軟性、`RPi.GPIO` の任意化、ブロッキング UART フレーミング、型付き `dataclass`、CI テスト）を重視した独立ライブラリとして維持しています。

### 機能・品質の比較

| 比較項目 | `c4002-python` (`v0.2.0`) | `DFRobot/DFRobot_C4002` (`v1.0.1`, `python/raspberrypi/`) | 推奨・補足 |
| :--- | :--- | :--- | :--- |
| **配布・パッケージング** | **PyPI** 公開（`pip install c4002-python`）、`pyproject.toml`（`hatchling`）、オプションの `[gpio]` / `[dev]` extra | PyPI 未公開、`pyproject.toml` / `setup.py` / `requirements.txt` なし（手動コピー + `sys.path.append`） | `c4002-python` — 標準的な `pip` / venv 運用に好適 |
| **通信インターフェース** | UART（`port` 指定可能、デフォルト `/dev/serial0`）+ 任意のデジタル `OUT` ピン *(I2C なし: ハードウェアは UART + OUT のみ)* | UART（`/dev/ttyAMA0` 固定）+ 任意のデジタル `OUT` ピン（`OUT_PIN_MODE1/2/3`）*(I2C なし)* | ポート柔軟性は `c4002-python`、`OUT` モード補助は `DFRobot_C4002` |
| **対応ハードウェア**[^1] | Raspberry Pi Zero W / 3 / 4 / 5、USB-UART TTL 変換アダプタ | Raspberry Pi 3 は「Work Well」、Pi 2・Pi 4 は「Untested」表記 | `c4002-python` — 幅広いハードウェアで利用可能 |
| **対応 OS**[^2] | Linux、macOS、Windows（USB-UART 経由、`RPi.GPIO` は任意） | `RPi.GPIO` が利用可能な Raspberry Pi OS | `c4002-python` — クロスプラットフォーム・CI 環境に好適 |
| **Python バージョン**[^3] | Python 3.8 / 3.9 / 3.10 / 3.11 / 3.12（CI テスト済・型ヒント付き） | Python 2 は「Work Well」、Python 3 は「Untested」表記 | `c4002-python` — モダンな Python 3 で検証済み |
| **UART フレーミングと同期** | バイト単位のヘッダ同期（`FA F5 AA A5`）、長さ検証（`14..128`）、16bit LE チェックサム | 8 バイト固定長読み取り（`read_reg(0, 8)`）、バイト単位の再同期なし | `c4002-python` — ストリームずれに強い |
| **CPU・I/O 効率** | `timeout` 付きブロッキング `pyserial` `read()`（待機時 CPU 負荷ほぼ 0%） | `inWaiting()` をスリープなしで 0.1 秒ポーリング | `c4002-python` — Pi Zero 等での待機時 CPU 負荷を抑制 |
| **API 設計・リソース管理** | 型付き `@dataclass`（`TelemetryData`, `CalibrationStatus`）、`IntEnum`、`with` コンテキストマネージャ、`close()` + `GPIO.cleanup()`、オフライン `parse_packet()` | ステートフルな `ctypes.Structure` + クラス属性 `_detect_result`、1 パケットあたり複数の getter 呼び出し、`close()` / `with` なし | `c4002-python` — インスタンス分離と Pythonic な API |
| **プロトコルコマンド網羅性** | 公開メソッド 14 個（テレメトリ、キャリブレーション、報告周期、検知範囲、消失遅延、LED 制御） | 公開メソッド 29 個（`factory_reset`、`restart`、`set_baudrate`、ゲートしきい値、感度グループ、各種設定読み出し等を網羅） | `DFRobot_C4002` — 低レベル設定コマンドが充実 |
| **書き込み応答の検証** | Fire-and-forget（`_send_frame()` は `None` を返却） | 応答フレームを読み取り `True` / `False` を返却 | `DFRobot_C4002` — 応答確認あり *(通知ストリームとの競合には注意)* |
| **テスト・Lint・CI** | 実機取得 32 バイトフレームを含むオフライン単体テスト、Ruff Lint、GitHub Actions（Python 3.8–3.12） | 単体テスト・Lint・CI なし | `c4002-python` — 回帰検知と品質管理が可能 |
| **サンプル・ドキュメント** | `argparse` 対応スクリプト 3 本（`basic_monitor.py`, `auto_calibrate.py`, `minute_aggregator.py`）、英語・日本語 README | Arduino 風 `setup()`/`loop()` サンプル 5 本、`python/raspberrypi/` 内に英語・中国語 README | CLI オプション・集計用途は `c4002-python`、設定例は `DFRobot_C4002` |
| **ライセンス** | MIT | MIT | 同等 |

[^1]: `DFRobot_C4002.__init__(self, baud)` はシリアルポートが `/dev/ttyAMA0` に固定されており `port` 引数がありません。Bluetooth が有効な標準設定の Raspberry Pi Zero W / 3 / 4 では `/dev/ttyAMA0` が Bluetooth に割り当てられ、GPIO UART は `/dev/serial0`（`/dev/ttyS0`）となります。また、USB-UART 変換アダプタ（`/dev/ttyUSB0`, `/dev/cu.*`, `COM*`）もソース変更なしでは指定できません。
[^2]: `DFRobot_C4002.py` はファイル先頭で無条件に `import RPi.GPIO as GPIO` を実行するため、デジタル `OUT` ピンを使わない場合（`outpin=255`）でも、macOS・Windows・x86 Linux・CI 環境や `rpi-lgpio` のない Raspberry Pi 5 ではインポート時または実行時エラーになります。
[^3]: `DFRobot/DFRobot_C4002/python/raspberrypi/README.md` の互換性表では Python 2 が「Work Well」、Python 3 が「Untested」と記載されており、型アノテーションも付与されていません。

*公式 Python 実装に関する AI 支援コードレビューの補足メモについては、本ドキュメント末尾の [DFRobot 公式ライブラリの潜在的な懸念点に関するメモ](#dfrobot-公式ライブラリの潜在的な懸念点に関するメモ) を参照してください。*

---

## 今後の改善予定

日常的な監視・キャリブレーション用途は現状でもカバーしていますが、今後のリリースに向けて以下の改善を予定しています:

* **プロトコルコマンドの拡充**: `src/c4002/constants.py` に定義済みの未実装 `CMD_*` 定数（`factory_reset`、`restart`、`get_version`、`set_light_threshold`、`config_out_mode`、距離ゲート設定／しきい値、解像度モード、各種設定読み出し等）のメソッド追加。
* **書き込み ACK 検証のオプション対応**: 設定書き込み時に `FRAME_TYPE_WRITE_RESPOND` を待機・検証できるようにし、未接続時の書き込み呼び出しを明示的に通知。
* **非推奨 `pyserial` メソッドの置き換え**: `connect()` および `_send_frame()` 内の `ser.flushInput()` を `ser.reset_input_buffer()` に更新。
* **パケット読み取りの累積タイムアウト**: `read_packet()` 全体で `self.timeout` を一貫して適用（ヘッダ同期ループのみに限定しない）。
* **検知範囲の引数バリデーション**: `set_detect_range()` で `closest_cm <= farthest_cm` を検証。
* **CLI エントリーポイントの提供**: `pyproject.toml` に `[project.scripts]` を定義し、`pip install c4002-python` 後すぐに監視・キャリブレーション・集計ツールを実行可能にする。
* **単体テストの拡充**: `read_packet()` のストリーム再同期・タイムアウト挙動や、LED 制御以外の書き込みコマンドのテストを追加。

---

## 参考資料・ドキュメント

* [DFRobot C4002 製品 Wiki (SEN0691)](https://wiki.dfrobot.com/sen0691)
* [DFRobot 公式 C4002 リポジトリ (Arduino & Raspberry Pi)](https://github.com/DFRobot/DFRobot_C4002)

---

## ライセンス

本プロジェクトは [MIT License](LICENSE) の下で公開されています。

---

## DFRobot 公式ライブラリの潜在的な懸念点に関するメモ

> [!NOTE]
> 以下は、[`DFRobot/DFRobot_C4002`](https://github.com/DFRobot/DFRobot_C4002)（`python/raspberrypi/DFRobot_C4002.py`、**`v1.0.1`・2026 年 12 月時点**）を C++ リファレンス実装（`src/DFRobot_C4002.cpp`）と照合して行った **AI 支援による静的コードレビューの観察メモ** です。あくまで参考情報として記録したものであり、以降のコミットや新リリースでは挙動が変更・解消されている可能性があります。

* **感度グループ設定のエンコード（`set_sensitivity`・784 行目）**: しきい値グループ定数（`0`〜`3`）に対して `sensitivity >> 8 & 0xFF` と 8 ビット右シフトしており、どのグループを指定しても `0x00` が送信されるように見えます（`src/DFRobot_C4002.cpp` では `(uint8_t)sensitivity` をそのまま送信）。
* **照度しきい値の単位スケーリング（`get_light_thresh`・827 行目）**: `set_light_thresh()` では 10 倍して送信し C++ の `getLightThresh()` では `0.1` 倍して返していますが、Python 側では `0.1` 倍せず 16 ビット整数がそのまま返却されています。
* **バージョン文字列の読み取り長（`get_version_info`・670–671 行目）**: C++ の `getVersioninfo()` では `dataLen - 4` バイトを読み取っていますが、Python 側では `data_len` 分ループしているため、末尾にチェックサムやパディング等の余分な 4 バイトが混入する可能性があります。
* **`ConfigParams` の LED 属性名の不一致（`ConfigParams` 77 行目 / `get_all_config_params` 892 行目）**: `ctypes.Structure` 上のフィールド名は `cur_led_status` ですが、`get_all_config_params()` では動的属性 `params.cur_led_state` に代入しており、`cur_led_status` フィールド自体は初期値 `0` のままとなります。
* **フレーミング同期と短尺読み取り（`recv_pack`・1106–1113 行目）**: 固定 8 バイト単位で読み取り、バイト単位のヘッダ（`FA F5 AA A5`）再同期を行わないため、1 バイトでもずれると以降の同期が取れなくなります。また、8 バイト未満の部分読み取り時に `IndexError` が発生する可能性や、`packlen < 8` の境界チェック不足が見られます。
* **ビジーウェイトによるポーリング（`read_reg`・1175–1183 行目）**: スリープなしで 0.1 秒間 `ser.inWaiting()` を繰り返し呼び出すループになっており、Raspberry Pi Zero W のような省電力ボードでは待機中に CPU 使用率が高くなりやすい構造です。
* **クラス属性による状態共有（176–180 行目）**: `_detect_result = DetectResultStruct()` がインスタンスではなくクラス属性として定義されているため、同一プロセス内で複数の `DFRobot_C4002` インスタンスを使うと状態が共有されます。
* **その他の細かな観察点**: `set_gate_thresh()`（476 行目）に未使用のローカル変数 `gate_indux = 0x04` があり、整数比較に `is` が使われている箇所（364・472 行目）があります。また、`examples/get_all_results/get_all_results.py`（117 行目）では `if c4002.set_target_disappear_delay:` とメソッド呼び出しの `()` が抜けており、`check_sum()`（1160 行目）では `get_check_sum()` と異なり `& 0xFFFF` が省略されています（短いフレームでは実害なし）。
