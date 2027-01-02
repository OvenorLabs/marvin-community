<div align="center">

<img src="docs/logo.svg" width="96" alt="Marvin">

# Marvin

**A carapaça da sua LLM.**

É um script que monta, dentro do seu projeto, as notas, a memória e os comandos para o assistente
de programação com IA trabalhar por tarefas, com o modelo mais barato que dá conta de cada etapa.

Feito para o Claude Code, e funciona com Codex e Agy. Em Codex, Agy, Cursor, Copilot e outros você
leva o `AGENTS.md` e a base de notas, sem comandos nem memória automática.

<p>
<img src="https://github.com/claude.png?size=96" width="44" alt="Claude">&nbsp;&nbsp;&nbsp;
<img src="https://github.com/openai.png?size=96" width="44" alt="OpenAI">&nbsp;&nbsp;&nbsp;
<img src="https://github.com/google-antigravity.png?size=96" width="44" alt="Antigravity">
<br>
<sub><b>Claude Code</b> · <b>Codex</b> · <b>Agy</b> (Antigravity CLI)</sub>
</p>

[![tests](https://github.com/OvenorLabs/marvin-community/actions/workflows/teste.yml/badge.svg)](https://github.com/OvenorLabs/marvin-community/actions/workflows/teste.yml)
![node](https://img.shields.io/badge/node-%E2%89%A518-339933?logo=node.js&logoColor=white)
![deps](https://img.shields.io/badge/dependencies-0-success)
[![license](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

**Português** · [English](README.md)

</div>

- **Uma fonte só.** Tudo que dura mora no `AGENTS.md`; cada ferramenta ganha um ponteiro curto, então as cópias não divergem.
- **Memória no git.** O que o agente lembra nasce dentro do repositório, em markdown, e fica quando você troca de ferramenta.
- **Roteamento de custo.** Cada etapa vai para o modelo mais barato que entrega o mesmo resultado.

## Começo rápido

```bash
# mostra o que faria, sem escrever nada
npx github:OvenorLabs/marvin-community --dry-run

# monta o projeto atual
npx github:OvenorLabs/marvin-community --tools=claude,codex
```

Para ter o comando `marvin` no PATH: `npm i -g github:OvenorLabs/marvin-community`.

<img src="docs/demo.svg" alt="marvin rodando num projeto Node novo" width="820">

## Antes de rodar

Ele também mexe em coisas fora dos arquivos que cria (o `--dry-run` mostra o plano):

- **Memória:** a memória do Claude Code neste projeto passa a morar no repositório. Em repositório público, confira antes de commitar.
- **Modelo:** sem um `model` definido, o Claude Code passa a abrir o projeto no Sonnet.
- **Abertura da sessão:** o gancho gravado no `.claude/settings.json` não leva o caminho da sua máquina. O marvin anota onde está em `~/.marvin-community`, e o gancho roda essa cópia, ou a que estiver no PATH.
- **Downloads:** se faltarem, instala o graphify, um mapa do código, e acrescenta o [ECC](https://github.com/affaan-m/ECC), um catálogo de agentes de terceiro.

## O que ele cria

```
seu-projeto/
├── AGENTS.md          fonte de verdade
├── CLAUDE.md          adaptador, um por ferramenta escolhida
├── .claude/           equipe, skills e comandos
└── .marvin/
    ├── Contexto/      o que o projeto é
    ├── Planejamento/  o que está sendo feito
    ├── Releases/      o que saiu, com evidência
    └── Memoria/       onde você parou
```

## Comandos do dia a dia

| Comando | O que faz |
|---|---|
| `marvin --status` | painel: o que está ativo e o que vem |
| `marvin --status --html` | o mesmo, em página |
| `marvin --us <caminho>` | abre uma unidade de trabalho |
| `marvin --check` | confere se o atalho da memória está saudável |

Todas as flags, as decisões de desenho e os diagnósticos estão na **[referência completa](docs/referencia.pt-BR.md)**.

## Edição comunidade

Esta é a edição grátis, MIT, congelada na 3.6.0 e recebendo correção de defeito. O pacote `marvin-kb` no npm agora é só um aviso: onde o script sugerir `marvin-kb`, use o endereço do GitHub acima. As funções novas são feitas à parte, na Ovenor Labs.

## Requisitos

Node 18 ou mais novo e git, sem dependência de pacote. Funciona em Windows, Linux e macOS. Para o mapa do código, o `uv` (Python); para o catálogo de agentes, o comando `claude`. Se um dos dois últimos faltar, ele avisa e segue.

## Testes

```bash
node teste.mjs
```

876 verificações, zero dependência.

## Contribuindo

Relatos de defeito são bem-vindos nas issues.

## Licença

[MIT](LICENSE)
