http://www.thymeleaf.org/apidocs/thymeleaf/3.0.0.BETA03/

# templatemode

# templateresolver

# templateresource

# thymeleaf


## TemplateEngine

`ITemplateEngine` の out-of-the-box 実装。

（いまここ）

あれ？Javadocにないクラスがいくつかあるなぁ。あ、package privateなのか。

* ConfigurationPrinterHelper
* DialectSetConfiguration

## ITemplateEngine

テンプレートエンジンの定義。テンプレートを処理するんだね。

* Throttledはリアクティブ用

## IThrottledTemplateProcessor

* バックプレッシャーとかのリアクティブ系で使うみたい。それ系のプロセッサー実装を見たら分かるのかな。今はまだ分かってない。

## DialectConfiguration

`TemplateEngine` で使うためのダイアレクトの設定。 `IDialect` とprefixを持ってる。Dialect自体にもprefixがあるみたいで、それよりこっちのが強いみたい。

## EngineConfiguration

`ITemplateEngine` のデフォルト実装。 `TemplateEngine` のみから使用される。

## IEngineConfiguration

`ITemplateEngine` の設定。

## TemplateSpec

テンプレートエンジンがテンプレートを処理するのに必要な仕様情報。処理するときにデータを保持するためのコンテキストと間違えないようにねって。

* template
  * 必須。通常はテンプレート名。 `StringTemplateResolver` の場合はテンプレート自体の文字列。
* templateMode
  * リゾルバーの設定に関係なく、強制したい場合にだけ設定。 `null` 可。
* templateSelectors
  * マークアップ専用。一部を使いたい時に。 `AttoParser` のセレクターだって。
* templateResolutionAttributes
  * テンプレートリゾルバーに渡される属性
  * テンプレートの一部とみなされるから、このMapの値は `equals` と `hashCode` 実装してないといけない。のでStringのMapが良いよ。

## Thymeleaf

バージョンやビルド番号を取得するためのクラス。

`BUILD_TIMESTAMP` は `yyyy-MM-dd'T'HH:mm:ssZ` っぽい。実際には見てないけど。pomにリソースフィルターが設定してある。