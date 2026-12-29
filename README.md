# 《眼目明辨》（衣關甫軒口授，衣關順菴撰述，文化七年序，千葉大學附屬圖書館亥鼻分館，國書 300054665） / Ganmoku meiben — Ophthalmology in Edo Japan (1810 Preface, Chiba 64301)

《眼目明辨》是江戶時代的眼科書，由衣關甫軒口授、衣關順菴撰述。千葉大學附屬圖書館亥鼻分館藏本 64301 有文化七年（1810）序。書中從眼球圖與眼部構造談起，再以眼瞼、睫毛、淚管等部位編排病名，可供比對近世日本的眼科分類、醫學用語與圖文關係。

一冊 46 幅均可定位原圖，提供逐欄本、閱讀本、TXT、JSON、TSV、TEI XML 與 PDF。兩份獨立 AI 讀稿經逐欄回圖裁定，附校訂紀錄。疑讀另標，未經人工全文校訂。

Ganmoku meiben is an Edo-period work on ophthalmology based on the teaching of 衣關甫軒 and written by 衣關順菴. The copy at Chiba University Library, Inohana Branch (64301), has a preface dated 1810. A diagram of the eye and descriptions of its structures accompany a classification that includes disorders of the eyelids, eyelashes and tear ducts. The text supports research on ophthalmic terminology, medical illustration and the organization of knowledge in early nineteenth-century Japan.

All 46 frames link to their images. The release includes column and reading editions in TXT, JSON, TSV, TEI XML and PDF. Two independent AI readings checked against the image, with a decision log. Doubtful readings are marked. No full human collation.

