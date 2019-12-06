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

## ブロック要素のグループ化（フェンストブロック）

１つ以上のブロック要素をコロン３つのフェンスで括ると、グループ化して１つのブロック要素として扱われます。

※ これだけでは見た目の変化はありませんが、「CSS インライン属性」と併用することができます。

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

## markdown-it-footnote-conventional

## markdown-it-for-inline

## markdown-it-include

## markdown-it-kbd

## markdown-it-multimd-table

## markdown-it-ruby

## markdown-it-toc-done-right
