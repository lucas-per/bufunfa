# Bufunfa

App pessoal (um usuário) que lê faturas e extratos, categoriza os lançamentos e mostra gráficos comparativos. PWA + Supabase + serviço de importação no servidor doméstico.

## Fonte da verdade

- `docs/especificacao.md`: requisitos e decisões. Leia antes de planejar ou implementar. Se um ticket divergir dela, pare e pergunte.
- `local/contexto-privado.md`: detalhes que não podem ser públicos. Fica só na máquina, ignorado pelo Git. Se não existir, pergunte ao Lucas.
- `docs/wireframes/`: estrutura das telas. **Não copie as medidas em px**; elas não seguem o grid.

## Regras de trabalho

1. **Não escreva código sem autorização explícita do Lucas para aquele ticket.** Aprovar um plano não autoriza os tickets seguintes.
2. Um ticket por sessão. Antes de começar, crie uma branch a partir da `main` atualizada.
3. Faça commit só na branch do ticket ou da tarefa que o Lucas autorizou e abra uma PR. **Nunca** faça commit na `main`, merge ou push forçado, mesmo que o token permita. Nunca aprove publicações nem altere proteções, ambientes, segredos ou fluxos do GitHub; mudanças nos fluxos são propostas em texto, e o Lucas aplica. Esta regra prevalece sobre o commit automático do `/implement`.
4. Em conflito ou dúvida sobre requisito, pare e pergunte. Não assuma.
5. Ao fim de cada etapa, informe a próxima, com modelo e esforço (seção 12 da especificação).
6. Explique decisões técnicas em linguagem simples, com a sua recomendação e o motivo.
7. Responda em português do Brasil.
8. Código de tela só começa depois que os wireframes aprovados daquela etapa estiverem em `docs/wireframes/`.

## Privacidade e segurança

- **Este repositório é público.** Issues, PRs, comentários e mensagens de commit também são. Nunca copie para eles o conteúdo de `local/`.
- Nunca coloque no Git: faturas, extratos, senhas de PDF, credenciais ou dados pessoais. Arquivos anonimizados ficam só em `local/`. Nos testes versionados, use só exemplos totalmente inventados.
- **Nunca peça, abra ou leia faturas e extratos reais**, nem peça que o Lucas cole trechos deles. Trabalhe só com arquivos gerados pela ferramenta de anonimização e aprovados por ele (seção 8 da especificação).
- O desenvolvimento acontece na VM. Faturas reais nunca vão para ela.
- A VM e os agentes usam só o banco Teste. Nunca peça nem use credenciais do banco Real.
- Nunca envie o conteúdo de faturas a APIs ou serviços externos.
- Nunca use a chave `service_role` do Supabase no app nem no serviço de importação.
- Não registre em log dados de fatura nem senhas.

## Interface

- Design system: `@uaiui/ds`. Use os tokens, sem valores soltos. Não altere o UaiUI a partir deste projeto.
- Se um componente faltar no UaiUI, pare e avise. Não crie uma versão própria. **Exceção:** os provisórios listados em `docs/especificacao.md`. Eles usam só elementos nativos do HTML, com tokens do UaiUI para cor, fonte e espaçamento, ficam em uma única pasta e indicam o componente que vai substituí-los, com uma issue de troca. Provisório fora da lista exige OK do Lucas. A acessibilidade da seção 9 vale para todos.
- Espaçamentos do layout (margin, padding, gap) em múltiplos de 4 px. Exceções: 0, 1 e 2 px. As medidas internas dos componentes vêm do UaiUI e não seguem essa regra.
- Textos em português do Brasil, com a skill `ux-microcopy` quando estiver disponível.
- Requisitos de acessibilidade: seção 9 da especificação.

## Agent skills

### Issue tracker

GitHub Issues em `lucas-per/bufunfa` (repositório público). Veja `docs/agents/issue-tracker.md`.

### Domain docs

Contexto único. Veja `docs/agents/domain.md`.
