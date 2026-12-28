# Bufunfa — especificação do MVP

Nome do app na interface, por enquanto: **Controle de gastos**.

Versão 5 · 28/12/2026 · Autor: Lucas

Documento de referência para o planejamento e a implementação. Reúne os requisitos e as decisões fechadas na fase de design. Wireframes de baixa fidelidade em `docs/wireframes/` (abrir os `.html` no navegador).

**O que mudou na versão 5:** a anonimização e o teste com faturas reais passam a rodar no servidor doméstico, em uma página acessível também pelo celular (seção 8).

**Na versão 4:** ambientes separados (seção 2) e ferramenta de anonimização de faturas (seção 8).

**Na versão 3:** verificação do e-mail 1 vez por dia, mais o botão "Verificar agora" (seção 8); grid de 4 px só para espaçamentos (seção 9); componentes criados no UaiUI, e não neste projeto (seção 9); e-mails mantidos na caixa exclusiva; wireframes 4c e 5b.

**Desde a versão 2:** importação automática por e-mail no MVP (seção 8), UaiUI como base visual e processo com as skills do Matt Pocock (seção 12).

Todas as propostas das versões anteriores foram validadas pelo Lucas.

---

## 0. Regras de trabalho

1. **Nenhum código sem autorização explícita do Lucas.** Cada ticket só começa depois que ele autorizar aquele ticket.
2. **Trabalho em etapas curtas**, com validação a cada passo. Nada de sessões autônomas longas.
3. **Um ticket por sessão, em branch própria, com PR.** O agente nunca faz commit na `main` nem merge. Quem faz o merge é o Lucas.
4. **Avisar trocas de modelo e esforço** ao fim de cada etapa, conforme o mapa da seção 12.
5. Em caso de dúvida sobre requisito, **perguntar antes de assumir**.
6. **Este documento é a fonte da verdade.** Specs e tickets no GitHub derivam dele. Se uma decisão mudar, atualizar este arquivo primeiro.
7. **Nenhum dado real no repositório:** faturas, extratos, senhas, credenciais e detalhes da infraestrutura pessoal ficam fora do Git. **O repositório é público, e isso inclui issues, PRs, comentários e histórico de commits.** O contexto privado fica em `local/contexto-privado.md`, ignorado pelo Git.

---

## 1. Objetivo

App pessoal (um usuário) que lê faturas de cartão e extratos bancários, categoriza os lançamentos e mostra três acompanhamentos:

1. **Evolução do total mensal** (últimos 12 meses)
2. **Gasto por categoria, mês a mês**
3. **Compromissos futuros:** parcelas e recorrentes previstos para os próximos 6 meses

Pode ser unido no futuro ao **planejador financeiro** (projeções de longo prazo). Por isso entradas de dinheiro já são importadas e guardadas desde o MVP, mesmo sem tela.

---

## 2. Plataforma e infraestrutura

| Item | Decisão |
|---|---|
| Plataformas | Web (computador) e Android, com **dados sincronizados** |
| Formato | **PWA:** o mesmo app abre no navegador e se instala no Android |
| Receber por "Compartilhar" (Android) | Funciona com o app instalado por navegador compatível (Chrome, Samsung Internet). **O Firefox para Android não oferece esse recurso**; nele, a importação manual é feita pela tela Importar |
| Backend e dados | **Supabase** (banco, autenticação, sincronização) |
| Leitura dos arquivos | **Só em equipamentos do Lucas:** no navegador (importação manual) ou no servidor doméstico (importação automática). O arquivo original não é enviado ao Supabase nem a serviços externos; só os lançamentos extraídos vão para o Supabase |
| Servidor doméstico | Linux com Docker Compose. Roda o serviço de importação automática (seção 8) |
| Login | Conta única do Lucas |
| Design system | **UaiUI** (`@uaiui/ds`), desde o MVP. Material Design só como referência de comportamento no Android (seção 9) |

### Ambientes

| Ambiente | Para quê | Faturas reais? |
|---|---|---|
| VM na nuvem | Desenvolvimento, com agentes de código | **Nunca** |
| Servidor doméstico | Rodar a importação automática, anonimizar faturas e testar os leitores com arquivos reais | Sim, só em memória |

O código circula entre os dois pelo GitHub. As faturas reais, não.

---

## 3. Fontes de dados

