The LambdaMetafactory class is used to bootstrap dynamic methods for Java lambda functions. It's one of the more complex features of the "indy" framework, but this example provides a starting point.

Consider this Java code which invokes a lambda function:

```java
    public void hello() {
        exec(() -> {
            System.out.println("hello, world");
        });
    }

    private static void exec(Runnable r) {
        r.run();
    }
```

The Java compiler [desugars](https://cr.openjdk.java.net/~briangoetz/lambda/lambda-translation.html#:~:text=of%20the%20lambda%20factory%20is%20a%20standardized%20method,be%20converted%2C%20a%20method%20handle%20for%20the%20) the `hello` method into this:

```java
    public void hello() {
        // Invoke a dynamically generated method named "run", which returns a Runnable,
        // and is bootstrapped by LambdaMetafactory. One of the bootstrap parameters
        // refers to the generated "lambda$hello$0" method.
        exec(InvokeDynamic #0:run:()Ljava/lang/Runnable;)
    }

    private static void lambda$hello$0() {
        System.out.println("hello, world");
    }
```

The following code generates a complete class which can run the example.

```java
        ClassMaker cm = ClassMaker.begin().public_();

        // Need a default constructor.
        cm.addConstructor().public_();

        // Define a private "exec" method which takes a Runnable.
        {
            MethodMaker mm = cm.addMethod(null, "exec", Runnable.class).private_();
            mm.param(0).invoke("run");
        }

        // Define a private "desugared" lambda implementation method.
        {
            MethodMaker mm = cm.addMethod(null, "lambda$hello$0").private_().static_();
            mm.var(System.class).field("out").invoke("println", "hello, world");
        }

        // Define a public method which invokes a lambda function...

        MethodMaker mm = cm.addMethod(null, "hello").public_();

        // LambdaMetafactory stuff...
        MethodType mt = MethodType.methodType(void.class);
        var implMethod = mm.this_().methodHandle(null, "lambda$hello$0");
        var bootstrap = mm.var(LambdaMetafactory.class).indy("metafactory", mt, implMethod, mt);
        // Note: Extra params are needed if lambda implementation method isn't static.
        var function = bootstrap.invoke(Runnable.class, "run"); // , null, mm.this_());

        // Invoke the Runnable function.
        mm.invoke("exec", function);

        // Finish the class and run it.

        var clazz = cm.finish();
        var instance = clazz.getConstructor().newInstance();
        clazz.getMethod("hello").invoke(instance);
```

