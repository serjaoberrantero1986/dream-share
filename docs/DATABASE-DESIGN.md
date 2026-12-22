# Modelo de dados e Supabase — Dream Share!

**Status:** diretrizes, sem schema remoto criado.

## 1. Objetivo

Fazer o Supabase participar desde a fundação do produto. A implementação será incremental: cada funcionalidade persistente deverá ser conectada ao banco quando for desenvolvida, evitando uma fase final de integração de dados fictícios.

## 2. Estratégia

1. Especificar regras e entidades.
2. Aprovar modelo e relacionamentos.
3. Criar migrations versionadas.
4. Aplicar em ambiente local/desenvolvimento.
5. Ativar RLS nas tabelas expostas.
6. Criar políticas específicas.
7. Testar fluxos permitidos e negados.
8. Integrar a funcionalidade à interface.
9. Verificar comportamento e registrar evidências.

## 3. Entidades candidatas

A lista é preliminar e não autoriza criar tabelas automaticamente:
- profiles;
- groups;
- group_members;
- group_invitations;
- assets;
- asset_participants ou estrutura equivalente;
- ownership_interests;
- contributions;
- usage_rules;
- reservations;
- expenses;
- expense_allocations;
- payments;
- documents;
- maintenance_records;
- decisions/votes;
- audit_events.

A modelagem final deve evitar duplicação e representar separadamente propriedade, aportes, uso e decisão.

## 4. Regras de segurança obrigatórias

- RLS em todas as tabelas de schemas expostos.
- Políticas baseadas em identidade autenticada, associação ao grupo e papel autorizado.
- Não usar metadados editáveis pelo usuário como fonte de autorização.
- UPDATE precisa de política SELECT compatível, além de USING e WITH CHECK adequados.
- Views devem ser revisadas quanto a bypass de RLS; quando aplicável, usar security_invoker.
- SECURITY DEFINER não deve ser usado como atalho para resolver problemas de permissão.
- Nunca expor service_role ou secret key em aplicações cliente.
- Acesso a Storage deve ser controlado por políticas próprias.

## 5. Migrations e reprodutibilidade

- Toda mudança de schema deve ser versionada.
- Não editar migrations já aplicadas sem estratégia explícita de correção.
- Validar migrations em ambiente local antes de promover.
- Manter seed com dados fictícios.
- Documentar rollback ou estratégia de correção.
- Não alterar produção sem autorização específica.

## 6. Precisão de dados

Definir tipos adequados para dinheiro, percentuais e datas. Evitar ponto flutuante binário para valores monetários. Especificar arredondamento, moeda e fuso horário na Etapa 2.

## 7. Testes

- Usuário A não acessa grupo de B sem autorização.
- Membro só executa ações permitidas pelo seu papel.
- Convites expirados/revogados não concedem acesso.
- Alterações de participação preservam histórico conforme regra aprovada.
- Rateios e totais conciliam.
- Operações concorrentes não quebram integridade.

## 8. Estado atual

Nenhum projeto Supabase foi selecionado ou alterado nesta inicialização. Não há credenciais no repositório. A criação de projeto, schema, Auth, Storage ou políticas remotas depende de plano prévio e autorização.
