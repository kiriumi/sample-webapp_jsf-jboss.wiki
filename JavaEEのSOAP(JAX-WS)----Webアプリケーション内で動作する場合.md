# 概要
Webアプリケーション内で、SOAP通信を受け付け処理を行う

# 必要なモノ
* Endpointインターフェース
* Endpointクラス（上記インターフェースの実装）
* Domainクラス（SOAPで受け渡しするオブジェクト）

※Domainクラスで受け渡ししないのであれば、不要

# 手順
## SOAPサーバ
1. 以下を作る
* Endpointインターフェース
* Endpointクラス
```java
@WebService(targetNamespace = "http://webservice/user") // targetNamespace以外を定義したら、APサーバが起動しなくなる
public interface UserWebService {

    @WebMethod
    @WebResult(name = "greet") // このアノテーションがなくても、正常に動作する
    public String hello(final String name);

    @WebMethod
    @WebResult(name = "user")
    public User getUserByEmailAddress(@WebParam(name = "emailAddress") String emailAddress)
            throws WebServiceException;

    @WebMethod
    //    @Oneway // 戻り値がない場合、このアノテーションを使う（※なくても良い）
    public void addUser(final User user) throws WebServiceException;
}
```
```java
@WebService(targetNamespace = "http://webservice/user", serviceName = "UserWebService", portName = "UserWebPort", endpointInterface = "webservice.user.UserWebService")
public class UserWebServiceImpl implements UserWebService {

    @Inject
    UserService userService;

    @Override
    public String hello(final String name) {
        return "こんちは " + name;
    }

    @Override
    public User getUserByEmailAddress(final String emailAddress) throws WebServiceException {
        return userService.findByEmailAddressWithJpa(emailAddress);
    }

    @Override
    public void addUser(final User user) throws WebServiceException {
        userService.addUser(user);
    }
}
```
2. 以下をSOAPクライアントに提供する
* Endpointインターフェース
* Domainクラス

## SOAPクライアント
1. Endpointインターフェースのプロキシを生成する
2. Domainクラスを引数にして、Endpointインターフェースのプロキシで処理を実行する
```java
public class SoapClient {

    public static void main(final String[] args) throws MalformedURLException {

        UserWebService userWebService = getEndpoint("http://localhost:8080/sample-webapp-jsf/UserWebService?wsdl",
                UserWebService.class);

        System.out.println(userWebService.hello("そーぷ"));

        User user = new User();
        user.setEmailaddress("soap@hoge");
        user.setName("soap");
        user.setPassword("soap");
        user.setCreatedtime(LocalDateTime.now().toString());
        user.setUpdatedtime(LocalDateTime.now().toString());

        userWebService.addUser(user);
    }

    private static <T> T getEndpoint(final String wsdlUrl, final Class<T> endpointInterface)
            throws MalformedURLException {

        WebService webServiceAnnotation = endpointInterface.getAnnotation(WebService.class);

        URL url = new URL(wsdlUrl);
        QName qName = new QName(webServiceAnnotation.targetNamespace(), endpointInterface.getSimpleName());
        Service service = Service.create(url, qName);

        return service.getPort(endpointInterface);
    }
}
```
# 参考
* [Terasolna](https://terasolunaorg.github.io/guideline/5.1.1.RELEASE/ja/ArchitectureInDetail/SOAP.html)
* [Cosminexus（Endpointプロキシの生成）](http://itdoc.hitachi.co.jp/manuals/link/cosmi_v0870/APWK/EU310040.HTM)