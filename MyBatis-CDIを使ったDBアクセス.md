# ポイント

``` java
@Dependent // ←を入れないと、本クラスがCDIビーンと認識されないので注意
public class SqlSessionFactoryProducer {

    @Produces
    @ApplicationScoped
    @SessionFactoryProvider
    public SqlSessionFactory produceSqlSessionFactory() throws IOException {

        InputStream inputStream = Resources.getResourceAsStream("mybatis/mybatis-config.xml");
        SqlSessionFactoryBuilder builder = new SqlSessionFactoryBuilder();
        SqlSessionFactory sqlSessionFactory = builder.build(inputStream);

        return sqlSessionFactory;
    }

}
```






---
# 参考
[公式サイト](https://mybatis.org/cdi/getting-started.html)