| Instituição | Tipo | Formato | Observação |
|---|---|---|---|
| Nubank | Fatura de cartão | PDF, chega por e-mail | Maior volume de gastos. **PDF primeiro; CSV como plano B** se o PDF falhar |
| C6 | Fatura de cartão | PDF, chega por e-mail | |
| C6 | Extrato | A confirmar (PDF ou OFX) | |
| Itaú | Fatura de cartão | PDF, chega por e-mail | Compras de supermercado |
| Itaú | Extrato | A confirmar (PDF ou OFX) | Preferir OFX se disponível |
| Banco do Brasil | Extrato | A confirmar (PDF ou OFX) | Preferir OFX se disponível |
| MercadoPago | — | Sem importação | Gasto único e fixo → cadastrado como Recorrente que gera lançamento |
| PicPay | — | Sem importação | Gasto único e fixo → idem |

As **faturas** entram pela importação automática; os **extratos** continuam manuais no MVP. A importação manual aceita todos os formatos e serve de plano B para as faturas.

**Requisito:** o app identifica sozinho **instituição, tipo (fatura ou extrato) e período** pelo conteúdo do arquivo.

---

## 4. Categorias

Dez categorias iniciais, já cadastradas no primeiro uso, editáveis em Ajustes:

**Alimentação, Mercado, Casa, Trabalho, Carro, Saúde, Pets, Lazer, Educação, Outros.**

Critério de fronteira: **a categoria responde "no que gastei", nunca "por que gastei".**

- **Alimentação:** toda comida pronta (delivery, restaurante, bar, jantar fora).
- **Mercado:** compras de supermercado.
- **Casa:** energia, gás, água, internet, plano de celular; também aluguel, condomínio e manutenção.
- **Trabalho:** ferramentas usadas para trabalhar (Figma, Claude, OpenRouter etc.). Objetivo: saber quanto custa trabalhar.
- **Lazer:** entretenimento que não é comida (cinema, shows, streaming, passeios).
- **Saúde:** farmácia, consultas, exames, plano.
- **Outros:** válvula de escape. Se passar de ~10% do total, falta uma categoria.

"Assinaturas" **não** é categoria: virou a marcação **Recorrente** (seção 5).

---

## 5. Modelo de dados (conceitual)

| Entidade | Guarda | Para quê |
|---|---|---|
| **Instituição** | Nome, tipo (cartão ou conta), senha do PDF (opcional), dia esperado da fatura (opcional) | Identificar a origem, abrir PDFs protegidos e avisar quando a fatura não chegar |
| **Importação** | Instituição, tipo, período, total informado, total lido, data, **canal** (manual ou e-mail), **situação** (aguardando revisão, concluída ou com falha) | Validar total, detectar duplicidade, desfazer, revisar o que chegou sozinho |
| **Lançamento** | Ver abaixo | Dado central dos gráficos |
| **Categoria** | Nome, cor, ícone, ordem | As 10 categorias |
| **Regra** | Trecho da descrição (ou destinatário de Pix) → categoria, recorrente | Categorização automática |
| **Recorrente** | Descrição, valor, dia, categoria, instituição, comportamento | Gastos que se repetem (ver comportamentos) |

### Lançamento

- **Descrição original** do banco, **nunca alterada** (pode haver um nome de exibição separado).
- Valor, **data da compra** e **mês da fatura** (as duas datas sempre guardadas).
- **Tipo:** gasto, entrada, pagamento de fatura, transferência entre contas. **Só "gasto" entra nos gráficos do MVP.**
- **Origem:** importação, recorrente ou manual (manual sem tela no MVP; ver seção 10).
- **Status:** real ou previsto.
- Categoria, vínculo com Recorrente, dados de parcela (ex.: 3 de 10), vínculo opcional com Importação.
- **Marcadores** (camada "por quê", ex.: "saída", "trabalho"): previstos no banco, **sem tela no MVP**.

### Recorrente: dois comportamentos

| Comportamento | Quando usar | O que o app faz |
|---|---|---|
| **Gera o lançamento** | Gasto que não aparece em nenhum arquivo importado (MercadoPago, PicPay, dinheiro) | Cria o lançamento real todo mês |
| **Prevê e confere** | Gasto que aparece em fatura ou extrato (luz, internet) | Cria um lançamento **previsto**, substituído pelo real na importação. Se o real não aparecer, gera **alerta de pendência** |

