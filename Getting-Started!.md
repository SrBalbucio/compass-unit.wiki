Seja bem-vindo a Wiki do CompassUnit.

Este é um pequeno framework para criação de testes de carga HTTP.

O objetivo deste framework é te permitir gerar testes de carga mais dinâmicos de forma simplificada, fornecendo ferramentas para criação de dados aleatórios e inesperados.

> Isto ainda está em desenvolvimento

## Criando um teste

Crie uma instância do CompassUnit com as configurações do teste para cada endpoint que for testar.
```java
        CompassUnit compass = new CompassUnit(CompassUnit.TestConfig.builder()
                .url("http://localhost:24466")
                .identifier("example")
                .maxDuration(Duration.ofMinutes(1))
                .amountPerSecond(8)
                .threads(2)
                .increaseDifficulty(true)
                .build());
```

As principais configurações são:
- ``url`` define o endereço para conexão;
- ``identifier`` define um identificador para teste (caso tenha vários);
- ``maxDuration`` define a duração máxima do teste (pode ultrapassar em poucos segundos);
- ``amountPerSecond`` define a quantidade de conexões por segundo;
- ``threads`` define a quantidade de threads que podem ser utilizadas para efetuar as conexões;
- ``increaseDifficulty`` aumenta randomicamente a quantidade de conexões com passar do teste;

## Adicione rotas ao teste
Para cada rota do seu endpoint é necessário criar um ``TestRoute``, nele você pode especificar como essa rota deve ser tratada e como você deseja as requisições.

No caso abaixo adicionei a rota ``/auth``, ela recebe um JSON no POST com o ``user`` e o ``password``, o ``user`` não pode ser nulo e o ``password`` não pode ser menor que 8 caracteres.
```java
        compass.testRoute("/auth", new TestRoute()
                .addCreator((req, utils) -> req.method("POST").contentType(HttpRequest.APPLICATION_JSON).data("user", "").data("password", utils.generateToken(4)))
                .addCreator((req, utils) -> req.method("POST").contentType(HttpRequest.APPLICATION_JSON).data("user", utils.generateNameAsString()).data("password", utils.generateToken(8)))
                .addCreator((req, utils) -> req.method("POST").contentType(HttpRequest.APPLICATION_JSON).data("user", "").data("password", ""))
                .onResponse((req, resp) -> resp.statusCode == 200));
```
O ``RequestCreator`` é o criador de requisições, ele é selecionado aleatoriamente sempre que uma chamada é efetuada.
Você recebe uma instância do ``Utilities`` que te permite gerar uma variedade de dados aleatórios de forma completamente embutida.

Neste caso criei 3 possibilidades de reposta, duas com erro e uma correta. O próprio CompassUnit adiciona criadores por padrão, geralmente envolvendo o envio de dados aleatórios ou grandes e inesperados.

Toda resposta é enviada para o ``onResponse`` onde você pode checar a resposta e retornar se ela é válida ou não. Toda resposta inválida é tratada como um fail.

## Realizando o teste
Após adicionar todas as rotas do seu endpoint, você já pode iniciar o teste.
O CompassUnit efetuará uma rota por vez e você pode verificar o progresso diretamente pelo console.
```java
        compass.startTest();
        compass.destroy();
```
Ao finalizar todos os testes utilize o ``destroy`` para finalizar todas as tarefas em segundo plano.

## Relatório
O CompassUnit provê um relatório informando as estatísticas do teste para cada rota.
O relatório é salvo em ``.txt`` dentro da pasta ``compass-reports``.

Exemplo de relatório:
```
RESULTADOS DO /auth:
      Tentativas: 5975
      Sucessos: 748
      Falhas: 5227
      Timeouts: 0
      Avg. response time: 80ms
      Duração do teste: 60075ms
      Códigos de Resposta: 
         - 404: 1488
         - 500: 1500
         - 200: 748
         - 202: 2237

```
> Pretendo adicionar mais informações no futuro.