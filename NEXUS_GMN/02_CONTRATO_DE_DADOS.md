# Contrato de dados entre agentes

Todo registro de lead usa um identificador interno estável. Campos desconhecidos ficam `null` com `status_campo`; não substituir ausência por valor padrão.

```json
{
  "lead_id": "uuid",
  "empresa": {"nome": null, "categoria": null, "endereco_publico": null, "bairro": null, "cidade": null, "uf": null, "site": null, "perfil_url": null, "perfil_id": null},
  "contato": {"email": null, "telefone_publico": null, "canal": null, "fonte_contato": null, "status_autorizacao": "nao_verificado", "nao_contatar": false},
  "observacoes_gmn": {"status_perfil": "nao_verificado", "nota": null, "total_avaliacoes": null, "respostas_observadas": null, "fotos_observadas": null, "horarios_observados": null, "link_contato_observado": null, "postagens_observadas": null},
  "origem": {"provedor": null, "url_fonte": null, "metodo_autorizado": null, "coletado_em": null, "evidencias": []},
  "qualidade": {"status": "pendente", "campos_nao_verificados": [], "duplicidade_com": null},
  "auditoria": {"score": null, "versao_metodo": null, "pontos_fortes": [], "achados": [], "recomendacoes": [], "limites": []},
  "oferta": {"tipo": "pendente", "plano_id": null, "preco_aprovado": null, "prazo": null},
  "funil": {"status": "novo", "historico": [], "proxima_acao": null, "dono": null},
  "email": {"thread_id": null, "rascunho_id": null, "status": "nao_preparado", "ultima_resposta_em": null, "classe_resposta": null},
  "consentimento_e_supressao": {"base_de_contato_revisada": false, "nao_contatar_em": null, "motivo": null}
}
```

## Semântica obrigatória

- `status_perfil`: `encontrado`, `nao_encontrado_apos_busca`, `nao_verificado`, `incerto`.
- `status_autorizacao`: `autorizado`, `publico_fonte_aprovada`, `fornecido_pelo_lead`, `nao_verificado`, `nao_autorizado` — os valores descrevem a origem/estado; não presumem base jurídica.
- `respostas_observadas`: contagem/recorte e data, nunca conclusão de ranqueamento.
- Para cada achado, incluir `descricao`, `fato_ou_inferencia`, `evidencia`, `confianca`, `data` e `impacto_potencial`.
- Score deve guardar pesos/versão e não pode substituir explicação. Não comparar cidades/segmentos sem dados comparáveis.
- Emails, documentos, nomes de contato e respostas só são acessíveis aos agentes e usuários que precisam deles; política de retenção precisa ser definida antes do uso real.
