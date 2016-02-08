There are a simple example of using histone.
</br>
1. Add histone as dependency:</br>

Maven:
```xml
<dependency>
    <groupId>ru.histone</groupId>
    <artifactId>histone</artifactId>
    <version>2.0.0</version>
</dependency>
```
Gradle:
```groovy
compile 'ru.megafon:histone:2.0.0'
```

2. Add simple usage of histone:
```java
private class HistoneEvaluator {
    public static void main(String[] args) {
        
        Parser parser = new Parser();

        Evaluator evaluator = new Evaluator();
        RunTimeTypeInfo rtti = new RunTimeTypeInfo(Executors.newFixedThreadPool(20));
        Context ctx = Context.createRoot("http://localhost/histone/", rtti);

        String template = "{{'Hello world!'}}";

        
    }
}
```