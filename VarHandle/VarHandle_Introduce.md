# varHandle introduce

## simple use

编写简单的java使用例子

```java
public class Test {
    public static void main(String[] args) {
        AtomicReference<Integer> value = new AtomicReference<>();
        value.set(1);
    }
}
```

> AtomicReference.java 中进行初始化

```java
public class AtomicReference<V> implements java.io.Serializable {
    private static final VarHandle VALUE;
    static {
        MethodHandles.Lookup l = MethodHandles.lookup();
        VALUE = l.findVarHandle(AtomicReference.class, "value", Object.class);
    }
}
```

通过 findVarHandle 方法的调用，返回的 VALUE 对象的类型如下：

> VarHandleObjects.java

```java
final class VarHandleObjects {
    static class FieldInstanceReadOnly extends VarHandle {
        final long fieldOffset;
        final Class<?> receiverType;
        final Class<?> fieldType;
    }
    static final class FieldInstanceReadWrite extends FieldInstanceReadOnly {
        
    }
}
```

## 四种模型

### get/set Plain

```java
public class Test {
    public static void main(String[] args) {
        AtomicReference<Integer> value = new AtomicReference<>();
        value.setPlain(1);
        int v = value.getPlain();
    }
}
```

> AtomicReference.java

```java
public class AtomicReference<V> implements java.io.Serializable {
    public final void setPlain(V newValue) {
        VALUE.set(this, newValue);
    }
    public final V getPlain() {
        return (V)VALUE.get(this);
    }
}
```

最终调用的是 VarHandle 中的 set 和 get 方法

> VarHandle.java

```java
public abstract class VarHandle {
    public final native
    @MethodHandle.PolymorphicSignature
    @HotSpotIntrinsicCandidate
    Object get(Object... args);
    
    public final native
    @MethodHandle.PolymorphicSignature
    @HotSpotIntrinsicCandidate
    void set(Object... args);
}
```

### get/set Opaque

```java
public class Test {
    public static void main(String[] args) {
        AtomicReference<Integer> value = new AtomicReference<>();
        value.setOpaque(1);
        int v = value.getOpaque();
    }
}
```

> AtomicReference.java

```java
public class AtomicReference<V> implements java.io.Serializable {
    public final void setOpaque(V newValue) {
        VALUE.setOpaque(this, newValue);
    }
    public final V getOpaque() {
        return (V)VALUE.getOpaque(this);
    }
}
```

最终调用的是 VarHandle 中的 setOpaque 和 getOpaque 方法

> VarHandle.java

```java
public abstract class VarHandle {
    public final native
    @MethodHandle.PolymorphicSignature
    @HotSpotIntrinsicCandidate
    Object getOpaque(Object... args);
    
    public final native
    @MethodHandle.PolymorphicSignature
    @HotSpotIntrinsicCandidate
    void setOpaque(Object... args);
}
```

### setRelease/getAcquire

```java
public class Test {
    public static void main(String[] args) {
        AtomicReference<Integer> value = new AtomicReference<>();
        value.setRelease(1);
        int v = value.getAcquire();
    }
}
```

> AtomicReference.java

```java
public class AtomicReference<V> implements java.io.Serializable {
    public final void setRelease(V newValue) {
        VALUE.setRelease(this, newValue);
    }
    public final V getAcquire() {
        return (V)VALUE.getAcquire(this);
    }
}
```

最终调用的是 VarHandle 中的 set 和 get 方法

> VarHandle.java

```java
public abstract class VarHandle {
    public final native
    @MethodHandle.PolymorphicSignature
    @HotSpotIntrinsicCandidate
    Object getAcquire(Object... args);
    
    public final native
    @MethodHandle.PolymorphicSignature
    @HotSpotIntrinsicCandidate
    void setRelease(Object... args);
}
```

### get/set volatile

```java
public class Test {
    public static void main(String[] args) {
        AtomicReference<Integer> value = new AtomicReference<>();
        // volatile 的 set
        value.set(1);
        // volatile 的 get
        int v = value.get();
    }
}
```

> AtomicReference.java

```java
public class AtomicReference<V> implements java.io.Serializable {
    public final V get() {
        return value;
    }
    public final void set(V newValue) {
        value = newValue;
    }
}
```


