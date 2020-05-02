# 概要
複数の画面項目をグループ化して、１つの画面項目として扱える

## 実装方法
複合コンポーネントを作成（labelText.xhtml）
```html
<!-- 複合コンポーネントを使う際の属性を定義 -->
<composite:interface>
    <composite:attribute name="label" shortDescription="ラベル表示名" />
    <composite:attribute name="value" shortDescription="値" />
</composite:interface>

<!-- 複合コンポーネントの構成を定義 -->
<composite:implementation>
    <h:outputLabel value="#{cc.attrs.label}" />
    <h:inputText value="#{cc.attrs.value}" />
</composite:implementation>
```
## 利用方法
* 名前空間を定義
* 複合コンポーネントを使用
```html
<html xmlns:my="http://java.sun.com/jsf/composite/mycomp">

<my:labelText id="emailAddressComposite" lavel="Emailアドレス" value="#{loginBean.emailAddress}"/>
```
## ポイント
### 複合コンポーネントの配置先
* /webapp/resources/

### 複合コンポーネントのラベル名称
* 複合コンポーネントのXHTMLファイル名と同じ

## 注意点
* プレースホルダーなどが使えなくなる
* 独自のタグを作るようになるため、Web検索で出てこず、業務は迷いそう

∴あまり使い道がない