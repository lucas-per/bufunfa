# Bufunfa — especificação do MVP

Nome do app na interface: **Bufunfa**.

Versão 10 · 29/12/2026 · Autor: Lucas

Documento de referência para o planejamento e a implementação. Reúne os requisitos e as decisões fechadas na fase de design. Wireframes de baixa fidelidade em `docs/wireframes/` (abrir os `.html` no navegador).

**O que mudou na versão 10:** dois temas da seção 11 foram decididos. O app só avisa quando está sem internet, e o tema claro ou escuro segue o sistema (seção 2).

**Na versão 9:** decisões tomadas na aprovação dos wireframes da primeira entrega:

- o nome na interface passa a ser Bufunfa;
- o cadastro do autenticador reserva pode ficar para depois (seção 2);
- sem internet, o app só avisa (seção 2);
- "Esqueci minha senha" fica para depois do MVP (seção 10);
- outras pessoas poderão hospedar a própria cópia: nada pessoal fixo no código, e cada registro tem um dono (seções 5 e 10);
- campos de senha permitem mostrar o que foi digitado, o que o Text field precisa aceitar (seção 9).

**O que mudou na versão 8:** lacunas encontradas ao escrever a spec da versão 1:

- o Detalhe da categoria é o último item da versão 1 e pode ser cortado sem afetar o resto (seção 12);
- a edição de categorias fica para a versão 2 (seções 4, 9, 11 e 12);
- a cópia diária pode gravar só o registro da própria execução (seções 2 e 8);
- revisão em fila, que pode ser pausada e continuada em outro aparelho, com a **área de espera já na versão 1** (seções 5, 6, 8, 9 e 12);
- categorização em grupo, por estabelecimento, e regras que já valem para as faturas ainda não salvas (seção 6);
- cinco pontos da entrevista que tinham ficado de fora: meses antes do início do histórico, correção de descrições nas regras, perguntas que impedem salvar, encerramento de Fontes na versão 2 e reembolso além do Pix (seções 5, 6 e 12).

**Na versão 7:** cinco esclarecimentos feitos antes do `/to-spec`:

- parcelas previstas e o valor inteiro da compra em "Por compra" (seções 5 e 6);
- gasto recorrente em dinheiro, já contado pelo saque (seções 5 e 6);
- dúvida sobre transferência entre contas do Lucas (seção 6);
- acesso do assistente de chat ao repositório (seções 2, 11 e 12);
- primeira entrega validada com fatura inventada (seção 12).

**Na versão 6:** decisões da entrevista do `/grill-with-docs`. As principais:

- tecnologia, publicação e login (seção 2);
- formatos por banco (seção 3);
- Instituição separada de Fonte, e novos tipos de lançamento (seção 5);
- regras de contagem, com **"Por compra" como visão padrão** do Painel (seção 6);
- área de espera, permissões do serviço e regras da anonimização, cujos arquivos **não vão mais para o repositório** (seção 8);
- componentes provisórios (seção 9);
- temas para decidir nos tickets (seção 11);
- entrega em quatro versões (seção 12).

Os termos do projeto estão em `GLOSSARY.md`.

**Na versão 5:** a anonimização e o teste com faturas reais passam a rodar no servidor doméstico, em uma página acessível também pelo celular (seção 8).

**Na versão 4:** ambientes separados (seção 2) e ferramenta de anonimização de faturas (seção 8).

**Na versão 3:** verificação do e-mail 1 vez por dia, mais o botão "Verificar agora" (seção 8); grid de 4 px só para espaçamentos (seção 9); componentes criados no UaiUI, e não neste projeto (seção 9); e-mails mantidos na caixa exclusiva; wireframes 4c e 5b.

**Desde a versão 2:** importação automática por e-mail no MVP (seção 8), UaiUI como base visual e processo com as skills do Matt Pocock (seção 12).

Todas as propostas das versões anteriores foram validadas pelo Lucas.

---

## 0. Regras de trabalho

1. **Nenhum código sem autorização explícita do Lucas.** Cada ticket só começa depois que ele autorizar aquele ticket.
2. **Trabalho em etapas curtas**, com validação a cada passo. Nada de sessões autônomas longas.
3. **Um ticket por sessão, em branch própria, com PR.** O agente nunca faz commit na `main`, merge nem aprovação de publicação. Quem faz isso é o Lucas.
4. **Avisar trocas de modelo e esforço** ao fim de cada etapa, conforme o mapa da seção 12.
5. Em caso de dúvida sobre requisito, **perguntar antes de assumir**.
6. **Este documento é a fonte da verdade.** Specs e tickets no GitHub derivam dele. Se uma decisão mudar, atualizar este arquivo primeiro.
7. **Nenhum dado real no repositório:** faturas, extratos, senhas, credenciais e detalhes da infraestrutura pessoal ficam fora do Git. **O repositório é público, e isso inclui issues, PRs, comentários e histórico de commits.** O contexto privado fica em `local/contexto-privado.md`, ignorado pelo Git.
8. **Código de tela só começa com o wireframe aprovado** da etapa em `docs/wireframes/` (seção 12).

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
| Leitura dos arquivos | **Só em equipamentos do Lucas:** no navegador (importação manual) ou no servidor doméstico (importação automática). O arquivo original não é enviado ao Supabase nem a serviços externos; só os lançamentos extraídos vão para o Supabase, inclusive os que ainda estão em revisão |
| Servidor doméstico | Linux com Docker Compose. Roda o serviço de importação automática (seção 8) |
| Login | Conta única do Lucas, com e-mail, senha e código de autenticador (ver "Login e sessão") |
| Design system | **UaiUI** (`@uaiui/ds`), desde o MVP. Material Design só como referência de comportamento no Android (seção 9) |

### Tecnologia

| Item | Decisão | Motivo |
|---|---|---|
| Linguagem | **TypeScript** no app, no leitor e no servidor | Permite um só leitor nos dois lugares |
| Interface | **React** | Mais documentação e bibliotecas de comportamento acessível |
| Comportamento dos componentes | **Base UI** (`@base-ui/react`), sem visual próprio | Mantém os atributos ARIA no elemento visível, como o UaiUI já usa |
| Tema claro e escuro | Segue o sistema, **sem botão para trocar** | O UaiUI já traz os dois temas |
| Gráficos | Desenhados no próprio app, com os tokens do UaiUI | São poucos e simples: barras e uma linha de média |
| Leitor de arquivos | **Módulo independente da interface**, que roda no navegador e em Node | Usado no app, no servidor e na ferramenta de anonimização |
| Hospedagem | **Cloudflare Workers** (arquivos estáticos), em um subdomínio do Lucas | O endereço é público, mas os dados ficam atrás do login |

### Ambientes

| Ambiente | Para quê | Faturas reais? | Banco |
|---|---|---|---|
| VM na nuvem | Desenvolvimento, com agentes de código, e prévias | **Nunca** | Teste |
| Servidor doméstico | Importação automática, anonimização, teste dos leitores com arquivos reais e cópia diária | Sim, só em memória | Real |
| App publicado | Uso do dia a dia | Lidas só no navegador | Real |

O código circula pelo GitHub. As faturas reais, não.

**Dois projetos no Supabase:**

- **Real:** usado só pelo app publicado e pelo servidor doméstico. Os agentes não recebem nenhuma credencial dele.
- **Teste:** usado pela VM e pelas prévias, só com dados inventados. Pode ser apagado e recriado.
- Cada mudança na estrutura do banco é aplicada primeiro no Teste e, depois do merge e da aprovação, no Real.
- O plano gratuito permite 2 projetos ativos, pausa os que têm pouca atividade e não faz backup.

