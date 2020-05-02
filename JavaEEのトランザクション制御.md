# 概要
JTAを利用することで、複数リソース間のトランザクション（分散トランザクション）を管理・調整できる

# メリット
DB接続情報をAPサーバに登録することで、アプリケーションから除去できる
※キーに紐づくデータソースを、APサーバのコンテナごとに揃えれば良い

# 実装方法
1. JDBCをAPサーバに登録する
1. APサーバにJNDI名とDB接続情報（データソース）を登録する
1. アプリケーションとJNDIを紐づける

## 例：JBoss×(MyBatis or JPA)
### standalone.xml
```xml
<datasource jndi-name="java:/PostgresDS" pool-name="PostgresDS">
    <connection-url>jdbc:postgresql://localhost:5432/postgres</connection-url>
    <driver-class>org.postgresql.Driver</driver-class>
    <driver>postgresql-42.2.12.jar</driver>
    <security>
        <user-name>postgres</user-name>
        <password>postgres</password>
    </security>
    <validation>
        <valid-connection-checker class-name="org.jboss.jca.adapters.jdbc.extensions.postgres.PostgreSQLValidConnectionChecker"/>
        <background-validation>true</background-validation>
        <exception-sorter class-name="org.jboss.jca.adapters.jdbc.extensions.postgres.PostgreSQLExceptionSorter"/>
    </validation>
</datasource>
```

### mybatis-config.xml
```xml
<environment id="postgres">
    <transactionManager type="MANAGED" />
    <dataSource type="JNDI">
        <property name="data_source" value="java:/PostgresDS" />
    </dataSource>
</environment>
```
### percistence.xml
```xml
<jta-data-source>java:/PostgresDS</jta-data-source>
```

# 用語
## JTA
* JavaEEが分散トランザクションを行えるようにするためのAPI
* Java Transaction APIの略

### Transaction Manager
* APサーバがトランザクション制御するためのAPI

### UserTransaction
* アプリケーション（ServletやEJB）がトランザクション管理するためのAIP

## データソース
* APサーバに登録したDB接続情報
* WebアプリケーションからJNDIを用いてDB接続情報を取得し、DBアクセスする

## JNDI
* APサーバに登録したマップ（キー：値）
* 値にデータソースを登録することができる
* Java Naming & Directory Interfaceの略

## X/Opaen XA
* 複数リソース間のトランザクションを管理するためのアーキテクチャ
* JavaEEはこれを採用している
