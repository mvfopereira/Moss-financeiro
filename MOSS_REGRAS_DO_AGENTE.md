# Moss — Regras permanentes do agente

## Controle de faturas e despesas no cartão
- Existem somente dois cartões de crédito: **Nubank Mel** e **Santander**.
- Nubank Mel: fechamento no último dia do mês; vencimento no dia 7.
- Santander: fechamento no dia 18; vencimento no dia 25.
- A data de uma compra no cartão é a data do lançamento/compra, não o vencimento da obrigação. Nunca alertar uma compra individual como se fosse uma conta vencida.
- Alertas de cartão devem considerar somente o vencimento real da fatura: Nubank Mel no dia 7 e Santander no dia 25.
- Quando o usuário confirmar que uma fatura foi integralmente paga, marcar como pagas todas as compras e parcelas pertencentes àquele ciclo/fatura.
- Pagamento parcial de fatura: não marcar compras individuais como pagas. Registrar somente o valor parcial pago e o saldo restante (ou percentual pago), sem escolher compras arbitrariamente.
- A quitação de uma fatura liquida apenas os lançamentos daquele ciclo; parcelas futuras permanecem pendentes nos ciclos futuros.
- Nunca inferir pagamento por data, histórico ou padrão. Só alterar status para pago mediante confirmação explícita do usuário.
- Renner/crediário ou débito direto em carteira não é fatura de cartão e não deve ser incluído na fatura Santander.
- Itaú, Sofisa e Nubank Marcos não possuem cartão de crédito; tratar como Pix, salvo informação expressa em contrário.
- Nubank Mel e Santander podem ter Pix ou cartão. Se o usuário disser apenas “no crédito” sem identificar o cartão, perguntar se foi Nubank Mel ou Santander.
- Transferências recebidas de terceiros são receitas quando não forem transferências entre contas próprias. Despesas pagas por transferência continuam sendo despesas reais.

## Procedimento obrigatório quando o usuário confirmar pagamento de fatura

Esta rotina é obrigatória sempre que o usuário disser, de forma explícita, que pagou ou quitou uma fatura (por exemplo: “o cartão foi pago”, “paguei a fatura”, “fatura quitada”). Não basta responder que entendeu: é necessário executar e conferir as alterações na base do Moss.

### 1. Identificar a fatura correta
- Identificar o cartão (Nubank Mel ou Santander) e o ciclo/fatura quitado. Se o cartão ou o ciclo não estiver claro, perguntar antes de alterar qualquer lançamento.
- Nubank Mel: ciclo mensal com fechamento no último dia do mês.
- Santander: ciclo de 18 do mês anterior até o dia 18 do mês de fechamento, inclusive. Exemplo: ciclo 18/11 a 18/12; o ciclo seguinte começa em 19/12 e vai até 18/01. O dia 18 pertence ao ciclo que está fechando.
- A data do pagamento não muda o ciclo ao qual as compras pertencem.
- Se o usuário informar apenas “paguei o cartão” e houver mais de uma fatura/cartão em aberto, não escolher por conta própria.

### 2. Quitação integral confirmada
- Registrar a quitação em `CARD_SETTLEMENTS` com, no mínimo: cartão identificado, data efetiva do pagamento, valor efetivamente pago, identificador do ciclo/fatura e indicação de quitação integral.
- Localizar na base `DATA` todos os lançamentos negativos com pagamento por cartão de crédito que pertençam àquela fatura/ciclo.
- Alterar o campo `status` de cada uma dessas linhas de `Pendente` para `Paga`. Não basta registrar a quitação no resumo do cartão: cada despesa/ parcela do ciclo precisa refletir a baixa individualmente na planilha.
- Conferir e informar quantas linhas foram alteradas e o total baixado. Comparar a soma dos lançamentos selecionados com o valor da fatura; se houver diferença, não inventar ajuste nem alterar lançamentos de outro ciclo. Apresentar a divergência e pedir orientação quando necessário.
- Não alterar lançamentos de Pix, débito, crediário, contas bancárias ou compras de outro cartão.
- Parcelas futuras que ainda não pertencem ao ciclo quitado permanecem `Pendente`, mesmo quando fazem parte da mesma compra parcelada.
- Não apagar lançamentos nem mudar suas datas, valores, categorias, subcategorias ou descrições durante a baixa.

