```
ailia Tokenizer Release Note

1.7.0 2026/10/31
・C API / Unity API / JNI API / Flutter API
　・AILIA_TOKENIZER_TYPE_QWEN2を追加
　・ailiaTokenizerAddSpecialTokensに登録済みのトークンを追加した場合は無視されるように変更
・JNI
　・openAddedTokensFile/openTokenizerConfigFile/addSpecialTokens APIを追加
　・encodeWithSpecialTokens APIを追加
　・decode/decodeWithSpecialTokens APIを追加
　・絵文字などサロゲートペアを含むテキストが正しく扱われない問題を修正
・Python API
　・Qwen2Tokenizerを追加
・Flutter API
　・openFileでaddedTokensFile/tokenizerConfigFileに対応
　・encodeWithSpecialTokens APIを追加
　・decodeWithSpecialTokens APIを追加
・ビルド環境更新
　・macOSのビルド環境をmacos-15に更新
　・macOSのDeployment Targetを12.0に設定
　・Androidのバイナリにstripを適用しサイズを削減

1.6.1 2026/07/08
・C API
　・Arm Windows対応
・Python API
　・Arm Windows対応
・ドキュメント
　・JNIのドキュメントを追加

1.6.0 2026/01/18
・C API
　・AILIA_TOKENIZER_TYPE_GEMMAを追加
　・AILIA_TOKENIZER_TYPE_XLM_ROBERTAでailiaTokenizerOpenAddedTokensFileに対応
・Python API
　・GemmaTokenizerを追加
　・XLMRobertaTokenizerでadded_tokens.jsonに対応

1.5.1 2026/01/01
・ビルド環境更新
　・Androidのシンボルの非公開化
　・macOSのビルド環境をmacos-14に更新
・ドキュメント
　・Python APIのドキュメントを強化

1.5.0 2025/07/03
・機能追加
　・Android版にJNI APIを追加
・ビルド環境更新
　・Androidの16KBページサイズ対応
　・macOSのビルド環境をmacos-13に更新
　・Windowsのビルド環境をwindows-2022に更新
　・Linuxのビルド環境をUbuntu22.04に更新

1.4.0 2024/10/16
・C API
　・ailiaTokenizerAddSpecialTokens APIの追加
・Python API
　・add_special_tokens APIのPad以外への対応
・Unity API
　・AddSpecialTokens APIの追加
　・エラー発生時にログを出力する機能を追加

1.3.1 2024/09/19
・C API
　・BERT（WordPiece）において、max_input_chars_per_wordの判定基準をASCIIからUTF32に修正
　・BERT（WordPiece）において、句読点検知のテーブルに不足する文字がある問題を修正
・Python API
　・mypyのlintが通るようにassertを追加

1.3.0 2024/08/02
・C API
　・ailiaTokenizerEncodeWithSpecialTokens、ailiaTokenizerDecodeWithSpecialTokens APIを追加
　・ailiaTokenizerOpenAddedTokens APIを追加
　・ailiaTokenizerGetWordIDs、ailiaTokenizerGetCharStarts、ailiaTokenizerGetCharEnds APIを追加
　・AILIA_TOKENIZER_TYPE_BERT_UNCASEDとAILIA_TOKENIZER_TYPE_BERT_CASEDをAILIA_TOKENIZER_TYPE_BERTに統合
　・AILIA_TOKENIZER_TYPE_GPT2、AILIA_TOKENIZER_TYPE_LLAMAを追加
・Python API
　・decodeでskip_special_tokensに対応
　・encodeでsplit_special_tokens、text_pair、padding="max_length"、truncation="only_first"および"only_second"に対応
　・encode_plus、batch_encode_plus、batch_decodeに対応
・Unity API
　・EncodeWithSpecialTokens、DecodeWithSpecialTokens APIを追加
・高速化
　・WhisperやClipのbpeの処理の高速化
・APIの一貫性の向上
　・BERTのEncodeではSpecialTokenの符号化は行わず、
　　EncodeWithSpecialTokenの場合のみSpecialTokenの符号化を行うように修正
・不具合修正
　・WhisperのVocabの最終要素が空文字になっていない問題を修正
　・Windowsのバージョンリソースの表記を修正
　・AILIA_TOKENIZER_BERTかつUNCASEDの場合に濁音が入力された場合に濁音の削除がされない問題を修正

1.2.0 2024/07/19
・機能追加
　・AILIA_TOKENIZER_TYPE_BERT_UNCASEDおよびAILIA_TOKENIZER_TYPE_BERT_CASEDを追加
　・Python APIの追加
・TransformersのAPIとの一貫性の向上
　・AILIA_TOKENIZER_TYPE_WHISPER、AILIA_TOKENIZER_TYPE_BERT_JAPANESE_WORDPIECE、AILIA_TOKENIZER_TYPE_BERT_JAPANESE_CHARACTERの
　　Encodeの出力の先頭と末尾に[CLS]と[SEP]を加えるように修正
　・AILIA_TOKENIZER_TYPE_BERT_JAPANESE_WORDPIECE、AILIA_TOKENIZER_TYPE_BERT_JAPANESE_CHARACTERの
　　Decodeの出力の単語区切りにスペースを加えるように修正
　・AILIA_TOKENIZER_CLIP、AILIA_TOKENIZER_T5、AILIA_TOKENIZER_TYPE_ROBERTAのDecodeの出力にSpecialTokenを含めないように修正
　・AILIA_TOKENIZER_CLIPのDecodeの出力にclean_up_tokenization_spacesを適用

1.1.2 2024/06/14
・CLIPにおいてiとnの文字が連続した場合に本来結合されるべきトークンが分割される問題を修正
・JetsonにおいてailiaTokenizerOpenMergeFileを呼び出すとOut of memoryになる問題を修正

1.1.1　2024/06/02
・Windows環境においてailiaTokenizerOpenModelFileWに日本語パスを与えた場合に、
　ファイルが開けない問題を修正

1.1.0 2024/03/12
・AILIA_TOKENIZER_TYPE_ROBERTAを追加
・iOSのSimulatorビルドを追加

1.0.0 2024/01/15
・Bert JapaneseにNFKCの正規化を追加
・Japanese CLIP対応

0.9.2 2023/07/31
・Jetsonのバイナリを追加
・AILIA_TOKENIZER_TYPE_T5を追加

0.9.1 2023/06/14
・MecabとSentencePieceを使用したTokenizeに対応
・UnityPluginのUTF8.GetBytesにNULL文字を付与

0.9.0 2023/05/11
・初版

```