Valor previsto: último valor ou média. Qualquer lançamento ligado a um Recorrente aparece com a etiqueta "Recorrente".

### Parcelas

Parcelas futuras nascem como **previstas**. Quando a fatura daquele mês é importada, a parcela real substitui a prevista, sem duplicar.

---

## 6. Regras de negócio críticas

1. **Conferência do total:** a soma dos lançamentos lidos é comparada ao total informado na fatura. Se não bater, avisar e permitir **"Salvar mesmo assim"** (pode haver ajuste legítimo do banco).
2. **Duplicidade:** mesma instituição + período = fatura já importada. Opções: ver lançamentos ou **substituir importação** (fatura reemitida).
3. **Contagem dupla:** pagamento de fatura no extrato e transferências entre contas próprias são reconhecidos e marcados com o tipo correspondente, **fora dos totais**.
4. **Regras automáticas:** categorizar um estabelecimento novo aplica a escolha a todos os lançamentos dele e **cria a regra** (com opção de desfazer).
5. **Pix para pessoas:** regra por destinatário para os recorrentes; os demais são categorizados na revisão.
6. **Sugestão de recorrente:** mesmo estabelecimento com valor parecido em meses seguidos → sugerir marcar como Recorrente.
7. **Mês de referência dos gráficos:** **mês da fatura por padrão**, com alternância "Por fatura | Por compra".
8. **Desfazer importação:** disponível no histórico, remove os lançamentos daquela importação.
9. **Salvar com pendências:** a revisão permite salvar com lançamentos sem categoria.
10. **Importação automática sempre passa por revisão:** o que chega por e-mail fica "aguardando revisão" e **não entra nos gráficos** até o Lucas salvar.
11. **Mesma fatura por dois caminhos:** se a fatura já foi importada à mão, a que chega por e-mail cai na regra de duplicidade (item 2), sem somar duas vezes.
12. **Mesmo e-mail nunca é importado duas vezes**, ainda que o serviço reinicie no meio do processo.

---

## 7. Senhas de PDF

- Senhas cadastradas por instituição em **Ajustes › Instituições e senhas**.
- **Sincronizadas pelo Supabase**, protegidas pelo login e pelas políticas de acesso (RLS). A forma de armazenamento está em `local/contexto-privado.md`.
- Ao abrir um PDF protegido, o app **testa as senhas salvas, uma a uma**, até uma abrir. Não tenta adivinhar o emissor antes.
- O **serviço de importação automática** também lê essas senhas (só leitura) para abrir os PDFs no servidor.
- Se nenhuma funcionar na importação manual: pede a senha e oferece salvá-la (checkbox **desmarcado** por padrão).
- Se nenhuma funcionar na importação automática: registra a falha e avisa no app; o e-mail é mantido para nova tentativa.

---

## 8. Importação automática por e-mail

**Premissa:** privacidade. As faturas só são abertas em equipamento do Lucas, sem serviço de terceiros no caminho além do Gmail, por onde elas já passam hoje.

### Fluxo

1. O banco envia a fatura para o **Gmail principal**, como hoje.
2. Um **filtro do Gmail** encaminha só os e-mails de fatura (Nubank, C6 e Itaú) para um **segundo Gmail, exclusivo para faturas**.
3. O **serviço no servidor doméstico** consulta essa caixa por IMAP **1 vez por dia**, ou quando o Lucas toca em **"Verificar agora"** no app.
4. O serviço baixa o PDF, testa as senhas salvas e extrai os lançamentos com **o mesmo leitor usado no navegador**.
5. O serviço grava a importação no Supabase como **"aguardando revisão"**.
6. O app avisa, o Lucas revisa e salva.

### Requisitos

| Tema | Requisito |
|---|---|
| Acesso ao e-mail | IMAP com **senha de app** da conta exclusiva. O serviço nunca tem acesso ao Gmail principal |
| Acesso ao Supabase | **Usuário próprio do serviço**, com o mínimo de permissões: ler instituições e senhas de PDF; criar importações pendentes, com seus lançamentos; registrar verificações e falhas; ler e atualizar os pedidos de verificação. Não lê nem altera os demais lançamentos. **Nunca usar a chave de administrador (`service_role`)** |
| Credenciais | Só no servidor, em arquivo de ambiente fora do Git |
| Rede | O serviço de importação só faz conexões de saída. **Nenhuma porta aberta** para a internet |
| Arquivo | PDF processado em memória, sem cópia em disco. Nenhum dado de fatura ou senha nos logs |
| Segurança | Aceitar só PDFs de **remetentes permitidos** e com limite de tamanho. Tratar todo anexo como não confiável; contêiner sem usuário root |
| Categorização | Regras automáticas aplicadas no app, na revisão, para o serviço não precisar ler esses dados |
| Hospedagem | Docker Compose, em pasta própria, com reinício automático |

