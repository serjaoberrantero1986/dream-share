# Protocolo de execução e validação

Este protocolo vale para toda tarefa de produto, design, código, banco de dados, infraestrutura, documentação e publicação.

## 1. Antes de executar

Apresentar ao usuário:
1. O que será feito.
2. Por que será feito.
3. Escopo e entregáveis.
4. Arquivos, tabelas, serviços e ambientes afetados.
5. Dependências e pré-requisitos.
6. Riscos e possibilidade de reversão.
7. Testes e critérios de aceite.
8. O que exige aprovação específica.

Não executar alterações externas ou destrutivas antes de obter a autorização necessária.

## 2. Durante a execução

- Dividir o trabalho em entregas verificáveis.
- Não ocultar erros ou limitações.
- Pedir decisão quando surgir ambiguidade relevante.
- Não ampliar escopo silenciosamente.
- Manter documentação e status coerentes.
- Não afirmar sucesso sem retorno verificável.

## 3. Depois da execução

Apresentar relatório com:
- resumo do que foi feito;
- arquivos e recursos alterados;
- commits e links, quando existirem;
- testes executados e resultado;
- pendências e bloqueios;
- riscos remanescentes;
- estado da etapa;
- próxima ação proposta.

## 4. Estados

| Estado | Significado |
|---|---|
| Não iniciada | Nenhuma execução começou |
| Em andamento | Execução autorizada e em curso |
| Aguardando validação | Entrega técnica apresentada, aceite do usuário pendente |
| Concluída | Critérios de aceite verificados e aceite registrado |

## 5. Ajustes finos e reabertura

O usuário pode pedir ajustes em qualquer etapa. Registrar:
- item a ajustar;
- motivo;
- impacto;
- testes necessários;
- versão/revisão.

Uma etapa concluída pode ser reaberta sem apagar o histórico nem invalidar automaticamente as etapas seguintes. Se a alteração afetar dependências, apontar quais etapas precisam ser revalidadas.

## 6. Commit e push

- Antes de um conjunto significativo de alterações, informar a estratégia de branch e commit.
- Revisar diff e arquivos sensíveis.
- Executar verificações aplicáveis.
- Fazer commit com mensagem descritiva.
- Fazer push apenas para a branch pretendida.
- Informar SHA e link do commit.
- Não confundir commit/push com aceite funcional.

## 7. Serviços externos

Para Supabase, GitHub, Vercel, domínios, e-mail, armazenamento ou cobrança:
- declarar exatamente o que será alterado;
- indicar ambiente;
- identificar efeitos e riscos;
- solicitar autorização quando necessário;
- verificar o resultado após a operação;
- registrar como reverter, quando possível.

## 8. Regra de parada

Ao finalizar a etapa ou atingir um bloqueio, parar e apresentar o relatório. Não iniciar a etapa seguinte automaticamente quando houver validação pendente.
