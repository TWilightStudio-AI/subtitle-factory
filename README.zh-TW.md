[English](README.md) | 繁體中文

# subtitle-factory

## 推廣重點 ／ Why & Highlights

> **影片加逐字稿，一行指令燒好字幕還附驗收圖。**<br>
> **From video plus transcript to checked, burned-in subtitles in one command.**

字型缺字變方框，ffmpeg 照樣回報成功。<br>
A missing glyph renders as a box and ffmpeg still reports success.

- **QA 總覽圖，親眼確認**<br>QA contact sheet so you actually see the result
- **過短字幕過濾並列清單**<br>Unreadably short cues filtered and listed
- **中日韓備用樣式；燒錄或內嵌皆可**<br>CJK fallback style; burn or embed

## 快速上手

```bash
git clone https://github.com/TWilightStudio-AI/subtitle-factory.git
cd subtitle-factory
python subtitle_factory.py --input input.mp4 --transcript-json transcript.json --burn
```

需要 Python 3.10+ 與 `ffmpeg`（燒錄需含 libass）。

---

## 完整說明

影片或音訊檔的一行指令字幕流程：抽音訊、取得或讀入逐字稿、丟掉短到看不清的句子、產生含中日韓備用樣式的 ASS 字幕、選擇性燒錄或內嵌，並寫出 QA 抽格與驗證報告。

## 做什麼／為什麼

幫成片上字幕是一連串小的 ffmpeg 呼叫與格式轉換，失敗方式都很無聊：只有一秒、沒人讀得完的字幕；字型缺字而變成方框的韓文字；默默什麼都沒產出的燒錄。本工具把整條鏈跑一次，並寫下每一步做了什麼。

依序的階段，每一步在報告記 `ok`、附理由的 `skipped` 或錯誤：

1. **抽音訊**——用 ffmpeg 取 16 kHz 單聲道 WAV。
2. **轉寫**——只有加 `--run-transcribe`、且透過你提供的外部 CLI（見下）才做，否則跳過。
3. **載入逐字稿**——來自 `--transcript-json`、`--transcript-text`、轉寫階段或 `--placeholder-text`。
4. **過濾片段**——依長度（規則見下）。
5. **翻譯**——只有加 `--translate`。可插拔；沒給 `--translator-command` 時寫一個空殼並原文照抄。
6. **產生 ASS**——主樣式，加上給另一個中日韓字型的備用樣式。
7. **燒錄／內嵌**——`--burn` 硬燒進畫面；`--embed` 加軟字幕軌。
8. **QA**——沿整段時長抽靜態影格並拼總覽圖，讓你親眼看到字幕，而不是相信它在。

### 片段過濾規則

| 長度 | 結果 |
| --- | --- |
| ≥ 10 秒 | 保留 |
| 5–10 秒 | 保留 |
| 3–5 秒 | 文字有實質內容才保留 |
| < 3 秒 | 丟掉，除非加 `--keep-short` |

「有實質內容」是保守的文字啟發式：拉丁詞夠多、中日韓字元夠多，或正規化後長度夠。丟掉的全部寫進 `segments.dropped.json`，不會默默消失。

## 環境需求

- Python 3.10 以上，只用標準函式庫。
- `PATH` 上的 `ffmpeg`，所有媒體階段都呼叫它。
- **燒錄**時：`--font` 與 `--fallback-font` 指定的字型必須裝在機器上，因為 libass 燒錄時按名稱找字型。預設是 `Noto Sans CJK TC` 與 `Noto Sans CJK KR`。缺字型不會讓燒錄失敗——只會什麼都沒畫或畫出方框，請看 QA 總覽圖。
- 僅**轉寫**需要：外部轉寫 CLI 與它需要的憑證。

### 轉寫 CLI 不附在倉庫裡

`--run-transcribe` 呼叫另一支程式。**本倉庫不附**，因為原本搭配的是另一個套件裡的第三方 Apache-2.0 程式。用 `--transcribe-cli` 或環境變數 `TRANSCRIBE_CLI` 指向你自己的。

你指定的程式會這樣被呼叫：

```
<python> <transcribe-cli> <audio.wav> --model <model> --response-format <text|json|diarized_json> --out-dir <dir> [--language <lang>]
```

`text` 格式預期結果在 `<dir>/<audio-stem>.transcript.txt`，其他在 `<dir>/<audio-stem>.transcript.json`。事後檔案不存在時，該階段記為沒有產出，流程繼續。

**用本工具完全不需要它。** `--transcript-json` 接受任何來源的時間軸逐字稿——faster-whisper、whisper.cpp、廠商 API、手寫檔——而且那本來就是正式時間軸的更好做法。

