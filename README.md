# mini-mall

Caixa (PDV) e gestão para pequenos comércios, instalado no computador da loja. Vende mesmo sem internet.

> Este repositório só distribui o instalador e as atualizações para as lojas que usam o sistema. O código é privado, e o uso depende de licença.

## O que faz

- **Caixa:** venda por unidade ou por peso, leitor de código de barras, pagamento dividido, troco e notinha em impressora térmica
- **Abertura e fechamento:** fundo de caixa, sangria, reforço e conferência de valores
- **Fiado:** compras e pagamentos por cliente, com limite opcional
- **Entregas e cupons de desconto**
- **Estoque e despesas:** entradas, ajustes, contas fixas e gerais
- **Relatórios:** resultado do mês, mais vendidos e exportação em PDF e planilha
- **Acesso:** perfis de sócio e vendedor, PIN por pessoa, verificação em duas etapas opcional e registro de auditoria
- **Backup:** automático no fechamento do caixa, com cópia opcional no Google Drive

## Licença

Cada computador usa uma chave própria, assinada digitalmente e conferida sem internet. As renovações entram sozinhas, pelo repositório [mini-mall-renovacoes](https://github.com/igorttosta/mini-mall-renovacoes).

Quer conhecer o sistema ou usar na sua loja? Fale comigo pelo [LinkedIn](https://www.linkedin.com/in/matos-igor-tosta/).

## Atualizações

O sistema procura versões novas ao abrir e a cada 6 horas, baixa em segundo plano e pergunta quando instalar. Antes de atualizar, faz um backup.

## Tecnologias

Electron, NestJS, Next.js, Prisma e PostgreSQL embutido, tudo em um único instalador para Windows. O GitHub Actions gera e publica cada versão.

---

Desenvolvido por [Igor Tosta](https://github.com/igorttosta) · [Portfólio](https://itm-portfolio.vercel.app)
