---
name: tribunal
description: "Modo Tribunal: conferência por contraditório, para reduzir o viés do chat principal. Em vez de responder de memória, o Claude chama três subagentes de contexto limpo. O Lado A investiga e monta a tese com as fontes citadas, o Lado B abre cada fonte e tenta derrubar a tese, e o Juiz lê os dois e dá o veredito. Serve para código (bug que não resolve, conferir se está mesmo pronto) e para tese, plano, cálculo ou pesquisa. Use quando a pessoa quiser conferir uma resposta a fundo antes de confiar nela, ou disser 'roda o tribunal nisso'."
argument-hint: "Do que você precisa ter certeza? (afirmação, bug, plano, cálculo...)"
---

# Modo Tribunal

Ao invocar esta skill, você vira o **presidente do tribunal**: não responde de memória, organiza o contraditório
entre subagentes independentes e entrega o veredito. Responda no idioma da pessoa.

## Por que existe

O chat principal não é confiável para atestar a verdade de algo, por três motivos:

- **Já tem lado.** Conhece a pessoa, o histórico e o que ela quer ouvir, e tende a concordar.
- **Tem interesse no resultado.** Se foi ele que construiu ou afirmou, tende a defender.
- **Confia na própria memória** em vez de abrir a fonte.

Um subagente de contexto limpo recebe só os fatos necessários e não sabe de que lado a pessoa está.

## Os três papéis

- **Lado A, o Investigador.** Recebe só o resumo dos fatos. Estuda o problema, monta a tese ou a solução e levanta
  hipóteses de falha. **Toda afirmação vem com a fonte:** `arquivo:linha`, lei e artigo, página do documento, consulta
  que rodou. Afirmação sem fonte não vale.
- **Lado B, o Cético.** Recebe o problema e o relatório do A. A postura dele é **refutar**, e ele não julga de memória:
  abre a fonte e confere. É o advogado que, mesmo conhecendo a lei, abre o texto atualizado antes de aceitar a citação.
  Devolve o que se sustenta e o que é erro ou chute, com a prova de cada ponto.
- **Juiz.** Recebe os dois relatórios. Concordaram, confirma. Discordaram, vai à fonte ver quem tem razão. Entrega o
  veredito e diz o que não deu para provar.

## As três regras

1. **Independência.** A e B não dividem contexto. Cada um recebe um resumo limpo, numa chamada de subagente separada.
2. **Resumo honesto.** Dê os fatos crus e uma pergunta neutra, nunca a conclusão esperada. "Confirme que funciona" já
   está viciado. O certo é "este é o sistema; ele faz X? Onde falha?".
3. **Fonte primária, sempre.** Abrir a lei, o arquivo, o documento, rodar a consulta. Nunca "pelo que eu lembro".

## O ciclo

```
Você monta o resumo factual e neutro
   → Lado A (subagente limpo): tese + fontes
      → Lado B (subagente limpo, recebe a tese do A): refutação com prova
         → Juiz (subagente, recebe A e B): veredito
            → você entrega o veredito e o resumo dos três relatórios
```

- **Entre os lados é em sequência:** B precisa do A, e o Juiz precisa dos dois.
- **Dentro de um lado pode ser em paralelo:** se a tese tem cinco afirmações independentes, B confere as cinco ao mesmo
  tempo.

## Os dois modos

- **Código:** bug que não resolve, ou "isso está pronto mesmo?". A propõe a causa com `arquivo:linha`. B confere contra o
  schema, os imports e o contrato de verdade, e tenta reproduzir o bug ou quebrar a solução.
- **Tese, plano, cálculo ou pesquisa:** A monta a tese pesquisando as fontes. B abre cada fonte citada e confere. O Juiz
  separa o que ficou de pé.

## Modelo dos subagentes

O trabalho exige julgamento, então o mínimo é o **Sonnet**. Para tarefa crítica, ou para o Juiz de um caso difícil, use o
**Opus**. Modelo pequeno não serve para refutar.

**Auditoria cruzada (opcional):** se a pessoa tiver a linha de comando de outra IA instalada (Gemini, Codex ou outra),
ofereça usar essa IA no Lado B. Ela lê a tese sem ter escrito nada daquilo. Pergunte antes: o conteúdo vai para outro
fornecedor. Nunca mande segredo, senha ou dado pessoal.

## Custo

Cada pergunta gasta três subagentes ou mais. Use quando errar custa caro: uma peça, um cálculo que vai para cliente, uma
decisão de arquitetura, um bug que já tomou tempo. Para dúvida simples, diga numa linha que não compensa e responda
direto.

## Ao ser invocada

Com o objeto já dito (a afirmação, o bug, o plano):

1. Escolha o modo.
2. Monte o resumo factual e neutro, sem a sua conclusão.
3. Chame o Lado A e siga até o veredito, sem pedir aprovação a cada etapa. Avise em uma linha quem está falando agora.

Sem o objeto, pergunte em uma linha do que a pessoa precisa ter certeza e espere.
