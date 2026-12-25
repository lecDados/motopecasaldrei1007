# 🏍️ Aldrei Moto Peças — Gestão de Oficina

Sistema de gestão feito sob medida para a oficina de um conhecido, pensado para o dia a dia dele. **Projeto vendido e entregue ao cliente.**

## ✨ O que o sistema faz

- **Início:** resumo de serviços, vendas, ganhos e estoque baixo
- **Serviços:** registro com cliente, dados da moto, quilometragem, peças usadas e forma de pagamento
- **Produtos:** cadastro com valores de compra e venda
- **Estoque:** entradas, saídas e itens em falta
- **Contas:** pagamento das contas do mês, descontadas do valor arrecadado
- **Relatórios:** faturamento, lucro aproximado, peças mais vendidas e serviços mais realizados
- **Exportação em CSV** de produtos, estoque, serviços, contas e relatórios

## 🛠️ Tecnologias

React, TypeScript, TanStack Start, Tailwind CSS e Supabase.

Desenvolvido com o apoio do Lovable e do Claude.

## 🚀 Como rodar

Requer Node.js 22.12 ou superior.

```bash
git clone https://github.com/lecDados/motopecasaldrei1007.git
cd motopecasaldrei1007
npm install
npm run dev
```

Para usar outro banco, crie um projeto no Supabase, aplique os arquivos de `supabase/migrations/` e atualize o `.env`.

> Os ganhos do dia, da semana e do mês e o histórico de contas ficam salvos no navegador, e não no banco de dados.
