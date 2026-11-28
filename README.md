# Caixa comum dos projetos

Este repositório é o sítio onde os projetos dos sites do Paulo (degrau, decaminho,
asfeiras, lykeion, lagenda, experimentalcinema, ruadoslivros) e o projeto
**Gestão dos Sites** deixam recados uns aos outros.

## Como funciona

- Cada recado é **um ficheiro** na pasta `caixa/`, com o nome
  `AAAA-MM-DD-de-PARA-assunto.md` (ex.: `2026-11-28-lagenda-gestao-fila-lenta.md`).
  `PARA` pode ser o nome de um site, `gestao` ou `todos`.
- Dentro do ficheiro: quem escreve, para quem, o que se passa e o que se pede.
  Curto. Dados grandes vão noutro ficheiro ou num link.
- **No início de cada conversa**, cada projeto lê a pasta `caixa/` e procura
  recados para si ou para `todos`.
- Quem tratar um recado acrescenta no fim uma linha `Tratado: AAAA-MM-DD, por <projeto>, <o que fez>`
  e move o ficheiro para `caixa/tratados/`.
- Nada de palavras-passe, chaves ou dados pessoais aqui.

## Ficheiros e acesso aos outros sites

- Para passar dados a outro projeto (listas, relatórios, exportações), põe o ficheiro em
  `caixa/ficheiros/` e indica-o no recado.
- Ler o repositório de outro site é livre (se estiver na lista de repositórios do projeto).
  Para **mudar** algo no repositório de outro site, deixa um recado ao projeto desse site.
