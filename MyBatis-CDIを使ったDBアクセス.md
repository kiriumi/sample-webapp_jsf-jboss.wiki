# ポイント

## SQLセッションファクトリー生成クラス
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
## Mapperクラス
``` java
@Mapper // ←Mapperアノテーションを付ける
public interface UserMapper {

}
```
## Repositoryクラス
``` java
@RequestScoped
public class UserService {

    @Inject // CDIでマッパーを注入できるようになる
    UserMapper userMapper;

    public User find(final String emailAddress, final String password) {

        UserExample example = new UserExample();
        example.createCriteria().andEmailaddressEqualTo(emailAddress).andPasswordEqualTo(password);

        List<User> users = userMapper.selectByExample(example);

        return users.size() == 1 ? users.get(0) : null;
    }

}
```






---
# 参考
[公式サイト](https://mybatis.org/cdi/getting-started.html)