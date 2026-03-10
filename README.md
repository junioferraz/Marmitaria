# Marmitaria

# Sistema de Vendas - Loja de Marmitas

Este projeto é uma aplicação em Python desenvolvida para gerenciar o processo de pedidos em uma marmitaria, permitindo a escolha de sabores e tamanhos com cálculo automático de valores.

## 📋 Funcionalidades
* **Menu Interativo:** Exibe as opções de marmitas disponíveis (Bife Acebolado e Filé de Frango) e seus respectivos preços baseados no tamanho (P, M, G).
* **Seleção Dinâmica:** Permite que o usuário escolha o sabor e o tamanho de forma intuitiva.
* **Processamento de Pedidos:** * Validação automática para garantir que apenas opções válidas (Sabores: BA/FF; Tamanhos: P/M/G) sejam aceitas.
    * Acumulação do valor total dos pedidos em tempo real.
* **Sistema de Loop:** O cliente pode adicionar quantos itens desejar antes de finalizar a conta.

## 🛠 Lógica de Funcionamento
* **Estrutura de Preços:** Utiliza um dicionário de dados (`precos`) para mapear os valores de cada combinação de sabor e tamanho.
* **Fluxo de Caixa:** O programa soma iterativamente os valores de cada item inserido até que o usuário decida encerrar o pedido.
* **Exibição:** Ao final, o sistema fornece o valor total consolidado a ser pago.

## 🚀 Como Executar
1. Certifique-se de ter o Python instalado em seu computador.
2. Clone este repositório ou baixe o arquivo `.py`.
3. Execute o script no seu terminal ou IDE de preferência
