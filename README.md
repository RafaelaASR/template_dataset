# Analyzer Dataset

Ferramenta de análise de dados que permite enviar um dataset em CSV, escolher um método de machine learning (ou enviar parâmetros personalizados) e visualizar os resultados de forma interativa.

Trabalho acadêmico desenvolvido por alunos do 8º semestre de Sistemas de Informação da Universidade de Taubaté (UNITAU), 2026.

## Tecnologias

| Parte    | Tecnologia                          |
|----------|-------------------------------------|
| Backend  | Python 3.11, FastAPI, Uvicorn       |
| Frontend | Vue 3, Vuetify, Vite                |
| Execução | Docker e Docker Compose             |

## Estrutura do projeto

```
.
├── backend/              # API em FastAPI (main.py)
├── analyzer_dataset/     # Frontend em Vue
├── datasets/             # Datasets de exemplo / arquivos enviados
├── Dockerfile            # Imagem do backend
├── docker-compose.yml    # Sobe backend e frontend juntos
└── requirements.txt      # Dependências Python
```

## Endereços após iniciar

| Serviço  | URL                           |
|----------|-------------------------------|
| Frontend | http://localhost:5173         |
| Backend  | http://localhost:8000         |
| API docs | http://localhost:8000/docs    |

---

### Linux

**1. Instale o Docker e o Docker Compose**

Exemplo para Ubuntu/Debian:

```bash
sudo apt update
sudo apt install -y docker.io docker-compose-v2 git
```

Para outras distribuições, siga a documentação oficial: https://docs.docker.com/engine/install/

**2. Permita usar o Docker sem `sudo`** (opcional)

```bash
sudo usermod -aG docker $USER
```

Depois, saia da sessão e entre novamente.

**3. Clone o repositório**

```bash
git clone <URL_DO_REPOSITORIO>
cd <NOME_DA_PASTA>
```

**4. Suba os containers**

Confira qual versão do Compose você tem:

```bash
docker compose version
ou
docker-compose version
```

Na primeira vez, o frontend executa `npm install`, o que pode levar alguns minutos.

> O `docker-compose` (com hífen) é a versão antiga e não recebe mais atualizações. Se der o erro `KeyError: 'ContainerConfig'`, rode `docker-compose down` e tente de novo, ou instale a versão nova com `sudo apt install docker-compose-v2`.

**5. Acesse** http://localhost:5173

**6. Para parar**

Pressione `Ctrl + C` no terminal e depois execute:

```bash
docker compose down
# ou, na versão antiga:
docker-compose down
```

### Windows

**1. Instale os pré-requisitos**

- [Git para Windows](https://git-scm.com/download/win)
- [Docker Desktop](https://www.docker.com/products/docker-desktop/)

Durante a instalação do Docker Desktop, mantenha marcada a opção **Use WSL 2 instead of Hyper-V**. Se o Windows pedir, reinicie o computador.

**2. Abra o Docker Desktop**

Aguarde até o ícone da baleia indicar que o Docker está em execução.

**3. Clone o repositório** (PowerShell ou Prompt de Comando)

```powershell
git clone <URL_DO_REPOSITORIO>
cd <NOME_DA_PASTA>
```

**4. Suba os containers**

```powershell
docker compose up --build
```

**5. Acesse** http://localhost:5173

**6. Para parar**

Pressione `Ctrl + C` e execute:

```powershell
docker compose down
```

---

## Opção 2: Executar sem Docker

Requisitos: Python 3.11 e Node.js 22.

### Backend

**Linux**

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
cd backend
uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

**Windows (PowerShell)**

```powershell
python -m venv venv
venv\Scripts\Activate.ps1
pip install -r requirements.txt
cd backend
uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

Se o PowerShell bloquear a ativação do ambiente virtual, execute uma vez:

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

### Frontend

Em outro terminal, o comando é o mesmo nos dois sistemas:

```bash
cd analyzer_dataset
npm install
npm run dev
```

---

## Como usar

1. Clique em **Adicionar dataset** e selecione um arquivo `.csv`.
2. Escolha o **Método** de análise.
3. (Opcional) Marque **Personalizada** e envie um arquivo `.txt` com os parâmetros.
4. Defina o percentual de **Teste** (padrão: 20%).
5. Clique em **Executar** e acompanhe os resultados na tela.

## Comandos úteis

Nos exemplos abaixo, se você usa o Compose antigo no Linux, troque `docker compose` por `docker-compose`.

| Ação                              | Comando                              |
|-----------------------------------|--------------------------------------|
| Subir em segundo plano            | `docker compose up -d`               |
| Ver logs                          | `docker compose logs -f`             |
| Ver logs só do backend            | `docker compose logs -f backend`     |
| Reconstruir após mudar dependências | `docker compose up --build`        |
| Parar e remover containers        | `docker compose down`                |

## Problemas comuns

**Porta já em uso (8000 ou 5173)**
Feche o programa que usa a porta ou altere o mapeamento em `ports` no `docker-compose.yml`, por exemplo `"8001:8000"`.

**`permission denied` ao usar Docker no Linux**
Use `sudo docker compose up --build` ou siga o passo de adicionar o usuário ao grupo `docker`.

**Docker não inicia no Windows**
Confirme que a virtualização está ativada na BIOS e que o WSL 2 está instalado (`wsl --install` no PowerShell como administrador).

**Frontend demora a iniciar**
É normal na primeira execução, pois o `npm install` roda dentro do container. Acompanhe com `docker compose logs -f frontend`.
