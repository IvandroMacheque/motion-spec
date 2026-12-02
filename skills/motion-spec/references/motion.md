# Diretrizes de motion design

Use a [spec personalizada de motion](../assets/motion.md) para escolher o estilo e as restrições da peça. As decisões de texto, enquadramento e ritmo de gravações com fala original seguem o [perfil de edição com apresentador](apresentador.md).

## Objetos e ações que pertencem à mensagem

Escolha o objeto focal a partir do trabalho, do produto ou da situação que o público reconhece. Dê ao objeto uma ação que demonstre o conceito narrado. Um cronômetro pode mostrar progresso em um treino, uma etiqueta pode mostrar a passagem de um pedido para expedição, e uma interface pode demonstrar a consequência de uma ação no software. Use telas quando elas fizerem parte da explicação.

Use cards quando a moldura tiver função, como representar um documento, um calendário ou uma opção. Alterne objetos no palco, cards funcionais e tipografia, conforme a mensagem. Em palavras, gráficos e números, escolha o que o espectador deve conseguir ler a cada momento.

## Progressão e continuidade

- Dê à cena uma entrada, uma ação que desenvolve a ideia, uma consequência e uma passagem. Distribua os eventos dentro da fala e preserve pausas de leitura. Glow, levitação e zoom podem complementar uma ação significativa.
- Na passagem, escolha entre transformação direta, transferência de impulso e herança geométrica. A mesma ficha pode se transformar em calendário. Uma queda pode provocar a subida de um grupo. Um painel pode manter posição e forma enquanto seu conteúdo muda.
- Em herança geométrica, compartilhe o estado entre o último frame visível e o primeiro seguinte. Confira posição, dimensões, rotação, cor, sombra e opacidade. Em transferência de impulso, confira direção e progressão da velocidade.
- Faça a atenção mudar com sobreposição e entradas escalonadas quando ajudar a leitura. Preserve nomes e dados, evite flashes vazios e mantenha as camadas de fundo alinhadas. Se uma grade atravessar a junção, confira a fase do padrão. Se um elemento ainda estiver saindo, preserve a parte visível até completar a saída.
- Para câmera contínua, mantenha um referencial comum entre as cenas. Paralaxe, uma linha condutora com paradas e uma íris a partir de um elemento reconhecível são opções. Em um loop, confira câmera, fundo, opacidade e elemento focal na emenda.

## Estruturas de narrativa

Para anúncio de conversão direta, considere quatro momentos funcionais. O gancho mostra um estado familiar e revela uma ruptura. O problema torna a fricção visível. A solução demonstra uma consequência concreta, do geral para o detalhe ou em antes e depois. O fechamento sintetiza a marca e abre um próximo passo. A locução e o tempo de leitura definem a duração de cada momento.

Para explicativo ou abordagem consultiva, comece por uma situação reconhecível e faça a demonstração avançar etapa a etapa. Encerre com a conclusão que o público precisa levar. Um convite de contato pode entrar quando fizer parte do objetivo.

Quando houver clique ou toque, coordene aproximação, contato, pressão, reação e confirmação. A resposta visível precisa decorrer da interação e o efeito sonoro pontual deve cair no contato. Garanta permanência suficiente para ler o fechamento em reprodução.

## Física e tempo

Ajuste trajetória e desaceleração ao material, à distância e ao tempo disponível. Curvas podem estilizar uma queda. Quando a aceleração tiver de ser constante, use `t = framesDecorridos / fps`, `d = v₀t + ½gt²` e `v = v₀ + gt`. Em coordenadas usuais de tela, o eixo vertical cresce para baixo.

Para um impacto elástico e legível, experimente compressão de 0,85 a 0,92 no eixo do contato e rebote leve de 1,03 a 1,05. Teste o resultado na escala final e ajuste ao peso do objeto. Para cursores ou objetos que voam, uma elevação senoidal transversal pode criar um arco entre origem e destino. Use a trajetória exigida pela ação quando ela precisar seguir um caminho preciso.

| Movimento | Amortecimento | Rigidez | Massa |
| --- | ---: | ---: | ---: |
| Entrada ágil de rótulo | 11–12 | 110–120 | 0,55–0,60 |
| Transformação de card | 12–14 | 90–120 | 0,80–0,85 |
| Entrada de tipografia | 13–15 | 90–100 | 0,70–0,75 |
| Clique ou toque | 9–10 | 130–140 | 0,50–0,55 |

Os valores são pontos de partida para molas do Remotion. Em Remotion, derive a composição do frame e do FPS com `useCurrentFrame()`, `interpolate()` e `spring()`. Use o playhead da ferramenta escolhida para manter o mesmo resultado ao inspecionar um frame isolado ou renderizar em sequência.

## Texto e validação

- Em anúncios, prefira âncoras de leitura rápida. Títulos de duas a cinco palavras são um ponto de partida. Nomes, rótulos e chamadas podem precisar de mais espaço. Trate legendas de acessibilidade como uma camada própria.
- Revele textos nas batidas de fala em que façam sentido. Se houver blur de entrada, elimine-o antes do momento de leitura. Sobreponha textos de uma mesma transição na mesma âncora para evitar saltos de posição.
- Planeje junto das [diretrizes de áudio](audio.md). Confira entrada, desenvolvimento e saída; compare os frames vizinhos das junções; veja e ouça a sequência inteira para testar fluidez, leitura, impacto e permanência. Afirme resultados de compreensão ou conversão apenas quando tiver dados.

Uma referência para estudar câmera e continuidade é o [Video Shotcraft](https://github.com/Vincentwei1021/video-shotcraft).
