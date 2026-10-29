ailia SDK RELEASE NOTE

```
----------------------------------------------------------
ailia SDK 1.7.0 (2026/10/30) における変更点

機能追加
・レイヤー対応
　・com.microsoft.MatMulNBitsに対応
　・GRUに対応
　・RotaryEmbeddingに対応
・レイヤー拡張
　・QuantizeLinear/DequantizeLinearのblock_size、output_dtypeに対応
　・ScatterElements/ScatterNDのreduction=min/maxに対応
　・Padのaxes入力、mode=wrapに対応
　・LayerNormalizationのScale/Bのbroadcastに対応
　・Attentionのmaskのbroadcastに対応
　・Swishのalpha対応
・opset拡張
　・ONNX opset 27に対応
・データ型対応
　・FP16/FP32混在モデルに対応（CUDA、Vulkan）
・プラットフォーム対応
　・Windows on ArmのVulkan対応
　・Python PackageのWindows Arm対応
　・iOSシミュレータ用のバイナリを追加
　・Jetson Thor向けにSM110カーネルを追加
　・CUDA 13に対応
　・Arm MaliでのVulkanのCooperativeMatrixの有効化
　・NVIDIA DGX Spark（GB10）に対応
・ailia.js（WebAssembly版）の提供を再開
　・マルチスレッド対応（numthread引数の追加）
　・SIMD対応

最適化
・Fuserの拡張
　・AttentionのFuse対象を拡張
・CPU実装の高速化
　・MultiScaleDeformableAttentionのFuserの追加
　・MultiScaleDeformableAttention、Activation、LogSoftmaxのSIMD実装の高速化
　・3次元で要素1を持つMatMulの高速化
　・M1、M2 MacでのScatterNDの高速化
　・Cos、Exp、Log、Sin、Sqrt、Reduce系、Pad、ConstantOfShapeのFP16対応
　・WhereのFP16対応、SIMD対応
　・PoolingのFP16対応
　・IsInf、IsNaNのSIMD対応
　・ReduceLogSumExpの高速化
・GPU実装の新規追加
　・MultiScaleDeformableAttention、MatMulNBits、GridSample、GroupNormalization、Tile、Round、Floor、Ceil、TopK、And、Not、Tan、Atan対応追加（CUDA、MPS、Vulkan）
　・Einsum対応追加（CUDA、MPS、Vulkan）（SAM3.1高速化）
　・Deconvolution1D対応追加（MPS、Vulkan）（Qwen3TTS高速化）
　・Mod対応追加（CUDA）
・GPU実装の拡張
　・RMSNormalizationのscale入力対応（CUDA、MPS、Vulkan）（Qwen2VL高速化）
　・5次元以上のGather、FP16のGatherをDNN実行可能に（CUDA、MPS、Vulkan）
　・Swishのalpha対応（CUDA、MPS、Vulkan）
・CUDA実装の高速化
　・Convolution、Deconvolution、Attention、Reduce、LayerNormalization、Concat、Gather、Transpose、Resize、Eltwiseの高速化
　・temporaryCachePathが指定されている場合にConvolutionのアルゴリズム探索結果をディスクにキャッシュ
　・Gemm/Matmulにアルゴリズム探索を導入
　・CUDA内部のNCHW/NHWC変換を高速化
・Vulkan実装の高速化
　・GEMM、Reduce、InstanceNormalization、Convolution、Deconvolution、Attention、GridSampleの高速化
　・シェーダのコンパイルやリソース管理を改善
・MPS実装の高速化
　・Attentionの高速化
・モデル読み込み時間改善
　・AES命令を持たない環境での暗号化モデルの読み込みの高速化
・メモリ使用量の削減
　・MPSでAttentionを有効にした場合のメモリ使用量を削減

パッケージ更新
・macOS向けのailia_obfuscate_cに電子署名を追加
・Windows arm64の評価版のailia.dllをライセンスロック版に変更

仕様変更
・同一のAILIANetworkインスタンスでモデルを2回読み込むとAILIA_STATUS_ALREADY_LOADEDを返すように変更
・ailiaSummary()の内容拡充
・ネットワーク全体の処理時間を計測するプロファイルモードAILIA_PROFILE_NETWORKを追加
・CUDAモジュールのファイル名を「ailia_cuda-(cuDNNバージョン)-(CUDAメジャーバージョン)」の形式に変更
・JNIのAiliaExceptionから非推奨のSTATUS_*定数を削除（AiliaStatusを使用してください）

不具合の修正
・外部pbが2GBを超えると出力異常になる問題を修正
・Reduceのnoop_with_empty_axesの扱いが誤っていた問題を修正
・QuantizeLinearの丸め処理がONNXの仕様と異なる問題を修正
・Gather + RopeでShapeが動的に変化するとONNX Runtimeと結果が一致しない問題を修正
・同一テンソルを2入力とするConcatでエラーになる問題を修正
・Splitのsplit入力に0が含まれる場合やEmptyテンソルでエラーになる問題を修正（moirai、SAM3.1、zonos）
・DNNのCastの境界値の挙動がCPUと異なる問題を修正
・GPU複数搭載のMacでデバイス列挙時にエラーが出る問題を修正
・MPSのLSTMでバッファのバインドが不足していた問題を修正
・VulkanでindiciesをFP16で扱うためgroundingdinoの推論結果が不安定になる問題を修正
・Unity2022でEnvironmentを呼ぶとStripにより例外が発生する問題を修正
・VulkanのVRAM空き容量を少なく見積もっている問題を修正
・LayerNormalizationのfuserでsam-3d-objectsのモデル読み込みがSEGVになる問題を修正
・LayerNormalizationのFuserが、Sub/Divの被演算子が逆のグラフを誤ってfuseする問題を修正
・Radeon搭載MacのMPSでtanhの境界値がNaNになる問題を修正
・MPSで最内軸以外のSoftmaxのdispatch形状が誤っていた問題を修正
・SIMD ReduceLogSumExpがオーバーフローになる問題を修正
・FP16のGatherElementsでindexが2048を超えると結果が壊れる問題を修正
・NVIDIA GPUのVulkan(FP16)でDivの結果が精度不足で不正になる問題を修正
・推論エラー時にGPUのハンドルやパラメーターがメモリリークする問題を修正

ツール更新
・onnx2prototxtのmetadata_propsの扱いを修正
・onnx_optimizerで特定モデルで変換エラーが発生する問題を修正

試験的機能
・AILIA_ENABLE_DNN_SEGMENTによるCUDA Graph対応
----------------------------------------------------------
ailia SDK 1.6.1 (2025/12/24) における変更点

不具合の修正
・Adreno830のVulkanのWinograd Convolutionで不一致が発生することがある問題へのワークアラウンドを追加
・BlackwellのVulkanで不一致が発生することがある問題へのワークアラウンドを追加
・Deticを推論した場合に物体検出後の次のフレームで物体未検出になるとINVALID_STATEが返る問題を修正
・Intel環境でFP16モデルを使用した場合にAttentionのメモリ消費量が増加する問題を修正
・Reduceに空Tensorが与えられると推論エラーとなる問題を修正
・Resizeでsize attributeを厳密に守らないことがあった問題を修正 (cotrack向け)
・cuDNN/Vulkanのsoftmaxおよびattentionで演算結果が0除算によって不正な値となることがある問題を修正 (ruriv3向け)
・LSTMのVulkanがCPUにfallbackする場合がある問題を修正

対応拡張
・onnx_optimizer.pyのonnx 1.19.0以上への対応

ドキュメント更新
・Linux Arm64のCUDA10/cuDNN8のサポート終了を記載
----------------------------------------------------------
ailia SDK 1.6.0 (2025/10/31) における変更点

機能追加
・Arm NEONのFP16対応（FP16のWhsperの実行速度改善）
・Multinomial、Blackman Window、Hann Window、Hamming Window、MelWeightMatrix、Shrinkに対応
・Linux Arm64のVulkan対応

最適化
・Attentionの高速化
　・CUDA、VulkanのAttentionの高速化
　・CUDA、VulkanのFlash Attentionの実装
・CPU実装の高速化
　・EinsumのSSE2/NEON対応
　・ShrinkのNEON対応
　・SVEのレジスタ長がNEONと同じ場合はSVEを無効化（Pixel10対応）
　・RootMeanSquareNormalizationのFuserの追加
・GPU実装の高速化
　・LogSoftmaxのGPU対応
　・Less、Greater、Equal、GreqterOrEqual、LessOrEqual、Cos、Sin、Abs、Pow、Neg、CastのMPSおよびVulkan対応
　・ArgMax、ArgMin、ShrinkのVulkan対応
　・MPSのReduceSumの高速化
　・VulkanのスカラーのConvの高速化
・モデル読み込み時間改善
　・CUDAのDepthwiseConvのアルゴリズムサーチをスキップ
・精度改善
　・Qwen2VLのFP16実行時の精度改善
・メモリ使用量の削減
　・FP16のONNXモデルのWeightをFP16のまま保持する
・VulkanのDynamicShapeの高速化

ビルド環境更新
・AndroidのNDKをr24に更新
・Androidの16KBページサイズ対応
・Xcodeのバージョンを14から15に更新
・CUDA10/cuDNN7のサポートを終了
・Experimentalで提供していたailia.jsのサポートを終了
・Unityを2021.3.10f1に更新

不具合の修正
・AndroidのJNI APIでファイルからインスタンスを作成できない問題を修正
・Arm64の評価版バイナリで16KB以上でアラインされていないためにRaspberryPi5で動作しない問題を修正
----------------------------------------------------------
ailia SDK 1.5.0 (2024/11/19) における変更点

機能追加
・opset=20対応（LivePortrait）
・VulkanのVK_KHR_cooperative_matrix対応

最適化
・Attentionの高速化
　・CPUおよびCUDAにおけるTranspose + MatmulのFuserの追加
　・CPUにおけるAttentionのFuserの追加
　・M=1のMatmulのSIMD実装高速化
　・Matmulのマルチスレッドオーバヘッドの削減
　・Softmaxのマルチスレッドのオーバヘッドを削減
・CPU高速化
　・Reduce, Sqrt, Sin, CosのSIMD実装の追加
　・Pad, TransposeのCPU実装高速化
　・MatMul+MulのCPU実装高速化
　・Loopにおけるメモリコピーを削減
・GPU実装の高速化
　・MPSの実装見直しによる最適化
　・Vulkanのオブジェクト共有化による初回推論時の負荷低減
　・VulkanのGlobalPoolingの高速化
　・VulkanのConvolutionの高速化
　・CUDAのScatterElementsの高速化
　・Pow、Abs、ConvTranspose1DのCUDA実装追加
・グラフ最適化
　・Conv+Mul、Conv+Add、Pad + Conv、HardSigmoid、MutMul+AddのFuserの追加

対応拡張
・6次元テンソルのTileでエラーが発生する問題を修正

不具合の修正
・CUDAのDeconvのアルゴリズムサーチの結果がキャッシュできていない問題を修正
・MatMulでAxis is out of rangeエラーが発生する問題を修正（LivePortrait）
・SplitToSequence が正常に動作しない問題を修正 (Qwen2VL)

ビルド環境
・Metal2.4に合わせて、macOS 12.0とiOS 15.0をバージョン下限に設定　
・Jetpack6および6.1対応

Python
・numpy2対応

Unity Plugin
・ライセンスファイルのダウンロードをAiliaModelからサンプルに移動
----------------------------------------------------------
ailia SDK 1.4.0 (2024/06/11) における変更点

機能追加
・CenterCropPad、Col2Im、STFT、QuantizeLinear、DequantizeLinearに対応
・cuDNN9対応

最適化
・LSTMとRandomのGPU対応
・ReduceのMTLBuffer版実装の追加
・モデル読込の高速化
・入力Blobの形状変更を伴う推論の高速化
・Conv、Gemm、SoftmaxのARM SVE対応の強化
・3次元以上のPoolingのCPU推論の高速化
・ScatterNDの CPU/CUDA/MPS/Vulkan 高速化
・LayerNormalizationのCPU推論の高速化
・SoftmaxのVulkan高速化
・ReduceMean+EltwiseをLayerNormalizationにFuseすることによる高速化
・同一入力のEltwiseをFuseすることによる高速化

ビルド環境
・AndroidのAPIレベルを19から21に変更

Python
・pypi対応に伴うフォルダレイアウト変更

UnityPlugin
・UnityPackageManager対応に伴うフォルダレイアウト変更
・APIに名前空間（ailia）を導入
----------------------------------------------------------
ailia SDK 1.3.0 (2024/03/29) における変更点

機能追加
・仮想メモリを使用して巨大モデルを省メモリで実行する機能を追加
（AILIA_MEMORY_REDUCE_CONSTANT_WITH_FILE_MAPPED）
・GroupNormalizationに対応

最適化
・モデルファイル読み込みの高速化
・VulkanとMPSのGPUメモリの再利用による省メモリ化
・VulkanのConvolutionの高速化
・MPSのConv/InstanceNormalization/Resize高速化
・cuDNNのFP16のConv3D対応
・Activation fuseの強化 (gelu/swish/hardswish/mish)
・CPUおよびSIMD実装の強化 (1D Pool、ScatterElement, Pad, Reduce, LRN, Gemm)
・Expandで領域拡張が不要な場合の高速化
・ArgMax/ArgMinのDNN対応
・Activation等Inplace処理が可能なレイヤーのInplace処理対応
・MatMul + Mulのfuse対応

対応拡張
・負のpadsを持つPadへの対応（audiosep）
・Vulkanにおいて書き込みサイズがmaxStorageBufferRangeを超えた場合に、
　カーネルを分割実行する実装を追加（diffusion）
・split (opset18で追加されたnum_outputs) 対応
・Loopレイヤーで形状が変化するケースに対応

不具合の修正
・cuDNNのSoftmaxの出力がテンソルShapeに依存してNaNになることがある問題を修正（E5）
・ailia.audioのmelspectrogramでf_minを使用した場合にlibrosaと結果が不一致になる問題を修正（clap）
・x方向のpaddingが非常に大きい場合にSSE2/NEONのconvで例外が発生する問題を修正（pytorch-fcn）
・LSTMのactivationの種別に大文字を含む場合に解釈できない問題を修正 (DTLN)
・GlobalPoolingを利用したモデルで入力形状を変更しながら複数回推論した際に例外を出すことがある問題を修正（paddleocr）
・ailiaDetector APIで画像を縮小する際に入力画像にアルファチャンネルを含まない場合にバッファオーバランが発生する問題を修正
・Loopレイヤーを含む一部モデルでcondが定数の場合に例外が出る不具合を修正
・iOSでDead Code Strippingを有効にしている場合にGemmの一部シンボルが消去され推論エラーになる問題を修正
・整数に対してModを適用した際に除数の符号を反映していない問題を修正
----------------------------------------------------------
ailia SDK 1.2.16.0 (2023/11/24) における変更点

機能追加
・VulkanのFP16対応
・外部pbの読み込みに対応
・ailia.jsを追加
・LayerNormalization (opset=17) に対応

最適化
・GPUに転送した後でCPU側の重みを削除することでメモリ使用量削減
・CPUの2〜4入力のConcatの高速化
・CPUのカーネルサイズの大きなConv1Dの高速化 (FFT Convの導入)
・CPUのPadの高速化
・CPU、VulkanのGemm/Gemvの高速化
・MPSのバッチ方向のMatMulの高速化
・WhereのGPU実装を追加
・ExpandのMPSおよびVulkan実装の追加

仕様変更
・ailia.audioのnumpy.complexがnumpy 1.24以降でエラーになるため、
　numpy.complex64に置き換え
・ailia.audioのspectrogramにおいて、powerがNoneでない場合は、
　戻り値をrealにするように変更
・ailia.audioのcreate_spectrogramを削除

Unity Plugin
・blob_idxにuint版のオーバロードを追加
・AiliaAudio.csがドキュメントに記載されていない問題を修正

ビルド環境
・glslangを12.3.1に更新
・iOSで非推奨になったBitcodeを含めないように変更
----------------------------------------------------------
ailia SDK 1.2.15.0 (2023/07/31) における変更点

機能追加
・Windows及びLinuxでCUDA12及びcuDNN8.8に対応
・ailiaCopyBlobData APIの追加
・Caffemodelのpermuteとdeconvolutionのaxis対応
・Linux版のIntelMKL対応

最適化
・全般
　・グラフ構築の最適化
　・FuseによるGELUの高速化
・CPU
　・Einsumの高速化
・GPU
　・MPSのMTLBuffer対応とGEMMの高速化
　・cuDNN、MPS、VulkanのGather及びScatterND対応
　・cuDNNのMeanVarianceNormalization、Sin、Cos、Cast対応
　・cuDNN及びVulkanのConv1D対応
　・CUDAのExpand対応
　・CUDAのMappedHostMemoryを使用した最適化
　・CUDAのasync APIを使用した最適化
　・cuBLASのGEMVを使用した最適化

仕様変更
・ONNXのopset_importで未知のdomainが指定されていても、
　使用されていない場合は読み込めるように修正
・RandomノードはConstant化の対象外に変更

パッケージ内容変更
・cuBLASはCUDA Toolkitに含まれるため、
　libraryフォルダおよびUnityPackageから除外
・LinuxのcuBLASをDynamicLinkに変更
・ailia.audioをUnityPackageに含めるように変更

ビルド環境およびサポート範囲変更
・iOSのiphoneos-version-minを7.0から11.0に変更
・macOSのDEPLOYMENT_TARGETを10.7から10.13に変更
・Xcodeのバージョンを11から12に変更
・Linux(x64)の対応OSをUbuntu18.04LTS以降から20.04LTSに変更
----------------------------------------------------------
ailia SDK 1.2.14.1 (2023/06/06) における変更点

仕様変更
・Vulkanのインスタンスをailiaの内部に保持し続けるように変更
・ailiaFinalize APIの追加

不具合の修正
・Resizeを使用したモデルをAVX対応かつAVX2非対応のCPUで動かすと例外が発生する問題を修正
・Vulkanの初期化で例外が発生した場合にCPU環境でもailiaCreateが失敗する問題を修正
・ARM環境でKが524287よりも大きなGEMMの場合に不定値を出力する問題を修正
・MPSでTranspose、Softmaxという順序のノードがあった場合に結果が不正になる問題を修正
・ScatterNDで末尾オフセット形式のマイナスのindicesがあると例外が発生する問題を修正

不具合の修正（1.2.14固有）
・CUDAおよびVulkanでSliceを含むモデル推論した場合に速度低下する問題を修正
・特定のネットワークでGPU利用かつ省メモリモードで中間メモリ再利用を指定した場合に推論に失敗することがある問題を修正
・AVX2のtransAかつtransBなGEMMでM>120の場合に出力異常が発生する問題を修正
----------------------------------------------------------
ailia SDK 1.2.14.0 (2023/03/10) における変更点

機能追加
・DFT、Mean、LpPool、Upsample レイヤーの追加
・プロファイルモードでレイヤー別の消費時間を出力する機能を追加

最適化
・AVX512対応
・VulkanにおけるビジーループをConditionVariableに置き換え
・CPU推論におけるメモリ再利用モードのメモリ使用量を削減
・CUDAのSplitレイヤーの高速化
・EinsumのGPU対応
・Whisper向けの最適化

不具合の修正
・Androidバイナリでlibc++_staticのシンボルが外部に公開されている問題を修正
・AVX2に非対応のmacOS、Android（x86、x86_64）、Linuxでカーネルサイズの大きなConvolutionを使用した場合に、
　アライメントの問題でSEGVが発生する問題を修正
・複数のGPUが搭載されている環境で、片方のVulkanドライバが1.0以前で、
　もう片方のVulkanドライバが1.1以降の場合に、デバイスの列挙時に例外が発生する問題を修正
・Detic opset=16とMMFashionに真っ黒の画像を入れると推論エラーになる問題を修正（GridSampleとPadのEmpty対応）
・Whisperでフレーム間で入力Shapeが変化した場合に推論エラーになる問題を修正（RangeLayerの形状判定修正）
・ConvolutionにFuseされない単独のPReLU、かつShapeのX軸のサイズが8を超える場合に、CPU推論すると出力異常になる問題を修正

Unity Plugin
・ailiaとailia.audioのbundleを追加
・AiliaModelクラスでIDisposableを継承するように変更
・不要なコメントを削除

ailia.audio
・Python APIにチャンネル数チェックを追加
----------------------------------------------------------
ailia SDK 1.2.13.2 (2022/12/27) における変更点

不具合の修正
・ailiaDestroyの例外が発生した場合に、
　適切にcatchできていない問題を修正
・Windows環境において、複数のGPUが搭載されている環境で、
　VulkanのドライバがailiaのDLLよりも先に解放された場合に、
　ailiaのDLL解放時に例外が発生する問題を修正
・ailia SDK 1.2.10以降のWindows環境において、
　ailia.dllの配置場所を含むフルパスが122文字の場合に、
　DLLのロードが完了しない問題を修正
----------------------------------------------------------
ailia SDK 1.2.13.1 (2022/10/26) における変更点

不具合の修正
・JetsonのバイナリがDebugビルドになっている問題を修正
----------------------------------------------------------
ailia SDK 1.2.13 (2022/10/22) における変更点

機能追加
・ONNXのopset16に対応
・Bernoulli、CastLike、GreaterOrEqual、GridSample、LessOrEqual対応
・Jetson Orin（Jetpack 5.0.2、cuDNN 8.3）に対応
・ailiaGetBlobDataType APIの追加

最適化
・TensorCore対応の強化（FP16環境での大幅な高速化）
・入力と出力テンソルのメモリコピーの最小化
・複合アクティベーションのMetal及びVulkan対応
・MPSとVulkanのResizeNearestのFLOORとCEIL対応
・MPSのConcat高速化、ThresholdRelu対応
・3D convolutionのCPU推論の高速化
・Einsumの高速化によるDiffusionモデルの高速化

不具合の修正
・Elwtiseで5次元以上のbroadcastが発生した場合に推論エラーになる問題を修正
・Picodetに含まれるMul+HardSigmoidをCPU実行した際に結果が異常になる問題を修正
・1次元のTensorを含むMatMulで推論エラーになる問題を修正

仕様変更
・C++AMPのサポート終了

Unity Plugin
・各関数にドキュメントを追加

Python API
・推論結果のデータ型をBLOBのデータ型に変更
----------------------------------------------------------
ailia SDK 1.2.12 (2022/07/29) における変更点

機能追加
・Compress、Det対応
・FP16の重みを持つONNXモデルへの対応
・CumSumの5次元以上入出力対応 

最適化
・MishやSiLUなどの複合アクティベーションの専用処理を追加（CPUおよびcuDNN向け）
・グラフの実行順ソートによるモデルロードの高速化
・Resize (Nearest)とTransposeのCUDAで扱える範囲を拡大
・ThresholdReluのCUDA対応

不具合の修正
・NEON環境においてKが奇数のGemmを使用した場合に未初期化バッファを参照する問題を修正
・Sliceレイヤーでstartとendの大小関係とstepの符号が想定されているものと逆だった場合の挙動を修正
・Gemmレイヤーで1次元テンソルが入力された場合にaxis is out of rangeが発生する問題を修正

ビルド環境更新
・Android版のビルドに使用するAndroid NDKを19cから23cに更新
----------------------------------------------------------
ailia SDK 1.2.11 (2022/04/28) における変更点

機能追加
・cuDNN 8.3に対応
・LoopのSequence入力対応
・BitShift, CumSum, GatherElement, Hardmax, ThresholdedRelu対応

最適化
・難読化モデルの読み込みのAES-NIによる高速化
・Vulkanのメモリ使用量の削減

不具合の修正
・Divレイヤで特定の値で除算が行われた場合に精度が不足する場合がある問題を修正

Python API
・Environmentのpropsをstringからlistに変更

Unity Plugin
・対応バージョンを2019.4.32f1以降に更新
・macOSのインカメラが使用できない場合にエラーログを表示する機能を追加
・評価版でライセンスファイルが存在しない場合のエラーログを抑制

評価版
・RaspberryPiとJetsonの場合にもライセンスファイルが必要とするように変更
----------------------------------------------------------
ailia SDK 1.2.10.1 (2022/03/16) における変更点

評価版
・RaspberryPiとJetsonにおいてbootstrap.pyでエラーが発生する問題を修正
----------------------------------------------------------
ailia SDK 1.2.10 (2022/03/01) における変更点

機能追加
・ONNXのopset 12〜15対応
・Celu, Einsum, HardSwish, LpNormalization, MeanVarianceNormalization, Trilu対応
・UnityとJNIのailiaSetProfileMode対応

最適化
・圧縮されたモデルの読み込みの高速化
・Transpose, Softmax, Resize, Conv3DのCPU高速化
・Matmul, SoftmaxのCUDA高速化
・ResizeのVulkan高速化
・ailiaAudioResampleの高速化

不具合修正
・Vulkan1.3に対応したnVIDIAドライバでVulkanHeaderの不具合に起因して、インスタンス作成に失敗する問題を修正
・MEMORY_REUSE_INTERSTAGE を指定すると CPU以外の推論に失敗することがある問題を修正
・Loop/If が複数ネストしているモデルが正しく扱えなかった問題を修正

評価版
・インストール時にライセンスファイルの日付チェックを追加
----------------------------------------------------------
ailia SDK 1.2.9 (2021/11/25) における変更点

機能追加
・SoftSign対応
・一部のレイヤーのopset12対応
・PythonのDetector APIとClassifier APIの省メモリモード対応
・JNIの省メモリモード対応、複数入出力対応
・Detector APIにYOLOXを追加
・ピクセルフォーマット変換にAILIA_IMAGE_FORMAT_RGBとAILIA_IMAGE_FORMAT_BGRを追加

最適化
・Android向けのBig/Littleコアの割り当ての最適化
・NEONコードの最適化による高速化
・Linux環境においてmalloc_trimによる明示的なメモリ開放を実装

不具合修正
・AVXに対応していないWindows環境で例外が発生する問題を修正（MSVC2019移行に伴う1.2.7からの不具合）
・Ubuntu 16.04の特定のVulkanドライバでVulkanの対応バージョンが1.0にも関わらず、
　vkGetPhysicalDeviceProperties2が存在するため、例外が発生する問題を修正
・Python 3.10でcollections.SequenceのAttributeErrorが発生する問題を修正
・DNN優先実行のCPU専用ノード後回し処理が、省略可能入力に対応していなかった問題を修正
・C++AMPのSigmoidの誤差が大きかった問題を修正
・Conv + PReluにおいてCPUとVulkanの出力が異常になる問題を修正
・AILIA_MEMORY_REUSE_INTERSTAGEでVulkanを利用した場合、一部モデルで出力が異常となる問題を修正

仕様変更
・AndroidのRenderScriptのサポート終了
・iOSとAndroidのStaticLinkLibraryの名称からバージョンを削除

評価版
・ライセンスファイルを自動的にコピーする機能を追加
----------------------------------------------------------
ailia SDK 1.2.8 (2021/08/28) における変更点

機能追加
・ConcatFromSequence, HardSigmoid, If, MaxUnpool, OneHot, SequenceEmpty, SequenceConstruct, SequenceInsert, SequenceErase, SequenceAt, SplitToSequence対応
・MaxPoolの第二出力対応
・Whereの5次元対応
・JNIにSetMemoryMode APIを追加
・入力画像フォーマットにAILIA_NETWORK_IMAGE_RANGE_IMAGENETを追加

最適化
・x64 Macでkernel size=7x7 + stride=2x2のConvを使用した場合にMPSの内部プロセスが原因で、
　初回推論に時間がかかる問題への対策を追加

実験的機能
・ailia.audioライブラリを追加
----------------------------------------------------------
ailia SDK 1.2.7.1 (2021/06/07) における変更点

不具合修正
・Vulkan API 1.0 環境の場合に
　vkGetPhysicalDeviceProperties2が利用できず、
　Vulkanバックエンドが-128エラーを返す問題を修正
　・Intel HD 5xx系で問題を確認
　・影響範囲はWindows、Linux、AndroidのVulkanバックエンドであり、
　　ドライバがVulkan API 1.1に対応している場合は問題は発生しない
　・1.2.7における仕様変更に伴う不具合であり、1.2.6以前では発生しない
・Vulkanの一部環境において、ailiaのAPIを呼び出したあと
　ailiaDestroyを呼ばずにプロセスを終了させた場合にVulkanドライバー内部でSEGVが発生する不具合を修正
----------------------------------------------------------
ailia SDK 1.2.7 (2021/04/30) における変更点

機能追加
・EyeLike, RandomNormal, RandomNormalLike, RandomUniform, RandomUniformLike, ReduceLogSum, ReduceLogSumExp, Size対応
・MatMulのND（5次元入力）対応
・Detector APIにyolov4を追加
・cuDNNにプロファイル向け同期モードを追加
・ailia_convert_cにmin_tensor_sizeオプションを追加

仕様変更
・AiliaEnvironmentを初回起動時に固定して、
　アプリケーションのライフサイクル内で変化しないように変更
・LinuxのOpenCLのサポート終了

最適化
・ConvTransposeNDのCPU高速化
・opset=11のPadのGPU高速化
・Eltwiseのbroadcastの高速化
・NMSの高速化
・M1 MacのCPU推論の高速化
・MatMulおよびGemmのVulkanのGPU高速化

不具合修正
・Mali GPU 環境で Vulkan を指定した場合に、
　Gemm, MatMul, SoftMax, InstanceNormalizationを含む、
　一部のモデルでGPU_ERRORが発生する問題を修正

ビルド環境
・Windows版のビルド環境をMSVC2019に変更
・Windows版のcuDNN7のバイナリをCUDA10.1に変更
----------------------------------------------------------
ailia SDK 1.2.6.1 (2021/03/12) における変更点

不具合修正
・1.2.6で追加された3D Convolutionにおいて、
　macOSの特定の環境で、unions are not supported in Metalの
　シェーダエラーが発生することがある問題を修正
----------------------------------------------------------
ailia SDK 1.2.6 (2021/02/02) における変更点

機能追加
・ONNXを使用する場合にprototxtを省略できる機能を追加
・Python APIにget_environment_listとrunを追加

レイヤー対応
・Softmax、ReduceSum、GatherのND（5次元入力）対応
・Deconvolutionの1次元入力対応
・ConvolutionとPoolingのauto_pad対応
・FlattenLayerのaxis=dim対応
・Space2Depath、3DConvolution、SplitのGPU対応（macOS）

最適化
・PoseEstimator APIの高速化

パッケージ構成変更
・keras2caffeとdarknet2caffeをSDKに同梱しないように変更

不具合修正
・Rosetta2とx86_64バイナリを使用してM1でCPU推論を行なった場合に、
　avx命令に起因してSegmentationFaultが発生する問題を修正
・MaxPoolにおいてstride_hとstride_wが異なる場合に、
　CPU推論を行なうと結果が異常になる問題を修正
・C++AMPで省メモリモードを使用した場合にメモリ解放の
　ワーニングが表示される問題を修正
・省メモリモードのreuse_interstageを有効にした場合に、
　ailiaSetInputBlobDataを使用すると出力が固定されることがある問題を修正
----------------------------------------------------------
ailia SDK 1.2.5.1 (2020/12/09) における変更点

不具合修正
・Macのトライアル版のUnity Pluginにおいて、
　骨格検出を実行するとDLL Not Foundになる問題を修正
----------------------------------------------------------
ailia SDK 1.2.5 (2020/11/30) における変更点

機能追加
・ONNXのopset 11に対応
・ArgMax、ArgMin、CumSum、IsInf、IsNan、LogSoftmax、Mod、Range、ReverseSequence、ScatterElements、ScatterND、Selu、SpaceToDepthに対応
・Raspberry Piのバイナリを追加
・AppleSiliconに対応
・PoseEstimator APIにALGORITHM_OPEN_POSE_SINGLE_SCALEを追加
・Python APIにBlobを名前で指定できる機能を追加

最適化
・CPU版の高速化

仕様変更
・Python APIの動作条件をPython 3.6以降に変更

不具合修正
・opset=11のResizeで拡大率が整数でない場合に、
　出力が異常になる問題を修正
・Vulkanにおいて1回目と2回目の推論で、
　内部テンソルのShapeが変化する場合に、
　GPUエラーが発生する場合がある問題を修正
・Castレイヤーを四捨五入から切り捨てに修正
----------------------------------------------------------
ailia SDK 1.2.4 (2020/09/30) における変更点

機能追加
・5次元入力に対応した入出力APIを追加(ailiaSet/GetInputShapeND）
・cuDNN8対応、TensorCore対応
・Softplusへの対応

最適化
・CPU版の高速化（SSE2対応）
・Vulkanのメモリ再利用モード対応

仕様変更
・Android向けOpenCLのサポート終了

先行実装
・opset11対応（限定的なレイヤー）
・3D Convolution対応（CPU、CUDAのみ）
----------------------------------------------------------
ailia SDK 1.2.3 (2020/06/30) における変更点

機能追加
・LinuxのVulkan対応
・ReduceL1、ReduceL2、Whereへの対応
・Loopの機能制限を削除
・ailiaSetMemoryMode APIを追加
・Windowsのarm64アーキテクチャ対応
・JNI APIにPoseEstimator APIを追加

最適化
・CPU版の大幅な高速化

Unity Plugin
・Unity 2019のiOSビルドにおけるPostBuildProcessの仕様変更に対応
----------------------------------------------------------
ailia SDK 1.2.2 (2020/04/15) における変更点

ailia SDK 1.2.1からの変更点

機能追加
・WindowsのVulkan対応
・AndroidのVulkanのArm Mali対応
・Androidのx86_64アーキテクチャ対応
・Jetson対応
・Scatter、NonZero、Split、RoiAlign、Powレイヤーを追加
・Python APIのPredictのディクショナリ入力対応
・JNI APIに入出力のBlobを列挙するAPIを追加

不具合修正
・ConvとBnが連続してかつConvの出力を別のレイヤーが使用している場合に推論がエラーになる問題を修正

スクリプト
・onnx_optimizer.pyを公式オプティマイザから独自実装に変更
・caffeの変換スクリプトの格納パスを変更

サンプル
・WindowsでYOLOv3のモデルがダウンロードできない問題を修正
・ailia_feature_extractor.cppがMSVC2019でビルドエラーになる問題を修正

ドキュメント
・1.2.1で追加されたレイヤーが一覧に記載されていない問題を修正
・Androidにおけるキャッシュディレクトリの制約を追加
----------------------------------------------------------
ailia SDK 1.2.1 (正式版) (2020/03/03) における変更点

ailia SDK 1.2.0からの変更点

機能追加
・YOLOv3とMobilenetSSDに対応
・OpenPoseとLightWeightHumanPoseに対応
・AndroidのVulkan対応（Arm Maliには非対応）
・UnityからのLinux書き出しに対応
・ConstantOfShape、And、Equal、Greater、Less、Or、Xor、Log、Sqrt、Reciprocal、
  Abs、Neg、Sign、Cos、Sin、Tan、Cosh、Sinh、Acos、Asin、Atan、Acosh、Asinh、Atanh、Not、Erf、TopKレイヤーを追加
・ailiaGetInputBlobCount、ailiaGetBlobIndexByInputIndex、ailiaGetOutputBlobCount、ailiaGetBlobIndexByOutputIndex APIを追加
・Python APIのライブラリ探索パスを拡張

最適化
・GemmとMatmulのGPU対応（cublasを依存関係に追加）
・ONNXにおけるアクティベーションのレイヤーフュージョン対応
・DNNのメモリ消費量削減
・AndroidのVulkanの高速化
・ConvとBatchNormのレイヤーフュージョンの実装

不具合修正
・MacOS 10.15 Catalinaのインテル内蔵グラフィックスでCaffemodelのインプレース演算を実行した場合に推論結果が異常になる問題を修正

Unity Plugin
・Unity Pluginの対応バージョンを2017.4 LTS以降に変更
・AiliaModelに複数入出力対応APIを追加

サンプル
・Unity PluginのサンプルのUIをアップデート
・Unity PluginのサンプルにYOLOv3を追加

ailia SDK 1.2.1（beta2）からの変更点

機能追加
・Arm Maliにおいて明示的にVulkanを使用できないように修正

不具合修正
・MacOS 10.15 Catalinaのインテル内蔵グラフィックスでCaffemodelのインプレース演算を実行した場合に推論結果が異常になる問題を修正
・ailia_pose_estimate.libが最新でない問題を修正
----------------------------------------------------------
ailia SDK 1.2.1 beta2 (2020/02/20) における変更点

機能追加
・Python APIのライブラリ探索パスを拡張
・MobilenetSSDに対応

最適化
・AndroidのVulkanの高速化
・ConvとBatchNormのレイヤーフュージョンの実装

サンプル
・ailia_pose_estimator.pyの入力画像パス修正
----------------------------------------------------------
ailia SDK 1.2.1 beta1 (2020/02/05) における変更点

機能追加
・YOLOv3対応
・OpenPoseとLightWeightHumanPoseに対応
・AndroidのVulkan対応（Arm Maliには未対応）
・UnityからのLinux書き出しに対応
・ConstantOfShape、And、Equal、Greater、Less、Or、Xor、Log、Sqrt、Reciprocal、
  Abs、Neg、Sign、Cos、Sin、Tan、Cosh、Sinh、Acos、Asin、Atan、Acosh、Asinh、Atanh、Not、Erf、TopKレイヤーを追加
・ailiaGetInputBlobCount、ailiaGetBlobIndexByInputIndex、ailiaGetOutputBlobCount、ailiaGetBlobIndexByOutputIndex APIを追加

最適化
・GemmとMatmulのGPU対応（cublasを依存関係に追加）
・ONNXにおけるアクティベーションのレイヤーフュージョン対応
・DNNのメモリ消費量削減

Unity Plugin
・Unity Pluginの対応バージョンを2017.4 LTS以降に変更
・AiliaModelに複数入出力対応APIを追加

サンプル
・Unity PluginのサンプルのUIをアップデート
・Unity PluginのサンプルにYOLOv3を追加
----------------------------------------------------------
ailia SDK 1.2.0 (正式版) (2019/11/15） における変更点

ailia SDK 1.1.1からの変更点

機能追加
・ONNX対応
・PythonBinding対応
・Linuxバイナリを追加
・モデル難読化対応
・ONNXの圧縮に対応
・Android版のOpenCL対応
・Classifier APIのCHANNEL_LAST対応

最適化
・cuDNNのDepthwiseConvolutionの速度改善
・RenderScriptへのWinograd Convolutionの導入
・Intelの内臓GPU向けの高速化
・C++AMPにおけるメモリ管理の改善によるパフォーマンス向上
・消費メモリ量の削減

不具合修正
・UnityPluginにおいてGetOutputShapeおよびPredict APIが不正な値を返す問題を修正
・iOSおよびMacでVGGFace2のサンプルをGPUで実行すると、
　チャンネル数の制約を超えて実行できない問題を修正
・C++AMPにおいて特定のグラフでInplace演算を行うと出力が異常になる問題を修正

ビルド
・Windows版のビルドオプションをMDに変更
・Android版をc++_staticでビルドするように変更
・Androidバイナリのストリップ

サンプル・ドキュメント
・スタートガイドとサンプルのLinux対応
・JNIのサンプルを追加
・JNIのドキュメント追加
・英語版のドキュメントとヘッダファイルを追加
・ONNXへのエクスポートのサンプルを追加
・Unityのサンプルで感情検出のコメントが年齢検出になっている問題を修正
・UnityのサンプルにおいてOnApplicationQuitのスペルが間違っている問題を修正

ailia SDK 1.2.0 (beta5) からの変更点

不具合修正
・MacのUnityPluginでblasが使用できない問題を修正（1.2.0b4の不具合）
----------------------------------------------------------
ailia SDK 1.2.0 (beta5) (2019/11/06） における変更点

最適化
・cuDNNのDepthwiseConvolutionの速度改善

不具合修正
・C++AMPでClipがGPU実行できない問題を修正
・Mac版の圧縮・難読化ツールの依存関係の不具合を修正（1.2.0b4の不具合）
・iOSでMTLTextureType2Dのbindingエラーが発生する問題を修正（1.2.0b4の不具合）

サンプル・ドキュメント
・onnx_optimizer.pyの適用オプションを変更
・UnityのサンプルにおいてOnApplicationQuitのスペルが間違っている問題を修正
----------------------------------------------------------
ailia SDK 1.2.0 (beta4) (2019/10/28） における変更点

機能追加
・Eluレイヤー追加
・OpenCLのFP16対応
・Classifier APIのCHANNEL_LAST対応
・ONNXの圧縮に対応

最適化
・Depth2spaceとClipのGPU実装
・RenderScriptへのWinograd Convolutionの導入
・@autoreleasepoolによる明示的なメモリ解放の実装

不具合修正
・UnityPluginにおいてGetOutputShapeおよびPredict APIが不正な値を返す問題を修正

サンプル・ドキュメント
・スタートガイドとサンプルのLinux対応
----------------------------------------------------------
ailia SDK 1.2.0 (beta3) (2019/10/06） における変更点

機能追加
・LSTMレイヤー追加（CPU実装）
・Linuxバイナリを追加

最適化
・Dilated Convolutionの高速化
・Resizeの高速化
・Intelの内臓GPU向けの高速化
・消費メモリ量の削減
・Androidバイナリのストリップ

不具合修正
・Nexus5Xでフリーズする問題を修正（1.2.0 b1の不具合）

ビルド
・Windows版のビルドオプションをMDに変更

サンプル・ドキュメント
・TensorflowのExportサンプルを更新
・JNIのサンプルの更新
・JNIのドキュメント追加
----------------------------------------------------------
ailia SDK 1.2.0 (beta2) (2019/09/12） における変更点

機能追加
・Python APIにset_input_blob_shape APIを追加
・Expandレイヤー追加
・Convolutionレイヤーのdilation対応
・Deconvolutionレイヤーのoutput_padding対応

不具合の修正
・iOSおよびMacでVGGFace2のサンプルをGPUで実行すると、
　チャンネル数の制約を超えて実行できない問題を修正

サンプル・ドキュメント
・Unityのサンプルで感情検出のコメントが年齢検出になっている問題を修正
----------------------------------------------------------
ailia SDK 1.2.0 (beta1) (2019/09/05） における変更点

機能追加
・ONNX対応
・PythonBinding対応
・モデル難読化対応

ビルド環境更新
・Android版をc++_staticでビルドするように変更

高速化
・C++AMPにおけるメモリ管理の改善によるパフォーマンス向上

不具合の修正
・C++AMPにおいて特定のグラフでInplace演算を行うと出力が異常になる問題を修正

サンプル・ドキュメント
・英語版のドキュメントとヘッダファイルを追加
・ONNXへのエクスポートのサンプルを追加

先行提供
・Android版のOpenCL対応
・JNIのサンプルを追加
----------------------------------------------------------
ailia SDK 1.1.1 (2019/06/21) における変更点

機能追加
・AILIAEnvironmentにbackendとpropsを追加
・ailiaSetInputBlobShape APIの追加
・MPSのInnerProductのGPU対応
・AVXに対応していない環境でSSE2を使用する機能の追加
・Flatten + InnnerProductが連続する場合のパフォーマンス改善
・Macのdylibにバージョン番号と電子署名を追加

不具合の修正
・MacのdylibでBLASを使用することができない不具合の修正
・MacOS 10.13.0でMPSが環境に列挙される問題を修正
・MacOS 10.7および10.8でdouble freeが発生する問題を修正
・DNNの中で発生した例外がエラーコード-128を返す問題を修正
・C++AMPで例外が発生したあとailiaDestroyでC++AMPからabortが呼ばれる問題を修正
・コア数が多い環境でシングルスレッドで動作する問題を修正

サンプル・ドキュメント
・PoseEstimatorのサンプルプログラムを追加
・サンプルプログラムのMac対応
・ailiaSummaryのコメントの引数順を修正
・APIの文字コードを明記
----------------------------------------------------------
```