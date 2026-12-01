# Fluxo operacional GMN

## Ciclo de trabalho

1. **Pedido/fila:** ATLAS cria ou encaminha a tarefa com nicho, localidade, quantidade, fonte autorizada e limites vigentes.
2. **Coleta:** Coletor Maps pesquisa somente a fonte aprovada; normaliza e deduplica fichas; preenche contrato de dados; anexa evidências e data de observação.
3. **Portão de qualidade:** Diretor verifica completude mínima, duplicidade, fonte, recência e status de contato. Registros com lacunas ficam pendentes; o coletor não preenche por suposição.
4. **Auditoria:** Auditor SEO usa fatos observados, registra evidências e incertezas, calcula score segundo critérios aprovados e recomenda uma oferta compatível.
5. **Revisão comercial:** Diretor valida relatório e categoria da oferta. Se perfil existente, avaliar otimização/manutenção. Se inexistente ou criação necessária confirmada, avaliar criação/configuração. Se não for possível confirmar, marcar `oferta_pendente`.
6. **Preparação de contato:** gerar mensagem individual em rascunho, com fonte do contato, observação real, link de descadastro/solicitação de não contato quando o canal exigir, e template aprovado. O envio permanece desativado até o proprietário configurar o portão e autorizar a integração.
7. **Resposta:** monitorar apenas a caixa conectada/autorizada. Classificar: interessado, pediu informações, pediu reunião, recusou, descadastro, reclamação, fora de escopo ou incerto. Não negociar fora dos limites.
8. **Proposta:** preparar documento com um dos pacotes aprovados e preço confirmado. Valores, prazo, tributos, renovação e escopo devem vir da tabela comercial autorizada. Sem dados aprovados, não emitir proposta final.
9. **Contrato:** gerar minuta a partir do modelo específico GMN e campos confirmados. Envio, aceite, assinatura, cobrança e início do serviço são etapas separadas; não marcar como fechado sem confirmação registrada.
10. **Onboarding/entrega:** após contrato/aceite confirmados e acessos autorizados, abrir tarefas de implantação e manutenção conforme checklist futuro. Não pedir senha ao cliente; usar convite/compartilhamento por função quando disponível.
11. **Relatório ao ATLAS:** consolidar contagens, etapa, prazo, exceções, aprovações pendentes e indicadores. Não incluir dados pessoais além do necessário.

## Estados do lead

`novo` → `coletado` → `aguardando_qualidade` → `auditado` → `oferta_pendente` ou (`oferta_criacao` / `oferta_manutencao`) → `rascunho_contato` → `contato_aprovado` → `contatado` → `respondeu` → `proposta_pendente_aprovacao` → `proposta_enviada` → `negociacao` → `contrato_minuta` → `contrato_aprovado` → `aceito` → `onboarding` → `ativo`.

Saídas alternativas: `sem_dados`, `descadastro`, `recusado`, `duplicado`, `sem_fit`, `pausado`, `erro_integracao`. Cada transição registra ator, data, razão e evidência mínima. Não avançar estado só porque um agente sugeriu.

## Oferta em árvore de decisão

- Perfil publicamente encontrado e dados suficientes: não oferecer criação; analisar manutenção/otimização.
- Perfil ausente após busca válida em fonte autorizada, mas negócio e elegibilidade confirmados: pode sugerir criação/configuração, sujeito à validação de que o cliente realmente precisa e pode criar/gerenciar perfil.
- Perfil duplicado, suspenso, reivindicação/titularidade incerta, atividade regulada ou endereço/representação duvidosa: `oferta_pendente`; encaminhar para revisão humana, sem promessa de recuperação ou elegibilidade.
- Não foi possível pesquisar: não afirmar que o perfil não existe.

## Métricas operacionais

Leads processados, duplicados, fichas completas, auditorias concluídas, rascunhos preparados, contatos autorizados/enviados, respostas, descadastros, propostas aprovadas, contratos aceitos, erros e tempo por etapa. Não otimizar volume de envio ignorando qualidade, relevância e pedidos de parada.
