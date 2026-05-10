---
marp: true
theme: default
paginate: true
---

# Formação e Carreira em Linux
## Do utilizador ao profissional de infraestrutura

*Onde aprender, como certificar, onde pedir ajuda.*

---

# Porquê Investir em Formação Linux?

- Mercado em infraestrutura Linux em crescimento consistente
- Salários de sysadmin Linux frequentemente acima da média de TI
- Competências transferíveis (Ubuntu, Debian, RHEL… mesma base)
- Certificações reconhecidas internacionalmente
- Grande parte dos recursos de aprendizagem é **gratuita**

> 96.3% dos servidores web mundiais correm Linux — alguém tem de os gerir.

---

# Caminho de Certificação LPI

**O percurso mais reconhecido e independente de distribuição.**

```
Linux Essentials  →  LPIC-1 (101 + 102)  →  LPIC-2 (201 + 202)
                           ↑                      ↑
                    admin básico          admin avançado
```

Depois do LPIC-2: **LPIC-3** em especialidades — Mixed Environments (Samba AD), Security, Virtualization (KVM, Docker, K8s).

---

# LPI — O Que Cobre Cada Nível

**Linux Essentials** — entrada: linha de comando, sistema de ficheiros, utilizadores, scripting básico.

**LPIC-1** — dia-a-dia: boot, serviços, redes, pacotes, permissões.

**LPIC-2** — serviços de rede, firewall, proxy, email, DNS, segurança avançada.

---

# Outras Certificações Relevantes

**Ubuntu Certified Professional** (Canonical)
- Ubuntu Server e serviços Canonical; exame online prático

**CompTIA Linux+**
- Administração geral, scripting, segurança; válida 3 anos

**Red Hat RHCSA / RHCE**
- Muito valorizadas em enterprise; exames 100% práticos

---

# Comparativo Rápido

| Certificação | Nível | Independente de distro |
|-------------|-------|------------------------|
| LPI Linux Essentials | Iniciante | Sim |
| LPIC-1 / LPIC-2 | Intermédio / Avançado | Sim |
| CompTIA Linux+ | Intermédio | Sim |
| Ubuntu Certified Professional | Intermédio | Ubuntu |
| RHCSA / RHCE | Intermédio / Avançado | RHEL |

---

# Documentação Oficial (1/2)

**Ubuntu Server** — `ubuntu.com/server/docs`  
Instalação, Samba, email, web, segurança, cloud-init.

**Debian** — `debian.org/doc`  
Reference Manual; mais técnico que a doc Ubuntu.

**Samba** — `wiki.samba.org`  
Samba AD, partilhas, GPOs, exemplos de `smb.conf`.

---

# Documentação Oficial (2/2)

**Arch Wiki** — `wiki.archlinux.org`  
Referência excelente; aplica-se a qualquer distro.

Postfix, Nginx, OpenLDAP, WireGuard — artigos muito detalhados.

> Instalar: doc oficial. **Perceber:** Arch Wiki.

---

# Recursos Online — Fóruns

- `serverfault.com` — sysadmins (Stack Exchange)
- `stackoverflow.com` — scripting e código
- `reddit.com/r/sysadmin`, `r/linux`, `r/debian`, `r/ubuntu`

---

# Recursos Online — Aprender

**Gratuitos:** `linuxjourney.com` · `overthewire.org` · `cmdchallenge.com` · LearnLinuxTV (YouTube)

**Pagos (boa relação qualidade/preço):** Linux Foundation (LFS101, LFS201) · A Cloud Guru / Pluralsight · CBT Nuggets

---

# Comunidade Portuguesa

**linuxtech** (`linuxtech.pt`)— promover o uso do linux e de ferramentas gratuitas, dedicado ao ensino e partilha de informação.

**Ubuntu Portugal** (`ubuntu-pt.org`) — eventos, divulgação, comunicação

**ANSOL** (`ansol.org`) ·  — associativismo.

> Comunidade pequena mas activa — as perguntas têm resposta.

---

# Suporte Profissional

**Canonical** — Ubuntu Pro / Advantage  
Patches ESM, Livepatch; gratuito até 5 máquinas (uso pessoal/PME) — `ubuntu.com/pro`

**Red Hat / IBM** — consultoria enterprise, SLAs definidos (custo mais alto)

**Portugal** — PMEs de consultoria Linux; referências em linuxpt.net e Ubuntu PT

**Stack Overflow / Server Fault** — comunitário; muitas vezes mais rápido que suporte pago para casos concretos

---

# Roteiro — Níveis 0 e 1

**0 → 1 (0–3 meses)**  
Ubuntu Desktop ou WSL · `linuxjourney.com` · VM com Ubuntu Server

---

# Roteiro — Níveis 2 e Profissional

**1 → 2 (3–12 meses)**  
Lab: DNS, LDAP, Samba, email · preparar **Linux Essentials** ou **LPIC-1** · Ansible para automatizar

**2 → profissional (1–2 anos)**  
**LPIC-2** ou **RHCSA** · contribuir (docs, fóruns) · **infra real** — não há substituto

> O Linux aprende-se **fazendo**. Um lab com várias VMs vale mais que só teoria.
