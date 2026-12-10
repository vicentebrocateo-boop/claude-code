# Revisão de Partidas (analisador de xadrez)

Página única (`index.html`) que busca suas partidas do chess.com pelo nome de usuário e faz uma revisão lance a lance com o Stockfish, no estilo da "Revisão de Partida" do chess.com.

## Como usar

1. Abra `index.html` no navegador (dois cliques funciona; se o seu navegador bloquear, rode `python3 -m http.server` nesta pasta e abra `http://localhost:8000`).
2. Digite seu usuário do chess.com, escolha a profundidade e clique em **Buscar partidas**.
3. Escolha uma partida. A análise roda no próprio navegador; com profundidade 16, uma partida de 40 lances leva cerca de 1 a 3 minutos.

Também dá para colar um PGN qualquer em **Ou cole um PGN**.

## O que a revisão mostra

- Precisão de cada jogador (fórmula baseada na perda de chance de vitória por lance).
- Classificação de cada lance: Brilhante, Ótimo, Melhor, Excelente, Bom, Forçado, Imprecisão, Erro, Chance perdida e Capivarada.
- Seta com o melhor lance, a linha principal do motor e a ameaça depois de um erro.
- Barra e gráfico de avaliação (clique no gráfico para pular para o lance).

## Experiência

- **Pergunte ao treinador IA**: na revisão, um painel para perguntar sobre o lance em foco ("por que isso não foi brilhante?"). Com a sua chave da API da Anthropic (Ajustes → Treinador IA), as respostas vêm do Claude (`claude-opus-5-5`, chamado direto do navegador pelo SDK oficial), que recebe os dados da partida e a checagem de cada critério da nota e só responde sobre a partida. Sem chave, "por que não foi brilhante?" e "por que essa nota?" são respondidas pelas regras do app. A chave fica só no navegador.

- **Animação clássica (padrão)**: as casas do lance ficam pintadas na cor da nota, o símbolo cai no canto com quique e reflexo, anel nos lances fortes e brilho curto na peça. Opções em Ajustes: Clássicas, Discretas, Épicas.
- **Nomes**: "!" é Excelente e o joinha é Ótimo.
- **Radar consistente**: a avaliação usada para avisar (brilhante, excelente) é a mesma usada para dar a nota, então o aviso e a nota batem.
- **Ameaças**: seta vermelha mostrando o que o adversário quer fazer no próximo lance.
- **Precisão ao vivo** de cada lado, **histórico de lances com notas** (toque para rever e voltar ao jogo) e **placar de achados** do radar.

- **Controlar os dois lados**: tabuleiro livre em que você mexe brancas e pretas; cada lance ganha nota na hora, o radar avisa brilhante, ótimo ou mate disponível para o lado da vez, e no fim a partida abre na análise.
- **Animação de nota discreta (padrão)**: um símbolo pequeno no canto da casa, com uma etiqueta curta que desliza para fora e some, brilho suave na casa e poucas faíscas. As animações grandes continuam em Ajustes → Estilo das animações → Épicas.

- **Jogar contra o bot**: 7 adversários com personalidade (Capi 400 até Rei Rex 2800) ou Elo ajustável, cor, relógio (sem relógio, 1, 3+2, 5 e 10 min), placar de material, falas do bot, nota de cada lance seu na hora, dicas em dois passos (peça, depois lance), desfazer (sem relógio) e análise completa ao fim, com relógio e tempo por lance.
- **Radar de lances**: na sua vez, o motor avalia todos os lances e avisa o melhor que está disponível ("Brilhante disponível!", "Ótimo disponível!", "Mate em 3 disponível!", "O bot errou!", "Excelente disponível") com a contagem de quantos lances dão cada nota; o narrador fala os avisos em voz alta.

- **Simulador de partidas**: jogue contra um bot ou assista bot x bot, com Elo de 400 a 2800, e defina quantos lances de cada nota o bot precisa fazer (ex.: 6 brilhantes, 2 capivaradas). O bot avalia vários candidatos do Stockfish por lance, confere a nota real de cada um com a mesma regra da revisão e escolhe para cumprir as metas. No modo assistir, o adversário arma cenários de sacrifício e mantém a partida disputada enquanto faltam brilhantes. No fim, a partida abre direto na revisão, com um quadro de metas cumpridas.

- **Tabuleiro fluido**: as peças são elementos fixos que deslizam entre posições (lances, saltos, giro do tabuleiro), sem recriar nada; partículas com física por tempo real e brilhos em sprites leves.
- **Quiz**: ligue o Quiz e tente adivinhar a nota de cada lance antes de ver; pontos, acertos exatos e combo.
- **Explorar**: mexa as peças livremente a partir de qualquer posição, com avaliação do motor, seta de sugestão, desfazer e voltar à partida.
- **Melhores continuações**: as duas linhas do motor para a posição atual, com avaliação; toque para ver no tabuleiro.
- **Relógio e tempo**: relógio de cada jogador em cada lance, tempo gasto por lance, aviso de lances apressados e um resumo de tempo.
- **Ponto de virada** e início do meio-jogo e do final marcados no gráfico, com atalhos.
- Velocidade da reprodução automática ajustável.

