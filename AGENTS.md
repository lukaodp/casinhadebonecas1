# AGENTS.md

## Visão geral

Site estático de uma página (landing page) para venda de kit digital de casinhas de boneca em papel imprimível.

## Estrutura

```
/
├── index.html       # Página única de vendas (HTML + CSS + JS inline)
├── netlify.toml     # Configuração do Netlify (publish = ".")
└── README.md
```

## Decisões

- **Página estática pura**: todo o CSS e JS estão inline no `index.html`. Não há framework, bundler ou dependências de build.
- **Sem backend**: todos os pagamentos redirecionam para links externos (pay.wiapy.com).
- **`publish = "."`** no `netlify.toml`: o diretório raiz é servido diretamente.

## Conteúdo

- Barra de urgência, notificação de compra recente
- Hero com vídeo do YouTube incorporado (9:16)
- Seção de benefícios, bônus, planos de preço (R$5,90 e R$14,90)
- Depoimentos, FAQ accordion, garantia de 7 dias
- Modal de order bump ao clicar em "Comprar por R$5,90"
- Idioma: Português Brasileiro
