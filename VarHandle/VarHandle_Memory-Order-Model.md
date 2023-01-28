# 内存排序模型

## java 测试代码

```java
public class Test {
    private static volatile int count = 0;
    private final static VarHandle COUNT;
    static {
        try {
            COUNT = MethodHandles.privateLookupIn(Test.class, MethodHandles.lookup())
                    .findStaticVarHandle(Test.class, "count", int.class);
        } catch (NoSuchFieldException | IllegalAccessException e) {
            throw new RuntimeException(e);
        }
    }
    
    public static void main(String[] args) throws InterruptedException {
        System.out.println("start");
        TimeUnit.SECONDS.sleep(5L);

        int value;
        // 普通模式
        COUNT.set(11);
        value = (int) COUNT.get();
        System.out.println("value: " + value);
        TimeUnit.SECONDS.sleep(5L);

        // 不透明模式
        COUNT.setOpaque(22);
        value = (int) COUNT.getOpaque();
        System.out.println("value: " + value);
        TimeUnit.SECONDS.sleep(5L);

        // R/A 模式
        COUNT.setRelease(33);
        value = (int) COUNT.getAcquire();
        System.out.println("value: " + value);
        TimeUnit.SECONDS.sleep(5L);

        // volatile 模式
        COUNT.setVolatile(44);
        value = (int) COUNT.getVolatile();
        System.out.println("value: " + value);

    }
}
```

## 普通模式

set

![img.png](mom/img.png)

get

![img.png](mom/img11.png)

## 不透明模式

### set

set-prefix

![img.png](mom/img21.png)

set

![img.png](mom/img22.png)

set-postfix

![img.png](mom/img23.png)

### get

get 没有 prefix

get

![img.png](mom/img25.png)

get-postfix

![img_4.png](mom/img26.png)