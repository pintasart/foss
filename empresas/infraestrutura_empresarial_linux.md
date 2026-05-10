---
marp: true
theme: default
paginate: true
size: 16:9
backgroundColor: #0f172a
color: #f1f5f9
style: |
  section {
    font-family: 'Segoe UI', Ubuntu, sans-serif;
    background-color: #0f172a;
    color: #f1f5f9;
    padding: 24px 40px 32px;
    box-sizing: border-box;
  }
  h1 {
    color: #38bdf8;
    font-size: 1.68em;
    font-weight: 800;
    text-shadow: 0 0 30px rgba(56,189,248,0.3);
    margin: 0.2em 0 0.32em;
    line-height: 1.15;
  }
  h2 {
    color: #7dd3fc;
    font-size: 1.18em;
    font-weight: 700;
    border-left: 5px solid #38bdf8;
    padding-left: 12px;
    margin-bottom: 10px;
    margin-top: 0.15em;
    line-height: 1.2;
  }
  h3 {
    color: #bae6fd;
    font-size: 0.95em;
    margin: 0.3em 0;
    line-height: 1.25;
  }
  p, li {
    color: #cbd5e1;
    font-size: 0.8em;
    line-height: 1.42;
  }
  ul, ol {
    margin: 0.2em 0;
    padding-left: 1.05em;
  }
  li {
    margin-bottom: 0.15em;
  }
  code {
    background: #1e293b;
    color: #34d399;
    padding: 1px 6px;
    border-radius: 4px;
    font-size: 0.78em;
  }
  pre {
    background: #1e293b;
    border: 1px solid #334155;
    border-radius: 8px;
    padding: 7px 9px;
    margin: 0.28em 0;
    line-height: 1.22;
    font-size: 0.48em;
    overflow: hidden;
  }
  pre code {
    color: #34d399;
    font-size: 1em;
    line-height: inherit;
  }
  strong {
    color: #38bdf8;
  }
  blockquote {
    font-size: 0.74em;
    line-height: 1.38;
    margin: 0.35em 0;
    padding: 0.3em 0.65em;
  }
  .columns {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 16px;
    align-items: start;
  }
  .card {
    background: #1e293b;
    border: 1px solid #334155;
    border-radius: 10px;
    padding: 11px 13px;
  }
  section.title {
    background: linear-gradient(135deg, #0f172a 0%, #1e3a5f 50%, #0f172a 100%);
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    text-align: center;
    padding: 28px 36px 34px;
  }
  section.title h1 {
    font-size: 2.15em;
    margin-bottom: 8px;
    line-height: 1.12;
  }
  section.title h2 {
    border-left: none;
    padding-left: 0;
    font-size: 1.05em;
    margin-bottom: 0;
    line-height: 1.25;
  }
  section.title h3 {
    font-size: 0.95em;
  }
  section.green {
    background: linear-gradient(135deg, #052e16 0%, #14532d 100%);
  }
  section.green h1, section.green h2 { color: #4ade80; }
  section.orange {
    background: linear-gradient(135deg, #1c1003 0%, #451a03 100%);
  }
  section.orange h1, section.orange h2 { color: #fb923c; }
  section.purple {
    background: linear-gradient(135deg, #1a0533 0%, #3b0764 100%);
  }
  section.purple h1, section.purple h2 { color: #c084fc; }
  footer {
    color: #475569;
    font-size: 0.62em;
  }
  table {
    width: 100%;
    border-collapse: collapse;
    font-size: 0.65em;
    line-height: 1.28;
  }
  th {
    background: #1e3a5f;
    color: #38bdf8;
    padding: 5px 7px;
    text-align: left;
  }
  td {
    background: #1e293b;
    color: #cbd5e1;
    padding: 4px 7px;
    border-bottom: 1px solid #334155;
  }
---

<!-- _class: title -->

# 🐧 Infraestrutura Corporativa com Linux
## Ubuntu Server & Debian — Solução Completa para Empresas até 100 Colaboradores

---

**Chega de licenças. Começa a liberdade.**

> Da autenticação ao e-mail, do firewall ao portal web — tudo open source, tudo seu.

---
<!-- _footer: "🐧 Linux Corporativo | Infraestrutura Open Source" -->

# 💡 Porquê Linux para a Sua Empresa?

<div class="columns">
<div class="card">

### 💰 Poupança Real
- **Sem licenças** de sistema operativo
- **Sem CALs** (Client Access Licenses)
- **Sem subscriptions** obrigatórias
- Economia de **€15.000 a €80.000**/ano vs. soluções Microsoft para 100 users

</div>
<div class="card">

### 🔒 Segurança & Controlo
- Código **100% auditável**
- Atualizações de segurança **rápidas e gratuitas**
- Sem backdoors proprietários
- **Você é o dono** dos seus dados

</div>
</div>

<br>

> 🌍 **96.3%** dos servidores web no mundo correm Linux. **100%** dos 500 supercomputadores mais rápidos do mundo usam Linux.

---
<!-- _class: green -->
<!-- _footer: "🐧 Linux Corporativo | Infraestrutura Open Source" -->

# 🏗️ Visão Geral da Infraestrutura

```
┌─────────────────────────────────────────────────────────────┐
│                    INTERNET / WAN                            │
└──────────────────────┬──────────────────────────────────────┘
                       │
              ┌────────▼────────┐
              │   🔥 FIREWALL    │  UFW / iptables / pfSense
              │   + VPN Gateway │  WireGuard / OpenVPN
              └────────┬────────┘
                       │  DMZ
        ┌──────────────┼──────────────┐
        │              │              │
   ┌────▼────┐   ┌─────▼─────┐  ┌───▼────┐
   │  📧 Mail │   │ 🌐 Web/   │  │ 🔐 VPN │
   │ Postfix  │   │  Proxy    │  │  GW    │
   └─────────┘   └───────────┘  └────────┘
                       │  LAN INTERNA
        ┌──────────────┼──────────────┐
        │              │              │
   ┌────▼────┐   ┌─────▼─────┐  ┌───▼────┐
   │ 🗂️ File  │   │ 👤 LDAP/  │  │ 🌐 DNS │
   │ Samba   │   │   AD      │  │  DHCP  │
   └─────────┘   └───────────┘  └────────┘
```

---
<!-- _footer: "🐧 Linux Corporativo | Infraestrutura Open Source" -->

# 🖥️ Escolha da Distribuição

<div class="columns">
<div>

## Ubuntu Server LTS

```bash
# Versão recomendada
Ubuntu Server 24.04 LTS
"Noble Numbat"
# Suporte até Abril 2029

# Instalação mínima
ubuntu-server --minimized
```

✅ Ideal para **novos deployments**  
✅ Grande comunidade + suporte comercial  
✅ Snaps e repositórios atualizados  
✅ Certifications empresariais (AWS, Azure)  

</div>
<div>

## Debian Stable

```bash
# Versão recomendada  
Debian 12 "Bookworm"
# Suporte LTS até 2028

# Instalação base
# Minimalista por defeito
```

✅ Ideal para **estabilidade máxima**  
✅ Zero bloatware  
✅ Base do Ubuntu — compatível  
✅ Preferido em ambientes críticos  

</div>
</div>

<br>

> 💡 **Recomendação:** Ubuntu Server 24.04 LTS para facilidade de administração. Debian para servidores críticos que "nunca podem falhar".

---
<!-- _footer: "🐧 Linux Corporativo | Infraestrutura Open Source" -->

# 🏛️ Arquitetura de Servidores Recomendada

| Servidor | Função | CPU | RAM | Storage |
|----------|--------|-----|-----|---------|
| **srv-core** | LDAP + DNS + DHCP | 4 vCPU | 8 GB | 100 GB SSD |
| **srv-files** | Samba + NFS + Backup | 4 vCPU | 16 GB | 4+ TB HDD/SSD |
| **srv-mail** | Postfix + Dovecot + Roundcube | 4 vCPU | 8 GB | 500 GB |
| **srv-web** | Nginx + Proxy + Apps | 8 vCPU | 16 GB | 200 GB SSD |
| **srv-fw** | Firewall + VPN | 2 vCPU | 4 GB | 40 GB |

<br>

> 🔄 **Virtualização recomendada:** Proxmox VE (open source, gratuito) para gerir todas as VMs num único host físico.

---
<!-- _class: purple -->
<!-- _footer: "🐧 Linux Corporativo | Serviço: Autenticação Centralizada" -->

# 👤 Autenticação Centralizada — OpenLDAP + Samba AD

```
┌──────────────────────────────────────────┐
│          OpenLDAP / Samba AD             │
│  dc=empresa,dc=pt                        │
│  ├── ou=Users                            │
│  │   ├── cn=joao.silva                   │
│  │   └── cn=maria.costa                  │
│  ├── ou=Groups                           │
│  │   ├── cn=financeiro                   │
│  │   └── cn=ti                           │
│  └── ou=Computers                        │
└──────────────────────────────────────────┘
         │ LDAP / Kerberos
    ┌────┴────────────────────┐
    │  Todos os serviços       │
    │  autenticam aqui!        │
    │  • Mail  • Files • VPN   │
    │  • Web   • Apps  • SSH   │
    └─────────────────────────┘
```

---
<!-- _footer: "🐧 Linux Corporativo | Serviço: Autenticação Centralizada" -->

# 👤 Configurar Samba como Active Directory

```bash
# Instalar Samba AD DC
sudo apt install samba winbind krb5-user

# Provisionar o domínio (modo interativo)
sudo samba-tool domain provision \
  --use-rfc2307 \
  --interactive

# Configuração básica gerada automaticamente
# /etc/samba/smb.conf
[global]
    workgroup = EMPRESA
    realm = EMPRESA.PT
    netbios name = SRV-CORE
    server role = active directory domain controller
```

```bash
# Criar utilizador
sudo samba-tool user create joao.silva --given-name="João" \
  --surname="Silva" --mail-address="joao.silva@empresa.pt"

# Criar grupo e adicionar utilizador
sudo samba-tool group add financeiro
sudo samba-tool group addmembers financeiro joao.silva

# Juntar um cliente Ubuntu ao domínio
sudo realm join empresa.pt -U administrator
```

---
<!-- _footer: "🐧 Linux Corporativo | Serviço: Ficheiros" -->

# 🗂️ Servidor de Ficheiros — Samba + Quotas

```bash
# /etc/samba/smb.conf — Partilhas corporativas
[global]
    workgroup = EMPRESA
    security = ADS
    realm = EMPRESA.PT
    idmap config * : backend = tdb

[partilhado]
    path = /srv/shares/partilhado
    read only = no
    valid users = @Domain\ Users
    create mask = 0664
    directory mask = 0775

[financeiro]
    path = /srv/shares/financeiro
    read only = no
    valid users = @financeiro
    browseable = no

[homes]
    comment = Pasta Pessoal
    browseable = no
    read only = no
    valid users = %S
```

---
<!-- _footer: "🐧 Linux Corporativo | Serviço: Ficheiros" -->

# 🗂️ Quotas e Backup Automático

```bash
# Ativar quotas no filesystem
# /etc/fstab
/dev/sdb1  /srv/shares  ext4  defaults,usrquota,grpquota  0 2

# Aplicar quota ao utilizador (5GB)
sudo setquota -u joao.silva 5G 6G 0 0 /srv/shares

# Ver utilização de quotas
sudo repquota -a
```

```bash
# Backup automático com rsync + cron
# /etc/cron.d/backup-ficheiros
0 2 * * * root rsync -avz --delete \
  /srv/shares/ \
  /srv/backup/$(date +\%Y-\%m-\%d)/ \
  >> /var/log/backup.log 2>&1

# Retenção de 30 dias
0 3 * * * root find /srv/backup/ \
  -maxdepth 1 -type d \
  -mtime +30 -exec rm -rf {} \;
```

> 💡 **Bonus:** Integra com **Nextcloud** para acesso web e sync tipo Dropbox!

---
<!-- _class: orange -->
<!-- _footer: "🐧 Linux Corporativo | Serviço: Email" -->

# 📧 Servidor de Email — Postfix + Dovecot + Roundcube

```
Internet
   │
   ▼
┌──────────────────────────────────────────┐
│  Postfix (MTA - Mail Transfer Agent)     │
│  • Recebe/envia emails (SMTP :25/:587)   │
│  • Verifica SPF, DKIM, DMARC            │
│  • Anti-spam: Amavis + SpamAssassin     │
│  • Anti-vírus: ClamAV                   │
└────────────────┬─────────────────────────┘
                 │ entrega local
┌────────────────▼─────────────────────────┐
│  Dovecot (MDA - Mail Delivery Agent)     │
│  • Armazena emails (Maildir)             │
│  • Protocolo IMAP/POP3 com TLS          │
│  • Autenticação via LDAP                │
└────────────────┬─────────────────────────┘
                 │ webmail
┌────────────────▼─────────────────────────┐
│  Roundcube Webmail (HTTPS)               │
│  • Interface moderna no browser          │
│  • Agenda, contactos, filtros           │
└──────────────────────────────────────────┘
```

---
<!-- _footer: "🐧 Linux Corporativo | Serviço: Email" -->

# 📧 Configuração Postfix Essencial

```bash
# Instalar stack completo de email
sudo apt install postfix dovecot-imapd dovecot-pop3d \
  amavis spamassassin clamav-daemon roundcube

# /etc/postfix/main.cf — configuração base
myhostname = mail.empresa.pt
mydomain = empresa.pt
myorigin = $mydomain
inet_interfaces = all
mydestination = $myhostname, localhost.$mydomain, $mydomain
relayhost =
mynetworks = 127.0.0.0/8 192.168.1.0/24
mailbox_size_limit = 0
recipient_delimiter = +
inet_protocols = all

# TLS obrigatório
smtpd_tls_cert_file=/etc/letsencrypt/live/mail.empresa.pt/fullchain.pem
smtpd_tls_key_file=/etc/letsencrypt/live/mail.empresa.pt/privkey.pem
smtpd_use_tls=yes
smtpd_tls_auth_only = yes
```

```bash
# Gerar chave DKIM (anti-spam)
sudo apt install opendkim opendkim-tools
sudo opendkim-genkey -t -s mail -d empresa.pt
```

---
<!-- _footer: "🐧 Linux Corporativo | Serviço: DNS & DHCP" -->

# 🌐 DNS & DHCP — BIND9 + ISC-DHCP

```bash
# === BIND9 — Servidor DNS ===
# /etc/bind/named.conf.local

zone "empresa.pt" {
    type master;
    file "/etc/bind/db.empresa.pt";
};

zone "1.168.192.in-addr.arpa" {
    type master;
    file "/etc/bind/db.192.168.1";
};
```

```bash
# /etc/bind/db.empresa.pt
$TTL    604800
@       IN  SOA  srv-core.empresa.pt. admin.empresa.pt. (
                 2024010101 ; Serial
                 3600       ; Refresh
                 1800       ; Retry
                 604800     ; Expire
                 86400 )    ; Negative Cache TTL

@           IN  NS   srv-core.empresa.pt.
srv-core    IN  A    192.168.1.10
srv-mail    IN  A    192.168.1.11
srv-files   IN  A    192.168.1.12
srv-web     IN  A    192.168.1.13
mail        IN  CNAME srv-mail
www         IN  CNAME srv-web
```

---
<!-- _footer: "🐧 Linux Corporativo | Serviço: DNS & DHCP" -->

# 🌐 DHCP com Reservas por MAC

```bash
# /etc/dhcp/dhcpd.conf
default-lease-time 86400;
max-lease-time 604800;

# DNS dinâmico integrado
ddns-update-style interim;
update-static-leases on;

subnet 192.168.1.0 netmask 255.255.255.0 {
    range 192.168.1.100 192.168.1.200;
    option routers 192.168.1.1;
    option domain-name-servers 192.168.1.10;
    option domain-name "empresa.pt";
    option broadcast-address 192.168.1.255;
}

# Reservas por MAC address (impressoras, servidores)
host impressora-rh {
    hardware ethernet aa:bb:cc:dd:ee:ff;
    fixed-address 192.168.1.50;
}

host pc-joao {
    hardware ethernet 11:22:33:44:55:66;
    fixed-address 192.168.1.101;
    option host-name "pc-joao.empresa.pt";
}
```

---
<!-- _class: green -->
<!-- _footer: "🐧 Linux Corporativo | Serviço: Firewall" -->

# 🔥 Firewall — UFW + iptables + Fail2Ban

```bash
# === UFW — Gestão simples de firewall ===

# Política padrão: bloquear tudo
sudo ufw default deny incoming
sudo ufw default allow outgoing

# Permitir serviços essenciais
sudo ufw allow 22/tcp comment 'SSH'
sudo ufw allow 80/tcp comment 'HTTP'
sudo ufw allow 443/tcp comment 'HTTPS'
sudo ufw allow 25/tcp comment 'SMTP'
sudo ufw allow 587/tcp comment 'SMTP Submission'
sudo ufw allow 993/tcp comment 'IMAPS'
sudo ufw allow 51820/udp comment 'WireGuard VPN'

# Permitir rede interna total
sudo ufw allow from 192.168.1.0/24

# Bloquear IP suspeito
sudo ufw deny from 45.33.32.156

sudo ufw enable
sudo ufw status verbose
```

---
<!-- _footer: "🐧 Linux Corporativo | Serviço: Firewall" -->

# 🔥 Fail2Ban — Proteção Automática contra Ataques

```bash
# Instalar Fail2Ban
sudo apt install fail2ban

# /etc/fail2ban/jail.local
[DEFAULT]
bantime  = 3600
findtime = 600
maxretry = 5
backend = systemd

[sshd]
enabled = true
port = ssh
logpath = %(sshd_log)s
maxretry = 3
bantime = 86400  ; 24h

[postfix-sasl]
enabled = true
port = smtp,465,submission
logpath = %(postfix_log)s

[roundcube-auth]
enabled = true
port = http,https
logpath = /var/log/roundcube/errors.log
```

```bash
# Ver IPs banidos
sudo fail2ban-client status sshd

# Desbanir IP
sudo fail2ban-client set sshd unbanip 1.2.3.4
```

---
<!-- _footer: "🐧 Linux Corporativo | Serviço: Proxy Web" -->

# 🔍 Proxy Web — Squid + SquidGuard

```bash
# /etc/squid/squid.conf — Proxy corporativo

# Porta do proxy
http_port 3128

# Autenticação via LDAP
auth_param basic program /usr/lib/squid/basic_ldap_auth \
  -b "ou=Users,dc=empresa,dc=pt" \
  -D "cn=squid,dc=empresa,dc=pt" \
  -w "password" \
  -f "uid=%s" \
  -h 192.168.1.10

auth_param basic realm "Proxy Corporativo Empresa.pt"
acl ldap_users proxy_auth REQUIRED

# ACLs de acesso
acl rede_interna src 192.168.1.0/24
acl horario_laboral time MTWHF 08:00-18:00
acl sites_bloqueados dstdomain "/etc/squid/bloqueados.txt"
acl redes_sociais dstdomain .facebook.com .instagram.com .tiktok.com

# Regras
http_access deny sites_bloqueados
http_access deny redes_sociais !horario_laboral
http_access allow ldap_users rede_interna
http_access deny all
```

---
<!-- _footer: "🐧 Linux Corporativo | Serviço: Proxy Web" -->

# 🔍 Cache e Relatórios do Proxy

```bash
# Cache web — poupa bandwidth corporativo
cache_dir ufs /var/spool/squid 10000 16 256
maximum_object_size 50 MB
cache_mem 512 MB

# Logs detalhados de acesso
access_log /var/log/squid/access.log squid
logformat squid %ts.%03tu %6tr %>a %Ss/%03>Hs \
  %<st %rm %ru %[un %Sh/%<a %mt

# HTTPS Intercept (SSL Bump) — requer certificado
https_port 3129 ssl-bump \
  cert=/etc/squid/ca.crt \
  key=/etc/squid/ca.key
ssl_bump stare all
```

```bash
# Relatórios com SARG (Squid Analysis Report Generator)
sudo apt install sarg

# /etc/sarg/sarg.conf
output_dir /var/www/html/squid-reports
access_log /var/log/squid/access.log
title "Relatórios de Acesso Web — Empresa"

# Gerar relatório mensal
sudo sarg -d $(date -d "last month" +%d/%m/%Y)-$(date +%d/%m/%Y)
```

---
<!-- _class: purple -->
<!-- _footer: "🐧 Linux Corporativo | Serviço: Portal Web & Apps" -->

# 🌐 Portal Web Corporativo — Nginx + Apps

```
                    INTERNET
                       │
              ┌────────▼────────┐
              │   🔀 Nginx       │  Reverse Proxy
              │   Reverse Proxy  │  + SSL Termination
              └────────┬────────┘
                       │
        ┌──────────────┼──────────────────┐
        │              │                  │
   ┌────▼────┐   ┌─────▼─────┐  ┌────────▼────────┐
   │ 📂 Next- │   │ 📋 Gitea  │  │ 💬 Mattermost   │
   │  cloud   │   │  (Git)    │  │  (Chat)         │
   └─────────┘   └───────────┘  └─────────────────┘
        │              │                  │
   ┌────▼────┐   ┌─────▼─────┐  ┌────────▼────────┐
   │ 📊 Metr-│   │ 📞 Jitsi  │  │ 🗃️  ERPNext     │
   │  abase   │   │  (Video)  │  │  (ERP/CRM)      │
   └─────────┘   └───────────┘  └─────────────────┘
```

---
<!-- _footer: "🐧 Linux Corporativo | Serviço: Portal Web & Apps" -->

# 🌐 Nginx como Reverse Proxy com SSL

```nginx
# /etc/nginx/sites-available/portal.empresa.pt
server {
    listen 443 ssl http2;
    server_name portal.empresa.pt;

    ssl_certificate /etc/letsencrypt/live/empresa.pt/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/empresa.pt/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;

    # Nextcloud
    location /cloud/ {
        proxy_pass http://127.0.0.1:8080/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }

    # Mattermost Chat
    location /chat/ {
        proxy_pass http://127.0.0.1:8065/;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}

# Redirecionar HTTP para HTTPS
server {
    listen 80;
    return 301 https://$host$request_uri;
}
```

---
<!-- _footer: "🐧 Linux Corporativo | Aplicações Corporativas" -->

# 📱 Stack de Aplicações Open Source

| Categoria | Aplicação | Alternativa Proprietária |
|-----------|-----------|--------------------------|
| 📂 **Armazenamento cloud** | Nextcloud | SharePoint / OneDrive |
| 📋 **Gestão de projetos** | Plane / OpenProject | Jira / MS Project |
| 💬 **Comunicação** | Mattermost | Slack / Teams |
| 📞 **Videoconferência** | Jitsi Meet | Zoom / Teams |
| 📊 **BI & Relatórios** | Metabase | Power BI |
| 🏢 **ERP/CRM** | ERPNext / Odoo | SAP / Salesforce |
| 📝 **Documentos colaborativos** | Collabora (LibreOffice) | Google Docs |
| 🎫 **Helpdesk/Tickets** | Zammad / Hesk | Zendesk / Freshdesk |
| 📊 **Monitorização** | Grafana + Prometheus | Datadog |
| 🔑 **Gestão de passwords** | Vaultwarden | LastPass Business |

---
<!-- _footer: "🐧 Linux Corporativo | Aplicações Corporativas" -->

# 📂 Nextcloud — O Seu Google Drive Privado

```bash
# Instalar Nextcloud via snap (mais simples)
sudo snap install nextcloud

# Configuração inicial
sudo nextcloud.manual-install admin password_forte

# Configurar LDAP/AD no Nextcloud
sudo nextcloud.occ app:enable user_ldap

# Via CLI — configurar ligação LDAP
sudo nextcloud.occ ldap:create-empty-config
sudo nextcloud.occ ldap:set-config s01 ldapHost 192.168.1.10
sudo nextcloud.occ ldap:set-config s01 ldapPort 389
sudo nextcloud.occ ldap:set-config s01 ldapBase "dc=empresa,dc=pt"
sudo nextcloud.occ ldap:set-config s01 ldapLoginFilter "uid=%uid"
```

```bash
# Funcionalidades incluídas:
# ✅ Sync de ficheiros (desktop + mobile)
# ✅ Calendário (CalDAV) — substituição do Outlook Calendar
# ✅ Contactos (CardDAV) — agenda corporativa partilhada
# ✅ Talk — videoconferência integrada
# ✅ Office Online — editar DOCX/XLSX no browser
# ✅ Forms — criar formulários internos
# ✅ Deck — Kanban board tipo Trello
```

---
<!-- _class: green -->
<!-- _footer: "🐧 Linux Corporativo | Monitorização" -->

# 📊 Monitorização — Grafana + Prometheus + Netdata

```bash
# Instalar Prometheus
sudo apt install prometheus prometheus-node-exporter

# /etc/prometheus/prometheus.yml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'servidores'
    static_configs:
      - targets:
          - 'srv-core:9100'
          - 'srv-files:9100'
          - 'srv-mail:9100'
          - 'srv-web:9100'

  - job_name: 'nginx'
    static_configs:
      - targets: ['srv-web:9113']
```

```bash
# Instalar Grafana
sudo apt install grafana

# Dashboards prontos para importar:
# • Node Exporter Full — ID: 1860
# • Nginx — ID: 9614
# • Samba — ID: 15419
# • Postfix — ID: 10013
```

---
<!-- _footer: "🐧 Linux Corporativo | VPN" -->

# 🔐 VPN — WireGuard (Trabalho Remoto)

```bash
# Instalar WireGuard no servidor
sudo apt install wireguard

# Gerar chaves
wg genkey | sudo tee /etc/wireguard/private.key
sudo cat /etc/wireguard/private.key | wg pubkey | \
  sudo tee /etc/wireguard/public.key

# /etc/wireguard/wg0.conf — Servidor
[Interface]
PrivateKey = <chave_privada_servidor>
Address = 10.8.0.1/24
ListenPort = 51820
PostUp = iptables -A FORWARD -i %i -j ACCEPT; \
         iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
PostDown = iptables -D FORWARD -i %i -j ACCEPT; \
           iptables -t nat -D POSTROUTING -o eth0 -j MASQUERADE

# Colaborador remoto
[Peer]
PublicKey = <chave_publica_colaborador>
AllowedIPs = 10.8.0.2/32
PersistentKeepalive = 25

# Iniciar VPN
sudo systemctl enable --now wg-quick@wg0
```

---
<!-- _footer: "🐧 Linux Corporativo | Backup & DR" -->

# 💾 Backup & Disaster Recovery

```bash
# Estratégia 3-2-1:
# • 3 cópias dos dados
# • 2 suportes diferentes
# • 1 offsite (remoto)

# Bacula — Backup corporativo completo
sudo apt install bacula-director bacula-storage bacula-client

# Borgbackup — Backup incremental e eficiente
sudo apt install borgbackup

# Inicializar repositório de backup
borg init --encryption=repokey /srv/backup/borg-repo

# Criar backup diário de todos os serviços
borg create \
  --stats \
  --compression lz4 \
  /srv/backup/borg-repo::backup-{now:%Y-%m-%d} \
  /etc /home /srv/shares /var/mail /var/www

# Cron para backup automático às 3h
# /etc/cron.d/borg-backup
0 3 * * * root /usr/local/bin/backup-diario.sh >> /var/log/borg.log 2>&1

# Backup remoto para servidor externo
borg create \
  backup@servidor-remoto:/backups/empresa::backup-{now:%Y-%m-%d} \
  /srv/data
```

---
<!-- _footer: "🐧 Linux Corporativo | Comparação de Custos" -->

# 💰 Comparação de Custos: Linux vs. Windows Server

| Componente | Windows (100 users) | Linux Open Source |
|------------|--------------------:|------------------:|
| SO Servidor (5 srv) | €5.000/ano | **€0** |
| CALs de utilizador | €6.000 (único) | **€0** |
| Microsoft 365 | €12.000/ano | **€0** |
| SQL Server | €8.000/ano | **€0** |
| Antivírus corporativo | €1.500/ano | **€0** |
| Backup Software | €2.000/ano | **€0** |
| **Total 1º Ano** | **≈ €34.500** | **€0** |
| **Total 5 Anos** | **≈ €123.500** | **€0** |

<br>

> 🎯 **Nota:** Mesmo contando com suporte externo de um sysadmin Linux (€15.000/ano), a poupança é de **€50.000+ em 5 anos**. O suporte existe, a liberdade também.

---
<!-- _class: orange -->
<!-- _footer: "🐧 Linux Corporativo | Roadmap de Migração" -->

# 🗺️ Roadmap de Implementação (90 dias)

```
FASE 1 — Semanas 1-2: Infraestrutura Base
┌─────────────────────────────────────────┐
│ ✅ Instalar Ubuntu Server nos servidores │
│ ✅ Configurar rede, DNS, DHCP            │
│ ✅ Montar Firewall + VPN                 │
│ ✅ Configurar Samba AD / OpenLDAP        │
└─────────────────────────────────────────┘

FASE 2 — Semanas 3-5: Serviços Core
┌─────────────────────────────────────────┐
│ ✅ Servidor de Ficheiros (Samba Shares)  │
│ ✅ Servidor de Email (Postfix+Dovecot)   │
│ ✅ Proxy Web (Squid)                     │
│ ✅ Backup automatizado (Borg)            │
└─────────────────────────────────────────┘

FASE 3 — Semanas 6-10: Aplicações & Produtividade
┌─────────────────────────────────────────┐
│ ✅ Nextcloud (cloud + calendário)        │
│ ✅ Mattermost (comunicação)              │
│ ✅ Monitorização (Grafana)               │
│ ✅ Portal web interno                    │
└─────────────────────────────────────────┘

FASE 4 — Semanas 11-13: Formação & Go-Live
┌─────────────────────────────────────────┐
│ ✅ Formação para colaboradores           │
│ ✅ Migração de dados legacy              │
│ ✅ Go-Live + suporte intensivo           │
└─────────────────────────────────────────┘
```

---
<!-- _footer: "🐧 Linux Corporativo | Segurança" -->

# 🛡️ Segurança Corporativa — Boas Práticas

```bash
# 1. SSH hardening — desativar password login
# /etc/ssh/sshd_config
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
AllowUsers admin sysadmin
Port 2222  # Mudar porta padrão

# 2. Atualizações automáticas de segurança
sudo apt install unattended-upgrades
sudo dpkg-reconfigure unattended-upgrades

# 3. Auditoria do sistema (AIDE)
sudo apt install aide
sudo aideinit
sudo aide --check  # Verificar integridade dos ficheiros

# 4. Lynis — auditoria de segurança
sudo apt install lynis
sudo lynis audit system
# Score recomendado: > 70

# 5. AppArmor — controlo de acessos por aplicação
sudo aa-status
sudo aa-enforce /etc/apparmor.d/*
```

---
<!-- _footer: "🐧 Linux Corporativo | Suporte & Comunidade" -->

# 🤝 Suporte, Comunidade & Recursos

<div class="columns">
<div class="card">

### 📚 Documentação
- **Ubuntu Docs:** ubuntu.com/server/docs
- **Debian Manual:** debian.org/doc
- **Samba Wiki:** wiki.samba.org
- **Arch Wiki:** wiki.archlinux.org *(o melhor de todos)*

</div>
<div class="card">

### 💼 Suporte Profissional
- **Canonical** — Ubuntu Enterprise Support
- **Red Hat** — Consultoria Linux (pago)
- **Comunidade PT** — linuxpt.net
- **Stack Overflow** — sempre disponível

</div>
</div>

<br>

<div class="columns">
<div class="card">

### 🎓 Certificações Úteis
- LPI Linux Essentials
- LPIC-1 / LPIC-2
- Ubuntu Certified Professional
- CompTIA Linux+

</div>
<div class="card">

### 🛠️ Ferramentas de Gestão
- **Cockpit** — painel web para servidores
- **Webmin** — administração gráfica
- **Ansible** — automatização de infra
- **Proxmox** — virtualização gratuita

</div>
</div>

---
<!-- _class: title -->

# 🚀 Pronto para a Liberdade Digital?

<br>

## Resumo da Stack Completa

| Serviço | Solução | Estado |
|---------|---------|--------|
| SO | Ubuntu Server 24.04 LTS | ✅ |
| Autenticação | Samba AD + OpenLDAP | ✅ |
| Ficheiros | Samba Shares + Nextcloud | ✅ |
| Email | Postfix + Dovecot + Roundcube | ✅ |
| DNS/DHCP | BIND9 + ISC-DHCP | ✅ |
| Firewall | UFW + Fail2Ban | ✅ |
| Proxy | Squid + SquidGuard | ✅ |
| Apps | Mattermost + ERPNext + Jitsi | ✅ |
| Monitorização | Grafana + Prometheus | ✅ |
| VPN | WireGuard | ✅ |

<br>

> **"O Linux não é o futuro. É o presente — e é seu."** 🐧

---
<!-- _footer: "🐧 Linux Corporativo | Infraestrutura Open Source" -->

# 📞 Próximos Passos

<div class="columns">
<div class="card">

### 🧪 Laboratório de Teste
Começa com uma VM:

```bash
# Descarregar Ubuntu Server
wget https://releases.ubuntu.com/24.04/\
ubuntu-24.04-live-server-amd64.iso

# Ou instalar VirtualBox/Proxmox
# e criar ambiente de testes
# GRATUITO. HOJE. AGORA.
```

</div>
<div class="card">

### 📋 Checklist Inicial
- [ ] Inventariar hardware disponível
- [ ] Definir estrutura de rede (VLAN)
- [ ] Planear estrutura de utilizadores
- [ ] Definir políticas de segurança
- [ ] Instalar Proxmox no servidor físico
- [ ] Criar VM com Ubuntu Server
- [ ] Começar pelo DNS + LDAP

</div>
</div>

<br>

> 💡 **Dica Final:** Começa pequeno. DNS + LDAP + Ficheiros. Depois expandes. O Linux espera por ti — sem pressa, sem licenças, sem limites.

---
<!-- _class: title -->

# 🐧 Obrigado!

## Infraestrutura Linux Corporativa
### Ubuntu Server & Debian — Para Empresas que Pensam no Futuro

<br>

**"Free as in freedom"** — Richard Stallman

<br>

```
              ⠀⠀⠀⣤⣤⣤⣤⡀
              ⠀⠀⢀⣿⣿⣿⣿⣷⡀
              ⠀⠀⣾⣿⣿⣿⣿⣿⣷
              ⠀⢰⣿⡿⠛⠛⢿⣿⣿⡆
              ⠀⢸⣿⠁⠀⠀⠈⣿⣿⡇
              ⠀⠸⣿⣦⠀⠀⣴⣿⡿⠇
              ⠀⠀⠙⢿⣿⣿⡿⠋
              ⠀⠀⠀⠀⠉⠉
```

**Linux — Porque o melhor software não tem preço.**
