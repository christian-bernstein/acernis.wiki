Test asd asd asd

```java
    @NodeDeclaration
    public static final INode nodeEcho = Node.builder()
            .literal("echo")                                         
            .alias("e") 
            .description("Prints an echo to the console")
            .permission("echo.use")
            .confirmationReliant(false)
            .ruleset(Ruleset.builder()
                    .parameter(StringParam.builder().build())
                    .build())
            .build();
```