# ZEN Pub — Sistema de Pedidos para Restaurantes

Aplicação web de pedidos para restaurantes e pubs, com visões separadas para cliente, salão, cozinha e bar. Projeto de portfólio construído a partir de um problema real de operação: pedido feito na mesa, dividido entre as pessoas e roteado para quem prepara.

**Demo ao vivo:** https://itallo-carvalho.github.io/Restaurant_Demo_App/

## O problema

Em bar e restaurante pequeno, o pedido passa por garçom, papel e grito pra cozinha. Isso gera erro, demora e conta dividida na calculadora no fim da noite. Este app simula o fluxo completo na tela do celular do cliente, sem precisar instalar nada.

## Funcionalidades

- **App do cliente** — cardápio, carrinho e pedido direto do celular
- **Divisão de conta** — split automático por pessoa
- **Painel da cozinha** — pedidos de comida em tempo real
- **Painel do bar** — drinks e bebidas separados da cozinha
- **Painel do salão** — chamados de garçom e gerente
- **Histórico de pedidos** da mesa
- **Design responsivo** — funciona em celular, tablet e desktop

Use o alternador no canto inferior esquerdo para trocar entre as visões (App, Salão, Cozinha e Bar) e ver o mesmo pedido andando pelo fluxo.

## Stack

- React 18 + TypeScript
- Vite
- Tailwind CSS
- Lucide Icons
- Deploy contínuo no GitHub Pages via GitHub Actions

## Como rodar localmente

```bash
npm install
npm run dev
```

O app abre em `http://localhost:3000`.

Build de produção:

```bash
npm run build
npm run preview
```

## Estrutura

```
src/
├── components/    # Componentes reutilizáveis
├── App.tsx        # Fluxo principal e visões (cliente, salão, cozinha, bar)
├── constants.ts   # Cardápio e dados de exemplo
├── types.ts       # Tipos TypeScript do domínio (pedido, item, mesa)
├── main.tsx       # Entry point
└── index.css      # Estilos globais
```

## Personalização

- **Cardápio:** edite o array `MENU_ITEMS` em `src/constants.ts`
- **Cores do tema:** `tailwind.config.js`
- **Número da mesa:** procure por `tableNumber` no código

## Limitações e próximos passos

Esta é uma demo front-end, sem backend: o estado vive em memória e um refresh limpa os pedidos. Para produção real, os próximos passos seriam:

- Backend com persistência de pedidos (Supabase ou Firebase)
- Autenticação por mesa via QR Code
- Painel administrativo com relatórios de venda
- Impressão de comanda na cozinha

## Autor

Itallo Carvalho — produção farmacêutica (SAP e Cogtive), programando em PHP, Python e SQL, com foco em automação e dados. Anápolis, GO.

## Licença

MIT
