```java
public class Test {
    public static void main(String[] args) {
        Integer f1 = 100, f2 = 100, f3 = 150, f4 = 150;
        System.out.println(f1 == f2);
        System.out.println(f3 == f4);
    }
}
```
上面代码输出结果为： \
`true` \
`false`

### 解释：
如果整型字面量的值在-128 到 127 之间，那么不会 new 新的 Integer对象，而是直接引用常量池中的 Integer 对象，因此上面代码中定义的f1和f2属于同一个Integer对象，故而f1 == f2为true，相反，f3与f4属于不同的Integer对象，故f3 == f4为false。