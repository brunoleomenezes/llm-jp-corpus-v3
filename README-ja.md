[README in English](https://gitlab.llm-jp.nii.ac.jp/datasets/llm-jp-corpus-v3/-/blob/main/README.md?ref_type=heads)

# LLM-jp Corpus v3
このデータセットは、大規模言語モデルを事前学習するための日本語・英語・コードと少量の中国語、韓国語からなるコーパスです。 [LLM-jp](https://llm-jp.nii.ac.jp/)のコーパス構築ワーキンググループ(WG)が作成し、[LLM-jp-3モデル](https://huggingface.co/llm-jp/llm-jp-3-13b)の事前学習に用いました。 

# データセットの構造・詳細
データセットの構造は以下の通りです。 各ディレクトリには複数のjsonl.gzファイルがあります。

```
. (Total File Size : 2.7TB) (Total token # : 1.7T) 
├── code (114B)
│   └── code_stack
├── en (950B)
│   ├── en_dolma (945B)
│   │   ├── c4 (181B)
│   │   ├── cc-head (608B)
│   │   ├── gutenberg (5.5B)
│   │   ├── pes2o (62B)
│   │   ├── reddit (83B)
│   │   └── wiki (3.9B)
│   └── en_wiki (4.7B)
├── ja (592B)
│   ├── ja_cc (381B)
│   │   ├── level0
│   │   ├── level1
│   │   └── level2
│   ├── ja_warp_html (1.3B)
│   │   ├── level0
│   │   ├── level1
│   │   └── level2
│   ├── ja_warp_pdf (207B)
│   │   ├── e0
│   │   └── e0.2
│   ├── ja_wiki (1.3B)
│   └── kaken (0.9B)
├── ko (0.8B)
│   └── ko_wiki
└── zh (0.3B)
    └── zh_wiki  
```
( ) : llm-jp-tokenizer v3によるトークン数

それぞれのjsonlファイルは、テキスト内容の`text`キーと、文書idやurlなどの追加情報を含む`meta`キーで構成されています。

各ディレクトリの詳細を以下に示します。
- ja
    - ja_cc
        - [Common Crawl](https://commoncrawl.org/)全量からテキスト抽出、フィルタリングした日本語コーパス
        - フィルタリングには[Uzushio](https://github.com/WorksApplications/uzushio)を利用
            - `level0`: 重複ページを含まない
            - `level1`: 少量の重複部分があるページが含まれる可能性があるが、ほとんどはユニーク
            - `level2`: level1とは別に少量の重複部分があるページが含まれる可能性があるが、ほとんどはユニーク
        - 実際に使用したフィルタリング設定は[ここ](https://github.com/WorksApplications/uzushio/blob/main/scripts/pipeline_03a.conf)を参照
        - 詳細は[これらのQiita記事](https://qiita.com/eiennohito/items/0774662332778c27116f)を参照
    - ja_warp_html/ja_warp_pdf
        - 国立国会図書館[インターネット資料収集保存事業](https://warp.ndl.go.jp/)（WARP）で収集されたWebサイトのURL (当該URLリストは同館から提供) を基にクロールし抽出したテキスト
            - `ja_warp_pdf/e0`: Word, TeX, 一太郎で作成されたPDFから抽出したテキスト
            - `ja_warp_pdf/e0.2`: PowerPointやExcelなどで作成されたPDFから抽出したテキスト
    - ja_wiki
        - 日本語Wikipedia (20230720版)
    - kaken
        - [KAKEN](https://kaken.nii.ac.jp/) (科学研究費助成事業データベース) における各研究課題の概要テキスト
- en
    - en_wiki
        - 英語Wikipedia (20230720版)
    - en_dolma
        - 英語のWebコンテンツ、学術出版物、書籍などからなる[Dolma](https://huggingface.co/datasets/allenai/dolma)データセットの一部
- ko/ko_wiki
    - 韓国語Wikipedia
- zh/zh_wiki
    - 中国語Wikipedia
- code/code_stack
    - [the Stack v1](https://huggingface.co/datasets/bigcode/the-stack)

LLM-jp-3モデルの事前学習には、日本語のja_cc, ja_warp_html, ja_warp_pdf/e0, ja_wiki, kakenについて2エポック、それ以外を1エポックとした2.1Tトークンからなるデータセットを用いました。

## Chnage log
- [2024/11/22] Added missing data to `code/code_stack/train_131.jsonl.gz, train_136.jsonl.gz` for improved dataset completeness.

- [2024/09/28] Initial release

## 参考文献
- *Uzushio: A Distributed Huge Corpus Processor for the LLM Era.* Arseny Tolmachev, Masayoshi Hayashi, Takuro Niitsuma, Rintaro Enomoto, Hao Wang, Shuhei Kurita, Daisuke Kawahara, Kazuma Takaoka, and Yoshitaka Uchida. NLP2024. [PDF](https://www.anlp.jp/proceedings/annual_meeting/2024/pdf_dir/P3-25.pdf)

- *Investigating Web Corpus Filtering Methods
for Language Model Development in Japanese.* Rintaro Enomoto, Arseny Tolmachev, Takuro Niitsuma, Shuhei Kurita, and Daisuke Kawahara. NAACL SRW 2024. [PDF](https://aclanthology.org/2024.naacl-srw.18.pdf)

- *Uzushio: a preprocessing tool for LLM pretraining corpora.* Arseny Tolmachev. [Qiita](https://qiita.com/eiennohito/items/0774662332778c27116f)

# ライセンス
- Common Crawl: [ODC-BY](https://opendatacommons.org/licenses/by/1-0/) (このデータセットを利用する場合は、 [Common Crawl terms of use](https://commoncrawl.org/terms-of-use) にも従う必要があります。)
- KAKEN, WARP HTML/PDF: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- Wikipedia: [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/deed.ja)
- Dolma: [ODC-BY](https://opendatacommons.org/licenses/by/1-0/)
- the Stack: リポジトリごとのライセンス

本データセットは日本著作権法を適用するため、日本国内のサーバから配布しています。ライセンスの範囲内で再配布を含む利用が可能ですが、日本国外のサーバから再配布する場合には日本著作権法が適用されませんので、ご注意ください。

## 謝辞
- 本研究のテキスト抽出処理は、JST PRESTO JPMJPR20C2およびJSPS科研費JP22K17983によって支援されました。
- Uzushioにおける低品質コンテンツのフィルタリングに文書圧縮率を使用しました。このアイデアは、LLM-jpコーパス構築WGで小田悠介氏によって提案されました。
- WARPで収集されたWebサイトのURLリストは国立国会図書館から提供いただきました。
- 国立情報学研究所のKAKENにおける各研究課題の概要テキストを使用しました。

## 問合せ先
コーパスからの文書削除などのご要望がありましたら、llm-jp-corpus (at) nii.ac.jp にメールで連絡をお願いします。
