# 파일별 라이선스·출처 / ファイル別ライセンス・出典

JittaKey 앱(iOS·Android)에 들어 있는 데이터 가운데, 원본 공개 조건이 있는 것과 JittaKey 가 만든 것의 목록입니다.
JittaKey アプリ（iOS・Android）に同梱しているデータのうち、原本の公開が条件となるものと、JittaKey が作成したものの一覧です。

라이선스 원문 / ライセンス本文:

- CC BY-SA 4.0: `NOTICES/LICENSE-CC-BY-SA-4.0.txt` (https://creativecommons.org/licenses/by-sa/4.0/legalcode)
- CC BY 4.0: `NOTICES/LICENSE-CC-BY-4.0.txt` (https://creativecommons.org/licenses/by/4.0/legalcode)

파일의 SHA-256 은 `third_party/SHA256SUMS` 에 있습니다. / 各ファイルの SHA-256 は `third_party/SHA256SUMS` にあります。

## 1. 고치지 않은 원본 / 無改変の原本

아래 파일은 받은 그대로이며 고치지 않았습니다. / 以下のファイルは入手したままで、改変していません。

| 경로 / パス | 내용 / 内容 | 출처 / 出典 | 라이선스 / ライセンス | 쓰는 앱 / 使用アプリ |
|---|---|---|---|---|
| `third_party/android-sumire/ngram/` (3 files) | N-gram 표 / N-gram テーブル | 일본어 Wikipedia, 아오조라 문고(저작권 만료 작품) / 日本語 Wikipedia、青空文庫（パブリックドメイン作品）. Sumire (JapaneseKeyboard) 5b74c8c 에 들어 있던 파일 / 同梱ファイル: https://github.com/KazumaProject/JapaneseKeyboard | CC BY-SA 4.0 | Android |
| `third_party/android-sumire/english/` (4 files) | 영어 사전 / 英語辞書 | WikiText (English Wikipedia). Sumire 5b74c8c 에 들어 있던 파일 / 同梱ファイル | CC BY-SA 4.0 | Android |
| `third_party/android-sumire/english_reading/` (3 files) | 영어 읽기 사전 / 英語読み辞書 | JMdict (https://www.edrdg.org/jmdict/j_jmdict.html), CMUdict, NGSL. Sumire 5b74c8c 에 들어 있던 파일 / 同梱ファイル | CC BY-SA 4.0 (JMdict), CMUdict notice | Android |
| `third_party/ios-azookey-tokenizer/` (7 files) | 토크나이저 데이터 / トークナイザーデータ | ku-nlp/gpt2-small-japanese-char: https://huggingface.co/ku-nlp/gpt2-small-japanese-char . AzooKeyKanaKanjiConverter 25a6346 `Sources/EfficientNGram/tokenizer/` 에 들어 있던 파일 / 同梱ファイル | CC BY-SA 4.0 | iOS |
| `third_party/models/zenz-v3.2-xsmall.gguf` | AI 변환 모델(Q5_K_M) / AI 変換モデル | Miwa-Keita: https://huggingface.co/Miwa-Keita/zenz-v3.2-xsmall-gguf (revision 4f5423f0) | CC BY-SA 4.0 | iOS, Android |

zenz-v3.2-xsmall 의 모델 카드는 2026-11-07 에 라이선스 표기가 Apache-2.0 에서 CC BY-SA 4.0 으로 바뀌었습니다(모델 파일은 그대로). JittaKey 는 CC BY-SA 4.0 조건을 따릅니다.
zenz-v3.2-xsmall のモデルカードは 2026-11-07 にライセンス表記が Apache-2.0 から CC BY-SA 4.0 に変更されました（モデルファイルは同一）。JittaKey は CC BY-SA 4.0 の条件に従います。

## 2. 가공한 파일 / 加工したファイル

| 경로 / パス | 내용 / 内容 | 출처 / 出典 | 라이선스 / ライセンス | 쓰는 앱 / 使用アプリ |
|---|---|---|---|---|
| `third_party/ios-kanji/kanji.sqlite3` | 읽기 → 한자 표 / 読み → 漢字テーブル | KANJIDIC2 (Jim Breen, https://www.edrdg.org/kanjidic/kanjd2index_legacy.html), JMdict (James William Breen, https://www.edrdg.org/jmdict/j_jmdict.html), Kanji alive (CC BY 4.0, https://github.com/kanjialive/kanji-data-media) 를 가공 / を加工 | CC BY-SA 4.0 | iOS |

만든 방법은 `NOTICES/kanji-sqlite3.md` 에 있습니다. / 作成方法は `NOTICES/kanji-sqlite3.md` にあります。

## 3. JittaKey 가 만든 데이터 / JittaKey が作成したデータ

| 경로 / パス | 내용 / 内容 | 라이선스 / ライセンス |
|---|---|---|
| `jittakey/vocabulary.csv`, `jittakey/phrases.csv` | JittaKey 자체 어휘·상용구 / 独自語彙・定型文 | CC BY 4.0, 출처 표시 / クレジット: JittaKey (`jittakey/LICENSE`) |
| Releases `jittakey-data-*` | 위 두 파일로 만든 앱 갱신 팩 / 上記 2 ファイルから生成した更新パック | CC BY 4.0, JittaKey |
