# Wiki do MoneyMap

---

## Índice

1. [Visão Geral do Projeto](#visao-geral-do-projeto)
2. [Arquitetura do Sistema](#arquitetura-do-sistema)
3. [Funcionalidades do Software](#funcionalidades-do-software)
4. [Requisitos Não Funcionais](#requisitos-nao-funcionais)
5. [Instalação e Configuração](#instalacao-e-configuracao)
6. [APIs e Integrações](#apis-e-integracoes)
7. [Guia de Uso](#guia-de-uso)
8. [Testes e Qualidade](#testes-e-qualidade)
9. [Manutenção e Suporte](#manutencao-e-suporte)
10. [Changelog](#changelog)
11. [Glossário e Definições](#glossario-e-definicoes)

---

## 1. Visão Geral do Projeto

**MoneyMap** é um aplicativo de gestão financeira pessoal que auxilia os usuários no controle e planejamento de suas finanças. Ele permite o gerenciamento de receitas, despesas e o monitoramento do saldo disponível, fornecendo insights financeiros para uma melhor tomada de decisão.

- **Objetivo**: Oferecer uma plataforma eficiente para o controle financeiro pessoal.
- **Público-alvo**: Usuários individuais que buscam um gerenciamento detalhado de finanças.

---

## 2. Arquitetura do Sistema

O **MoneyMap** adota uma arquitetura de microserviços para garantir escalabilidade e independência dos componentes.

- **Frontend**: Desenvolvido com React para uma interface responsiva e intuitiva.
- **Backend**: Implementado em Node.js com um microserviço financeiro, banco de dados central em PostgreSQL, e APIs REST para comunicação com o frontend.
- **Banco de Dados**: PostgreSQL para dados de transações, usuários e categorias.
- **Autenticação**: JWT (JSON Web Token) para segurança e controle de acesso.
- **Deploy**: Utilização de Docker para ambientes de produção e Kubernetes para gerenciamento de containers.

---

## 3. Funcionalidades do Software

### Funcionalidades principais:
- **Cadastro de Transações**: Inserção de receitas e despesas com descrição e data.
- **Relatórios Financeiros**: Visão geral de transações mensais e por categoria.
- **Dashboard**: Resumo de saldo, gastos e entradas no período.
- **Categorias Personalizáveis**: Opção para criar e gerenciar categorias de despesas e receitas.
- **Gráficos e Estatísticas**: Visualização de dados financeiros com gráficos interativos.

---

## 4. Requisitos Não Funcionais

- **Segurança**: Criptografia de dados sensíveis e uso de autenticação segura.
- **Desempenho**: Respostas do sistema em menos de 3 segundos para operações principais.
- **Escalabilidade**: Arquitetura preparada para aumento de usuários e transações.
- **Confiabilidade**: Backup diário dos dados e failover para recuperação rápida.
- **Usabilidade**: Interface responsiva e intuitiva, com acessibilidade para todos os dispositivos.

---

## 5. Instalação e Configuração

### Passo a Passo de Instalação:

1. **Clonar Repositório**:
   ```bash
   git clone https://github.com/user/moneymap.git
   ```
2. **Instalação das Dependências**:
   ```bash
   npm install
   ```
3. **Configuração do Ambiente**: Preencher o arquivo `.env` com as variáveis necessárias, como conexão com o banco de dados e configurações de autenticação.

4. **Inicializar a Aplicação**:
   ```bash
   npm start
   ```

---

## 6. APIs e Integrações

O **MoneyMap** possui APIs internas para integração entre frontend e backend. A documentação detalhada para cada endpoint pode ser consultada na seção de documentação de API. Algumas das integrações disponíveis:

- **API de Autenticação**: Gerenciamento de login e registro de usuário.
- **API de Transações**: Adição, atualização e remoção de receitas e despesas.
- **API de Relatórios**: Geração de relatórios financeiros com base nas transações.

---

## 7. Guia de Uso

### Funcionalidades para Usuário:
- **Adição de Transações**: Usuários podem adicionar receitas e despesas através do dashboard principal.
- **Configuração de Categorias**: Permite o gerenciamento de categorias personalizadas para cada tipo de transação.
- **Relatórios e Gráficos**: Visualização rápida do saldo e das principais categorias de gastos e receitas.

---

## 8. Testes e Qualidade

Para garantir a qualidade e funcionamento do **MoneyMap**, foram implementados diversos testes, incluindo:

- **Testes Unitários**: Cobertura das principais funções e cálculos financeiros.
- **Testes de Integração**: Verificação das interações entre componentes internos.
- **Testes de UI/UX**: Avaliação da usabilidade e experiência do usuário em diferentes dispositivos.
- **Ferramentas Utilizadas**: Jest para testes de backend e Cypress para testes end-to-end no frontend.

---

## 9. Manutenção e Suporte

- **Manutenção Preventiva**: Verificação semanal de performance e backup diário dos dados.
- **Suporte Técnico**: Equipe disponível para correção de bugs e suporte a novas funcionalidades.
- **Atualizações**: Planejamento de melhorias a cada trimestre.

---

## 10. Changelog

Acompanhe as atualizações e melhorias do **MoneyMap** nesta seção.

### Últimas Atualizações
- **[Data]** - **Versão 1.1.0**: Adição de gráficos interativos e otimização de consultas ao banco de dados.
- **[Data]** - **Versão 1.0.0**: Lançamento inicial do aplicativo.

---

## 11. Glossário e Definições

### Termos Comuns:
- **Transação**: Registro de entrada (receita) ou saída (despesa) de dinheiro.
- **Categoria**: Classificação de despesas e receitas (ex.: Alimentação, Transporte).
- **Dashboard**: Página principal com resumo das atividades financeiras do usuário.