### Login e sessão

- E-mail, senha e código de 6 dígitos de um autenticador, pedido ao entrar em cada aparelho.
- **O banco exige o código**, não só a tela: a conta do Lucas com senha e sem código não lê nem grava nada.
- O app pede o cadastro de **dois autenticadores**, um deles de reserva e, de preferência, fora do celular. Os códigos de recuperação do Supabase para apps ainda constam como experimentais; não depender deles.
- No primeiro acesso, o reserva **pode ficar para depois**. O Painel mostra um aviso fixo até ele ser cadastrado. O teste de recuperação continua exigindo os dois.
- **Sem internet, o app só avisa.** Nenhum gasto fica guardado no aparelho para consulta.
- Até existir "Esqueci minha senha" (seção 10), o ticket do login propõe e testa como recuperar uma senha esquecida.
- O cadastro de novas contas fica desligado.
- A sessão dura até o Lucas sair, em cada aparelho. Prazo automático só existe no plano pago.
- Ajustes › Conta permite **"Sair dos outros aparelhos"**, trocar a senha e remover um autenticador. Um aparelho desconectado assim ainda pode ter acesso por até 1 hora, a validade padrão da autorização já emitida.
- **Teste de recuperação, antes de importar dados reais:** sair, entrar só com o autenticador reserva, remover o principal e cadastrá-lo de novo.
- A conta do painel do Supabase é outra: precisa de verificação em duas etapas e dos códigos de recuperação guardados.

### Publicação

1. Depois do merge, o GitHub roda os testes e **espera a aprovação do Lucas**.
2. Com a aprovação, atualiza o banco Real e, se der certo, publica o app. Se o banco falhar, o app anterior continua no ar.

- **A Cloudflare não publica a partir do Git.** A publicação acontece só por esse fluxo.
- As credenciais de produção ficam em um **ambiente do GitHub restrito à `main`**, com aprovação obrigatória do Lucas. A opção que impede aprovar a própria publicação fica desligada; a que permite ao administrador pular as regras também.
- A `main` exige PR e bloqueia push forçado. O merge é só do Lucas, por regra escrita no `AGENTS.md`.
- **Acesso dos agentes ao GitHub:** token restrito aos repositórios necessários, com o mínimo para enviar código, issues e PRs. Sem administração, publicações, fluxos, ambientes ou segredos. O Lucas aplica as mudanças nos fluxos. Nenhuma outra credencial dele com acesso ao `bufunfa` fica na VM.
- **Acesso do assistente de chat:** o assistente que o Lucas usa fora da VM também grava no repositório, com o autor "Claude" e a autorização dele. Esse acesso não passa pelo token dos agentes. O primeiro ticket confere o que ele permite.
- Mudança no banco que apaga dados recebe aviso destacado na PR. Antes de aprovar, conferir a data da última cópia diária.
- **Servidor doméstico:** atualizado pelo Lucas, com um único comando. O app mostra a versão do serviço e avisa quando estiver desatualizada.

### Prévia no celular

- A VM serve a versão da PR em um endereço que só abre nos aparelhos da **rede privada** (VPN), com o banco Teste e conexão segura, para permitir instalar o app.
- Mostra uma PR por vez, enquanto a VM estiver ligada. Não há prévias na Cloudflare.
- **A VM não pode alcançar o servidor doméstico.** O primeiro ticket confere e fecha esse caminho.
- O nome da máquina aparece em registros públicos de certificados; usar um nome neutro.

### Cópia diária

- O servidor doméstico baixa uma cópia dos dados **1 vez por dia** e guarda as últimas **30**.
- Usa um acesso **só de leitura aos dados**, em um serviço separado da importação. **A única gravação permitida é o registro da própria execução:** quando rodou e se deu certo. É por ele que o app sabe se a cópia falhou.
- **Não inclui as senhas de PDF.** Em caso de perda, elas são cadastradas de novo.
- Se a cópia falhar por mais de **48 horas**, o app avisa.
- O ticket só termina depois de um **teste de restauração** com dados fictícios.
- Ela restaura o banco inteiro. **Não apresentar como forma de recuperar uma importação.**

---

## 3. Fontes de dados

| Instituição | Tipo | Formato | Plano B e observações |
|---|---|---|---|
| Nubank | Fatura de cartão | PDF, chega por e-mail | CSV. Maior volume de gastos |
| C6 | Fatura de cartão | PDF, chega por e-mail | CSV |
| Itaú | Fatura de cartão | PDF, chega por e-mail | Excel. Compras de supermercado |
| Banco do Brasil | Extrato | OFX | |
| C6 | Extrato | OFX | O app do banco envia o arquivo por e-mail |
| Itaú | Extrato | PDF | Único formato visto no app do banco. Se o site oferecer OFX, preferir |
| Nubank | Extrato | Sem importação | Fora do MVP, por decisão do Lucas |
| MercadoPago | — | Sem importação | Gasto único e fixo → cadastrado como Recorrente que gera lançamento |
| PicPay | — | Sem importação | Gasto único e fixo → idem |

As **faturas** entram pela importação automática; os **extratos** continuam manuais no MVP. A importação manual serve de plano B para as faturas.

O leitor do plano B só é criado se o PDF daquele banco não funcionar bem.

**Requisito:** o app identifica sozinho **instituição, tipo (fatura ou extrato), Fonte e período** pelo conteúdo do arquivo.

### Leitor

- **Um leitor por banco, com regras fixas.** Sem IA, remota ou local (`docs/adr/0001-leitor-por-regras.md`).
- **Nunca adivinha.** Uma linha que parece lançamento e não foi entendida gera aviso, em vez de ser ignorada.
- Informa se a data de uma parcela é a **original da compra** ou a **da cobrança**, para o app não tratar uma como a outra.
- Linhas de saldo e lançamentos futuros ou agendados não são importados.

### Histórico inicial

- Cerca de **6 meses, em duas etapas:** primeiro as 3 faturas mais recentes de cada cartão, para criar as regras de categoria; depois as anteriores. Meses mais antigos podem entrar depois, em qualquer ordem.
- Dá para enviar várias faturas de uma vez e revisá-las **em fila**, parando e retomando depois (ver "Revisão em fila", seção 6).
- Fatura antiga com visual diferente não ganha leitor próprio. O histórico daquela Fonte começa na primeira que funcionar.
- Bancos antigos não ganham leitor no MVP. São cadastrados como Fonte **"Sem importação"**, com nome e mês de encerramento (ver "Mês parcial e incompleto", seção 6).

---

## 4. Categorias

Dez categorias iniciais, já cadastradas no primeiro uso. A edição, em Ajustes, entra na versão 2:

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
| **Instituição** | Nome, senhas de PDF (opcional) | Agrupar Fontes e abrir PDFs protegidos |
| **Fonte** | Instituição, tipo (cartão ou conta), 4 últimos dígitos, dia de vencimento, dia esperado da fatura (opcional), início e encerramento do acompanhamento, com ou sem importação | Aplicar duplicidade, vencimento, avisos e cobertura do mês ao cartão ou à conta certa |
| **Importação** | Fonte, tipo, período, total informado, total lido, data, **canal** (manual ou e-mail), **situação** (aguardando revisão, concluída ou com falha) | Validar total, detectar duplicidade, substituir, excluir, revisar o que chegou sozinho |
| **Lançamento** | Ver abaixo | Dado central dos gráficos |
| **Compra parcelada** | Parcelas conhecidas, quantidade, data original ou mês estimado | Contar a compra uma única vez |
| **Categoria** | Nome, cor, ícone, ordem | As 10 categorias |
| **Regra** | Estabelecimento (ou quem recebeu o pagamento) → categoria | Categorização automática |
| **Recorrente** | Nome, valor, dia, categoria, Fonte, comportamento, valor fixo ou variável, periodicidade, encerramento | Gastos que se repetem |

