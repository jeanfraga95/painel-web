# SSH Painel Web

Sistema completo de painel administrativo para gerenciamento de acessos SSH com múltiplos níveis de usuário, integração com Mercado Pago e backup automático.

## 🚀 Características

- **Multi-nível**: Admin → Revenda → Sub-revenda → Cliente
- **Gerenciamento SSH**: Criar, suspender, renovar, deletar acessos
- **Multi-servidores**: Suporte a múltiplos VPS
- **Pagamentos**: Integração com Mercado Pago (PIX + Cartão)
- **Backup automático**: Backup a cada 8h com envio para Telegram
- **Monitoramento**: Usuários online em tempo real
- **Segurança**: Autenticação JWT, rate limiting, CSRF protection

## 🏗️ Arquitetura

- **Frontend**: React + Tailwind CSS
- **Backend**: Node.js + Express
- **Banco de dados**: PostgreSQL
- **Agente SSH**: Golang (instalado nos servidores)
- **Pagamentos**: Mercado Pago API
- **Backup**: Telegram Bot

## 📋 Pré-requisitos

- Node.js 18+
- PostgreSQL 13+
- Go 1.21+ (para compilar agente)
- Python 3.8+ (nos servidores SSH)

## 🛠️ Instalação

### 1. Clone o repositório

```bash
git clone <repository-url>
cd painl
```

### 2. Instale as dependências

```bash
# Instalar dependências de todos os projetos
npm run install-all
```

### 3. Configure o banco de dados

```bash
# Criar banco de dados PostgreSQL
createdb ssh_panel

# Executar schema
psql -d ssh_panel -f server/database/schema.sql
```

### 4. Configure as variáveis de ambiente

Crie o arquivo `server/.env`:

```env
# Configurações do servidor
NODE_ENV=production
PORT=5000
CLIENT_URL=http://localhost:3000

# Banco de dados PostgreSQL
DB_HOST=localhost
DB_PORT=5432
DB_NAME=ssh_panel
DB_USER=postgres
DB_PASSWORD=sua_senha

# JWT
JWT_SECRET=sua_chave_secreta_jwt_aqui
JWT_EXPIRES_IN=24h

# Mercado Pago
MERCADO_PAGO_ACCESS_TOKEN=seu_token_mercado_pago
MERCADO_PAGO_PUBLIC_KEY=sua_chave_publica_mercado_pago

# Telegram Bot
TELEGRAM_BOT_TOKEN=seu_token_bot_telegram
TELEGRAM_CHAT_ID=seu_chat_id_telegram

# Configurações do sistema
DEFAULT_SSH_DAYS=30
MAX_CONNECTIONS_PER_USER=1
BACKUP_INTERVAL_HOURS=8
BACKUP_ENABLED=true
```

### 5. Compile o agente Go

```bash
cd go-modules
go build -o ssh-agent main.go
```

### 6. Execute o sistema

```bash
# Desenvolvimento
npm run dev

# Produção
npm run build
npm start
```

## 🔧 Configuração do Mercado Pago

