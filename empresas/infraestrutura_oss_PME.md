---
marp: true
theme: default
paginate: true
size: 16:9
style: |
  section {
    font-family: 'Segoe UI', Ubuntu, Helvetica, sans-serif;
    padding: 24px 40px 30px;
    box-sizing: border-box;
  }
  h1 {
    font-size: 1.62em;
    font-weight: 700;
    margin: 0.12em 0 0.26em;
    line-height: 1.12;
  }
  h2 {
    font-size: 1.1em;
    font-weight: 600;
    margin: 0.1em 0 0.2em;
    line-height: 1.18;
  }
  p, li {
    font-size: 0.8em;
    line-height: 1.44;
  }
  ul, ol {
    margin: 0.18em 0;
    padding-left: 1.05em;
  }
  li {
    margin-bottom: 0.12em;
  }
  code {
    font-size: 0.78em;
  }
  pre {
    font-size: 0.46em;
    line-height: 1.24;
    padding: 7px 10px;
    margin: 0.28em 0;
    overflow: hidden;
  }
  pre code {
    font-size: 1em;
    line-height: inherit;
  }
  blockquote {
    font-size: 0.76em;
    line-height: 1.4;
    margin: 0.3em 0;
    padding: 0.38em 0.75em;
  }
  table {
    width: 100%;
    border-collapse: collapse;
    font-size: 0.64em;
    line-height: 1.26;
  }
  th, td {
    padding: 4px 7px;
  }
  footer {
    font-size: 0.6em;
  }
---

# A Empresa Livre
## Infraestrutura Open Source para PME

**De licenças caras à liberdade total.**

> Da autenticação ao e-mail, do firewall ao portal web — tudo open source, tudo seu.

---

# Porquê Linux para a Sua Empresa?

- **Custo zero em licenças** de sistema operativo, CALs e subscriptions
- **Segurança robusta**: código 100% auditável, atualizações rápidas e gratuitas, sem backdoors proprietários
- **Escalabilidade**: de 5 a 100 colaboradores sem custos adicionais por utilizador
- **Controlo total**: os seus dados ficam nos seus servidores
- **Sem vendor lock-in**: não fica preso a nenhum fornecedor

> 96.3% dos servidores web no mundo correm Linux. 100% dos 500 supercomputadores mais rápidos usam Linux.

---

# Perfil da Empresa-Alvo

- Até 100 colaboradores (escritório, remoto, direção, TI mínima)
- Mix de estações Windows, Linux e eventualmente macOS
- Necessidades típicas:
  - Partilha de ficheiros por departamento
  - Login centralizado (uma conta para tudo)
  - Email corporativo próprio
  - Internet filtrada e controlada
  - Portal interno e aplicações de negócio

---

# Filosofia da Solução

- Infraestrutura desenhada para:
  - **Estabilidade**: versões LTS, ciclos de upgrade previsíveis
  - **Segurança por omissão**: hardening, atualizações automáticas
  - **Simplicidade operacional**: tudo scriptável com Ansible
- Zero custos de licenciamento de SO
- Começar simples e robusto, crescer com a necessidade
- Documentar tudo: rede, senhas de serviço, diagramas

---

# Ubuntu Server vs Debian

| Aspeto | Ubuntu Server LTS | Debian Stable |
|--------|-------------------|---------------|
| Ciclo de releases | LTS a cada 2 anos (5 anos suporte) | Releases menos frequentes, muito estáveis |
| Pacotes | Versões mais recentes | Mais conservadores, foco em estabilidade |
| Suporte comercial | Canonical (pago opcional) | Comunidade + empresas de consultoria |
| Hardware e drivers | Mais atualizações de kernel | Kernel conservador, menos mudanças |
| Ideal para | PME que querem rapidez e suporte fácil | Ambientes onde uptime e previsibilidade mandam |

> **Recomendação:** Ubuntu Server 24.04 LTS para facilidade de administração. Debian para servidores críticos que "nunca podem falhar".

