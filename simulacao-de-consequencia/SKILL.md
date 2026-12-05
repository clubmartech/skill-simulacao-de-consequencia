---
name: simulacao-de-consequencia
description: >-
  Roda antes de decisão grande — dobrar aquisição, lançar produto, contratar, cortar custo, mudar
  preço, trocar plataforma — e projeta o efeito em vendas, entrega, caixa, equipe, canibalização e
  margem: onde o sistema quebra primeiro, em que volume, e o que precisa estar pronto antes. Use
  para "vou dobrar o investimento", "lançar um produto novo", "preciso contratar", "vou cortar
  custo", "e se a gente escalar", "o que acontece se der certo", ou aposta difícil de desfazer. NÃO
  use para pré-mortem de entrega reversível (`pensamento-critico`), escolher entre opções da mesma
  natureza (`prioritization-frameworks`), definir o preço (`pricing`) nem projetar verba de PPC
  (`google-ads-ppc-math`).
license: MIT
metadata:
  author: "Dionatha Rodrigues - Club Martech"
---

<!-- INTERFACE:BEGIN -->
## Interface de entrada e passagem

Consulte [o contrato desta skill](references/interface.md) quando precisar escolher contexto, formato ou encaminhar o resultado. Ele define entrada, saída, limites e relações; o método específico continua abaixo.
<!-- INTERFACE:END -->

# Simulação de consequência — o que quebra quando dá certo

A pergunta que o mercado não faz é: **e se funcionar?**

Pré-mortem pergunta o que dá errado. Esta skill pergunta o contrário, que costuma ser mais caro: o que acontece com o resto da operação quando a decisão **funciona**. Dobrar aquisição numa operação cujo comercial já está ocupado não gera o dobro de vendas — gera lead apodrecendo em fila, tempo de resposta pior, conversão caindo e dinheiro de mídia queimado. O sucesso de uma área vira o colapso de outra.

A pergunta de fundo é *"você entende as consequências das suas decisões?"*, e o princípio é o da gestão de restrição: **melhorar qualquer elo que não seja a restrição não melhora o sistema; melhorar a restrição desloca a restrição para o elo seguinte.**

## As quatro decisões que mais deslocam a restrição, e o que cada uma precisa checar antes

| Decisão | A pergunta obrigatória |
| --- | --- |
| **Dobrar aquisição** | vendas, entrega, caixa e equipe suportariam esse crescimento? |
| **Lançar produto novo** | demanda, canibalização, complexidade operacional, margem e impacto sobre os produtos existentes? |
| **Contratar** | o problema é realmente falta de capacidade, ou é processo ruim, prioridade errada ou baixa produtividade? |
| **Cortar custo** | está retirando capacidade necessária para produzir crescimento futuro? |

A terceira é a mais violada: contratar é a resposta mais rápida e a mais cara para um problema que quase nunca é de headcount.

## As seis áreas que a simulação percorre

Para cada uma: *o que muda se a decisão funcionar como planejado?* Não force as seis — declare a que não se aplica.

**1. Vendas / capacidade comercial** — quantas oportunidades a mais chegam? O time absorve? Qual a ocupação atual? Se a conversão depende do fundador, escalar volume derruba conversão por definição.

**2. Entrega** — quantos clientes a mais entram? Quem atende? O prazo prometido continua verdadeiro? Entrega saturada não aparece no mês do lançamento; aparece na renovação, três meses depois, como churn.

**3. Caixa** — quando o dinheiro sai e quando entra? Mídia é à vista; venda parcelada entra ao longo das parcelas; comissão sai no fechamento; refund volta dentro da janela de garantia. **Crescer consome caixa.** Uma operação lucrativa pode quebrar crescendo.

**4. Equipe** — quem faz o trabalho novo? Sai de onde? O que essa pessoa deixa de fazer? Quem ainda não existe e precisaria existir?

**5. Canibalização** — a oferta nova come qual oferta atual? Um cliente que compraria o plano de 2.000 (na moeda local) e passa a comprar o de 400 é receita nova ou receita transferida com margem pior? Vale para preço, formato e canal.

**6. Margem e unit economics** — depois de taxa de plataforma, comissão, refund, inadimplência, imposto e custo de entrega, a decisão ainda fecha? Aprofundamento em [`arquitetura-de-receita`](../arquitetura-de-receita/SKILL.md).

**[+] Sétima área, quando houver: dependência externa** — plataforma, fornecedor, API, conta de anúncio, contador. Cada uma é uma data fora do seu controle.

## O ponto de ruptura — o que dá valor real à simulação

Não basta dizer "a entrega vai sofrer". Diga **em que volume ela quebra**:

