# アノテーションの統合
@Stereotypeを使ったアノテーションを作ることで、CDI管理Beanのアノテーションを統合できる

### 例
```java
@Entity
@Table(schema = "public") // Postgresの場合、スキーマ名が必要
@Dependent
@Stereotype
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
public @interface Dto {
}
```