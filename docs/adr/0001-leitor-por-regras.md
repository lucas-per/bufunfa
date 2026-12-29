# Leitor por banco, com regras fixas e sem IA

As faturas e os extratos são lidos por um leitor próprio para cada banco, com regras fixas. Escolhemos assim porque a privacidade impede enviar o conteúdo a terceiros e porque, em um app financeiro, uma falha visível é melhor do que um número errado que parece certo. O leitor nunca adivinha: o que não entende, ele avisa.

## Opções consideradas

- **IA na internet:** lida melhor com mudanças de visual, mas envia o conteúdo da fatura para fora.
- **IA no servidor doméstico, como reserva:** nada sai de casa, mas ela pode inventar valores e não atende a importação manual, que roda no navegador.

## Consequências

- Quando um banco muda o visual da fatura, o leitor dele pode parar até ser corrigido, com um novo exemplo anonimizado.
- O plano B é importar outro formato do mesmo banco, quando existir.
