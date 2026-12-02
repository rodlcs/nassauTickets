# nassauTickets

Sistema de Controle de Atendimento para um Laboratório de Análises Clínicas.

## Descrição

O **nassauTickets** controla a emissão, a fila, a chamada e o atendimento de senhas em um laboratório de análises clínicas. O cliente retira a senha de forma anônima em um totem, acompanha a chamada em um painel (com áudio) e é atendido em um guichê por um atendente. O gestor acompanha relatórios diários e mensais, com auditoria.

O sistema trabalha com três agentes:

- **AS (Agente Sistema):** emite senhas, comunica-se com o banco de dados, atualiza o painel e responde aos comandos dos demais agentes.
- **AA (Agente Atendente):** chama o próximo cliente e realiza o atendimento no guichê. O gestor é um atendente com perfil adicional.
- **AC (Agente Cliente):** emite a senha pelo totem, de forma anônima, e aguarda a chamada no painel.

E com três tipos de senha:

- **SP:** Senha Prioritária
- **SG:** Senha Geral
- **SE:** Senha para retirada de Exames

## Objetivo

Desenvolver uma aplicação Web completa, aplicando práticas de organização de projeto, versionamento com Git/GitHub, documentação, desenvolvimento com React e integração entre frontend, backend e banco de dados. Projeto da disciplina **Coding: Mobile de Alta Performance**.

## Funcionalidades

- Emissão de senhas pelo totem (SP, SG e SE), numeradas no padrão `YYMMDD-PPSQ`, com sequência reiniciada a cada dia.
- Fila com regra de prioridade `[SP] → [SE|SG] → [SP] → [SE|SG]`.
- Painel com as 5 últimas senhas chamadas, sem mostrar a próxima, com áudio (prioridade, senha e guichê) e indicação de "Última chamada".
- Tela do guichê: chamar próxima, iniciar atendimento, finalizar, chamar novamente e registrar não comparecimento.
- Máquina de estados da senha: `EMITIDA → AGUARDANDO → CHAMADA → CHAMADA_NOVAMENTE → EM_ATENDIMENTO → ATENDIDA`, com o desvio para `NÃO_COMPARECEU`.
- Login do atendente, com perfil adicional de gestor.
- Expediente das 7h às 17h, com descarte das senhas que sobraram na fila.
- Relatórios diário e mensal: quantitativos, tempo médio, relatório detalhado e relatório de auditoria.
- Tratamento de concorrência entre guichês e comportamento do frontend diante de falhas do backend.

## Vídeo de apresentação

Apresentação do projeto (até 1 minuto): [apresentacao.mp4](apresentacao.mp4)

## Tecnologias utilizadas

| Camada | Tecnologia |
|---|---|
| Frontend | React 19, Vite e React Router |
| Backend | Python e Flask (Flask-CORS, python-dotenv, mysql-connector-python) |
| Banco de dados | MySQL 8.0 |
| Versionamento | Git e GitHub |

### Justificativa da escolha do backend

O backend foi desenvolvido em **Python com Flask**:

- **Simplicidade:** o Flask é um microframework enxuto, adequado a uma API REST com poucas rotas e regras de negócio bem definidas.
- **Legibilidade:** o código Python é claro, o que facilita a implementação das regras de prioridade, da máquina de estados e dos relatórios.
- **Integração com MySQL:** há drivers maduros para o MySQL 8.0 e suporte a transações e bloqueios, fundamentais no tratamento de concorrência.
- **Familiaridade:** o desenvolvedor tem mais afinidade com Python, o que reduz o tempo de desenvolvimento.

## Arquitetura

```
┌───────────────┐   HTTP / JSON   ┌───────────────┐    SQL    ┌───────────────┐
│   Frontend    │ ──────────────► │    Backend    │ ────────► │     MySQL     │
│ React + Vite  │ ◄────────────── │ Flask (API)   │ ◄──────── │      8.0      │
└───────────────┘                 └───────────────┘           └───────────────┘
 Totem · Painel                    Regras de negócio
 Guichê · Relatórios               Fila · Estados · Relatórios
```

O frontend consome a API REST do backend, que aplica as regras de negócio e persiste os dados no MySQL. Em desenvolvimento, o Vite encaminha as chamadas `/api` para o Flask (proxy), então não há configuração de CORS no navegador.

## Estrutura do repositório

