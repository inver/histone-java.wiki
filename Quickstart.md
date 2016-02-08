There are simple example of using histone.
##### 1. Add histone as dependency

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

##### 2. Add simple usage of histone
```java
private class HistoneEvaluator {
    public static void main(String[] args) {
        String baseUri = "http://localhost/histone/";

        Parser parser = new Parser();
        Evaluator evaluator = new Evaluator();
        RunTimeTypeInfo rtti = new RunTimeTypeInfo(Executors.newFixedThreadPool(20));

        Context ctx = Context.createRoot(baseUri, rtti);
        String template = "{{'Hello world!'}}";

        ExpAstNode node = parser.process(template, baseUri);
        String result = evaluator.process(node, ctx);

        Assert.isTrue(result.equals("Hello world!"));
    }
}
```