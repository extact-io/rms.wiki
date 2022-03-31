> RMSアプリにおけるMicroProfile Configの利用と拡張に対するアーキテクチャ説明

## MicroProfile Configの拡張
より柔軟な設定を可能にするため、以下の2つの機能をMP Configを拡張して用意。
 - 環境変数には頼らずファイルシステム上のファイル（外部設定ファイル）から設定を読み込み上書きできる仕組み
 - 外部設定ファイルで上書きされる項目を管理しやすいようjar内のリソースファイルを複数持てるよう特定リソースパス配下の設定ファイルを自動で読み込む機能

### ファイルシステム上に配置した設定ファイルの読み込み
MP Configの拡張ポイントは大きく2つがある。1つはファイルの読み込み方法を定義する`ConfigSourceProvider`、もう一つは読み込んだ内容をキーと値にパースする`ConfigSource`。今回は指定されたファイルシステム上のパスからMP Configの標準機能でサポートされているpropertiesファイルとHelidon独自拡張のYAMLファイルを読み込む機能のため、`ConfigSource`の実装はそれぞれから提供されるものと使うことにし、`ConfigSourceProvider`のみ拡張を行った。

- ConfigSourceProviderを実装した[ExternalPathConfigProvider](https://github.com/extact-io/rms/blob/main/rms-platform/src/main/java/io/extact/rms/platform/config/ExternalPathConfigProvider.java)クラス
```Java
public class ExternalPathConfigProvider implements ConfigSourceProvider {

    public static final String PATH_PROP_NAME = "ext.config.path";
    public static final String PATH_ENV_NAME = "EXT_CONFIG_PATH";

    @Override
    public Iterable<ConfigSource> getConfigSources(ClassLoader forClassLoader) {
        // get path (priority is system property -> environment variable)
        String path = System.getProperty(PATH_PROP_NAME, null); // (1)
        if (path == null) {
            path = System.getenv(PATH_ENV_NAME);  // (1)
        }
        if (path == null) { // (1)
            return new ArrayList<ConfigSource>(); 
        }
        return List.of(
                    MpConfigFactory.newInstance().createFromExternalPath(path) // (2)
                );
    }
}
```
(1) システムプロパティまたは環境変数で指定されている設定ファイルのパスを取得（システムプロパティの設定を優先）。パスが指定されていない場合は空リストを返却する  
(2) 指定されたパスをもとに`ConfigSource`を生成する

ここで返された`ConfiguSource`はMP Configの標準機能で読み込まれた他のConfigと同様に扱われ優先度設定に基づきマージも行われる

なお、`ConfigSourceProvider`インスタンスは`java.util.ServiceLoader`でロードされるため、利用する側の[`/META-INF/services/org.eclipse.microprofile.config.spi.ConfigSourceProvider`](https://github.com/extact-io/rms/blob/main/rms-server/src/main/resources/META-INF/services/org.eclipse.microprofile.config.spi.ConfigSourceProvider)に実装クラス（例の場合は`io.extact.rms.platform.config.ExternalPathConfigProvider`）を登録する必要がある

:pushpin: POINT  
(2)の`MpConfigFactory`による`ConfigSource`インスタンスの生成はHelidonの機能を使っている。このためHelidon依存部分と非依存部分を物理的に分けるため[helidonパッケージ](https://github.com/extact-io/rms/tree/main/rms-platform/src/main/java/io/extact/rms/platform/config/helidon)を設け`ConfigSourceProvider`の実装クラスから直接依存しないようにしている（あとで`Quarkus`など別の実装を使ったときに影響を局所化する目的も少しだけある）

### 特定のリソースパス配下の設定ファイルの自動読み込み
MP ConfigやHelidonには`/application.yaml`や`/META-INF/micro-profile.properties`のようにパスとファイル名が固定な設定ファイルの読み込み機能しか用意されていない。このため、設定ファイルを用途に応じて分割して複数持ったりすることができない。これに対する策として特定のパス配下のconfigを自動で読み込む機能を用意した  

`ConfigSource`はMP ConfigやHelidonから提供される実装を利用するため、拡張したのは今回も`ConfigSourceProvider`のみとなる

- 特定リソースパス配下の設定ファイルを自動で読み込む[ResourcePathUnderConfigProvider](https://github.com/extact-io/rms/blob/main/rms-platform/src/main/java/io/extact/rms/platform/config/ResourcePathUnderConfigProvider.java)クラス
```Java
public class ResourcePathUnderConfigProvider implements ConfigSourceProvider {

    public static final String CONFIG_RESOURCE_PATH = "mpconfig";
    public static final List<String> SUPPROTED_CONFIG_TYPE = List.of(".properties", "yaml");
    public static final Predicate<Object> SUPPROTED_CONFIG_FILTER = (fileName) -> SUPPROTED_CONFIG_TYPE.stream()
            .anyMatch(type -> fileName.toString().endsWith(type));

    @Override
    public Iterable<ConfigSource> getConfigSources(ClassLoader classLoader) {
        List<URL> configUrls;
        try {
            configUrls = ResourceUtils.findResoucePathUnder(CONFIG_RESOURCE_PATH, SUPPROTED_CONFIG_FILTER, classLoader); // (1)
        } catch (IOException e) {
            throw new IllegalStateException(e);
        }
        return configUrls.stream()
                    .map(url -> MpConfigFactory.newInstance().createFromUrl(url))
                    .collect(Collectors.toList()); // (2)
    }
}
```
(1) 指定された条件に合致するクラスパス上のファイルとjarファイル内のリソースのURLを取得するため、jarファイル内の解析が必要なため解析と検索を行う[ResourceUtils](https://github.com/extact-io/rms/blob/main/rms-platform/src/main/java/io/extact/rms/platform/util/ResourceUtils.java)クラスを別に作成している。`ResourceUtils#findResoucePathUnder()`メソッドは第1引数で指定されたパス配下で第2引数で指定されたfilterの条件に合致するリソースを検索し該当リソースのURLを返却する  
(2) [ExternalPathConfigProvider](#ファイルシステム上に配置した設定ファイルの読み込み)と同様に指定されたパスをもとに`ConfigSource`インスタンスを生成する

利用に当たっては[ExternalPathConfigProvider](#ファイルシステム上に配置した設定ファイルの読み込み)と同様に[`META-INF/services/org.eclipse.microprofile.config.spi.ConfigSourceProvider`](https://github.com/extact-io/rms/blob/main/rms-server/src/main/resources/META-INF/services/org.eclipse.microprofile.config.spi.ConfigSourceProvider)に実装クラスを登録する必要がある

:speech_balloon:ここで挙げたような機能は実はHelidonが独自に持っていたりするが利用するには独自の設定が必要となりHelidonへの強い依存が発生するため敢えて使っていない。

## MicroProfile Configの利用

RMSアプリケーションで利用しているMP Configのファイルと優先度は以下のとおり。

|モジュール|設定ファイル|優先度|内容|
|---------|-----------|-----|----|
|rms-platform| [application.yaml](https://github.com/extact-io/rms/blob/main/rms-platform/src/main/resources/application.yaml) | 100 | 共通モジュールのデフォルト仕様などを定義 | 
|rms-application | [application.yaml](https://github.com/extact-io/rms/blob/main/rms-application/src/main/resources/application.yaml) | 100 | アプリのデフォルト動作を定義 |
|rms-server | [application.yaml](https://github.com/extact-io/rms/blob/main/rms-server/src/main/resources/application.yaml) | 100 | デフォルトの環境設定情報を定義 |
|rms-server | [develop-env-spec.yaml](https://github.com/extact-io/rms/blob/main/rms-server/env/profile/develop/mpconfig/develop-env-spec.yaml) | 200 | 環境固有な設定を上書き定義 |
|rms-server | [product-env-spec.yaml](https://github.com/extact-io/rms/blob/main/rms-server/env/profile/product/mpconfig/product-env-spec.yaml) | 200 | 環境固有な定義を上書き定義 |
|(実行環境) | [start_server.sh](https://github.com/extact-io/rms/blob/main/rms-server/env/deployment/scripts/start_server.sh) | 300 | セキュアな情報を環境変数から設定 |

優先度設定を利用し環境ごとに設定を上書きしている。また、パスフレーズなどの機密情報はターゲット環境のセキュアな領域に配置された定義を読み込むようにしている