---

# Virtualização — A Fundação

## Proxmox VE (open source, gratuito)

- **KVM**: máquinas virtuais robustas para serviços críticos
- **LXC**: containers leves para serviços simples
- **ZFS Integration**: segurança de dados ao nível do sistema de ficheiros
- **Snapshotting**: reverte atualizações falhadas em segundos
- Clustering futuro sem custo adicional

> Centralizar serviços em VMs separadas garante que, se um serviço falhar, a empresa não pára.

**Hardware recomendado:** 2 servidores físicos (para HA), 1 firewall dedicada, storage RAID, UPS redundante.

---

# Visão Geral da Infraestrutura

```
┌─────────────────────────────────────────────────────────────┐
│                    INTERNET / WAN                            │
└──────────────────────┬──────────────────────────────────────┘
                       │
              ┌────────▼────────┐
              │    FIREWALL      │  UFW / nftables / pfSense
              │   + VPN Gateway  │  WireGuard / OpenVPN
              └────────┬────────┘
                       │  DMZ
        ┌──────────────┼──────────────┐
        │              │              │
   ┌────▼────┐   ┌─────▼─────┐  ┌───▼────┐
   │  Mail   │   │ Web/Proxy  │  │  VPN   │
   │ Postfix │   │   Nginx    │  │   GW   │
   └─────────┘   └───────────┘  └────────┘
                       │  LAN INTERNA
        ┌──────────────┼──────────────┐
        │              │              │
   ┌────▼────┐   ┌─────▼─────┐  ┌───▼────┐
   │ Fichei- │   │  LDAP /   │  │  DNS   │
   │  ros    │   │   AD      │  │  DHCP  │
   └─────────┘   └───────────┘  └────────┘
```

---

# Arquitetura de Servidores Recomendada

| Servidor | Função | CPU | RAM | Storage |
|----------|--------|-----|-----|---------|
| **srv-core** | LDAP + DNS + DHCP | 4 vCPU | 8 GB | 100 GB SSD |
| **srv-files** | Samba + NFS + Backup | 4 vCPU | 16 GB | 4+ TB HDD/SSD |
| **srv-mail** | Postfix + Dovecot + Roundcube | 4 vCPU | 8 GB | 500 GB |
| **srv-web** | Nginx + Proxy + Apps | 8 vCPU | 16 GB | 200 GB SSD |
| **srv-fw** | Firewall + VPN | 2 vCPU | 4 GB | 40 GB |

Topologia lógica: `192.168.10.0/24` com VLAN de gestão separada (só admins).

---

# Autenticação Centralizada

## Samba 4 AD Domain Controller ou FreeIPA

**Uma conta por colaborador para tudo:** PC, ficheiros, intranet, VPN, email.

- **Samba 4 AD**: substituição direta do Active Directory Windows. Gestão de GPOs e utilizadores. Ideal quando há clientes Windows.
- **FreeIPA**: LDAP + Kerberos + interface gráfica. Ideal para ambientes predominantemente Linux.

**Integração Linux:** clientes juntam-se ao domínio via `sssd` / `realmd`:
- Login com utilizador de domínio nos desktops Linux
- `sudo` baseado em grupos de AD/FreeIPA (RBAC)
- Política de passwords e grupos centralizada

```bash
# Juntar cliente Linux ao domínio Samba AD
sudo realm join empresa.pt -U administrator

# Criar utilizador e grupo no Samba AD
sudo samba-tool user create joao.silva --mail-address="joao.silva@empresa.pt"
sudo samba-tool group add financeiro
sudo samba-tool group addmembers financeiro joao.silva
```

---

# Servidor de Ficheiros

## Samba (SMB) + NFS + Nextcloud

Partilhas por departamento com controlo granular de permissões:

```
\\srv-files\Departamento_Financeiro   → grupo: financeiro
\\srv-files\RH                        → grupo: rh
\\srv-files\Publico                   → todos os utilizadores
\\srv-files\homes\%username%          → pasta pessoal
```

