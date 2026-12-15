# CRM Health Farma (Salesforce)

## 1. O negócio

A farmácia Health Farma é especializada em medicamentos manipulados, trabalha com medicamentos de vários tipos, utiliza receitas brancas simples, receitas brancas emitidas em duas vias que são para controle especial e também as receitas de cor azul ou amarela para medicamentos que causam dependência. Ela tem 5 anos no mercado e tem alguns clientes que tomam medicamentos manipulados regularmente, e às vezes alguns clientes buscam os medicamentos de controle especial.

## 2. Relação entre as informações

Um fornecedor tem várias notas fiscais, e cada nota fiscal traz vários lotes.

## 3. Modelo de dados

| **Compra** (a nota fiscal) | **Lote** (cada produto que veio) |
|---|---|
| fornecedor | produto / insumo |
| número da nota fiscal | número do lote |
| | validade |
| | quantidade |
| | fabricante |
| | preço |

## 4. Escopo

O sistema serve para controlar os insumos e organizar a compra. O sistema não controla a contabilidade e nem substitui o sistema SNGPC onde são lançadas as receitas controladas.

**Próxima fase:** cadastro e fidelização de clientes regulares.