```
nassauTickets/
├── backend/
│   ├── database/         # schema.sql: criação das tabelas
│   ├── routes/           # rotas da API (Blueprints do Flask)
│   ├── services/         # regras de negócio e acesso ao banco
│   ├── app.py            # aplicação Flask
│   ├── db.py             # conexão com o MySQL
│   ├── seguranca.py      # token e proteção de rotas
│   ├── seed.py           # cadastros iniciais (guichês e gestor)
│   └── requirements.txt
├── docs/
│   ├── branding/         # identidade visual
│   ├── mer/              # modelo entidade-relacionamento
│   ├── mockups/          # telas do sistema
│   ├── models/uml/       # diagramas UML
│   └── requirements/     # requisitos e regras de negócio
├── frontend/
│   └── src/
│       ├── auth/         # sessão do usuário
│       ├── components/   # componentes reutilizáveis
│       ├── pages/        # telas: Totem, Painel, Login, Guiche e Relatorios
│       └── services/     # cliente HTTP e áudio
├── .gitignore
├── LICENSE
└── README.md
```

## Pré-requisitos

- Node.js 22 ou superior e npm
- Python 3.12 ou superior
- MySQL 8.0
- Git

## Instalação

### 1. Clonar o repositório

```bash
git clone https://github.com/rodlcs/nassauTickets.git
cd nassauTickets
git checkout dev
```

### 2. Banco de dados

Em um cliente MySQL (MySQL Workbench ou terminal), logado como `root`, execute:

```sql
CREATE DATABASE nassau_tickets CHARACTER SET utf8mb4;
CREATE USER 'nassau_app'@'localhost' IDENTIFIED BY 'escolha_uma_senha';
GRANT SELECT, INSERT, UPDATE, DELETE ON nassau_tickets.* TO 'nassau_app'@'localhost';
```

Depois, com o banco `nassau_tickets` selecionado (`USE nassau_tickets;`), execute o conteúdo do arquivo `backend/database/schema.sql`. Ele cria as 6 tabelas e os três tipos de senha. No MySQL Workbench, abra o arquivo em **File → Open SQL Script** e execute tudo.

### 3. Backend

```bash
cd backend
python -m venv .venv
```

Ative o ambiente virtual (Windows PowerShell: `.\.venv\Scripts\Activate.ps1`; Git Bash: `source .venv/Scripts/activate`; Linux e macOS: `source .venv/bin/activate`) e instale as dependências:

```bash
pip install -r requirements.txt
```

### 4. Configuração (`backend/.env`)

Copie o modelo e preencha os valores:

```bash
cp .env.example .env
```

| Variável | Descrição |
|---|---|
| `DB_HOST` | Servidor do MySQL (padrão: `localhost`) |
| `DB_PORT` | Porta do MySQL (padrão: `3306`) |
| `DB_USER` | Usuário do banco (`nassau_app`) |
| `DB_PASSWORD` | Senha do usuário do banco |
| `DB_NAME` | Nome do banco (`nassau_tickets`) |
| `SECRET_KEY` | Chave que assina os tokens de login |
| `EXPEDIENTE_ATIVO` | `true` aplica o horário das 7h às 17h. Use `false` apenas para testes fora do expediente. |

Para gerar a `SECRET_KEY`:

```bash
python -c "import secrets; print(secrets.token_hex(32))"
```

O arquivo `.env` contém segredos e **não é versionado**.

### 5. Cadastros iniciais

Ainda na pasta `backend`, com o ambiente virtual ativo:

```bash
python seed.py
```

Ele cria os guichês 1 a 3 e pede o nome, o login e a senha do gestor (mínimo de 8 caracteres). A senha é guardada apenas como hash.

### 6. Frontend

```bash
cd frontend
npm install
```

## Execução

São necessários dois terminais.

**Backend**

```bash
cd backend
python app.py
```

A API sobe em `http://localhost:5000`. Para conferir, acesse `http://localhost:5000/api/saude`.

**Frontend**

```bash
cd frontend
npm run dev
```

A aplicação sobe em `http://localhost:5173`.

### Telas

| Tela | Endereço | Quem usa |
|---|---|---|
| Totem | `/` | Cliente |
| Painel de chamadas | `/painel` | Cliente |
| Login | `/login` | Atendente e gestor |
| Guichê | `/guiche` | Atendente e gestor |
| Relatórios | `/relatorios` | Gestor |

No painel, clique em **Ativar áudio** (o navegador só libera o som depois de um clique). O áudio usa a síntese de voz do navegador e funciona melhor no Chrome e no Edge.

## API

