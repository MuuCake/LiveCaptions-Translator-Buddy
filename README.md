<div align="center">

# LiveCaptions Translator Buddy

**Follow live captions with Wakaba Mutsumi. Save either language or both as TXT.**  
讓小木陪你看雙語字幕，自由選擇要儲存的語言。

[![Latest release](https://img.shields.io/github/v/release/MuuCake/LiveCaptions-Translator-Buddy?label=Download&color=429872)](https://github.com/MuuCake/LiveCaptions-Translator-Buddy/releases/latest)
![Windows 11 x64](https://img.shields.io/badge/Windows_11-x64-3277B5)
![12 UI languages](https://img.shields.io/badge/UI-12_languages-8369A3)

<img src="assets/captions.gif" width="760" alt="Wakaba Mutsumi beside Korean captions with Traditional Chinese translations in a mint bubble">

### [Download for Windows x64 · 下載最新版](https://github.com/MuuCake/LiveCaptions-Translator-Buddy/releases/latest)

Windows 11 Live Captions · No Python required  
需使用 Windows 11 即時字幕，無須安裝 Python

</div>

## Quick start · 快速開始

| English | 繁體中文 |
| --- | --- |
| **1.** Under **Assets**, download and extract the full **Windows x64 ZIP**. | 在發行頁下載 **Windows x64 ZIP**，完整解壓縮。 |
| **2.** Run the **LiveCaption** EXE. Keep `_internal` beside it. | 執行 **LiveCaption** 開頭的程式，保留同一層的 `_internal` 資料夾。 |
| **3.** Click Wakaba, choose **System Audio** or **Microphone**, then **Start Recording**. | 點一下小木，選擇「系統音訊」或「麥克風」，再按「開始轉錄」。 |

**Next time** · Use **Quick start** to record with your last audio source.  
下次按「快速轉錄」，就能沿用上次的音源。

## Caption Buddy · 字幕助手

<table>
<tr>
<td width="46%" align="center" valign="top">
<strong>Controls · 轉錄設定</strong><br><br>
<a href="assets/controls.gif"><img src="assets/controls.gif" width="340" alt="Choosing System Audio, enabling live translation and TXT timestamps, then selecting Both and starting a recording"></a>
</td>
<td width="54%" align="center" valign="top">
<strong>Live subtitles · 即時字幕</strong><br><br>
<a href="assets/bubble.gif"><img src="assets/bubble.gif" width="348" alt="A translation replaces the waiting dots in the same dark subtitle bubble"></a>
<br><br><strong>Drag &amp; pause · 停住就落地</strong><br><br>
<a href="assets/pickup.gif"><img src="assets/pickup.gif" width="300" alt="Wakaba hangs from the pointer, drops when it stops moving and stands up again"></a>
</td>
</tr>
</table>

- **Live translation** · Turn on Google Translate and choose a target language. The translation appears in the same bubble.
- **Bubble view &amp; Save as** · Show both languages on screen and save only the translation, or choose any other combination.  
  氣泡顯示與 TXT 儲存可分開設定，例如畫面看雙語，檔案只留譯文。
- **Subtitle files** · Search by date, filename or text. Double-click a result to locate it in File Explorer.  
  新使用者的 TXT 預設儲存在桌面。雙擊「字幕檔案」中的項目，即可開啟所在資料夾。

<sub>Demos use sample captions and staged interactions. 點選動圖可放大查看。</sub>

## Appearance · 外觀

The menu follows your Windows theme. 介面會跟隨 Windows 切換深淺色。

<table>
<tr>
<td align="center" width="50%"><strong>Mint · 晨間薄荷</strong><br><br><img src="assets/menu-light.png" width="270" alt="Caption Buddy menu in the light mint theme"></td>
<td align="center" width="50%"><strong>Forest · 夜間森林</strong><br><br><img src="assets/menu-dark.png" width="270" alt="Caption Buddy menu in the dark forest theme"></td>
</tr>
</table>

<details>
<summary><strong>12 interface languages · 介面語言</strong></summary>

English (default) · 한국어 · 简体中文 · 繁體中文 · 日本語 · Español · Português (Brasil) · Bahasa Indonesia · Deutsch · Türkçe · Français · Русский

Change the interface language in the main menu. Choose your spoken language in Windows Live Captions and your translation language in Caption Buddy.

切換介面語言不會改變辨識語言或翻譯目標。

</details>

<details>
<summary><strong>Requirements &amp; privacy · 系統需求與隱私</strong></summary>

- Windows 11 x64 with **Windows Live Captions** is required. On first use, finish setting up the recognition language in Windows.
- Online translation sends caption text to **Google Translate**. It requires internet access and no API key. Leave **Live translation** off to transcribe without sending text for translation.
- The EXE is unsigned. Windows may warn about or block it. Download from the [official Releases page](https://github.com/MuuCake/LiveCaptions-Translator-Buddy/releases) and verify the ZIP checksum when available.

首次使用請先完成 Windows 即時字幕的語言設定。開啟線上翻譯後，字幕文字會傳送至 Google 翻譯。程式尚未簽章，Windows 可能顯示警告或阻擋執行。

</details>

<details>
<summary><strong>Credits &amp; license · 致謝與授權</strong></summary>

Built by [MuuCake](https://github.com/MuuCake) with Python, PySide6/Qt and Windows Live Captions.

Wakaba Mutsumi is a character from *BanG Dream! Ave Mujica*. This unofficial fan project is not affiliated with Microsoft, Google or the rights holders of *BanG Dream! Ave Mujica*.

The [MIT License](LICENSE) covers the publicly available source files in this repository. The current Windows release is distributed as a compiled application. Its full source is not included. Third-party libraries, artwork, characters and trademarks remain subject to their respective rights and licenses.

</details>

<div align="center">

ฅ^•ﻌ•^ฅ　Made with ♡ by <a href="https://github.com/MuuCake">MuuCake</a>

</div>
