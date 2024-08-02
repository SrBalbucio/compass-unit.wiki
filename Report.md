## Introdução
O relatório é uma das partes mais importantes do teste, é nele que os resultados do teste são apresentados.

Nesta seção você aprenderá a entender o relatório do CompassUnit (apesar dele ser bem simples).

## Exemplo de relatório
Abaixo você tem um exemplo de relatório do projeto que desenvolvemos para teste:
```RESULTADOS DO /auth:
      Tentativas: 5975
      Sucessos: 750
      Falhas: 5225
      Timeouts: 0
      Avg. response time: 80ms
      Duração do teste: 60075ms
      Códigos de Resposta: 
         - 404: 1488
         - 500: 1500
         - 200: 748
         - 202: 2237

```

## Informações do teste

Abaixo estão todas as informações presentes no Relatório:
- ``Tentativas`` quantas conexões bem sucedidas foram efetuadas;
- ``Sucessos`` quantas repostas foram entendidas como válidas;
- ``Falhas`` quantas repostas eram inválidas ou tiveram problemas ao serem efetuadas;
- ``Timeouts`` quantas conexões falharam ou se quer foram efetuadas;
- ``Avg. response time`` tempo de resposta médio de cada requisição (não conta o tempo de preparação nem de geração das requisições);
- ``Duração do teste`` tempo total em que o teste foi executado (conta o tempo de preparação);
- ``Códigos de Resposta`` os códigos de resposta que foram devolvidos e a quantidade;