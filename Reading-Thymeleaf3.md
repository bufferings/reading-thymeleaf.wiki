http://www.thymeleaf.org/apidocs/thymeleaf/3.0.0.BETA03/

# templateresolver

## TemplateResolution.java

ITemplateResolverの実装から返される。

* TemplateModeを持つ
* TemplateResourceを持つ
  * リソースの存在チェック済みかどうかのフラグを持つ
* DecoupledLogicを使うかどうかのフラグがあるけど、DecoupledLogicがまだよく分かってない
* キャッシュエントリーがまだ有効かどうかのフラグを持つ(ICacheEntryValidity)

## ITemplateResolver.java

TemplateResolutionを返す。存在チェックはパフォーマンスに影響がある場合があるので実装の設定による。

TemplateEngineは複数のTemplateResolverを持つ事ができるので、getOrderの順番でチェックしていく。

## AbstractTemplateResolver.java

サラッと読んだだけなんだけども。もしかしたらちゃんと理解した方が良いのかも。

## AbstractConfigurableTemplateResolver.java

サラッと読んだだけなんだけども。もしかしたらちゃんと理解した方が良いのかも。

## Implementations

* DefaultTemplateResolver.java
* ClassLoaderTemplateResolver.java
* FileTemplateResolver.java
* ServletContextTemplateResolver.java
* UrlTemplateResolver.java
* StringTemplateResolver.java

# templateresource

## ITemplateResource.java

リソース自体をあらわすオブジェクトになる。テンプレートリゾルバーで作成されて返される。

実装に関係なく `Reader` が取得できるよ。

リソースオブジェクトが存在してても、実際にそのリソースがあるかどうかは `exists()` でチェックする。でも、それ自体は例えばインターネット上のリソースの場合、通信コストが発生するよ。と。

## Implementations

* ClassLoaderTemplateResource.java
* FileTemplateResource.java
* ServletContextTemplateResource.java
* UrlTemplateResource.java
* StringTemplateResource.java
  * 他のはテンプレート名として処理されるけど、これだけは、渡した文字列がそのままテンプレートになる

# templateMode

HTML, XML, TEXT, JAVASCRIPT, CSS, RAW

# thymeleaf

## TemplateEngine

テンプレート処理のメインクラス。Thymeleafが提供する `ITemplateEngine` の唯一の out-of-the-box 実装。

### Creating an instance of TemplateEngine

コスト高いから1回にしとこ。

### Configuring the TemplateEngine

* Template Resolvers
  * テンプレートの解決用
  * 1個も設定してない場合は、 `StringTemplateResolver` が使用される
* Dialects
  * どう処理するか
  * 指定してなかったら `StandardDialect` が使用される
  * Dialectにはデフォルトprefixがある
  * でもsetとかaddするときにprefixを指定するとdefaultのじゃなくてそっちが使われる
  * 複数のDialectが同じprefixを持つこともできる
* Message Resolvers
  * i18n用
  * 指定してなかったら `StandardMessageResolver` が使用される
* Link Builders
  * URL生成用
  * 指定してなかったら `StandardLinkBuilder` が使用される。それは特定のタイプのURLに対して、Servlet APIを使用する。
* Cache Manager
  * パースされたテンプレートや式をキャッシュする
  * デフォルトで `StandardCacheManager` が使用される
  * `null` をセットするとキャッシュされなくなる

### Template Execution

1. コンテキストを作成する
  * ロケールと変数
  * 標準実装はContext
  * ServletAPIを使ってるなら、IWebContextを使って、セッション、リクエスト、サーブレットコンテキストにアクセスできる
2. テンプレート処理
  * processメソッド
  * Stringを返すやつか、Writerを使うやつに分かれる

### Inside

* 処理時間を出力するためのTimerロガーがある
* decoupledTemplateLogicResolver, engineContextFactoryが気になる気もするけど関係ない気もする
* このクラス自体はテンプレート処理は特に何もしてない。
* TemplateManagerってのがでてきてそれがprocessしてるっぽい
* Dialectにはprefixが重要っぽい

## package private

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