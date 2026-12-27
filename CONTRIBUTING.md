# Guia de Contribuição — Finance-SOS

Obrigado pelo interesse em contribuir com os projetos da organização **Finance-SOS**!

## Fluxo de Trabalho

1. Faça um **fork** do repositório ou crie uma branch descritiva a partir de `main` (`feat/...`, `fix/...`, `docs/...`, `refactor/...`).
2. Mantenha as alterações focadas e acompanhadas de testes sempre que alterar lógica de negócio ou segurança.
3. Antes de abrir o Pull Request, execute as validações locais do projeto:
   - `npm run lint` (verificação estática TypeScript `strict: true`)
   - `npm test` (suíte de testes Vitest, quando aplicável)
   - `npm run build` (build de produção sem erros)

## Padrão de Commits

Utilizamos **Conventional Commits** em inglês ou português claro:

- `feat:` nova funcionalidade;
- `fix:` correção de bug;
- `docs:` alterações de documentação;
- `refactor:` refatoração sem mudança de comportamento;
- `test:` adição ou atualização de testes;
- `chore:` manutenção, CI e dependências

## Segurança & Privacidade (LGPD)

- **Nunca** inclua chaves, tokens, senhas ou dados pessoais reais em commits, logs ou testes.
- Qualquer alteração em autenticação, APIs, persistência local ou consentimento deve preservar os controles de segurança e LGPD do projeto.
- Para reportar vulnerabilidades, siga a [Política de Segurança](./SECURITY.md) — **nunca** use issues públicas.
