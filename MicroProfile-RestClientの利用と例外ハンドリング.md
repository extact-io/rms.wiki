> RMSアプリにおけるMicroProfile RestClientの利用とクライアント／サーバ間における例外ハンドリグに対するアーキテクチャの説明
## MicroProfile Rest Clientの利用
[Remote接続時](https://github.com/extact-io/rms#remote%E6%8E%A5%E7%B6%9A%E6%99%82%E3%81%AE%E7%89%A9%E7%90%86%E9%85%8D%E7%BD%AE)におけるクライアントからのREST API呼び出しは以下の理由からJAX-RSのClinet APIではなくMicroProfile RestClientを利用する

- コード量の削減
  - REST API呼び出しに必要な実装はRestClientインタフェースのみとなる。これによりコード量の削減を期待する
- REST API呼び出しに必要な処理の共通化と局所化
  - REST API呼び出しに横断的に現れる共通処理はJAX-RSのProvider形式で実装し、RestClientインタフェースと組み合わせて利用する。これにより共通化と局所化が促進されることを期待する

## RestClientインタフェースに登録するProvider実装
rmsアプリのREST API呼び出しに横断的に現れる以下の要素をJAX-RSのProvivder形式で実装する

|Providerクラス|内容|
|-------------|----|
|[JsonbRmsConfig](https://github.com/extact-io/rms/blob/main/rms-platform/src/main/java/io/extact/rms/platform/jaxrs/converter/JsonbRmsConfig.java)|JSONBのLocalDateTimeに対するカスタムSerializer/Deserializer|
|[ParamRmsConverterProvider](https://github.com/extact-io/rms/blob/main/rms-platform/src/main/java/io/extact/rms/platform/jaxrs/converter/ParamRmsConverterProvider.java)|JAX-RSのLocalDateとLocalDateTimeに対するカスタムConverter|
|[RmsTypeParameterFeature](https://github.com/extact-io/rms/blob/main/rms-platform/src/main/java/io/extact/rms/platform/jaxrs/converter/RmsTypeParameterFeature.java)|上記JsonbRmsConfigとParamRmsConverterProviderをまとめて登録するJAX-RSのFeature実装|
|[ClientExceptionMapper](https://github.com/extact-io/rms/blob/main/rms-client-api-remote/src/main/java/io/extact/rms/client/api/adaptor/remote/rest/ClientExceptionMapper.java)|クライアント側の例外ハンドラー（詳細は後述）|
|[JwtConsumeResponseFilter](https://github.com/extact-io/rms/blob/main/rms-client-api-remote/src/main/java/io/extact/rms/client/api/adaptor/remote/auth/JwtConsumeResponseFilter.java)|レスポンスヘッダから取得したJWTをCDIのEvent機能で通知を行うレスポンスフィルタ|
|[JwtClientHeadersFactory](https://github.com/extact-io/rms/blob/main/rms-client-api-remote/src/main/java/io/extact/rms/client/api/adaptor/remote/auth/JwtClientHeadersFactory.java)|通知で受け取ったJWTをリクエストヘッダに設定するMicroProfile RestClientのClientHeadersFactory`*1`実装|

*1: MicroProfile RestClientが独自に持つリクエストヘッダの操作を行うための拡張インタフェース。ClientHeadersFactoryインタフェースを実装することでアプリはリクエストヘッダーに対する任意の操作を実装することができる。

## RestClientインタフェースの定義と利用
Proxyインスタンスの元ネタとなるRestClientインタフェースを以下のとおりに定義する。Providerの登録以外は呼び出す先のREST API([Resourceクラス](https://github.com/extact-io/rms/blob/main/rms-server/src/main/java/io/extact/rms/external/webapi/WebApiSpec.java))と基本的には同じになる。また、Providerには上述の実装を登録する

- RestClientインタフェース([RentalReservationRestClient](https://github.com/extact-io/rms/blob/main/rms-client-api-remote/src/main/java/io/extact/rms/client/api/adaptor/remote/rest/RentalReservationRestClient.java))の定義
```Java
@RegisterRestClient(configKey = "web-api") // 1.
@RegisterProvider(RmsTypeParameterFeature.class)  // 2.
@RegisterProvider(ClientExceptionMapper.class)    // 2.
@RegisterProvider(JwtConsumeResponseFilter.class) // 2.
@RegisterClientHeaders(JwtClientHeadersFactory.class) // 2.
@Path("/rms") // 3.
public interface RentalReservationRestClient {
    @POST // 4.
    @Path("/login") // 3.
    @Consumes(MediaType.APPLICATION_JSON)
    @Produces(MediaType.APPLICATION_JSON)
    UserAccountClientDto authenticate(Map<String, String> paramMap);
    ...
}
```
1. 呼び出し先の接続先情報が定義されている設定キーを指定 
2. `RestClient`インタフェースと組み合わせるJAX-RSのプロバイダを指定
3. このインタフェースが対象とするURLパス
4. リクエスト方法を指定。例は「1.で指定されている接続先＋3.のパス(`/rms/login`)」に引数のMapをJSON化したものをBODYにセットしてPOSTで送信するとなる 

- 利用者側のコード([RentalReservationClientRemoteApi](https://github.com/extact-io/rms/blob/main/rms-client-api-remote/src/main/java/io/extact/rms/client/api/adaptor/remote/RentalReservationClientRemoteApi.java))
```Java
public class RentalReservationClientRemoteApi implements RentalReservationClientApi {
    @Inject
    @RestClient // 1.
    private RentalReservationRestClient client;
    @Override
    public UserAccountClientDto authenticate(String loginId, String password) {
        ...
    }
...
```
`RestClient`インタフェースを利用する場合は1.のMicroProfile RestClientのアノテーションを付けてインジェクションを行う。

## REST APIの例外ハンドリングを透過的に行う
サーバ側（RESTリソース）で例外が発生した場合、RESTクライアントは別プロセスのため例外オブジェクトをそのまま伝播させることはできない。このため、例外オブジェクトをHTTPレスポンスへパースまたは復元する必要があるがこれは面倒な作業となる

JAX-RSにはサーバ側の例外ハンドラの仕組みは用意されているがクライアント側にはない。これに対しMicroProfile RestClientではクライアント側の例外ハンドラ(`ResponseExceptionMapper`)の仕組みが用意された。これを利用することで例外発生時にHTTPプロトコルを意識せず例外を透過的に扱うことが容易にできるようなる。

### サーバ側の例外ハンドラ
- サーバ側のJAX-RSの例外ハンドラコード([ServerExceptionMappers](https://github.com/extact-io/rms/blob/main/rms-server/src/main/java/io/extact/rms/external/webapi/mapper/ServerExceptionMappers.java))
```Java
public class ServerExceptionMappers {
    ...
    // Provider Class
    @Produces(MediaType.APPLICATION_JSON)
    public static class BusinessFlowExceptionMapper implements ExceptionMapper<BusinessFlowException> { // 1.
        @Override
        public Response toResponse(BusinessFlowException exception) { // 2.
            log.warn("exception occured. message={}", exception.getMessage());
            var errorInfo = new GenericErrorInfo(exception.getClass().getSimpleName(), exception.getMessage());
            Status status;
            switch (exception.getCauseType()) {
                case NOT_FOUND:
                    status =  Status.NOT_FOUND;
                    break;
                case DUPRICATE:
                case REFERED:
                    status =  Status.CONFLICT;
                    break;
                case FORBIDDEN:
                    status =  Status.FORBIDDEN;
                    break;
                default:
                    throw new IllegalStateException("unknown causeType:" + exception.getCauseType(), exception);
            }
            return Response
                        .status(status)
                        .header(RMS_EXCEPTION_HEAD, BusinessFlowException.class.getSimpleName())
                        .entity(errorInfo)
                        .build();
        }
    }
    ...
}
```
1. ハンドルする例外の型ごとに`ExceptionMapper`インタフェースの実装クラスを作成する
2. `ExceptionMapper`インタフェースの型パラメータで指定した例外が発生した場合、`toResponse`メソッドが呼び出されるため、`toResponse`メソッドで例外に対するHTTPレスポンスを作成する。例はHTTPヘッダには例外クラス名をレスポンスボディには例外クラスと例外メッセージをJSONで設定したレスポンスを生成している

### クライアント側の例外ハンドラ
クライアント側のMicroPfofileの例外ハンドラコード([ClientExceptionMapper](https://github.com/extact-io/rms/blob/main/rms-client-api-remote/src/main/java/io/extact/rms/client/api/adaptor/remote/rest/ClientExceptionMapper.java))
```Java
@Priority(Priorities.USER)
public class ClientExceptionMapper implements ResponseExceptionMapper<RuntimeException> {
    private static final String RMS_EXCEPTION_HEADER = "Rms-Exception";
    private static final String SERVER_VALIDATION_ERROR = "ConstraintViolationException";
    private static final List<Integer> SECURITY_ERROR_STATUS =
            List.of(
                Status.UNAUTHORIZED.getStatusCode(),
                Status.FORBIDDEN.getStatusCode()
            );
    private static final Map<String, Function<String, RuntimeException>> DEFAULT_EXCEPTION_MAPPING =
            Map.of(
                "BusinessFlowException", BusinessFlowClientException::new
            );
    private static final Function<String, RuntimeException> UNKNOWN_ERROR_HANDLER = UnknownClientException::new;

    @Override
    public boolean handles(int status, MultivaluedMap<String, Object> headers) {
        return headers.containsKey(RMS_EXCEPTION_HEADER)
                || SECURITY_ERROR_STATUS.contains(status);
    }

    @Override
    public RuntimeException toThrowable(Response response) {
        // StatusCodeが401か403だったらセキュリティエラー
        if (SECURITY_ERROR_STATUS.contains(response.getStatus())) {
            return toSecurityException(response);
        }
        // 例外クラス名がConstraintViolationExceptionならバリデーションエラー
        var causeClassName = response.getHeaderString(RMS_EXCEPTION_HEADER);
        if (SERVER_VALIDATION_ERROR.equals(causeClassName)) {
            return toValidationException(response);
        }
        // デフォルトマッピングのエラー
        return toDefualtMappingException(response);
    }
    ...
}
```
クライアント側ではMicroProfile RestClientの例外ハンドラの仕組みを使うことで、アプリ側に意識させることなくサーバ側で発生した例外に対する例外を伝播させることができる