> "A entrega suporta até ~40 clientes novos/mês com a equipe atual. A projeção da campanha é 65. O ponto de ruptura é 40 — a partir daí o prazo prometido deixa de ser verdade."

Com o ponto de ruptura, a decisão deixa de ser sim/não e vira dimensionamento: escalar até 40 agora e resolver a entrega antes de ir além. É o passo "subordinar" do ciclo de gestão de restrição — o sistema inteiro trabalha no ritmo do elo mais fraco, de propósito.

Quando não houver número, diga o sinal que avisa antes de quebrar: fila crescendo, tempo de resposta subindo, prazo escorregando.

## Formato da saída

```markdown
## A decisão
<o que se pretende fazer, com tamanho e prazo>

## Se funcionar como planejado
<o cenário de sucesso em números: volume, receita, clientes>

## Onde o sistema quebra primeiro

| # | Área | O que muda | Ponto de ruptura | Sinal de alerta antes |
|---|---|---|---|---|

## O elo que quebra antes de todos
<Uma frase: a área com o menor ponto de ruptura. É ela que dimensiona a decisão.>

## O que precisa estar pronto antes
<Lista curta e ordenada. Cada item com responsável e o que acontece se não estiver pronto.>

## Como dimensionar em vez de decidir sim/não
<Até que volume dá para ir hoje sem quebrar nada, e o que destrava o próximo degrau.>

## O que faria abortar
<O achado ou o número que muda a decisão. Se não existe nenhum, a decisão já estava tomada.>
```

## Calibragem

**Simule o sucesso, não o fracasso.** O fracasso é trabalho do pré-mortem. Aqui o cenário é "deu certo" — é onde estão as consequências que ninguém previu.

**Cada consequência precisa de um número ou de um sinal.** "Pode sobrecarregar o time" não é consequência; é preocupação. Quantas pessoas, quantas horas, a partir de quando.

**Não some capacidades diferentes.** Marketing com folga não compensa entrega saturada. O sistema anda na velocidade do elo mais lento — essa é a ideia inteira.

**Não trate a decisão como ruim.** O objetivo não é frear; é dimensionar. Boa simulação costuma terminar com a decisão aprovada, menor e com uma pré-condição.

## Onde buscar a capacidade real

A simulação só é honesta com a capacidade na mesa. Antes de rodar, levante com o usuário (ou no registro do projeto, se existir) e confira a data de cada fonte; não copie número velho:

| Área | O que conferir |
| --- | --- |
| Equipe | quem ocupa cada papel hoje; operação de uma pessoa só tem a equipe como primeiro elo a checar |
| Entrega e promessa | o que está confirmado (preço, cobrança, prazo, garantia) e o que ainda não pode ser prometido |
| Vendas, captura e follow-up | CRM, operação de e-mail, captura de leads; capacidade zero em um deles é ponto de ruptura zero |
| Medição | se há meta declarada e evento de conversão; sem evento, o sucesso da decisão não é observável |
| Margem | a conta por unidade; o CAC máximo sai dela |
| Contradição com o já decidido | decisões anteriores datadas (padrão de rastreamento, política de preço, acordos) que a nova decisão pode violar |
| Dependência externa e ação de terceiros | ativar campanha, definir verba e lance, assinar contrato: é decisão humana, com o valor na frente; a skill só simula |

A simulação é análise, não registro oficial: se a decisão for tomada, quem decide registra a decisão e as pré-condições viram acompanhamento.

## Conecta com

| Quando o trabalho for… | Vá para |
| --- | --- |
| Listar os modos de falha de uma entrega | [`pensamento-critico`](../pensamento-critico/SKILL.md) → [`references/pre-mortem.md`](../pensamento-critico/references/pre-mortem.md) |
| Checar se a conta fecha depois de todos os custos | [`arquitetura-de-receita`](../arquitetura-de-receita/SKILL.md) |
| Confirmar a capacidade atual com número | [`exigencia-de-evidencia`](../exigencia-de-evidencia/SKILL.md) |
| Transformar as pré-condições em acompanhamento | [`operacoes-marketing` › cadência](../operacoes-marketing/references/cadencia-e-reincidencia.md) |
| Checar se a decisão contradiz algo já decidido | o registro de decisões do projeto, se existir |
| Estimar demanda e tamanho de mercado do lançamento | [`pesquisa-de-mercado`](../pesquisa-de-mercado/SKILL.md) |

## Guard-rails

Simular e recomendar: livre. **Não invente a capacidade atual da operação** — sem número, use o sinal de alerta e diga que o ponto de ruptura é desconhecido. Projeção não é promessa: toda conta sai com a premissa à vista. Nada aqui é recomendação de investimento.
