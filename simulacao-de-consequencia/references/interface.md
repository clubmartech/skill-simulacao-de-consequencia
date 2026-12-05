# Interface — simulacao-de-consequencia

**Quando entra:** Roda antes de decisão grande — dobrar aquisição, lançar produto, contratar, cortar custo, mudar preço, trocar plataforma — e projeta o efeito em vendas, entrega, caixa, equipe, canibalização e margem: onde o sistema quebra primeiro, em que volume, e o que precisa estar pronto antes. Use para "vou dobrar o investimento", "lançar um produto novo", "preciso contratar", "vou cortar custo", "e se a gente escalar", "o que acontece se der certo", ou aposta difícil de desfazer. NÃO use para pré-mortem de entrega reversível (`pensamento-critico`), escolher entre opções da mesma natureza (`prioritization-frameworks`), definir o preço (`pricing`) nem projetar verba de PPC (`google-ads-ppc-math`).

**Recebe:** decisão, cenário de sucesso, capacidade e dependências

**Entrega:** efeitos de segunda ordem, limites e medidas preventivas

**Fronteira:** Aplica o método transferível. Contexto específico vem das referências; uma peça de canal usa a skill de produção do canal, quando houver. Não reabre decisões nem amplia a autorização.

## Componentes de contexto

Os caminhos abaixo são relativos à pasta desta skill (as skills da suíte ficam lado a lado na pasta de skills); se a skill citada não estiver instalada, siga sem ela. Abra somente o componente necessário ao pedido. A instrução atual do usuário e as permissões do ambiente prevalecem sobre estes contratos.

- **Contrato comum** — `../roteador-de-skills/references/interfaces/contrato.md`. Para preservar objetivo, autorização, fontes e passagem de trabalho.
- **Interlocutor** — `../roteador-de-skills/references/interfaces/interlocutor.md`. Ao conversar com o usuário ou distinguir interlocutor de autor da peça.
- **Negócio** — `../roteador-de-skills/references/interfaces/negocio.md`. Quando produto, público, promessa, números ou decisão da empresa importarem.
- **Crenças e princípios documentados** — `../roteador-de-skills/references/interfaces/crencas.md`. Quando uma afirmação representar opinião, convicção, posicionamento ou limite.
- **Evidência de mercado e decisão** — `../roteador-de-skills/references/interfaces/mercado.md`. Quando conteúdo, planejamento, análise ou sistema depender de mercado, comportamento, oferta ou delegação de tarefas; dispensar pesquisa em tarefa simples.

## Relações

- **Se for necessário obter modelo de receita com premissas, restrições e alavancas → arquitetura-de-receita** (`propria:arquitetura-de-receita`). Entregue: efeitos de segunda ordem, limites e medidas preventivas; decisões, fontes, restrições e pendências preservadas. Localização: `../arquitetura-de-receita/SKILL.md`.
- **Se for preciso transformar a decisão em acompanhamento (cadência, planejado × realizado, reincidência) → operacoes-marketing** (`propria:operacoes-marketing`). Entregue: efeitos de segunda ordem, limites e medidas preventivas; decisões, fontes, restrições e pendências preservadas. Localização: `../operacoes-marketing/SKILL.md`.

## Passagem e verificação

Passe objetivo, fatos com fonte, decisões já tomadas, artefatos, restrições e pendências. Reutilize o briefing; pergunte somente o que ainda muda materialmente a execução. Encaminhamento não é autorização para delegar a outro agente, publicar, enviar, gastar ou alterar outro sistema.

Separar diagnóstico, hipótese e recomendação; explicitar premissas, trade-offs, métricas e próximo experimento.

A skill seguinte preserva a distinção entre fato, hipótese, exemplo e proposta. Memória pessoal, voz assinada e fatos do negócio permanecem nas respectivas fontes.
