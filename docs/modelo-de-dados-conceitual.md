# Modelo de dados conceitual — Transparência-IA

**Status:** área existente do SIAFIC-IA, rota `/gestor/transparencia` no painel único. Este repositório guarda só a documentação pública; o código fica no repositório do SIAFIC-IA. Sem alegação de contratação ou validação formal com a Prefeitura. Modelo conceitual inicial, sem esquema físico.

## Entidades candidatas (a validar)

Derivadas dos módulos do catálogo:

- receitas, despesas e execução orçamentária;
- licitações, contratos e fornecedores;
- quadro de pessoal e remuneração, observadas as regras;
- obras, convênios e transferências;
- exportação em formatos abertos;
- histórico de atualização e origem dos dados;
- painel de qualidade e completude;

## Diretrizes

- Identificadores estáveis e histórico de alterações (auditoria).
- Dados pessoais minimizados, com base legal, retenção e controle de acesso (LGPD).
- Referências a outros sistemas por identificador e API, sem duplicar cadastros mestres.
- Estados e transições explícitos para processos com prazo ou decisão administrativa.
- Exportação em formatos abertos quando a informação for pública.

O detalhamento (entidades, atributos, relacionamentos, dicionário de dados) é etapa da validação de escopo, antes da implementação.

---

**BRASMASTER**
<!-- Rodapé institucional exigido em todos os sistemas. CNPJ e contato: a inserir após confirmação — não inventar. -->