## 安裝

```
git clone https://github.com/TWilightStudio-AI/subtitle-factory.git
cd subtitle-factory
python subtitle_factory.py --help
```

## 用法

用現成的時間軸逐字稿：

```powershell
python subtitle_factory.py --input input.mp4 --transcript-json transcript.json
```

用 SRT 或純文字逐字稿：

```powershell
python subtitle_factory.py --input input.mp4 --transcript-text transcript.srt
```

接受的 JSON 形狀：

- `[{"start": 0.0, "end": 6.2, "text": "..."}]`
- `{"segments": [...]}`
- `{"utterances": [...]}`
- `{"text": "..."}`——無時間的後備格式，變成一條跨整個檔案的字幕

完全沒有逐字稿的試跑，用來檢查抽音訊、備用字型與 QA 總覽：

```powershell
python subtitle_factory.py --input input.mp4 --placeholder-text "first cue|second cue|third cue"
```

燒錄或內嵌：

```powershell
python subtitle_factory.py --input input.mp4 --transcript-json transcript.json --burn
python subtitle_factory.py --input input.mp4 --transcript-json transcript.json --embed
```

即時轉寫（需自備 CLI）：

```powershell
$env:TRANSCRIBE_CLI = "C:\path\to\your_transcriber.py"
python subtitle_factory.py --input input.mp4 --language zh --run-transcribe
```

用你自己的翻譯器翻譯：

```powershell
python subtitle_factory.py `
  --input input.mp4 `
  --transcript-json transcript.json `
  --translate `
  --target-language ko `
  --translator-command "python translate_segments.py --in {input} --out {output} --lang {language}"
```

你的指令會收到 `{input}`（JSON 片段清單）、`{output}`（翻譯後 JSON 應寫到哪）與 `{language}`。

### 常用參數

| 參數 | 預設 | 意思 |
| --- | --- | --- |
| `--input` | 必填 | 影片或音訊檔。 |
| `--out-dir` | `<repo>/output` | 工作資料夾的上層。可用 `SUBTITLE_FACTORY_OUT` 覆寫。 |
| `--job-name` | 輸入檔名＋時間戳 | 固定工作資料夾名稱。 |
| `--keep-short` | 關 | 保留 3 秒以下片段。 |
| `--font`／`--fallback-font` | `Noto Sans CJK TC`／`Noto Sans CJK KR` | ASS 樣式字型。 |
| `--font-size` | 依影片高度推算 | 覆寫計算出的大小。 |
| `--skip-qa`／`--qa-frames N` | 關／`6` | 跳過 QA，或限制抽格張數。 |
| `--language` | — | 傳給轉寫的提示並記入報告。 |

## 輸出

每次執行一個工作資料夾：

| 檔案 | 內容 |
| --- | --- |
| `audio_16k_mono.wav` | 抽出的音訊。 |
| `segments.filtered.json` | 通過過濾的字幕。 |
| `segments.dropped.json` | 沒通過的與原因。 |
| `subtitles.ass` | 主樣式與中日韓備用樣式，依影片解析度設定大小。 |
| `video.burned.mp4` | 僅 `--burn`。 |
| `video.embedded.mp4` | 僅 `--embed`。 |
| `qa/frames/*.jpg` | 沿時長抽的影格（含字幕）。 |
| `qa/contact_sheet.jpg` | 上述影格拼成一張。 |
| `validation_report.json`／`.md` | 每個階段、狀態與所有輸出路徑。 |

## 已知限制

- **燒錄無法自我驗證。** libass 缺字時畫空白或方框，ffmpeg 仍回 `0`。QA 總覽圖就是為此存在——請看它。
- **沒有時間的純文字逐字稿會變成一條跨整檔的字幕。** 請用帶時間的 JSON，或保留時間碼的 SRT 格式文字。
- **翻譯階段是掛勾，不是翻譯器。** 沒有 `--translator-command` 就照抄原文並在報告註明。
- **3–5 秒的「實質內容」判斷是啟發式**，針對中英混排調整，偶爾會丟掉你想留的短句。
- **ASS 樣式除字型、大小與備用樣式外是固定的**：位置、外框、陰影與邊距依影片高度計算，沒有開放參數。
- **備用樣式是樣式，不是逐字後備。** 這裡的 ASS 沒有自動逐字字型替換；混用文字系統的一條字幕仍用同一字型渲染。
- **全部靠呼叫 ffmpeg**，所以沒有 libass 的版本不能燒錄，缺編碼器的版本不能內嵌。
- **沒有測試。**

## 授權

MIT，見 [LICENSE](LICENSE)。
