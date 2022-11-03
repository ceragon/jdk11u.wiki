# varhandle 中的 jni 调用

## java 直接使用 varHandle 例子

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
        int value;
        // 普通模式
        COUNT.set(2);
        value = (int) COUNT.get();
        System.out.println("value: " + value);
        // 不透明模式
        COUNT.setOpaque(2);
        value = (int) COUNT.getOpaque();
        System.out.println("value: " + value);
        // R/A 模式
        COUNT.setRelease(1);
        value = (int) COUNT.getAcquire();
        System.out.println("value: " + value);
        // volatile 模式
        COUNT.setVolatile(1);
        value = (int) COUNT.getVolatile();
        System.out.println("value: " + value);

    }
}
```

继续查看 setOpaque/Release 等方法的调用，会在varHandle 类中看到如下方法，且都是 native 方法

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

## VarHandle 类的调用

虽然 VarHandle 类中的方法都是 native，但是通过断点可以得知最终调用路径如下(以 R/A 模式方法为例)：

> VarHandleGuards.java

```java
final class VarHandleGuards {
    @ForceInline
    @LambdaForm.Compiled
    final static void guard_I_V(VarHandle handle, int arg0, VarHandle.AccessDescriptor ad) throws Throwable {
        if (handle.vform.methodType_table[ad.type] == ad.symbolicMethodTypeErased) {
            MethodHandle.linkToStatic(handle, arg0, handle.vform.getMemberName(ad.mode));
        }
    }
}
```

> VarHandleInts.java

```java
final class VarHandleInts {
    static final class FieldStaticReadWrite extends FieldStaticReadOnly {
        @ForceInline
        static void setRelease(FieldStaticReadWrite handle, int value) {
            UNSAFE.putIntRelease(handle.base, handle.fieldOffset, value);
        }
    }
}
```

> Unsafe.java

```java
public final class Unsafe {
    @HotSpotIntrinsicCandidate
    public final void putIntRelease(Object o, long offset, int x) {
        putIntVolatile(o, offset, x);
    }
}
```

VarHandle 类为啥会调用到 VarHandleGuards 类的方法，之后再慢慢了解吧......

## unsafe 方法类

unsafe 类中的方法列举如下，以 R/A 的模式为例，内容如下

> Unsafe.java

```java
public final class Unsafe {
    @HotSpotIntrinsicCandidate
    public final void putIntRelease(Object o, long offset, int x) {
        putIntVolatile(o, offset, x);
    }
    
    @HotSpotIntrinsicCandidate
    public final int getIntAcquire(Object o, long offset) {
        return getIntVolatile(o, offset);
    }
    
    @HotSpotIntrinsicCandidate
    public native int     getIntVolatile(Object o, long offset);
    @HotSpotIntrinsicCandidate
    public native void    putIntVolatile(Object o, long offset, int x);
}
```

可以看出，最后调用了 Unsafe 的 native 方法。但源码显示调用的是 get/setIntVolatile, 和预期不太符合。接下来一探究竟：

## unsafe jni 调用

还是以 R/A 模式为例，通过在 hotspot 源码中进行调试，得到如下调用堆栈(putIntRelease 方法)，调用过程分为 preFix、set、postFix 三个阶段：

- preFix

![img_1.png](img_1.png)

- set

![img_2.png](img_2.png)

- postFix

![img_3.png](img_3.png)

由于调用过程是在夸张，就不贴出调用过程的源码了，只是列举一下核心逻辑。

###  putIntRelease 逻辑

> orderAccess_bsd_aarch64.hpp 在 mac 的 arm64 架构下

```c++
#define FULL_MEM_BARRIER  __sync_synchronize()
#define WRITE_MEM_BARRIER __atomic_thread_fence(__ATOMIC_RELEASE);
inline void OrderAccess::release() {
    WRITE_MEM_BARRIER;
}

inline void OrderAccess::fence() {
    FULL_MEM_BARRIER;
}
```

> orderAccess_linux_x86.hpp 在 linux 的 x86 架构下

```c++
static inline void compiler_barrier() {
    __asm__ volatile ("" : : : "memory");
}

inline void OrderAccess::release() {
    compiler_barrier(); 
}

inline void OrderAccess::fence() {
    __asm__ volatile ("lock; addl $0,0(%%rsp)" : : : "cc", "memory"); 
    compiler_barrier();
}
```