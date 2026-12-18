# WaveAmp — クラシック音楽プレイヤー

90年代後半〜2000年代初頭のクラシックなオーディオプレイヤーの操作感を、純 Go + Win32 API で現代の Windows に蘇らせた軽量ネイティブ音楽プレイヤーです。

![WaveAmp スクリーンショット](image.png)

## 主な機能

- **4ウィンドウのクラシック・ドッキング構成**
  - メインプレイヤー / 10バンド・イコライザ（`Alt+G`） / プレイリスト（`Alt+E`） / Plasma & Scope ビジュアライザ（`Ctrl+K`）
  - ウィンドウのスナップ＆整列（Dock）や、表示倍率（1x / 1.5x / 2x / 3x）切り替えに対応。
- **主要オーディオ形式に対応＋内蔵デモ曲**
  - MP3 / WAV / FLAC / M4A の再生に対応（ファイルやフォルダの追加、ID3 タグ情報表示 `Alt+3`）。
  - すぐに音とビジュアライザを試せる内蔵デモ曲（5曲）を搭載。
- **5種類のレトロスキン**
  - `Retro Classic 2.x` / `Silver Chrome` / `Cyber Neon (Blue)` / `Amber Hi-Fi (Vintage)` / `Matrix CRT (Phosphor)`
- **実用機能**
  - シャッフル・リピート再生、音量・バランス調整、常に最前面表示（Always on Top）。

## ダウンロード・使い方

1. [Releases](https://github.com/meganeai-studio/waveamp-gui/releases) から `waveamp.zip` をダウンロードして解凍します。
2. 中の `waveamp.exe` を起動してご利用ください（外部ランタイム不要・完全オフライン動作）。

## 動作環境

- **対応 OS**: Windows 10 / 11（64bit）
