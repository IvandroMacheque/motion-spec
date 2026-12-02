# Motion Spec

Diretrizes que uso para criar e revisar anúncios, vídeos explicativos e edições com apresentador. A skill combina motion, locução, trilha e sincronização. Você adapta as escolhas de estilo, o áudio e o fluxo de produção ao seu público, aos seus clientes e às suas ferramentas.

Vou atualizar estas specs à medida que as uso em produções reais e encontro formas de melhorar o método. As mudanças estarão no histórico do repositório. Seu perfil de produção fica na pasta `.motion-spec/` do seu projeto, fora dos arquivos instalados da skill.

## Instalar e configurar com uma IA

Com Node.js disponível, execute no diretório do projeto de vídeo e selecione seu assistente quando o instalador perguntar.

```sh
npx skills add IvandroMacheque/motion-spec --skill motion-spec
```

Abra o projeto no assistente e envie este pedido. Ele também serve para pedir que o assistente faça a própria instalação.

> Se for preciso, instale a skill `motion-spec` de `IvandroMacheque/motion-spec` neste projeto. Depois abra o `SKILL.md` e faça as perguntas necessárias para adaptar as specs à minha área de atuação e aos meus clientes. Mostre o perfil para eu aprovar antes de salvar.

No primeiro uso, a skill instrui o assistente a perguntar sobre sua área, clientes, público, plataformas, formatos, ferramentas e preferências de motion e áudio. Se algumas respostas já estiverem no projeto, ele usa esse contexto e pergunta pelas lacunas. O assistente apresenta um resumo antes de aplicar as escolhas. Depois de confirmado, o perfil serve para as próximas peças do mesmo projeto.

Se o seu assistente aceitar arquivos em uma conversa, baixe a pasta [`skills/motion-spec/`](skills/motion-spec) e compartilhe seu conteúdo com ele. Peça que siga [`SKILL.md`](skills/motion-spec/SKILL.md) e devolva os modelos preenchidos caso ele só possa responder por chat.

## Configurar manualmente

1. Baixe ou clone o repositório. Dentro do projeto em que você produz o vídeo, crie a pasta `.motion-spec/`.
2. Copie [`perfil.md`](skills/motion-spec/assets/perfil.md), [`motion.md`](skills/motion-spec/assets/motion.md) e [`audio.md`](skills/motion-spec/assets/audio.md) para essa pasta.
3. Substitua `{{PREENCHER}}` nos campos obrigatórios e complete os opcionais que forem úteis. Use `sem preferência` para delegar uma escolha, ou `não se aplica` quando o campo realmente ficar fora do seu formato.
4. Revise os três arquivos e mude `Estado da configuração: rascunho` para `Estado da configuração: confirmado` no `perfil.md`. Se o projeto for público e o perfil tiver dados de clientes, mantenha a pasta fora do controle de versão.
5. Use as referências abaixo junto do seu perfil ao planejar, editar e revisar um vídeo. Se usar uma IA depois, peça que leia o perfil existente ao invocar a skill.

## Referências

- Objetos do nicho, progressão da cena, transições, física e legibilidade. [Motion](skills/motion-spec/references/motion.md)
- Voz, pausas, trilha, efeitos, mixagem e sincronia. [Áudio](skills/motion-spec/references/audio.md)
- Cortes, voz original a 1×, texto fiel à gravação e estabilidade de enquadramento. [Edição com apresentador](skills/motion-spec/references/apresentador.md)
- 17 opções de encenação ligadas a diferentes intenções da fala. [Catálogo de efeitos](skills/motion-spec/references/efeitos.md)

## Skills complementares

Instale as complementares que combinam com o seu trabalho. Para saber quais estão incluídas, quais são instaladas pela fonte original e quando usar cada uma, consulte o [guia de skills complementares](skills/motion-spec/references/skills-complementares.md).