1. Acesse [Mercado Pago Developers](https://developers.mercadopago.com/)
2. Crie uma aplicação
3. Obtenha o Access Token e Public Key
4. Configure as variáveis de ambiente

## 📱 Configuração do Telegram Bot

1. Crie um bot com [@BotFather](https://t.me/botfather)
2. Obtenha o token do bot
3. Obtenha o chat ID (envie uma mensagem para o bot e acesse: `https://api.telegram.org/bot<TOKEN>/getUpdates`)
4. Configure as variáveis de ambiente

## 🖥️ Adicionando Servidores SSH

1. Acesse o painel como admin
2. Vá em "Servidores" → "Novo Servidor"
3. Preencha os dados do servidor VPS
4. O sistema instalará automaticamente o agente

### Agente SSH (instalado automaticamente)

O agente é composto por:
- `modulo.py`: Servidor HTTP para comunicação
- `dragonmodule.sh`: Scripts para gerenciar usuários SSH
- `verificador.py`: Verificação de saúde do agente
- `delete.py`: Limpeza de usuários
- `sincronizar.py`: Sincronização de dados

## 👥 Níveis de Acesso

### Admin (Dono)
- ✅ Acesso total ao sistema
- ✅ Gerenciar servidores
- ✅ Gerenciar revendas e clientes
- ✅ Configurações do sistema
- ✅ Backup e logs

### Revenda
- ✅ Criar clientes e sub-revendas
- ✅ Gerenciar acessos SSH
- ✅ Receber pagamentos
- ❌ Adicionar servidores
- ❌ Configurações críticas

### Sub-Revenda
- ✅ Criar clientes
- ✅ Gerenciar acessos SSH
- ❌ Configurações críticas

### Cliente
- ✅ Visualizar seus acessos
- ✅ Solicitar renovação
- ✅ Pagar via PIX/Cartão

## 💳 Sistema de Pagamentos

- **PIX**: Geração automática de QR Code
- **Cartão**: Checkout transparente
- **Webhook**: Atualização automática de status
- **Renovação**: Automática após pagamento aprovado

## 🔄 Backup Automático

- **Frequência**: A cada 8 horas (configurável)
- **Conteúdo**: Usuários, servidores, acessos, pagamentos, configurações
- **Telegram**: Envio automático para bot
- **Restauração**: Interface web para restaurar backups

## 🔒 Segurança

- **Autenticação**: JWT com expiração
- **Rate Limiting**: Proteção contra ataques
- **CSRF Protection**: Tokens de segurança
- **Criptografia**: Senhas com bcrypt
- **SSH**: Usuários sem shell, comandos bloqueados

## 📊 Monitoramento

- **Usuários Online**: Tempo real
- **Logs**: Todas as ações do sistema
- **Estatísticas**: Dashboard com métricas
- **Saúde**: Verificação de conectividade

## 🚀 Deploy em Produção

### Usando PM2

```bash
# Instalar PM2
npm install -g pm2

# Configurar PM2
pm2 start server/index.js --name "ssh-panel-api"
pm2 start "npm run start" --name "ssh-panel-client" --cwd client

# Salvar configuração
pm2 save
pm2 startup
```

### Usando Docker

```bash
# Build das imagens
docker build -t ssh-panel-api ./server
docker build -t ssh-panel-client ./client

# Executar containers
docker-compose up -d
```

## 🐛 Troubleshooting

### Problemas comuns

1. **Erro de conexão com banco**
   - Verifique as credenciais no `.env`
   - Confirme se o PostgreSQL está rodando

2. **Agente não responde**
   - Verifique se a porta 6969 está liberada
   - Confirme se o Python está instalado no servidor

3. **Pagamentos não processam**
   - Verifique as credenciais do Mercado Pago
   - Confirme se o webhook está configurado

4. **Backup não envia para Telegram**
   - Verifique o token do bot
   - Confirme se o chat ID está correto

## 📝 Logs

Os logs do sistema são salvos no banco de dados e incluem:
- Login/logout de usuários
- Criação/edição/deleção de recursos
- Operações SSH
- Pagamentos
- Erros do sistema

## 🔄 Atualizações

Para atualizar o sistema:

1. Faça backup dos dados
2. Atualize o código
3. Execute `npm run install-all`
4. Reinicie os serviços

## 📞 Suporte

Para suporte técnico:
- Verifique os logs do sistema
- Consulte a documentação da API
- Teste a conectividade dos servidores

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo LICENSE para mais detalhes.

---

## 🔑 Credenciais Padrão

**Admin:**
- Username: `admin`
- Password: `admin123`

⚠️ **IMPORTANTE**: Altere a senha padrão após o primeiro login!

---

**Desenvolvido com ❤️ para gerenciamento profissional de acessos SSH**

contato@cloudjf.com.br

