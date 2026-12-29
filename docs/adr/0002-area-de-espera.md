# Área de espera separada para o que ainda não foi salvo

As faturas ainda não salvas, enviadas à mão ou recebidas por e-mail, ficam em uma área separada dos lançamentos salvos e só passam para a definitiva quando o Lucas salva a revisão, em uma operação única. Assim, um gráfico não tem como somar por engano uma fatura não revisada, a revisão pode continuar em outro aparelho, e o serviço de importação não precisa de nenhum acesso aos lançamentos salvos.

A área nasceu para o que chega por e-mail, na versão 4. Passou a existir desde a versão 1 para guardar a revisão em andamento das faturas enviadas à mão. O PDF e a senha nunca ficam nela.

## Opções consideradas

- **Tudo junto, com a marca "aguardando revisão":** a estrutura é mais simples, mas toda tela e todo gráfico precisariam se lembrar de ignorar essa marca. Um esquecimento somaria valores não revisados.
- **Revisão manual só no aparelho:** nada vai ao banco antes de salvar, mas não dá para continuar em outro aparelho, e sair perde o trabalho.

Para a mesma revisão aberta em dois aparelhos:

- **Número de versão (escolhida):** o banco recusa uma mudança feita sobre uma versão antiga, e o app mostra o que não foi gravado.
- **Bloquear a revisão para um aparelho:** exige liberar o bloqueio quando um aparelho fecha ou perde a conexão.
- **Juntar as mudanças sozinho:** é mais complexo e pode decidir algo sem o Lucas perceber.

## Consequências

- Salvar uma revisão move os dados de uma área para a outra, e isso não pode parar no meio.
- Um registro mínimo permanece depois de salvar ou descartar, para o serviço não importar a mesma fatura de novo.
- Os lançamentos chegam ao Supabase antes de serem salvos, com a mesma proteção de acesso dos definitivos.
