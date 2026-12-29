# kanji.sqlite3 를 만든 방법 / kanji.sqlite3 の作成方法

`third_party/ios-kanji/kanji.sqlite3` 는 JittaKey iOS 앱에 들어 있는 파일 그대로입니다. 아래 공개 사전을 가공해 만든 것이라 CC BY-SA 4.0 으로 공개합니다.
`third_party/ios-kanji/kanji.sqlite3` は JittaKey iOS アプリに同梱しているファイルそのものです。以下の公開辞書を加工して作成したため、CC BY-SA 4.0 で公開します。

## 원본 / 原本

| 사전 / 辞書 | 버전 / バージョン | 저작자 / 著作者 | 라이선스 / ライセンス |
|---|---|---|---|
| KANJIDIC2 (`kanjidic2.xml`) | database_version 2025-111 | Jim Breen / Electronic Dictionary Research and Development Group | CC BY-SA 4.0 |
| JMdict (`JMdict_e.xml`) | 2025-05-27 | James William Breen / Electronic Dictionary Research and Development Group | CC BY-SA 4.0 |
| Kanji alive (`ka_data.csv`) | — | Kanji alive team, https://github.com/kanjialive/kanji-data-media | CC BY 4.0 |

EDRDG 라이선스 안내 / EDRDG ライセンス案内: https://www.edrdg.org/edrdg/licence.html

## 바꾼 것 / 変更点

- 세 원본에서 읽기(히라가나)와 표기(한자)만 뽑아, 읽기 하나에 표기들을 이어 붙인 표로 만들었습니다. KANJIDIC2 의 음독은 히라가나로 바꿔 넣었습니다. 같은 표기가 한 읽기에 여러 번 들어 있을 수 있습니다.
  3 つの原本から読み（ひらがな）と表記（漢字）だけを取り出し、読み 1 件に表記を連結したテーブルにしました。KANJIDIC2 の音読みはひらがなに変換して収録しています。同じ表記が 1 つの読みに複数回入っている場合があります。
- 그 밖의 정보(뜻, 품사, 획수 등)는 넣지 않았습니다.
  その他の情報（語義、品詞、画数など）は含めていません。

## 구조 / 構造

SQLite 3, 표 1개 / テーブル 1 個, 158,006 행 / 行.

```sql
CREATE TABLE "kanjis" ("reading" TEXT PRIMARY KEY NOT NULL, "literals" TEXT NOT NULL);
```

- `reading`: 읽기(히라가나) / 読み（ひらがな）
- `literals`: 그 읽기의 표기를 U+E001 로 구분해 이어 붙인 문자열 / その読みの表記を U+E001 区切りで連結した文字列
