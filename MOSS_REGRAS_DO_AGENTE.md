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