**Cada registro tem um dono** (o usuário autenticado), e as regras de acesso do banco só liberam o registro ao dono, com o segundo fator. Hoje há um usuário só.

### Instituição e Fonte

- Uma Instituição (C6) tem uma ou mais Fontes (cartão C6, conta C6). Na interface, as Fontes aparecem como **"Cartões e contas"**, em uma lista única agrupada por instituição.
- Cartão virtual e adicional que vêm na mesma fatura pertencem à mesma Fonte. O final usado fica anotado em cada lançamento.
- Final desconhecido vira pergunta na revisão, que precisa de resposta antes de salvar: é uma Fonte nova ou **"É o mesmo cartão com número novo"**. O app não cria Fonte sozinho. Cartão substituído continua sendo a mesma Fonte, com o histórico e as parcelas.
- O Lucas define quais Fontes são acompanhadas e pode encerrar uma a partir de um mês (versão 2). O histórico continua nos gráficos.

### Lançamento

- **Descrição original** do banco, **nunca alterada** (pode haver um nome de exibição separado).
- Valor, **data da compra** e **mês da fatura** (as duas datas sempre guardadas).
- **Tipo:** ver a tabela abaixo.
- **Origem:** importação, recorrente ou manual (manual sem tela no MVP; ver seção 10).
- **Status:** real ou previsto.
- Categoria, vínculo com Recorrente, Compra parcelada e posição (ex.: 3 de 10), vínculo com o gasto de origem (estorno e reembolso), vínculo opcional com Importação.
- **Marcadores** (camada "por quê", ex.: "saída", "trabalho"): previstos no banco, **sem tela no MVP**.

| Tipo | O que é | Entra no total do mês? |
|---|---|---|
| **Gasto** | Compra, Pix, TED, boleto ou débito automático para terceiros, saque | Sim |
| **Estorno** | Devolução de uma compra | Sim, como gasto negativo na categoria da compra |
| **Reembolso** | Dinheiro recebido que cobre parte ou todo um gasto: Pix de alguém, ou devolução de empresa ou plano de saúde | Sim, como gasto negativo na categoria do gasto |
| **Tarifas e créditos** | Tarifas, juros, multa, IOF, anuidade, cashback, descontos e ajustes do banco | Sim, em linha própria, fora das categorias |
| **Entrada** | Salário, Pix recebido, depósito, rendimento | Não |
| **Pagamento de fatura** | Quitação total ou parcial do cartão | Não |
| **Transferência** | Entre contas do Lucas, incluindo aplicar e resgatar investimento | Não |
| **Empréstimo recebido** | Dinheiro emprestado; não é renda | Não |

**O que pode ser mudado em um lançamento salvo:** nome de exibição, categoria, tipo, marcação de recorrente e ligações de parcela, estorno e reembolso. **O que não pode:** descrição original, valor, data, Fonte e importação de origem. Se valor ou data estiverem errados, corrige-se o leitor e importa-se de novo.

### Recorrente: dois comportamentos

| Comportamento | Quando usar | O que o app faz |
|---|---|---|
| **Gera o lançamento** | Gasto que não aparece em nenhum arquivo importado (MercadoPago, PicPay) | Cria o lançamento real todo mês |
| **Prevê e confere** | Gasto que aparece em fatura ou extrato (luz, internet) | Cria um lançamento **previsto**, substituído pelo real na importação. Se o real não aparecer, gera **alerta de pendência** |

Qualquer lançamento ligado a um Recorrente aparece com a etiqueta "Recorrente".

| Tema | Regra |
|---|---|
| Valor previsto | Escolhido por recorrente, com sugestão do app. **Fixo:** repete o último valor. **Variável:** média dos últimos 3 |
| Periodicidade | Mensal ou anual. O anual aparece em Próximos meses só no mês esperado |
| Mais de um no mesmo estabelecimento | Permitido, diferenciado por nome e valor |
| Previsto encontra o real | Mesmo estabelecimento e valor mais próximo, um real por previsto em cada período. Se dois servirem igualmente, a revisão pergunta, sem impedir salvar |
| Valor bem diferente | Acima de 30%, a revisão avisa, sem impedir salvar. O limite é um padrão inicial, sem tela para configurar |
| O real não veio | Avisa só quando a fatura ou o extrato daquele mês já foi importado |
| Fim ou reajuste | Encerra ou muda o valor a partir de um mês. O histórico fica |
| Gera o lançamento | Entra no dia marcado, sem revisão. **Se a mesma cobrança vier em um arquivo, vale a importada, contada uma vez só.** O app avisa e sugere mudar para "Prevê e confere" |

**Gasto recorrente em dinheiro** não usa "Gera o lançamento": o saque já conta como gasto, e os dois juntos somariam duas vezes.

**Um previsto nunca soma por conta própria no total do mês.** Aparece em Próximos meses e, com a etiqueta "Previsto", em Lançamentos. Em "Por compra", o que soma é o valor da Compra parcelada, uma única vez, no mês da compra, mesmo que parte das parcelas ainda seja prevista. Exemplo: uma compra de R$ 1.000 em 10x soma R$ 1.000 no mês da compra e nada nos meses seguintes.

### Parcelas

Parcelas futuras nascem como **previstas**. Quando a fatura daquele mês é importada, a parcela real substitui a prevista, sem duplicar.

**O app junta sozinho** as parcelas de uma mesma compra quando coincidem: Fonte, estabelecimento, número de parcelas, data original (ou mês estimado) e valor, com poucos centavos de diferença, **e** a posição ainda não existe naquela compra. A ordem de importação não importa.

- **Sem data original:** o mês é estimado pela posição. Parcela 5 de 10 indica quatro meses antes.
- **Valor da compra:** soma das parcelas. As desconhecidas repetem o valor da conhecida mais próxima, e o total se ajusta quando a real chega.
- Duas linhas idênticas na mesma fatura são duas compras.

**Na dúvida, a revisão pergunta, e é preciso responder antes de salvar:**

| Situação | Pergunta |
|---|---|
| A parcela combina com duas compras iguais | De qual compra ela é? Inclui **"Não sei"**, que a trata como compra separada |
| A mesma posição aparece de novo em outra fatura | É outra compra ou uma cobrança repetida? |
| Quase tudo coincide, mas o valor ou a data não | É a mesma compra? |

- **Parcela esperada que não veio** é só um aviso (antecipada, cancelada ou ainda será cobrada?) e não impede salvar. Só vale quando a fatura daquele mês foi importada.
- **Antecipação:** as previstas saem de Próximos meses, e o total passa a ser o que foi pago, já com desconto.
- Depois de salvar, dá para **juntar ou separar** parcelas, e os totais se recalculam.

---

## 6. Regras de negócio críticas

