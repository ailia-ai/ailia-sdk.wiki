```
ailia LLM Release Note


1.4.2 2026/07/12
Arm Windows対応
JNIのドキュメントを追加
FlutterでgetBackendListを呼ばずにopenを呼び出すと例外が発生する問題を修正

1.4.1 2026/05/12
llama.cppの更新 (b7753 -> b8730)
デコード開始時にkv_cacheを再利用する処理を追加
fitを使用してVRAM容量に応じて自動的にGPUレイヤーを割り当てる処理を追加
ailiaLLMSetThinking APIを追加
マルチモーダルプロジェクター読み込み時のデバッグログ出力を抑制

1.4.0 2026/03/10
llama.cppの更新 (b5800 -> b7753)
Flash Attentionの無効化（Vulkanで速度が低下するため）
マルチモーダル対応

1.3.3.1 2025/08/01
プロンプトテンプレートの末尾に未初期化の値が入る場合がある問題を修正

1.3.3 2025/05/02
llama.cppの更新（b4877 -> b5800）
llama.cppが例外を発生させた場合のエラーハンドリングの強化

1.3.2 2025/04/28
Android版の高速化
Windows版のVulkanのnglをデフォルトで99に変更、Flash Attentionの有効化

1.3.1 2025/03/14
llama.cppの更新（b4735 -> b4877）

1.3.0 2025/02/21
llama.cppの更新（b4067 -> b4735）
C++ APIにailiaGetPromptTokenCountおよびailiaGetGeneratedTokenCount APIを追加
Pythonにtoken_count、prompt_token_count、generated_token_count APIを追加

1.2.1 2024/11/29
デコード開始時にkv_cacheをクリアする処理を追加

1.2.0 2024/11/15
WindowsのVulkan対応
llama.cppのアップデート
ailiaLLMSetSamplingParams APIを追加

1.1.0 2024/10/17
ailiaGetTokenCount APIを追加

1.0.1 2024/10/13
UTF8のバイト境界でUnicode Decode Errorが発生する場合のケア

1.0.0 2024/10/03
初回リリース
```