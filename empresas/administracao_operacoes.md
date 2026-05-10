---
marp: true
theme: default
paginate: true
size: 16:9
backgroundColor: '#0b1220'
color: '#f1f5f9'
style: |
  section {
    font-family: 'Segoe UI', Ubuntu, sans-serif;
    font-size: 26px;
    padding: 24px 40px 28px;
    box-sizing: border-box;
    background: linear-gradient(165deg, #0b1220 0%, #0f172a 45%, #0a1628 100%);
    color: #f1f5f9;
    -webkit-font-smoothing: antialiased;
  }
  h1 {
    font-size: 1.7em;
    font-weight: 700;
    margin: 0.14em 0 0.24em;
    line-height: 1.14;
    color: #e0f2fe;
    text-shadow: 0 1px 2px rgba(0, 0, 0, 0.45), 0 0 20px rgba(56, 189, 248, 0.25);
  }
  h2 {
    font-size: 1.15em;
    font-weight: 600;
    margin: 0.1em 0 0.22em;
    line-height: 1.22;
    color: #bae6fd;
  }
  p, li {
    font-size: 0.82em;
    line-height: 1.52;
    color: #f1f5f9;
    font-weight: 400;
  }
  ul, ol {
    margin: 0.25em 0;
    padding-left: 1.05em;
  }
  li::marker {
    color: #94a3b8;
  }
  li {
    margin-bottom: 0.2em;
  }
  strong {
    color: #7dd3fc;
    font-weight: 700;
  }
  li strong {
    color: #a5f3fc;
  }
  em {
    color: #e2e8f0;
    font-style: italic;
  }
  code {
    font-size: 0.82em;
    background: #1e293b;
    color: #99f6e4;
    padding: 2px 7px;
    border-radius: 4px;
    border: 1px solid #475569;
    font-weight: 500;
  }
  pre {
    font-size: 0.58em;
    line-height: 1.38;
    padding: 10px 14px;
    margin: 0.24em 0;
    overflow: hidden;
    background: #020617;
    border: 1px solid #334155;
    border-radius: 6px;
    box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.04);
  }
  pre code {
    font-size: 1em;
    line-height: inherit;
    background: transparent;
    border: none;
    color: #ccfbf1;
    padding: 0;
    font-weight: 400;
    letter-spacing: 0.02em;
  }
  blockquote {
    font-size: 0.80em;
    line-height: 1.50;
    margin: 0.3em 0;
    padding: 0.5em 0.9em;
    background: rgba(30, 41, 59, 0.75);
    border-left: 4px solid #38bdf8;
    border-radius: 0 6px 6px 0;
    color: #f1f5f9;
  }
  blockquote strong {
    color: #a5f3fc;
  }
  table {
    width: 100%;
    border-collapse: collapse;
    font-size: 0.72em;
    line-height: 1.38;
    border: 1px solid #475569;
    border-radius: 6px;
    overflow: hidden;
  }
  th {
    background: linear-gradient(180deg, #1e3a5f 0%, #1e293b 100%);
    color: #e0f2fe;
    padding: 6px 10px;
    text-align: left;
    font-weight: 600;
    border-bottom: 2px solid #38bdf8;
  }
  td {
    background: #1e293b;
    color: #f1f5f9;
    padding: 6px 10px;
    border-bottom: 1px solid #475569;
  }
  td strong {
    color: #a5f3fc;
  }
  tr:last-child td {
    border-bottom: none;
  }
  footer {
    font-size: 0.65em;
    color: #94a3b8;
    font-weight: 500;
  }
  .columns {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 18px 28px;
    align-items: start;
    width: 100%;
  }
  .columns > div {
    min-width: 0;
  }
  .columns pre {
    font-size: 0.52em;
    line-height: 1.34;
    padding: 8px 11px;
  }
  .columns table {
    font-size: 0.68em;
  }
---

# Administrar a Infraestrutura Linux
## Ferramentas e Operações

*A infra está montada. E agora?*

> Referência técnica para o dia-a-dia do sysadmin — configurações, ferramentas de gestão e operações de resiliência.

---

# Âmbito desta Apresentação

Esta apresentação aborda:

- Gerir servidores sem linha de comando (Cockpit, Webmin)
- Gerir utilizadores LDAP via browser (phpldapadmin)
- Monitorização enterprise (Zabbix)
- Groupware completo como alternativa ao email simples (SOGo)
- Alta disponibilidade do serviço de email
- Configurações de referência prontas a usar

---

# Cockpit — Painel de Administração Web

**Interface moderna integrada no Ubuntu/Debian.**

```bash
sudo apt install cockpit
sudo systemctl enable --now cockpit.socket
# Acesso: https://servidor:9090
```

O que se gere pelo browser:
- **Storage**: discos, RAID, LVM, ZFS — criar e montar volumes
- **Networking**: interfaces, bridges, VLANs, firewall
- **Serviços**: iniciar/parar/ver logs de qualquer systemd unit
- **Containers**: gestão de Podman/Docker
- **Atualizações**: aplicar patches de segurança com um clique
- **Terminal**: shell direto no browser (útil em acesso remoto)
- **Múltiplos servidores**: gerir vários hosts a partir de um único painel

> Cockpit é a escolha recomendada — mantido pela Red Hat, incluído por omissão em muitas distros.

---

# Webmin — Administração Gráfica Alternativa

**Mais antigo mas com cobertura muito abrangente.**

```bash
# Adicionar repositório e instalar
curl -fsSL https://www.webmin.com/jcameron-key.asc | \
  sudo gpg --dearmor -o /usr/share/keyrings/webmin.gpg

echo "deb [signed-by=/usr/share/keyrings/webmin.gpg] \
  https://download.webmin.com/download/repository sarge contrib" | \
  sudo tee /etc/apt/sources.list.d/webmin.list

sudo apt update && sudo apt install webmin
# Acesso: https://servidor:10000
```

**Quando usar Webmin em vez de Cockpit:**
- Administração de Bind9 com editor visual de zonas DNS
- Configuração de Postfix/Dovecot com formulários
- Gestão de quotas de disco
- Ambientes onde a equipa já conhece o Webmin

**Quando usar Cockpit:** administração geral do dia-a-dia, ambientes modernos.

---

# phpldapadmin — Gestão Gráfica de Utilizadores LDAP

**Administrar o OpenLDAP/Samba AD via browser — sem linha de comando.**

```bash
sudo apt install phpldapadmin

# /etc/phpldapadmin/config.php — apontar para o servidor LDAP
$servers->setValue('server','host','192.168.1.10');
$servers->setValue('server','base',array('dc=empresa,dc=pt'));
$servers->setValue('server','bind_id','cn=admin,dc=empresa,dc=pt');
# Acesso: https://servidor/phpldapadmin
```

**O que se faz via interface:**
- Criar, editar e apagar utilizadores e grupos
- Navegar na árvore LDAP (OUs, atributos)
- Repor passwords
- Gerir associação a grupos
- Exportar/importar LDIF

> Alternativa mais moderna: **LDAP Account Manager (LAM)** — interface mais limpa, também open source.

---

# Zabbix — Monitorização Enterprise

**Alternativa ao Grafana+Prometheus para ambientes com requisitos enterprise.**

```bash
# Instalar Zabbix server + frontend + agente
sudo apt install zabbix-server-pgsql zabbix-frontend-php \
  zabbix-apache-conf zabbix-sql-scripts zabbix-agent
# Acesso: https://servidor/zabbix  (admin / zabbix)
```

**Porquê Zabbix em vez de Grafana+Prometheus:**

| | Zabbix | Grafana + Prometheus |
|--|--------|----------------------|
| Instalação | Tudo num pacote | Vários componentes |
| Agente | Próprio (push/pull) | Node Exporter (pull) |
| SNMP | Nativo | Plugin extra |
| Alertas | Integrados | Alertmanager separado |
| Histórico | Base de dados própria | Retenção configurável |
| Ideal para | Ambientes grandes, SNMP, legacy | Infraestrutura moderna |

**Monitora:** servidores, switches, impressoras (SNMP), serviços, URLs, logs.

---

# SOGo — Groupware Completo

<div class="columns">
<div>

**Suite all-in-one: email + calendário + contactos + tarefas.**

```bash
# Adicionar repositório SOGo
sudo apt install sogo sogo-activesync

# /etc/sogo/sogo.conf (excerto)
{
  SOGoMailDomain = "empresa.pt";
  SOGoIMAPServer = "imaps://srv-mail:993";
  SOGoSMTPServer = "smtp://srv-mail:587";
  SOGoLDAPSources = ({
    CNFieldName = cn;
    IDFieldName = uid;
    UIDFieldName = uid;
    baseDN = "ou=Users,dc=empresa,dc=pt";
    bindDN = "cn=sogo,dc=empresa,dc=pt";
    hostname = "ldap://192.168.1.10";
  });
}
# Acesso: https://servidor/SOGo
```

</div>
<div>

**O que inclui:**
- Webmail completo (interface Outlook-like)
- Calendários partilhados (CalDAV) — salas, recursos, delegação
- Contactos corporativos partilhados (CardDAV)
- ActiveSync — sincronização com iOS e Android sem app extra
- Integração total com LDAP/Samba AD

> **Quando escolher SOGo:** quando o Roundcube é insuficiente e não se quer pagar Zimbra.

</div>
</div>

---

# Alta Disponibilidade de Email

**O email não pode parar — estratégias de resiliência.**

<div class="columns">
<div>

**MX de fallback (DNS):**
```
; /etc/bind/db.empresa.pt
empresa.pt.   IN  MX  10  mail.empresa.pt.    ; primário
empresa.pt.   IN  MX  20  mail2.empresa.pt.   ; fallback
```

**Espelhamento de caixas com offlineimap/imapsync:**
```bash
# Sincronizar caixas para servidor de backup
imapsync \
  --host1 mail.empresa.pt --user1 joao.silva --password1 "pass" \
  --host2 mail-backup.empresa.pt --user2 joao.silva --password2 "pass" \
  --automap --skipcrossduplicates
```

</div>
<div>

**Gerir filas Postfix:**
```bash
# Ver fila de emails retidos
postqueue -p

# Forçar entrega da fila
postqueue -f

# Ver conteúdo de uma mensagem na fila
postcat -q <ID_MENSAGEM>

# Apagar mensagem específica
postsuper -d <ID_MENSAGEM>
```

**RTO/RPO recomendados:** RPO ≤ 1h (backups IMAP horários), RTO ≤ 2h (failover para MX secundário).

</div>
</div>

---

# Config: Email — Postfix + DKIM

<div class="columns">
<div>

```bash
# /etc/postfix/main.cf
myhostname = mail.empresa.pt
mydomain = empresa.pt
myorigin = $mydomain
inet_interfaces = all
mydestination = $myhostname, localhost.$mydomain, $mydomain
mynetworks = 127.0.0.0/8 192.168.1.0/24
mailbox_size_limit = 0
recipient_delimiter = +
inet_protocols = all

# TLS obrigatório
smtpd_tls_cert_file = /etc/letsencrypt/live/mail.empresa.pt/fullchain.pem
smtpd_tls_key_file  = /etc/letsencrypt/live/mail.empresa.pt/privkey.pem
smtpd_use_tls = yes
smtpd_tls_auth_only = yes
```

</div>
<div>

```bash
# Gerar e ativar DKIM
sudo apt install opendkim opendkim-tools
sudo opendkim-genkey -t -s mail -d empresa.pt
# Publicar no DNS: mail._domainkey.empresa.pt  TXT  "v=DKIM1; k=rsa; p=<chave>"

# Verificar SPF/DKIM/DMARC depois de configurar
dig TXT empresa.pt          # SPF
dig TXT mail._domainkey.empresa.pt  # DKIM
dig TXT _dmarc.empresa.pt   # DMARC
```

</div>
</div>

---

# Config: DNS — Zona BIND9

<div class="columns">
<div>

```bash
# /etc/bind/db.empresa.pt
$TTL    604800
@  IN  SOA  srv-core.empresa.pt. admin.empresa.pt. (
              2024010101 ; Serial — incrementar a cada alteração
              3600       ; Refresh
              1800       ; Retry
              604800     ; Expire
              86400 )    ; Negative Cache TTL

; Name servers
@         IN  NS   srv-core.empresa.pt.

; Servidores de infraestrutura
srv-core  IN  A    192.168.1.10
srv-mail  IN  A    192.168.1.11
srv-files IN  A    192.168.1.12
srv-web   IN  A    192.168.1.13

; Aliases
mail      IN  CNAME srv-mail
www       IN  CNAME srv-web
portal    IN  CNAME srv-web

; Registo MX
@         IN  MX  10  mail.empresa.pt.

; SPF (anti-spam)
@         IN  TXT  "v=spf1 mx a ip4:192.168.1.11 ~all"
```

</div>
<div>

```bash
# Verificar configuração e recarregar
sudo named-checkzone empresa.pt /etc/bind/db.empresa.pt
sudo systemctl reload bind9
```

</div>
</div>

---

# Config: DHCP — Reservas por MAC

<div class="columns">
<div>

```bash
# /etc/dhcp/dhcpd.conf
default-lease-time 86400;    # 24h
max-lease-time    604800;    # 7 dias

# Integração DNS dinâmico
ddns-update-style interim;
update-static-leases on;

subnet 192.168.1.0 netmask 255.255.255.0 {
    range 192.168.1.100 192.168.1.200;
    option routers             192.168.1.1;
    option domain-name-servers 192.168.1.10;
    option domain-name         "empresa.pt";
    option broadcast-address   192.168.1.255;
}

# Reservas por endereço MAC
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

</div>
<div>

```bash
# Ver concessões ativas
cat /var/lib/dhcp/dhcpd.leases
```

</div>
</div>

---

# Config: Proxy — Squid com Auth LDAP e ACLs

<div class="columns">
<div>

```bash
# /etc/squid/squid.conf
http_port 3128

# Autenticação via LDAP/AD
auth_param basic program /usr/lib/squid/basic_ldap_auth \
  -b "ou=Users,dc=empresa,dc=pt" \
  -D "cn=squid,dc=empresa,dc=pt" \
  -w "password_squid" \
  -f "uid=%s" \
  -h 192.168.1.10
auth_param basic realm "Proxy Corporativo"
acl ldap_users proxy_auth REQUIRED
```

</div>
<div>

```bash
# ACLs de rede e tempo
acl rede_interna    src  192.168.1.0/24
acl horario_laboral time MTWHF 08:00-18:00

# Listas de bloqueio
acl sites_bloqueados dstdomain "/etc/squid/bloqueados.txt"
acl redes_sociais    dstdomain .facebook.com .instagram.com .tiktok.com .youtube.com

# Regras (ordem importa)
http_access deny  sites_bloqueados
http_access deny  redes_sociais !horario_laboral
http_access allow ldap_users rede_interna
http_access deny  all
```

</div>
</div>

---

# Config: Proxy — Cache e Relatórios SARG

<div class="columns">
<div>

```bash
# Cache de navegação — poupa bandwidth
cache_dir ufs /var/spool/squid 10000 16 256
maximum_object_size 50 MB
cache_mem 512 MB

# Logs de acesso
access_log /var/log/squid/access.log squid
```

</div>
<div>

```bash
# SARG — Squid Analysis Report Generator
sudo apt install sarg

# /etc/sarg/sarg.conf
output_dir  /var/www/html/squid-reports
access_log  /var/log/squid/access.log
title       "Relatórios de Acesso Web — Empresa"
date_format e     # formato europeu (dd/mm/yyyy)
weekdays    1-5
hours       8-18

# Gerar relatório do mês anterior
sudo sarg -d $(date -d "last month" +%d/%m/%Y)-$(date +%d/%m/%Y)

# Automatizar relatório mensal (cron)
# 0 6 1 * * root sarg -d ... > /dev/null 2>&1
```

</div>
</div>

> Relatórios acessíveis em `https://servidor/squid-reports` — útil para reuniões de gestão.

---

# Config: Web — Nginx Reverse Proxy SSL

<div class="columns">
<div>

```nginx
# /etc/nginx/sites-available/portal.empresa.pt
server {
    listen 443 ssl http2;
    server_name portal.empresa.pt;

    ssl_certificate     /etc/letsencrypt/live/empresa.pt/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/empresa.pt/privkey.pem;
    ssl_protocols       TLSv1.2 TLSv1.3;
    ssl_ciphers         HIGH:!aNULL:!MD5;

    # Nextcloud
    location /cloud/ {
        proxy_pass http://127.0.0.1:8080/;
        proxy_set_header Host            $host;
        proxy_set_header X-Real-IP       $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        client_max_body_size 10G;  # uploads grandes
    }

    # Mattermost (WebSocket)
    location /chat/ {
        proxy_pass http://127.0.0.1:8065/;
        proxy_http_version 1.1;
        proxy_set_header Upgrade    $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
```

</div>
<div>

```nginx
# Redirecionar HTTP → HTTPS
server {
    listen 80;
    server_name portal.empresa.pt;
    return 301 https://$host$request_uri;
}
```

</div>
</div>

---

# Config: Nextcloud — Integração LDAP via CLI

```bash
# Ativar módulo LDAP
sudo nextcloud.occ app:enable user_ldap

# Criar configuração LDAP
sudo nextcloud.occ ldap:create-empty-config   # devolve ID, ex: s01

# Configurar ligação
sudo nextcloud.occ ldap:set-config s01 ldapHost       "192.168.1.10"
sudo nextcloud.occ ldap:set-config s01 ldapPort       "389"
sudo nextcloud.occ ldap:set-config s01 ldapBase       "dc=empresa,dc=pt"
sudo nextcloud.occ ldap:set-config s01 ldapBaseUsers  "ou=Users,dc=empresa,dc=pt"
sudo nextcloud.occ ldap:set-config s01 ldapBaseGroups "ou=Groups,dc=empresa,dc=pt"
sudo nextcloud.occ ldap:set-config s01 ldapLoginFilter "uid=%uid"
sudo nextcloud.occ ldap:set-config s01 ldapAgentName  "cn=nextcloud,dc=empresa,dc=pt"
sudo nextcloud.occ ldap:set-config s01 ldapAgentPassword "password_nextcloud"

# Testar a ligação
sudo nextcloud.occ ldap:test-config s01

# Forçar sincronização de utilizadores
sudo nextcloud.occ user:sync "OCA\User_LDAP\User_Proxy" -m remove
```

---

# Config: Monitorização — Prometheus + Grafana

<div class="columns">
<div>

```yaml
# /etc/prometheus/prometheus.yml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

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

  - job_name: 'postgres'
    static_configs:
      - targets: ['srv-web:9187']
```

</div>
<div>

**Dashboards Grafana prontos a importar (by ID):**

| Dashboard | ID |
|-----------|-----|
| Node Exporter Full (servidores) | 1860 |
| Nginx | 9614 |
| Samba | 15419 |
| Postfix | 10013 |
| PostgreSQL | 9628 |

```bash
# Instalar exporters
sudo apt install prometheus-node-exporter prometheus-nginx-exporter
```

</div>
</div>

---

# Config: Backup — BorgBackup + Cron

<div class="columns">
<div>

```bash
# Inicializar repositório cifrado
borg init --encryption=repokey /srv/backup/borg-repo

# Guardar a passphrase em local seguro!
export BORG_PASSPHRASE="passphrase_muito_segura"

# Criar backup manual
borg create \
  --stats \
  --compression lz4 \
  /srv/backup/borg-repo::backup-{now:%Y-%m-%d_%H:%M} \
  /etc /home /srv/shares /var/mail /var/www

# Listar backups existentes
borg list /srv/backup/borg-repo

# Restaurar ficheiro específico
borg extract /srv/backup/borg-repo::backup-2024-01-15 home/joao/documento.pdf
```

</div>
<div>

```bash
# /etc/cron.d/borg-backup — backup diário às 3h
0 3 * * * root \
  BORG_PASSPHRASE="passphrase" \
  borg create --compression lz4 \
  /srv/backup/borg-repo::backup-{now:\%Y-\%m-\%d} \
  /etc /home /srv/shares /var/mail /var/www \
  >> /var/log/borg.log 2>&1

# Retenção: apagar backups com mais de 30 dias
0 4 * * * root \
  BORG_PASSPHRASE="passphrase" \
  borg prune --keep-daily=7 --keep-weekly=4 --keep-monthly=6 \
  /srv/backup/borg-repo >> /var/log/borg.log 2>&1
```

</div>
</div>

---

# Config: Segurança — Fail2Ban

<div class="columns">
<div>

```bash
# /etc/fail2ban/jail.local
[DEFAULT]
bantime  = 3600    # 1h de ban por defeito
findtime = 600     # janela de 10 min para contar tentativas
maxretry = 5
backend  = systemd

[sshd]
enabled  = true
port     = ssh
logpath  = %(sshd_log)s
maxretry = 3
bantime  = 86400   # 24h para SSH (mais agressivo)

[postfix-sasl]
enabled  = true
port     = smtp,465,submission
logpath  = %(postfix_log)s

[dovecot]
enabled  = true
port     = pop3,pop3s,imap,imaps,submission,submissions,sieve
logpath  = %(dovecot_log)s

[roundcube-auth]
enabled  = true
port     = http,https
logpath  = /var/log/roundcube/errors.log
```

</div>
<div>

```bash
# Comandos do dia-a-dia
sudo fail2ban-client status           # ver todas as jails ativas
sudo fail2ban-client status sshd      # IPs banidos em SSH
sudo fail2ban-client set sshd unbanip 1.2.3.4  # desbanir IP
```

</div>
</div>

---

# Perguntas e Discussão

- Que serviços são mais críticos na vossa realidade?
- Preferência por Cockpit ou Webmin para administração? Porquê?
- Já têm estratégia de backup testada — ou só planeada?
- Querem aprofundar alguma configuração específica?

> **"A diferença entre uma infraestrutura boa e uma má não está no deployment — está nas operações do dia-a-dia."**