### Falhas que o app precisa mostrar

- **Fatura esperada não chegou:** passou do dia esperado (pode ter caído no spam, que o Gmail não encaminha).
- **Fatura chegou, mas não abriu ou não foi reconhecida:** oferecer a importação manual.
- **Servidor sem contato:** o app mostra a data da última verificação e avisa se ela estiver antiga.

### Verificação manual ("Verificar agora")

Disponível em Importar e em Ajustes › Importação automática.

1. O app grava um **pedido de verificação** no Supabase.
2. O serviço percebe o pedido por uma conexão que **ele mesmo** abre com o Supabase. O app nunca acessa o servidor diretamente, então nenhuma porta precisa ser aberta.
3. O serviço consulta a caixa, registra o resultado e o app mostra a resposta.

- Só uma verificação por vez: o botão fica desativado enquanto houver uma em andamento.
- Se o servidor não responder em **2 minutos**, o app avisa e o pedido expira.
- O app funciona fora de casa do mesmo jeito, porque tudo passa pelo Supabase.

### Prazos e retenção

- Verificação automática: **1 vez por dia**.
- Fatura não chegou: avisar **3 dias** depois do dia esperado.
- Servidor sem contato: avisar após **48 horas**, o equivalente a duas verificações diárias perdidas.
- E-mails: **não apagar** da caixa exclusiva. O serviço registra quais já processou, para não repetir.

### Ferramenta de anonimização e teste

Gera os exemplos usados para criar e testar os leitores sem expor faturas reais. É uma **página simples, hospedada no servidor doméstico**, usada pelo celular ou pelo computador. Precisa ficar pronta antes do primeiro leitor. Não faz parte do app: é uma ferramenta de desenvolvimento, sem exigência visual.

**Anonimizar**

1. O Lucas abre a página, escolhe o PDF e digita a senha. Nada disso é salvo.
2. A ferramenta extrai os textos com a posição de cada um na página, do mesmo jeito que o leitor fará.
3. Ela troca nomes, estabelecimentos, valores, números de cartão e conta, CPF, endereços e códigos de barras por dados fictícios.
4. O resultado é um arquivo de texto estruturado, não um PDF, para não carregar metadados nem conteúdo oculto.
5. A página mostra o resultado para conferência. **Só depois de aprovar, o Lucas baixa o arquivo e o envia à VM ou ao repositório.** A ferramenta não envia nada sozinha.

**Testar leitura** (quando houver leitores prontos)

- O Lucas escolhe uma fatura real e a página informa só se o total conferiu, a quantidade de lançamentos e em que etapa houve falha. O relatório não traz conteúdo da fatura, para poder ser colado no chat com o agente.

Requisitos:

- **Mascarar por padrão:** só fica como está o que constar numa lista de termos permitidos (rótulos fixos do banco, como "Total da fatura" e "Vencimento"). O que a ferramenta não reconhece é mascarado.
- Preservar o que o leitor precisa: posição, ordem, quantidade de linhas, formato de datas e valores e indicação de parcela.
- O mesmo estabelecimento recebe sempre o mesmo nome fictício dentro do arquivo.
- Processar tudo em memória: sem cópia em disco e sem dado de fatura ou senha nos logs.
- **Acesso só pela rede privada do Lucas (VPN).** A página não fica exposta à internet nem depende de serviços externos.
- Desenvolvida na VM com exemplos inventados.

---

## 9. Telas

Navegação com 4 itens: **Painel, Lançamentos, Importar, Ajustes.** Barra inferior no celular, barra lateral no computador.

