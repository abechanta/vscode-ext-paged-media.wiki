工事中。

- サンプル入力

    <pre>
</pre>

- 出力

    <pre>
</pre>

## markdown-it-anchor

## CSS インライン属性

ブロック要素・インライン要素の後に波括弧を追加すると、インライン指定された CSS 属性として解釈されます。

参考: https://www.npmjs.com/package/markdown-it-attrs

- サンプル入力

    <pre>
    # header {.style-me}
    paragraph {data-toggle=modal}
</pre>

- 出力

    <pre>
    &lt;h1 class="style-me">header&lt;/h1&gt;
    &lt;p data-toggle="modal"&gt;paragraph&lt;/p&gt;
</pre>

- サンプル入力

    <pre>
    paragraph *style me*{.red} more text
</pre>

- 出力

    <pre>
    &lt;p&gt;paragraph &lt;em class="red"&gt;style me&lt;/em&gt; more text&lt;/p&gt;
</pre>

- サンプル入力

    <pre>
    ```python {data=asdf}
    nums = [x for x in range(10)]
    ```
</pre>

- 出力

    <pre>
    &lt;pre&gt;&lt;code data="asdf" class="language-python"&gt;
    nums = [x for x in range(10)]
    &lt;/code&gt;&lt;/pre&gt;
</pre>

- サンプル入力

    <pre>
    Use the css-module green on this paragraph. {..green}
</pre>

- 出力

    <pre>
    &lt;p css-module="green"&gt;Use the css-module green on this paragraph.&lt;/p&gt;
</pre>

## ブロック要素のグループ化（フェンスされたブロック）

１つ以上のブロック要素をコロン３つのフェンスで括ると、グループ化して１つのブロック要素として扱われます。

これだけでは見た目の変化はありませんが、「CSS インライン属性」と併用することができます。

参考: https://www.npmjs.com/package/markdown-it-div

- サンプル入力

    <pre>
    ::: #warning
    *here be dragons*
    :::
</pre>

- 出力

    <pre>
    &lt;div id="warning"&gt;
    &lt;em>here be dragons&lt;/em&gt;
    &lt;/div&gt;
</pre>

## 注釈

ハットに続くユニークな識別子を角括弧で括ると、注釈ブロックが自動生成されます。
注釈への参照には順番に番号が割り振られ、注釈文は注釈ブロックに順番に配置されます。

注釈ブロックは、各ページに配置（脚注）とならず、巻末に配置（後注）となります。

参考: https://www.npmjs.com/package/markdown-it-footnote-conventional

- サンプル入力

    <pre>
    Here is a footnote reference,[^1] and another.[^longnote]

    [^1]: Here is the footnote.

    [^longnote]: Here's one with multiple blocks.

        Subsequent paragraphs are indented to show that they
    belong to the previous footnote.

    This paragraph won’t be part of the note, because it
    isn’t indented.
</pre>

- 出力

    <pre>
    &lt;p&gt;Here is a footnote reference,&lt;sup class="footnote-ref"&gt;&lt;a href="#fn1"
    id="fnref1"&gt;[1]&lt;/a&gt;&lt;/sup&gt; and another.&lt;sup class="footnote-ref"&gt;&lt;a href="#fn2" id="fnref2"&gt;[2]&lt;/a&gt;&lt;/sup>&lt;/p&gt;
    &lt;p&gt;This paragraph won’t be part of the note, because it
    isn’t indented.&lt;/p&gt;
    &lt;div class="footnotes"&gt;
    &lt;hr class="footnotes-sep"&gt;
    &lt;ol class="footnotes-list"&gt;
    &lt;li id="fn1"  class="footnote-item"&gt;&lt;p&gt;Here is the footnote. &lt;a href="#fnref1" class="footnote-backref"&gt;↩&lt;/a&gt;&lt;/p&gt;
    &lt;/li&gt;
    &lt;li id="fn2"  class="footnote-item"&gt;&lt;p&gt;Here’s one with multiple blocks.&lt;/p&gt;
    &lt;p&gt;Subsequent paragraphs are indented to show that they
    belong to the previous footnote. &lt;a href="#fnref2" class="footnote-backref"&gt;↩&lt;/a&gt;&lt;/p&gt;
    &lt;/li&gt;
    &lt;/ol&gt;
    &lt;/div&gt;
</pre>

- サンプル入力

    <pre>
    Here is an inline note.^[Inlines notes are easier to write, since
    you don't have to pick an identifier and move down to type the
    note.]
</pre>

- 出力

    <pre>
    &lt;p&gt;Here is an inline note.&lt;sup class="footnote-ref"&gt;&lt;a href="#fn1" id="fnref1"&gt;[1]&lt;/a&gt;&lt;/sup&gt;&lt;/p&gt;
    &lt;div class="footnotes"&gt;
    &lt;hr class="footnotes-sep"&gt;
    &lt;ol class="footnotes-list"&gt;
    &lt;li id="fn1"  class="footnote-item"&gt;&lt;p&gt;Inlines notes are easier to write, since
    you don’t have to pick an identifier and move down to type the
    note. &lt;a href="#fnref1" class="footnote-backref"&gt;↩&lt;/a&gt;&lt;/p&gt;
    &lt;/li&gt;
    &lt;/ol&gt;
    &lt;/div&gt;
</pre>

## markdown-it-for-inline

## markdown-it-include

## markdown-it-kbd

## markdown-it-multimd-table

## markdown-it-ruby

## markdown-it-toc-done-right