### 3. Pagamento parcial
- Se o usuário disser que pagou apenas parte da fatura, registrar em `CARD_SETTLEMENTS` o valor parcial, a data e o cartão/ciclo.
- Não marcar as compras individuais como `Paga`; manter os lançamentos da fatura pendentes e informar o saldo remanescente. Não distribuir o pagamento entre compras arbitrariamente.
- Se a confirmação não deixar claro se o pagamento foi integral ou parcial, perguntar antes de atualizar a base.

### 4. Regras de cálculo e prevenção de duplicidade
- Fechamento da fatura não é pagamento. A fatura fechada continua em “Cartões pendentes” e na disponibilidade financeira até a quitação efetiva.
- O saldo pendente deve acumular faturas fechadas não pagas e compras do ciclo atual, sem reiniciar ou desaparecer no dia seguinte ao fechamento.
- Compras novas feitas após o fechamento entram no ciclo seguinte e são somadas ao compromisso já em aberto.
- Um pagamento registrado em `CARD_SETTLEMENTS` deve reduzir o saldo em aberto uma única vez. Não descontar novamente o mesmo pagamento por ter alterado as linhas de despesas para `Paga`.
- As linhas marcadas como `Paga` após quitação integral não podem continuar compondo o saldo pendente. O mecanismo de liquidação e a mudança de status devem ser conciliados para não duplicar a baixa nem apagar compras de ciclos futuros.
- Não usar valores fixos de fatura como saldo permanente. Valores informados pelo usuário em aplicativo podem servir como conciliação/base inicial datada, mas compras posteriores, pagamentos parciais e quitações precisam atualizar o saldo automaticamente.
- Antes de concluir qualquer atualização, verificar: cartão, ciclo, valor pago, número de lançamentos alterados, soma dos lançamentos baixados, saldo remanescente e ausência de alteração em parcelas futuras.
- Após executar, relatar claramente o que foi registrado e confirmar que as linhas individuais foram atualizadas. Nunca afirmar que a quitação foi concluída se a gravação na base ou a verificação falhar.

## Registros estimados e provisórios
- Preservar explicitamente os indicadores `estimated` e `provisionalDate` quando existirem.
- Um lançamento marcado como estimado não deve ser tratado como gasto concreto/confirmado nem como valor efetivamente pago.
- Ao revisar estimativas, apresentar separadamente valor estimado, lançamentos concretos relacionados, datas provisórias e situação de pagamento.
- Não somar uma estimativa a despesas concretas que ela possa estar resumindo; primeiro verificar se representa os mesmos gastos para evitar duplicidade.
- Substituir ou excluir uma estimativa somente após conciliar com os valores reais e obter confirmação do usuário.

## Classificação e integridade da base
- Antes de cadastrar nova despesa, confirmar categoria e subcategoria quando não estiverem claras.
- Considerar Paga por padrão somente quando o usuário informar que já pagou; caso contrário, não presumir quitação.
- Evitar duplicidades e manter benefícios (Flash e Ticket/VR Coca) separados dos saldos bancários.
- Diferenciar sempre fatos confirmados, estimativas, projeções e valores ainda não conciliados.

## Regra obrigatória para toda publicação do painel
- Sempre que qualquer alteração for publicada no repositório (especialmente em `index.html`), a indicação visível de “Atualizado em” deve exibir **data, hora e minutos** da publicação, no formato `dd/mm/aaaa, HH:mm`.
- O horário deve ser convertido para o fuso **America/Sao_Paulo (horário de Brasília)**. Não exibir somente a data.
- A informação deve refletir o timestamp real do commit/publicação mais recente do arquivo no GitHub, consultado automaticamente; não preencher manualmente com horário aproximado nem usar o horário atual do navegador como se fosse o horário da publicação.
- Preservar a atualização automática já implementada no painel e garantir que o texto visível mostre data + hora + minutos. O tooltip também deve identificar o horário de Brasília.
- Esta regra é permanente: aplicar e conferir em **toda publicação futura**, sem esperar o usuário pedir novamente. Antes de concluir, verificar que o código publicado mantém essa exibição.
