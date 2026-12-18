---
name: video-tutorial
description: "Use when producing narrated tutorial videos with slides, TTS and ffmpeg. Use ONLY when the task is about tutorials, not slide-only presentations."
---

# Vídeo Tutorial

Produz um vídeo curto e narrado, com texto na tela e capturas reais do produto,
para treinar equipes sem exigir que elas leiam documentação técnica.

## Objetivo

Gerar um MP4 com 5 a 10 blocos, narração em português e imagens de
demonstração, reaproveitando o manual do projeto e mantendo o vídeo legível
mesmo com o som desligado.

## Fluxo de Trabalho

1. Definir público, objetivo e roteiro em blocos curtos, um passo por bloco.
2. Reunir telas reais do produto com **dados de demonstração**; nunca gravar dados de clientes.
3. Gerar slides 1920x1080 com título, poucos bullets e uma imagem por bloco.
4. Escrever a narração em frases curtas, uma por slide, sem jargão de T.I.
5. Sintetizar com `narrar --voice pt-BR-FranciscaNeural --text "..." --write-media slide.mp3` (o comando usa `edge-tts` e precisa de internet).
6. Escolher a voz: `pt-BR-FranciscaNeural` (padrão), `pt-BR-AntonioNeural` ou `pt-BR-ThalitaMultilingualNeural`.
7. Medir cada MP3 com `ffprobe` e montar um vídeo por slide: imagem fixa + áudio + ~0,8 s de folga.
8. Concatenar as partes com `ffmpeg -f concat -safe 0 -i parts.txt -c copy saida.mp4` e conferir codecs (h264/aac).
9. Validar legibilidade do texto em 390 px e na miniatura; ajustar a fonte se preciso.
10. Salvar em `docs/manual-usuario/`, linkar no README e registrar voz/duração no handoff.

## Critérios de Qualidade

- [ ] Roteiro tem uma ideia por bloco e linguagem simples.
- [ ] Texto na tela e narração dizem a mesma coisa.
- [ ] Imagens são reais, contextuais e usam dados de demonstração.
- [ ] Nenhum dado de cliente real aparece.
- [ ] Áudio é pt-BR e com volume consistente.
- [ ] Duração de cada slide foi medida antes de montar.
- [ ] MP4 sai em 1920x1080, h264/aac, com `+faststart`.
- [ ] `ffprobe` confirma duração e streams.
- [ ] Vídeo está linkado no manual e no README do projeto.
- [ ] Publicação foi autorizada.

## Limitações

- Não substitui o manual em PDF (usar `@manual-usuario`).
- Não faz edição complexa: cortes, trilha musical ou legendas SRT.
- Não gera narração sem internet; o TTS usa voz online.
- Não promete gravação de tela com dados reais.
- Não publica nem faz deploy sem autorização.

## Casos de Uso

- Tutorial de sistema interno para atendentes.
- Treinamento de gerentes e administradores.
- Demonstração rápida de um produto entregue.
- Atualização de vídeo após mudança de tela.

## Exemplos

### Exemplo 1

**Entrada:** 7 passos (entrar, visão geral, clientes, nova venda, baixar parcela, dicas) e manual com capturas de demonstração.

**Saída esperada:** MP4 de ~1min47s, 1920x1080, voz Francisca, slides com texto e telas demo, salvo em `docs/manual-usuario/` e linkado no README e no PDF.

### Exemplo 2

**Entrada:** narração de 18 s em um slide, com imagem de 800x500.

**Saída esperada:** parte de 18,8 s (áudio + 0,8 s), imagem centralizada em fundo 1920x1080, codecs h264/aac conferidos com `ffprobe` antes do concat.

---

*Referências recomendadas: `@manual-usuario`, `@linguagem-simples`, `@doc-writer`.*
