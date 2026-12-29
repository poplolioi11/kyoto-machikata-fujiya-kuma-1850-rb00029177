# 京都大學附屬圖書館藏《寺請状之叓（ふじ屋くま）》包紙及本紙（嘉永三年，RB00029177）

A Kyoto temple certificate for Fujiya Kuma and its wrapper, 1850 (Kyoto University Main Library, RB00029177)

**v0.2.0 · 曲宸宇 / Chu, Chen-Yu** · [ORCID](https://orcid.org/0009-0003-9738-6914)

京都町方文書中有一張寫著「寺請状」的包紙。包內的證明記載一位借住者的宗旨，還列出若有人提出控訴，寺院對町中與家主負有的責任。這份轉錄依次呈現包紙及本紙，保留行間小字、寫得較淡的承諾條款與署名旁的寺院地址，供查考幕末京都借宅與宗教登記的關係。

A wrapper marked 寺請状 accompanies a certificate from a Kyoto temple. The certificate records the religious affiliation of a tenant and describes how the temple would respond to an accusation affecting the household and town. The transcription distinguishes the wrapper, the main clauses, smaller writing and the address beside the temple signature. It flags a difficult reading of the date and the tenant’s name.

## 查讀順序 / Reading the documents

| 影幅 | Document | 館藏定位 |
| --- | --- | --- |
| [p001](https://rmda.kulib.kyoto-u.ac.jp/iiif/RB00029177/canvas/p1) | 包紙 · Wrapper | GB/374/キ1/F-102 |
| [p002](https://rmda.kulib.kyoto-u.ac.jp/iiif/RB00029177/canvas/p2) | 寺請狀 · Certificate | GB/374/キ1/F-102 |

2 幅，21 個轉錄單元，21 筆疑讀，1 筆缺口。此數量按標記計，不能推算字元正確率。

2 image(s), 21 transcription units, 21 uncertainty annotations and 1 gaps. Annotation counts do not measure character accuracy.

以同一組固定影像作兩次互不參照的 AI 讀錄，兩稿分別保存後逐幅對圖，核對欄序、署名、印記，以及兩次讀錄相同但仍可能誤判的字。辨讀使用 Google Gemini 經 Antigravity 執行，整理及圖文查核由 OpenAI Codex 輔助。保留疑讀與缺口，未經人工全文校勘。

Google Gemini via Antigravity produced two independent readings of the same source material. After the readings were frozen, each image was checked against both accounts, including agreements, column order, signatures and seals. OpenAI Codex assisted with verification and editing. Uncertain readings remain explicit. The transcription has not undergone full human collation.

## 檔案 / Files

- `document.json` 依影幅列出欄位、來源、位置及疑讀。Use the column ID and canvas link to locate a reading.
- `text.txt` 保留各層文字。`text-reading.txt` 依讀序顯示文書文字，另層標籤及印記見原字版。引用前請先查 NOTES.md 的逐欄疑讀表。See NOTES.md for the annotated readings before quoting.
- `text.tei.xml` 以 pb、seg 連結影幅和欄號。The TEI and JSON share column identifiers.
- `source-annotations.tsv` 僅列另編碼的原件句讀，無獨立編碼時只留表頭。Seals are separate text units or described in the image notes.
- `NOTES.md`、`METHODS.md`、`RIGHTS.md` 記錄底本、限制和權利。See these files for scope, method and rights.
- `CITATION.cff`、`SHA256SUMS` 提供引用資訊和檔案檢查碼。Cite the version and column. Check the extracted files with `shasum -a 256 -c SHA256SUMS`.

[京都大学附属図書館所蔵 / Source](https://rmda.kulib.kyoto-u.ac.jp/item/rb00029177) · [IIIF](https://rmda.kulib.kyoto-u.ac.jp/iiif/metadata_manifest/RB00029177/manifest.json) · [訂正 / Corrections](https://github.com/poplolioi11/kyoto-machikata-fujiya-kuma-1850-rb00029177/issues)

訂正請附欄號、影幅與字形依據。For corrections, identify the column, source image and visible evidence.
