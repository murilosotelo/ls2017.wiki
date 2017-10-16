**JArchitect** é uma ferramenta utilizada para análise do código fonte, buscando detectar falhas, possíveis melhorias, visualizar uma vasta quantidade de odores de código, entre outras…  
Disponibiliza uma vasta gama de funcionalidades para auxiliar na análise do seu código, sendo essas:  
* CQLinq: suporte para queries, usado para buscar particularidades no código, definir regras e afins.  
* Issues Management: explora vários conjuntos de problemas para focar seu esforço nos que forem mais urgentes e importantes.  
* Plugins Integration: ferramentas como PMD, FindBugs, Checkstyle podem ser utilizadas em conjunto com o JArchitect através de plugins.  
* Explore Existing Architecture: verifica como o código está estruturado e sinaliza falhas de arquiteturas que mantinham-se escondidas.  
* Harness Test Coverage Data: importa dados de teste para que seja utilizado de forma eficaz pelo o JArchitect.  
* Technical Debt Estimation: verifica, para cada problema encontrado, o custo de manutenção e sua severidade. Essa funcionalidade é realizada através de fórmulas em C# que podem ser alteradas de acordo com a necessidade.  
* Code Quality Metrics: suporta diversas métricas de qualidade de código, tais como linhas de código, complexidade ciclomática, entre outras.  
* Compare Builds and Code Diff: compara versões diferentes do código e altera da forma desejada.  
* Detect Dependency Cycle: remove ciclos de dependência entre componentes, reduzindo o acoplamento, para alcançar uma maior manutenibilidade.  
* Immutability and Purity: auxilia em manter o código limpo e livre de efeitos colaterais para alcançar uma programação concorrente de qualidade.  
* Quality Gates: são queries em C# LINQ que implementam um critério de aceitação para funcionalidades alcançarem uma alta qualidade.  
* Diagrams: detecta códigos muito complexos através da diagramação. 
* Trend Monitoring: gera gráficos de tendências sobre qualquer métrica utilizada para melhorar a evolução da sua aplicação.  
* Generate Custo Reports: notifica sobre possíveis problemas durante o build do projeto antes mesmo destes causarem atritos ou dores de cabeça.  
FONTE: [https://www.jarchitect.com/features](https://www.jarchitect.com/features)

Abaixo, seguem algumas imagens da utilização do JArchitect num projeto Java.

Imagens do dashboard principal, após a execução:
![Dashboard 01](https://image.prntscr.com/image/m4UTfUqzQi61GpbSdURxhg.png)
![Dashboard 02](https://image.prntscr.com/image/qdb7Tl_ATwSZti5lL6rDBg.png)

Essa imagem indica que ao passar o cursor do mouse em cima de uma classe/pacote, as informações destas são instantaneamente apresentadas ao lado:  
![pkgclassview](https://image.prntscr.com/image/pBB9eT2wQt2_AdO39bJP8g.png)

Imagem do menu de métricas, apresentando todas as classes através de cores, onde o próprio usuário define os parâmetros para a coloração das mesmas. E também mostra que ao passar o cursor do mouse pelo quadrado/retângulo da classe, informações são apresentadas instantaneamente:  
![metrics](https://image.prntscr.com/image/JbbvYpC9Qo2cD0fkeQpRkQ.png)

Imagem apresentando a matriz de dependência entre as classes, o usuário que abre a quantidade de subdiretórios desejar, podendo verificar a dependência desde o **pacote x vs pacote y**, até a dependência de um **atributo x vs atributo y**.  
![dependency](https://image.prntscr.com/image/PjKHeiClQLq24Wkwx8vHZw.png)