# Guia de Instalação do MoneyMap

Este guia fornece instruções detalhadas para instalar o MoneyMap, desde os requisitos iniciais até a configuração final do ambiente de desenvolvimento e produção.

---

## Índice

1. [Requisitos do Sistema](#requisitos-do-sistema)
2. [Instalação Local](#instalacao-local)
3. [Configuração do Ambiente](#configuracao-do-ambiente)
4. [Execução do Projeto](#execucao-do-projeto)
5. [Deploy em Produção](#deploy-em-producao)

---

## 1. Requisitos do Sistema

Antes de começar, certifique-se de que seu sistema possui os seguintes requisitos:

- **Sistema Operacional:** Windows, macOS ou Linux
- **Node.js:** versão 14.x ou superior
- **NPM ou Yarn:** para gerenciamento de pacotes
- **Banco de Dados:** MySQL, PostgreSQL, ou MongoDB
- **Outras Dependências:** Git para controle de versão e Docker (opcional para deploy em contêineres)

---

## 2. Instalação Local

1. **Clone o Repositório do Projeto:**
   ```bash
   git clone https://github.com/username/repo.git
   cd repo
   ```

2. **Instale as Dependências:**
   Com NPM:
   ```bash
   npm install
   ```
   Ou com Yarn:
   ```bash
   yarn install
   ```

---

## 3. Configuração do Ambiente

Para que o aplicativo funcione corretamente, é necessário configurar as variáveis de ambiente.

1. **Crie um arquivo `.env`:**  
   Copie o arquivo `.env.example` e renomeie para `.env`.
   ```bash
   cp .env.example .env
   ```

2. **Configure as Variáveis de Ambiente:**  
   Abra o arquivo `.env` e ajuste as variáveis conforme o ambiente:
   ```plaintext
   DB_HOST=localhost
   DB_PORT=5432
   DB_USER=seu_usuario
   DB_PASSWORD=sua_senha
   DB_NAME=nome_do_banco
   ```

3. **Inicie o Banco de Dados (Opcional):**  
   Se estiver usando Docker, pode executar:
   ```bash
   docker-compose up -d
   ```

---

## 4. Execução do Projeto

1. **Rodando a Aplicação em Ambiente de Desenvolvimento:**
   ```bash
   npm run dev
   ```
   Ou, se estiver usando Yarn:
   ```bash
   yarn dev
   ```

2. **Acessando o Projeto:**  
   O aplicativo estará disponível no navegador em [http://localhost:3000](http://localhost:3000).

---

## 5. Deploy em Produção

Para implantar o aplicativo em um ambiente de produção, siga estas etapas:

1. **Configuração do Servidor:**  
   - Configure um servidor com as especificações recomendadas.
   - Instale o Node.js e o banco de dados que você usará em produção.

2. **Build para Produção:**
   ```bash
   npm run build
   ```
   Ou com Yarn:
   ```bash
   yarn build
   ```

3. **Rodando o Aplicativo em Produção:**
   Utilize um gerenciador de processos como o **PM2** para manter o aplicativo ativo:
   ```bash
   pm2 start dist/server.js
   ```

