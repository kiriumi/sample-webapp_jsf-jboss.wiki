# 概要
アノテーションを付けたクラス／メソッドが使用された際、メソッドの実行前後に処理を挿入することができる機能

# 実装手順
1. インターセプタと紐づけるアノテーションを作る
1. 上記アノテーションが使われている場合に行う処理を実装する

```java
@InterceptorBinding // インターセプタと紐づける、という印
@Retention(RetentionPolicy.RUNTIME)
@Target({ ElementType.METHOD, ElementType.TYPE })
public @interface Sample {
}
```
```java
@Interceptor // インターセプタであることを示す
@Sample // 紐づけるアノテーションを示す
@Priority(Interceptor.Priority.APPLICATION) // インターセプタを行う優先度（値が小さいほど優先度が高い）
@Slf4j
public class SampleInterceptor {

    @AroundInvoke
    public Object around(final InvocationContext context) throws Exception {

        log.debug("{処理の開始");

        Objec result = context.proceed();

        log.debug("処理の終了");

        return result;
    }
}
```
## 補足：インターセプタの優先度による実行順序
* 同じメソッドに対し複数のインターセプタが処理を行う際に有効
* SampleA:1, SampleB:2 の場合、以下順序で処理が行われる
1. SampleAの前処理
1. SampleBの前処理
1. メソッドの実行
1. SampleBの後処理
1. SampleAの後処理
