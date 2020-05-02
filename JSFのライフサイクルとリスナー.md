# 概要
* ライフサイクル：リクエスト～レスポンスの間に行われる一連の処理
* リスナー：ライフサイクルの各フェーズの前後に、処理を挿入することができる

# JSFの概要
* コンポーネントベースのフレームワーク
* 表示する画面が決まる → それに紐づくバッキングBeanが決まる

※ アクションベースのフレームワーク
* URLを基にアクションが決まる → そのアクション内で表示する画面が決まる

# 用語
* コンポーネントツリー：画面項目の集まり。親子関係を持つためツリー状になっている
* バッキングBean：画面処理クラス（Managed Beanとも呼ばれる） 

# JSFのライフサイクルにおけるフェーズ
1. RestoreView
1. ApplyRequestValue
1. ProcessValidation
1. UpdateModelValue
1. InvokeApplication
1. RenderResponse

## RestoreView：コンポーネントツリーの復元
FacesContextから、コンポーネントツリーを取り出す

## ApplyRequestValue：入力値をコンポーネントに設定
リクエストから取得した値を、コンポーネントツリーのコンポーネントに設定する

## ProcessValidation：入力値の検証
コンポーネントに設定した入力値を検証する

## UpdateModelValue：バッキングBeanのプロパティにセット
コンポーネントの値を、バッキングBeanのプロパティ（フィールド変数）に設定

## InvokeApplication：アクションの実行
アクションに紐づくバッキングBeanの処理を実行

## RenderResponse：画面の生成
アクション実行後のバッキングBeanのプロパティをコンポーネントに設定し、コンポーネントツリーをFacesContextに保存する

# リスナーの作成
1. PhaseListenerインターフェースを実装する
1. getPhaseIdメソッドの戻り値に、挿入したいフェーズを設定する

### 例：InvokeApplicationフェーズのリスナー
```java
@Slf4j
public class InvokeApplicationLisener implements PhaseListener {

    @Override
    public void beforePhase(final PhaseEvent event) {
        log.debug("アプリケーション実行リスナー：前処理");
    }

    @Override
    public void afterPhase(final PhaseEvent event) {
        log.debug("アプリケーション実行リスナー：後処理");
    }

    @Override
    public PhaseId getPhaseId() {
        // リスナーを実行したいフェーズを返す
        return PhaseId.INVOKE_APPLICATION;
    }
}
```

### 参照
[【JavaEE】今からでも間にあうJSF入門](http://www.dcom-web.co.jp/technology/jsf1/)

[JSF ライフサイクルはソース見るのが手っ取り早い](https://blog1.mammb.com/entry/2017/01/19/205853)