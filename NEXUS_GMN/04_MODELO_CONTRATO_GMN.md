# Minuta-base — prestação de serviço GMN (para revisão)

**Rascunho estrutural. Não é contrato pronto para assinatura.** O proprietário deve preencher os campos comerciais, confirmar o modelo operacional e obter revisão jurídica antes de usar. Não incluir termos sobre acesso, verificação, propriedade, renovação ou resultados sem validação.

## Partes

**CONTRATANTE:** `{{NOME_CLIENTE}}`, `{{IDENTIFICACAO_CLIENTE}}`, endereço `{{ENDERECO_CLIENTE}}`.

**CONTRATADO:** `{{NOME_PRESTADOR}}`, `{{IDENTIFICACAO_PRESTADOR}}`, endereço `{{ENDERECO_PRESTADOR}}`.

## 1. Objeto e plano contratado

Este instrumento tem por objeto os serviços de `{{TIPO_SERVICO: CRIACAO_CONFIGURACAO | OTIMIZACAO_MANUTENCAO | DIAGNOSTICO}}` para o estabelecimento `{{NOME_ESTABELECIMENTO}}`, localizado em `{{LOCAL}}`, referente ao Perfil da Empresa no Google identificado por `{{URL_OU_ID_PERFIL}}` (se existente), conforme o escopo e limites do Anexo A.

## 2. Escopo e exclusões

O contratado executará apenas `{{ENTREGAVEIS}}`, nas frequências e limites `{{FREQUENCIA_E_LIMITES}}`. Não estão incluídos `{{EXCLUSOES}}`. Serviço adicional requer aprovação escrita e ajuste comercial antes da execução.

## 3. Dados, acessos e cooperação

O contratante fornece informações verdadeiras e materiais com direitos/autorização de uso, designa representante e concede acesso pelo mecanismo oficial de menor privilégio disponível quando necessário. Senhas não devem ser enviadas por e-mail/chat. O contratado não garante elegibilidade, verificação ou decisões do Google. Mudanças que afetem identidade, endereço, categoria, titularidade ou informações sensíveis do perfil dependem de confirmação do contratante.

## 4. Preço e pagamento

Implantação: `{{VALOR_IMPLANTACAO}}`. Recorrência: `{{VALOR_RECURRENTE}}` por `{{CICLO}}`. Condições: `{{FORMA_E_DATAS_PAGAMENTO}}`. Valores e condições só podem ser preenchidos a partir de proposta aprovada pelo proprietário e aceita pelo cliente.

## 5. Prazo e início

Vigência a partir de `{{DATA_INICIO}}`, com prazo inicial `{{PRAZO}}`. A contagem de atividades dependentes de dados ou acesso começa após o recebimento dos itens necessários. Pendências serão registradas e comunicadas.

## 6. Sem garantia de resultados

O serviço consiste nas atividades descritas no Anexo A. Não há garantia de posição em buscas, volume de contatos, vendas, receita, avaliação, verificação ou decisão de plataforma. Relatórios descrevem observações e métricas disponíveis na fonte autorizada.

## 7. Conteúdo e aprovações

O cliente aprova previamente informações, materiais e alterações do perfil quando indicado no Anexo A. O contratado não publica afirmações não fornecidas/confirmadas. Regras para respostas a avaliações, postagens e alterações devem especificar se cada item exige aprovação prévia.

## 8. Privacidade e confidencialidade

As partes usarão dados e acessos somente para executar o escopo, limitarão o acesso às pessoas necessárias e observarão obrigações de privacidade aplicáveis, detalhadas após revisão jurídica. Definir canal para incidente, retenção, devolução/exclusão e subcontratados em cláusula final revisada.

## 9. Vigência, renovação e cancelamento

`{{REGRA_VIGENCIA_RENOVACAO_CANCELAMENTO}}`. Não preencher renovação automática, multa ou aviso prévio sem aprovação expressa e revisão jurídica.

## 10. Encerramento e assinatura

Ao encerrar, `{{PROCEDIMENTO_DE_ENCERRAMENTO_E_ACESSOS}}`. Foro, assinatura eletrônica e demais cláusulas: `{{PENDENTE_REVISAO_JURIDICA}}`.

## Anexo A — escopo selecionado

- Plano: `{{PLANO_ID_E_VERSAO}}`
- Entregáveis e frequência: `{{ENTREGAVEIS}}`
- Limites e responsabilidades do cliente: `{{LIMITES_E_DEPENDENCIAS}}`
- Itens fora do escopo: `{{EXCLUSOES}}`
- Preço e condição: `{{CONDICAO_COMERCIAL_APROVADA}}`
- Aprovação do cliente: `{{MECANISMO_DE_APROVACAO}}`

`{{CIDADE}}, {{DATA}}.`

`{{ASSINATURA_CLIENTE}}` · `{{ASSINATURA_PRESTADOR}}`

### Controles para geração

- Nunca emitir arquivo final se houver `{{...}}`, preço em branco, plano não aprovado ou dados divergentes.
- Gerar variantes distintas para criação/configuração, manutenção e diagnóstico; evitar cláusulas condicionais ambíguas.
- Contrato imutável para o lead: correções são tratadas por nova versão revisada, não por edição livre. Os campos de identificação e assinatura devem seguir o método de assinatura escolhido.
- Preservar histórico, versão do catálogo, aprovadores e hash/identificador do documento.
- Obter revisão jurídica antes de adotar como instrumento comercial.
