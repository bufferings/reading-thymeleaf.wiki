http://www.thymeleaf.org/apidocs/thymeleaf/3.0.0.BETA03/

# thymeleaf

## Thymeleaf

バージョンやビルド番号を取得するためのクラス。

```java
    public static final String VERSION;
    public static final String BUILD_TIMESTAMP;

    public static final int VERSION_MAJOR;
    public static final int VERSION_MINOR;
    public static final int VERSION_BUILD;
    public static final String VERSION_TYPE;
```

ビルドタイムスタンプは `yyyy-MM-dd'T'HH:mm:ssZ` っぽい。実際には見てないけど。pomにリソースフィルターが設定してある。

## TemplateSpec

テンプレートエンジンがテンプレートを処理するのに必要な仕様情報。処理するときにデータを保持するためのコンテキストと間違えないようにね。

* template
* templateMode

# templatemode

# templateresolver

# templateresource