**v0.2.0** · [本版下載](https://github.com/poplolioi11/chiba-300054665-ganmoku-meiben/releases/tag/v0.2.0) · [書誌](https://kokusho.nijl.ac.jp/biblio/300054665) · [IIIF](https://kokusho.nijl.ac.jp/biblio/300054665/manifest) · [GitHub](https://github.com/poplolioi11/chiba-300054665-ganmoku-meiben)

## 閱讀與查證 · Reading and verification



[閱讀 PDF](reading.pdf)　[分幅文字](reading.txt)　[無幅號文字 · One line per column](continuous.txt)　[逐欄本](columns.txt)　[原圖索引](frames.tsv)

本冊存 838 個逐欄單元，閱讀版取其中 824 個。先讀 003 的墨書和序。008 左面至 009 右面是目錄，009 左面進入卷首，010、011 有眼球圖。圖中文字依原圖所見另錄。第 009 幅左面第二格有兩行，對應兩個單元。第 010 幅左面上方的橫題排在右側直題之後。原圖有 837 個欄位，這兩處的對照請見 [欄位對照表](column-regions.tsv)。第 005 至 006 幅草書多處待考，合略字 𪜈 需支援擴展漢字的字型。文字次序無法表示圖中各線所指，研究圖示請核對[逐幅原圖](frames.tsv)。

044 右面刻「眼目明辨初編終」，左面是文會堂藏刻略目。045 為同一開面的另一張影像，左下書角掀起，露出背面的痕跡。[逐欄本](columns.tsv)並存兩幅，閱讀版只用 044。書名相近的《眼目明鑑》是另一部書。

第044画像と第045画像は同じ見開きで、後者は紙の左下をめくった状態です。通読用の本文では重複する第045画像を省きました。図中の文字は原図と照らし合わせてください。

The table of contents spans 008L to 009R. The text begins on 009L. For the layout of the eye diagrams, follow the links to 010 and 011. The last opening shows the end of the first part and a publisher’s list. Frame 045 shows the same opening as 044 with a corner lifted. The column transcription retains both views, while the reading edition uses 044 only.

To locate a column, join the two region tables on frame, side and observed_index. Marginal regions do not add to the column count. The PDF links each page to the source image and the continuous text places one column on each line.

- [版面索引](regions.tsv) 列各幅的圖像區域。x、y 自左上起算，w、h 為寬及高，按 view_width、view_height 與原圖尺寸的比例換算。observed_index 為獨立版面觀察順序。邊界是估計值。
- The region index gives estimated rectangles in pixels on scaled views. It does not supply individual character coordinates.
- [small-text.tsv](small-text.tsv) 列 123 段欄內成對的〔 〕，包括小標題、夾注及小字。小字與旁注保留原錄。start、end 以逐欄原字串 Unicode 碼位從零起算，含括號，終點不含。depth 1 為最外層，2 為其內的註記。欄內位置與讀序不推定為單字座標。
- This index covers paired brackets within a column, including short headings and annotations. Glosses and side notes retain their original readings. The offsets include the brackets and count Unicode code points from zero with an exclusive end. Nested notes have greater depth. Column positions do not specify individual glyph coordinates.

## 檔案與限制 · Files and limitations

- [book.json](book.json) 與 [columns.tsv](columns.tsv) 保存逐欄文字。[book.tei.xml](book.tei.xml) 以 pb 標幅、ab 標欄或項目、hi 標欄內成對的〔 〕、unclear 標暫讀、gap 標未辨。XML 已解析及核對字串，未作專門 TEI schema 認證。
- [uncertainty.tsv](uncertainty.tsv) 索引 135 組行內標記，offset 自欄首第 0 個 Unicode 碼位起，含編輯符號。另見 [annotations.tsv](annotations.tsv) 所列 124 則逐幅說明，兩表可重疊，不可相加為錯字數。
- [frames.tsv](frames.tsv) links each IIIF canvas and the source image used for review. SHA-256 values describe those image bytes. [statistics.json](statistics.json) counts marked spans and notes separately.
- [changes.json](changes.json) 列逐題處理與圖像定位，含保留及待核。對讀[初錄版](https://github.com/poplolioi11/chiba-300054665-ganmoku-meiben/tree/v0.1.0)。 The review log records editorial decisions, including unchanged and unresolved readings.
- JSON and TSV retain the marked columns. TEI XML was parsed and checked against them without a formal TEI schema validation. The uncertainty index counts marked spans from offset zero within each column. Frame notes may overlap with those spans. Neither count measures errors.

## Methods

<p>兩份獨立 AI 讀稿分開封存，逐幅對照原圖，保留校記與疑讀。逐幅區分右面、左面及實體直欄，保留原書漢字、片假名、句讀與小字。圖中文字與相鄰正文分別定位，館印、透背和紙張缺損另記。閱讀版依原書欄序排列。</p><p>Two independent AI readings were checked against the scans. Decisions and uncertainties are recorded. Each opening is divided into right and left pages and vertical columns. Historical characters, katakana, punctuation and small print are retained. Diagram labels are distinguished from surrounding text. Seals, show-through and paper damage are noted separately. The reading edition follows the original sequence.</p>

## Notes

<p>千葉大學附屬圖書館亥鼻分館，DIG-CBUL-10263，函號 64301。文化七年為序年，未據此推定此冊刷印時間。圖形請對讀館方原圖。僅供歷史研究。</p><p>Chiba University Library, Inohana Branch, DIG-CBUL-10263, shelf number 64301. The year 1810 dates the preface. The printing date of this copy is not inferred from it. See the source images for the drawings. For historical research only.</p>

無人工全文雙校、專家審定或準確率測量。字形以可編碼近似形式表達。影像與私人工作檔未附，未提供完整重跑流程。Independent AI readings may share errors. No expert certification, accuracy estimate or complete reproduction workflow is provided.

## 引用和訂正 · Citation and corrections

曲宸宇（Chen-Yu Chu）整理。Chu, Chen-Yu (2026). *《眼目明辨》（衣關甫軒口授，衣關順菴撰述，文化七年序，千葉大學附屬圖書館亥鼻分館，國書 300054665） / Ganmoku meiben — Ophthalmology in Edo Japan (1810 Preface, Chiba 64301)*. v0.2.0. GitHub. https://github.com/poplolioi11/chiba-300054665-ganmoku-meiben/releases/tag/v0.2.0

請透過 [GitHub Issues](https://github.com/poplolioi11/chiba-300054665-ganmoku-meiben/issues) 提供版本、幅欄、現讀、建議讀法與原圖依據。Use the version URL and column ID to report a correction. See [rights](LICENSE.md).
