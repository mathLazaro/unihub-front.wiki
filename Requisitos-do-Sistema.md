# Requisitos do Sistema (UniHub)

Este documento detalha os Requisitos Funcionais (RF) e Requisitos Não Funcionais (RNF) do sistema UniHub, baseados nas funcionalidades implementadas na aplicação.

## 📌 Requisitos Funcionais (RF)

| ID | Descrição |
|----|-----------|
| **RF01** | O sistema deve permitir o cadastro de novos usuários com validações ativas de segurança e formato de documento (CPF/CNPJ). |
| **RF02** | O sistema deve permitir a autenticação segura de usuários (Login) utilizando token JWT. |
| **RF03** | O sistema deve exibir um feed principal contendo publicações, oportunidades e eventos relevantes. |
| **RF04** | O sistema deve permitir a criação de novas publicações definindo título, conteúdo e uma data de expiração (opcional). |
| **RF05** | O sistema deve permitir a filtragem dinâmica do feed com base em tópicos ou categorias de interesse sem recarregamento da página. |
| **RF06** | O sistema deve possuir um sistema de notificações (Sino de Notificação) informando o usuário sobre atualizações em tempo real. |
| **RF07** | O sistema deve permitir que o usuário gerencie e edite seus dados de perfil. |
| **RF08** | O sistema deve exibir o perfil público detalhado de outros usuários e entidades cadastradas. |
| **RF09** | O sistema deve fornecer uma funcionalidade de busca global, permitindo a pesquisa por posts ou usuários específicos. |
| **RF10** | O sistema deve permitir a inscrição (subscription) em tópicos customizados para personalizar a experiência do usuário. |

## ⚙️ Requisitos Não Funcionais (RNF)

| ID | Descrição |
|----|-----------|
| **RNF01** | **Tecnologia:** A interface deve ser desenvolvida como uma Single Page Application (SPA) usando React, TypeScript e Vite. |
| **RNF02** | **Estilização e Responsividade:** A aplicação deve ser construída seguindo abordagens Mobile-First, utilizando Tailwind CSS e Radix UI. |
| **RNF03** | **Performance e Cache:** O sistema deve utilizar TanStack Query para otimizar requisições HTTP, garantindo cache robusto e sincronização de estado com o servidor. |
| **RNF04** | **Acessibilidade (A11y):** A interface deve atender às especificações WAI-ARIA, garantindo compatibilidade com leitores de tela e navegação integral por teclado. |
| **RNF05** | **Usabilidade (IHC):** O design deve aplicar as heurísticas de Jakob Nielsen, oferecendo *affordances* visuais claras, feedback contínuo em processos assíncronos e prevenção de erros. |
| **RNF06** | **Segurança:** O frontend deve blindar requisições sanitizando inputs e as chamadas HTTP devem ser centralizadas com Axios, utilizando interceptadores de requisição para gerir tokens JWT de forma transparente. |