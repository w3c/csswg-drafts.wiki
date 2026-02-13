## vert
- MVO values are "[draft#5 + Consolidated feedback, rev 5](vert20120606)" + discussed with fantasai
- vert column consists of one code per font:
  - "V" means the font has both horizontal and vertical glyphs for the code point
  - "H" menas the font has a horizontal glyph only for the code point.
  - "n" or a space means the font does not have a glyph.
- Note that "V" does not necessarily mean the glyph is rotated:
  - Some has other transforms than rotation.
  - Some has different layout within the glyph.
  - Some has the same glyph? U+FF01 for instance looks identical, but may have slightly different offset.
- Fonts are:
  - MS Gothic
  - Meiryo
  - Hiragino Sans GB W3 Regular (OS X)
  - Kozuka Gothic Pro Regular
  - Morisawa Gothic MB101 Pr6 Regular
  - Morisawa Ryumin Pr6 Regular
  - MingLiu (Traditional Chinese)
  - MS JhengHei (Traditional Chinese)
  - SimSun (Simplified Chinese)
  - MS YaHei (Simplified Chinese)
## Notes on Windows Standard Fonts
| Script | Pre-Vista | ClearType |
| --- | --- | --- |
| Japanese | MS Gothic, MS Mincho | Meiryo |
| Traditional Chinese | MingLiu | Microsoft JhengHei |
| Simplified Chinese | SimSun | Microsoft YaHei |

- Vista added East Asian ClearType fonts. But for the reasons below, new fonts are not simple replacement of old fonts, and MS Mincho is still the primary document font today in Japanese for instance. Not sure if the situation is similar in Traditional/Simplified Chinese.
  - Meiryo is designed for use in UI and therefore has its metrics set for UI to look better without changing code. This sometimes cause problems to use in documents.
  - They don't have its serif-version counterpart. Authors tend to prefer self for documents, and more so in vertical flow.
- Fonts may have different vert table depends on its versions.
  - MingLiu was known not to have vert table, but one in Windows 8 RP does.
  - Chinese doesn't require as many code points to be transformed as Japanese does, so they used to rely on vertical presentation forms in [FE10-FE1F](http://www.unicode.org/charts/PDF/UFE10.pdf) and [FE30-FE44/FE47-FE48](http://www.unicode.org/charts/PDF/UFE30.pdf) rather then vert.
