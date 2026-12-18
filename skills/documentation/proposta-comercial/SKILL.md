---
name: proposta-comercial
description: "Use when drafting commercial proposals and quotes for clients. Use ONLY when the task is about commercial docs, not technical docs or user manuals."
---

# Proposta Comercial

Escreve propostas e orçamentos que um dono de negócio entende de primeira,
com escopo claro, prazo honesto e provas reais — sem jargão e sem promessa
inventada.

## Objetivo

Transformar um diagnóstico em um documento que o cliente consiga aprovar:
ele sabe o que será entregue, o que fica de fora, quanto tempo leva, o que
precisa da parte dele e o que acontece depois da entrega.

## Fluxo de Trabalho

1. Ouvir o negócio: problema, objetivo e como o cliente descreve o sucesso.
2. Confirmar o que existe hoje (sistema, dados, acessos, restrições) antes de propor.
3. Escrever o desafio na linguagem do cliente, não na linguagem do desenvolvedor.
4. Listar entregáveis concretos e, no mesmo bloco, o que está fora de escopo.
5. Descrever as etapas: diagnóstico → escopo → execução → entrega → acompanhamento.
6. Estimar prazo com folga e condicionar a acessos, conteúdo e aprovações.
7. Informar investimento somente se o valor foi autorizado; senão, usar "a definir".
8. Definir critérios de aceite objetivos, garantia e suporte pós-entrega.
9. Usar cases reais com classificação honesta (proposta não é entrega; não inventar métricas).
10. Revisar o texto em voz alta, remover termos técnicos e registrar a aprovação final.

## Critérios de Qualidade

- [ ] O problema aparece com as palavras do cliente.
- [ ] Escopo e fora de escopo estão explícitos.
- [ ] Entregáveis são verificáveis, não adjetivos.
- [ ] Prazo tem condicionantes claros.
- [ ] Valor é autorizado ou marcado como "a definir".
- [ ] Critérios de aceite e garantia existem.
- [ ] Cases estão classificados com honestidade.
- [ ] Sem jargão, sem números inventados.
- [ ] Sem dados confidenciais de outros clientes.
- [ ] Aprovada por quem decide antes de ser enviada.

## Limitações

- Não substitui documentação técnica (usar `@doc-writer`).
- Não cria manual de usuário (usar `@manual-usuario`).
- Não inventa preço, prazo, referência ou depoimento.
- Não expõe dados de clientes anteriores sem autorização escrita.
- Não é contrato jurídico; revisão jurídica fica com o responsável.

## Casos de Uso

- Proposta depois de reunião de diagnóstico.
- Orçamento para site, sistema, aplicativo ou automação.
- Apresentação comercial para dono de negócio local.
- Revisão de proposta antiga antes de reenviar.

## Exemplos

### Exemplo 1

**Entrada:** locadora de motos quer site com planos e contato pelo WhatsApp; valor ainda não definido pelo fundador.

**Saída esperada:** proposta com desafio em linguagem simples, 3 entregáveis, prazo condicionado ao envio de fotos e textos, investimento "a definir após diagnóstico", garantia de 90 dias e um case de landing page como prova.

### Exemplo 2

**Entrada:** proposta anterior prometia "integração com o ERP" sem escopo detalhado.

**Saída esperada:** item movido para "fora de escopo desta etapa", com frase clara de que a integração será avaliada em diagnóstico separado.

---

*Referências recomendadas: `@linguagem-simples`, `@palestras`, `@manual-usuario`.*