1. **Conferência do total:** a soma dos lançamentos lidos é comparada ao total informado na fatura. Se não bater, avisar e permitir **"Salvar mesmo assim"** (pode haver ajuste legítimo do banco). O saldo anterior não pago entra na conferência, mas nunca como gasto.
2. **Duplicidade de fatura:** mesma Fonte + período = fatura já importada. Opções: ver lançamentos ou **substituir importação** (fatura reemitida).
3. **Contagem dupla:** pagamento de fatura e transferências entre contas próprias são reconhecidos e marcados com o tipo correspondente, **fora dos totais**.
4. **Regras automáticas:** categorizar um estabelecimento novo aplica a escolha a todos os lançamentos dele e **cria a regra** (com opção de desfazer).
5. **Sugestão de recorrente:** mesmo estabelecimento com valor parecido em meses seguidos → sugerir marcar como Recorrente.
6. **Salvar com pendências:** a revisão permite salvar com lançamentos sem categoria. Dúvida sobre parcela, tipo de crédito ou débito, lançamento repetido, valores iguais saindo e entrando em contas do Lucas, Fonte desconhecida ou duas faturas no mesmo mês precisa de resposta antes.
7. **Toda importação passa por revisão:** o que foi enviado à mão ou chegou por e-mail fica na área de espera e **não entra nos gráficos** até o Lucas salvar.
8. **Mesma fatura por dois caminhos:** se a fatura já foi importada à mão, a que chega por e-mail cai na regra de duplicidade (item 2), sem somar duas vezes.
9. **Mesmo e-mail nunca é importado duas vezes**, ainda que o serviço reinicie no meio do processo ou que a fatura tenha sido salva, descartada ou excluída.

### Revisão em fila

- Dá para enviar **várias faturas de uma vez**. Cada uma é lida no aparelho e entra na fila "Aguardando revisão".
- A revisão em andamento fica na **área de espera** do Supabase: lançamentos lidos, avisos, respostas e escolhas. **Nunca o PDF nem a senha.**
- **Cada escolha é gravada na hora.** Dá para parar, sair e continuar depois, no mesmo aparelho ou em outro, sem perder nada. Se uma escolha não puder ser gravada, como sem conexão, o app avisa.
- Só entra na fila a fatura que já foi lida. Se faltar a senha e o Lucas sair, ele escolhe o arquivo de novo, porque o PDF não é guardado.
- Se a fatura enviada já estiver na fila, o app abre a revisão que existe, sem criar outra.
- As faturas são salvas uma a uma. As dúvidas são conferidas com o que já está salvo ao abrir a revisão e de novo ao salvar. Se surgir uma nova, o app pergunta antes.
- **Descartar** pede confirmação. Sair, não.

**A mesma revisão em dois aparelhos**

- Cada revisão tem um **número de versão**, que muda a cada gravação. O banco só aceita uma mudança feita sobre a versão mais recente. Vale para escolher, salvar e descartar.
- Se a revisão mudou em outro aparelho, a mudança **não é gravada**. O app avisa, carrega a versão atual e mostra qual escolha ficou de fora, para o Lucas decidir se a refaz.
- Se ela já foi salva ou descartada no outro aparelho, o app diz isso e volta para a fila.
- Como cada escolha é gravada na hora, só a última pode precisar ser refeita.

### Visões "Por compra" e "Por fatura"

**"Por compra" é a visão padrão do Painel**, para dar consciência das compras feitas em cada mês. A alternância continua disponível.

| Caso | Por compra | Por fatura |
|---|---|---|
| Compra no cartão | Mês da compra | Mês da fatura |
| Compra parcelada | Valor inteiro no mês da compra, uma única vez | Uma parcela em cada fatura |
| Lançamento de extrato | Mês do lançamento | Mês do lançamento |
| Estorno ou reembolso ligado a um gasto | Mês do gasto | Mês em que o crédito veio |
| Estorno ou reembolso sem ligação | Mês do crédito | Mês em que o crédito veio |

- **Mês da fatura = mês do vencimento habitual.** Se o vencimento muda por fim de semana ou feriado, vale o mês da data habitual mais próxima: com vencimento no dia 31, a fatura adiada para 2 de novembro é a de outubro. Se um cartão ficar com duas faturas no mesmo mês, o app pergunta antes de salvar e permite **ajustar o mês de referência** de qualquer uma das duas, ou manter ambas no mesmo mês. O ajuste muda só o mês em "Por fatura"; as datas das compras não mudam.
- **Próximos meses** não muda com a alternância.
- O Painel abre no **mês anterior**.

### Mês parcial e incompleto

Um mês está completo quando todas as Fontes acompanhadas por importação cobrem do primeiro ao último dia. Vale nas duas visões. Fonte que só tem Recorrente que gera lançamento (MercadoPago, PicPay) não entra nessa conta, e Fonte encerrada só conta até o mês do encerramento.

**Antes do início do histórico:** os meses anteriores à primeira fatura importada de uma Fonte não contam como parciais por causa dela. Também não são completos: ficam fora da média e da comparação. Se um desses meses tiver algum valor, como o de uma compra parcelada antiga, o app explica que o histórico começa depois. Importar uma fatura mais antiga recua o início. O mês coberto só em parte pela primeira fatura continua Parcial.

| Etiqueta | Quando | Ação |
|---|---|---|
| **Parcial** | Ainda falta importar algo, incluindo o mês atual | Importar ou marcar **"Não houve fatura"** |
| **Incompleto** | Falta uma Fonte "Sem importação" | Nenhuma, é só informação |

- Total do mês: mostra a etiqueta e o que falta. "Faltam compras do Nubank a partir de 27/11" só quando a fatura informar o fechamento; sem isso, diz apenas qual fatura falta.
- Variação: sem percentual, com explicação.
- Evolução mensal: barra com contorno tracejado, também descrita para leitores de tela.
- Média de 6 meses: usa só meses completos e informa quantos entraram.
- **Sem nenhum mês completo**, a média e a comparação explicam o motivo, em vez de mostrar zero.
- Na versão 1, um aviso fixo informa que os números são só do Nubank.

### Estorno

- Ligado sozinho quando estabelecimento e valor coincidem com **uma só** compra. Com mais de uma possível ou valor parcial, a revisão **sugere**, sem impedir salvar.
- Sem compra identificada, segue a regra do estabelecimento. Sem regra, fica sem categoria.
- Categoria negativa aparece sem barra, com o valor escrito. Não entra em percentuais nem proporções, mas continua no total.
- **Compra parcelada devolvida de uma vez, com parcelas ainda cobradas:** por fatura, o crédito entra no mês dele e as parcelas seguem; por compra, o mês da compra fica em zero; Próximos meses mantém as parcelas.
- Vale igual para cartão e conta.

### Reembolso

- Vale para Pix de alguém e para dinheiro devolvido por empresa ou plano de saúde, por Pix, TED ou depósito.
- Marcado pelo Lucas: o dinheiro recebido é entrada até ele dizer o contrário. **Nunca trava a revisão.**
- Cada recebimento cobre um gasto; um gasto pode ter vários. O que passar do valor do gasto conta como entrada.
- Sem gasto ligado, escolhe-se a categoria. A ligação pode ser desfeita.

### Tarifas e créditos

- Aparece em linha própria, no fim de "Por categoria", **sempre que houver lançamentos**, mesmo com soma zero, e permite ver o detalhe.
- **Exceções, que seguem a categoria da compra** quando a fatura disser qual é: desconto de uma compra e IOF de compra internacional.
- **Rotativo e parcelamento de fatura:** o principal nunca conta como gasto. Só juros, multa, IOF e encargos.
- Só é pagamento de fatura a linha que o banco identifica assim. **Crédito não reconhecido vira pergunta:** pagamento, estorno ou tarifas e créditos?

