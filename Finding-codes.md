#How to input Kana
Kana input is basically the same as most Romaji input systems.

    ta -> た
    da -> だ
    du -> づ
    zi -> じ (not ji)
    wa -> わ
    wi -> ゐ
    wo -> を
    vu -> ゔ
    ha -> は
    fu -> ふ (not hu)
    hi -> ひ

Kana input codes that are different from typical Japanese input systems:

    ;a -> あ
    ;i -> い
    ;u -> う
    ;e -> え
    ;o -> お
    t' -> っ　（small つ） (' is : on Japanese keyboard layout)
    n' -> ん （not just n） (' is : on Japanese keyboard layout)
    II -> ヵ　（small カ）
    IE -> ヶ
    ia -> ゃ　（small や）
    iu -> ゅ
    io -> ょ

##Abbreviated kana input codes for common sequences
Use [Shift+] 7, 8, 9 after the consonant for ?ゃ, ?ゅ[う], ?ょ[う]

    k7 -> きゃ
    k8 -> きゅ
    k{shift+8} -> きゅう
    k9 -> きょ
    k{shift+9} -> きょう

Use 1, 2, 3, 4, 5, 6, or 0 (っいあうえおん, respectively) before any kana code to insert an extra character before it

    2e -> いえ
    5ki -> えき
    4t{shift+8} -> うちゅう
    BE1DO -> ベッド
    PA0DA -> パンダ

Use CAPS lock when typing kana codes to enter katakana. For instance, n' is the code for ん, and N' is the code for ン.

##How to input Kanji (漢字)
[README](https://github.com/google/horenso/blob/master/README)に詳しい説明があります。
Kanji codes are 3 keys long. The first key is decided by the radical (部首), and the second key by the on-yomi reading. The third key is more or less random, and you can find the character with the on-screen keyboard.

###The first key (radical key, 部首鍵)
Each of the 30 keys (a-z, semicolon, comma, period, and slash) is assigned one or more radicals. Use this table to find which key belongs to a radical. Sometimes finding the radical requires guess-work, so try each key you think of. For instance, the radical for 全 is actually 人 (b), but some may believe it is 入 (c) or 玉 (o). However, the on-yomi is clearly ゼン (r), so try the prefixes "br", "cr", and "or", until you find the character on the on-screen keyboard. (The code for 全 is actually brj)

Note that the character variants (異体字 and 旧字体) are assigned the radical key based on the radical of the form commonly used in Japan. A list of character variants that are still being adjusted are in this doc.

###The second key (reading key, 読み鍵)
The second key is based on the reading (in particular, the Chinese-based reading, or on-yomi). Each non-vowel key in this table is assigned a range of readings (note: ranges use the go-juon (五十音) order). For instance, C corresponds to [カ, カイ) and D corresponds to [カイ, カン). Here are some example readings that correspond to each key:

    Key Range        e.g. readings and Kanji
    ------------------------------------------
    b   ア～          イン　エイ     因　衛
    c   エキ～        エキ　エツ     液　越
    d   カイ～        ガク          学
    f   カン～        カン          観
    g   キ～          キュウ        吸
    h   キヨ～        ギョウ        業
    j   ケ～          ゲン          原
    k   コ～                       呼
    l   コク～        コク　コン     国　今
    m   シ～                       治
    n   シヤ～        シュウ        周
    p   シヨ～                     処
    q   シン～                     新
    r   セキ～                     戚
    s   ソウ～                     藻
    t   タイ～                     体
    v   チヨ～        テイ　ツイ     定　追
    w   テン～        デン　ド       電　度　峠
    x   トク～        ドク          読　独
    y   ハン～        バン　ヒョウ   盤　表
    z   フ～          ベイ         米
    ;   ホ～          ホン　ボク    本　僕
    ,   マ～          ミ　ヤ        味　夜
    .   ラ～          ラン　リョウ   乱　量
    /   ル～          ロウ　ワ      楼　和

###When you have trouble finding the code
If you are "guessing," consider pressing Alt-H after typing the first two letters. Characters that are easily confused with the first two letters you typed, and their corresponding actual codes, will be shown below the input line. "easily confused" codes are generated using hy (other reading) and hb (other radical) notes in the code files.