| # | Tela | Wireframe | Conteúdo |
|---|---|---|---|
| 1 | Painel | `Main` / `DesktopPainel` | Seletor de mês; alternância Por fatura/Por compra; aviso de pendências (só quando existir), incluindo faturas aguardando revisão e falhas da importação automática; total do mês com variação; evolução mensal (12 barras, meses por inicial + faixa de ano); por categoria (barras horizontais, toque abre o detalhe); próximos meses (barras empilhadas parcelas × recorrentes) |
| 1b | Painel, primeiro uso | `PainelVazio` | Estado vazio com CTA "Importar arquivo" e link para revisar categorias |
| 2 | Detalhe da categoria | `Categoria` | Gasto do mês e média de 6 meses; gráfico mês a mês com linha da média; lançamentos do mês |
| 3 | Lançamentos | `Lancamentos` | Busca; filtros (mês, categoria, instituição, tipo, padrão "gastos"); lista agrupada por dia; etiquetas Recorrente, Parcela X de Y, Previsto, Sem categoria; detalhe em painel inferior (trocar categoria, marcar recorrente, ver descrição original) |
| 4a | Importar, envio | `ImportarEnvio` | Escolher ou arrastar vários arquivos; o que o app lê; progresso por arquivo |
| 4c | Importar, faturas por e-mail | `ImportarPendentes` | A mesma tela 4a quando há faturas recebidas: **Aguardando revisão** no topo; faturas que precisam de ajuda (senha ou leitura); última verificação e "Verificar agora"; envio de arquivos abaixo |
| 4b | Importar, revisão | `ImportarRevisao` / `DesktopRevisao` | Conferência do total; "Precisam de categoria" no topo; sugestão de recorrente; grupos recolhidos (já categorizados, parcelas, fora dos totais); salvar. No computador: tabela com linhas alternadas e resumo fixo à direita |
| 5 | Ajustes | `Ajustes` | Categorias, Regras, Recorrentes, Instituições e senhas (com o dia esperado da fatura), **Importação automática**, Histórico de importações, Conta |
| 5b | Importação automática | `ImportacaoAutomatica` | Situação do servidor e última verificação; "Verificar agora" com seus estados; faturas do mês (esperada, chegou, não abriu); últimas verificações |

### Textos de estados críticos (UX writing aprovado)

**Arquivo não reconhecido** — Título: Não foi possível reconhecer este arquivo · Texto: O app lê faturas do Nubank, C6 e Itaú e extratos do Banco do Brasil, C6 e Itaú. · Botão: Escolher outro arquivo

**PDF com senha (nenhuma senha salva funcionou)** — Título: Esta fatura tem senha · Label: Senha do PDF · Helper: Use a senha definida pelo banco. · Checkbox: Lembrar esta senha · Erro: Senha incorreta. Confira a regra de senha do banco que enviou a fatura. · Botão: Abrir fatura

**PDF escaneado** — Título: Não foi possível ler este PDF · Texto: Ele parece ser uma imagem escaneada. Baixe a fatura novamente no app ou site do banco. · Botão: Escolher outro arquivo

**Fatura já importada** — Título: Esta fatura já foi importada · Texto: Fatura Nubank de agosto de 2026, importada em 05/09/2026. · Primário: Ver lançamentos · Secundário: Substituir importação

**Total não confere** — Título: O total não confere · Texto: A soma dos lançamentos é R$ 3.180,40, mas a fatura informa R$ 3.215,90. Revise antes de salvar. · Primário: Revisar lançamentos · Secundário: Salvar mesmo assim

**Importação concluída** — Título: Importação concluída · Texto: 142 lançamentos salvos. 8 precisam de categoria. · Botão: Categorizar agora

**Painel vazio** — Título: Nenhum gasto por aqui ainda · Texto: Importe uma fatura ou extrato para ver seus gráficos. · Botão: Importar arquivo

### Textos da importação automática (UX writing aprovado)

**Fatura aguardando revisão (aviso no Painel)** — Título: 1 fatura aguardando revisão · Texto: Nubank, dezembro de 2026. Ela entra nos gráficos depois que você salvar. · Botão: Revisar fatura · Plural: 3 faturas aguardando revisão / Revisar faturas

**Fatura esperada não chegou** — Título: A fatura do C6 não chegou · Texto: Ela era esperada em 05/12/2026. Procure no spam do seu e-mail ou importe o arquivo. · Botão: Importar arquivo

**Fatura chegou, mas a senha não abriu** — Título: Não foi possível abrir a fatura do Itaú · Texto: Nenhuma senha salva funcionou. Atualize a senha para tentar de novo. · Botão: Atualizar senha

