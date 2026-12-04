# Gerenciamento de Containers: Portainer & Autoheal

Este repositório contém a infraestrutura base para o gerenciamento visual de containers Docker (via Portainer) e o monitoramento automatizado de saúde e autorrecuperação (via Autoheal).

A aplicação está configurada para ser exposta de forma segura através do Traefik, utilizando variáveis de ambiente para fácil replicação e adequação à arquitetura multi-site.

# 🚀 O que esta stack faz?
1. Portainer CE: Fornece uma interface gráfica leve e poderosa para gerenciar seus ambientes Docker (containers, imagens, volumes, redes, etc.).
2. Autoheal: Um utilitário invisível que monitora containers que possuem `healthcheck` configurado. Se o status de um container mudar para `unhealthy`, o Autoheal o reinicia automaticamente.

# 📋 Pré-requisitos
Antes de iniciar, certifique-se de que o servidor (host) possui:
* Docker e Docker Compose instalados.
* Uma rede externa chamada frontend já criada (usada pelo Traefik para proxy reverso). 
* Caso não exista, crie com:
```bash
docker network create frontend
```

# ⚙️ Primeira Configuração

Copie o o arquivo `.env_example` renomeando para `.env` no mesmo diretório do docker-compose.yml e ajuste os valores das variáveis.

Exemplo de arquivo .env:

```
# Nome do serviço (usado para nomear o container e montar a URL)
SERVICE=portainer

# Subdomínio do nó atual (ex: aaa, bbb)
SUBDOMAIN=xxx

# Domínio principal
DOMAIN=dominio.com
```

(Com a configuração acima, o Portainer ficará acessível em: https://portainer-xxx.dominio.com)

# 📦 Instalação e Execução
Para iniciar os serviços, execute o comando abaixo no diretório onde está o docker-compose.yml:

```bash
docker compose up -d
```

Verifique se os containers subiram corretamente:

```bash
docker compose ps
```

# 💻 Uso Básico: Portainer 

1. Primeiro Acesso

Acesse a URL gerada pela sua configuração (ex: https://portainer-xxx.dominio.com).

Atenção: O primeiro acesso deve ser feito em até 5 minutos após a inicialização do container por questões de segurança.

2. Criação do Administrador

Logo na primeira tela, o Portainer exigirá que você defina uma senha forte para o usuário `admin`.

3. Conectando ao Ambiente Local

Após criar o usuário, clique em "Get Started" (ou "Começar") e selecione o ambiente local que já aparecerá configurado via `docker.sock`. A partir daí, você terá acesso completo à dashboard com todos os seus containers, volumes e imagens.

# 🩺 Uso Básico: Autoheal

O Autoheal já está rodando de forma passiva. Para que ele comece a proteger os seus outros containers, você precisa atender a dois requisitos na configuração (no docker-compose.yml) dos containers que deseja monitorar:

1. Healthcheck: O container alvo deve ter um bloco de `healthcheck` funcional configurado.

2. Label de ativação: Você deve adicionar a label autoheal=true no serviço.

Exemplo prático de um serviço monitorado pelo Autoheal:

```yml
services:
  meu-app-web:
    image: nginx:latest
    labels:
      - "autoheal=true" # <--- Ativa o Autoheal para este container
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost"]
      interval: 30s
      timeout: 10s
      retries: 3
```

Se o `nginx` do portainer parar de responder ao curl e o status mudar para `unhealthy`, o Autoheal detectará a falha nos próximos 10 segundos e executará um `docker restart` no container automaticamente, registrando a ação nos logs.

