工事中。

- サンプル入力

    <pre>
    </pre>

- 出力

    <pre>
    </pre>

## markdown-it-anchor

## CSS インライン属性

ブロック要素・インライン要素の後に CSS 属性をインライン指定できます。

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

## markdown-it-div

## markdown-it-footnote-conventional

## markdown-it-for-inline

## markdown-it-include

## markdown-it-kbd

## markdown-it-multimd-table

## markdown-it-ruby

## markdown-it-toc-done-right
