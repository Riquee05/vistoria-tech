# Vistoria Tech

Aplicação web com React, TypeScript e Vite.

## Desenvolvimento local

Requisitos: Node.js e pnpm. Utilize um ambiente de desenvolvimento separado, com dados de teste e autorização para acessar o projeto.

```bash
pnpm install
pnpm dev
```

O arquivo [.env.example](.env.example) contém apenas o modelo de configuração. Crie um arquivo de ambiente local usando configurações de desenvolvimento autorizadas. Não use dados de produção em testes.

## Comandos

```bash
pnpm lint
pnpm build
pnpm preview
```

## Cuidados

- Não versione senhas, tokens privados ou chaves administrativas.
- Mantenha as políticas de acesso do banco de dados revisadas.
- Valide o build em ambiente de teste antes de publicar.
- Compartilhe ou reutilize o projeto somente com as autorizações necessárias.

Este README descreve apenas a execução local. Nenhuma configuração de implantação ou acesso foi alterada.
