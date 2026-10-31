```
ailia AI Voice Release Note

1.5.3 2026/10/31
モデル追加
・GPT-SoVITS v2 ProのVITSに蒸留モデルを追加
高速化
・GPT-SoVITS v2 Proで同じリファレンス音声を使用する際、SVの話者埋め込みをキャッシュ
サンプル
・Unityサンプルでモデルダウンロード中にモデル切り替えを行った場合の動作を改善
不具合修正
・Androidのarm64以外のバイナリのアーキテクチャが正しくない問題を修正
ビルド環境更新
・macOSを15に更新

1.5.2 2026/08/16
動作改善
・Python APIでpolyphonic.repをSSLが使用できない環境でダウンロードできない問題を修正
サンプル
・Pythonサンプルでリファレンス音声をSSLが使用できない環境でダウンロードできない問題を修正
・Unityサンプルでpolyphonic.repをダウンロードするように修正

1.5.1 2026/07/08
環境追加
・Arm Windows対応
モデル追加
・Python APIに蒸留モデルを追加
サンプル
・Unityサンプルに蒸留モデルを追加
・Unityサンプルの中国語モデルのダウンロードURLを修正
ドキュメント
・Python APIにGPTSoVITSV2などの記載が不足している問題を修正
・JNIのドキュメントを追加

1.5.0 2026/03/10
機能追加
・GPTSoVITS v2、v3、v2pro対応
・中国語対応
サンプル
・モデルのダウンロードスクリプトを追加

1.4.0 2026/01/05
機能追加
・JNI対応
機能改善
・stderrにWARNINGが出力されないように変更
ビルド環境更新
・Androidの16KBページサイズ対応
・Android NDKを24に更新
・LinuxをUbuntu22.04に更新
・WindowsをMSVC2022に更新
・macOSを14に更新
ドキュメント
・Python APIのドキュメントを強化
依存ライブラリ
・ailia SDKを1.6.1に更新

1.3.0 2025/01/23
・ailiaSetUserDictionaryFile API対応
・ailia SDKを1.5に更新

1.2.0 2024/10/25
・ailiaCopyBlobData API対応
・opt3モデル対応

1.1.1 2024/09/25
・Python APIの追加

1.1.0 2024/06/29
・GPT-SoVITSの英語対応

1.0.0 2024/06/17
・ファーストリリース
```