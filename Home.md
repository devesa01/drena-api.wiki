# Deploy para Raspberry Pi
 
## Arquitetura
 
```
Internet
   │
   ▼
Nginx (80/443)
   │  reverse proxy
   ▼
Node.js API (porta 3000 — interna)
   │
   ├── PostgreSQL (porta 5432 — interna)
   └── Redis (porta 6379 — interna)
```
 
O Nginx é o único serviço exposto para o exterior. A API, PostgreSQL e Redis só comunicam internamente.
 
---
 
## Setup inicial (fazer UMA vez)
 
### 1. No teu computador — preparar SSH
 
```bash
# Gerar chave SSH dedicada para o GitHub Actions
ssh-keygen -t ed25519 -C "github-actions" -f ~/.ssh/github_actions
 
# Copiar a chave pública para o Raspberry Pi
ssh-copy-id -i ~/.ssh/github_actions.pub pi@teu-ip
```
 
### 2. No Raspberry Pi — copiar ficheiros
 
```bash
# No teu computador
scp docker-compose.prod.yml pi@teu-ip:~/chat/
scp nginx/nginx.conf pi@teu-ip:~/chat/nginx/
scp .env.prod.example pi@teu-ip:~/chat/.env.prod
```
 
```bash
# No Raspberry Pi — editar o .env.prod com os valores reais
nano ~/chat/.env.prod
```
 
### 3. No Raspberry Pi — substituir o domínio no nginx.conf
 
```bash
sed -i 's/teu-dominio.com/api.meuapp.com/g' ~/chat/nginx/nginx.conf
```
 
### 4. No Raspberry Pi — subir postgres e redis, depois obter SSL
 
```bash
cd ~/chat
 
# Subir apenas postgres e redis e nginx (sem API ainda)
docker-compose -f docker-compose.prod.yml up -d postgres redis nginx
 
# Obter certificado SSL (substituir domínio e email)
docker-compose -f docker-compose.prod.yml run --rm certbot certonly \
  --webroot -w /var/www/certbot \
  --email teu@email.com \
  --agree-tos --no-eff-email \
  -d api.meuapp.com
 
# Subir tudo
docker-compose -f docker-compose.prod.yml up -d
```
 
### 5. No GitHub — adicionar secrets
 
Vai a `Settings → Secrets and variables → Actions` e adiciona:
 
| Secret | Valor |
|--------|-------|
| `PI_HOST` | IP público ou domínio do Raspberry Pi |
| `PI_USER` | Utilizador SSH (normalmente `pi`) |
| `PI_SSH_KEY` | Conteúdo de `~/.ssh/github_actions` (chave **privada**) |
| `PI_PORT` | Porta SSH (normalmente `22`) |
 
---
 
## Deploy automático
 
A partir daqui, **cada push para `main` faz deploy automático**:
 
1. GitHub Actions faz build da imagem Docker para ARM64
2. Copia a imagem para o Raspberry Pi via SSH
3. Corre as migrations
4. Reinicia só o container da API (postgres e redis ficam intactos)
 
---
 
## Comandos úteis no Raspberry Pi
 
```bash
# Ver logs da API
docker logs chat_api -f
 
# Ver logs do nginx
docker logs chat_nginx -f
 
# Estado dos contentores
docker-compose -f docker-compose.prod.yml ps
 
# Reiniciar manualmente
docker-compose -f docker-compose.prod.yml restart api
 
# Renovar certificado SSL manualmente
docker-compose -f docker-compose.prod.yml run --rm certbot renew
```
 
---
 
## Renovação SSL automática
 
O certificado Let's Encrypt é renovado automaticamente pelo serviço `certbot` no `docker-compose.prod.yml` — verifica a cada 12h e renova se faltar menos de 30 dias.
