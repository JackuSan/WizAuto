# WizAuto 模組化結構

## 檔案說明

| 檔案 | 職責 |
|------|------|
| `constants.py` | 純常數：套件名、座標、image_files、初始 list |
| `state.py` | 執行期可變狀態（paused、run_count、stop_event、preloaded_images…） |
| `core.py` | ADB / 截圖 / 找圖 / 點擊 / 戰鬥 / 開箱 / 地圖輔助 |
| `farm.py` | 所有 Farm_* 周回腳本 |
| `gui.py` | AutomationGUI 與日誌 UI |
| `main.pyw` | 程式入口（請執行此檔） |

## 執行方式

```bash
# 開發
python main.pyw

# 打包
pyinstaller --noconfirm --onefile --windowed ^
  --add-data "platform-tools;platform-tools" ^
  --add-data "images;images" ^
  --name="WizAuto.v4.3.9" "main.pyw"
```

請保持以下目錄與 `main.pyw` 同層：

```
WizAuto/
  main.pyw
  constants.py
  state.py
  core.py
  farm.py
  gui.py
  images/
  platform-tools/
  wiz.lnk          # 可選，模擬器捷徑
```

## 跨模組狀態用法

```python
import state
state.paused = True
state.run_count += 1
state.stop_event.set()
```

不要寫 `from state import paused` 再賦值（會改到副本）。

## 注意

- 拆檔後請先在測試腳本跑一輪，確認暫停/中斷/找圖正常。
- `battle_skill` 新格式：`battle_skill([(x, y, "備註"), ...])`
