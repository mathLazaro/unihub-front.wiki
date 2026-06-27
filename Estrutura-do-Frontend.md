# Estrutura e Arquitetura do Frontend

O frontend do **UniHub** foi construído visando modularidade, reutilização de código e separação de responsabilidades. Abaixo detalhamos a estrutura de pastas e as principais peças de código que compõem a aplicação (Páginas, Componentes, Rotas e Contextos).

## 📂 Visão Geral da Arquitetura (`src/`)

A estrutura do projeto segue um padrão comum e escalável para aplicações React:

- `api/`: Configuração do Axios, interceptadores de requisição e funções que se comunicam com o backend.
- `assets/`: Imagens estáticas e ícones.
- `components/`: Componentes visuais burros e inteligentes, divididos por escopo.
- `contexts/`: Provedores de contexto global do React (ex: Autenticação).
- `core/`: Tipagens globais, constantes e regras de negócio essenciais.
- `hooks/`: Custom hooks para abstrair lógicas complexas (ex: requisições com TanStack Query).
- `layouts/`: Componentes estruturais (Navbar, Footer, Sidebar) que envelopam as páginas.
- `pages/`: Os contêineres principais de cada rota.
- `routes/`: Definição de rotas públicas e privadas.
- `styles/` e `index.css`: Definições globais do Tailwind e variáveis CSS.
- `utils/`: Funções auxiliares (formatação de data, máscaras, validações de strings).

---

## 📄 Páginas (`src/pages/`)

Cada arquivo dentro de `pages/` representa uma tela da nossa aplicação.

| Página | Função Principal |
|--------|------------------|
| **`LoginPage.tsx`** | Tela de entrada do sistema. Realiza autenticação via email e senha e armazena o JWT no contexto global. |
| **`SignupPage.tsx`** | Formulário de criação de conta. Inclui máscaras em tempo real para CPF/CNPJ, validações robustas de tamanho de senha e restrições temporais para data de nascimento. |
| **`HomePage.tsx`** | O "coração" logado do sistema. Exibe o Feed principal, sistema de filtros dinâmicos de tópicos e o componente de criação de novas postagens/eventos. |
| **`ProfilePage.tsx`** | Área privada onde o usuário logado visualiza e edita os próprios dados cadastrais e as próprias publicações. |
| **`PublicProfilePage.tsx`** | Visão de "visitante". Permite ver os dados públicos e as postagens de outros usuários da plataforma. |
| **`SearchPage.tsx`** | Tela dedicada à busca global de posts e usuários através de palavras-chave. |

---

## 🧩 Componentes Reutilizáveis (`src/components/`)

Os componentes estão altamente modularizados em subpastas por domínio para facilitar a manutenção.

### 🗂 Principais Módulos:
- **`button/` & `input/` & `select/`**: Componentes base de formulário. Construídos com variações (variants) usando Tailwind e Radix UI para acessibilidade total.
- **`feed/`**: Lógica de listagem de posts e oportunidades (ex: paginação infinita, loaders).
- **`post/`**: O `PostCard` (para visualizar um item do feed) e o `PostInput` (para criar/editar postagens, incluindo o seletor de data de expiração).
- **`navbar/`**: O cabeçalho de navegação.
- **`notification/`**: Onde vive o `NotificationBell.tsx`, responsável por buscar ativamente novas notificações não lidas para alertar o usuário através do ícone com a bolinha vermelha.
- **`user/`**: Widgets relacionados ao usuário, como cards de informações de perfil e avatares.
- **`Modal.tsx`**: Componente universal, construído em cima do Radix Dialog, utilizado para pop-ups de confirmação, criação de posts e afins, garantindo que o foco e os leitores de tela fiquem presos à janela (focus trap).

---

## 🛣️ Roteamento e Proteção (`src/routes/`)

A navegação é controlada pelo **React Router DOM**.

- **`AppRoutes.tsx`**: Define a árvore de rotas. Utiliza um wrapper (geralmente um componente chamado `PrivateRoute` ou `AuthGuard`) para verificar se o usuário possui um JWT válido. Caso não possua, ele é imediatamente redirecionado para o `/login`, impedindo acessos indevidos à `HomePage` e afins.

---

## 🧠 Estado Global e Contextos (`src/contexts/`)

- **`AuthContext.tsx`**: O núcleo de sessão. Mantém os dados essenciais do usuário (ID, nome, token) em memória. É ele que expõe o hook `useAuth()`, permitindo que qualquer componente (Navbar, HomePage, rotas privadas) descubra rapidamente se o usuário está logado e quem ele é.
