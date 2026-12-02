# Diretrizes de áudio e locução

Use a [spec personalizada de áudio](../assets/audio.md) para definir fonte de voz, trilha, efeitos e critérios de mixagem. Para gravações com fala original, siga também as [diretrizes de edição com apresentador](apresentador.md), que preservam a voz a 1×.

## Voz, ritmo e prosódia

- Monte a timeline com a duração real da fala. Quando uma frase pedir mais tempo, ajuste a duração da cena e preserve dicção e respiração.
- Em locução humana, combine tom, intenção e pronúncias com o locutor. Em síntese de voz (TTS), teste o modelo escolhido em uma linha curta e em outra densa. Use a voz aprovada de forma consistente ao longo do vídeo.
- Experimente a taxa neutra primeiro. Ajustes discretos de velocidade ou altura da voz podem servir à interpretação, conforme o motor. Se ele aceitar porcentagem e Hz, `0%` a `+5%` de taxa e `+0 Hz` de pitch são referências de teste. Conferir o resultado pela escuta e usar a mesma voz em novos blocos gravados para a peça.
- Em TTS, evite reticências dentro de grupos de palavras que precisam soar juntos. Reserve-as para o fim de uma ideia quando a suspensão tiver função. Teste a pontuação no motor escolhido. Use conectivos naturais entre blocos que continuam o mesmo raciocínio.

## Pausas de referência

Planeje em segundos e converta com `frames = arredondar(segundos × fps)` quando a timeline for baseada em frames. Use a fala real para ajustar a duração de cada pausa.

| Pausa | Segundos aproximados | Frames a 30 fps |
| --- | ---: | ---: |
| Micro-respiro de vírgula | 0,13–0,20 | 4–6 |
| Emenda em fala contínua | 0,27–0,40 | 8–12 |
| Suspensão dramática | 0,33–0,47 | 10–14 |
| Pausa para observação | 0,53–0,80 | 16–24 |
| Crescimento da trilha ou assinatura | 1,00–1,50 | 30–45 |

Em fala linear, escute pausas próximas de dois terços de segundo ou mais para decidir se interrompem a linha de raciocínio. Preserve pausas expressivas e tempo de leitura quando tiverem função.

## Sincronização, trilha e efeitos

- Na locução produzida, faça o elemento principal aparecer até o início da fala correspondente e distribua as ações internas nas palavras que as motivam. Mantenha números, cards e telas legíveis durante seu trecho. Em fluxo contínuo, a passagem pode começar nas últimas sílabas quando preservar a leitura.
- Marque cada SFX pelo contato ou pela mudança que o produz. Escute cliques, impactos e transições junto da fala. Remova ruídos, estática e picos que distraiam.
- Quando houver música, reduza seu volume sob a fala com automação de volume ou ducking. Use rampas progressivas e reserve subidas de volume para pausas com espaço e encerramentos. Em respiros curtos, manter a trilha estável tende a soar mais natural. Uma rampa de 0,27–0,40 s serve como referência inicial.
- Confira margem para picos no mix combinado e a inteligibilidade da voz na entrega. Use as especificações de nível do projeto ou da plataforma quando existirem.

## Fluxo de trabalho e checagem

1. Marque o texto, a fonte de voz e os trechos relevantes por cena.
2. Grave, gere ou importe a fala. Meça durações e monte a timeline usando as marcas reais de fala e respiro.
3. Use essas marcas para coordenar elementos, música e SFX. Se precisar passar os tempos entre ferramentas, registre as durações e os timestamps em um manifesto.
4. Assista e escute a sequência. Confira junções, inteligibilidade, relação entre imagem e locução e picos. Após qualquer mudança de fala ou corte, atualize os tempos dos eventos associados.
