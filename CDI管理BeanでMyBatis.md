# 概要
JavaEEのCDIを使い、MyBatisでDBアクセスを行う
1. MyBatisのSQLセッションインスタンスを生成する、Procedureクラスを作成する
1. DAOでSQLセッションをCDIにより注入し、Mapperインターフェースを通してDBアクセスする

##

```java
@Singleton
@Startup
public class SqlSessionProducer {

	@Produces
	public SqlSession openSession() {
	    
	    SqlSessionFactory defaultSqlSessionFactory = null;
	    
	       try (InputStream inpusStream = Resources.getResourceAsStream("mybatis-config.xml")) {

	            SqlSessionFactoryBuilder builder = new SqlSessionFactoryBuilder();
	            defaultSqlSessionFactory = builder.build(inpusStream);  // デフォルトのenvironmentを読み込む

	        } catch (IOException e) {
	            System.out.println(e);

	        }
	    
		return defaultSqlSessionFactory.openSession();
	}

	public void closeSession(@Disposes SqlSession sqlSession) {
		sqlSession.close();
	}

}
```
### 参考
[CDIとMyBATIS3.1を組み合わせる](http://n-agetsuma.hatenablog.com/entry/2013/01/13/151303)

[公式](https://mybatis.org/cdi/getting-started.html)