#!/usr/bin/env bash

# ============================================
# Installer - Evolution API BOT
# Ubuntu / Debian
# ============================================

set -e
echo "=== Evolution API BOT Installer ==="

# -------------------------------
# Verificar root
# -------------------------------
if [ "$EUID" -ne 0 ]; then
  echo "Execute como root (sudo)"
  exit 1
fi

# -------------------------------
# Update do sistema
# -------------------------------
echo "Atualizando sistema..."
apt update -y && apt upgrade -y

# -------------------------------
# Dependências básicas
# -------------------------------
echo "Instalando dependências básicas..."
apt install -y \
  curl \
  wget \
  git \
  ca-certificates \
  gnupg \
  lsb-release \
  build-essential \
  unzip

# -------------------------------
# OpenSSH
# -------------------------------
echo "Instalando OpenSSH..."
apt install -y openssh-server
systemctl enable ssh
systemctl start ssh

# -------------------------------
# Node.js LTS (20.x)
# -------------------------------
if ! command -v node >/dev/null 2>&1; then
  echo "Instalando Node.js LTS..."
  curl -fsSL https://deb.nodesource.com/setup_20.x | bash -
  apt install -y nodejs
fi

# -------------------------------
# PM2
# -------------------------------
if ! command -v pm2 >/dev/null 2>&1; then
  echo "Instalando PM2..."
  npm install -g pm2
  pm2 startup systemd -u root --hp /root
fi

# -------------------------------
# PostgreSQL
# -------------------------------
echo "Instalando PostgreSQL..."
apt install -y postgresql postgresql-contrib
systemctl enable postgresql
systemctl start postgresql

# -------------------------------
# Criar banco Evolution
# -------------------------------
echo "Configurando banco de dados Evolution..."
sudo -u postgres psql <<EOF
CREATE DATABASE evolution;
CREATE USER evolution WITH ENCRYPTED PASSWORD 'evolution123';
GRANT ALL PRIVILEGES ON DATABASE evolution TO evolution;
EOF

# -------------------------------
# Clone e Build Evolution API
# -------------------------------
cd /opt
if [ ! -d "evolution-api" ]; then
  git clone https://github.com/EvolutionAPI/evolution-api.git
fi

cd evolution-api
npm install

cat <<EOT > .env
SERVER_PORT=8080
SERVER_URL=http://localhost:8080

DATABASE_ENABLED=true
DATABASE_PROVIDER=postgresql
DATABASE_URL=postgresql://evolution:evolution123@localhost:5432/evolution

AUTHENTICATION_TYPE=apikey
AUTHENTICATION_API_KEY=changeme

LOG_LEVEL=info
EOT

npm run build

# -------------------------------
# Start com PM2
# -------------------------------
pm2 start dist/main.js --name evolution-api
pm2 save

echo "================================="
echo "Evolution API instalada com sucesso"
echo "Porta: 8080"
echo "API KEY: changeme"
echo "================================="
