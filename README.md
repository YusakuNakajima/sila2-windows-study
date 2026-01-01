# SiLA 2 Windows 開発ガイド (Python & UniteLabs App 編)

本ガイドは、Windows環境において SiLA 2 サーバーを構築し、推奨されるプリビルド・アプリケーションを用いてリアルタイムデータ（Observable Property）を観測するための手順書です。

## 1. 環境情報

* **OS**: Windows 10/11 (PowerShell 環境)
* **Python**: 3.12+ (パッケージ管理には `uv` を推奨)
* **SiLA 2 ライブラリ**: `sila2==0.14.0`
* **クライアント**: [UniteLabs GroundControl (App)](https://www.google.com/search?q=https://unitelabs.ch/software/groundcontrol)

## 2. クライアント（ブラウザ）のインストール

インストーラーを使用して、GUI環境を整えます。

1. **ダウンロード**: [UniteLabs 公式のリリースページ](https://www.google.com/search?q=https://unitelabs.ch/software/groundcontrol)等から、プラットフォームに合わせたインストーラーを取得します。
* **Windows (x64)**: `Download MSI` を選択してインストールします。


2. **起動**: インストール後、アプリケーションを起動します。
3. **自動検出 (Discovery)**: サーバーが同一ネットワーク内で起動していれば、Dashboard に自動的に表示されます。

## 3. 実装の重要ルール (Observable Property)

SiLA Python (0.14.0) の仕様では、連続的な数値を配信する際、`yield` ではなく **Queue へのプッシュ方式** を採用します。

### 実装のポイント

* **threading**: 通信を妨げないよう、計測処理は別スレッド（`threading.Thread`）で実行します。
* **update_ メソッド**: `SimpleSensorBase` クラスが持つ `update_CurrentValue` を呼び出すことで、クライアントへ即座に値をプッシュします。

#### 実装例 (`simple_sensor_impl.py`)

```python
import threading
import time
import random
from typing import Optional
from sila2.server import MetadataDict
from ..generated.simplesensor import SimpleSensorBase, Calibrate_Responses

class SimpleSensorImpl(SimpleSensorBase):
    def __init__(self, parent_server: Server):
        super().__init__(parent_server=parent_server)
        print("--- SimpleSensorImpl Loaded (Queue Mode) ---", flush=True)
        # バックグラウンド計測スレッドの開始
        threading.Thread(target=self._run_sensor, daemon=True).start()

    def _run_sensor(self):
        """センサー値を生成し、SiLAのQueueへ流し込むループ"""
        while True:
            # 実際のデータ取得ロジック (例: sin波 + ノイズ)
            val = 20.0 + random.uniform(-1, 1)
            # 内部 Queue に値を詰め込む
            self.update_CurrentValue(float(val))
            time.sleep(0.1)  # 10Hz更新

    def Calibrate(self, *, metadata: MetadataDict) -> Calibrate_Responses:
        print("Command: Calibrate called", flush=True)
        return Calibrate_Responses(Status="Calibration Successful")

```

## 4. 実行コマンド

Windowsにおける Python のログ遅延と暗号化エラーを回避するため、以下のフラグを付与して起動します。

```powershell
# -u: ログをリアルタイム出力 / --insecure: 暗号化オフ
uv run python -u -m hello_server --insecure --port 50051

```

## 5. 運用・接続の注意点

* **Discovery**: サーバーを `--insecure` で起動していれば、アプリが自動で見つけ出します。
* **ポート競合**: `RuntimeError: Failed to bind` が出た場合は、以前のプロセスを `taskkill` するか、ポート番号（例: `--port 50052`）を変更してください。
* **証明書**: アプリで手動追加する場合は、`Root Certificate` 欄は**必ず空欄**のまま進めてください。
