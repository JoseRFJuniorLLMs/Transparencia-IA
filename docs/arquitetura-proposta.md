# Arquitetura atual e proposta — Transparência-IA

**Status:** área existente do SIAFIC-IA, rota `/gestor/transparencia` no painel único. Este repositório guarda só a documentação pública; o código fica no repositório do SIAFIC-IA. Sem alegação de contratação ou validação formal com a Prefeitura.

**Pilha de verdade:** FastAPI, PostgreSQL (banco `prefeitura`, um esquema por sistema) e React com o visual do EscolaIA. Abre pelo painel único; a entrada única liga a conta da prefeitura aos sistemas sem trocar as contas, papéis e segundo fator de cada um.

1. **Identidade e acesso:** autenticação, perfis, permissões e trilha de acesso.
2. **Integração:** API Gateway, APIs versionadas e mensageria quando necessária.
3. **Processos:** workflow, prazos, notificações e documentos, quando aplicável ao domínio.
4. **Dados:** banco do domínio, catálogo de dados, retenção e cópias de segurança.
5. **Auditoria:** trilhas verificáveis e histórico de eventos; HeraclitusDB pode ser avaliado como componente de auditoria após validação de requisitos, desempenho, segurança e operação.
6. **IA:** serviços isolados, avaliação de qualidade, logs, proteção de dados e aprovação humana. busca em linguagem natural e explicação de indicadores com referência aos dados de origem.
7. **Experiência:** portal web responsivo e interfaces móveis adequadas ao trabalho de campo e à conectividade disponível.

## Domínio

consolidar e publicar informações públicas municipais de forma pesquisável e compreensível.

---

**BRASMASTER**
<!-- Rodapé institucional exigido em todos os sistemas. CNPJ e contato: a inserir após confirmação — não inventar. -->
