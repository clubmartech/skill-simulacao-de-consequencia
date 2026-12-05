# simulacao-de-consequencia

> Skill para agentes de IA (Claude Code, Codex, Antigravity e outros que leem `SKILL.md`) · grupo **Raciocínio e decisão**
> Autor: **Dionatha Rodrigues - Club Martech** · licença MIT

Roda antes de decisão grande — dobrar aquisição, lançar produto, contratar, cortar custo, mudar preço, trocar plataforma — e projeta o efeito em vendas, entrega, caixa, equipe, canibalização e margem: onde o sistema quebra primeiro, em que volume, e o que precisa estar pronto antes.

**Quando usar.** Use para "vou dobrar o investimento", "lançar um produto novo", "preciso contratar", "vou cortar custo", "e se a gente escalar", "o que acontece se der certo", ou aposta difícil de desfazer.

**Quando não usar.** NÃO use para pré-mortem de entrega reversível (`pensamento-critico`), escolher entre opções da mesma natureza (`prioritization-frameworks`), definir o preço (`pricing`) nem projetar verba de PPC (`google-ads-ppc-math`).

Funciona para qualquer empresa, nicho, mercado e país: o que é do seu negócio vem da configuração abaixo,
não do texto da skill.

## Como usar

1. Descreva a decisão grande e difícil de desfazer, com a capacidade atual de vendas, entrega, caixa e equipe.
2. Informe a escala pretendida (por exemplo, dobrar).
3. Receba o ponto de ruptura e o que precisa estar pronto antes.
4. Dimensione a decisão pelo ponto de ruptura, em vez de decidir sim ou não.

## Exemplo

**Pedido ao agente:**

> Vou dobrar a verba de anúncios da minha escola de idiomas em Bogotá de 5 para 10 mil por mês. O que acontece?

**O que você recebe:**

O suporte vira o primeiro elo a quebrar perto de 1,6 vez o volume atual; canibalização com a base orgânica estimada; caixa aguenta dois meses de CAC mais alto. Recomendação: subir até 8 mil e contratar um atendente antes de ir além; sinais de reversão definidos.

## O que vem no repositório

```
SKILL.md
references/
  interface.md
```

## Configuração

## Contexto do projeto

Esta skill é método puro: não depende de dado do seu negócio e não pede arquivo de contexto.

### Variáveis de ambiente

Esta skill **não lê variável de ambiente**.

## Requisitos

Nenhum programa extra: a skill é método em Markdown que o agente lê e aplica.

## Instalação

```bash
gh repo clone clubmartech/skill-simulacao-de-consequencia
cd skill-simulacao-de-consequencia
./instalar.sh                                  # Claude Code, para você (~/.claude/skills)
./instalar.sh claude --projeto ~/meu-projeto   # só num projeto (recomendado: já prepara o contexto)
```

Outros agentes: `./instalar.sh codex` (`~/.agents/skills`), `./instalar.sh antigravity`
(`~/.antigravity/skills`) ou `./instalar.sh todos`. Qualquer agente que leia `SKILL.md` com frontmatter
`name` + `description` funciona: copie a pasta da skill para onde ele procura skills.

Versão já instalada é guardada ao lado como `.<nome>.antes-<data>`; nada é apagado.

Depois, abra uma sessão nova do agente.

## Como conferir

1. Abra uma sessão nova e peça algo que case com "Quando usar".
2. O agente deve carregar a skill `simulacao-de-consequencia` (no Claude Code, `/skills` lista as instaladas).


## Skills relacionadas

Da mesma suíte (cada uma tem repositório próprio e todas estão em [`Skills`](https://github.com/clubmartech/Skills)). Sem elas, esta skill funciona e só não encaminha:

- [`arquitetura-de-receita`](https://github.com/clubmartech/skill-arquitetura-de-receita)
- [`exigencia-de-evidencia`](https://github.com/clubmartech/skill-exigencia-de-evidencia)
- [`operacoes-marketing`](https://github.com/clubmartech/skill-operacoes-marketing)
- [`pensamento-critico`](https://github.com/clubmartech/skill-pensamento-critico)
- [`pesquisa-de-mercado`](https://github.com/clubmartech/skill-pesquisa-de-mercado)
- [`roteador-de-skills`](https://github.com/clubmartech/skill-roteador-de-skills)

---

**Autor:** Dionatha Rodrigues - Club Martech · [clubmartech.com.br](https://clubmartech.com.br) · Licença [MIT](LICENSE): use, adapte e redistribua mantendo o aviso de copyright.
