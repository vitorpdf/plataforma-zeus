# ⚡ Plataforma Zeus - Comp Júnior

> Sistema centralizado de gestão interna da Comp Júnior.

## 📑 Sumário

- [Sobre o Projeto](#-sobre-o-projeto)
- [Funcionalidades Principais](#-funcionalidades-principais-épicos)
- [Tecnologias Utilizadas](#️-tecnologias-utilizadas)
- [Estrutura do Projeto](#-estrutura-do-projeto-organização)
- [Como Executar](#-como-executar)
- [Contribuindo](#-contribuindo)
- [Licença](#-licença)

## 📖 Sobre o Projeto

A **Plataforma Zeus** é o sistema centralizado de gestão interna da Comp Júnior. O objetivo desta aplicação é substituir planilhas dispersas e processos manuais por uma interface unificada que garante transparência e agilidade na tomada de decisão da diretoria e na rotina dos membros.

O sistema aborda três pilares principais: **Pessoas** (RH), **Ativos** (Patrimônio) e **Produtividade** (Projetos).

## 🚀 Funcionalidades Principais (Épicos)

### 🔐 1. Gestão de Acesso e Pessoas

- Autenticação segura (Login/Logout/Recuperação de Senha)
- CRUD de Membros (Cadastro, Edição, Inativação)
- Perfil do Usuário e Histórico
- Aplicação de Penalidades Disciplinares
- Auditoria: logs automáticos de todas as operações sensíveis

### 💻 2. Gestão de Ativos (Patrimônio)

- Controle de Inventário de Equipamentos
- Status de Equipamentos (Disponível, Em Uso, Manutenção)
- Bloqueio de segurança para não excluir itens em uso

### 🤝 3. Gestão de Clientes e Contratos

- Base de dados de Clientes unificada
- Upload e Download de Contratos (PDF) vinculados ao cliente

### ⏳ 4. Produtividade e Times

- Criação e Gestão de Squads (Times)
- Timesheet: lançamento de horas trabalhadas (Manual e Cronômetro)
- Relatórios de produtividade por membro e por squad

### 📊 5. Dashboards

- Painel Administrativo com KPIs da empresa
- Painel do Membro com desempenho pessoal

## 🛠️ Tecnologias Utilizadas

| Camada | Tecnologia |
|---|---|
| Frontend | React.js |
| Backend | Node.js |
| Banco de Dados | PostgreSQL (ou MySQL) |
| Autenticação | JWT (JSON Web Token) |
| Infraestrutura | Docker |

## 📂 Estrutura do Projeto (Organização)

O desenvolvimento segue a metodologia Ágil, organizado via **GitHub Projects** com as seguintes etapas:

| Etapa | Descrição |
|---|---|
| **Histórias** | Visão macro das funcionalidades (User Stories) |
| **Backlog** | Tarefas técnicas (Tasks) aguardando priorização |
| **Pronta (Ready)** | Tarefas detalhadas e prontas para iniciar na Sprint |
| **Em Desenvolvimento** | Tarefas sendo codificadas no momento |
| **Teste (QA)** | Tarefas em revisão e validação pelo PO/QA |
| **Pronto (Done)** | Funcionalidade entregue e aprovada |



## 📝 Licença
Este projeto tem o objetivo educacional do processo de trainee
Este projeto é de propriedade da **Comp Júnior**. Todos os direitos reservados.
