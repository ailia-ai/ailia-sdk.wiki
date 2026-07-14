```
ailia Tracker Release Note

1.1.1 2026/07/14
機能追加
・Arm Windows対応
・Python API対応
不具合の修正
・WindowsでailiaTrackerGetErrorDetailがエクスポートされていない問題を修正
ドキュメント
・JNIのドキュメントを追加

1.1.0 2026/01/05
不具合の修正
・インスタンスを再作成してもトラッキングIDが初期化されない問題を修正
機能追加
・AILIA_TRACKER_FLAG_ALLOW_WIDE_ASPECT_RATIOを追加
仕様変更
・ailiaTrackerCreate APIにflagsを追加
・ailiaTrackerCreate APIのAILIATrackerSettingsをポインタに変更
・ailiaTrackerAddTarget APIにversionを追加
・ailiaTrackerAddTarget APIのAILIADetectorObjectをポインタに変更
ビルド環境
・macOSのビルド環境をmacos-14に更新

1.0.0.1 2026/01/02
・C#のAPIドキュメントのリンク修正
・ailia SDKを1.6.1に更新

1.0.0 2025/07/06
・初期リリース
```