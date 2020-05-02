## 属性
## execute
* 入力値とする画面項目のID

### 特殊な表記
以下表記を使うこともできる
* @this：自分の項目だけ
* @all：すべての項目
* @form：フォーム内の項目だけ
※デフォルトは@this

## event
* 処理を実行する契機となる動作
* Javascriptのイベントを指定する

e.g. click, change, keypress など

## listener
実行するサーバの処理

## render
結果を表示する画面項目ID

## 例
```html
入力値を変えたら、自動で計算される
<h:inputText id="value1" value="#{topBean.value1}">
    <f:ajax execute="value1 value2" event="change"
        listener="#{topBean.sum()}" render="sumedValue" />
</h:inputText>
＋
<h:inputText id="value2" value="#{topBean.value2}">
    <f:ajax execute="value1 value2" event="change"
        listener="#{topBean.sum()}" render="sumedValue" />
</h:inputText>
＝
<h:outputText id="sumedValue" value="#{topBean.sumedValue}" />
```