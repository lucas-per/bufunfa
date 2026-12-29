# Área de espera separada para o que chega por e-mail

As faturas importadas por e-mail ficam em uma área separada dos lançamentos salvos e só passam para a definitiva quando o Lucas salva a revisão, em uma operação única. Assim, o serviço de importação não precisa de nenhum acesso aos lançamentos salvos, e um gráfico não tem como somar por engano uma fatura não revisada.

## Opções consideradas

- **Tudo junto, com a marca "aguardando revisão":** a estrutura é mais simples, mas toda tela e todo gráfico precisariam se lembrar de ignorar essa marca. Um esquecimento somaria valores não revisados.

## Consequências

- Salvar uma revisão move os dados de uma área para a outra, e isso não pode parar no meio.
- Um registro mínimo permanece depois de salvar ou descartar, para o serviço não importar a mesma fatura de novo.
