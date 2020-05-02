# 概要
* JSF用のBootstrap


# 手順
1. BootsFacesの依存関係を追加
```gradle
compile group: 'net.bootsfaces', name: 'bootsfaces', version: '1.4.2'
```
2. XHTMLの名前空間にBootsFacesを追加
```html
xmlns:b="http://bootsfaces.net/ui"
```
## 補足
### テーマの入れ替え
**web.xml**
```xml
<context-param>
    <param-name>BootsFaces_THEME</param-name>
    <param-value>cyborg</param-value>
</context-param>
```

[BootsFacesの導入方法](https://qiita.com/sugarless_morris/items/8608d56840eaff312453)

[公式](https://showcase.bootsfaces.net/layout/themes.jsf)