### Extratos

| O que aparece | Tratamento |
|---|---|
| Tarifa de conta, pacote de serviços, juros do cheque especial, multa, IOF | Tarifas e créditos |
| Tarifa devolvida, cashback creditado na conta | Tarifas e créditos, negativo |
| Compra no débito ou Pix devolvidos | Estorno |
| Pix, TED, boleto e débito automático para terceiros | Gasto |
| Saque em dinheiro | Gasto, sem categoria até o Lucas escolher. O que for pago com esse dinheiro não é lançado de novo |
| Salário, Pix recebido, depósito, rendimento | Entrada |
| Aplicação ou resgate de investimento | Transferência |
| Pix ou TED entre contas do Lucas | Transferência, nos dois extratos |
| Pagamento da fatura, inteira ou parcelada | Pagamento de fatura |
| Empréstimo recebido | Fora dos totais; não é renda |
| Parcela de empréstimo ou financiamento | O Lucas escolhe na revisão como contar, sem cálculo automático |
| Crédito ou débito não reconhecido | Pergunta na revisão, antes de salvar |

- **Transferência entre contas próprias:** automática depois que o Lucas confirma aquele destinatário uma vez. Cobre também contas não importadas. Sem essa confirmação:
  - **Valor igual saindo de um extrato e entrando em outro em até 2 dias úteis:** vira pergunta, e **é preciso responder antes de salvar**. As respostas incluem que **não é transferência**; nesse caso, cada lançamento segue o tratamento normal da tabela acima.
  - **Destinatário novo:** aparece em "Precisam de categoria", com a opção "É uma conta minha", **sem impedir salvar**.
- **Pagamento de cartão não cadastrado:** a revisão avisa e oferece "Contar como gasto". Se o cartão é cadastrado e só falta a fatura, o aviso é para importá-la.
- **Sobreposição:** a duplicidade é conferida **lançamento por lançamento, dentro da mesma conta**. No OFX, pelo código do lançamento, conferindo data e valor. No PDF, por data, valor, descrição e quantidade. Na dúvida, pergunta.
- A revisão mostra quantos são novos e quantos já existiam, permite ver os pulados e incluir um deles.
- **Conferência:** saldo inicial mais movimentações deve dar o saldo final, com o arquivo inteiro, **antes** de pular os repetidos. Sem saldos, a revisão diz que não foi possível conferir.

### Categorização

- **Alcance:** o seletor de categoria traz uma caixa **marcada por padrão**, com o nome do estabelecimento e a quantidade de lançamentos afetados. Marcada, vale para todos, inclusive meses passados, e atualiza a regra. Desmarcada, vale só para aquele.
- O que foi marcado como "só este" **nunca é alterado por uma regra**.
- **Em grupo, na revisão:** "Precisam de categoria" junta os lançamentos por estabelecimento, com quantidade e soma, e uma escolha vale para o grupo. Dá para abrir o grupo e mudar um só. Com a caixa de alcance desmarcada, a escolha vale só para aquele grupo, naquela fatura, e conta como "só este". Estabelecimentos marcados como "Perguntar sempre" e pagamentos sem o nome de quem recebeu aparecem um a um.
- **Regra criada em uma revisão vale na hora**, inclusive para as outras faturas ainda não salvas, sem mudar o que foi escolhido à mão nelas. Se aquela revisão for descartada, a regra continua valendo.
- **Desfazer** restaura as categorias e a regra anterior. Aparece no aviso após salvar e fica na regra, em Ajustes › Regras, até a próxima mudança dela.
- **"Perguntar sempre":** para lojas que vendem de tudo. Não ganha regra, a caixa de alcance não aparece e o lançamento vem sempre em "Precisam de categoria".
- **Reconhecimento do estabelecimento:** ignora parcela, códigos e cidade. Prefixo de intermediador de pagamento não conta como nome. Ajustes › Regras mostra as descrições que cada regra pegou e permite **corrigir** uma que tenha entrado por engano. A correção atualiza os lançamentos daquela descrição, menos os marcados como "só este".
- **Duas regras possíveis:** vale a mais específica ("Uber Eats" ganha de "Uber").
- **Pix, boleto e transferência:** a regra considera quem recebeu, não o texto do tipo de pagamento. Sem esse nome, não cria regra.

### Substituir, excluir e descartar

| Ação | O que acontece |
|---|---|
| **Substituir importação** | O que coincide mantém categoria, nome e ligações. A revisão mostra o que entrou, mudou e sumiu, antes de salvar |
| **Excluir importação** | Definitiva. A confirmação diz quantos lançamentos saem, quantos têm ajustes do Lucas e quais ligações são afetadas. Parcelas e recorrentes voltam a previsto; o recebimento ligado como reembolso volta a ser entrada |
| **Descartar fatura** | Tira da área de espera uma fatura ainda não salva, enviada à mão ou recebida por e-mail. Pede confirmação |

- Cada ação é única: acontece inteira ou não acontece. O mesmo vale para salvar uma revisão.
- As regras de categoria continuam valendo.
- Depois de excluir ou descartar, dá para importar o mesmo arquivo à mão, mas o serviço não o traz de volta do e-mail.

### Casos que os testes precisam cobrir

- Parcelas importadas fora de ordem, com centavos de diferença, sem data original, e compras idênticas no mesmo dia e lugar.
- Estorno total, parcial e de compra parcelada com parcelas ainda cobradas; antecipação de parcelas.
- Vencimento que muda de mês; mês parcial e incompleto; nenhum mês completo.
- Duas faturas no mesmo mês, com o mês de referência ajustado e com as duas mantidas; Fonte desconhecida impede salvar até a resposta.
- Meses antes da primeira fatura, com e sem valor, e início que recua ao importar uma fatura mais antiga.
- Descrição corrigida em uma regra, sem mudar o que foi marcado como "só este".
- Extratos sobrepostos; dois lançamentos iguais no mesmo dia.
- Recorrente que gera lançamento e também aparece em um arquivo.
- Compra com parcelas reais e previstas, somada uma única vez em "Por compra".
- Valores iguais entre contas do Lucas, com a resposta de que é e de que não é transferência.
- Revisão interrompida e continuada em outro aparelho, com todas as escolhas; fila com várias faturas, salvas em qualquer ordem.
- Mesma revisão mudada, salva ou descartada em dois aparelhos: nada é sobrescrito, e a escolha que ficou de fora aparece.
- Fatura na fila fora dos totais; nenhum PDF nem senha na área de espera.
- Categoria escolhida em grupo; regra nova aplicada às faturas da fila, sem mudar o que foi escolhido à mão.
- Falha no meio de salvar, substituir ou excluir, sem deixar nada pela metade.

---

## 7. Senhas de PDF

- Senhas cadastradas por instituição em **Ajustes › Instituições e senhas**.
- **Sincronizadas pelo Supabase**, protegidas pelo login e pelas políticas de acesso (RLS). A forma de armazenamento está em `local/contexto-privado.md`.
- Ao abrir um PDF protegido, o app **testa as senhas salvas, uma a uma**, até uma abrir. Não tenta adivinhar o emissor antes.
- As senhas ficam na Instituição e valem para todas as Fontes dela.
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
5. O serviço grava a importação na **área de espera** do Supabase, como **"aguardando revisão"**.
6. O app avisa, o Lucas revisa e salva. Só então os lançamentos passam para a área definitiva.

### Requisitos

