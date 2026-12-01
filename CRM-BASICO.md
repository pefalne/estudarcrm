# CRM: o básico

CRM (Customer Relationship Management) é o jeito de organizar o relacionamento com clientes: quem são, em que ponto estão e qual o próximo passo.

## Peças principais
- **Contato:** pessoa ou empresa, com nome, telefone, e-mail e origem (indicação, Instagram, Google).
- **Funil:** etapas que o contato percorre. Exemplo: Novo → Conversa → Proposta → Fechado / Perdido.
- **Atividade:** ligação, mensagem ou reunião, sempre com data e responsável.
- **Próximo passo:** toda oportunidade aberta precisa ter uma ação e um prazo.

## Métricas simples
- Taxa de conversão por etapa (quantos passam de uma etapa para a outra).
- Tempo médio até fechar.
- Origem que mais traz clientes.

## Modelo mínimo de dados
| Tabela | Campos |
|---|---|
| contatos | id, nome, telefone, email, origem, criado_em |
| oportunidades | id, contato_id, etapa, valor, responsavel, proximo_passo, prazo |
| atividades | id, oportunidade_id, tipo, descricao, feito_em |