**Fatura chegou, mas não foi lida** — Título: Não foi possível ler uma fatura do Nubank · Texto: Ela chegou por e-mail em 03/12/2026. Importe o arquivo para revisar os lançamentos. · Botão: Importar arquivo

**Servidor sem contato** — Título: A importação automática está parada · Texto: A última verificação foi em 02/12/2026, às 14h. Confira se o servidor está ligado. Você ainda pode importar arquivos. · Botão: Importar arquivo

**Verificar agora** — Botão: Verificar agora · Durante: Verificando o e-mail… · Sem novidade: Nenhuma fatura nova. · Com fatura: 1 fatura nova. Revisar fatura · Sem resposta: O servidor não respondeu. Confira se ele está ligado e tente de novo.

**Nada aguardando revisão (tela Importar)** — Texto: Nenhuma fatura aguardando revisão. As próximas aparecem aqui quando chegarem por e-mail.

### Design system: UaiUI

- Usar o pacote npm **`@uaiui/ds`** (versão conferida: 0.6.0). Ele traz tokens em CSS e JSON e o CSS de **três componentes: button, accordion e toast**. Não traz comportamento em JavaScript.
- **Os demais componentes são criados pelo Lucas no UaiUI**, e este projeto só os consome. Lista na tabela abaixo.
- **Se um componente ainda não existir no UaiUI, parar e avisar.** Não criar uma versão própria neste projeto.
- O UaiUI entrega o CSS; o comportamento (abrir, fechar, foco, teclado) é implementado neste app.
- O refinamento visual em alta fidelidade vem depois do MVP; a base de tokens já é a definitiva.
- **Material Design só como referência de comportamento no Android:** barra de navegação inferior, painel inferior, botão voltar do sistema, áreas de toque. Não usar bibliotecas do Material.
- **Não alterar o UaiUI a partir deste projeto.**

**Componentes que faltam no UaiUI**

| Prioridade | Componente | Já tem tokens? | Onde é usado |
|---|---|---|---|
| 1 · login e estrutura | Text field | Sim | Login, busca, senha do PDF |
| 1 | Navigation bar (celular) e sidebar (computador) | Não | Todas as telas |
| 1 | Card | Não | Todas as telas |
| 1 | List item | Não | Ajustes, lançamentos, histórico |
| 1 | Link | Não | Todas as telas |
| 2 · importação e revisão | Combobox | Sim | Escolher categoria, filtros |
| 2 | Checkbox | Sim | "Lembrar esta senha" |
| 2 | Tag | Sim | Recorrente, Parcela, Previsto, Sem categoria |
| 2 | Modal | Sim | Confirmar exclusão, substituir importação |
| 2 | Alert (aviso fixo na tela) | Não | Total não confere, servidor sem contato |
| 2 | File upload | Não | Importar |
| 2 | Spinner | Não | Lendo arquivo, verificando e-mail |
| 2 | Table | Não | Revisão no computador |
| 3 · painel e demais telas | Toggle button | Sim, sem medidas | Por fatura / Por compra |
| 3 | Toggle | Sim | Marcar como Recorrente |
| 3 | Chip | Sim | Filtros de Lançamentos |
| 3 | Bottom sheet | Não | Detalhe do lançamento no celular |
| 3 | Color picker (amostras) | Não | Cor da categoria |

**Ficam neste app**, montados com os tokens do UaiUI: gráficos e legendas, seletor de mês, estado vazio e seletor de ícone.

### Grid e medidas

- A interface é montada sobre um **grid de 4 × 4 px**.
- **A regra vale só para espaçamentos do layout:** margin, padding e gap entre elementos da tela são múltiplos de 4 (4, 8, 12, 16, 24 px…).
- **Exceções permitidas: 0, 1 e 2 px**, quando for preciso um espaçamento bem pequeno.
- **Componentes não seguem essa regra.** Altura, largura, raio, traço, fonte e espaçamento interno vêm do UaiUI, como estão.
- **Tamanho mínimo de fonte: 12 px**, só para textos secundários.
- Usar a **escala de tokens do UaiUI** (`size.scale-base` = 4 px, `size.scale-x2` = 8 px…), sem valores soltos no código.
- A escala do UaiUI pula de 24 para 44 px. Se o layout precisar de 32 ou 48 px, avisar o Lucas para criar o token, sem usar valor solto.
- **Os wireframes em `docs/wireframes/` não seguem essa regra** (foram feitos para validar estrutura, não medidas). Não copiar os valores em px deles; usar sempre a escala de tokens.