| Tema | Requisito |
|---|---|
| Acesso ao e-mail | IMAP com **senha de app** da conta exclusiva. O serviço nunca tem acesso ao Gmail principal |
| Acesso ao Supabase | **Usuário próprio do serviço**, com o mínimo de permissões (ver "Área de espera e permissões"). **Nunca usar a chave de administrador (`service_role`)** |
| Credenciais | Só no servidor, em arquivo de ambiente fora do Git |
| Rede | O serviço de importação só faz conexões de saída. **Nenhuma porta aberta** para a internet |
| Arquivo | PDF processado em memória, sem cópia em disco. Nenhum dado de fatura ou senha nos logs |
| Segurança | Aceitar só PDFs de **remetentes permitidos** e com limite de tamanho. Tratar todo anexo como não confiável; contêiner sem usuário root |
| Categorização | Regras automáticas aplicadas no app, na revisão, para o serviço não precisar ler esses dados |
| Hospedagem | Docker Compose, em pasta própria, com reinício automático |

### Área de espera e permissões

Tudo o que ainda não foi salvo fica em uma **área separada** dos lançamentos salvos (`docs/adr/0002-area-de-espera.md`). Ela existe desde a versão 1, para a revisão das faturas enviadas à mão. O serviço e as permissões da tabela abaixo entram na versão 4.

| Dado | O serviço pode |
|---|---|
| Instituições, Fontes e senhas de PDF | Só ler |
| Área de espera | Criar; ler só a situação das faturas que ele criou. Não lê as escolhas do Lucas nem as faturas enviadas à mão |
| Verificações e falhas | Criar e atualizar as próprias |
| Pedidos de "Verificar agora" | Ler e atualizar a situação |
| Lançamentos salvos, categorias, regras e recorrentes | **Nada** |

- Passar para a área definitiva é **uma operação única**: ou tudo é salvo, ou nada.
- Depois de salvar ou descartar, os lançamentos saem da área de espera. Fica um **registro mínimo** (identificador do e-mail ou do arquivo e a situação), para o serviço não importar de novo.
- O serviço entra com conta própria, sem código de autenticador. Isso não amplia o que ele pode fazer: o banco verifica quem pede.
- **Testes de permissão** tentam fazer o proibido e precisam falhar. Cobrem também o que o serviço pode fazer só nos próprios registros, a conta do Lucas sem o código, o cadastro de autenticador só com a senha e o acesso da cópia diária, que não pode ler as senhas de PDF nem gravar nada além do registro da própria execução.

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
3. Ela troca nomes, estabelecimentos, valores, datas, números de cartão e conta, CPF e endereços por dados fictícios, e remove linha digitável, código de barras, QR code e código Pix.
4. O resultado é um arquivo de texto estruturado, não um PDF, para não carregar metadados nem conteúdo oculto.
5. A página mostra o resultado para conferência. **Só depois de aprovar, o Lucas baixa o arquivo e o envia à VM, na pasta `local/`, ignorada pelo Git.** A ferramenta não envia nada sozinha.
6. **O arquivo anonimizado nunca vai para o repositório.** Os testes versionados usam exemplos totalmente inventados, com a mesma estrutura.

**Testar leitura** (quando houver leitores prontos)

- O Lucas escolhe uma fatura real e a página informa só se o total conferiu, a quantidade de lançamentos e em que etapa houve falha. O relatório não traz conteúdo da fatura, para poder ser colado no chat com o agente.

Requisitos:

- **Mascarar por padrão:** só fica como está o que constar numa lista de termos permitidos (rótulos fixos do banco, como "Total da fatura" e "Vencimento"). O que a ferramenta não reconhece é mascarado.
- Preservar o que o leitor precisa: posição, ordem, quantidade de linhas, formato de datas e valores e indicação de parcela.
- O mesmo estabelecimento recebe sempre o mesmo nome fictício dentro do arquivo.
- **Valores:** sorteados, mantendo o sinal e a quantidade de dígitos. **Todos** os valores do documento são mascarados, não só os lançamentos (limite, pagamento mínimo, saldos, subtotais, parcelas futuras).
- **Total:** recalculado a partir dos valores sorteados, com a mesma quantidade de dígitos do original. Antes, a ferramenta confere se a soma bate na fatura original, em memória. Se não conseguir fechar a soma, mascara tudo e marca o arquivo como **"soma não garantida"**.
- **Datas:** todas deslocadas pelo mesmo número de dias, sorteado e nunca salvo. Data não reconhecida é mascarada.
- **Parcela não é data:** `03/10` é decidido pela posição e pelo texto ao redor. Na dúvida, mascara e destaca na conferência.
- **Nome do arquivo gerado:** neutro, sem datas, nomes ou números do original.
- Processar tudo em memória: sem cópia em disco e sem dado de fatura ou senha nos logs.
- **Acesso só pela rede privada do Lucas (VPN).** A página não fica exposta à internet nem depende de serviços externos.
- Desenvolvida na VM com exemplos inventados.

---

## 9. Telas

Navegação com 4 itens: **Painel, Lançamentos, Importar, Ajustes.** Barra inferior no celular, barra lateral no computador.

| # | Tela | Wireframe | Conteúdo |
|---|---|---|---|
| 1 | Painel | `Main` / `DesktopPainel` | Seletor de mês, que abre no mês anterior; alternância Por compra (padrão)/Por fatura; etiqueta Parcial ou Incompleto; aviso de pendências (só quando existir), incluindo faturas aguardando revisão e falhas da importação automática; total do mês com variação; evolução mensal (12 barras, meses por inicial + faixa de ano); por categoria (barras horizontais, toque abre o detalhe) e linha "Tarifas e créditos"; próximos meses (barras empilhadas parcelas × recorrentes) |
| 1b | Painel, primeiro uso | `PainelVazio` | Estado vazio com CTA "Importar arquivo" e link para revisar categorias (o link entra na versão 2, com a edição) |
| 2 | Detalhe da categoria | `Categoria` | Gasto do mês e média de 6 meses; gráfico mês a mês com linha da média; lançamentos do mês |
| 3 | Lançamentos | `Lancamentos` | Busca; filtros (mês, categoria, instituição, tipo, padrão "gastos"); lista agrupada por dia; etiquetas Recorrente, Parcela X de Y, Previsto, Sem categoria; detalhe em painel inferior (trocar categoria, marcar recorrente, ver descrição original) |
| 4a | Importar, envio | `ImportarEnvio` | Escolher ou arrastar vários arquivos; o que o app lê; progresso por arquivo; fila **Aguardando revisão**, desde a versão 1 |
| 4c | Importar, faturas por e-mail | `ImportarPendentes` | A mesma tela 4a quando há faturas recebidas: **Aguardando revisão** no topo; faturas que precisam de ajuda (senha ou leitura); última verificação e "Verificar agora"; envio de arquivos abaixo |
| 4b | Importar, revisão | `ImportarRevisao` / `DesktopRevisao` | Conferência do total; "Precisam de categoria" no topo; sugestão de recorrente; grupos recolhidos (já categorizados, parcelas, fora dos totais); salvar. No computador: tabela com linhas alternadas e resumo fixo à direita |
| 5 | Ajustes | `Ajustes` | Categorias, Regras, Recorrentes, Instituições e senhas, Cartões e contas (com vencimento, dia esperado e acompanhamento), **Importação automática**, Histórico de importações, Conta |
| 5b | Importação automática | `ImportacaoAutomatica` | Situação do servidor e última verificação; "Verificar agora" com seus estados; faturas do mês (esperada, chegou, não abriu); últimas verificações |

