# Plano frontend — refletir a janela configurada no painel e no agendamento

## Modo

- Feature: correção da janela de agendamento configurável 30/60 dias
- `use_azure_devops`: false
- Azure DevOps não será usado; o rastreamento ficará nos artefatos locais em `IA/`.

## Diagnóstico

O painel envia `bookingAdvanceWindowDays` no PATCH e o calendário público calcula `maxDate` a partir do perfil público. Porém, após o salvamento, `auth.refetchCurrentUser()` atualiza o tenant com a resposta de `/auth/me`, que atualmente não traz o campo. O estado volta ao fallback de 30 dias.

## Escopo frontend

1. Atualizar o tipo/contexto de autenticação para tratar o campo como parte obrigatória do tenant retornado após o backend corrigido, mantendo fallback 30 somente para dados antigos.
2. Após salvar, usar a resposta do PATCH ou o `/auth/me` atualizado para manter 60 no estado local sem sobrescrever com fallback.
3. Confirmar que o perfil público usado pelo calendário contém `bookingAdvanceWindowDays` antes de montar `maxDate`.
4. Garantir que o calendário permita navegar até o mês/dia correspondente ao limite de 60 dias.
5. Garantir que a query de datas públicas seja refeita quando o serviço, mês ou limite mudar, sem cache antigo de 30 dias.
6. Adicionar testes de componente para:
   - configuração 30 renderizar limite de 30;
   - configuração 60 renderizar e consultar datas até 60;
   - alterar para 60, salvar, refazer carregamento e continuar exibindo 60;
   - impedir seleção visual além do limite;
   - exibir erro do backend quando uma data inválida for solicitada.
7. Executar E2E com tenant configurado em 60, verificando navegação, datas disponíveis, slots e tentativa de booking no limite.

## Critérios de aceite frontend

- O painel mantém a opção 60 após salvar e recarregar.
- O cliente consegue visualizar e selecionar datas até 60 dias à frente quando o tenant está configurado em 60.
- O cliente não consegue selecionar datas além do limite configurado.
- A tela continua funcionando com tenants legados/default 30.
- Loading, erro e ausência de datas permanecem tratados.

## Riscos

- Query cacheada pode exigir invalidação explícita após mudança de tenant.
- O limite visual não substitui a validação do backend.
