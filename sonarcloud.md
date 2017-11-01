**Esse projeto cujo link foi fornecido possui quantas linhas de código?**  
65729

**Quantos “bugs” conhecidos?**  
218 bugs conhecidos, porém todos já foram resolvidos. A quantidade de bugs existentes pendentes é zero. 

**Há “code smells”?**  
Sim, até o presente momento foram calculados 184 code smells.

**Quantos testes fazem parte do projeto?**  
2322

**Há muito código duplicado? Localize alguma duplicidade e verifique o que poderia ser feito para eliminar essa duplicidade.**  
Sim, existem até o presente momento 1433 linhas de código duplicado.

O seguinte bloco de código está presente nessas 4 classes:  
BadAbstractClassNameCheck.java  
BadClassNameCheck.java  
BadInterfaceNameCheck.java  
BadLocalVariableNameCheck.java  


`  private static final String DEFAULT_FORMAT = "^Abstract[A-Z][a-zA-Z0-9]*$";`  
  `@RuleProperty(`  
    `key = "format",`  
    `description = "Regular expression used to check the abstract class names against.",`  
    `defaultValue = "" + DEFAULT_FORMAT)`  
  `public String format = DEFAULT_FORMAT;`  
  `private Pattern pattern = null;`  
  `private JavaFileScannerContext context;`  
  `@Override`  
  `public void scanFile(JavaFileScannerContext context) {`  
    `if (pattern == null) {`  
      `pattern = Pattern.compile(format, Pattern.DOTALL);`  
    `}`  
    `this.context = context;`  
    `scan(context.getTree());`  
  `}`  
  `@Override`  
  `public void visitClass(ClassTree tree) {`

Para evitar essa duplicidade, poderia ser criada uma classe apenas para realizar essa atribuições e checagens. Podendo até abranger a classe “visitClass” em todas suas instâncias (pois esta não é copiada por completo e possui suas peculiaridades em cada uma das 4 classes) e realizar a aplicação da “visitClass” adequada para o caso que passasse pelas condicionais anteriores. E dentro dessas 4 classes, apenas seria necessário chamar o método que traria a resposta solicitada. 

**Qual a classe testada que possui o maior percentual de cobertura mas que é menor que 100%?**  
BytecodeCFGBuilder.java
