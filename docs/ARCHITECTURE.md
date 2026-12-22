# Arquitetura — Dream Share!

**Status:** diretrizes preliminares. Stack final depende de decisão na Etapa 2.

## 1. Objetivos arquiteturais

- Evoluir por módulos sem acoplamento desnecessário.
- Manter uma fonte única e confiável para dados persistentes.
- Garantir isolamento entre grupos e participantes.
- Permitir evolução desktop e mobile.
- Facilitar testes, migrations e operação em qualquer computador.
- Evitar segredos e configurações específicas de máquina no Git.

## 2. Direção técnica

- Supabase/PostgreSQL como plataforma de dados e serviços de backend gerenciados, sujeito à confirmação do projeto e configuração.
- Frontend web responsivo, com stack a ser confirmada na Etapa 2.
- Código versionado no GitHub.
- Migrations como histórico reproduzível do schema.
- Testes automatizados para regras de negócio e autorização.
- Ambientes separados para desenvolvimento, homologação e produção.

Não instalar frameworks ou criar a aplicação antes da decisão formal de stack.

## 3. Organização por domínios

Domínios candidatos:
- identidade e perfis;
- grupos e membros;
- convites e permissões;
- patrimônios;
- participações e aportes;
- agenda e utilização;
- financeiro;
- documentos;
- governança e auditoria;
- notificações e relatórios.

Os limites finais serão definidos a partir da especificação funcional.

## 4. Segurança

- Menor privilégio.
- RLS nas tabelas expostas.
- Autorização baseada em associação e papel verificados.
- Segredos exclusivamente em ambiente seguro.
- Service role e chaves secretas nunca no frontend.
- Logs sem dados sensíveis desnecessários.
- Testes de isolamento entre grupos.

## 5. Ambientes

| Ambiente | Uso |
|---|---|
| Local | Desenvolvimento e testes locais |
| Desenvolvimento remoto | Integração compartilhada, dados fictícios |
| Homologação | Validação pré-produção |
| Produção | Dados e usuários reais |

A existência e configuração dos ambientes dependem de autorização e acesso do usuário.

## 6. Git e colaboração

- `main` deve representar estado integrado e verificável.
- Branches de tarefa para mudanças significativas.
- Pull requests para revisão quando aplicável.
- Commits pequenos e rastreáveis.
- Documentação atualizada junto com mudanças relevantes.

## 7. Observabilidade e operação

Planejar logs, métricas, alertas, backups, recuperação e rollback antes do lançamento. Não presumir que um serviço está configurado sem verificar.

## 8. Decisões pendentes

- Framework e versão.
- Estratégia de componentes e estado.
- Estratégia de testes E2E.
- Estratégia de hospedagem e CI.
- Estrutura multi-tenant final.
- Necessidade de Edge Functions.
- Estratégia de armazenamento de arquivos.
