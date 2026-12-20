<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg">
  <img alt="SpareTech: ERP de importação, precificação e caixa" src="./assets/banner-light.svg" width="100%">
</picture>

<br>
<br>

**Da fatura pro forma ao preço de venda, com o caixa à vista.**<br>
<sub>O ERP interno que a SpareTech usa para importar, precificar e vender com margem.</sub>

<br>

<img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-sem_build-00463c?style=for-the-badge&logo=javascript&logoColor=c9ea8f&labelColor=0f2a22">
<img alt="Node.js" src="https://img.shields.io/badge/Node.js-API-00463c?style=for-the-badge&logo=nodedotjs&logoColor=c9ea8f&labelColor=0f2a22">
<img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-dados-00463c?style=for-the-badge&logo=postgresql&logoColor=c9ea8f&labelColor=0f2a22">
<img alt="Docker" src="https://img.shields.io/badge/Docker-imagem-00463c?style=for-the-badge&logo=docker&logoColor=c9ea8f&labelColor=0f2a22">

</div>

<br>

## ✦ O que o ERP faz

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🚢&nbsp; Importação</h3>
      Simula o custo real de cada pedido: frete aéreo ou marítimo, câmbio do dia e impostos. Lê a fatura pro forma do fornecedor e acompanha cada pedido até a chegada.
    </td>
    <td width="50%" valign="top">
      <h3>🏷️&nbsp; Precificação</h3>
      Parte do custo real para chegar ao preço de venda, compara com a concorrência e recomenda ajustes por anúncio.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>💰&nbsp; Financeiro</h3>
      Acompanha o fluxo de caixa, os impostos, os gastos com anúncios, as compras, os prazos e a reposição de estoque. Mostra quando vale trocar o frete aéreo pelo marítimo.
    </td>
    <td width="50%" valign="top">
      <h3>📦&nbsp; Produtos e gestão</h3>
      Cadastro de SKUs e kits, preparo de envios e um painel que aponta divergências entre os sistemas de venda e o cadastro.
    </td>
  </tr>
</table>

<br>

## ✦ Como funciona

```mermaid
flowchart LR
    F["Vendas, cadastro e câmbio"] -- "somente leitura" --> A
    A["API"] <--> B[("Banco de dados")]
    A <--> T["Telas do ERP"]
    T --> E(["Equipe"])

    classDef base fill:#e6f5c8,stroke:#00463c,color:#0f2a22
    classDef destaque fill:#00463c,stroke:#00463c,color:#e6f5c8
    class F,B,T base
    class A,E destaque
```

<br>

## ✦ Como trabalhamos

<table>
  <tr>
    <td align="center" width="50%">
      <h3>👀</h3>
      <b>Somente leitura</b><br>
      <sub>O ERP consulta os sistemas de venda e cadastro, mas não altera nada neles.</sub>
    </td>
    <td align="center" width="50%">
      <h3>🪶</h3>
      <b>Simples</b><br>
      <sub>Site estático sem etapa de build, servido em um contêiner Docker.</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <h3>🧪</h3>
      <b>Testado</b><br>
      <sub>Cada mudança passa pelos testes automáticos antes de ser publicada.</sub>
    </td>
    <td align="center" width="50%">
      <h3>🤖</h3>
      <b>Com IA</b><br>
      <sub>Desenvolvido com agentes de IA que revisam o trabalho um do outro.</sub>
    </td>
  </tr>
</table>

<br>

<div align="center">

<sub>Os repositórios de desenvolvimento da SpareTech são privados e de uso interno.</sub>

</div>