**Boas práticas:**
- Controlar acesso apenas por grupos (evitar ACLs caóticas)
- Ativar snapshots no storage (ZFS / btrfs / LVM)
- Quotas por utilizador e por departamento
- Alternativa NFS para partilhas entre servidores Linux

> Nextcloud integra sobre o Samba para acesso web e sync tipo Dropbox.

---

# DNS + DHCP

## BIND9 + Kea DHCP

**DNS interno** com domínio separado do público (ex: `corp.local` / `empresa.pt`):

```
ad.corp.local      → controlador de domínio
files.corp.local   → servidor de ficheiros
mail.corp.local    → servidor de email
intranet.corp.local → portal interno
```

**DHCP (Kea ou isc-dhcp-server):**
- Reservas por endereço MAC (impressoras, servidores)
- Entrega de IP, gateway, DNS e domínio interno
- Integração com AD/FreeIPA (registos DNS dinâmicos)

**Alternativa moderna para filtragem:** Pi-hole / AdGuard Home / Technitium DNS para bloquear publicidade e trackers a nível de rede.

---

# Email Corporativo

## Postfix + Dovecot + Roundcube

```
Internet
   │
   ▼
Postfix (MTA — SMTP :25/:587)
   • Recebe/envia emails
   • Verifica SPF, DKIM, DMARC
   • Anti-spam: Rspamd / SpamAssassin
   • Anti-vírus: ClamAV
   │
   ▼
Dovecot (MDA — IMAP/POP3 com TLS)
   • Armazena emails (Maildir)
   • Autenticação via LDAP/AD
   │
   ▼
Roundcube Webmail (HTTPS)
   • Interface moderna no browser
   • Agenda, contactos, filtros
```

**Acesso móvel:** IMAP + SMTP autenticado (TLS obrigatório).
**Alternativa de suite completa:** iRedMail ou Zimbra.
**Sincronização calendário e contactos:** Radicale / Nextcloud + plugins.

---

# Firewall + Segmentação de Rede

## UFW / nftables / pfSense / OPNsense

**Segmentação VLAN básica:**
- **VLAN Users**: estações de trabalho
- **VLAN Servers**: servidores (acesso restrito)
- **VLAN Guest Wi-Fi**: só Internet, isolada da rede interna
- **VLAN MGMT**: só para administradores de sistema

**Políticas:** acesso mínimo necessário entre VLANs.

**Fail2Ban** — proteção automática contra ataques de força bruta:
- Bane IPs após tentativas falhadas em SSH, Postfix, Roundcube
- Configurável por serviço (bantime, maxretry, findtime)

**IDS/IPS opcional:** Snort / Suricata para deteção de intrusões.

---

# Proxy Web + Filtragem DNS

## Squid

- Cache de navegação (poupa bandwidth corporativo)
- Controlo de acessos por grupo de AD
- Filtragem de conteúdo (listas de bloqueio, categorias)
- Relatórios de utilização com SARG
- Regras por grupo: ex. RH sem redes sociais fora do horário

**Alternativa moderna (mais simples):** filtragem a nível de DNS com Pi-hole / Technitium DNS — sem configuração de proxy nos clientes.

---

# VPN — Trabalho Remoto

## WireGuard

- Protocolo moderno, ultra-rápido e simples de configurar
- Acesso remoto seguro à rede interna
- Utilizadores remotos acdem a ficheiros, email e intranet como se estivessem no escritório

```bash
# Servidor WireGuard
[Interface]
Address = 10.8.0.1/24
ListenPort = 51820

# Colaborador remoto
[Peer]
PublicKey = <chave_publica_colaborador>
AllowedIPs = 10.8.0.2/32
PersistentKeepalive = 25
```

**Alternativa:** OpenVPN (mais compatível com clientes antigos).

---

# Stack de Aplicações Open Source

