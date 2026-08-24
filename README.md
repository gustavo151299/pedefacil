# PedeFácil

Sistema de gestão para restaurantes, em produção. Cobre o ciclo inteiro do pedido:
cardápio online, pagamento, cozinha, salão, entrega, estoque, financeiro e emissão fiscal.

**Case study com as telas do sistema:** https://gustavo151299.github.io/pedefacil/

## Sobre

Projeto e código de uma pessoa. Arquitetura multi-tenant, uma base de dados atendendo
várias lojas com isolamento por loja. Roda na AWS em dois nós atrás de balanceador,
com banco gerenciado, cache em memória e deploy sequencial para atualizar sem fechar a loja.

Alguns pontos que valem destaque:

- **Multi-tenant desde a primeira tabela**, com a fronteira da loja carregada no token de sessão.
- **Credenciais cifradas em repouso** (AES-256-GCM) por loja: chaves de pagamento, tokens e certificado digital.
- **Emissor fiscal próprio**, integrado direto à SEFAZ, com geração do XML no layout 4.00, assinatura digital e QR Code do cupom.
- **Divisão automática do pagamento** entre loja e plataforma na mesma transação, com conciliação e estorno.
- **WhatsApp pela API oficial** e integração com o iFood.

## Stack

TypeScript, NestJS, React, PostgreSQL, TypeORM, Redis, Docker, AWS, Vite, Nginx.

## Código-fonte

O repositório do produto é privado. Esta página existe para mostrar o trabalho
sem expor infraestrutura ou dados de cliente. As telas usam dados de demonstração.