- **Todas as partidas do perfil**: carrega mês a mês (botões "Carregar mês" e "Carregar tudo"), com abas **Por dia** (agrupadas por data, com placar do dia), **Mais icônicas** (ranking por zebras, xeque-mates, miniaturas, maratonas e força do adversário), **Melhores vitórias** e **Analisadas**; filtros por ritmo e resultado e busca por adversário ou abertura.
- **Tipo de jogada** em cada lance (garfo, cravada, espeto, xeque descoberto, sacrifício, peça pendurada, mate em N, etc.), mostrado no comentário e embaixo da animação.
- **Sequência em chamas** quando alguém faz 3+ lances bons seguidos.
- **Rejogar a partida**: jogue de novo cada lance seu, ganhe nota em cada um e compare a precisão com a da partida.
- **XP, níveis e 17 conquistas**, salvos no navegador; botão de troféu no topo.
- **Análises salvas**: reabrir uma partida já analisada é instantâneo.

- Comentários que dizem exatamente qual peça: cada peça citada vira uma etiqueta com o desenho e as casas (ex.: cavalo e5→f7). Tocar nela destaca a peça no tabuleiro.
- **Tentar de novo**: nos seus erros, você joga no tabuleiro (tocar ou arrastar) para achar o lance certo, com dica e solução.
- **Treinar meus erros**: todos os seus erros da partida viram uma sequência de desafios com pontos e até 3 estrelas.
- **Ver o melhor lance** e **E agora?**: animam a sequência do motor no tabuleiro.
- Reprodução automática, botão para o próximo momento-chave, deslizar no tabuleiro para navegar.
- Resumo com precisão, desempenho estimado, contagem de lances, nota por fase (abertura, meio-jogo, final) e momentos-chave.
- Mascote treinador com expressões que mudam conforme o lance.
- Sons sintetizados (madeira, captura, xeque, roque, promoção, mate, sino de acerto, trombone triste na capivarada) com eco leve.
- Efeitos: peças deslizam e "pousam", poeira ao pousar, estilhaços na captura, estrelas e brilho no lance brilhante, tremida e flash na capivarada, rei tombando e confete no mate.
- Animação própria para cada classificação, com ícones e textos em tamanho normal ao lado da peça (ordem de intensidade: Brilhante > Ótimo > Excelente > Melhor): Brilhante (cena de cinema de ~5 s: faixas pretas de filme, o mundo congela em preto e branco, a peça levita com energia orbitando, batidas de coração; impacto com flash, aberração cromática, terremoto e golpe de orquestra; abre um cosmos em velocidade da luz com um cristal "!!" girando em 3D, título letra por letra, subtítulo com o sacrifício, mascote comemorando, confete e fogos; toque para pular), Ótimo (carga elétrica na peça, trovão, raios, ondas de choque e selo azul girando em 3D), Excelente (joinha com feixes verdes, estrelas e acorde), Melhor (estrela que sobe), Bom (check que se desenha), Teoria (livro que abre e solta páginas), Forçado (seta que passa), Imprecisão (?! balançando e interrogações flutuando), Erro (? que cai e quica), Chance perdida (X riscado), Capivarada (vidro trincando, tela tremendo, tela vermelha e letras que desabam).
- Ajustes: 6 temas de tabuleiro, 2 conjuntos de peças, sons, efeitos e coordenadas.

## Detalhes técnicos

- Dados: API pública do chess.com (`api.chess.com/pub/player/<user>/games/archives`).
- Motor: Stockfish 10 em WebAssembly (`stockfish@10.0.2`, via jsDelivr) dentro de um Web Worker, com MultiPV 2.
- Regras: `chess.js` 0.10.3.
- Peças: Staunty (sadsnake1, CC BY-NC-SA 4.0, via cm-chessboard) e cburnett (Colin M.L. Burnett, CC BY-SA 3.0), embutidas como SVG.
- Chance de vitória: `50 + 50 * (2 / (1 + e^(-0.00368208 * cp)) - 1)`. Limiares de perda: < 2 excelente, < 5 bom, < 10 imprecisão, < 20 erro, ≥ 20 capivarada.

## Conta e personalização

- **Conta do chess.com:** em Ajustes → Conta, digite seu usuário, cole o código mostrado no campo *Localização* do seu perfil do chess.com e toque em Verificar. XP, níveis e conquistas só contam com uma conta conectada e ficam guardados por conta, neste aparelho.
- **Treinador sem chave:** o painel de perguntas responde sem chave usando o Stockfish e as regras do app: nota do lance, melhor lance, ameaças, plano, "e se eu jogasse…?", quem está ganhando, mate, material, abertura, onde você errou, precisão e conceitos (garfo, cravada…). Com uma chave, responde qualquer pergunta.
- **Personalizar:** em Ajustes, escolha o nome do app, o "Feito por", a frase da tela inicial e se o painel de perguntas aparece. "Baixar minha versão" gera um `index.html` com esses textos já gravados, pronto para hospedar no seu próprio link.
