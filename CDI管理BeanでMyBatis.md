# 概要
JavaEEのCDIを使い、MyBatisでDBアクセスを行う

# 実装方法
1. MyBatisのSQLセッションインスタンスを生成する、Procedureクラスを作成する
1. DAOでSQLセッションをCDIにより注入し、Mapperインターフェースを通してDBアクセスする

##

```java
@ApplicationScoped
@Slf4j
public class SqlSessionProducer {

    private static String MYBATIS_CONFIG_PATH = "mybatis/mybatis-config.xml";

    private final Map<String, SqlSessionFactory> sqlSessionFactoryCash = new HashMap<>();

    private enum Environment {
        postgres, sqlite,
    }

    @PostConstruct
    public void init() {
        Arrays.asList(Environment.values())
                .forEach(environment -> loadSessionSqlFactory(environment.name()));
    }

    @Produces
    @RequestScoped // 接続プールが満杯になるのを防止するため、リクエストごとにオープン・クローズする
    public SqlSession openSession() {
        return sqlSessionFactoryCash.get(Environment.postgres.name()).openSession();
    }

    @Produces
    @RequestScoped
    @SqliteQualifier
    public SqlSession openSqliteSession() {
        return sqlSessionFactoryCash.get(Environment.sqlite.name()).openSession();
    }

    public void closeSession(@Disposes final SqlSession sqlSession) {
        sqlSession.close();
    }

    public void closeSqliteSession(@Disposes @SqliteQualifier final SqlSession sqlSession) {
        sqlSession.close();
    }

    private void loadSessionSqlFactory(final String environment) {

        SqlSessionFactory sqlSessionFactory = null;

        try (InputStream inputStream = Resources.getResourceAsStream(MYBATIS_CONFIG_PATH)) {

            SqlSessionFactoryBuilder builder = new SqlSessionFactoryBuilder();
            sqlSessionFactory = builder.build(inputStream, environment);
            sqlSessionFactoryCash.put(environment, sqlSessionFactory);

        } catch (IOException e) {
            log.error(e.getMessage(), e);
        }
    }

}
```
```java
public class UserService {

    @Inject
    private SqlSession sqlSession;

    public User find(final String emailAddress, final String password) {

        UserExample example = new UserExample();
        example.createCriteria().andEmailaddressEqualTo(emailAddress);
        example.createCriteria().andPasswordEqualTo(password);

        UserMapper userMapper = sqlSession.getMapper(UserMapper.class);
        List<User> users = userMapper.selectByExample(example);

        return users.size() == 1 ? users.get(0) : null;
    }

}
```
### 参考
[CDIとMyBATIS3.1を組み合わせる](http://n-agetsuma.hatenablog.com/entry/2013/01/13/151303)

[公式](https://mybatis.org/cdi/getting-started.html)