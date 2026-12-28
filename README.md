# tribunal

Skill para o [Claude Code](https://claude.com/claude-code) que põe a resposta da IA em julgamento antes de você
confiar nela. Um agente defende, outro tenta derrubar, um terceiro julga.

> **English:** a Claude Code skill that puts an answer on trial. One subagent with a fresh context builds the case with cited
> sources, a second one opens every source and tries to refute it, and a third one rules. Works for code and for claims,
> plans, calculations and research. The skill itself is written in Portuguese.

## Por quê

Quem escreveu a resposta tende a defender a resposta. O chat em que você trabalhou a tarde inteira já sabe o que você
quer ouvir. Aqui, quem confere começa do zero, sem ver a conversa, e a obrigação dele é achar o furo.

Sou advogado e não sei programar. Fui buscar a ideia no contraditório do processo judicial.

## Como funciona

| Papel | O que faz |
|---|---|
| Lado A, o Investigador | monta a tese ou a solução, com a fonte de cada afirmação |
| Lado B, o Cético | abre cada fonte e tenta derrubar |
| Juiz | lê os dois, vai à fonte quando eles discordam e dá o veredito |

## Instalar

```
git clone https://github.com/CezarPraxe/tribunal ~/.claude/skills/tribunal
```

No Windows, rode no Git Bash: o Prompt de Comando não entende o `~`.

É só texto: não tem script nem chave de API.

## Usar

No Claude Code:

```
/tribunal esse cálculo de juros está certo?
/tribunal o bug do login foi mesmo resolvido?
```

Ou peça com as suas palavras: "roda o tribunal nisso".

## Antes de usar

- **Gasta mais.** Cada pergunta chama três subagentes ou mais. É para quando errar custa caro.
- **Ainda pode errar.** Leia o veredito e abra as fontes que ele cita.
- **Não substitui profissional.** Peça, cálculo, diagnóstico e código que vai para o ar ainda precisam de alguém que
  responda por eles.

## Licença

MIT.
