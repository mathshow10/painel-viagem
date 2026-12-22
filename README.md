# Painel de Viagem

Página para o celular que junta tudo de uma viagem: contagem regressiva, compromissos antes de sair, mala, passagens com
QR Code e um guia do dia do voo. Fiz para uma viagem minha que tinha ônibus, carona e avião, e muita coisa para lembrar.

**[Abrir a demonstração](https://mathshow10.github.io/painel-viagem/)** (dados inventados; pode clicar em tudo)

<p align="center">
  <img src="docs/contagem.png" width="250" alt="Aba Contagem: 12 dias para o voo, linha da rota e próxima tarefa">
  <img src="docs/mala.png" width="250" alt="Aba Mala: progresso e lista do que levar">
  <img src="docs/dia-do-voo.png" width="250" alt="Aba Dia do voo, no modo escuro, com a passagem de ônibus">
</p>

## O que tem

- **Contagem:** dias que faltam, próxima tarefa, calendário até a viagem e uma linha do tempo em quatro fases. Os prazos
  saem da data do voo, e o que passou do prazo aparece como atrasado.
- **Mala:** lista por categoria, com filtro entre bagagem de mão e despachada. Dá para editar, mover, remover e adicionar.
- **Dia do voo:** passo a passo da saída de casa até o resort, com o que levar na mão e o que fazer se algo der errado.
- **Resort:** dicas, anotações e estimativa de gastos extras.

## Como funciona

- **Um arquivo HTML, sem biblioteca e sem build.** Abre direto do celular, mesmo sem internet.
- **Dados separados do código.** Os dados da viagem ficam em um objeto (`CONFIG`), e as listas e os textos em outro
  (`CONTEUDO`), com marcadores como `{VOO_HORA}` e `{CIDADE_ONIBUS}`. Mudou o horário do voo, muda num lugar só.
- **Progresso salvo no navegador** (`localStorage`). Se ele estiver bloqueado, a página avisa que nada será guardado.
- **QR Code offline.** O do ônibus vai dentro do arquivo, e o cartão de embarque entra por foto, reduzida antes de salvar.
- **Acessibilidade.** As abas funcionam pelo teclado, o foco não se perde quando a tela é redesenhada, e há tema claro e escuro.

## Dados de verdade

Os da minha viagem não estão aqui. Eles ficam em um `meus-dados.js`, ao lado do `index.html`, que o
[.gitignore](.gitignore) não deixa subir. A página só procura esse arquivo quando é aberta direto da pasta do computador.
Sem ele, usa os dados de exemplo, com datas calculadas a partir de hoje.

Para usar na sua viagem, baixe o `index.html` e crie o `meus-dados.js` na mesma pasta:

```js
window.MEUS_DADOS = {
  config: {
    // copie o objeto que a função dadosDeExemplo() devolve, no index.html, e troque pelos seus dados
  },
  qrOnibus: "" // opcional: imagem do QR Code em data:image/png;base64,...
};
```
