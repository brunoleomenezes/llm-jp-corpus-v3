[README in Japanese](https://gitlab.llm-jp.nii.ac.jp/datasets/llm-jp-corpus-v3/-/blob/main/README-ja.md)

# LLM-jp Corpus v3

This dataset is a corpus consisting of Japanese, English, code, and a small amount of Chinese and Korean text, intended for pretraining large language models. It was created by [LLM-jp](https://llm-jp.nii.ac.jp/)'s corpus building working group (WG) and used to pretrain the [LLM-jp-3 models](https://huggingface.co/llm-jp/llm-jp-3-13b).

## Dataset Structure and Details
This dataset has the following structure. Each directory contains multiple jsonl.gz files.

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
( ) : Number of tokens based on llm-jp-tokenizer v3

Each jsonl has a `text` key, which is the main body of text, and a `meta` key, which contains additional information, such as document id and url.

The details of each directory are shown below.
- ja_cc
    - A Japanese corpus that was extracted and filtered from the whole of [Common Crawl](https://commoncrawl.org/).
    - The filtering process was conducted using [Uzushio](https://github.com/WorksApplications/uzushio).
        - `level0` does not contain duplicate pages.  
        - `level1` can contain pages with slightly duplicate content, but mostly novel ones.  
        - `level2` can also contain pages with small duplicate parts, separate from level1, but most are unique.
    - The filtering settings actually used can be found [here](https://github.com/WorksApplications/uzushio/blob/main/scripts/pipeline_03a.conf). 
    - For details, please refer to [these Qiita articles](https://qiita.com/eiennohito/items/0774662332778c27116f).
- ja_warp_html/ja_warp_pdf
    - Texts crawled and extracted from websites based on URLs collected by [the Web Archiving Project](https://warp.ndl.go.jp/) (WARP) of the National Diet Library (NDL). The URL list was provided by NDL.
        - `ja_warp_pdf/e0`: Texts extracted from PDFs created in Word, TeX, or Ichitaro.
        - `ja_warp_pdf/e0.2`: Texts extracted from PDFs created in PowerPoint, Excel, etc.
- ja/ja_wiki
    - Japanese Wikipedia (20230720 version)
- kaken
    - Text of outline for each research project from [KAKEN](https://kaken.nii.ac.jp/) (Grants-in-Aid for Scientific Research Database).

- en
    - en_wiki
        - English Wikipedia (20230720 version)
    - en_dolma
        - A portion of the [Dolma](https://huggingface.co/datasets/allenai/dolma) dataset, consisting of English web content, academic publications, books, and more.
- ko/ko_wiki
    - Korean Wikipedia
- zh/zh_wiki
    - Chinese Wikipedia
- code/code_stack
    - [the Stack v1](https://huggingface.co/datasets/bigcode/the-stack)

To pretrain the LLM-jp-3 models, we used a dataset consisting of 2.1T tokens, with 2 epochs for ja_cc, ja_warp_html, ja_warp_pdf/e0, ja_wiki, and kaken, and 1 epoch for everything else.

## Change log
- [2024/11/22] Added missing data to `code/code_stack/train_131.jsonl.gz, train_136.jsonl.gz` for improved dataset completeness.

- [2024/09/28] Initial release

## References
- *Uzushio: A Distributed Huge Corpus Processor for the LLM Era.* Arseny Tolmachev, Masayoshi Hayashi, Takuro Niitsuma, Rintaro Enomoto, Hao Wang, Shuhei Kurita, Daisuke Kawahara, Kazuma Takaoka, and Yoshitaka Uchida. NLP2024. [PDF](https://www.anlp.jp/proceedings/annual_meeting/2024/pdf_dir/P3-25.pdf)

- *Investigating Web Corpus Filtering Methods
for Language Model Development in Japanese.* Rintaro Enomoto, Arseny Tolmachev, Takuro Niitsuma, Shuhei Kurita, and Daisuke Kawahara. NAACL SRW 2024. [PDF](https://aclanthology.org/2024.naacl-srw.18.pdf)

- *Uzushio: a preprocessing tool for LLM pretraining corpora.* Arseny Tolmachev. [Qiita](https://qiita.com/eiennohito/items/0774662332778c27116f)

## License
- Common Crawl: [ODC-BY](https://opendatacommons.org/licenses/by/1-0/) (By using this dataset, you are also bound by the [Common Crawl terms of use](https://commoncrawl.org/terms-of-use).)
- KAKEN, WARP HTML/PDF: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- Wikipedia: [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/deed.ja)
- Dolma: [ODC-BY](https://opendatacommons.org/licenses/by/1-0/)
- Stack: License per repository

**Note:** This dataset is distributed from servers within Japan to ensure it is subject to Japanese copyright law.
While usage, including redistribution, is permitted within the scope of the license,
please be aware that Japanese copyright law does not apply if redistributed from servers outside of Japan.

## Acknowledgements
- The text extraction process of this work was supported by JST PRESTO JPMJPR20C2 and JSPS KAKENHI JP22K17983.
- To filter low-quality contents, the document compression rate was used. This idea was proposed by Yusuke
Oda at one of the LLM-jp corpus building WG meetings.
- The URL list of websites collected by WARP was provided by NDL.
- The text of outline for each research project from KAKEN, which is operated by NII, was used.

## Contact
If you have any requests, such as to delete a document from the corpus, please contact us by email at llm-jp-corpus (at) nii.ac.jp.