### Telas e estados que faltam nos wireframes

Os wireframes atuais são anteriores a estas decisões. **Se divergirem deste documento, vale este documento.** O que falta é rascunhado antes de cada etapa, e o Lucas ajusta e aprova (seção 12).

**Primeira entrega:** os arquivos `a1` a `a10` em `docs/wireframes/` estão aprovados e cobrem login, importação, total, Conta e aviso da cópia. Valem para celular e computador.

| Área | O que falta |
|---|---|
| Revisão | Dúvida de parcela (com "Não sei"), parcela esperada que não veio, crédito ou débito não reconhecido, Fonte nova ou número novo, duas faturas no mesmo mês (com ajuste do mês de referência), repetidos pulados, recorrente com valor fora do esperado, possível transferência (com a resposta de que não é), destinatário novo, cartão não cadastrado, reembolso, descartar, categoria em grupo |
| Fila de revisão | Várias faturas aguardando, revisão já começada, escolha não gravada, revisão mudada, salva ou descartada em outro aparelho, confirmação de descarte |
| Substituir e excluir | Comparação entre versões e confirmação |
| Painel e Detalhe da categoria | "Por compra" como padrão, Parcial, Incompleto, "Só Nubank", mês antes do início do histórico, "Tarifas e créditos", categoria negativa, média sem meses completos |
| Lançamentos | Alcance da categoria, juntar e separar parcelas, ligações de estorno e reembolso |
| Ajustes | Cartões e contas, edição de Regras e de Recorrentes, Conta (aparelhos e autenticadores) |

### Textos de estados críticos (UX writing aprovado)

**Arquivo não reconhecido** — Título: Não foi possível reconhecer este arquivo · Texto: O app lê faturas do Nubank, C6 e Itaú e extratos do Banco do Brasil, C6 e Itaú. · Botão: Escolher outro arquivo

Na versão 1, que só lê o Nubank, o texto de "Arquivo não reconhecido" passa a ser "Por enquanto, o app lê só faturas do Nubank.", e o de "Painel vazio", "Importe uma fatura do Nubank para ver seus gráficos." Na primeira entrega, que ainda não tem gráficos, "Importe uma fatura do Nubank para ver o total." O de "Nada aguardando revisão" também muda, porque nada chega por e-mail antes da versão 4.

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
- **Se um componente ainda não existir no UaiUI, parar e avisar.** Não criar uma versão própria neste projeto. A única exceção são os provisórios listados abaixo.
- O UaiUI entrega o CSS; o comportamento (abrir, fechar, foco, teclado) é implementado neste app, com o Base UI.
- O refinamento visual em alta fidelidade vem depois do MVP; a base de tokens já é a definitiva.
- **Material Design só como referência de comportamento no Android:** barra de navegação inferior, painel inferior, botão voltar do sistema, áreas de toque. Não usar bibliotecas do Material.
- **Não alterar o UaiUI a partir deste projeto.**

**Componentes que faltam no UaiUI**

| Prioridade | Componente | Já tem tokens? | Onde é usado |
|---|---|---|---|
| 1 · antes da versão 1 | Text field (aceita um botão no fim, para "Mostrar" a senha) | Sim | Login, busca, senha do PDF |
| 1 | Alert (aviso fixo na tela) | Não | Total não confere, mês parcial, servidor sem contato |
| 1 | List item | Não | Ajustes, lançamentos, histórico |
| 1 | Navigation bar | Não | Todas as telas |
| 2 · versão 2 | Combobox | Sim | Escolher categoria, filtros |
| 2 | Checkbox | Sim | "Lembrar esta senha" |
| 2 | Toggle button | Sim, sem medidas | Por fatura / Por compra |
| 2 | Chip | Sim | Filtros de Lançamentos |
| 2 | Tag | Sim | Recorrente, Parcela, Previsto, Sem categoria |
| 2 | Modal | Sim | Confirmar exclusão, substituir importação |
| 2 | File upload | Não | Importar |
| 2 | Spinner | Não | Lendo arquivo, verificando e-mail |
| 2 | Table | Não | Revisão no computador |
| 2 | Bottom sheet | Não | Detalhe do lançamento no celular |
| 2 | Card | Não | Todas as telas |
| 2 | Link | Não | Todas as telas |
| 3 · depois | Toggle | Sim | Marcar como Recorrente |
| 3 | Color picker (amostras) | Não | Cor da categoria |
| 3 | Sidebar | Não | Navegação no computador |

**Contrato de estados: o UaiUI não depende do Base UI**

O CSS do UaiUI usa só recursos nativos e ARIA, nunca os `data-*` do Base UI.

| Estado | Seletor |
|---|---|
| Gatilho aberto | `[aria-expanded="true"]` |
| Opção selecionada | `[aria-selected="true"]` |
| Checkbox e toggle ligados | `:checked` e `[aria-checked="true"]` |
| Toggle button e chip ativos | `[aria-pressed="true"]` |
| Item de navegação atual | `[aria-current="page"]` |
| Foco por teclado | `:focus-visible` |
| Desativado | `:disabled` e `[aria-disabled="true"]` |
| Campo com erro | `[aria-invalid="true"]` |
| Painel fechado | `[hidden]` |

- **Sem equivalente em ARIA** (opção realçada pelas setas no combobox, animação de saída): o UaiUI define um nome próprio, como `data-active`, e o app traduz.
- **Checkbox e toggle:** o visual fica no próprio elemento, porque no Base UI ele é um `<span>`.
- **Modal, painel inferior e lista do combobox** podem ser inseridos no fim da página. O CSS não pode depender do elemento pai.

**Provisórios da versão 1**

Já bastam: button, accordion e toast. **Precisam existir no UaiUI antes da versão 1, nesta ordem:** text field, alert, list item e navigation bar. A primeira entrega usa só os dois primeiros.

| Componente | Provisório na versão 1 |
|---|---|
| Combobox e chip | Lista de seleção nativa |
| Checkbox e toggle button | Caixa e botões de opção nativos |
| File upload | Botão do UaiUI, que abre o seletor de arquivos |
| Modal | Caixa de diálogo nativa |
| Table | A mesma lista do celular, também no computador |
| Bottom sheet | Página de detalhe |
| Sidebar | A navigation bar, também no computador |
| Spinner, tag, link e card | Texto "Lendo…", texto simples, link comum e espaçamento |

- Só elementos nativos do HTML, com tokens do UaiUI para cor, fonte e espaçamento, sem inventar um visual.
- Ficam em uma única pasta, cada um marcado com o componente que vai substituí-lo e com uma issue de troca.
- Provisório fora desta lista exige OK do Lucas. A acessibilidade desta seção vale para todos.
- Toggle e color picker não entram na versão 1: recorrentes são da versão 3, e as cores das categorias começam fixas.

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
| "Esqueci minha senha" | Nenhuma. Depois, telas e envio de e-mail, sem dispensar o código do autenticador |
| Outras pessoas hospedarem a própria cópia | Endereços, contas, chaves e nomes vêm da configuração, nunca fixos no código; cada registro tem um dono |
| Lançamentos manuais | Campo "origem" no lançamento; vínculo com importação opcional. Depois, só um formulário |
| Marcadores ("por quê") | Estrutura no banco, sem tela |
| Telas e gráficos de entradas | Entradas já importadas e guardadas com o tipo correto |
| Integração com o planejador financeiro | Dados de recorrentes e previstos disponíveis para projeção |
| Refinamento visual em alta fidelidade | UaiUI já usado no MVP; componentes centralizados |
| Importação automática de extratos | Serviço de e-mail separado do leitor, aceitando novas instituições e tipos |
| Juros de empréstimo | Só os juros contam como gasto, em "Tarifas e créditos", divididos pelas parcelas: total a pagar menos o valor recebido. O principal não conta, porque o que foi comprado com ele já contou |
| Financiamento pago direto ao vendedor | A parcela inteira conta como gasto, na categoria do que foi comprado |
| Inflação (IPCA) junto da evolução dos gastos | Usar uma fonte pública oficial, como o IBGE. O app só baixa o índice e calcula no aparelho, **sem enviar nenhum dado do Lucas** |
| Leitores de bancos antigos e extrato do Nubank | Leitor em módulo próprio, por banco |