| Categoria | Aplicação | Alternativa Proprietária |
|-----------|-----------|--------------------------|
| Armazenamento cloud | **Nextcloud** | SharePoint / OneDrive |
| ERP / Faturação | **Odoo CE / ERPNext** | SAP / Microsoft Dynamics |
| CRM | **Odoo CE / SuiteCRM** | Salesforce |
| Comunicação | **Mattermost / Rocket.Chat** | Slack / Teams |
| Videoconferência | **Jitsi Meet** | Zoom / Teams |
| Documentos colaborativos | **OnlyOffice / Collabora** | Google Docs / Office 365 |
| Wiki / Documentação | **Wiki.js / BookStack** | Confluence |
| Gestão de projetos | **Plane / OpenProject** | Jira / MS Project |
| Helpdesk / Tickets | **Zammad / GLPI** | Zendesk / Freshdesk |
| Git / DevOps | **Gitea / GitLab CE** | GitHub / Azure DevOps |
| BI & Relatórios | **Metabase** | Power BI |
| Gestão de passwords | **Vaultwarden** | LastPass Business |

---

# Cloud Privada — Nextcloud

**O vosso Google Drive privado, nos vossos servidores.**

- Sincronização de ficheiros (desktop + mobile)
- Calendário (CalDAV) — substituição do Outlook Calendar
- Contactos (CardDAV) — agenda corporativa partilhada
- Talk — videoconferência integrada
- Edição de documentos Office no browser (OnlyOffice integrado)
- Forms — formulários internos
- Deck — Kanban board tipo Trello
- Autenticação via LDAP/AD (login único)

```bash
# Instalar Nextcloud via snap
sudo snap install nextcloud
sudo nextcloud.occ app:enable user_ldap
```

---

# Base de Dados

## PostgreSQL / MariaDB

- Alta performance para todas as aplicações corporativas (Odoo, Nextcloud, Gitea…)
- Replicação para alta disponibilidade
- Backups automatizados com `pg_dump` / `mysqldump`
- Monitorização com Prometheus (exporter dedicado)

> Ambas são open source, sem licenças por core ou por utilizador, ao contrário de SQL Server ou Oracle.

---

# Monitorização + Segurança de Endpoints

## Grafana + Prometheus + Wazuh + CrowdSec

**Monitorização de infraestrutura (Grafana + Prometheus):**
- CPU, RAM, disco, rede em tempo real
- Dashboards prontos: Node Exporter (ID 1860), Nginx, Samba, Postfix
- Alertas automáticos por email / Mattermost

**Segurança de endpoints (Wazuh):**
- "Quem alterou este ficheiro? Quem falhou o login?"
- Visibilidade total sobre eventos de segurança em todos os servidores

**Defesa colaborativa (CrowdSec):**
- Proteção contra ataques de força bruta
- Partilha de IPs maliciosos com a comunidade

**ClamAV:** varredura de vírus no Nextcloud e servidor de email.

---

# Backup & Disaster Recovery

## Estratégia 3-2-1

- **3** cópias dos dados
- **2** suportes diferentes (disco local + disco externo / tape)
- **1** cópia offsite (servidor remoto ou cloud)

**Ferramentas:**
- **BorgBackup / Restic**: backups incrementais cifrados e eficientes
- **Proxmox Backup Server**: deduplicação (backups 10× mais pequenos), backups incrementais, proteção ransomware (backups imutáveis)
- **ZFS snapshots**: reverte ficheiros em segundos sem restauro completo

**Plano de recuperação:** RTO e RPO definidos, testes trimestrais de restore.

> "Quem tem um backup, não tem nenhum. Quem tem dois, tem um."

---

# Segurança Transversal

