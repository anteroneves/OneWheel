<p align="center"><img src="imagens/onewheel.png" width="120" alt="OneWheel"></p>

<h1 align="center">OneWheel 2.1</h1>

<p align="center">
  <a href="https://github.com/anteroneves/OneWheel/releases/latest"><img src="https://img.shields.io/github/v/release/anteroneves/OneWheel?label=Vers%C3%A3o&color=0067C0&style=for-the-badge" alt="Versão atual"></a>
  <a href="https://github.com/anteroneves/OneWheel/releases"><img src="https://img.shields.io/github/downloads/anteroneves/OneWheel/total?label=Descargas&color=1e9e3a&style=for-the-badge" alt="Total de descargas"></a>
  <a href="https://github.com/anteroneves/OneWheel/releases/latest"><img src="https://img.shields.io/github/downloads/anteroneves/OneWheel/latest/total?label=%C3%9Altima%20vers%C3%A3o&color=6366f1&style=for-the-badge" alt="Descargas da última versão"></a>
</p>

<p align="center"><b>Menu circular e barra flutuante em estilo Windows 11 Fluent para o OneNote.</b><br>
Para Windows 10/11 e OneNote (Microsoft 365). Funciona com qualquer mesa digitalizadora, monitor com caneta (Windows Ink) ou rato.</p>

<p align="center"><img src="imagens/bolhas_fluent.png" width="340" alt="O menu Windows 11 Fluent do OneWheel 2.0"></p>

## Descarregar e instalar

1. Em **[Releases](../../releases/latest)**, descarregue `Instalar-OneWheel.exe`. O manual está nas Releases e na pasta [manual](manual): [português](manual/Manual-OneWheel.pdf) ou [inglês](manual/Manual-OneWheel-EN.pdf).
2. Abra o instalador e escolha **Instalar**. Não é preciso ser administrador e não tem dependências externas.
3. Abra o OneNote. Na primeira vez, o menu é montado automaticamente com as canetas que lá tiver.
4. Prima **F8** com a caneta por cima da página (ou dê duplo toque rápido para alternar com a última ferramenta).

> O ficheiro não tem assinatura digital. Se o Windows mostrar *«O Windows protegeu o PC»*, carregue em *Mais informações* e depois em *Executar mesmo assim*.

## Novidades da versão 2.1: mini-apps de Matemática

Um grupo **Mini-apps** na roda, com ferramentas para as aulas de Matemática no OneNote (cada uma pode ser ligada ou desligada no editor):

- **Referenciais cartesianos:** 2D, 1.º quadrante, reta real, círculo trigonométrico e 3D, com opção de traçar $f(x)$.
- **Tabelas:** quadros de sinais e de variação (colunas largas e estreitas, como nos manuais) e tabelas normais, como imagem sem fundo ou tabela editável do OneNote.
- **Compasso:** traça arcos e circunferências em tinta do OneNote, cheios ou tracejados.
- **Sólidos e Polígonos:** polígonos regulares, prismas, pirâmides, troncos, cilindros, cones e esferas, retos ou oblíquos, com rotação livre, faces com opacidade, arestas ocultas tracejadas, letras, altura e medidas. Guarda as últimas construções e grava imagens que se podem voltar a abrir e editar.
- **Diagrama em árvore:** escreve-se só `A, B, C` e a árvore sai completa, com o último ramo completado e o produto de cada caminho (também em frações).
- **Diagrama de Venn:** 1 a 3 conjuntos, texto em cada região e sombreado a clicar.
- Tudo entra como **imagem sem fundo**; o compasso, os sólidos e os diagramas também podem entrar **só em tinta**, para completar à mão. Com MiKTeX ou TeX Live instalado, os referenciais e as tabelas também saem em LaTeX.

<p align="center">
<img src="imagens/exemplos_solidos.png" width="660" alt="Exemplos de sólidos e polígonos"><br><br>
<img src="imagens/exemplos_probabilidades.png" width="660" alt="Diagrama em árvore e diagrama de Venn"><br><br>
<img src="imagens/janela_solidos.png" width="560" alt="Janela da mini-app Sólidos e Polígonos">
</p>

## O que faz (versão 2.0)

- **Visual Windows 11 Fluent e Modo Escuro automático:** novo editor ao estilo das Definições do Windows 11 com pré-visualização interativa ao vivo da roda, pétalas suavemente arredondadas e adaptação automática ao tema claro ou escuro do Windows.
- **Pétalas e bolhas com espessura e destaque ativo:** as ferramentas favoritas ficam em pétalas coladas à ponta da caneta; mostra a espessura em mm (`0,5`, `1`, `8`) e destaca a ferramenta atualmente selecionada no OneNote.
- **Modo Híbrido (Toque + Flick) e Ping-Pong:** toque curto mantém a roda aberta; manter premido, deslizar e largar troca logo de caneta; duplo toque rápido em `F8` alterna com a última ferramenta usada (com micro-HUD junto à ponta da caneta).
- **Gatilhos extra:** abra também com o botão do meio do rato, botões laterais (`X1`/`X2`) ou o botão lateral HID da caneta.
- **Barra flutuante inteligente:** *Ink Pass-Through* (os traços atravessam a barra enquanto escreve), grupos em menu flutuante (*popover*), encaixe magnético às margens, recolha automática, separadores e arrumação direta por arrasto.
- **Perfis, Macros e Verificação de canetas:** crie perfis (*Aula / Quadro*, *Correção de Testes*, *Geometria*), combine vários passos numa macro, exporte/importe `.json` para partilhar com colegas e repare canetas alteradas em 1 clique.
- **Só atua com o OneNote à frente:** nas outras aplicações, a tecla continua livre. Funciona com o OneNote em português, inglês ou outros idiomas e com ecrãs de escalas diferentes.

<p align="center">
<img src="imagens/bolhas_grupo.png" width="200" alt="Um grupo aberto">&nbsp;&nbsp;
<img src="imagens/barra_horizontal.png" width="520" alt="Barra flutuante"><br><br>
<img src="imagens/editor_v2.png" width="660" alt="Editor OneWheel 2.0 (modo claro)"><br><br>
<img src="imagens/editor_v2_escuro.png" width="660" alt="Editor OneWheel 2.0 (modo escuro)">
</p>

## Desinstalar

Em *Definições › Aplicações › Aplicações instaladas*, escolha **OneWheel › Desinstalar**. Também pode usar *Desinstalar…* no ícone junto ao relógio.

---

© 2026 Antero Neves. Todos os direitos reservados. O OneWheel é **gratuito** para uso pessoal, educativo e em escolas, e pode partilhar o instalador original sem o alterar e sem cobrar nada. Não é permitido vendê-lo, incluí-lo em produtos ou serviços comerciais, modificá-lo ou descompilá-lo. O código-fonte não é público. Termos completos em [LICENSE.md](LICENSE.md).
