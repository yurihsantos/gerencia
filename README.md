# Gerencia🖥️
Este sistema tem como objetivo unificar soluções locais (planilhas e sistemas legados) num solução moderna, remota e multiusuário. Busquei e ainda busco agregar recursos específicos usados na Brame Leilões e posteriormente os agregarei com o intuito (ou não) de publicar este SaaS.

## Ferramentas Usadas✒️
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://docs.github.com/)
[![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)](https://nextjs.org/docs)
[![App Router](https://img.shields.io/badge/App_Router-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)](https://nextjs.org/docs/app)
[![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)
[![Lucide Icons](https://img.shields.io/badge/Lucide-000000?style=for-the-badge&logo=lucide&logoColor=white)](https://lucide.dev/)
[![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)](https://supabase.com/docs)
[![SQL](https://img.shields.io/badge/SQL-003B57?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/docs/)

## Recursos📐

**Multi Gestão:** Pode ser usado para diferentes empresas e diferentes setores na mesma empresa¹, com permissões próprias de cada usuário que podem ser definidos pelo administrador do grupo².

**Hierarquia:** Usado para gerenciamento de grandes, médias e pequenas equipes. Também permite delegação de serviços e suas devolutivas³, gerenciamento de calendário⁴ e afins.  

**Gestão Financeira:** Organiza e centraliza pagamentos, saldos, receitas e despesas em um único ambiente, proporcionando maior controle financeiro e visão consolidada das movimentações.

**Gestão Jurídica:⁵** Cadastro e gestão de processos, clientes, movimentações, agendamentos, eventos e demais informações. Tudo estruturado para garantir organização, rastreabilidade e fácil acesso aos dados no dia a dia.

**Dados e Relatórios:⁶** Reconhecemos a importância da segmentação de dados para fins estratégicos e de documentação. Por isso, possibilitamos que nossos clientes visualizem e acessem informações de forma organizada e direcionada.

**Multi Plataforma:** Como é um Web App, pode ser acessado de qualquer dispositivo, de qualquer local, a qualquer hora do dia.

#### Observações: nem todos os recursos estão prontamente disponíveis e serão preparados em packs. A versão beta englobará somente a gestão financeira. Mas desejamos implementar na ordem 1-2-5-6-3-4.

## Estrutura⚙️
```
src/
├── app/                        # Roteamento principal
│   ├── layout.tsx              # Estrutura HTML base e provedores globais
│   ├── (auth)/                 # Grupo de rotas públicas
│   │   └── login/
│   │       └── page.tsx        # Página inicial de login
│   ├── (dashboard)/            # Grupo de rotas autenticadas
│   │   ├── layout.tsx          # Layout compartilhado (Menu lateral com Lucide Icons)
│   │   ├── page.tsx            # Dashboard inicial (filtro de tempo, saldo, eventos)
│   │   ├── profile/
│   │   │   └── page.tsx        # Página do usuário
│   │   ├── services/
│   │   │   └── page.tsx        # Página de serviços
│   │   └── tasks/
│   │       └── page.tsx        # Página de tarefas
│   └── api/                    # Endpoints para scripts e processamento backend
│       └── exports/
│           └── route.ts        # Scripts de processamento e exportação de relatórios
├── components/                 # Componentes visuais isolados
│   ├── layout/
│   │   └── Sidebar.tsx         # Componente do menu lateral (importando Lucide Icons)
│   ├── ui/                     # Botões, inputs, modais (reutilizáveis)
│   └── dashboard/              # Cards, gráficos e tabelas específicos do painel
|
├── supabase/                   # Serviço de AWS e SQL usado para armazenamento
|   └── migrations/             # Arquivos .sql com a criação de tabelas, RLS e funções
| 
├── lib/                        # Configurações de bibliotecas de terceiros
│   ├── db.ts                   # Inicialização do cliente de banco de dados (ex: Supabase)
│   └── utils.ts                # Funções utilitárias (formatação de data, moeda)
├── services/                   # Regras de negócio e lógicas complexas
│   ├── export.ts               # Lógica de geração de PDFs/Excel
│   └── metrics.ts              # Consultas pesadas para o Dashboard
└── types/                      # Tipagens estáticas (TypeScript)
    └── database.types.ts       # Tipos gerados a partir das tabelas do banco
```

## Instalação💽

### Clone o repositório
```bash
git clone https://github.com/yurihsantos/gerencia.git
cd gerencia
npm install
```

### Crie a variável de ambiente
```bash
cp .env.example .env.local
```

### Preencha com as credenciais do Supabase
⚠️Nunca versione o arquivo ```env.local```. 

```env
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
```

### Acesso ao Supabase (Usuários e BackEnd)
Solicite acesso para obter as credenciais.

### Execução
```bash
npm run dev
```