**TLS obrigatório** em todos os serviços expostos (Let's Encrypt — gratuito).

**SSH hardening:**
```bash
# /etc/ssh/sshd_config
PermitRootLogin no
PasswordAuthentication no   # só chaves SSH
PubkeyAuthentication yes
Port 2222                   # mudar porta padrão
```

**Hardening do sistema:**
- AppArmor: controlo de acessos por aplicação
- AIDE: verificação de integridade de ficheiros
- Lynis: auditoria de segurança (score recomendado > 70)
- Atualizações automáticas de segurança (`unattended-upgrades`)

**Logging centralizado:** syslog central / Graylog / ELK Stack + alertas Grafana.

**Proteção de email:** SPF, DKIM e DMARC configurados no DNS.

---

# Automação com Ansible / DebOps

**Infraestrutura "como código":**
- Playbooks Ansible para DHCP, DNS, Samba, email, proxy, web...
- Repetível, documentado e versionado em Git
- Recriar servidor em novo hardware = correr um script

**DebOps:** coleção de roles Ansible pronta para infraestrutura baseada em Debian/Ubuntu.

**Containers:**
- Docker Compose para apps isoladas (Nextcloud, Gitea, Mattermost...)
- Kubernetes para escala futura
- Imagens base Ubuntu LTS com hardening aplicado

> Automatizar desde cedo poupa centenas de horas ao longo dos anos.

---

# Comparação de Custos: Linux vs. Proprietário

| Componente | Proprietário (100 users) | Linux Open Source |
|------------|-------------------------:|------------------:|
| SO Servidor (5 servidores) | €5.000/ano | **€0** |
| CALs de utilizador | €6.000 (único) | **€0** |
| Microsoft 365 / Google Workspace | €12.000/ano | **€0** |
| SQL Server | €8.000/ano | **€0** |
| Antivírus corporativo | €1.500/ano | **€0** |
| Software de Backup | €2.000/ano | **€0** |
| **Total 1.º Ano** | **≈ €34.500** | **€0** |
| **Total 5 Anos** | **≈ €123.500** | **€0** |

> Mesmo contando com suporte externo de um sysadmin Linux (€15.000/ano), a poupança é de €50.000+ em 5 anos.

---

# Vantagens Estratégicas

- **Independência tecnológica**: sem dependência de fornecedores externos
- **Escalabilidade modular**: cresce sem custos de licença adicionais
- **Controlo total dos dados**: RGPD facilitado, dados no vosso servidor
- **Transparência**: código auditável, sem "caixas negras"
- **Comunidade global**: suporte gratuito, documentação extensa

**Escalar sem dor:**
1. Começar simples: 1 servidor físico + serviços essenciais
2. Evoluir para cluster com Proxmox
3. Alta disponibilidade sem custos de licença
4. Cloud híbrida ou containers Kubernetes quando necessário

> "Linux no servidor não é só 'mais barato' — é estratégico para a liberdade e crescimento da empresa."

---

# Migração de Ambiente Proprietário

**Inventário inicial:**
- Mapear contas, grupos, GPOs, partilhas e aplicações dependentes de AD

**Estratégia de migração gradual (sem big bang):**
1. Levantar infraestrutura Linux em paralelo (virtualizada)
2. Sincronizar utilizadores (AD → Samba AD / FreeIPA ou coexistência com trust)
3. Migrar partilhas de ficheiros por departamento (preservar ACLs)
4. Migrar email (IMAP sync + cutover de MX num fim de semana)
5. Portal e apps corporativas
6. Desativar gradualmente serviços antigos

**Riscos e mitigações:**
- Complexidade inicial → mitigar com automação Ansible e documentação
- Apps proprietárias que exigem AD → Samba AD ou trust de coexistência
- Entrega de email → PTR, SPF, DKIM, DMARC correctos; usar relay se necessário
- Formação dos utilizadores → plano de comunicação e janelas de manutenção

---

# Roadmap de Implementação (12 meses)

| Fase | Período | Trabalho |
|------|---------|----------|
| **Planeamento** | 0–2 meses | Inventário, requisitos, escolha de stack, RTO/RPO |
| **Infra base** | 3–4 meses | Virtualização (Proxmox), rede, VLANs, firewall, DNS/DHCP |
| **Identidade + Ficheiros** | 5–7 meses | Samba AD / FreeIPA, partilhas, portal interno |
| **Comunicação** | 8–9 meses | Email (Postfix/Dovecot), proxy Squid, VPN WireGuard |
| **Apps de negócio** | 9–10 meses | Nextcloud, ERP/CRM, Mattermost, monitorização |
| **Otimização** | 11–12 meses | Tuning, backups offsite, documentação, formação |

---

# Checklist de Implementação

1. **Planeamento**: inventário de hardware, definir requisitos, RTO/RPO, nomear responsável
2. **Infra física/VMs**: instalar Proxmox, criar VLANs, imagens base Ubuntu LTS com hardening
3. **Identity first**: instalar Samba AD / FreeIPA e replicação (dois nós)
4. **Ficheiros e colaboração**: Samba + Nextcloud; migrar partilhas; testar permissões
5. **Email**: configurar Postfix/Dovecot; testar envio/receção; activar DKIM/SPF/DMARC
6. **Proxy e Web**: Squid + Nginx; configurar TLS com Let's Encrypt
7. **Monitorização e backups**: Prometheus/Grafana + Borg/Restic; testar restore
8. **Testes finais**: autenticação, permissões, failover, restore completo

---

# Boas Práticas para PME até 100 Utilizadores

- **Começar simples**: um servidor físico com Proxmox + serviços essenciais
- **Documentar tudo**: diagramas de rede, credenciais de serviço, runbooks
- **Padronizar**: naming convention, gamas de IP, grupos, políticas de password
- **Ambiente de teste**: manter 2–3 VMs para ensaiar antes de produção
- **Automatizar desde cedo**: Git + Ansible para tudo o que se configura
- **Testar backups regularmente**: fazer drill de restore trimestralmente
- **Segmentar serviços**: cada serviço na sua VM — se um falhar, o resto continua

---

# Próximos Passos — Por onde Começar

**Montar um laboratório (gratuito, hoje):**

```bash
# Descarregar Ubuntu Server 24.04 LTS
# Instalar VirtualBox ou Proxmox
# Criar 4 VMs: core (AD/DNS/DHCP), files, mail, web

# Ou experimentar online:
# multipass launch --name srv-core
```

**Checklist inicial:**
- [ ] Inventariar hardware disponível
- [ ] Definir estrutura de rede (VLANs)
- [ ] Planear estrutura de utilizadores e grupos
- [ ] Instalar Proxmox no servidor físico
- [ ] Começar pelo DNS + LDAP + Ficheiros
- [ ] Depois: Email → Proxy → Apps

> Começa pequeno. DNS + LDAP + Ficheiros. Depois expandes. Sem pressa, sem licenças.

---

# Resumo da Stack Completa

| Serviço | Solução Open Source |
|---------|---------------------|
| Virtualização | Proxmox VE (KVM + LXC) |
| SO | Ubuntu Server 24.04 LTS / Debian 12 |
| Autenticação | Samba AD + FreeIPA |
| Ficheiros | Samba + Nextcloud |
| Email | Postfix + Dovecot + Roundcube |
| DNS / DHCP | BIND9 + Kea DHCP |
| Firewall | nftables / pfSense + Fail2Ban |
| Proxy / Filtragem | Squid + Pi-hole |
| VPN | WireGuard |
| Apps corporativas | Odoo, Mattermost, Jitsi, Wiki.js |
| Monitorização | Grafana + Prometheus + Wazuh |
| Backup | BorgBackup + Proxmox Backup Server |
| Automação | Ansible / DebOps + Docker |

---

# Obrigado

**Infraestrutura Corporativa com Software Livre**
*Ubuntu Server & Debian — Para Empresas que Pensam no Futuro*

**"Free as in freedom"** — Richard Stallman

> **"O Linux não é o futuro. É o presente — e é seu."**
