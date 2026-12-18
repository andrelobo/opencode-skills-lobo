---
name: documentos-projeto
description: "Use when writing README, HANDOFF, ADRs and project state docs. Use ONLY when the task is about project operations, not API or code reference."
---

# Documentos do Projeto

Mantém README, HANDOFF, AGENTS e ADRs como fonte de verdade operacional de um
projeto de software — especialmente quando o trabalho volta em outra máquina.

## Objetivo

Deixar claro **onde o projeto está agora**, o que já foi decidido, o que não
deve ser repetido e quais comandos realmente passam, separando estado atual de
histórico para ninguém agir sobre informação velha.

## Fluxo de Trabalho

1. Ler as fontes atuais (`AGENTS.md`, `README.md`, `HANDOFF.md`, `git log`, `git status`).
2. Colocar no topo do handoff uma seção "LEIA PRIMEIRO" com data, commit, URLs e regras duras.
3. Marcar explicitamente o conteúdo abaixo como histórico.
4. Registrar números e datas com origem e data da medição (snapshot), não como verdade eterna.
5. Escrever os comandos que passaram de fato: typecheck, lint, build, testes.
6. Documentar armadilhas ambientais (portas, variáveis, deploy) e onde estão os segredos — sem mostrar valores.
7. Criar ADR só para decisão arquitetural, seguindo o template do projeto quando existir.
8. Atualizar os documentos irmãos apontados pelo README/handoff para não deixar contagem velha.
9. Evitar auto-referência a "último commit" em arquivo que será commitado: use "commits recentes" e `git log`.
10. Validar links locais, datas, números e o diff antes de commitar; publicar só com autorização.

## Critérios de Qualidade

- [ ] Estado atual aparece no topo e é datado.
- [ ] Histórico está marcado como histórico.
- [ ] Números dizem de onde e quando vieram.
- [ ] Regras de escrita em produção são explícitas.
- [ ] Comandos-listados foram executados.
- [ ] Nenhuma credencial ou dado sensível aparece.
- [ ] Links locais existem.
- [ ] Documentos históricos (`specs/`, por exemplo) estão sinalizados.
- [ ] Documentos irmãos foram ajustados na mesma mudança.
- [ ] Diff revisado com `git diff --check`.

## Limitações

- Não substitui `@doc-writer` para referência de API ou código.
- Não gera changelog (usar `@changelog`).
- Não executa deploy, escrita em banco nem outras operações em produção.
- Não toma decisão arquitetural sem ADR e aprovação.
- Não inventa métrica, data ou comando "que deve funcionar".

## Casos de Uso

- Retomar projeto em outra máquina ou por outra pessoa.
- Passar bastão (handoff) após sessão longa.
- Onboarding de novo developer ou agente.
- Auditoria do que já foi autorizado em produção.

## Exemplos

### Exemplo 1

**Entrada:** projeto Angular + API Next.js com dois backfills já aplicados e um manual novo.

**Saída esperada:** `HANDOFF.md` com "LEIA PRIMEIRO" datado, aviso de não repetir backfills, URLs de produção, `AGENTS.md` com regras duras e `README.md` linkando manual/PDF/vídeo.

### Exemplo 2

**Entrada:** handoff diz "último commit é X", mas um commit novo acabou de ser feito.

**Saída esperada:** texto trocado para "commits recentes: X e Y; confirme o hash com `git log`", evitando que o próprio documento se desatualize.

---

*Referências recomendadas: `@doc-writer`, `@changelog`, `@git-workflow`.*
