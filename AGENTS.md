# AGENTS.md: contexto para agentes de IA (Codex, Claude Code e outros)

Leia este arquivo inteiro antes de qualquer tarefa. Ele é a fonte única de
contexto do projeto. Se algo aqui estiver desatualizado, corrija-o no mesmo PR
da sua mudança.

## Visão geral

Projeto da **IARATEC / Fabriqueta**, com duas frentes:

1. **Pesquisa EDCS** ("Educação Digital Crítica"): página `index.html` (arquivo
   único, HTML/CSS/JS inline) com um questionário para trabalhadores da educação.
   As respostas do formulário vão para um **Google Apps Script**
   (`script.google.com/macros/s/.../exec`), não para a VM.
2. **Automação 24h (Eco Cisterna / Iara)**: **n8n** auto-hospedado na VM, para
   fluxos de automação, incluindo processamento de vídeo.

Idioma do projeto: **português do Brasil** (código, commits, docs e UI).

## Infraestrutura (Google Cloud)

| Item | Valor |
|---|---|
| Projeto GCP | `pelagic-earth-461318-s3` |
| VM | `fabriqueta-iaratec`: e2-small, Ubuntu 22.04, zona `southamerica-east1-a` |
| Disco | 30 GB, persistente padrão |
| Rede | VPC `fabriqueta-iaratec-vpc`, sub-rede `fabriqueta-iaratec-subnet` |
| IP interno / externo | `10.54.0.2` / `35.247.216.218` (estático, reservado como `n8n-ip`) |
| Tag de rede | `fabriqueta-iaratec` |
| Firewall | `fabriqueta-iaratec-ssh` (22), `fabriqueta-iaratec-web` (80, 443) |
| Instalado no host | Docker CE + Compose plugin, python3, ffmpeg, fail2ban, unattended-upgrades, curl, openssl |
| Pasta de trabalho | `/opt/fabriqueta/` (marcador `bootstrap-completo`) |

**Não há Nginx, Node nem banco de dados no host.** Tudo roda em containers.
A e2-small tem só **2 GB de RAM**, então evite serviços pesados e prefira imagens `alpine`.

## Estrutura do repositório

```
index.html                 ← o site (servido na raiz pelo Caddy)
AGENTS.md / CLAUDE.md      ← contexto para agentes (não são servidos)
deploy/
  docker-compose.yml       ← serviços caddy + n8n (restart: always)
  Caddyfile                ← servidor web; SITE_ADDRESS vem do .env
  .env.example             ← modelo; o .env real só existe na VM
  GUIA.md                  ← passo a passo de implantação para humanos
```

Na VM, o repositório fica clonado em `/opt/fabriqueta/educacaodigitalcritica`.
O Caddy monta a raiz do repo em `/srv` (somente leitura) e **oculta** `.git`,
`deploy/` e `*.md`. Se criar arquivos que não devem ser públicos, adicione-os
à diretiva `hide` do `Caddyfile`.

## Serviços

| Serviço | Imagem | Exposição |
|---|---|---|
| `caddy` | `caddy:2-alpine` | portas 80/443 públicas; HTTPS automático quando `SITE_ADDRESS` for um domínio |
| `n8n` | `docker.n8n.io/n8nio/n8n` | **apenas `127.0.0.1:5678`**; acesso por túnel SSH até haver domínio + HTTPS |

Volumes nomeados: `caddy_data` (certificados, **não apagar**), `caddy_config`,
`n8n_data` (workflows e credenciais). A pasta `/opt/fabriqueta/arquivos` do host
aparece como `/files` dentro do n8n.

⚠️ A imagem oficial do n8n **não contém ffmpeg**. Fluxos de vídeo vão exigir
uma imagem própria (Dockerfile estendendo a oficial). Isso ainda não foi feito.

## Comandos frequentes

```bash
# Entrar na VM (Cloud Shell ou máquina com gcloud logado)
gcloud config set project pelagic-earth-461318-s3
gcloud compute ssh fabriqueta-iaratec --zone southamerica-east1-a

# Na VM, em /opt/fabriqueta/educacaodigitalcritica/deploy
sudo docker compose config -q          # validar
sudo docker compose up -d              # subir/aplicar mudanças
sudo docker compose ps                 # estado
sudo docker compose logs -f caddy      # logs
git -C .. pull                         # atualizar o site (sem reiniciar nada)

# Túnel para o n8n (no computador local)
gcloud compute ssh fabriqueta-iaratec --zone southamerica-east1-a -- -N -L 5678:localhost:5678
```

## Regras de trabalho

1. **Nunca faça push direto no `main`.** Trabalhe em um branch próprio
   (`codex/<tarefa>` ou `claude/<tarefa>`) e abra um Pull Request. O
   responsável humano revisa e aprova.
2. **Um agente por branch.** Codex e Claude não editam o mesmo branch ao mesmo
   tempo.
3. **Segredos nunca vão para o Git nem para o chat.** Isso inclui o `.env`, a
   `N8N_ENCRYPTION_KEY`, tokens, chaves de API e códigos de login. Use
   `.env.example` com valores vazios.
4. **Mudanças na infraestrutura (firewall, VM, IAM, DNS) exigem confirmação
   humana antes.** Prefira comandos de leitura (`describe`, `list`, `ps`) para
   diagnosticar.
5. **Valide antes de propor:** rode `docker compose config -q` e
   `caddy validate` em toda mudança no `deploy/`.
6. **Explique os passos.** O responsável gosta de ser assessorado: diga o que
   cada comando faz e por quê.
7. Mantenha `restart: always` em todos os serviços de longa duração.
8. Atualize este arquivo e o `deploy/GUIA.md` quando mudar arquitetura,
   serviços ou comandos.

## Estado atual (atualize ao concluir etapas)

- [x] VM criada com Docker (bootstrap)
- [x] Arquivos de implantação criados (`deploy/`)
- [ ] Verificação da VM: containers, regra `fabriqueta-iaratec-web`, resposta HTTP
- [ ] Fase 1: site no ar via Caddy na porta 80
- [ ] Fase 2: n8n rodando (acesso por túnel)
- [ ] Fase 3: domínio + HTTPS (site e `n8n.<domínio>`)
- [ ] Imagem do n8n com ffmpeg
- [ ] Deploy automático via GitHub Actions (Workload Identity Federation, sem chaves)
- [ ] Endurecimento: SSH via IAP (fechar a 22), snapshots diários, alerta de orçamento
