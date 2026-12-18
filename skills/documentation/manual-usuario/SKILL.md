---
name: manual-usuario
description: "Use when creating step-by-step user manuals with screenshots for non-technical end users. Use ONLY when the audience is end users, not developers."
---

# Manual do Usuário

Cria manuais simples, com telas reais e linguagem acessível, para quem usa o
sistema no dia a dia e não tem conhecimento de T.I.

## Objetivo

Produzir um material que permita a uma pessoa executar tarefas comuns sem
precificar ajuda do time de tecnologia — com passos curtos, imagens no lugar
certo e um PDF enxuto para imprimir ou compartilhar.

## Fluxo de Trabalho

1. Identificar o sistema, o público (atendente, gerente, administrador) e os canais (web, PDF).
2. Levantar os fluxos reais no build de produção; nunca inventar telas ou botões.
3. Gerar capturas com **dados de demonstração** — jamais usar dados de clientes reais.
4. Mapear permissões por perfil e abrir o manual com uma tabela "quem pode fazer o quê".
5. Escrever passo a passo numerado: uma ação por passo e palavras do cotidiano do negócio.
6. Inserir só imagens que explicam o passo, com legenda e texto alternativo descritivo.
7. Acrescentar dicas rápidas, glossário e os problemas mais comuns (senha, duplicidade, sem internet).
8. Conferir leitura em 390 px e 768 px, sem rolagem horizontal.
9. Gerar PDF enxuto a partir do HTML e linkar manual, PDF e vídeo no README do projeto.
10. Pedir revisão a alguém do negócio antes de publicar.

## Critérios de Qualidade

- [ ] Público e permissões aparecem no começo.
- [ ] Cada passo começa com uma ação verificável.
- [ ] Linguagem sem jargão de T.I.
- [ ] Imagens são contextuais, cortadas de forma limpa e com `alt` útil.
- [ ] Nenhum dado real de cliente aparece.
- [ ] Dicas e glossário fecham o manual.
- [ ] PDF tem poucas páginas e texto legível.
- [ ] Links para manual, PDF e vídeo funcionam no README.
- [ ] Revisado por uma pessoa do negócio.

## Limitações

- Não documenta API, código ou arquitetura (usar `@doc-writer`).
- Não substitui `@linguagem-simples` nem `@acessibilidade-documentos` quando o foco é acessibilidade.
- Não produz vídeo narrado (usar `@video-tutorial`).
- Não promete recurso que não existe, como criar venda sem internet.
- Não publica nem faz deploy sem autorização.

## Casos de Uso

- Sistema novo com equipe não técnica.
- Treinamento de atendentes e gerentes.
- Atualização do manual depois de mudança de tela.
- Material de apoio para tablets e celulares na loja.

## Exemplos

### Exemplo 1

**Entrada:** sistema de ótica com login, visão geral, clientes, vendas e baixa de parcelas; público atendente e gerente.

**Saída esperada:** manual com tabela de perfis, 6 seções numeradas, 5 capturas de demonstração, glossário, PDF de ~11 páginas e links no README do projeto.

### Exemplo 2

**Entrada:** tela de cadastro passou a avisar telefone duplicado.

**Saída esperada:** novo parágrafo no passo de cadastro explicando "usar cadastro existente" ou "continuar mesmo assim", com captura atualizada e dicas revisadas.

---

*Referências recomendadas: `@linguagem-simples`, `@acessibilidade-documentos`, `@video-tutorial`.*
