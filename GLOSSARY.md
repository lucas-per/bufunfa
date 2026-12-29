# Bufunfa

App pessoal que lê faturas e extratos, categoriza os lançamentos e mostra para onde vai o dinheiro. Este glossário fixa os nomes usados na especificação, nos tickets e no código.

## Origem dos dados

**Instituição**:
Banco ou empresa financeira, como C6 ou Itaú. Reúne uma ou mais **Fontes**.
_Evitar_: emissor

**Fonte**:
Um cartão ou uma conta específica de uma **Instituição**. Na interface, aparece como "Cartões e contas".
_Evitar_: instituição (para falar de um cartão ou conta), origem

**Fonte sem importação**:
**Fonte** cadastrada só pelo nome, porque o app não lê os arquivos dela.
_Evitar_: banco antigo

**Fatura**:
Documento mensal de um cartão, com vencimento e total informado.
_Evitar_: extrato do cartão

**Extrato**:
Documento de uma conta, com movimentações de um período escolhido ao baixar.

**Importação**:
A entrada de uma **Fatura** ou de um **Extrato** no app, por envio manual ou por e-mail.
_Evitar_: upload

**Área de espera**:
Lugar onde ficam as **Importações** ainda não salvas, enviadas à mão ou recebidas por e-mail, com a **Revisão** em andamento. Fica fora dos totais.
_Evitar_: rascunho

**Revisão**:
Etapa em que o Lucas confere uma **Importação** antes de salvá-la. Pode ser pausada e continuada em outro aparelho.

**Descartar**:
Tirar da **Área de espera** uma **Fatura** que nunca foi salva.
_Evitar_: excluir (para algo não salvo)

**Excluir importação**:
Remover em definitivo os **Lançamentos** de uma **Importação** já salva.
_Evitar_: desfazer importação

**Substituir importação**:
Trocar uma **Importação** salva por uma versão nova do mesmo documento, mantendo os ajustes feitos.

## Lançamentos

**Lançamento**:
Uma linha de dinheiro que entrou, saiu ou mudou de lugar.
_Evitar_: transação, movimentação

**Gasto**:
**Lançamento** de dinheiro que saiu para terceiros em troca de algo.
_Evitar_: despesa, saída

**Estorno**:
Devolução de uma compra. Desconta da **Categoria** dela.
_Evitar_: reembolso, crédito

**Reembolso**:
Dinheiro recebido que o Lucas marca como cobertura de um **Gasto**, como a parte de alguém em uma conta dividida ou a devolução de um plano de saúde.
_Evitar_: estorno

**Tarifas e créditos**:
O que o banco cobra ou devolve por conta própria, como juros, anuidade e cashback. Não pertence a nenhuma **Categoria**.
_Evitar_: ajuste do banco, encargos

**Entrada**:
Dinheiro recebido que não é **Estorno**, **Reembolso** nem empréstimo.
_Evitar_: receita, renda

**Transferência**:
Movimento entre contas do próprio Lucas, incluindo investimentos.

**Pagamento de fatura**:
Quitação total ou parcial de uma **Fatura**. Não é **Gasto**, porque as compras já contaram.

**Previsto**:
**Lançamento** esperado que ainda não apareceu em um documento. Nunca soma por conta própria no total do mês; em **Por compra**, quem soma é a **Compra parcelada**, uma única vez.
_Evitar_: futuro, pendente

## Parcelas e repetição

**Compra parcelada**:
Uma única compra paga em várias **Parcelas**.
_Evitar_: parcelamento (que também pode ser de fatura)

**Parcela**:
Uma das cobranças de uma **Compra parcelada**, identificada pela posição, como 3 de 10.
_Evitar_: prestação

**Recorrente**:
**Gasto** que se repete todo mês ou todo ano.
_Evitar_: assinatura, gasto fixo

## Categorização

**Categoria**:
Resposta a "no que gastei", nunca a "por que gastei".

**Estabelecimento**:
Quem recebeu o dinheiro, já sem códigos, cidade ou **Parcela** na descrição. Em Pix, boleto e transferência, é o destinatário.
_Evitar_: loja, comerciante

**Regra**:
Associação entre um **Estabelecimento** e uma **Categoria**, aplicada sozinha aos próximos **Lançamentos**.

**Perguntar sempre**:
Marca de um **Estabelecimento** que vende de tudo e por isso não tem **Regra**.

## Leitura dos meses

**Por compra**:
Visão que conta cada **Gasto** no mês em que foi feito, com a **Compra parcelada** inteira. É a visão padrão.

**Por fatura**:
Visão que conta cada **Gasto** no **Mês da fatura**, com uma **Parcela** por vez.

**Mês da fatura**:
Mês do vencimento habitual do cartão, ainda que o banco adie a data. O Lucas pode ajustá-lo quando duas **Faturas** caem no mesmo mês.
_Evitar_: mês de fechamento, competência

**Parcial**:
Mês em que ainda falta importar um documento de uma **Fonte** acompanhada.
_Evitar_: incompleto

**Incompleto**:
Mês em que falta uma **Fonte sem importação**, uma lacuna que não se resolve importando.
_Evitar_: parcial