### Acessibilidade (requisitos)

- Áreas de toque de no mínimo 44 × 44 px.
- Estados nunca comunicados só por cor (ex.: "Sem categoria" com borda tracejada; linhas alternadas da tabela também têm divisória).
- Gráficos com descrição textual (`aria-label`) e dados acessíveis por lista ou tabela.
- "Parcela 3 de 10" por extenso, não "3/10".
- Contraste mínimo de 4,5:1 para texto.

---

## 10. Fora do MVP (estrutura já preparada)

| Item | Preparação exigida agora |
|---|---|
| Lançamentos manuais | Campo "origem" no lançamento; vínculo com importação opcional. Depois, só um formulário |
| Marcadores ("por quê") | Estrutura no banco, sem tela |
| Telas e gráficos de entradas | Entradas já importadas e guardadas com o tipo correto |
| Integração com o planejador financeiro | Dados de recorrentes e previstos disponíveis para projeção |
| Refinamento visual em alta fidelidade | UaiUI já usado no MVP; componentes centralizados |
| Importação automática de extratos | Serviço de e-mail separado do leitor, aceitando novas instituições e tipos |

---

## 11. Decisões em aberto

A resolver na entrevista do `/grill-with-docs`.

1. **Método de extração dos PDFs:** parser por banco (regras), LLM ou híbrido. **Recomendação:** parser por banco, que roda no navegador e no servidor sem enviar nada a terceiros. Usar um modelo remoto enviaria o conteúdo da fatura para fora e quebraria a premissa da seção 8.
2. **Formato dos extratos** (BB, Itaú, C6): confirmar se exportam OFX.
3. **Stack do front-end**, biblioteca de gráficos e hospedagem do PWA. Requisito: o leitor de arquivos é um **módulo independente da interface**, que roda no navegador e em Node.
4. **Valores fictícios na anonimização:** como fazer a soma dos lançamentos continuar batendo com o total no arquivo anonimizado, para testar também essa conferência.
5. **Permissões do usuário do serviço no Supabase:** detalhar as políticas (RLS) da seção 8.

---

## 12. Mapa de etapas, processo, modelo e esforço

O processo segue o fluxo principal das skills do Matt Pocock: `/grill-with-docs` → `/to-spec` → `/to-tickets` → `/implement` → `/code-review` → `/retro`. Ele substitui o plano com `opusplan`. Os tickets ficam no **GitHub Issues**, em repositório público (`bufunfa`).

| # | Etapa | Skill | Modelo · esforço |
|---|---|---|---|
| 1 | Wireframes, textos e especificação | — | Concluída |
| 2 | Preparar repositório e instalar skills | `/setup-matt-pocock-skills` | Sonnet · medium |
| 3 | Fechar decisões, gerar spec e tickets | `/grill-with-docs`, `/to-spec`, `/to-tickets` (mesma sessão) | Opus · high |
| 4 | Estrutura do app, Supabase e login | `/implement` | Sonnet · medium |
| 5 | Ferramenta de anonimização e, depois, leitores de PDF e extratos | `/implement` | Opus · high |
| 6 | Importação manual e revisão | `/implement` | Sonnet · medium |
| 7 | Importação automática (servidor) | `/implement` | Opus · medium |
| 8 | Painel, categorias e demais telas | `/implement` | Sonnet · medium |
| 9 | Ajustes finos e retrospectiva | `/implement`, `/retro` | Sonnet · low |

- **A ordem 5 → 6 → 7 é proposital:** o leitor precisa acertar o total antes de rodar sozinho no servidor.
- `/code-review` ao fim de cada ticket, em sessão nova, antes do merge.
- **Componentes do UaiUI:** a prioridade 1 é necessária na etapa 4, a 2 na etapa 6 e a 3 na etapa 8. As etapas 5 e 7 não dependem deles.
- Textos de interface: aplicar a skill `ux-microcopy`.
- **rtk** (resume a saída dos comandos para gastar menos tokens): instalar a partir da etapa 4 e avaliar o ganho com `rtk gain`.

Ao fim de cada etapa, avisar no formato:

> **Troca de etapa** · **Onde:** … · **Modelo e esforço:** … · **Por quê:** …
