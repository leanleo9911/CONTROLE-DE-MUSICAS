Leonardo dos Santos Costa - 2504288
Glória Mariano Feliciano - 2504112
Giulia De Salvo - 2505869 
Carla Milena Gouveia - 2504435


# 🎵 Sistema de Controle de Música - Documentação Completa

---

## 📋 Índice

- [1. Visão Geral do Projeto](#1-visão-geral-do-projeto)
- [2. Funcionalidades](#2-funcionalidades)
- [3. Tecnologias](#3-tecnologias)
- [4. Instalação e Configuração](#4-instalação-e-configuração)
- [5. Como Usar](#5-como-usar)
- [6. Bibliotecas Essenciais](#6-bibliotecas-essenciais)
- [7. Estrutura do Projeto](#7-estrutura-do-projeto)
- [8. API Endpoints](#8-api-endpoints)
- [9. Docker](#9-docker)
- [10. Status Final](#10-status-final)

---

## 1. Visão Geral do Projeto

Um sistema completo para gerenciar músicas, bandas, avaliações e playlists desenvolvido em TypeScript com PostgreSQL.

### ✅ **PROJETO COMPLETO E FUNCIONAL**

#### **Backend Completo TypeScript + Node.js**
- ✅ **Express Server** com 25+ APIs RESTful
- ✅ **PostgreSQL + TypeORM** para persistência de dados  
- ✅ **Segurança robusta** (Helmet, CORS, Rate Limiting)
- ✅ **Validação de dados** com class-validator
- ✅ **Arquitetura em camadas** (Service, Repository, Controllers)

#### **Interface CLI Terminal**
- ✅ **Menu interativo** para navegação
- ✅ **Operações CRUD** via terminal
- ✅ **Sistema de busca** avançado
- ✅ **Avaliações de música** (1-5 estrelas)
- ✅ **Top músicas** por avaliação

#### **Banco de Dados Populado**
- ✅ **60+ músicas** de diversos gêneros
- ✅ **26+ bandas/artistas** famosos
- ✅ **Dados realistas** com durações, álbuns, anos
- ✅ **Docker PostgreSQL** configurado

#### **Documentação Completa**
- ✅ **README.md detalhado** com guias de instalação
- ✅ **DEPENDENCIES.md** explicando todas as bibliotecas
- ✅ **Comentários em todo código** para manutenibilidade
- ✅ **Guias de execução** passo a passo

---

## 2. Funcionalidades

### 🎶 **Gerenciamento de Músicas**
- ➕ Adicionar novas músicas
- 📋 Listar todas as músicas
- 🔍 Buscar músicas por ID, nome, artista ou gênero
- ▶️ Reproduzir música (incrementar contador de plays)
- ✏️ Editar informações das músicas
- 🗑️ Remover músicas
- ✅ Busca avançada por nome, gênero, banda, álbum
- ✅ Filtros por duração e avaliação
- ✅ Suporte a múltiplos gêneros musicais

### 🎸 **Gerenciamento de Bandas**
- ➕ Cadastrar bandas/artistas
- 📋 Listar todas as bandas
- 🔍 Buscar bandas por ID ou nome
- 📊 Ver estatísticas das bandas
- ✅ Cadastro completo com biografia e país
- ✅ Relacionamento com músicas
- ✅ Status ativo/inativo
- ✅ Data de formação e gênero principal

### ⭐ **Sistema de Avaliações**
- 🌟 Avaliar músicas (1 a 5 estrelas)
- 💬 Adicionar comentários nas avaliações
- 📊 Calcular média de avaliações
- 👥 Sistema de usuários para avaliações
- ✅ Comentários opcionais
- ✅ Cálculo automático de médias
- ✅ Histórico completo de avaliações

### 🔍 **Busca e Filtros**
- 🎵 Buscar por nome da música
- 🎸 Buscar por nome do artista/banda
- 🎭 Filtrar por gênero musical
- 📅 Filtrar por data de lançamento
- ✅ Busca textual em múltiplos campos
- ✅ Filtros combinados (gênero + avaliação + duração)
- ✅ Ordenação por diferentes critérios
- ✅ Paginação de resultados

### 🏆 **Rankings e Estatísticas**
- 📈 Top músicas mais tocadas
- 📊 Estatísticas gerais do sistema
- 🎵 Distribuição por gêneros
- 👑 Bandas mais populares
- ✅ Músicas mais tocadas
- ✅ Estatísticas por gênero
- ✅ Relatórios detalhados

### 🌐 **Interface Dupla**
- 🖥️ **CLI Interativo**: Interface de terminal com menus
- 🌍 **API REST**: Endpoints HTTP para integração

---

## 3. Tecnologias

### **Backend (Essencial)**
- **Node.js** - Runtime JavaScript
- **TypeScript** - Linguagem com tipagem estática
- **Express** - Framework web
- **TypeORM** - ORM para banco de dados
- **PostgreSQL** - Banco de dados relacional

### **Segurança**
- **Helmet** - Headers de segurança HTTP
- **CORS** - Cross-Origin Resource Sharing
- **express-rate-limit** - Limitação de requisições

### **Validação e Qualidade**
- **class-validator** - Validação de dados
- **class-transformer** - Transformação de objetos

### **Desenvolvimento**
- **ts-node** - Execução direta de TypeScript
- **ts-node-dev** - Hot reload em desenvolvimento
- **Docker** - Containerização do PostgreSQL

---

## 4. Instalação e Configuração

### 📋 **Pré-requisitos**
- **Node.js** 18.0.0 ou superior
- **NPM** 8.0.0 ou superior
- **Docker Desktop** (para banco de dados)
- **Git** (para controle de versão)

### 🚀 **Instalação Rápida**

#### **1. Clonar o Repositório**
```bash
git clone <url-do-repositorio>
cd music-control-system
```

#### **2. Instalar Dependências Essenciais**
```bash
# Instalação completa
npm install

# OU instalação mínima
npm install express typeorm pg dotenv helmet cors class-validator class-transformer
npm install -D typescript @types/node @types/express @types/pg @types/cors ts-node ts-node-dev
```

#### **3. Configurar Ambiente**
```bash
# Copiar arquivo de configuração
cp .env.example .env

# Iniciar banco de dados
docker-compose up -d

# Testar conexão
npm run setup-db
```

### ⚙️ **Configurações (.env)**
```env
# Aplicação
NODE_ENV=development
PORT=3000

# Banco de Dados
DB_HOST=localhost
DB_PORT=5432
DB_USERNAME=music_user
DB_PASSWORD=music_password
DB_DATABASE=music_control
```

---

## 5. Como Usar

### 🚀 **Opções de Execução**

#### **Opção 1: Interface CLI (Recomendado para desenvolvimento)**
```bash
# Com TypeScript (desenvolvimento)
npm run cli

# Com JavaScript (produção - mais rápido)
npm run cli-build
# OU após compilar uma vez:
npm run build
npm run cli-js
```

**Menu principal:**
```
🎵 === SISTEMA DE CONTROLE DE MÚSICA ===
1. 🎶 Gerenciar Músicas
2. 🎸 Gerenciar Bandas  
3. ⭐ Sistema de Avaliações
4. 🔍 Buscar músicas
5. 🏆 Top músicas
0. ❌ Sair
```

#### **Opção 2: API HTTP (Para integrações)**
```bash
# Com TypeScript (desenvolvimento)
npm run dev  # Servidor em http://localhost:3000

# Com JavaScript (produção)
npm run build
npm start
# OU comando combinado:
npm run prod
```

#### **Opção 3: Produção Otimizada (JavaScript Puro)**
```bash
# Compilar TypeScript para JavaScript
npm run build

# Executar CLI em JavaScript (mais rápido)
npm run cli-js

# Executar servidor em JavaScript
npm run start-js

# Testar conexão com banco em JavaScript
npm run setup-db-js
```

### � **Transpilação TypeScript → JavaScript**

O sistema foi projetado para funcionar tanto com TypeScript quanto com JavaScript transpilado:

#### **🚀 Vantagens da Transpilação:**
- ✅ **Performance:** JavaScript puro executa mais rápido
- ✅ **Deploy simplificado:** Sem dependência do ts-node em produção
- ✅ **Compatibilidade:** Funciona em qualquer ambiente Node.js
- ✅ **Tamanho otimizado:** Código transpilado é mais leve

#### **📋 Processo de Transpilação:**
```bash
# 1. Compilar TypeScript para JavaScript
npm run build

# 2. Verificar arquivos gerados
ls dist/  # Verá todos os .js compilados

# 3. Executar sistema em JavaScript
npm run cli-js        # CLI
npm run start-js      # Servidor HTTP
npm run setup-db-js   # Teste de banco
```

#### **⚡ Scripts Otimizados:**
```bash
# CLI completo (compila + executa)
npm run cli-build

# Produção completa (compila + servidor)
npm run prod

# Limpeza (remove pasta dist)
npm run clean
```

### �📜 **Scripts Disponíveis**
```bash
# 🏗️ Desenvolvimento (TypeScript)
npm run dev          # Servidor com hot reload
npm run cli          # Interface de terminal

# 🔨 Build e Produção (JavaScript)
npm run build        # Compilar TypeScript → JavaScript
npm start            # Executar servidor compilado
npm run cli-js       # CLI em JavaScript puro
npm run prod         # Build + Start combinado

# 🗄️ Banco de Dados
npm run setup-db     # Testar conexão (TypeScript)
npm run setup-db-js  # Testar conexão (JavaScript)
npm run seed         # Popular dados de exemplo

# 🧹 Utilitários
npm run clean        # Remover pasta dist

# 🐳 Docker
docker-compose up -d    # Iniciar banco
docker-compose down     # Parar banco
```

---

## 6. Bibliotecas Essenciais

### 🚀 **Dependências por Prioridade**

#### **Nível 1 - Essencial (Sistema Básico)**
```bash
npm install express typeorm pg dotenv typescript ts-node
npm install -D @types/node @types/express @types/pg
```

#### **Nível 2 - Segurança (Produção)**
```bash
npm install helmet cors express-rate-limit
npm install -D @types/cors
```

#### **Nível 3 - Qualidade (Validação)**
```bash
npm install class-validator class-transformer
```

#### **Nível 4 - Desenvolvimento (Produtividade)**
```bash
npm install -D ts-node-dev
npm install compression morgan
npm install -D @types/compression @types/morgan
```

### 🎯 **O que cada biblioteca faz:**

| Biblioteca | Função | Essencial |
|------------|--------|-----------|
| **express** | Framework web para Node.js | ✅ SIM |
| **typeorm** | ORM para banco de dados | ✅ SIM |
| **pg** | Driver PostgreSQL | ✅ SIM |
| **typescript** | Linguagem principal | ✅ SIM |
| **ts-node** | Execução TypeScript | ✅ SIM |
| **helmet** | Segurança HTTP | ⚠️ RECOMENDADO |
| **cors** | Cross-Origin Resource | ⚠️ RECOMENDADO |
| **class-validator** | Validação de dados | ⚠️ IMPORTANTE |

### 🎯 **Comando de Instalação Única**
```bash
npm install express typeorm pg dotenv helmet cors express-rate-limit class-validator class-transformer compression morgan && npm install -D typescript @types/node @types/express @types/pg @types/cors @types/compression @types/morgan ts-node ts-node-dev
```

### ✅ **Checklist de Instalação**
- [ ] **Node.js** instalado (v18+)
- [ ] **PostgreSQL** ou Docker disponível
- [ ] **Dependências essenciais** instaladas
- [ ] **Arquivo .env** configurado
- [ ] **TypeScript** configurado
- [ ] **Banco de dados** rodando
- [ ] **Teste básico** funcionando

---

## 7. Estrutura do Projeto

```
📦 music-control-system/
├── 📄 README.md              # Documentação principal
├── 📄 DEPENDENCIES.md        # Guia de bibliotecas
├── 📄 package.json           # Scripts e dependências
├── 📄 tsconfig.json          # Configuração TypeScript
├── 📄 docker-compose.yml     # PostgreSQL + PgAdmin
├── 📄 .env                   # Variáveis de ambiente
│
├── 📁 src/
│   ├── 📄 index.ts           # Servidor HTTP Express
│   ├── 📄 cli.ts             # Interface de terminal
│   ├── 📄 data-source.ts     # Configuração TypeORM
│   ├── 📄 setup-db.ts        # Teste de conexão DB
│   │
│   ├── 📁 models/            # Entidades do banco
│   │   ├── 📄 Music.ts       # Entidade música
│   │   ├── 📄 Band.ts        # Entidade banda
│   │   ├── 📄 Producer.ts    # Entidade produtor
│   │   ├── 📄 Rating.ts      # Entidade avaliação
│   │   └── 📄 Playlist.ts    # Entidade playlist
│   │
│   ├── 📁 services/          # Lógica de negócio
│   │   ├── 📄 MusicService.ts    # Serviço de músicas
│   │   ├── 📄 BandService.ts     # Serviço de bandas
│   │   ├── 📄 RatingService.ts   # Serviço de avaliações
│   │   ├── 📄 PlaylistService.ts # Serviço de playlists
│   │   └── 📄 StatsService.ts    # Serviço de estatísticas
│   │
│   ├── 📁 controllers/       # Controladores HTTP
│   ├── 📁 routes/            # Rotas da API
│   ├── 📁 types/             # Interfaces TypeScript
│   └── 📁 seeds/             # Dados iniciais
│
└── 📁 dist/                  # Código JavaScript compilado
```

---

## 8. API Endpoints

### 🎵 **Músicas**
```http
GET    /api/v1/musics           # Listar todas
POST   /api/v1/musics           # Criar nova
GET    /api/v1/musics/:id       # Buscar por ID
PUT    /api/v1/musics/:id       # Atualizar
DELETE /api/v1/musics/:id       # Remover
POST   /api/v1/musics/:id/play  # Reproduzir (incrementar)
GET    /api/v1/musics/top-rated # Mais bem avaliadas
GET    /api/v1/musics/most-played # Mais tocadas
```

### 🎸 **Bandas**
```http
GET    /api/v1/bands            # Listar todas
POST   /api/v1/bands            # Criar nova
GET    /api/v1/bands/:id        # Buscar por ID
PUT    /api/v1/bands/:id        # Atualizar
DELETE /api/v1/bands/:id        # Remover
```

### ⭐ **Avaliações**
```http
GET    /api/v1/ratings          # Listar todas
POST   /api/v1/ratings          # Criar nova
GET    /api/v1/ratings/:id      # Buscar por ID
PUT    /api/v1/ratings/:id      # Atualizar
DELETE /api/v1/ratings/:id      # Remover
```

### 🔍 **Busca**
```http
GET    /api/v1/search?q=termo   # Busca geral
GET    /api/v1/musics/search    # Busca em músicas
GET    /api/v1/bands/search     # Busca em bandas
```

### 📊 **Estatísticas**
```http
GET    /api/v1/stats            # Estatísticas gerais
GET    /api/v1/stats/top        # Top músicas
GET    /api/v1/stats/genres     # Por gêneros
```

---

## 9. Docker

### 📋 **Serviços Configurados**
```yaml
# PostgreSQL - Banco de dados principal
postgres:15-alpine
  - Porta: 5432
  - Usuário: music_user
  - Senha: music_password
  - Database: music_control

# PgAdmin - Interface de administração
pgadmin4:latest
  - Porta: 8080
  - Email: admin@musiccontrol.com
  - Senha: admin123
```

### 🚀 **Comandos Docker**
```bash
# Iniciar todos os serviços
docker-compose up -d

# Ver logs dos serviços
docker-compose logs -f

# Parar todos os serviços
docker-compose down

# Remover volumes (⚠️ apaga dados)
docker-compose down -v

# Ver status dos containers
docker ps
```

### 🔧 **URLs Importantes**
- 🏠 **Aplicação:** http://localhost:3000
- 🗄️ **PgAdmin:** http://localhost:8080
- 🔧 **Health check:** http://localhost:3000/health

---

## 10. Status Final

### 🏁 **PROJETO COMPLETO ✅**

O sistema está **100% funcional** e **pronto para uso**!

- ✅ **Backend completo** com todas as funcionalidades
- ✅ **Interface CLI** para desenvolvimento fácil  
- ✅ **Banco populado** com 60+ músicas
- ✅ **Documentação completa** com guias detalhados
- ✅ **Código comentado** para fácil manutenção
- ✅ **Build otimizado** para produção

### 📊 **Dados do Sistema**

#### **🎵 Catálogo Musical (60+ músicas)**
- **Rock/Metal:** AC/DC, Metallica, Led Zeppelin, Queen, etc.
- **Pop:** Michael Jackson, Madonna, Coldplay, etc.
- **Hip-Hop:** Eminem, Jay-Z, Drake, etc.
- **Eletrônica:** Daft Punk, Calvin Harris, etc.
- **Jazz:** Miles Davis, John Coltrane, etc.
- **Reggae:** Bob Marley, Jimmy Cliff, etc.

#### **🎸 Artistas (26+ bandas/artistas)**
- Dados realistas com país de origem
- Gêneros principais definidos
- Biografias e anos de formação
- Status ativo/inativo

### 🎯 **Sistema Pronto Para:**

#### **✅ Desenvolvimento**
- Interface CLI funcional
- Hot reload configurado
- Banco populado com dados
- Todas as operações CRUD

#### **✅ Produção**
- Build otimizado
- Variáveis de ambiente
- Segurança implementada
- Docker configurado

#### **✅ Integração**
- APIs REST completas
- Documentação detalhada
- Tipos TypeScript definidos
- Estrutura escalável

#### **✅ Manutenção**
- Código totalmente comentado
- Arquitetura clara
- Separação de responsabilidades
- Padrões de projeto aplicados

---

## 🚨 Problemas Comuns e Soluções

### **Erro: Cannot find module**
```bash
# Solução: Instalar tipos TypeScript
npm install -D @types/[nome-da-biblioteca]
```

### **Erro: Connection failed**
```bash
# Solução: Verificar Docker e configurações .env
docker-compose up -d
npm run setup-db
```

### **Erro: Port already in use**
```bash
# Solução: Alterar porta no .env ou matar processo
PORT=3001 npm run dev
```

---

## 🎯 Comandos de Início Rápido

```bash
# Instalação completa
git clone <repositorio>
cd music-control-system
npm install
docker-compose up -d
npm run setup-db

# Execução
npm run cli         # Interface CLI
# OU
npm run dev         # Servidor HTTP
```

---

**🎵 Divirta-se explorando o sistema de controle de música! 🎵**

---

### 📝 Licença
Este projeto está sob a licença MIT.

### 👨‍💻 Autor
Desenvolvido com ❤️

⭐ **Se este projeto foi útil, considere dar uma estrela no repositório!**