| Método e rota | Acesso | Função |
|---|---|---|
| `POST /api/senhas` | Público | Emite uma senha (`{"tipo": "SP"}`, `"SG"` ou `"SE"`) |
| `GET /api/painel` | Público | As 5 últimas senhas chamadas |
| `GET /api/expediente` | Público | Informa se o laboratório está aberto |
| `GET /api/saude` | Público | Verifica a API e o banco |
| `POST /api/login` | Público | Autentica o atendente e devolve o token |
| `GET /api/eu` | Login | Dados da sessão |
| `POST /api/chamadas/proxima` | Login | Chama a próxima senha (`{"guiche": 1}`) |
| `GET /api/atendimentos/atual` | Login | Senha em aberto do atendente |
| `POST /api/atendimentos/<id>/iniciar` | Login | Inicia o atendimento |
| `POST /api/atendimentos/<id>/finalizar` | Login | Finaliza o atendimento |
| `POST /api/atendimentos/<id>/rechamar` | Login | Chama novamente (segunda e última chamada) |
| `POST /api/atendimentos/<id>/nao-compareceu` | Login | Registra o não comparecimento |
| `POST /api/expediente/encerrar` | Gestor | Descarta as senhas que sobraram na fila |
| `GET /api/relatorios/diario?data=AAAA-MM-DD` | Gestor | Relatório do dia |
| `GET /api/relatorios/mensal?mes=AAAA-MM` | Gestor | Relatório do mês |

As rotas protegidas exigem o cabeçalho `Authorization: Bearer <token>`.

## Regras de negócio

- **Prioridade:** a cada atendimento considera-se uma SP, quando houver; em seguida, SE ou SG, com preferência para SE. Qualquer guichê atende qualquer tipo. Se a fila de um tipo estiver vazia, segue-se a ordem de prioridade.
- **Numeração:** `YYMMDD-PPSQ`, por exemplo `261126-SP001`. A sequência é por tipo e reinicia todo dia.
- **Chamadas:** no máximo duas por senha. Depois da segunda sem comparecimento, a senha vira `NÃO_COMPARECEU`.
- **Expediente:** das 7h às 17h. Atendimentos já iniciados podem ser concluídos depois do horário. Ao final do expediente, as senhas que ficaram na fila são descartadas.
- **Painel:** exibe as 5 últimas chamadas e nunca a próxima senha.
- **Relatórios:** para senhas não atendidas, os campos de atendimento ficam em branco.

## Segurança, concorrência e disponibilidade

- **Concorrência:** a escolha da próxima senha usa uma trava do MySQL (`GET_LOCK`) e bloqueio de linha (`FOR UPDATE`), e a numeração tem restrição de unicidade no banco. Dois guichês nunca recebem a mesma senha.
- **Segurança:** senhas guardadas com hash, token assinado com validade de 8 horas, rotas protegidas por perfil, consultas parametrizadas e mensagens de erro genéricas para o cliente.
- **Auditoria:** cada mudança de estado da senha é registrada em `senha_historico`, e o relatório de auditoria traz atendente, guichê, chamadas, início e fim.
- **LGPD:** o cliente é anônimo, e nenhum dado pessoal dele é coletado.
- **Falhas do backend ou do banco:** o totem e o painel exibem uma mensagem clara, mantêm a tela e voltam a funcionar quando a conexão retorna.
- **Acessibilidade:** alto contraste, fontes grandes, rótulos nos campos, regiões de aviso para leitores de tela e áudio nas chamadas.

## Documentação

| Artefato | Local |
|---|---|
| Requisitos funcionais, não funcionais e regras de negócio | [`docs/requirements/requisitos.md`](docs/requirements/requisitos.md) |
| Modelo entidade-relacionamento | [`docs/mer/mer.md`](docs/mer/mer.md) |
| Diagramas UML (casos de uso, estados e sequência) | [`docs/models/uml/diagramas-uml.md`](docs/models/uml/diagramas-uml.md) |
| Mockups das telas | [`docs/mockups/`](docs/mockups/) |

### Interpretações adotadas

O enunciado deixa alguns pontos em aberto. As decisões tomadas até aqui:

- **Ciclo SE/SG:** após uma SP vem "SE ou SG", com SE tendo preferência.
- **Não comparecimento:** é registrado manualmente pelo atendente, depois da segunda chamada.
- **Descarte no fim do expediente:** a senha continua `AGUARDANDO` e recebe a data do descarte.
- **Guichês:** três guichês criados pelo `seed.py`.
- **Regra dos 5%:** ainda não implementada, porque o enunciado não define como aplicá-la.

## Membros

| Nome | Matrícula | Papel |
|---|---|---|
| Rodrigo Lucas Ferreira | 01811731 | Scrum Master e Desenvolvedor
| Joaquim Murilo Gonçalves de Carvalho | 01864911 |  Documentador, e Testador|

## Branches

| Branch | Finalidade |
|---|---|
| `main` | Versão estável, atualizada apenas por merge vindo da `dev`. |
| `dev` | Branch de desenvolvimento. Todo o código é enviado primeiro para ela. |

Fluxo de trabalho:

1. O desenvolvimento é feito na `dev`, com commits pequenos e objetivos.
2. Ao concluir uma etapa, a `dev` é integrada à `main` por merge.

Os commits seguem o padrão `tipo: descrição`, por exemplo `feat:`, `fix:`, `docs:` e `chore:`.

## Licença

Distribuído sob a licença MIT. Veja o arquivo [LICENSE](LICENSE).