---

## 11. Temas para decidir nos tickets

As decisões que bloqueavam o MVP foram fechadas na entrevista. Estes temas não bloqueiam. **O agente leva uma proposta no ticket indicado, e o Lucas aprova antes do código.**

| Tema | O que decidir | Quando |
|---|---|---|
| Outros projetos na VM | O que usa as credenciais atuais do GitHub, antes de trocá-las | Primeiro ticket |
| Acesso do assistente de chat | O que ele pode fazer no repositório, incluindo merge, publicações, fluxos e proteções, e se precisa ser limitado | Primeiro ticket |
| Regras da rede privada | Como impedir que a VM alcance o servidor doméstico | Primeiro ticket |
| Exemplos inventados no Git | O `.gitignore` bloqueia `.pdf`, `.ofx` e `.csv`. Definir onde ficam os exemplos sem abrir brecha para arquivos reais | Primeiro leitor |
| Data das parcelas | Se cada banco mostra a data original ou a da cobrança. Depende dos arquivos anonimizados | Leitor de cada banco |
| Data de fechamento | Se cada fatura a informa e, se não informar, como saber o período coberto para marcar o mês como Parcial | Leitor de cada banco |
| Textos dos estados novos | Redação, com a skill `ux-microcopy` | Wireframes de cada etapa |
| Excluir ou juntar categorias | O que acontece com lançamentos e regras | Tela de Categorias (versão 2) |
| Cores e ícones das categorias | Conjunto inicial, fixo, na versão 1; edição na versão 2 | Wireframes da versão 1 e Tela de Categorias (versão 2) |
| Arquivo que o C6 envia por e-mail | Em que formato chega e como abri-lo, se tiver senha | Versão 2 |
| Receber por "Compartilhar" no Android | Em qual versão entra | Versão 2 |
| Anexos do e-mail | Limite de tamanho e checagem do remetente | Versão 4 |

**Já decididos:** comportamento sem internet (seção 2, "Login e sessão") e tema claro e escuro (seção 2, "Tecnologia").

Se um tema mudar uma regra deste documento, atualizar o documento primeiro.

---

## 12. Mapa de etapas, processo, modelo e esforço

O processo segue o fluxo principal das skills do Matt Pocock: `/grill-with-docs` → `/to-spec` → `/to-tickets` → `/implement` → `/code-review` → `/retro`. Ele substitui o plano com `opusplan`. Os tickets ficam no **GitHub Issues**, em repositório público (`bufunfa`).

### Etapas de planejamento

| # | Etapa | Skill | Modelo · esforço |
|---|---|---|---|
| 1 | Wireframes, textos e especificação | — | Concluída |
| 2 | Preparar repositório e instalar skills | `/setup-matt-pocock-skills` | Concluída |
| 3 | Fechar decisões, gerar spec e tickets | `/grill-with-docs` (concluída), `/to-spec`, `/to-tickets` (mesma sessão) | Opus · high |

### Entrega em quatro versões

Cada versão já pode ser usada com dados reais.

| Versão | O que entrega |
|---|---|
| **1. Vejo meus gastos** | Só Nubank: login, anonimização, leitor, revisão em fila com categorias e parcelas, que continua em outro aparelho, estornos (como gasto negativo), Tarifas e créditos, reconhecimento de pagamento de fatura, mês parcial, substituir e excluir importação, Painel e Lançamentos básicos, cópia diária e, por último, Detalhe da categoria |
| **2. Todas as fontes** | Faturas do C6 e Itaú, extratos, transferências, reembolsos, ligação de estornos, fontes antigas, encerramento de Fontes, edição de categorias |
| **3. O que vem pela frente** | Recorrentes, MercadoPago e PicPay, Próximos meses |
| **4. Chega sozinho** | Importação automática por e-mail |

**A versão 1 deve ser o mais enxuta possível, nesta ordem:**

1. **Configuração (primeiro ticket, antes de qualquer código):** token dos agentes, proteção da `main`, ambiente de produção, Cloudflare, rede da VM e prévia no celular, com passos que o Lucas consiga fazer pelo site. Antes de mudar, conferir o que os outros projetos dele usam. Conferir também o acesso do assistente de chat ao repositório (seção 2). Termina com o teste de que o token **não** aprova publicação nem altera proteções.
2. **Ferramenta de anonimização**, porque o leitor precisa de um exemplo.
3. **Primeira entrega, de ponta a ponta com o mínimo:** login, importar uma fatura do Nubank e ver o total. É validada com uma **fatura inventada, no banco Teste**.
4. **Cópia diária e teste de recuperação do login**, os tickets seguintes. O uso com dados reais só começa **depois dos dois**.
5. O restante da versão 1, com as dez categorias prontas, sem edição. Inclui a área de espera e a revisão em fila.
6. **Detalhe da categoria**, por último: gráfico mês a mês, média de 6 meses e lançamentos do mês. **Pode ser cortado sem afetar o resto:** até ele existir, tocar em uma categoria no Painel abre Lançamentos, com o filtro dela e do mês.

### Modelo e esforço por tipo de trabalho

| Trabalho | Skill | Modelo · esforço |
|---|---|---|
| Configuração, estrutura do app, Supabase e login | `/implement` | Sonnet · medium |
| Ferramenta de anonimização e leitores | `/implement` | Opus · high |
| Importação manual, revisão, Painel e demais telas | `/implement` | Sonnet · medium |
| Importação automática (servidor) | `/implement` | Opus · medium |
| Ajustes finos e retrospectiva | `/implement`, `/retro` | Sonnet · low |

### Wireframes antes do código

- Antes de cada etapa com telas, um **ticket só de wireframes**. O rascunho é feito fora da sessão de código, no canvas de design que o Lucas já usa; ele ajusta e aprova.
- O ticket lista: telas; estados (incluindo vazio, carregando, erro e sem conexão); dados que cada um mostra; regras decididas que se aplicam; componentes do UaiUI necessários.
- **O código só começa depois que os wireframes aprovados estiverem em `docs/wireframes/`.**

### Processo

- **O leitor é provado à mão antes de rodar sozinho no servidor.** Por isso a importação automática é a última versão.
- `/code-review` ao fim de cada ticket, em sessão nova, antes do merge.
- **Componentes do UaiUI:** a versão 1 precisa dos quatro indicados na seção 9. Os demais entram conforme as telas, e cada ticket de wireframes lista os que a etapa usa.
- Textos de interface: aplicar a skill `ux-microcopy`.
- **rtk** (resume a saída dos comandos para gastar menos tokens): instalar no início da implementação e avaliar o ganho com `rtk gain`.

Ao fim de cada etapa, avisar no formato:

> **Troca de etapa** · **Onde:** … · **Modelo e esforço:** … · **Por quê:** …
