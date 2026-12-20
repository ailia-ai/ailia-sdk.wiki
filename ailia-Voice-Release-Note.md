```
ailia AI Voice Release Note

1.7.0 2026/12/20
環境追加
・QNNに対応（Qwen3-TTS、GPT-SoVITS V2 Pro）
・MediaTek Neuron Adapterに対応（Qwen3-TTS、GPT-SoVITS V2 Pro）
API追加
・SoC名を取得する共通API（ailiaVoiceGetModelName）を追加
・QNNのGraph Switchingを設定するAPI（ailiaVoiceSetQNNGraphSwitching）を追加
・GPT-SoVITS V2 Proでリファレンスデータの保存（ailiaVoiceGetReferenceDataSize、ailiaVoiceGetReferenceData）と復元（ailiaVoiceSetReferenceData）に対応
・GPT-SoVITS V2 Proでリファレンスデータの作成時はデコーダー、復元して合成する場合はCNHubertとSVを省略可能に
ドキュメント
・QNNとNeuron Adapterの利用手順を追加
サンプル
・Linux ARM64向けビルド済みC++サンプルを追加

1.6.0 2026/11/30
環境追加
・Qwen3-TTSでCore MLのモデルに対応(macOS 15以降、iOS 18以降)
モデル追加
・Qwen3-TTS対応
API追加
・Qwen3-TTSのモデル読み込みAPI(ailiaVoiceOpenQwen3TTSModelFile)を追加
・言語指定API(ailiaVoiceSetLanguage)を追加
・ストリーミング入力API(ailiaVoiceStreamingStart、ailiaVoiceStreamingPushText、ailiaVoiceStreamingFlush、ailiaVoiceStreamingCompute、ailiaVoiceStreamingEnd)を追加
・サンプリング設定API(ailiaVoiceSetSamplingParameters、ailiaVoiceSetSeed)を追加
・生成上限設定API(ailiaVoiceSetMaxNewTokens、ailiaVoiceSetMaxRetryCount)を追加
・Qwen3-TTSのリファレンスデータの保存・復元API(ailiaVoiceGetReferenceDataSize、ailiaVoiceGetReferenceData、ailiaVoiceSetReferenceData)を追加
・ailia Voiceのステータス(AILIA_VOICE_STATUS_*)を追加
・文章の終わりに達しなかったことを示すステータス(AILIA_VOICE_STATUS_EOS_NOT_REACHED)を追加
高速化
・GPT-SoVITS V1、V2、V2 Proで同じリファレンス音声を使用する際、VITSのリファレンス音声の計算を省略
仕様変更
・Qwen3-TTS対応のためAILIA_VOICE_API_CALLBACK_VERSIONを3から4に変更
・互換性用の定数AILIA_VOICE_TEXT_POST_PROCESS_APPEND_PUNCTUATIONを削除
依存ライブラリ
・ailia SDKを1.7.0に更新
・ailia Tokenizer 1.7.0を追加(Qwen3-TTSを使用しない場合も必要)
サンプル
・C/Python/Unity/JNI/FlutterのサンプルにQwen3-TTSを追加
・C/Unity/JNI/FlutterのサンプルにQwen3-TTSのストリーミング入力を追加
・C/Unity/FlutterのサンプルでmacOSの場合にQwen3-TTSのCore MLを選択可能に
・Qwen3-TTSのモデルのダウンロードスクリプトを追加
ドキュメント
・C/C#/Python/Flutter/JNIのドキュメントにQwen3-TTSとストリーミング入力を追加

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