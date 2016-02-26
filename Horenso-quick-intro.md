#What is Horenso?

Horenso (ほー連想) is a Japanese and Chinese input system for speakers of Japanese that uses a direct-to-Kanji methodology. To enter some character, the user types a predetermined code which corresponds with it, and that character will appear without a confirmation or candidate-selection process.

What makes Horenso different from other direct-to-Kanji input systems is the codes are both easy to remember and easy to find.

You can see Horenso in action typing [Japanese](https://www.youtube.com/watch?v=HyS-QgPbiEw) and [Chinese](https://www.youtube.com/watch?v=lubfuBun_zE)

##Why should I use Horenso?

* You can improve or maintain your hand-writing and reading ability while using the system
* No need to manage a user dictionary when inputting obscure words and names
* Trivial to set up, even on Linux
* Rather than choose from a list of conversion candidates, all words always have a unique code. 汽車 is always "mg. xnx" and 記者 is always "wgj tnw" and 帰社 is always "cgj qnw" etc, but typing these on a traditional system requires typing "kisha" and then selecting the correct word from a list of candidates, which is never ordered the same as last time.
* No need to scroll through a long list when inputting a single character via on-yomi.
* You only need a single system to input Japanese, non-colloquial and non-standard Japanese, and Chinese. If you want to type Chinese, your fingers don't need to get used to typing pinyin.
* If you type both Chinese and Japanese, the correct variant will be prioritized based on language. For instance, "xqj btl" inputs 身体 in Japanese mode and 身體 in Chinese mode.

##Who can use Horenso

Anyone that knows the on-yomi for the kanji they want to enter and knows vaguely what the character looks like will be able to use Horenso with a little bit of practice.

##How to use Horenso

Copy it to your system:

    git clone https://github.com/google/horenso.git

Run the `hrs` script.

    # If you use a US keyboard layout
    cd horenso && HORENSO_KB_LAYOUT=enu ./hrs
    # If you use a Japanese keyboard layout
    cd horenso && ./hrs

After you start `hrs`, simply start typing using the strategy described [here](https://github.com/google/horenso/wiki/Finding-codes). For instance, to type 日本語, enter the characters `jxj k;d wkr` (no spaces).

When you have already typed the first two characters of a code (e.g. "kd"), the possible characters you can type to finish the code are displayed on a keyboard image at the bottom of the terminal:

![Horenso input screen](https://raw.githubusercontent.com/google/horenso/master/sample.png)

Press Alt+Q to quit.

Once you have confirmed you can enter 日本語 and 楽, see the [finding codes page](https://github.com/google/horenso/wiki/Finding-codes).