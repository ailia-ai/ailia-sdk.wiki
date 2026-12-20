```
ailia LLM Release Note

1.6.0 2026/12/20
機能追加
　Neuron AdapterでGemma 4 E2B/E4Bに対応
仕様変更
　macOS版のビルド環境をmacOS 15に更新
最適化
　Tool Use時のGreedy Decodeを高速化
　QNNのGemma 4 E2B/E4Bの長文プロンプト処理を最適化
　QNNの比較用 FP16 出力をデフォルトで無効化

1.5.3 2026/11/09
機能追加
　Pythonで画像・音声をバッファから読み込む機能を追加
仕様変更
　QNNのGraphSwitching無効時は、コンテキストを保持して速度を優先し、LLM・MTPはMTPを開く時点（MTP未使用時は最初の生成時または画像・音声の読み込み前）に読み込むように変更
　QNNのGraphSwitching有効時は、コンテキストを必要時に読み込み、画像・音声とLLMの切り替え時に解放してメモリ使用量を削減するように変更
　QNNのモデル読み込み失敗時のエラーコードの詳細化
　QNNのailiaLLMSetSamplingParamsの設定を次のプロンプト設定から反映するように統一
　プロンプト設定APIが失敗した場合、設定済みのプロンプトを破棄するように変更
　モデルを開いたLLMオブジェクトでailiaLLMOpenModelFileを再度呼び出すと、INVALID_STATEを返すように変更
　生成完了後にailiaLLMGenerateを呼び出した場合、次のプロンプト設定までdone=1を返し続けるように統一
最適化
　QNNモデル読み込みの高速化
不具合修正
　CPU/GPUで、画像・音声を含むプロンプトのailiaLLMGetPromptTokenCountが埋め込みのトークン数を含まない問題を修正
　CPU/GPUで、プロンプトが2048の倍数+1トークンの場合に、プロンプトの最後のトークンが生成結果として出力される問題を修正
　CPU/GPUで、ailiaLLMOpenModelFileでコンテキストの作成に失敗した場合にモデルが解放されない問題を修正
　QNNでマルチインスタンスを使用した場合に推論に失敗する問題を修正
サンプル
　C++のマルチモーダルサンプルのメディアマーカを修正
ドキュメント
　API呼び出しの状態遷移の説明を追加

1.5.2 2026/11/04
機能追加
　ailiaLLMSetQNNGraphSwitching APIを追加
　Arm LinuxのQNN対応

1.5.1 2026/10/20
機能追加
　MTP（Multi-Token Prediction）対応
　ailiaLLMSetNumThreads APIを追加
高速化
　Arm WindowsのOpenCLでFlash Attentionを明示的に無効化
安定性向上
　VLMおよびALMにおいてファイル名ではなく内容で同一性を検出するように変更
　QNNでmmprojを開いた場合に一時ファイルを作成しないように変更
不具合修正
　QNNのSWA（Sliding Window Attention）におけるKVキャッシュ再利用の精度問題を修正
　QNNのJson APIでVLMとALMが使用できない問題を修正
　QNNのメディア入力でKVキャッシュが再利用されない問題を修正
　Json APIのメディア入力でKVキャッシュが再利用されない問題を修正
仕様変更
　Deprecated指定のFlutterのsetMultimodalPrompt APIを削除
ドキュメント
　FlutterのAPIリファレンスの改善

1.5.0.1 2026/10/08
Arm Windowsのailia_llm_qnn.dllを更新（QCS6490対応）

1.5.0 2026/10/05
機能追加
　llama.cppの更新 (b8730 -> b10783)
　AndroidとArm WindowsのQNN対応
　Tool Use (Function Calling) API を追加
　ALM対応
　ailiaLLMGetErrorDetail APIを追加
　バックエンド選択APIを追加
高速化
　CPUの世代別に異なるGGMLバックエンドを使用することで高速化
安定性向上
　VulkanビルドでFlash Attentionを明示的に無効化
不具合修正
　n_ctxが0の場合にモデルのコンテキスト長に関わらず512になる問題を修正
　Linux版でAVX2が有効になっておらずCPU推論が遅い問題を修正
　CPU推論のスレッド数が4に固定されていた問題を修正
　ailiaLLMGenerateを呼ばずにailiaLLMSetPromptを連続して呼ぶと、未評価のプロンプトをKVキャッシュ済みと誤認して出力が壊れる問題を修正
　推論状態の破棄時に文法・サンプリング用samplerを解放するように修正
サンプル
　Unity PluginのデフォルトモデルをGemma4 E2Bに変更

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