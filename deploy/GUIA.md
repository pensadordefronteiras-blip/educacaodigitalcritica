# Guia de implantação: VM fabriqueta-iaratec

Estrutura na VM:

```
/opt/fabriqueta/
├── arquivos/                    ← pasta compartilhada com o n8n (/files)
└── educacaodigitalcritica/      ← este repositório (o site é a raiz)
    └── deploy/
        ├── docker-compose.yml   ← Caddy + n8n (restart: always)
        ├── Caddyfile            ← configuração do servidor web
        ├── .env.example         ← modelo de variáveis
        └── .env                 ← suas variáveis (criado na VM, fora do Git)
```

## Passo 0: entrar na VM (pelo Cloud Shell)

```bash
gcloud config set project pelagic-earth-461318-s3
gcloud compute ssh fabriqueta-iaratec --zone southamerica-east1-a
```

## Passo 1: memória extra (swap de 2 GB)

A e2-small tem só 2 GB de RAM. O n8n e o ffmpeg podem estourar isso.

```bash
sudo fallocate -l 2G /swapfile && sudo chmod 600 /swapfile
sudo mkswap /swapfile && sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
free -h
```

## Passo 2: clonar o repositório

```bash
sudo mkdir -p /opt/fabriqueta/arquivos
sudo chown -R $USER:$USER /opt/fabriqueta
sudo chown 1000:1000 /opt/fabriqueta/arquivos      # usuário "node" do n8n
cd /opt/fabriqueta
git clone https://github.com/pensadordefronteiras-blip/educacaodigitalcritica.git
cd educacaodigitalcritica/deploy
```

## Passo 3: criar o .env

```bash
cp .env.example .env
sed -i "s|^N8N_ENCRYPTION_KEY=.*|N8N_ENCRYPTION_KEY=$(openssl rand -hex 32)|" .env
grep N8N_ENCRYPTION_KEY .env     # COPIE e guarde num cofre de senhas
chmod 600 .env
```

## Passo 4: validar e subir

```bash
sudo docker compose config -q && echo "compose OK"
sudo docker run --rm -v "$PWD/Caddyfile:/c:ro" -e SITE_ADDRESS=:80 \
  caddy:2-alpine caddy validate --config /c --adapter caddyfile
sudo docker compose up -d
sudo docker compose ps
```

## Passo 5: testar

- Site: abra `http://35.247.216.218` no navegador.
- Arquivos internos ocultos: `curl -I http://35.247.216.218/deploy/.env` deve dar **404**.
- n8n: no seu computador, abra um túnel SSH:
  ```bash
  gcloud compute ssh fabriqueta-iaratec --zone southamerica-east1-a -- -N -L 5678:localhost:5678
  ```
  Depois acesse `http://localhost:5678` e crie a conta de administrador.

## Atualizar o site depois de um push

```bash
cd /opt/fabriqueta/educacaodigitalcritica && git pull
```

O Caddy lê os arquivos direto da pasta, então não precisa reiniciar.

## Fase 3: domínio + HTTPS

1. No seu provedor de DNS, crie registros **A**: `seudominio.com.br` e `n8n.seudominio.com.br` apontando para `35.247.216.218`.
2. Confira a propagação com `dig +short seudominio.com.br`.
3. Edite `deploy/.env`: troque `SITE_ADDRESS` pelo domínio e preencha as linhas de `N8N_*` da Fase 3.
4. No `Caddyfile`, descomente o bloco `{$N8N_ADDRESS}`.
5. Rode `sudo docker compose up -d` e acompanhe com `sudo docker compose logs -f caddy` até aparecer "certificate obtained".

## Comandos úteis

| Ação | Comando |
|---|---|
| Ver logs | `sudo docker compose logs -f` |
| Reiniciar tudo | `sudo docker compose restart` |
| Atualizar imagens | `sudo docker compose pull && sudo docker compose up -d` |
| Backup do n8n | `sudo docker run --rm -v deploy_n8n_data:/d -v /opt/fabriqueta:/b alpine tar czf /b/n8n-backup.tgz -C /d .` |
