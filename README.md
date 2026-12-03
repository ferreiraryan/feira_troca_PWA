# Feira de Trocas PWA (Feira Cotemig)

Aplicação Web Progressiva (PWA) de moeda digital desenvolvida para a **Feira de Trocas do Cotemig**, permitindo que mais de 500 alunos consultem seu saldo de tickets em tempo real e que administradores gerenciem contas e saldos durante o evento.

## Stack e Arquitetura

- **Frontend**: React 19, TypeScript, Vite 7, React Router v7, Tailwind CSS v4 e Lucide React.
- **PWA**: `vite-plugin-pwa` com atualização automática (`registerType: 'autoUpdate'`) e suporte a instalação standalone via Workbox.
- **Backend / BaaS**: Firebase Authentication (controle de acesso por custom claims `admin`), Firebase Realtime Database (sincronização em tempo real do nó `/alunos/{ra}`) e **Firebase Cloud Functions** (Node.js 22 + Express/CORS + `firebase-admin`).

### Fluxo da Aplicação
- **Área do Aluno (`/login`, `/tickets`)**: autenticação via Firebase Auth e leitura em tempo real de perfil (nome, turma, unidade) e saldo no Realtime Database.
- **Painel Administrativo (`/admin/dashboard`)**: rota protegida por `AdminRoute` (verifica `claims.admin` no token JWT) integrada às Cloud Functions HTTP:
  - `criarAluno`: cria credencial no Firebase Auth (`{ra}@aluno.cotemig.com.br`) e registro inicial no Realtime Database.
  - `atualizarDados`: atualiza nome e saldo no Realtime Database e `displayName` no Auth.
  - `excluirAluno`: remove o aluno do Auth e do Realtime Database.
  - `setAdminClaim`: concede permissão de administrador a um RA.

## Estrutura de Pastas

```text
feira_troca_PWA/
├── src/
│   ├── firebase/config.ts         # Inicialização do Firebase App e Auth
│   ├── pages/
│   │   ├── SplashPage.tsx         # Tela inicial de carregamento
│   │   ├── LoginPage.tsx          # Autenticação de alunos e admins
│   │   ├── TicketsPage.tsx        # Consulta de saldo e dados do aluno
│   │   └── AdminDashboardPage.tsx # Gestão de alunos e saldos (CRUD via Functions)
│   ├── App.tsx                    # Roteamento e proteção AdminRoute
│   └── main.tsx                   # Ponto de entrada React
├── functions/
│   ├── index.js                   # Cloud Functions HTTP (criarAluno, atualizarDados, excluirAluno, setAdminClaim)
│   └── package.json               # Dependências e scripts das Functions
├── firebase.json                  # Configuração do Firebase Functions
└── vite.config.ts                 # Configuração do Vite e manifesto PWA
```

## Como Executar Localmente

### Pré-requisitos
- Node.js 22+ e npm
- Firebase CLI (`npm install -g firebase-tools`), caso queira emular ou publicar as Cloud Functions

### Frontend (PWA)

```bash
npm install
npm run dev
```

Scripts adicionais:
```bash
npm run build     # Verificação de tipos (tsc -b) e build de produção
npm run preview   # Pré-visualização local do build de produção
npm run lint      # Análise estática com ESLint
```

### Cloud Functions (opcional)

```bash
cd functions
npm install
npm run serve     # Inicia o emulador local: firebase emulators:start --only functions
```
