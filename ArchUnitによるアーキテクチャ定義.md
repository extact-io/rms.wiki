> RMSアプリケーションのレイヤーやパッケージ構成などはArchUnitのルールとして実装している

## ArchUnitのテストクラス
||クラス|実装内容|
|---|---|---|
|全体|[LayerDependencyArchUnitTest](https://github.com/extact-io/rms/blob/main/rms-client-ui-console/src/test/java/io/extact/rms/client/console/LayerDependencyArchUnitTest.java) | レイヤー間の依存関係の定義<br>物理モジュール間の依存関係の定義<br>アプリが依存してOKなライブラリの定義|
|レイヤ別|[PlatformDependencyArchUnitTest](https://github.com/extact-io/rms/blob/main/rms-platform/src/test/java/io/extact/rms/platform/PlatformDependencyArchUnitTest.java) | platform.jarで依存してOKなライブラリの定義<br>jose4jへの依存はimpl.jose4jパッケージのみの定義<br>jwtパッケージの依存関係の定義|
||[ApiDependencyArchUnitTest](https://github.com/extact-io/rms/blob/main/rms-client-api/src/test/java/io/extact/rms/client/api/ApiDependencyArchUnitTest.java) | api.jarで依存してOKなライブラリの定義<br>実装パッケージへの依存がないことの定義 |
||[LocalApiDependencyArchUnitTest{](https://github.com/extact-io/rms/blob/main/rms-client-api-local/src/test/java/io/extact/rms/client/api/local/LocalApiDependencyArchUnitTest.java) | api-local.jarで依存してOKなライブラリの定義 |
||[RemoteApiDependencyArchUnitTest](https://github.com/extact-io/rms/blob/main/rms-client-api-remote/src/test/java/io/extact/rms/client/api/remote/RemoteApiDependencyArchUnitTest.java) | api-remote.jarで依存してOKなライブラリの定義 |
||[ApplicationDependencyArchUnitTest](https://github.com/extact-io/rms/blob/main/rms-application/src/test/java/io/extact/rms/application/ApplicationDependencyArchUnitTest.java) | application.jarで依存してOKなライブラリの定義<br>persistenceの実装パッケージへの依存がないことの定義<br>java.io.*とjava.nio.*への依存はfileパッケージのみの定義<br>commons-csvへの依存はfile.ioパッケージのみの定義 <br>javax.persistence.*への依存はjpaパッケージのみの定義<br>domainパッケージ内部の依存関係の定義|
||[WebApiDependencyArchUnitTest](https://github.com/extact-io/rms/blob/main/rms-server/src/test/java/io/extact/rms/external/webapi/WebApiDependencyArchUnitTest.java) | server.jarで依存してOKなライブラリの定義 |
||[ConsoleDependencyArchUnitTest](https://github.com/extact-io/rms/blob/main/rms-client-ui-console/src/test/java/io/extact/rms/client/console/ConsoleDependencyArchUnitTest.java) | console.jarで依存してOKなライブラリの定義<br>consoleパッケージのapiパッケージの利用法の定義 |
