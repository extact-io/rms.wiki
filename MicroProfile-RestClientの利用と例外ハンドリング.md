### MicroProfile Rest Clientの利用
[Remote接続時](https://github.com/extact-io/rms#remote%E6%8E%A5%E7%B6%9A%E6%99%82%E3%81%AE%E7%89%A9%E7%90%86%E9%85%8D%E7%BD%AE)におけるクライアントからのREST APIの呼び出しには以下の理由からJAX-RSのClinet APIではなくMicroProfile RestClientを利用する

- コード量の削減
  - REST API呼び出しに必要な実装はRestClientインタフェースのみとなるため、これによりコード量の削減を期待する
- REST API呼び出しで必要となる処理の共通化,局所化
  - REST API呼び出しで横断的に必要となる処理はJAX-RSのProvider形式で実装し、それをRestClientインタフェースと組み合わせることで共通化と局所化が促進されることを期待する

### RestClientインタフェースに登録するProvider実装
rmsアプリケーションに対するREST API呼び出しで横断的に必要となる以下の要素をJAX-RSのProvivder形式で実装しRestClientインタフェースにProvider登録する

|Providerクラス|内容|
|-------------|----|
|[JsonbRmsConfig](https://github.com/extact-io/rms/blob/main/rms-platform/src/main/java/io/extact/rms/platform/jaxrs/converter/JsonbRmsConfig.java)|LocalDateTimeに対するJSONBのカスタムSerializers/Deserializers|
|[ParamRmsConverterProvider](https://github.com/extact-io/rms/blob/main/rms-platform/src/main/java/io/extact/rms/platform/jaxrs/converter/ParamRmsConverterProvider.java)|LocalDateとLocalDateTimeに対するJAX-RSのカスタムConverter|
|[RmsTypeParameterFeature](https://github.com/extact-io/rms/blob/main/rms-platform/src/main/java/io/extact/rms/platform/jaxrs/converter/RmsTypeParameterFeature.java)|上記JsonbRmsConfigとParamRmsConverterProviderをまとめて登録するJAX-RSのFeature実装|

JavaでREST APIを呼び出すにはJAX-RSの`Client`を使い呼び出し処理をゴリゴリ実装をする必要があるが、MicroProfile `Rest Client`を使えば、他のOSSでもよくあるように呼び出しインタフェースを用意するだけで、あとはランタイム側がインタフェースに対する実装クラスを動的に生成してくれるので、利用者側は単純で冗長な呼び出しコードを実装することなくREST API呼び出しを行うことができる。特にRESTクライアントで必要となるインタフェースは呼び出す先のREST API(Resourceクラス)と基本的には同じになため、かなり楽ちんポンとなる

[インタフェースのコード](/services/ers-console-ui/src/main/java/com/mamezou/ers/adaptor/remote/RemoteApiService.java)
```Java
@RegisterRestClient(configKey = "web-api") //(1)
@RegisterProvider(RemoteApiService.LocalDateConverterProvider.class) // (2)
@RegisterProvider(ClientErrorResponseExceptionMapper.class)  // (2)
@Path("/ers") // (3)
public interface RemoteApiService {
    @GET // (4)
    @Path("/users") // (4)
    UserAccountDto findUserAccount(@QueryParam("loginName") String loginName, @QueryParam("password") String password); // (5)
・・・
```

(1)	呼び出し先の接続先情報が定義されている設定キーを指定。これでURLなどの接続先情報の扱いを考えずによくなる  
(2)	`RestClient`のインタフェース呼び出しで適用したいJAX-RSのプロバイダを指定。例では独自のLocalDateの型変換と例外ハンドラーを指定している  
(3)	このインタフェースが対象とするパス  
(4)	リクエスト方法を指定。例は「(1)で指定されている接続先＋(3)のパス＋(4)のパス」に(5)のクエリストリングを付加したものをGETで送信するとなる  
(5)	パラメータ引数の指定で解釈はRESTリソース側と同じ。例は「loginName=loginName引数の値&password=password引数の値」のクエリストリングとなる

[利用者側のコード](/services/ers-console-ui/src/main/java/com/mamezou/ers/adaptor/remote/RemoteApiServiceAdapter.java)）
```Java
@Inject
@RestClient // (1)
private RemoteApiService remoteService; // (1)

@Override
public UserAccountDto authenticate(String loginName, String password) {
    return remoteService.findUserAccount(loginName, password);
}
・・・
```
`RestClient`インタフェースを利用する場合は(1)のMicroProfileで定義されているアノテーションを付けてインジェクションを行う。`@RestClient`アノテーションを付けるとRestClient実装が動的に生成されインジェクションがされる

[→Back to top](#table-of-contents)

### REST APIの例外ハンドリングを透過的に行う
サーバ側（RESTリソース）で例外が発生した場合、RESTクライアントは別プロセスのため例外オブジェクトをそのまま伝播させることはできない。このためHTTPプロトコル上で例外オブジェクトのHTTPレスポンスへのパース／復元を行う必要があるがこれは面倒な作業となる。JAX-RSにはサーバ側の例外ハンドラの仕組みは用意されていたがクライアント側にはなかった。MicroProfileではクライアント側の例外ハンドラ(`ResponseExceptionMapper`)が用意された。これによりクライアントとサーバで対称性がある独自の例外ハンドリングをそれぞれに用意しアプリからは例外発生時のHTTPプロトコルを意識せず例外を透過的に扱えるようにすることが比較的簡易にできるようになった

サーバ側のJAX-RSの[例外ハンドラコード](/services/ers-service/src/main/java/com/mamezou/ers/webapi/ServerExceptionMappers.java)）
```Java
public class ServerExceptionMappers {
    ・・・
    @Provider
    @Produces(MediaType.APPLICATION_JSON)
    public static class EquipmentReservationServiceExceptionMapper implements ExceptionMapper<EquipmentReservationServiceException> { // (1)
        @Override
        public Response toResponse(EquipmentReservationServiceException exception) { // (2)
            LOG.warn("exception occured. message={}", exception.getMessage());
            Map<String, String> message = new LinkedHashMap<>();
            message.put("errorReason", exception.getClass().getSimpleName());
            message.put("errorMessage", exception.getMessage());
            return Response
                        .status(Status.BAD_REQUEST)
                        .header(ERS_EXCEPTION_HEAD, exception.getClass().getSimpleName())
                        .entity(message)
                        .build();
        }
    }
・・・
```
(1) ハンドルする例外の型ごとに`ExceptionMapper`インタフェースの実装クラスを作成する  
(2) `ExceptionMapper`インタフェースの型パラメータで指定した例外が発生した場合、toResponseメソッドが呼び出されるため、このメソッドの中で発生した例外に対するHTTPレスポンスを作成する。例はHTTPヘッダには例外クラス(FQCN)がレスポンスボディには例外クラスと例外メッセージがJSONで設定されたレスポンスが生成される

クライアント側のMicroPfofileの[例外ハンドラコード](/services/ers-console-ui/src/main/java/com/mamezou/ers/adaptor/remote/ErsExceptionHeaderResponseMapper.java)）
```Java
@Provider
@Priority(Priorities.USER)
public class ErsExceptionHeaderResponseMapper implements ResponseExceptionMapper<RuntimeException> {

    private static final Range<Integer> CLIENT_ERROR_STATUS = Range.between(400, 499);
    private static final String ERS_EXCEPTION_HEADER = "Ers-Exception";

    private static final Map<String, Function<String, RuntimeException>> DEFAULT_EXCEPTION_MAPPING =
            Map.of(
                "DataFormatException", DataFormatUIException::new,
                "DataIOException", DataIOUIException::new,
                "DataValueException", DataValueUIException::new
            );
    private static final Function<String, RuntimeException> UNKNOWN_ERROR_HANDLER = UnknownUIException::new;

    @Override
    public boolean handles(int status, MultivaluedMap<String, Object> headers) {
        return CLIENT_ERROR_STATUS.contains(status)
                    && headers.containsKey(ERS_EXCEPTION_HEADER);
    }

    @Override
    public RuntimeException toThrowable(Response response) {
        String causeClassName = response.getHeaderString(ERS_EXCEPTION_HEADER);
        if (ConstraintViolationException.class.getSimpleName().equals(causeClassName)) {
            return toValidationException(response);
        }
        return toDefualtMappingException(response);
    }
・・・
```

MicroProfileでクライアント側での例外ハンドラの仕組みが追加されたことでサーバ、クライアントともに例外ハンドラの実装が行え、かつ使うことができる