- [Full list of Windows standard fonts is available in wikipedia](http://en.wikipedia.org/wiki/List_of_Microsoft_Windows_fonts)
## Filtered by where MVO=T*
### T
| Unicode | Char | Name | Block | Cat | MS | CSS | vert |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [U+201C](http://www.fileformat.info/info/unicode/char/0201C/index.htm) | “ | LEFT DOUBLE QUOTATION MARK | General Punctuation | Pi | T | R | HVVHHHVVVV |
| [U+201D](http://www.fileformat.info/info/unicode/char/0201D/index.htm) | ” | RIGHT DOUBLE QUOTATION MARK | General Punctuation | Pf | T | R | HHVHHHVVVV |
| [U+201E](http://www.fileformat.info/info/unicode/char/0201E/index.htm) | „ | DOUBLE LOW-9 QUOTATION MARK | General Punctuation | Ps | T | R | HHnHHHHHHH |
| [U+201F](http://www.fileformat.info/info/unicode/char/0201F/index.htm) | ‟ | DOUBLE HIGH-REVERSED-9 QUOTATION MARK | General Punctuation | Pi | T | R | HH |

### Tr
| Unicode | Char | Name | Block | Cat | MS | CSS | vert |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [U+3008](http://www.fileformat.info/info/unicode/char/03008/index.htm) | 〈 | LEFT ANGLE BRACKET | CJK Symbols and Punctuation | Ps | TR | Tr | VVVVVVVVVV |
| [U+3009](http://www.fileformat.info/info/unicode/char/03009/index.htm) | 〉 | RIGHT ANGLE BRACKET | CJK Symbols and Punctuation | Pe | TR | Tr | VVVVVVVVVV |
| [U+300A](http://www.fileformat.info/info/unicode/char/0300A/index.htm) | 《 | LEFT DOUBLE ANGLE BRACKET | CJK Symbols and Punctuation | Ps | TR | Tr | VVVVVVVVVV |
| [U+300B](http://www.fileformat.info/info/unicode/char/0300B/index.htm) | 》 | RIGHT DOUBLE ANGLE BRACKET | CJK Symbols and Punctuation | Pe | TR | Tr | VVVVVVVVVV |
| [U+300C](http://www.fileformat.info/info/unicode/char/0300C/index.htm) | 「 | LEFT CORNER BRACKET | CJK Symbols and Punctuation | Ps | TR | Tr | VVVVVVVVVV |
| [U+300D](http://www.fileformat.info/info/unicode/char/0300D/index.htm) | 」 | RIGHT CORNER BRACKET | CJK Symbols and Punctuation | Pe | TR | Tr | VVVVVVVVVV |
| [U+300E](http://www.fileformat.info/info/unicode/char/0300E/index.htm) | 『 | LEFT WHITE CORNER BRACKET | CJK Symbols and Punctuation | Ps | TR | Tr | VVVVVVVVVV |
| [U+300F](http://www.fileformat.info/info/unicode/char/0300F/index.htm) | 』 | RIGHT WHITE CORNER BRACKET | CJK Symbols and Punctuation | Pe | TR | Tr | VVVVVVVVVV |
| [U+3010](http://www.fileformat.info/info/unicode/char/03010/index.htm) | 【 | LEFT BLACK LENTICULAR BRACKET | CJK Symbols and Punctuation | Ps | TR | Tr | VVVVVVVVVV |
| [U+3011](http://www.fileformat.info/info/unicode/char/03011/index.htm) | 】 | RIGHT BLACK LENTICULAR BRACKET | CJK Symbols and Punctuation | Pe | TR | Tr | VVVVVVVVVV |
| [U+3014](http://www.fileformat.info/info/unicode/char/03014/index.htm) | 〔 | LEFT TORTOISE SHELL BRACKET | CJK Symbols and Punctuation | Ps | TR | Tr | VVVVVVVVVV |
| [U+3015](http://www.fileformat.info/info/unicode/char/03015/index.htm) | 〕 | RIGHT TORTOISE SHELL BRACKET | CJK Symbols and Punctuation | Pe | TR | Tr | VVVVVVVVVV |
| [U+3016](http://www.fileformat.info/info/unicode/char/03016/index.htm) | 〖 | LEFT WHITE LENTICULAR BRACKET | CJK Symbols and Punctuation | Ps | TR | Tr | VVVnVVnVVV |
| [U+3017](http://www.fileformat.info/info/unicode/char/03017/index.htm) | 〗 | RIGHT WHITE LENTICULAR BRACKET | CJK Symbols and Punctuation | Pe | TR | Tr | VVVnVVnVVV |
| [U+3018](http://www.fileformat.info/info/unicode/char/03018/index.htm) | 〘 | LEFT WHITE TORTOISE SHELL BRACKET | CJK Symbols and Punctuation | Ps | TR | Tr | VVnVVVnVnV |
| [U+3019](http://www.fileformat.info/info/unicode/char/03019/index.htm) | 〙 | RIGHT WHITE TORTOISE SHELL BRACKET | CJK Symbols and Punctuation | Pe | TR | Tr | VVnVVVnVnV |
| [U+301A](http://www.fileformat.info/info/unicode/char/0301A/index.htm) | 〚 | LEFT WHITE SQUARE BRACKET | CJK Symbols and Punctuation | Ps | TR | Tr | VHnnnnnVnV |
| [U+301B](http://www.fileformat.info/info/unicode/char/0301B/index.htm) | 〛 | RIGHT WHITE SQUARE BRACKET | CJK Symbols and Punctuation | Pe | TR | Tr | VHnnnnnVnV |
| [U+301C](http://www.fileformat.info/info/unicode/char/0301C/index.htm) | 〜 | WAVE DASH | CJK Symbols and Punctuation | Pd | TR | Tr | VVnVVVHVnH |
| [U+301D](http://www.fileformat.info/info/unicode/char/0301D/index.htm) | 〝 | REVERSED DOUBLE PRIME QUOTATION MARK | CJK Symbols and Punctuation | Ps | TR | Tu | VVHVVVVVHH |
| [U+301E](http://www.fileformat.info/info/unicode/char/0301E/index.htm) | 〞 | DOUBLE PRIME QUOTATION MARK | CJK Symbols and Punctuation | Pe | TR | Tu | VHHnnnVVHH |
| [U+301F](http://www.fileformat.info/info/unicode/char/0301F/index.htm) | 〟 | LOW DOUBLE PRIME QUOTATION MARK | CJK Symbols and Punctuation | Pe | TR | Tu | VVnVVVnHnH |
| [U+3030](http://www.fileformat.info/info/unicode/char/03030/index.htm) | 〰 | WAVY DASH | CJK Symbols and Punctuation | Pd | TR | Tr | VHnHHHHHnH |
| [U+30A0](http://www.fileformat.info/info/unicode/char/030A0/index.htm) | ゠ | KATAKANA-HIRAGANA DOUBLE HYPHEN | Katakana | Pd | TR | Tr | VVnnVVnVnV |
| [U+30FC](http://www.fileformat.info/info/unicode/char/030FC/index.htm) | ー | KATAKANA-HIRAGANA PROLONGED SOUND MARK | Katakana | Lm | TR | Tr | VVVVVVHVVV |
| [U+FF08](http://www.fileformat.info/info/unicode/char/0FF08/index.htm) | （ | FULLWIDTH LEFT PARENTHESIS | Halfwidth and Fullwidth Forms | Ps | TR | Tr | VVVVVVVVVV |
| [U+FF09](http://www.fileformat.info/info/unicode/char/0FF09/index.htm) | ） | FULLWIDTH RIGHT PARENTHESIS | Halfwidth and Fullwidth Forms | Pe | TR | Tr | VVVVVVVVVV |
| [U+FF1A](http://www.fileformat.info/info/unicode/char/0FF1A/index.htm) | ： | FULLWIDTH COLON | Halfwidth and Fullwidth Forms | Po | TR | Tu | VVVVVVHVVV |
| [U+FF1B](http://www.fileformat.info/info/unicode/char/0FF1B/index.htm) | ； | FULLWIDTH SEMICOLON | Halfwidth and Fullwidth Forms | Po | TR | Tu | HHVHHHHVVV |
| [U+FF3B](http://www.fileformat.info/info/unicode/char/0FF3B/index.htm) | ［ | FULLWIDTH LEFT SQUARE BRACKET | Halfwidth and Fullwidth Forms | Ps | TR | Tr | VVVVVVVVVV |
| [U+FF3D](http://www.fileformat.info/info/unicode/char/0FF3D/index.htm) | ］ | FULLWIDTH RIGHT SQUARE BRACKET | Halfwidth and Fullwidth Forms | Pe | TR | Tr | VVVVVVVVVV |
| [U+FF3F](http://www.fileformat.info/info/unicode/char/0FF3F/index.htm) | ＿ | FULLWIDTH LOW LINE | Halfwidth and Fullwidth Forms | Pc | TR | R | VVVVVVHHVV |
| [U+FF5B](http://www.fileformat.info/info/unicode/char/0FF5B/index.htm) | ｛ | FULLWIDTH LEFT CURLY BRACKET | Halfwidth and Fullwidth Forms | Ps | TR | Tr | VVVVVVVVVV |
| [U+FF5C](http://www.fileformat.info/info/unicode/char/0FF5C/index.htm) | ｜ | FULLWIDTH VERTICAL LINE | Halfwidth and Fullwidth Forms | Sm | TR | Tr | VVHVVVHHVH |
| [U+FF5D](http://www.fileformat.info/info/unicode/char/0FF5D/index.htm) | ｝ | FULLWIDTH RIGHT CURLY BRACKET | Halfwidth and Fullwidth Forms | Pe | TR | Tr | VVVVVVVVVV |
| [U+FF5E](http://www.fileformat.info/info/unicode/char/0FF5E/index.htm) | ～ | FULLWIDTH TILDE | Halfwidth and Fullwidth Forms | Sm | TR | T | VVVVVVHHVV |
| [U+FF5F](http://www.fileformat.info/info/unicode/char/0FF5F/index.htm) | ｟ | FULLWIDTH LEFT WHITE PARENTHESIS | Halfwidth and Fullwidth Forms | Ps | TR | Tr | VVnVVVnHnH |
| [U+FF60](http://www.fileformat.info/info/unicode/char/0FF60/index.htm) | ｠ | FULLWIDTH RIGHT WHITE PARENTHESIS | Halfwidth and Fullwidth Forms | Pe | TR | Tr | VVnVVVnHnH |
| [U+FFE3](http://www.fileformat.info/info/unicode/char/0FFE3/index.htm) | ￣ | FULLWIDTH MACRON | Halfwidth and Fullwidth Forms | Sk | TR | Tr | VVVVVVHHVH |

### Tu
| Unicode | Char | Name | Block | Cat | MS | CSS | vert |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [U+3001](http://www.fileformat.info/info/unicode/char/03001/index.htm) | 、 | IDEOGRAPHIC COMMA | CJK Symbols and Punctuation | Po | TU | Tu | VVVVVVHVVV |
| [U+3002](http://www.fileformat.info/info/unicode/char/03002/index.htm) | 。 | IDEOGRAPHIC FULL STOP | CJK Symbols and Punctuation | Po | TU | Tu | VVVVVVHVVV |
| [U+3041](http://www.fileformat.info/info/unicode/char/03041/index.htm) | ぁ | HIRAGANA LETTER SMALL A | Hiragana | Lo | TU | Tu | VVVVVVHVVV |
| [U+3043](http://www.fileformat.info/info/unicode/char/03043/index.htm) | ぃ | HIRAGANA LETTER SMALL I | Hiragana | Lo | TU | Tu | VVVVVVHVVV |
| [U+3045](http://www.fileformat.info/info/unicode/char/03045/index.htm) | ぅ | HIRAGANA LETTER SMALL U | Hiragana | Lo | TU | Tu | VVVVVVHVVV |
| [U+3047](http://www.fileformat.info/info/unicode/char/03047/index.htm) | ぇ | HIRAGANA LETTER SMALL E | Hiragana | Lo | TU | Tu | VVVVVVHVVV |
| [U+3049](http://www.fileformat.info/info/unicode/char/03049/index.htm) | ぉ | HIRAGANA LETTER SMALL O | Hiragana | Lo | TU | Tu | VVVVVVHVVV |
| [U+3063](http://www.fileformat.info/info/unicode/char/03063/index.htm) | っ | HIRAGANA LETTER SMALL TU | Hiragana | Lo | TU | Tu | VVVVVVHVVV |
| [U+3083](http://www.fileformat.info/info/unicode/char/03083/index.htm) | ゃ | HIRAGANA LETTER SMALL YA | Hiragana | Lo | TU | Tu | VVVVVVHVVV |
| [U+3085](http://www.fileformat.info/info/unicode/char/03085/index.htm) | ゅ | HIRAGANA LETTER SMALL YU | Hiragana | Lo | TU | Tu | VVVVVVHVVV |
| [U+3087](http://www.fileformat.info/info/unicode/char/03087/index.htm) | ょ | HIRAGANA LETTER SMALL YO | Hiragana | Lo | TU | Tu | VVVVVVHVVV |
| [U+308E](http://www.fileformat.info/info/unicode/char/0308E/index.htm) | ゎ | HIRAGANA LETTER SMALL WA | Hiragana | Lo | TU | Tu | VVVVVVHVVV |
| [U+3095](http://www.fileformat.info/info/unicode/char/03095/index.htm) | ゕ | HIRAGANA LETTER SMALL KA | Hiragana | Lo | TU | Tu | VVHVVVnVnV |
| [U+3096](http://www.fileformat.info/info/unicode/char/03096/index.htm) | ゖ | HIRAGANA LETTER SMALL KE | Hiragana | Lo | TU | Tu | VVHVVVnVnV |
| [U+309B](http://www.fileformat.info/info/unicode/char/0309B/index.htm) | ゛ | KATAKANA-HIRAGANA VOICED SOUND MARK | Hiragana | Sk | TU | Tu | HVHVVVHVHV |
| [U+309C](http://www.fileformat.info/info/unicode/char/0309C/index.htm) | ゜ | KATAKANA-HIRAGANA SEMI-VOICED SOUND MARK | Hiragana | Sk | TU | Tu | HVHVVVHVHV |
| [U+309D](http://www.fileformat.info/info/unicode/char/0309D/index.htm) | ゝ | HIRAGANA ITERATION MARK | Hiragana | Lm | TU | Tu | HHHHHHHVHV |
| [U+309E](http://www.fileformat.info/info/unicode/char/0309E/index.htm) | ゞ | HIRAGANA VOICED ITERATION MARK | Hiragana | Lm | TU | Tu | HHHHHHHVHV |
| [U+30A1](http://www.fileformat.info/info/unicode/char/030A1/index.htm) | ァ | KATAKANA LETTER SMALL A | Katakana | Lo | TU | Tu | VVVVVVHVVV |
| [U+30A3](http://www.fileformat.info/info/unicode/char/030A3/index.htm) | ィ | KATAKANA LETTER SMALL I | Katakana | Lo | TU | Tu | VVVVVVHVVV |
| [U+30A5](http://www.fileformat.info/info/unicode/char/030A5/index.htm) | ゥ | KATAKANA LETTER SMALL U | Katakana | Lo | TU | Tu | VVVVVVHVVV |
| [U+30A7](http://www.fileformat.info/info/unicode/char/030A7/index.htm) | ェ | KATAKANA LETTER SMALL E | Katakana | Lo | TU | Tu | VVVVVVHVVV |
| [U+30A9](http://www.fileformat.info/info/unicode/char/030A9/index.htm) | ォ | KATAKANA LETTER SMALL O | Katakana | Lo | TU | Tu | VVVVVVHVVV |
| [U+30C3](http://www.fileformat.info/info/unicode/char/030C3/index.htm) | ッ | KATAKANA LETTER SMALL TU | Katakana | Lo | TU | Tu | VVVVVVHVVV |
| [U+30E3](http://www.fileformat.info/info/unicode/char/030E3/index.htm) | ャ | KATAKANA LETTER SMALL YA | Katakana | Lo | TU | Tu | VVVVVVHVVV |
| [U+30E5](http://www.fileformat.info/info/unicode/char/030E5/index.htm) | ュ | KATAKANA LETTER SMALL YU | Katakana | Lo | TU | Tu | VVVVVVHVVV |
| [U+30E7](http://www.fileformat.info/info/unicode/char/030E7/index.htm) | ョ | KATAKANA LETTER SMALL YO | Katakana | Lo | TU | Tu | VVVVVVHVVV |
| [U+30EE](http://www.fileformat.info/info/unicode/char/030EE/index.htm) | ヮ | KATAKANA LETTER SMALL WA | Katakana | Lo | TU | Tu | VVVVVVHVVV |
| [U+30F5](http://www.fileformat.info/info/unicode/char/030F5/index.htm) | ヵ | KATAKANA LETTER SMALL KA | Katakana | Lo | TU | Tu | VVVVVVHVVV |
| [U+30F6](http://www.fileformat.info/info/unicode/char/030F6/index.htm) | ヶ | KATAKANA LETTER SMALL KE | Katakana | Lo | TU | Tu | VVVVVVHVVV |
| [U+31F0](http://www.fileformat.info/info/unicode/char/031F0/index.htm) | ㇰ | KATAKANA LETTER SMALL KU | Katakana Phonetic Extensions | Lo | TU | Tu | VVnnVVnVnV |
| [U+31F1](http://www.fileformat.info/info/unicode/char/031F1/index.htm) | ㇱ | KATAKANA LETTER SMALL SI | Katakana Phonetic Extensions | Lo | TU | Tu | VVnnVVnVnV |
| [U+31F2](http://www.fileformat.info/info/unicode/char/031F2/index.htm) | ㇲ | KATAKANA LETTER SMALL SU | Katakana Phonetic Extensions | Lo | TU | Tu | VVnnVVnVnV |
| [U+31F3](http://www.fileformat.info/info/unicode/char/031F3/index.htm) | ㇳ | KATAKANA LETTER SMALL TO | Katakana Phonetic Extensions | Lo | TU | Tu | VVnnVVnVnV |
| [U+31F4](http://www.fileformat.info/info/unicode/char/031F4/index.htm) | ㇴ | KATAKANA LETTER SMALL NU | Katakana Phonetic Extensions | Lo | TU | Tu | VVnnVVnVnV |
| [U+31F5](http://www.fileformat.info/info/unicode/char/031F5/index.htm) | ㇵ | KATAKANA LETTER SMALL HA | Katakana Phonetic Extensions | Lo | TU | Tu | VVnnVVnVnV |
| [U+31F6](http://www.fileformat.info/info/unicode/char/031F6/index.htm) | ㇶ | KATAKANA LETTER SMALL HI | Katakana Phonetic Extensions | Lo | TU | Tu | VVnnVVnVnV |
| [U+31F7](http://www.fileformat.info/info/unicode/char/031F7/index.htm) | ㇷ | KATAKANA LETTER SMALL HU | Katakana Phonetic Extensions | Lo | TU | Tu | VVnnVVnVnV |
| [U+31F8](http://www.fileformat.info/info/unicode/char/031F8/index.htm) | ㇸ | KATAKANA LETTER SMALL HE | Katakana Phonetic Extensions | Lo | TU | Tu | VVnnVVnVnV |
| [U+31F9](http://www.fileformat.info/info/unicode/char/031F9/index.htm) | ㇹ | KATAKANA LETTER SMALL HO | Katakana Phonetic Extensions | Lo | TU | Tu | VVnnVVnVnV |
| [U+31FA](http://www.fileformat.info/info/unicode/char/031FA/index.htm) | ㇺ | KATAKANA LETTER SMALL MU | Katakana Phonetic Extensions | Lo | TU | Tu | VVnnVVnVnV |
| [U+31FB](http://www.fileformat.info/info/unicode/char/031FB/index.htm) | ㇻ | KATAKANA LETTER SMALL RA | Katakana Phonetic Extensions | Lo | TU | Tu | VVnnVVnVnV |
| [U+31FC](http://www.fileformat.info/info/unicode/char/031FC/index.htm) | ㇼ | KATAKANA LETTER SMALL RI | Katakana Phonetic Extensions | Lo | TU | Tu | VVnnVVnVnV |
| [U+31FD](http://www.fileformat.info/info/unicode/char/031FD/index.htm) | ㇽ | KATAKANA LETTER SMALL RU | Katakana Phonetic Extensions | Lo | TU | Tu | VVnnVVnVnV |
| [U+31FE](http://www.fileformat.info/info/unicode/char/031FE/index.htm) | ㇾ | KATAKANA LETTER SMALL RE | Katakana Phonetic Extensions | Lo | TU | Tu | VVnnVVnVnV |
| [U+31FF](http://www.fileformat.info/info/unicode/char/031FF/index.htm) | ㇿ | KATAKANA LETTER SMALL RO | Katakana Phonetic Extensions | Lo | TU | Tu | VVnnVVnVnV |
| [U+3300](http://www.fileformat.info/info/unicode/char/03300/index.htm) | ㌀ | SQUARE APAATO | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+3301](http://www.fileformat.info/info/unicode/char/03301/index.htm) | ㌁ | SQUARE ARUHUA | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+3302](http://www.fileformat.info/info/unicode/char/03302/index.htm) | ㌂ | SQUARE ANPEA | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+3303](http://www.fileformat.info/info/unicode/char/03303/index.htm) | ㌃ | SQUARE AARU | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+3304](http://www.fileformat.info/info/unicode/char/03304/index.htm) | ㌄ | SQUARE ININGU | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+3305](http://www.fileformat.info/info/unicode/char/03305/index.htm) | ㌅ | SQUARE INTI | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+3306](http://www.fileformat.info/info/unicode/char/03306/index.htm) | ㌆ | SQUARE UON | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+3307](http://www.fileformat.info/info/unicode/char/03307/index.htm) | ㌇ | SQUARE ESUKUUDO | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+3308](http://www.fileformat.info/info/unicode/char/03308/index.htm) | ㌈ | SQUARE EEKAA | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+3309](http://www.fileformat.info/info/unicode/char/03309/index.htm) | ㌉ | SQUARE ONSU | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+330A](http://www.fileformat.info/info/unicode/char/0330A/index.htm) | ㌊ | SQUARE OOMU | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+330B](http://www.fileformat.info/info/unicode/char/0330B/index.htm) | ㌋ | SQUARE KAIRI | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+330C](http://www.fileformat.info/info/unicode/char/0330C/index.htm) | ㌌ | SQUARE KARATTO | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+330D](http://www.fileformat.info/info/unicode/char/0330D/index.htm) | ㌍ | SQUARE KARORII | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+330E](http://www.fileformat.info/info/unicode/char/0330E/index.htm) | ㌎ | SQUARE GARON | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+330F](http://www.fileformat.info/info/unicode/char/0330F/index.htm) | ㌏ | SQUARE GANMA | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+3310](http://www.fileformat.info/info/unicode/char/03310/index.htm) | ㌐ | SQUARE GIGA | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+3311](http://www.fileformat.info/info/unicode/char/03311/index.htm) | ㌑ | SQUARE GINII | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+3312](http://www.fileformat.info/info/unicode/char/03312/index.htm) | ㌒ | SQUARE KYURII | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+3313](http://www.fileformat.info/info/unicode/char/03313/index.htm) | ㌓ | SQUARE GIRUDAA | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+3314](http://www.fileformat.info/info/unicode/char/03314/index.htm) | ㌔ | SQUARE KIRO | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+3315](http://www.fileformat.info/info/unicode/char/03315/index.htm) | ㌕ | SQUARE KIROGURAMU | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+3316](http://www.fileformat.info/info/unicode/char/03316/index.htm) | ㌖ | SQUARE KIROMEETORU | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+3317](http://www.fileformat.info/info/unicode/char/03317/index.htm) | ㌗ | SQUARE KIROWATTO | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+3318](http://www.fileformat.info/info/unicode/char/03318/index.htm) | ㌘ | SQUARE GURAMU | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+3319](http://www.fileformat.info/info/unicode/char/03319/index.htm) | ㌙ | SQUARE GURAMUTON | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+331A](http://www.fileformat.info/info/unicode/char/0331A/index.htm) | ㌚ | SQUARE KURUZEIRO | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+331B](http://www.fileformat.info/info/unicode/char/0331B/index.htm) | ㌛ | SQUARE KUROONE | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+331C](http://www.fileformat.info/info/unicode/char/0331C/index.htm) | ㌜ | SQUARE KEESU | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+331D](http://www.fileformat.info/info/unicode/char/0331D/index.htm) | ㌝ | SQUARE KORUNA | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+331E](http://www.fileformat.info/info/unicode/char/0331E/index.htm) | ㌞ | SQUARE KOOPO | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+331F](http://www.fileformat.info/info/unicode/char/0331F/index.htm) | ㌟ | SQUARE SAIKURU | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+3320](http://www.fileformat.info/info/unicode/char/03320/index.htm) | ㌠ | SQUARE SANTIIMU | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+3321](http://www.fileformat.info/info/unicode/char/03321/index.htm) | ㌡ | SQUARE SIRINGU | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+3322](http://www.fileformat.info/info/unicode/char/03322/index.htm) | ㌢ | SQUARE SENTI | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+3323](http://www.fileformat.info/info/unicode/char/03323/index.htm) | ㌣ | SQUARE SENTO | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+3324](http://www.fileformat.info/info/unicode/char/03324/index.htm) | ㌤ | SQUARE DAASU | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+3325](http://www.fileformat.info/info/unicode/char/03325/index.htm) | ㌥ | SQUARE DESI | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+3326](http://www.fileformat.info/info/unicode/char/03326/index.htm) | ㌦ | SQUARE DORU | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+3327](http://www.fileformat.info/info/unicode/char/03327/index.htm) | ㌧ | SQUARE TON | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+3328](http://www.fileformat.info/info/unicode/char/03328/index.htm) | ㌨ | SQUARE NANO | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+3329](http://www.fileformat.info/info/unicode/char/03329/index.htm) | ㌩ | SQUARE NOTTO | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+332A](http://www.fileformat.info/info/unicode/char/0332A/index.htm) | ㌪ | SQUARE HAITU | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+332B](http://www.fileformat.info/info/unicode/char/0332B/index.htm) | ㌫ | SQUARE PAASENTO | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+332C](http://www.fileformat.info/info/unicode/char/0332C/index.htm) | ㌬ | SQUARE PAATU | CJK Compatibility | So | TU | Tu | VH |
| [U+332D](http://www.fileformat.info/info/unicode/char/0332D/index.htm) | ㌭ | SQUARE BAARERU | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+332E](http://www.fileformat.info/info/unicode/char/0332E/index.htm) | ㌮ | SQUARE PIASUTORU | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+332F](http://www.fileformat.info/info/unicode/char/0332F/index.htm) | ㌯ | SQUARE PIKURU | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+3330](http://www.fileformat.info/info/unicode/char/03330/index.htm) | ㌰ | SQUARE PIKO | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+3331](http://www.fileformat.info/info/unicode/char/03331/index.htm) | ㌱ | SQUARE BIRU | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+3332](http://www.fileformat.info/info/unicode/char/03332/index.htm) | ㌲ | SQUARE HUARADDO | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+3333](http://www.fileformat.info/info/unicode/char/03333/index.htm) | ㌳ | SQUARE HUIITO | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+3334](http://www.fileformat.info/info/unicode/char/03334/index.htm) | ㌴ | SQUARE BUSSYERU | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+3335](http://www.fileformat.info/info/unicode/char/03335/index.htm) | ㌵ | SQUARE HURAN | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+3336](http://www.fileformat.info/info/unicode/char/03336/index.htm) | ㌶ | SQUARE HEKUTAARU | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+3337](http://www.fileformat.info/info/unicode/char/03337/index.htm) | ㌷ | SQUARE PESO | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+3338](http://www.fileformat.info/info/unicode/char/03338/index.htm) | ㌸ | SQUARE PENIHI | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+3339](http://www.fileformat.info/info/unicode/char/03339/index.htm) | ㌹ | SQUARE HERUTU | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+333A](http://www.fileformat.info/info/unicode/char/0333A/index.htm) | ㌺ | SQUARE PENSU | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+333B](http://www.fileformat.info/info/unicode/char/0333B/index.htm) | ㌻ | SQUARE PEEZI | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+333C](http://www.fileformat.info/info/unicode/char/0333C/index.htm) | ㌼ | SQUARE BEETA | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+333D](http://www.fileformat.info/info/unicode/char/0333D/index.htm) | ㌽ | SQUARE POINTO | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+333E](http://www.fileformat.info/info/unicode/char/0333E/index.htm) | ㌾ | SQUARE BORUTO | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+333F](http://www.fileformat.info/info/unicode/char/0333F/index.htm) | ㌿ | SQUARE HON | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+3340](http://www.fileformat.info/info/unicode/char/03340/index.htm) | ㍀ | SQUARE PONDO | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+3341](http://www.fileformat.info/info/unicode/char/03341/index.htm) | ㍁ | SQUARE HOORU | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+3342](http://www.fileformat.info/info/unicode/char/03342/index.htm) | ㍂ | SQUARE HOON | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+3343](http://www.fileformat.info/info/unicode/char/03343/index.htm) | ㍃ | SQUARE MAIKURO | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+3344](http://www.fileformat.info/info/unicode/char/03344/index.htm) | ㍄ | SQUARE MAIRU | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+3345](http://www.fileformat.info/info/unicode/char/03345/index.htm) | ㍅ | SQUARE MAHHA | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+3346](http://www.fileformat.info/info/unicode/char/03346/index.htm) | ㍆ | SQUARE MARUKU | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+3347](http://www.fileformat.info/info/unicode/char/03347/index.htm) | ㍇ | SQUARE MANSYON | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+3348](http://www.fileformat.info/info/unicode/char/03348/index.htm) | ㍈ | SQUARE MIKURON | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+3349](http://www.fileformat.info/info/unicode/char/03349/index.htm) | ㍉ | SQUARE MIRI | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+334A](http://www.fileformat.info/info/unicode/char/0334A/index.htm) | ㍊ | SQUARE MIRIBAARU | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+334B](http://www.fileformat.info/info/unicode/char/0334B/index.htm) | ㍋ | SQUARE MEGA | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+334C](http://www.fileformat.info/info/unicode/char/0334C/index.htm) | ㍌ | SQUARE MEGATON | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+334D](http://www.fileformat.info/info/unicode/char/0334D/index.htm) | ㍍ | SQUARE MEETORU | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+334E](http://www.fileformat.info/info/unicode/char/0334E/index.htm) | ㍎ | SQUARE YAADO | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+334F](http://www.fileformat.info/info/unicode/char/0334F/index.htm) | ㍏ | SQUARE YAARU | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+3350](http://www.fileformat.info/info/unicode/char/03350/index.htm) | ㍐ | SQUARE YUAN | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+3351](http://www.fileformat.info/info/unicode/char/03351/index.htm) | ㍑ | SQUARE RITTORU | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+3352](http://www.fileformat.info/info/unicode/char/03352/index.htm) | ㍒ | SQUARE RIRA | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+3353](http://www.fileformat.info/info/unicode/char/03353/index.htm) | ㍓ | SQUARE RUPII | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+3354](http://www.fileformat.info/info/unicode/char/03354/index.htm) | ㍔ | SQUARE RUUBURU | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+3355](http://www.fileformat.info/info/unicode/char/03355/index.htm) | ㍕ | SQUARE REMU | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+3356](http://www.fileformat.info/info/unicode/char/03356/index.htm) | ㍖ | SQUARE RENTOGEN | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+3357](http://www.fileformat.info/info/unicode/char/03357/index.htm) | ㍗ | SQUARE WATTO | CJK Compatibility | So | TU | Tu | VVnVVV |
| [U+337B](http://www.fileformat.info/info/unicode/char/0337B/index.htm) | ㍻ | SQUARE ERA NAME HEISEI | CJK Compatibility | So | TU | Tu | HHnVVV |
| [U+337C](http://www.fileformat.info/info/unicode/char/0337C/index.htm) | ㍼ | SQUARE ERA NAME SYOUWA | CJK Compatibility | So | TU | Tu | HHnVVV |
| [U+337D](http://www.fileformat.info/info/unicode/char/0337D/index.htm) | ㍽ | SQUARE ERA NAME TAISYOU | CJK Compatibility | So | TU | Tu | HHnVVV |
| [U+337E](http://www.fileformat.info/info/unicode/char/0337E/index.htm) | ㍾ | SQUARE ERA NAME MEIZI | CJK Compatibility | So | TU | Tu | HHnVVV |
| [U+337F](http://www.fileformat.info/info/unicode/char/0337F/index.htm) | ㍿ | SQUARE CORPORATION | CJK Compatibility | So | TU | Tu | HVnVVV |
| [U+FE50](http://www.fileformat.info/info/unicode/char/0FE50/index.htm) | ﹐ | SMALL COMMA | Small Form Variants | Po | Tu | Tu | nnHnnnVVHH |
| [U+FE51](http://www.fileformat.info/info/unicode/char/0FE51/index.htm) | ﹑ | SMALL IDEOGRAPHIC COMMA | Small Form Variants | Po | Tu | Tu | nnHnnnVVHH |
| [U+FE52](http://www.fileformat.info/info/unicode/char/0FE52/index.htm) | ﹒ | SMALL FULL STOP | Small Form Variants | Po | Tu | Tu | nnHnnnVVHH |
| [U+FF01](http://www.fileformat.info/info/unicode/char/0FF01/index.htm) | ！ | FULLWIDTH EXCLAMATION MARK | Halfwidth and Fullwidth Forms | Po | TU | U | HHVHHHHVVV |
| [U+FF0C](http://www.fileformat.info/info/unicode/char/0FF0C/index.htm) | ， | FULLWIDTH COMMA | Halfwidth and Fullwidth Forms | Po | TU | Tu | VVVVVVHVVV |
| [U+FF0E](http://www.fileformat.info/info/unicode/char/0FF0E/index.htm) | ． | FULLWIDTH FULL STOP | Halfwidth and Fullwidth Forms | Po | TU | Tu | VVVVVVHVVV |
| [U+1F200](http://www.fileformat.info/info/unicode/char/1F200/index.htm) | 🈀 | SQUARE HIRAGANA HOKA | Enclosed Ideographic Supplement | So | TU | Tu |  |
| [U+1F201](http://www.fileformat.info/info/unicode/char/1F201/index.htm) | 🈁 | SQUARED KATAKANA KOKO | Enclosed Ideographic Supplement | So | TU | Tu |  |

## Filtered by at least one font having V
| Unicode | Char | Name | Block | Cat | MVO | MS | CSS | vert |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [U+002D](http://www.fileformat.info/info/unicode/char/0002D/index.htm) | - | HYPHEN-MINUS | Basic Latin | Pd | R | R | R | HVHHHHHHHH |
| [U+00B0](http://www.fileformat.info/info/unicode/char/000B0/index.htm) | ° | DEGREE SIGN | Latin-1 Supplement | So | R | R | R | HHHVVVHHHH |
| [U+00B7](http://www.fileformat.info/info/unicode/char/000B7/index.htm) | · | MIDDLE DOT | Latin-1 Supplement | Po | R | R | R | HHHHHHVVHH |
| [U+02BB](http://www.fileformat.info/info/unicode/char/002BB/index.htm) | ʻ | MODIFIER LETTER TURNED COMMA | Spacing Modifier Letters | Lm | R | R | R | nVnHHH |
| [U+2010](http://www.fileformat.info/info/unicode/char/02010/index.htm) | ‐ | HYPHEN | General Punctuation | Pd | R | R | R | VVHVVVHHHH |
| [U+2011](http://www.fileformat.info/info/unicode/char/02011/index.htm) | ‑ | NON-BREAKING HYPHEN | General Punctuation | Pd | R | R | R | HVnHHH |
| [U+2012](http://www.fileformat.info/info/unicode/char/02012/index.htm) | ‒ | FIGURE DASH | General Punctuation | Pd | R | R | R | HVnHHH |
| [U+2013](http://www.fileformat.info/info/unicode/char/02013/index.htm) | – | EN DASH | General Punctuation | Pd | R | R | R | HHHHHHVVHH |
| [U+2014](http://www.fileformat.info/info/unicode/char/02014/index.htm) | — | EM DASH | General Punctuation | Pd | R | R | R | HHVHHHVVVV |
| [U+2015](http://www.fileformat.info/info/unicode/char/02015/index.htm) | ― | HORIZONTAL BAR | General Punctuation | Pd | R | R | R | VVHVVVHHVV |
| [U+2016](http://www.fileformat.info/info/unicode/char/02016/index.htm) | ‖ | DOUBLE VERTICAL LINE | General Punctuation | Po | U | R | U | HVVVVVHHVV |
| [U+2018](http://www.fileformat.info/info/unicode/char/02018/index.htm) | ‘ | LEFT SINGLE QUOTATION MARK | General Punctuation | Pi | R | R | R | VVVHHHVVVV |
| [U+2019](http://www.fileformat.info/info/unicode/char/02019/index.htm) | ’ | RIGHT SINGLE QUOTATION MARK | General Punctuation | Pf | R | R | R | VHVHHHVVVV |
| [U+201C](http://www.fileformat.info/info/unicode/char/0201C/index.htm) | “ | LEFT DOUBLE QUOTATION MARK | General Punctuation | Pi | T | T | R | HVVHHHVVVV |
| [U+201D](http://www.fileformat.info/info/unicode/char/0201D/index.htm) | ” | RIGHT DOUBLE QUOTATION MARK | General Punctuation | Pf | T | T | R | HHVHHHVVVV |
| [U+2025](http://www.fileformat.info/info/unicode/char/02025/index.htm) | ‥ | TWO DOT LEADER | General Punctuation | Po | R | R | R | VVVVVVVVVV |
| [U+2026](http://www.fileformat.info/info/unicode/char/02026/index.htm) | … | HORIZONTAL ELLIPSIS | General Punctuation | Po | R | R | R | VVVVVVVVVV |
| [U+2032](http://www.fileformat.info/info/unicode/char/02032/index.htm) | ′ | PRIME | General Punctuation | Po | R | R | R | HHHVVVVVHH |
| [U+2033](http://www.fileformat.info/info/unicode/char/02033/index.htm) | ″ | DOUBLE PRIME | General Punctuation | Po | R | R | R | HHHVVVHHHH |
| [U+2035](http://www.fileformat.info/info/unicode/char/02035/index.htm) | ‵ | REVERSED PRIME | General Punctuation | Po | R | R | R | HHHnnnVVHH |
| [U+2190](http://www.fileformat.info/info/unicode/char/02190/index.htm) | ← | LEFTWARDS ARROW | Arrows | Sm | R | A | R | VVHVVVHHVV |
| [U+2191](http://www.fileformat.info/info/unicode/char/02191/index.htm) | ↑ | UPWARDS ARROW | Arrows | Sm | R | A | R | VVHVVVHHVV |
| [U+2192](http://www.fileformat.info/info/unicode/char/02192/index.htm) | → | RIGHTWARDS ARROW | Arrows | Sm | R | A | R | VVHVVVHHVV |
| [U+2193](http://www.fileformat.info/info/unicode/char/02193/index.htm) | ↓ | DOWNWARDS ARROW | Arrows | Sm | R | A | R | VVHVVVHHVV |
| [U+21C4](http://www.fileformat.info/info/unicode/char/021C4/index.htm) | ⇄ | RIGHTWARDS ARROW OVER LEFTWARDS ARROW | Arrows | So | R | A | R | HVnVVV |
| [U+21C5](http://www.fileformat.info/info/unicode/char/021C5/index.htm) | ⇅ | UPWARDS ARROW LEFTWARDS OF DOWNWARDS ARROW | Arrows | So | R | A | R | HVnVVV |
| [U+21C6](http://www.fileformat.info/info/unicode/char/021C6/index.htm) | ⇆ | LEFTWARDS ARROW OVER RIGHTWARDS ARROW | Arrows | So | R | A | R | HVnVVV |
| [U+21E6](http://www.fileformat.info/info/unicode/char/021E6/index.htm) | ⇦ | LEFTWARDS WHITE ARROW | Arrows | So | R | A | R | HHnVVV |
| [U+21E7](http://www.fileformat.info/info/unicode/char/021E7/index.htm) | ⇧ | UPWARDS WHITE ARROW | Arrows | So | R | A | R | HHnVVVHH |
| [U+21E8](http://www.fileformat.info/info/unicode/char/021E8/index.htm) | ⇨ | RIGHTWARDS WHITE ARROW | Arrows | So | R | A | R | HHnVVV |
| [U+21E9](http://www.fileformat.info/info/unicode/char/021E9/index.htm) | ⇩ | DOWNWARDS WHITE ARROW | Arrows | So | R | A | R | HHnVVV |
| [U+2219](http://www.fileformat.info/info/unicode/char/02219/index.htm) | ∙ | BULLET OPERATOR | Mathematical Operators | Sm | R | R | R | HHnHHHVVnH |
| [U+2225](http://www.fileformat.info/info/unicode/char/02225/index.htm) | ∥ | PARALLEL TO | Mathematical Operators | Sm | R | R | R | VHHnHHHHVV |
| [U+22EF](http://www.fileformat.info/info/unicode/char/022EF/index.htm) | ⋯ | MIDLINE HORIZONTAL ELLIPSIS | Mathematical Operators | Sm | R | R | R | HHV |
| [U+239B](http://www.fileformat.info/info/unicode/char/0239B/index.htm) | ⎛ | LEFT PARENTHESIS UPPER HOOK | Miscellaneous Technical | Sm | R | R | R | nVnHHH |
| [U+239C](http://www.fileformat.info/info/unicode/char/0239C/index.htm) | ⎜ | LEFT PARENTHESIS EXTENSION | Miscellaneous Technical | Sm | R | R | R | nVnHHH |
| [U+239D](http://www.fileformat.info/info/unicode/char/0239D/index.htm) | ⎝ | LEFT PARENTHESIS LOWER HOOK | Miscellaneous Technical | Sm | R | R | R | nVnHHH |
| [U+239E](http://www.fileformat.info/info/unicode/char/0239E/index.htm) | ⎞ | RIGHT PARENTHESIS UPPER HOOK | Miscellaneous Technical | Sm | R | R | R | nVnHHH |
| [U+239F](http://www.fileformat.info/info/unicode/char/0239F/index.htm) | ⎟ | RIGHT PARENTHESIS EXTENSION | Miscellaneous Technical | Sm | R | R | R | nVnHHH |
| [U+23A0](http://www.fileformat.info/info/unicode/char/023A0/index.htm) | ⎠ | RIGHT PARENTHESIS LOWER HOOK | Miscellaneous Technical | Sm | R | R | R | nVnHHH |
| [U+23A1](http://www.fileformat.info/info/unicode/char/023A1/index.htm) | ⎡ | LEFT SQUARE BRACKET UPPER CORNER | Miscellaneous Technical | Sm | R | R | R | nVnHHH |
| [U+23A2](http://www.fileformat.info/info/unicode/char/023A2/index.htm) | ⎢ | LEFT SQUARE BRACKET EXTENSION | Miscellaneous Technical | Sm | R | R | R | nVnHHH |
| [U+23A3](http://www.fileformat.info/info/unicode/char/023A3/index.htm) | ⎣ | LEFT SQUARE BRACKET LOWER CORNER | Miscellaneous Technical | Sm | R | R | R | nVnHHH |
| [U+23A4](http://www.fileformat.info/info/unicode/char/023A4/index.htm) | ⎤ | RIGHT SQUARE BRACKET UPPER CORNER | Miscellaneous Technical | Sm | R | R | R | nVnHHH |
| [U+23A5](http://www.fileformat.info/info/unicode/char/023A5/index.htm) | ⎥ | RIGHT SQUARE BRACKET EXTENSION | Miscellaneous Technical | Sm | R | R | R | nVnHHH |
| [U+23A6](http://www.fileformat.info/info/unicode/char/023A6/index.htm) | ⎦ | RIGHT SQUARE BRACKET LOWER CORNER | Miscellaneous Technical | Sm | R | R | R | nVnHHH |
| [U+23A7](http://www.fileformat.info/info/unicode/char/023A7/index.htm) | ⎧ | LEFT CURLY BRACKET UPPER HOOK | Miscellaneous Technical | Sm | R | R | R | nVnHHH |
| [U+23A8](http://www.fileformat.info/info/unicode/char/023A8/index.htm) | ⎨ | LEFT CURLY BRACKET MIDDLE PIECE | Miscellaneous Technical | Sm | R | R | R | nVnHHH |
| [U+23A9](http://www.fileformat.info/info/unicode/char/023A9/index.htm) | ⎩ | LEFT CURLY BRACKET LOWER HOOK | Miscellaneous Technical | Sm | R | R | R | nVnHHH |
| [U+23AA](http://www.fileformat.info/info/unicode/char/023AA/index.htm) | ⎪ | CURLY BRACKET EXTENSION | Miscellaneous Technical | Sm | R | R | R | nVnHHH |
| [U+23AB](http://www.fileformat.info/info/unicode/char/023AB/index.htm) | ⎫ | RIGHT CURLY BRACKET UPPER HOOK | Miscellaneous Technical | Sm | R | R | R | nVnHHH |
| [U+23AC](http://www.fileformat.info/info/unicode/char/023AC/index.htm) | ⎬ | RIGHT CURLY BRACKET MIDDLE PIECE | Miscellaneous Technical | Sm | R | R | R | nVnHHH |
| [U+23AD](http://www.fileformat.info/info/unicode/char/023AD/index.htm) | ⎭ | RIGHT CURLY BRACKET LOWER HOOK | Miscellaneous Technical | Sm | R | R | R | nVnHHH |
| [U+23B0](http://www.fileformat.info/info/unicode/char/023B0/index.htm) | ⎰ | UPPER LEFT OR LOWER RIGHT CURLY BRACKET SECTION | Miscellaneous Technical | Sm | R | R | R | nVnnVV |
| [U+23B1](http://www.fileformat.info/info/unicode/char/023B1/index.htm) | ⎱ | UPPER RIGHT OR LOWER LEFT CURLY BRACKET SECTION | Miscellaneous Technical | Sm | R | R | R | nVnnVV |
| [U+2500](http://www.fileformat.info/info/unicode/char/02500/index.htm) | ─ | BOX DRAWINGS LIGHT HORIZONTAL | Box Drawing | So | R | U | R | VVHVVVHHHH |
| ... |  |  |  |  |  |  |  |  |
| [U+2503](http://www.fileformat.info/info/unicode/char/02503/index.htm) | ┃ | BOX DRAWINGS HEAVY VERTICAL | Box Drawing | So | R | U | R | VVHVVVnnHH |
| [U+2504](http://www.fileformat.info/info/unicode/char/02504/index.htm) | ┄ | BOX DRAWINGS LIGHT TRIPLE DASH HORIZONTAL | Box Drawing | So | R | U | R | HVHVVVnnHH |
| ... |  |  |  |  |  |  |  |  |
| [U+250C](http://www.fileformat.info/info/unicode/char/0250C/index.htm) | ┌ | BOX DRAWINGS LIGHT DOWN AND RIGHT | Box Drawing | So | R | U | R | VVHVVVHHHH |
| [U+250D](http://www.fileformat.info/info/unicode/char/0250D/index.htm) | ┍ | BOX DRAWINGS DOWN LIGHT AND RIGHT HEAVY | Box Drawing | So | R | U | R | HVHVVVnnHH |
| ... |  |  |  |  |  |  |  |  |
| [U+250F](http://www.fileformat.info/info/unicode/char/0250F/index.htm) | ┏ | BOX DRAWINGS HEAVY DOWN AND RIGHT | Box Drawing | So | R | U | R | VVHVVVnnHH |
| [U+2510](http://www.fileformat.info/info/unicode/char/02510/index.htm) | ┐ | BOX DRAWINGS LIGHT DOWN AND LEFT | Box Drawing | So | R | U | R | VVHVVVHHHH |
| [U+2511](http://www.fileformat.info/info/unicode/char/02511/index.htm) | ┑ | BOX DRAWINGS DOWN LIGHT AND LEFT HEAVY | Box Drawing | So | R | U | R | HVHVVVnnHH |
| ... |  |  |  |  |  |  |  |  |
| [U+2513](http://www.fileformat.info/info/unicode/char/02513/index.htm) | ┓ | BOX DRAWINGS HEAVY DOWN AND LEFT | Box Drawing | So | R | U | R | VVHVVVnnHH |
| [U+2514](http://www.fileformat.info/info/unicode/char/02514/index.htm) | └ | BOX DRAWINGS LIGHT UP AND RIGHT | Box Drawing | So | R | U | R | VVHVVVHHHH |
| [U+2515](http://www.fileformat.info/info/unicode/char/02515/index.htm) | ┕ | BOX DRAWINGS UP LIGHT AND RIGHT HEAVY | Box Drawing | So | R | U | R | HVHVVVnnHH |
| ... |  |  |  |  |  |  |  |  |
| [U+2517](http://www.fileformat.info/info/unicode/char/02517/index.htm) | ┗ | BOX DRAWINGS HEAVY UP AND RIGHT | Box Drawing | So | R | U | R | VVHVVVnnHH |
| [U+2518](http://www.fileformat.info/info/unicode/char/02518/index.htm) | ┘ | BOX DRAWINGS LIGHT UP AND LEFT | Box Drawing | So | R | U | R | VVHVVVHHHH |
| [U+2519](http://www.fileformat.info/info/unicode/char/02519/index.htm) | ┙ | BOX DRAWINGS UP LIGHT AND LEFT HEAVY | Box Drawing | So | R | U | R | HVHVVVnnHH |
| ... |  |  |  |  |  |  |  |  |
| [U+251B](http://www.fileformat.info/info/unicode/char/0251B/index.htm) | ┛ | BOX DRAWINGS HEAVY UP AND LEFT | Box Drawing | So | R | U | R | VVHVVVnnHH |
| [U+251C](http://www.fileformat.info/info/unicode/char/0251C/index.htm) | ├ | BOX DRAWINGS LIGHT VERTICAL AND RIGHT | Box Drawing | So | R | U | R | VVHVVVHHHH |
| ... |  |  |  |  |  |  |  |  |
| [U+251E](http://www.fileformat.info/info/unicode/char/0251E/index.htm) | ┞ | BOX DRAWINGS UP HEAVY AND RIGHT DOWN LIGHT | Box Drawing | So | R | U | R | HVHVVVnnHH |
| ... |  |  |  |  |  |  |  |  |
| [U+2520](http://www.fileformat.info/info/unicode/char/02520/index.htm) | ┠ | BOX DRAWINGS VERTICAL HEAVY AND RIGHT LIGHT | Box Drawing | So | R | U | R | VVHVVVnnHH |
| [U+2521](http://www.fileformat.info/info/unicode/char/02521/index.htm) | ┡ | BOX DRAWINGS DOWN LIGHT AND RIGHT UP HEAVY | Box Drawing | So | R | U | R | HVHVVVnnHH |
| ... |  |  |  |  |  |  |  |  |
| [U+2523](http://www.fileformat.info/info/unicode/char/02523/index.htm) | ┣ | BOX DRAWINGS HEAVY VERTICAL AND RIGHT | Box Drawing | So | R | U | R | VVHVVVnnHH |
| [U+2524](http://www.fileformat.info/info/unicode/char/02524/index.htm) | ┤ | BOX DRAWINGS LIGHT VERTICAL AND LEFT | Box Drawing | So | R | U | R | VVHVVVHHHH |
| ... |  |  |  |  |  |  |  |  |
| [U+2526](http://www.fileformat.info/info/unicode/char/02526/index.htm) | ┦ | BOX DRAWINGS UP HEAVY AND LEFT DOWN LIGHT | Box Drawing | So | R | U | R | HVHVVVnnHH |
| ... |  |  |  |  |  |  |  |  |
| [U+2528](http://www.fileformat.info/info/unicode/char/02528/index.htm) | ┨ | BOX DRAWINGS VERTICAL HEAVY AND LEFT LIGHT | Box Drawing | So | R | U | R | VVHVVVnnHH |
| [U+2529](http://www.fileformat.info/info/unicode/char/02529/index.htm) | ┩ | BOX DRAWINGS DOWN LIGHT AND LEFT UP HEAVY | Box Drawing | So | R | U | R | HVHVVVnnHH |
| ... |  |  |  |  |  |  |  |  |
| [U+252B](http://www.fileformat.info/info/unicode/char/0252B/index.htm) | ┫ | BOX DRAWINGS HEAVY VERTICAL AND LEFT | Box Drawing | So | R | U | R | VVHVVVnnHH |
| [U+252C](http://www.fileformat.info/info/unicode/char/0252C/index.htm) | ┬ | BOX DRAWINGS LIGHT DOWN AND HORIZONTAL | Box Drawing | So | R | U | R | VVHVVVHHHH |
| [U+252D](http://www.fileformat.info/info/unicode/char/0252D/index.htm) | ┭ | BOX DRAWINGS LEFT HEAVY AND RIGHT DOWN LIGHT | Box Drawing | So | R | U | R | HVHVVVnnHH |
| ... |  |  |  |  |  |  |  |  |
| [U+252F](http://www.fileformat.info/info/unicode/char/0252F/index.htm) | ┯ | BOX DRAWINGS DOWN LIGHT AND HORIZONTAL HEAVY | Box Drawing | So | R | U | R | VVHVVVnnHH |
| ... |  |  |  |  |  |  |  |  |
| [U+2531](http://www.fileformat.info/info/unicode/char/02531/index.htm) | ┱ | BOX DRAWINGS RIGHT LIGHT AND LEFT DOWN HEAVY | Box Drawing | So | R | U | R | HVHVVVnnHH |
| ... |  |  |  |  |  |  |  |  |
| [U+2533](http://www.fileformat.info/info/unicode/char/02533/index.htm) | ┳ | BOX DRAWINGS HEAVY DOWN AND HORIZONTAL | Box Drawing | So | R | U | R | VVHVVVnnHH |
| [U+2534](http://www.fileformat.info/info/unicode/char/02534/index.htm) | ┴ | BOX DRAWINGS LIGHT UP AND HORIZONTAL | Box Drawing | So | R | U | R | VVHVVVHHHH |
| [U+2535](http://www.fileformat.info/info/unicode/char/02535/index.htm) | ┵ | BOX DRAWINGS LEFT HEAVY AND RIGHT UP LIGHT | Box Drawing | So | R | U | R | HVHVVVnnHH |
| ... |  |  |  |  |  |  |  |  |
| [U+2537](http://www.fileformat.info/info/unicode/char/02537/index.htm) | ┷ | BOX DRAWINGS UP LIGHT AND HORIZONTAL HEAVY | Box Drawing | So | R | U | R | VVHVVVnnHH |
| ... |  |  |  |  |  |  |  |  |
| [U+2539](http://www.fileformat.info/info/unicode/char/02539/index.htm) | ┹ | BOX DRAWINGS RIGHT LIGHT AND LEFT UP HEAVY | Box Drawing | So | R | U | R | HVHVVVnnHH |
| ... |  |  |  |  |  |  |  |  |
| [U+253B](http://www.fileformat.info/info/unicode/char/0253B/index.htm) | ┻ | BOX DRAWINGS HEAVY UP AND HORIZONTAL | Box Drawing | So | R | U | R | VVHVVVnnHH |
| [U+253C](http://www.fileformat.info/info/unicode/char/0253C/index.htm) | ┼ | BOX DRAWINGS LIGHT VERTICAL AND HORIZONTAL | Box Drawing | So | R | U | R | VHHHHHHHHH |
| [U+253D](http://www.fileformat.info/info/unicode/char/0253D/index.htm) | ┽ | BOX DRAWINGS LEFT HEAVY AND RIGHT VERTICAL LIGHT | Box Drawing | So | R | U | R | HVHVVVnnHH |
| ... |  |  |  |  |  |  |  |  |
| [U+253F](http://www.fileformat.info/info/unicode/char/0253F/index.htm) | ┿ | BOX DRAWINGS VERTICAL LIGHT AND HORIZONTAL HEAVY | Box Drawing | So | R | U | R | VVHVVVHHHH |
| [U+2540](http://www.fileformat.info/info/unicode/char/02540/index.htm) | ╀ | BOX DRAWINGS UP HEAVY AND DOWN HORIZONTAL LIGHT | Box Drawing | So | R | U | R | HVHVVVnnHH |
| ... |  |  |  |  |  |  |  |  |
| [U+2542](http://www.fileformat.info/info/unicode/char/02542/index.htm) | ╂ | BOX DRAWINGS VERTICAL HEAVY AND HORIZONTAL LIGHT | Box Drawing | So | R | U | R | VVHVVVnnHH |
| [U+2543](http://www.fileformat.info/info/unicode/char/02543/index.htm) | ╃ | BOX DRAWINGS LEFT UP HEAVY AND RIGHT DOWN LIGHT | Box Drawing | So | R | U | R | HVHVVVnnHH |
| ... |  |  |  |  |  |  |  |  |
| [U+254B](http://www.fileformat.info/info/unicode/char/0254B/index.htm) | ╋ | BOX DRAWINGS HEAVY VERTICAL AND HORIZONTAL | Box Drawing | So | R | U | R | VHHHHHnnHH |
| [U+2574](http://www.fileformat.info/info/unicode/char/02574/index.htm) | ╴ | BOX DRAWINGS LIGHT LEFT | Box Drawing | So | R | U | R | HHnnnnVV |
| [U+261C](http://www.fileformat.info/info/unicode/char/0261C/index.htm) | ☜ | WHITE LEFT POINTING INDEX | Miscellaneous Symbols | So | R | A | R | HVnVVV |
| [U+261D](http://www.fileformat.info/info/unicode/char/0261D/index.htm) | ☝ | WHITE UP POINTING INDEX | Miscellaneous Symbols | So | R | A | R | HVnVVV |
| [U+261E](http://www.fileformat.info/info/unicode/char/0261E/index.htm) | ☞ | WHITE RIGHT POINTING INDEX | Miscellaneous Symbols | So | R | A | R | HVnVVV |
| [U+261F](http://www.fileformat.info/info/unicode/char/0261F/index.htm) | ☟ | WHITE DOWN POINTING INDEX | Miscellaneous Symbols | So | R | A | R | HVnVVV |
| [U+2702](http://www.fileformat.info/info/unicode/char/02702/index.htm) | ✂ | BLACK SCISSORS | Dingbats | So | U | U | U | HVnVVV |
| [U+27A1](http://www.fileformat.info/info/unicode/char/027A1/index.htm) | ➡ | BLACK RIGHTWARDS ARROW | Dingbats | So | R | A | R | HVnVVV |
| [U+2B05](http://www.fileformat.info/info/unicode/char/02B05/index.htm) | ⬅ | LEFTWARDS BLACK ARROW | Miscellaneous Symbols and Arrows | So | R | A | R | nnnVVV |
| [U+2B06](http://www.fileformat.info/info/unicode/char/02B06/index.htm) | ⬆ | UPWARDS BLACK ARROW | Miscellaneous Symbols and Arrows | So | R | A | R | nnnVVV |
| [U+2B07](http://www.fileformat.info/info/unicode/char/02B07/index.htm) | ⬇ | DOWNWARDS BLACK ARROW | Miscellaneous Symbols and Arrows | So | R | A | R | nnnVVV |
| [U+3001](http://www.fileformat.info/info/unicode/char/03001/index.htm) | 、 | IDEOGRAPHIC COMMA | CJK Symbols and Punctuation | Po | Tu | TU | Tu | VVVVVVHVVV |
| [U+3002](http://www.fileformat.info/info/unicode/char/03002/index.htm) | 。 | IDEOGRAPHIC FULL STOP | CJK Symbols and Punctuation | Po | Tu | TU | Tu | VVVVVVHVVV |
| [U+3008](http://www.fileformat.info/info/unicode/char/03008/index.htm) | 〈 | LEFT ANGLE BRACKET | CJK Symbols and Punctuation | Ps | Tr | TR | Tr | VVVVVVVVVV |
| [U+3009](http://www.fileformat.info/info/unicode/char/03009/index.htm) | 〉 | RIGHT ANGLE BRACKET | CJK Symbols and Punctuation | Pe | Tr | TR | Tr | VVVVVVVVVV |
| [U+300A](http://www.fileformat.info/info/unicode/char/0300A/index.htm) | 《 | LEFT DOUBLE ANGLE BRACKET | CJK Symbols and Punctuation | Ps | Tr | TR | Tr | VVVVVVVVVV |
| [U+300B](http://www.fileformat.info/info/unicode/char/0300B/index.htm) | 》 | RIGHT DOUBLE ANGLE BRACKET | CJK Symbols and Punctuation | Pe | Tr | TR | Tr | VVVVVVVVVV |
| [U+300C](http://www.fileformat.info/info/unicode/char/0300C/index.htm) | 「 | LEFT CORNER BRACKET | CJK Symbols and Punctuation | Ps | Tr | TR | Tr | VVVVVVVVVV |
| [U+300D](http://www.fileformat.info/info/unicode/char/0300D/index.htm) | 」 | RIGHT CORNER BRACKET | CJK Symbols and Punctuation | Pe | Tr | TR | Tr | VVVVVVVVVV |
| [U+300E](http://www.fileformat.info/info/unicode/char/0300E/index.htm) | 『 | LEFT WHITE CORNER BRACKET | CJK Symbols and Punctuation | Ps | Tr | TR | Tr | VVVVVVVVVV |
| [U+300F](http://www.fileformat.info/info/unicode/char/0300F/index.htm) | 』 | RIGHT WHITE CORNER BRACKET | CJK Symbols and Punctuation | Pe | Tr | TR | Tr | VVVVVVVVVV |
| [U+3010](http://www.fileformat.info/info/unicode/char/03010/index.htm) | 【 | LEFT BLACK LENTICULAR BRACKET | CJK Symbols and Punctuation | Ps | Tr | TR | Tr | VVVVVVVVVV |
| [U+3011](http://www.fileformat.info/info/unicode/char/03011/index.htm) | 】 | RIGHT BLACK LENTICULAR BRACKET | CJK Symbols and Punctuation | Pe | Tr | TR | Tr | VVVVVVVVVV |
| [U+3013](http://www.fileformat.info/info/unicode/char/03013/index.htm) | 〓 | GETA MARK | CJK Symbols and Punctuation | So | U | U | U | VHVHHHnHVV |
| [U+3014](http://www.fileformat.info/info/unicode/char/03014/index.htm) | 〔 | LEFT TORTOISE SHELL BRACKET | CJK Symbols and Punctuation | Ps | Tr | TR | Tr | VVVVVVVVVV |
| [U+3015](http://www.fileformat.info/info/unicode/char/03015/index.htm) | 〕 | RIGHT TORTOISE SHELL BRACKET | CJK Symbols and Punctuation | Pe | Tr | TR | Tr | VVVVVVVVVV |
| [U+3016](http://www.fileformat.info/info/unicode/char/03016/index.htm) | 〖 | LEFT WHITE LENTICULAR BRACKET | CJK Symbols and Punctuation | Ps | Tr | TR | Tr | VVVnVVnVVV |
| [U+3017](http://www.fileformat.info/info/unicode/char/03017/index.htm) | 〗 | RIGHT WHITE LENTICULAR BRACKET | CJK Symbols and Punctuation | Pe | Tr | TR | Tr | VVVnVVnVVV |
| [U+3018](http://www.fileformat.info/info/unicode/char/03018/index.htm) | 〘 | LEFT WHITE TORTOISE SHELL BRACKET | CJK Symbols and Punctuation | Ps | Tr | TR | Tr | VVnVVVnVnV |
| [U+3019](http://www.fileformat.info/info/unicode/char/03019/index.htm) | 〙 | RIGHT WHITE TORTOISE SHELL BRACKET | CJK Symbols and Punctuation | Pe | Tr | TR | Tr | VVnVVVnVnV |
| [U+301A](http://www.fileformat.info/info/unicode/char/0301A/index.htm) | 〚 | LEFT WHITE SQUARE BRACKET | CJK Symbols and Punctuation | Ps | Tr | TR | Tr | VHnnnnnVnV |
| [U+301B](http://www.fileformat.info/info/unicode/char/0301B/index.htm) | 〛 | RIGHT WHITE SQUARE BRACKET | CJK Symbols and Punctuation | Pe | Tr | TR | Tr | VHnnnnnVnV |
| [U+301C](http://www.fileformat.info/info/unicode/char/0301C/index.htm) | 〜 | WAVE DASH | CJK Symbols and Punctuation | Pd | Tr | TR | Tr | VVnVVVHVnH |
| [U+301D](http://www.fileformat.info/info/unicode/char/0301D/index.htm) | 〝 | REVERSED DOUBLE PRIME QUOTATION MARK | CJK Symbols and Punctuation | Ps | Tr | TR | Tu | VVHVVVVVHH |
| [U+301E](http://www.fileformat.info/info/unicode/char/0301E/index.htm) | 〞 | DOUBLE PRIME QUOTATION MARK | CJK Symbols and Punctuation | Pe | Tr | TR | Tu | VHHnnnVVHH |
| [U+301F](http://www.fileformat.info/info/unicode/char/0301F/index.htm) | 〟 | LOW DOUBLE PRIME QUOTATION MARK | CJK Symbols and Punctuation | Pe | Tr | TR | Tu | VVnVVVnHnH |
| [U+3030](http://www.fileformat.info/info/unicode/char/03030/index.htm) | 〰 | WAVY DASH | CJK Symbols and Punctuation | Pd | Tr | TR | Tr | VHnHHHHHnH |
| [U+303B](http://www.fileformat.info/info/unicode/char/0303B/index.htm) | 〻 | VERTICAL IDEOGRAPHIC ITERATION MARK | CJK Symbols and Punctuation | Lm | U | U | U | HVnHHHnHnH |
| [U+3041](http://www.fileformat.info/info/unicode/char/03041/index.htm) | ぁ | HIRAGANA LETTER SMALL A | Hiragana | Lo | Tu | TU | Tu | VVVVVVHVVV |
| [U+3042](http://www.fileformat.info/info/unicode/char/03042/index.htm) | あ | HIRAGANA LETTER A | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+3043](http://www.fileformat.info/info/unicode/char/03043/index.htm) | ぃ | HIRAGANA LETTER SMALL I | Hiragana | Lo | Tu | TU | Tu | VVVVVVHVVV |
| [U+3044](http://www.fileformat.info/info/unicode/char/03044/index.htm) | い | HIRAGANA LETTER I | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+3045](http://www.fileformat.info/info/unicode/char/03045/index.htm) | ぅ | HIRAGANA LETTER SMALL U | Hiragana | Lo | Tu | TU | Tu | VVVVVVHVVV |
| [U+3046](http://www.fileformat.info/info/unicode/char/03046/index.htm) | う | HIRAGANA LETTER U | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+3047](http://www.fileformat.info/info/unicode/char/03047/index.htm) | ぇ | HIRAGANA LETTER SMALL E | Hiragana | Lo | Tu | TU | Tu | VVVVVVHVVV |
| [U+3048](http://www.fileformat.info/info/unicode/char/03048/index.htm) | え | HIRAGANA LETTER E | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+3049](http://www.fileformat.info/info/unicode/char/03049/index.htm) | ぉ | HIRAGANA LETTER SMALL O | Hiragana | Lo | Tu | TU | Tu | VVVVVVHVVV |
| [U+304A](http://www.fileformat.info/info/unicode/char/0304A/index.htm) | お | HIRAGANA LETTER O | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+304B](http://www.fileformat.info/info/unicode/char/0304B/index.htm) | か | HIRAGANA LETTER KA | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+304C](http://www.fileformat.info/info/unicode/char/0304C/index.htm) | が | HIRAGANA LETTER GA | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+304D](http://www.fileformat.info/info/unicode/char/0304D/index.htm) | き | HIRAGANA LETTER KI | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+304E](http://www.fileformat.info/info/unicode/char/0304E/index.htm) | ぎ | HIRAGANA LETTER GI | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+304F](http://www.fileformat.info/info/unicode/char/0304F/index.htm) | く | HIRAGANA LETTER KU | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+3050](http://www.fileformat.info/info/unicode/char/03050/index.htm) | ぐ | HIRAGANA LETTER GU | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+3051](http://www.fileformat.info/info/unicode/char/03051/index.htm) | け | HIRAGANA LETTER KE | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+3052](http://www.fileformat.info/info/unicode/char/03052/index.htm) | げ | HIRAGANA LETTER GE | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+3053](http://www.fileformat.info/info/unicode/char/03053/index.htm) | こ | HIRAGANA LETTER KO | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+3054](http://www.fileformat.info/info/unicode/char/03054/index.htm) | ご | HIRAGANA LETTER GO | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+3055](http://www.fileformat.info/info/unicode/char/03055/index.htm) | さ | HIRAGANA LETTER SA | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+3056](http://www.fileformat.info/info/unicode/char/03056/index.htm) | ざ | HIRAGANA LETTER ZA | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+3057](http://www.fileformat.info/info/unicode/char/03057/index.htm) | し | HIRAGANA LETTER SI | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+3058](http://www.fileformat.info/info/unicode/char/03058/index.htm) | じ | HIRAGANA LETTER ZI | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+3059](http://www.fileformat.info/info/unicode/char/03059/index.htm) | す | HIRAGANA LETTER SU | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+305A](http://www.fileformat.info/info/unicode/char/0305A/index.htm) | ず | HIRAGANA LETTER ZU | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+305B](http://www.fileformat.info/info/unicode/char/0305B/index.htm) | せ | HIRAGANA LETTER SE | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+305C](http://www.fileformat.info/info/unicode/char/0305C/index.htm) | ぜ | HIRAGANA LETTER ZE | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+305D](http://www.fileformat.info/info/unicode/char/0305D/index.htm) | そ | HIRAGANA LETTER SO | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+305E](http://www.fileformat.info/info/unicode/char/0305E/index.htm) | ぞ | HIRAGANA LETTER ZO | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+305F](http://www.fileformat.info/info/unicode/char/0305F/index.htm) | た | HIRAGANA LETTER TA | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+3060](http://www.fileformat.info/info/unicode/char/03060/index.htm) | だ | HIRAGANA LETTER DA | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+3061](http://www.fileformat.info/info/unicode/char/03061/index.htm) | ち | HIRAGANA LETTER TI | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+3062](http://www.fileformat.info/info/unicode/char/03062/index.htm) | ぢ | HIRAGANA LETTER DI | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+3063](http://www.fileformat.info/info/unicode/char/03063/index.htm) | っ | HIRAGANA LETTER SMALL TU | Hiragana | Lo | Tu | TU | Tu | VVVVVVHVVV |
| [U+3064](http://www.fileformat.info/info/unicode/char/03064/index.htm) | つ | HIRAGANA LETTER TU | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+3065](http://www.fileformat.info/info/unicode/char/03065/index.htm) | づ | HIRAGANA LETTER DU | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+3066](http://www.fileformat.info/info/unicode/char/03066/index.htm) | て | HIRAGANA LETTER TE | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+3067](http://www.fileformat.info/info/unicode/char/03067/index.htm) | で | HIRAGANA LETTER DE | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+3068](http://www.fileformat.info/info/unicode/char/03068/index.htm) | と | HIRAGANA LETTER TO | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+3069](http://www.fileformat.info/info/unicode/char/03069/index.htm) | ど | HIRAGANA LETTER DO | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+306A](http://www.fileformat.info/info/unicode/char/0306A/index.htm) | な | HIRAGANA LETTER NA | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+306B](http://www.fileformat.info/info/unicode/char/0306B/index.htm) | に | HIRAGANA LETTER NI | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+306C](http://www.fileformat.info/info/unicode/char/0306C/index.htm) | ぬ | HIRAGANA LETTER NU | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+306D](http://www.fileformat.info/info/unicode/char/0306D/index.htm) | ね | HIRAGANA LETTER NE | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+306E](http://www.fileformat.info/info/unicode/char/0306E/index.htm) | の | HIRAGANA LETTER NO | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+306F](http://www.fileformat.info/info/unicode/char/0306F/index.htm) | は | HIRAGANA LETTER HA | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+3070](http://www.fileformat.info/info/unicode/char/03070/index.htm) | ば | HIRAGANA LETTER BA | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+3071](http://www.fileformat.info/info/unicode/char/03071/index.htm) | ぱ | HIRAGANA LETTER PA | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+3072](http://www.fileformat.info/info/unicode/char/03072/index.htm) | ひ | HIRAGANA LETTER HI | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+3073](http://www.fileformat.info/info/unicode/char/03073/index.htm) | び | HIRAGANA LETTER BI | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+3074](http://www.fileformat.info/info/unicode/char/03074/index.htm) | ぴ | HIRAGANA LETTER PI | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+3075](http://www.fileformat.info/info/unicode/char/03075/index.htm) | ふ | HIRAGANA LETTER HU | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+3076](http://www.fileformat.info/info/unicode/char/03076/index.htm) | ぶ | HIRAGANA LETTER BU | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+3077](http://www.fileformat.info/info/unicode/char/03077/index.htm) | ぷ | HIRAGANA LETTER PU | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+3078](http://www.fileformat.info/info/unicode/char/03078/index.htm) | へ | HIRAGANA LETTER HE | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+3079](http://www.fileformat.info/info/unicode/char/03079/index.htm) | べ | HIRAGANA LETTER BE | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+307A](http://www.fileformat.info/info/unicode/char/0307A/index.htm) | ぺ | HIRAGANA LETTER PE | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+307B](http://www.fileformat.info/info/unicode/char/0307B/index.htm) | ほ | HIRAGANA LETTER HO | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+307C](http://www.fileformat.info/info/unicode/char/0307C/index.htm) | ぼ | HIRAGANA LETTER BO | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+307D](http://www.fileformat.info/info/unicode/char/0307D/index.htm) | ぽ | HIRAGANA LETTER PO | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+307E](http://www.fileformat.info/info/unicode/char/0307E/index.htm) | ま | HIRAGANA LETTER MA | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+307F](http://www.fileformat.info/info/unicode/char/0307F/index.htm) | み | HIRAGANA LETTER MI | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+3080](http://www.fileformat.info/info/unicode/char/03080/index.htm) | む | HIRAGANA LETTER MU | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+3081](http://www.fileformat.info/info/unicode/char/03081/index.htm) | め | HIRAGANA LETTER ME | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+3082](http://www.fileformat.info/info/unicode/char/03082/index.htm) | も | HIRAGANA LETTER MO | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+3083](http://www.fileformat.info/info/unicode/char/03083/index.htm) | ゃ | HIRAGANA LETTER SMALL YA | Hiragana | Lo | Tu | TU | Tu | VVVVVVHVVV |
| [U+3084](http://www.fileformat.info/info/unicode/char/03084/index.htm) | や | HIRAGANA LETTER YA | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+3085](http://www.fileformat.info/info/unicode/char/03085/index.htm) | ゅ | HIRAGANA LETTER SMALL YU | Hiragana | Lo | Tu | TU | Tu | VVVVVVHVVV |
| [U+3086](http://www.fileformat.info/info/unicode/char/03086/index.htm) | ゆ | HIRAGANA LETTER YU | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+3087](http://www.fileformat.info/info/unicode/char/03087/index.htm) | ょ | HIRAGANA LETTER SMALL YO | Hiragana | Lo | Tu | TU | Tu | VVVVVVHVVV |
| [U+3088](http://www.fileformat.info/info/unicode/char/03088/index.htm) | よ | HIRAGANA LETTER YO | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+3089](http://www.fileformat.info/info/unicode/char/03089/index.htm) | ら | HIRAGANA LETTER RA | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+308A](http://www.fileformat.info/info/unicode/char/0308A/index.htm) | り | HIRAGANA LETTER RI | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+308B](http://www.fileformat.info/info/unicode/char/0308B/index.htm) | る | HIRAGANA LETTER RU | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+308C](http://www.fileformat.info/info/unicode/char/0308C/index.htm) | れ | HIRAGANA LETTER RE | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+308D](http://www.fileformat.info/info/unicode/char/0308D/index.htm) | ろ | HIRAGANA LETTER RO | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+308E](http://www.fileformat.info/info/unicode/char/0308E/index.htm) | ゎ | HIRAGANA LETTER SMALL WA | Hiragana | Lo | Tu | TU | Tu | VVVVVVHVVV |
| [U+308F](http://www.fileformat.info/info/unicode/char/0308F/index.htm) | わ | HIRAGANA LETTER WA | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+3090](http://www.fileformat.info/info/unicode/char/03090/index.htm) | ゐ | HIRAGANA LETTER WI | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+3091](http://www.fileformat.info/info/unicode/char/03091/index.htm) | ゑ | HIRAGANA LETTER WE | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+3092](http://www.fileformat.info/info/unicode/char/03092/index.htm) | を | HIRAGANA LETTER WO | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+3093](http://www.fileformat.info/info/unicode/char/03093/index.htm) | ん | HIRAGANA LETTER N | Hiragana | Lo | U | U | U | HHHHHHHVHV |
| [U+3094](http://www.fileformat.info/info/unicode/char/03094/index.htm) | ゔ | HIRAGANA LETTER VU | Hiragana | Lo | U | U | U | HHHHHHnVnV |
| [U+3095](http://www.fileformat.info/info/unicode/char/03095/index.htm) | ゕ | HIRAGANA LETTER SMALL KA | Hiragana | Lo | Tu | TU | Tu | VVHVVVnVnV |
| [U+3096](http://www.fileformat.info/info/unicode/char/03096/index.htm) | ゖ | HIRAGANA LETTER SMALL KE | Hiragana | Lo | Tu | TU | Tu | VVHVVVnVnV |
| [U+3099](http://www.fileformat.info/info/unicode/char/03099/index.htm) | ゙ | COMBINING KATAKANA-HIRAGANA VOICED SOUND MARK | Hiragana | Mn | U | IU | U | HVnnHHnVnV |
| [U+309A](http://www.fileformat.info/info/unicode/char/0309A/index.htm) | ゚ | COMBINING KATAKANA-HIRAGANA SEMI-VOICED SOUND MARK | Hiragana | Mn | U | IU | U | HVnnHHnVnV |
| [U+309B](http://www.fileformat.info/info/unicode/char/0309B/index.htm) | ゛ | KATAKANA-HIRAGANA VOICED SOUND MARK | Hiragana | Sk | Tu | TU | Tu | HVHVVVHVHV |
| [U+309C](http://www.fileformat.info/info/unicode/char/0309C/index.htm) | ゜ | KATAKANA-HIRAGANA SEMI-VOICED SOUND MARK | Hiragana | Sk | Tu | TU | Tu | HVHVVVHVHV |
| [U+309D](http://www.fileformat.info/info/unicode/char/0309D/index.htm) | ゝ | HIRAGANA ITERATION MARK | Hiragana | Lm | Tu | TU | Tu | HHHHHHHVHV |
| [U+309E](http://www.fileformat.info/info/unicode/char/0309E/index.htm) | ゞ | HIRAGANA VOICED ITERATION MARK | Hiragana | Lm | Tu | TU | Tu | HHHHHHHVHV |
| [U+309F](http://www.fileformat.info/info/unicode/char/0309F/index.htm) | ゟ | HIRAGANA DIGRAPH YORI | Hiragana | Lo | U | U | U | HHnHHHnVnV |
| [U+30A0](http://www.fileformat.info/info/unicode/char/030A0/index.htm) | ゠ | KATAKANA-HIRAGANA DOUBLE HYPHEN | Katakana | Pd | Tr | TR | Tr | VVnnVVnVnV |
| [U+30A1](http://www.fileformat.info/info/unicode/char/030A1/index.htm) | ァ | KATAKANA LETTER SMALL A | Katakana | Lo | Tu | TU | Tu | VVVVVVHVVV |
| [U+30A2](http://www.fileformat.info/info/unicode/char/030A2/index.htm) | ア | KATAKANA LETTER A | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30A3](http://www.fileformat.info/info/unicode/char/030A3/index.htm) | ィ | KATAKANA LETTER SMALL I | Katakana | Lo | Tu | TU | Tu | VVVVVVHVVV |
| [U+30A4](http://www.fileformat.info/info/unicode/char/030A4/index.htm) | イ | KATAKANA LETTER I | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30A5](http://www.fileformat.info/info/unicode/char/030A5/index.htm) | ゥ | KATAKANA LETTER SMALL U | Katakana | Lo | Tu | TU | Tu | VVVVVVHVVV |
| [U+30A6](http://www.fileformat.info/info/unicode/char/030A6/index.htm) | ウ | KATAKANA LETTER U | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30A7](http://www.fileformat.info/info/unicode/char/030A7/index.htm) | ェ | KATAKANA LETTER SMALL E | Katakana | Lo | Tu | TU | Tu | VVVVVVHVVV |
| [U+30A8](http://www.fileformat.info/info/unicode/char/030A8/index.htm) | エ | KATAKANA LETTER E | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30A9](http://www.fileformat.info/info/unicode/char/030A9/index.htm) | ォ | KATAKANA LETTER SMALL O | Katakana | Lo | Tu | TU | Tu | VVVVVVHVVV |
| [U+30AA](http://www.fileformat.info/info/unicode/char/030AA/index.htm) | オ | KATAKANA LETTER O | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30AB](http://www.fileformat.info/info/unicode/char/030AB/index.htm) | カ | KATAKANA LETTER KA | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30AC](http://www.fileformat.info/info/unicode/char/030AC/index.htm) | ガ | KATAKANA LETTER GA | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30AD](http://www.fileformat.info/info/unicode/char/030AD/index.htm) | キ | KATAKANA LETTER KI | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30AE](http://www.fileformat.info/info/unicode/char/030AE/index.htm) | ギ | KATAKANA LETTER GI | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30AF](http://www.fileformat.info/info/unicode/char/030AF/index.htm) | ク | KATAKANA LETTER KU | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30B0](http://www.fileformat.info/info/unicode/char/030B0/index.htm) | グ | KATAKANA LETTER GU | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30B1](http://www.fileformat.info/info/unicode/char/030B1/index.htm) | ケ | KATAKANA LETTER KE | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30B2](http://www.fileformat.info/info/unicode/char/030B2/index.htm) | ゲ | KATAKANA LETTER GE | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30B3](http://www.fileformat.info/info/unicode/char/030B3/index.htm) | コ | KATAKANA LETTER KO | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30B4](http://www.fileformat.info/info/unicode/char/030B4/index.htm) | ゴ | KATAKANA LETTER GO | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30B5](http://www.fileformat.info/info/unicode/char/030B5/index.htm) | サ | KATAKANA LETTER SA | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30B6](http://www.fileformat.info/info/unicode/char/030B6/index.htm) | ザ | KATAKANA LETTER ZA | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30B7](http://www.fileformat.info/info/unicode/char/030B7/index.htm) | シ | KATAKANA LETTER SI | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30B8](http://www.fileformat.info/info/unicode/char/030B8/index.htm) | ジ | KATAKANA LETTER ZI | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30B9](http://www.fileformat.info/info/unicode/char/030B9/index.htm) | ス | KATAKANA LETTER SU | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30BA](http://www.fileformat.info/info/unicode/char/030BA/index.htm) | ズ | KATAKANA LETTER ZU | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30BB](http://www.fileformat.info/info/unicode/char/030BB/index.htm) | セ | KATAKANA LETTER SE | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30BC](http://www.fileformat.info/info/unicode/char/030BC/index.htm) | ゼ | KATAKANA LETTER ZE | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30BD](http://www.fileformat.info/info/unicode/char/030BD/index.htm) | ソ | KATAKANA LETTER SO | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30BE](http://www.fileformat.info/info/unicode/char/030BE/index.htm) | ゾ | KATAKANA LETTER ZO | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30BF](http://www.fileformat.info/info/unicode/char/030BF/index.htm) | タ | KATAKANA LETTER TA | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30C0](http://www.fileformat.info/info/unicode/char/030C0/index.htm) | ダ | KATAKANA LETTER DA | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30C1](http://www.fileformat.info/info/unicode/char/030C1/index.htm) | チ | KATAKANA LETTER TI | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30C2](http://www.fileformat.info/info/unicode/char/030C2/index.htm) | ヂ | KATAKANA LETTER DI | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30C3](http://www.fileformat.info/info/unicode/char/030C3/index.htm) | ッ | KATAKANA LETTER SMALL TU | Katakana | Lo | Tu | TU | Tu | VVVVVVHVVV |
| [U+30C4](http://www.fileformat.info/info/unicode/char/030C4/index.htm) | ツ | KATAKANA LETTER TU | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30C5](http://www.fileformat.info/info/unicode/char/030C5/index.htm) | ヅ | KATAKANA LETTER DU | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30C6](http://www.fileformat.info/info/unicode/char/030C6/index.htm) | テ | KATAKANA LETTER TE | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30C7](http://www.fileformat.info/info/unicode/char/030C7/index.htm) | デ | KATAKANA LETTER DE | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30C8](http://www.fileformat.info/info/unicode/char/030C8/index.htm) | ト | KATAKANA LETTER TO | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30C9](http://www.fileformat.info/info/unicode/char/030C9/index.htm) | ド | KATAKANA LETTER DO | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30CA](http://www.fileformat.info/info/unicode/char/030CA/index.htm) | ナ | KATAKANA LETTER NA | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30CB](http://www.fileformat.info/info/unicode/char/030CB/index.htm) | ニ | KATAKANA LETTER NI | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30CC](http://www.fileformat.info/info/unicode/char/030CC/index.htm) | ヌ | KATAKANA LETTER NU | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30CD](http://www.fileformat.info/info/unicode/char/030CD/index.htm) | ネ | KATAKANA LETTER NE | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30CE](http://www.fileformat.info/info/unicode/char/030CE/index.htm) | ノ | KATAKANA LETTER NO | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30CF](http://www.fileformat.info/info/unicode/char/030CF/index.htm) | ハ | KATAKANA LETTER HA | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30D0](http://www.fileformat.info/info/unicode/char/030D0/index.htm) | バ | KATAKANA LETTER BA | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30D1](http://www.fileformat.info/info/unicode/char/030D1/index.htm) | パ | KATAKANA LETTER PA | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30D2](http://www.fileformat.info/info/unicode/char/030D2/index.htm) | ヒ | KATAKANA LETTER HI | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30D3](http://www.fileformat.info/info/unicode/char/030D3/index.htm) | ビ | KATAKANA LETTER BI | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30D4](http://www.fileformat.info/info/unicode/char/030D4/index.htm) | ピ | KATAKANA LETTER PI | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30D5](http://www.fileformat.info/info/unicode/char/030D5/index.htm) | フ | KATAKANA LETTER HU | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30D6](http://www.fileformat.info/info/unicode/char/030D6/index.htm) | ブ | KATAKANA LETTER BU | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30D7](http://www.fileformat.info/info/unicode/char/030D7/index.htm) | プ | KATAKANA LETTER PU | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30D8](http://www.fileformat.info/info/unicode/char/030D8/index.htm) | ヘ | KATAKANA LETTER HE | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30D9](http://www.fileformat.info/info/unicode/char/030D9/index.htm) | ベ | KATAKANA LETTER BE | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30DA](http://www.fileformat.info/info/unicode/char/030DA/index.htm) | ペ | KATAKANA LETTER PE | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30DB](http://www.fileformat.info/info/unicode/char/030DB/index.htm) | ホ | KATAKANA LETTER HO | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30DC](http://www.fileformat.info/info/unicode/char/030DC/index.htm) | ボ | KATAKANA LETTER BO | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30DD](http://www.fileformat.info/info/unicode/char/030DD/index.htm) | ポ | KATAKANA LETTER PO | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30DE](http://www.fileformat.info/info/unicode/char/030DE/index.htm) | マ | KATAKANA LETTER MA | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30DF](http://www.fileformat.info/info/unicode/char/030DF/index.htm) | ミ | KATAKANA LETTER MI | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30E0](http://www.fileformat.info/info/unicode/char/030E0/index.htm) | ム | KATAKANA LETTER MU | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30E1](http://www.fileformat.info/info/unicode/char/030E1/index.htm) | メ | KATAKANA LETTER ME | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30E2](http://www.fileformat.info/info/unicode/char/030E2/index.htm) | モ | KATAKANA LETTER MO | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30E3](http://www.fileformat.info/info/unicode/char/030E3/index.htm) | ャ | KATAKANA LETTER SMALL YA | Katakana | Lo | Tu | TU | Tu | VVVVVVHVVV |
| [U+30E4](http://www.fileformat.info/info/unicode/char/030E4/index.htm) | ヤ | KATAKANA LETTER YA | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30E5](http://www.fileformat.info/info/unicode/char/030E5/index.htm) | ュ | KATAKANA LETTER SMALL YU | Katakana | Lo | Tu | TU | Tu | VVVVVVHVVV |
| [U+30E6](http://www.fileformat.info/info/unicode/char/030E6/index.htm) | ユ | KATAKANA LETTER YU | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30E7](http://www.fileformat.info/info/unicode/char/030E7/index.htm) | ョ | KATAKANA LETTER SMALL YO | Katakana | Lo | Tu | TU | Tu | VVVVVVHVVV |
| [U+30E8](http://www.fileformat.info/info/unicode/char/030E8/index.htm) | ヨ | KATAKANA LETTER YO | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30E9](http://www.fileformat.info/info/unicode/char/030E9/index.htm) | ラ | KATAKANA LETTER RA | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30EA](http://www.fileformat.info/info/unicode/char/030EA/index.htm) | リ | KATAKANA LETTER RI | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30EB](http://www.fileformat.info/info/unicode/char/030EB/index.htm) | ル | KATAKANA LETTER RU | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30EC](http://www.fileformat.info/info/unicode/char/030EC/index.htm) | レ | KATAKANA LETTER RE | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30ED](http://www.fileformat.info/info/unicode/char/030ED/index.htm) | ロ | KATAKANA LETTER RO | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30EE](http://www.fileformat.info/info/unicode/char/030EE/index.htm) | ヮ | KATAKANA LETTER SMALL WA | Katakana | Lo | Tu | TU | Tu | VVVVVVHVVV |
| [U+30EF](http://www.fileformat.info/info/unicode/char/030EF/index.htm) | ワ | KATAKANA LETTER WA | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30F0](http://www.fileformat.info/info/unicode/char/030F0/index.htm) | ヰ | KATAKANA LETTER WI | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30F1](http://www.fileformat.info/info/unicode/char/030F1/index.htm) | ヱ | KATAKANA LETTER WE | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30F2](http://www.fileformat.info/info/unicode/char/030F2/index.htm) | ヲ | KATAKANA LETTER WO | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30F3](http://www.fileformat.info/info/unicode/char/030F3/index.htm) | ン | KATAKANA LETTER N | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30F4](http://www.fileformat.info/info/unicode/char/030F4/index.htm) | ヴ | KATAKANA LETTER VU | Katakana | Lo | U | U | U | HHHHHHHVHV |
| [U+30F5](http://www.fileformat.info/info/unicode/char/030F5/index.htm) | ヵ | KATAKANA LETTER SMALL KA | Katakana | Lo | Tu | TU | Tu | VVVVVVHVVV |
| [U+30F6](http://www.fileformat.info/info/unicode/char/030F6/index.htm) | ヶ | KATAKANA LETTER SMALL KE | Katakana | Lo | Tu | TU | Tu | VVVVVVHVVV |
| [U+30F7](http://www.fileformat.info/info/unicode/char/030F7/index.htm) | ヷ | KATAKANA LETTER VA | Katakana | Lo | U | U | U | HHHHHHnVnV |
| [U+30F8](http://www.fileformat.info/info/unicode/char/030F8/index.htm) | ヸ | KATAKANA LETTER VI | Katakana | Lo | U | U | U | HHHHHHnVnV |
| [U+30F9](http://www.fileformat.info/info/unicode/char/030F9/index.htm) | ヹ | KATAKANA LETTER VE | Katakana | Lo | U | U | U | HHHHHHnVnV |
| [U+30FA](http://www.fileformat.info/info/unicode/char/030FA/index.htm) | ヺ | KATAKANA LETTER VO | Katakana | Lo | U | U | U | HHHHHHnVnV |
| [U+30FB](http://www.fileformat.info/info/unicode/char/030FB/index.htm) | ・ | KATAKANA MIDDLE DOT | Katakana | Po | U | U | U | HHHHHHHVnV |
| [U+30FC](http://www.fileformat.info/info/unicode/char/030FC/index.htm) | ー | KATAKANA-HIRAGANA PROLONGED SOUND MARK | Katakana | Lm | Tr | TR | Tr | VVVVVVHVVV |
| [U+30FD](http://www.fileformat.info/info/unicode/char/030FD/index.htm) | ヽ | KATAKANA ITERATION MARK | Katakana | Lm | U | U | U | HHHHHHHVHV |
| [U+30FE](http://www.fileformat.info/info/unicode/char/030FE/index.htm) | ヾ | KATAKANA VOICED ITERATION MARK | Katakana | Lm | U | U | U | HHHHHHHVHV |
| [U+30FF](http://www.fileformat.info/info/unicode/char/030FF/index.htm) | ヿ | KATAKANA DIGRAPH KOTO | Katakana | Lo | U | U | U | HHnnHHnVnV |
| [U+31F0](http://www.fileformat.info/info/unicode/char/031F0/index.htm) | ㇰ | KATAKANA LETTER SMALL KU | Katakana Phonetic Extensions | Lo | Tu | TU | Tu | VVnnVVnVnV |
| [U+31F1](http://www.fileformat.info/info/unicode/char/031F1/index.htm) | ㇱ | KATAKANA LETTER SMALL SI | Katakana Phonetic Extensions | Lo | Tu | TU | Tu | VVnnVVnVnV |
| [U+31F2](http://www.fileformat.info/info/unicode/char/031F2/index.htm) | ㇲ | KATAKANA LETTER SMALL SU | Katakana Phonetic Extensions | Lo | Tu | TU | Tu | VVnnVVnVnV |
| [U+31F3](http://www.fileformat.info/info/unicode/char/031F3/index.htm) | ㇳ | KATAKANA LETTER SMALL TO | Katakana Phonetic Extensions | Lo | Tu | TU | Tu | VVnnVVnVnV |
| [U+31F4](http://www.fileformat.info/info/unicode/char/031F4/index.htm) | ㇴ | KATAKANA LETTER SMALL NU | Katakana Phonetic Extensions | Lo | Tu | TU | Tu | VVnnVVnVnV |
| [U+31F5](http://www.fileformat.info/info/unicode/char/031F5/index.htm) | ㇵ | KATAKANA LETTER SMALL HA | Katakana Phonetic Extensions | Lo | Tu | TU | Tu | VVnnVVnVnV |
| [U+31F6](http://www.fileformat.info/info/unicode/char/031F6/index.htm) | ㇶ | KATAKANA LETTER SMALL HI | Katakana Phonetic Extensions | Lo | Tu | TU | Tu | VVnnVVnVnV |
| [U+31F7](http://www.fileformat.info/info/unicode/char/031F7/index.htm) | ㇷ | KATAKANA LETTER SMALL HU | Katakana Phonetic Extensions | Lo | Tu | TU | Tu | VVnnVVnVnV |
| [U+31F8](http://www.fileformat.info/info/unicode/char/031F8/index.htm) | ㇸ | KATAKANA LETTER SMALL HE | Katakana Phonetic Extensions | Lo | Tu | TU | Tu | VVnnVVnVnV |
| [U+31F9](http://www.fileformat.info/info/unicode/char/031F9/index.htm) | ㇹ | KATAKANA LETTER SMALL HO | Katakana Phonetic Extensions | Lo | Tu | TU | Tu | VVnnVVnVnV |
| [U+31FA](http://www.fileformat.info/info/unicode/char/031FA/index.htm) | ㇺ | KATAKANA LETTER SMALL MU | Katakana Phonetic Extensions | Lo | Tu | TU | Tu | VVnnVVnVnV |
| [U+31FB](http://www.fileformat.info/info/unicode/char/031FB/index.htm) | ㇻ | KATAKANA LETTER SMALL RA | Katakana Phonetic Extensions | Lo | Tu | TU | Tu | VVnnVVnVnV |
| [U+31FC](http://www.fileformat.info/info/unicode/char/031FC/index.htm) | ㇼ | KATAKANA LETTER SMALL RI | Katakana Phonetic Extensions | Lo | Tu | TU | Tu | VVnnVVnVnV |
| [U+31FD](http://www.fileformat.info/info/unicode/char/031FD/index.htm) | ㇽ | KATAKANA LETTER SMALL RU | Katakana Phonetic Extensions | Lo | Tu | TU | Tu | VVnnVVnVnV |
| [U+31FE](http://www.fileformat.info/info/unicode/char/031FE/index.htm) | ㇾ | KATAKANA LETTER SMALL RE | Katakana Phonetic Extensions | Lo | Tu | TU | Tu | VVnnVVnVnV |
| [U+31FF](http://www.fileformat.info/info/unicode/char/031FF/index.htm) | ㇿ | KATAKANA LETTER SMALL RO | Katakana Phonetic Extensions | Lo | Tu | TU | Tu | VVnnVVnVnV |
| [U+3300](http://www.fileformat.info/info/unicode/char/03300/index.htm) | ㌀ | SQUARE APAATO | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+3301](http://www.fileformat.info/info/unicode/char/03301/index.htm) | ㌁ | SQUARE ARUHUA | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+3302](http://www.fileformat.info/info/unicode/char/03302/index.htm) | ㌂ | SQUARE ANPEA | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+3303](http://www.fileformat.info/info/unicode/char/03303/index.htm) | ㌃ | SQUARE AARU | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+3304](http://www.fileformat.info/info/unicode/char/03304/index.htm) | ㌄ | SQUARE ININGU | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+3305](http://www.fileformat.info/info/unicode/char/03305/index.htm) | ㌅ | SQUARE INTI | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+3306](http://www.fileformat.info/info/unicode/char/03306/index.htm) | ㌆ | SQUARE UON | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+3307](http://www.fileformat.info/info/unicode/char/03307/index.htm) | ㌇ | SQUARE ESUKUUDO | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+3308](http://www.fileformat.info/info/unicode/char/03308/index.htm) | ㌈ | SQUARE EEKAA | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+3309](http://www.fileformat.info/info/unicode/char/03309/index.htm) | ㌉ | SQUARE ONSU | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+330A](http://www.fileformat.info/info/unicode/char/0330A/index.htm) | ㌊ | SQUARE OOMU | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+330B](http://www.fileformat.info/info/unicode/char/0330B/index.htm) | ㌋ | SQUARE KAIRI | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+330C](http://www.fileformat.info/info/unicode/char/0330C/index.htm) | ㌌ | SQUARE KARATTO | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+330D](http://www.fileformat.info/info/unicode/char/0330D/index.htm) | ㌍ | SQUARE KARORII | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+330E](http://www.fileformat.info/info/unicode/char/0330E/index.htm) | ㌎ | SQUARE GARON | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+330F](http://www.fileformat.info/info/unicode/char/0330F/index.htm) | ㌏ | SQUARE GANMA | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+3310](http://www.fileformat.info/info/unicode/char/03310/index.htm) | ㌐ | SQUARE GIGA | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+3311](http://www.fileformat.info/info/unicode/char/03311/index.htm) | ㌑ | SQUARE GINII | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+3312](http://www.fileformat.info/info/unicode/char/03312/index.htm) | ㌒ | SQUARE KYURII | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+3313](http://www.fileformat.info/info/unicode/char/03313/index.htm) | ㌓ | SQUARE GIRUDAA | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+3314](http://www.fileformat.info/info/unicode/char/03314/index.htm) | ㌔ | SQUARE KIRO | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+3315](http://www.fileformat.info/info/unicode/char/03315/index.htm) | ㌕ | SQUARE KIROGURAMU | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+3316](http://www.fileformat.info/info/unicode/char/03316/index.htm) | ㌖ | SQUARE KIROMEETORU | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+3317](http://www.fileformat.info/info/unicode/char/03317/index.htm) | ㌗ | SQUARE KIROWATTO | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+3318](http://www.fileformat.info/info/unicode/char/03318/index.htm) | ㌘ | SQUARE GURAMU | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+3319](http://www.fileformat.info/info/unicode/char/03319/index.htm) | ㌙ | SQUARE GURAMUTON | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+331A](http://www.fileformat.info/info/unicode/char/0331A/index.htm) | ㌚ | SQUARE KURUZEIRO | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+331B](http://www.fileformat.info/info/unicode/char/0331B/index.htm) | ㌛ | SQUARE KUROONE | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+331C](http://www.fileformat.info/info/unicode/char/0331C/index.htm) | ㌜ | SQUARE KEESU | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+331D](http://www.fileformat.info/info/unicode/char/0331D/index.htm) | ㌝ | SQUARE KORUNA | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+331E](http://www.fileformat.info/info/unicode/char/0331E/index.htm) | ㌞ | SQUARE KOOPO | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+331F](http://www.fileformat.info/info/unicode/char/0331F/index.htm) | ㌟ | SQUARE SAIKURU | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+3320](http://www.fileformat.info/info/unicode/char/03320/index.htm) | ㌠ | SQUARE SANTIIMU | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+3321](http://www.fileformat.info/info/unicode/char/03321/index.htm) | ㌡ | SQUARE SIRINGU | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+3322](http://www.fileformat.info/info/unicode/char/03322/index.htm) | ㌢ | SQUARE SENTI | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+3323](http://www.fileformat.info/info/unicode/char/03323/index.htm) | ㌣ | SQUARE SENTO | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+3324](http://www.fileformat.info/info/unicode/char/03324/index.htm) | ㌤ | SQUARE DAASU | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+3325](http://www.fileformat.info/info/unicode/char/03325/index.htm) | ㌥ | SQUARE DESI | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+3326](http://www.fileformat.info/info/unicode/char/03326/index.htm) | ㌦ | SQUARE DORU | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+3327](http://www.fileformat.info/info/unicode/char/03327/index.htm) | ㌧ | SQUARE TON | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+3328](http://www.fileformat.info/info/unicode/char/03328/index.htm) | ㌨ | SQUARE NANO | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+3329](http://www.fileformat.info/info/unicode/char/03329/index.htm) | ㌩ | SQUARE NOTTO | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+332A](http://www.fileformat.info/info/unicode/char/0332A/index.htm) | ㌪ | SQUARE HAITU | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+332B](http://www.fileformat.info/info/unicode/char/0332B/index.htm) | ㌫ | SQUARE PAASENTO | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+332C](http://www.fileformat.info/info/unicode/char/0332C/index.htm) | ㌬ | SQUARE PAATU | CJK Compatibility | So | Tu | TU | Tu | VH |
| [U+332D](http://www.fileformat.info/info/unicode/char/0332D/index.htm) | ㌭ | SQUARE BAARERU | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+332E](http://www.fileformat.info/info/unicode/char/0332E/index.htm) | ㌮ | SQUARE PIASUTORU | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+332F](http://www.fileformat.info/info/unicode/char/0332F/index.htm) | ㌯ | SQUARE PIKURU | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+3330](http://www.fileformat.info/info/unicode/char/03330/index.htm) | ㌰ | SQUARE PIKO | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+3331](http://www.fileformat.info/info/unicode/char/03331/index.htm) | ㌱ | SQUARE BIRU | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+3332](http://www.fileformat.info/info/unicode/char/03332/index.htm) | ㌲ | SQUARE HUARADDO | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+3333](http://www.fileformat.info/info/unicode/char/03333/index.htm) | ㌳ | SQUARE HUIITO | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+3334](http://www.fileformat.info/info/unicode/char/03334/index.htm) | ㌴ | SQUARE BUSSYERU | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+3335](http://www.fileformat.info/info/unicode/char/03335/index.htm) | ㌵ | SQUARE HURAN | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+3336](http://www.fileformat.info/info/unicode/char/03336/index.htm) | ㌶ | SQUARE HEKUTAARU | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+3337](http://www.fileformat.info/info/unicode/char/03337/index.htm) | ㌷ | SQUARE PESO | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+3338](http://www.fileformat.info/info/unicode/char/03338/index.htm) | ㌸ | SQUARE PENIHI | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+3339](http://www.fileformat.info/info/unicode/char/03339/index.htm) | ㌹ | SQUARE HERUTU | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+333A](http://www.fileformat.info/info/unicode/char/0333A/index.htm) | ㌺ | SQUARE PENSU | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+333B](http://www.fileformat.info/info/unicode/char/0333B/index.htm) | ㌻ | SQUARE PEEZI | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+333C](http://www.fileformat.info/info/unicode/char/0333C/index.htm) | ㌼ | SQUARE BEETA | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+333D](http://www.fileformat.info/info/unicode/char/0333D/index.htm) | ㌽ | SQUARE POINTO | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+333E](http://www.fileformat.info/info/unicode/char/0333E/index.htm) | ㌾ | SQUARE BORUTO | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+333F](http://www.fileformat.info/info/unicode/char/0333F/index.htm) | ㌿ | SQUARE HON | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+3340](http://www.fileformat.info/info/unicode/char/03340/index.htm) | ㍀ | SQUARE PONDO | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+3341](http://www.fileformat.info/info/unicode/char/03341/index.htm) | ㍁ | SQUARE HOORU | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+3342](http://www.fileformat.info/info/unicode/char/03342/index.htm) | ㍂ | SQUARE HOON | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+3343](http://www.fileformat.info/info/unicode/char/03343/index.htm) | ㍃ | SQUARE MAIKURO | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+3344](http://www.fileformat.info/info/unicode/char/03344/index.htm) | ㍄ | SQUARE MAIRU | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+3345](http://www.fileformat.info/info/unicode/char/03345/index.htm) | ㍅ | SQUARE MAHHA | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+3346](http://www.fileformat.info/info/unicode/char/03346/index.htm) | ㍆ | SQUARE MARUKU | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+3347](http://www.fileformat.info/info/unicode/char/03347/index.htm) | ㍇ | SQUARE MANSYON | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+3348](http://www.fileformat.info/info/unicode/char/03348/index.htm) | ㍈ | SQUARE MIKURON | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+3349](http://www.fileformat.info/info/unicode/char/03349/index.htm) | ㍉ | SQUARE MIRI | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+334A](http://www.fileformat.info/info/unicode/char/0334A/index.htm) | ㍊ | SQUARE MIRIBAARU | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+334B](http://www.fileformat.info/info/unicode/char/0334B/index.htm) | ㍋ | SQUARE MEGA | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+334C](http://www.fileformat.info/info/unicode/char/0334C/index.htm) | ㍌ | SQUARE MEGATON | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+334D](http://www.fileformat.info/info/unicode/char/0334D/index.htm) | ㍍ | SQUARE MEETORU | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+334E](http://www.fileformat.info/info/unicode/char/0334E/index.htm) | ㍎ | SQUARE YAADO | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+334F](http://www.fileformat.info/info/unicode/char/0334F/index.htm) | ㍏ | SQUARE YAARU | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+3350](http://www.fileformat.info/info/unicode/char/03350/index.htm) | ㍐ | SQUARE YUAN | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+3351](http://www.fileformat.info/info/unicode/char/03351/index.htm) | ㍑ | SQUARE RITTORU | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+3352](http://www.fileformat.info/info/unicode/char/03352/index.htm) | ㍒ | SQUARE RIRA | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+3353](http://www.fileformat.info/info/unicode/char/03353/index.htm) | ㍓ | SQUARE RUPII | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+3354](http://www.fileformat.info/info/unicode/char/03354/index.htm) | ㍔ | SQUARE RUUBURU | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+3355](http://www.fileformat.info/info/unicode/char/03355/index.htm) | ㍕ | SQUARE REMU | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+3356](http://www.fileformat.info/info/unicode/char/03356/index.htm) | ㍖ | SQUARE RENTOGEN | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+3357](http://www.fileformat.info/info/unicode/char/03357/index.htm) | ㍗ | SQUARE WATTO | CJK Compatibility | So | Tu | TU | Tu | VVnVVV |
| [U+337B](http://www.fileformat.info/info/unicode/char/0337B/index.htm) | ㍻ | SQUARE ERA NAME HEISEI | CJK Compatibility | So | Tu | TU | Tu | HHnVVV |
| [U+337C](http://www.fileformat.info/info/unicode/char/0337C/index.htm) | ㍼ | SQUARE ERA NAME SYOUWA | CJK Compatibility | So | Tu | TU | Tu | HHnVVV |
| [U+337D](http://www.fileformat.info/info/unicode/char/0337D/index.htm) | ㍽ | SQUARE ERA NAME TAISYOU | CJK Compatibility | So | Tu | TU | Tu | HHnVVV |
| [U+337E](http://www.fileformat.info/info/unicode/char/0337E/index.htm) | ㍾ | SQUARE ERA NAME MEIZI | CJK Compatibility | So | Tu | TU | Tu | HHnVVV |
| [U+337F](http://www.fileformat.info/info/unicode/char/0337F/index.htm) | ㍿ | SQUARE CORPORATION | CJK Compatibility | So | Tu | TU | Tu | HVnVVV |
| [U+FE45](http://www.fileformat.info/info/unicode/char/0FE45/index.htm) | ﹅ | SESAME DOT | CJK Compatibility Forms | Po | U | U | U | VHnHHHnHnH |
| [U+FE46](http://www.fileformat.info/info/unicode/char/0FE46/index.htm) | ﹆ | WHITE SESAME DOT | CJK Compatibility Forms | Po | U | U | U | VHnHHHnHnH |
| [U+FE4F](http://www.fileformat.info/info/unicode/char/0FE4F/index.htm) | ﹏ | WAVY LOW LINE | CJK Compatibility Forms | Pc | R | R | R | nnHnnnVVHH |
| [U+FE50](http://www.fileformat.info/info/unicode/char/0FE50/index.htm) | ﹐ | SMALL COMMA | Small Form Variants | Po | Tu | Tu | Tu | nnHnnnVVHH |
| [U+FE51](http://www.fileformat.info/info/unicode/char/0FE51/index.htm) | ﹑ | SMALL IDEOGRAPHIC COMMA | Small Form Variants | Po | Tu | Tu | Tu | nnHnnnVVHH |
| [U+FE52](http://www.fileformat.info/info/unicode/char/0FE52/index.htm) | ﹒ | SMALL FULL STOP | Small Form Variants | Po | Tu | Tu | Tu | nnHnnnVVHH |
| [U+FE54](http://www.fileformat.info/info/unicode/char/0FE54/index.htm) | ﹔ | SMALL SEMICOLON | Small Form Variants | Po | U | R | Tu | nnHnnnVVHH |
| [U+FE55](http://www.fileformat.info/info/unicode/char/0FE55/index.htm) | ﹕ | SMALL COLON | Small Form Variants | Po | U | R | Tu | nnHnnnVVHH |
| [U+FE56](http://www.fileformat.info/info/unicode/char/0FE56/index.htm) | ﹖ | SMALL QUESTION MARK | Small Form Variants | Po | U | R | U | nnHnnnVVHH |
| [U+FE57](http://www.fileformat.info/info/unicode/char/0FE57/index.htm) | ﹗ | SMALL EXCLAMATION MARK | Small Form Variants | Po | U | R | U | nnHnnnVVHH |
| [U+FE59](http://www.fileformat.info/info/unicode/char/0FE59/index.htm) | ﹙ | SMALL LEFT PARENTHESIS | Small Form Variants | Ps | R | R | R | nnHnnnVVHH |
| [U+FE5A](http://www.fileformat.info/info/unicode/char/0FE5A/index.htm) | ﹚ | SMALL RIGHT PARENTHESIS | Small Form Variants | Pe | R | R | R | nnHnnnVVHH |
| [U+FE5B](http://www.fileformat.info/info/unicode/char/0FE5B/index.htm) | ﹛ | SMALL LEFT CURLY BRACKET | Small Form Variants | Ps | R | R | R | nnHnnnVVHH |
| [U+FE5C](http://www.fileformat.info/info/unicode/char/0FE5C/index.htm) | ﹜ | SMALL RIGHT CURLY BRACKET | Small Form Variants | Pe | R | R | R | nnHnnnVVHH |
| [U+FE5D](http://www.fileformat.info/info/unicode/char/0FE5D/index.htm) | ﹝ | SMALL LEFT TORTOISE SHELL BRACKET | Small Form Variants | Ps | R | R | R | nnHnnnVVHH |
| [U+FE5E](http://www.fileformat.info/info/unicode/char/0FE5E/index.htm) | ﹞ | SMALL RIGHT TORTOISE SHELL BRACKET | Small Form Variants | Pe | R | R | R | nnHnnnVVHH |
| [U+FF01](http://www.fileformat.info/info/unicode/char/0FF01/index.htm) | ！ | FULLWIDTH EXCLAMATION MARK | Halfwidth and Fullwidth Forms | Po | Tu | TU | U | HHVHHHHVVV |
| [U+FF02](http://www.fileformat.info/info/unicode/char/0FF02/index.htm) | ＂ | FULLWIDTH QUOTATION MARK | Halfwidth and Fullwidth Forms | Po | U | U | Tu | HHHHHHVVHH |
| [U+FF07](http://www.fileformat.info/info/unicode/char/0FF07/index.htm) | ＇ | FULLWIDTH APOSTROPHE | Halfwidth and Fullwidth Forms | Po | U | U | Tu | HHHHHHVVHH |
| [U+FF08](http://www.fileformat.info/info/unicode/char/0FF08/index.htm) | （ | FULLWIDTH LEFT PARENTHESIS | Halfwidth and Fullwidth Forms | Ps | Tr | TR | Tr | VVVVVVVVVV |
| [U+FF09](http://www.fileformat.info/info/unicode/char/0FF09/index.htm) | ） | FULLWIDTH RIGHT PARENTHESIS | Halfwidth and Fullwidth Forms | Pe | Tr | TR | Tr | VVVVVVVVVV |
| [U+FF0C](http://www.fileformat.info/info/unicode/char/0FF0C/index.htm) | ， | FULLWIDTH COMMA | Halfwidth and Fullwidth Forms | Po | Tu | TU | Tu | VVVVVVHVVV |
| [U+FF0D](http://www.fileformat.info/info/unicode/char/0FF0D/index.htm) | － | FULLWIDTH HYPHEN-MINUS | Halfwidth and Fullwidth Forms | Pd | R | R | R | HHHHHHHHVV |
| [U+FF0E](http://www.fileformat.info/info/unicode/char/0FF0E/index.htm) | ． | FULLWIDTH FULL STOP | Halfwidth and Fullwidth Forms | Po | Tu | TU | Tu | VVVVVVHVVV |
| [U+FF1A](http://www.fileformat.info/info/unicode/char/0FF1A/index.htm) | ： | FULLWIDTH COLON | Halfwidth and Fullwidth Forms | Po | Tr | TR | Tu | VVVVVVHVVV |
| [U+FF1B](http://www.fileformat.info/info/unicode/char/0FF1B/index.htm) | ； | FULLWIDTH SEMICOLON | Halfwidth and Fullwidth Forms | Po | Tr | TR | Tu | HHVHHHHVVV |
| [U+FF1D](http://www.fileformat.info/info/unicode/char/0FF1D/index.htm) | ＝ | FULLWIDTH EQUALS SIGN | Halfwidth and Fullwidth Forms | Sm | R | R | R | VVVVVVHHVV |
| [U+FF1F](http://www.fileformat.info/info/unicode/char/0FF1F/index.htm) | ？ | FULLWIDTH QUESTION MARK | Halfwidth and Fullwidth Forms | Po | U | U | U | HHVHHHHVVV |
| [U+FF3B](http://www.fileformat.info/info/unicode/char/0FF3B/index.htm) | ［ | FULLWIDTH LEFT SQUARE BRACKET | Halfwidth and Fullwidth Forms | Ps | Tr | TR | Tr | VVVVVVVVVV |
| [U+FF3D](http://www.fileformat.info/info/unicode/char/0FF3D/index.htm) | ］ | FULLWIDTH RIGHT SQUARE BRACKET | Halfwidth and Fullwidth Forms | Pe | Tr | TR | Tr | VVVVVVVVVV |
| [U+FF3F](http://www.fileformat.info/info/unicode/char/0FF3F/index.htm) | ＿ | FULLWIDTH LOW LINE | Halfwidth and Fullwidth Forms | Pc | Tr | TR | R | VVVVVVHHVV |
| [U+FF40](http://www.fileformat.info/info/unicode/char/0FF40/index.htm) | ｀ | FULLWIDTH GRAVE ACCENT | Halfwidth and Fullwidth Forms | Sk | U | U | U | HHHHHHVHHH |
| [U+FF5B](http://www.fileformat.info/info/unicode/char/0FF5B/index.htm) | ｛ | FULLWIDTH LEFT CURLY BRACKET | Halfwidth and Fullwidth Forms | Ps | Tr | TR | Tr | VVVVVVVVVV |
| [U+FF5C](http://www.fileformat.info/info/unicode/char/0FF5C/index.htm) | ｜ | FULLWIDTH VERTICAL LINE | Halfwidth and Fullwidth Forms | Sm | Tr | TR | Tr | VVHVVVHHVH |
| [U+FF5D](http://www.fileformat.info/info/unicode/char/0FF5D/index.htm) | ｝ | FULLWIDTH RIGHT CURLY BRACKET | Halfwidth and Fullwidth Forms | Pe | Tr | TR | Tr | VVVVVVVVVV |
| [U+FF5E](http://www.fileformat.info/info/unicode/char/0FF5E/index.htm) | ～ | FULLWIDTH TILDE | Halfwidth and Fullwidth Forms | Sm | Tr | TR | T | VVVVVVHHVV |
| [U+FF5F](http://www.fileformat.info/info/unicode/char/0FF5F/index.htm) | ｟ | FULLWIDTH LEFT WHITE PARENTHESIS | Halfwidth and Fullwidth Forms | Ps | Tr | TR | Tr | VVnVVVnHnH |
| [U+FF60](http://www.fileformat.info/info/unicode/char/0FF60/index.htm) | ｠ | FULLWIDTH RIGHT WHITE PARENTHESIS | Halfwidth and Fullwidth Forms | Pe | Tr | TR | Tr | VVnVVVnHnH |
| [U+FF64](http://www.fileformat.info/info/unicode/char/0FF64/index.htm) | ､ | HALFWIDTH IDEOGRAPHIC COMMA | Halfwidth and Fullwidth Forms | Po | R | R | R | HHnHHHVVnH |
| [U+FFE3](http://www.fileformat.info/info/unicode/char/0FFE3/index.htm) | ￣ | FULLWIDTH MACRON | Halfwidth and Fullwidth Forms | Sk | Tr | TR | Tr | VVVVVVHHVH |
