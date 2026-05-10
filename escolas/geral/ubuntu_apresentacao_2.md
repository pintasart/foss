---
marp: true
theme: default
paginate: true
backgroundColor: #1a1a2e
color: #e0e0e0
style: |
  section {
    font-family: 'Ubuntu', 'Segoe UI', sans-serif;
    background-color: #1a1a2e;
    color: #e0e0e0;
    padding: 26px 42px 30px 42px;
    box-sizing: border-box;
    overflow: hidden;
  }
  section > *:first-child {
    margin-top: 0;
  }
  p {
    margin: 0.35em 0;
    line-height: 1.38;
    font-size: 0.94em;
  }
  h1 {
    color: #E95420;
    font-size: 1.62em;
    border-bottom: 3px solid #E95420;
    padding-bottom: 6px;
    margin: 0 0 0.35em 0;
    line-height: 1.15;
  }
  h2 {
    color: #f0a500;
    font-size: 1.18em;
    line-height: 1.22;
    margin: 0.35em 0 0.28em 0;
  }
  h3 {
    color: #77216F;
    background: #f0a500;
    display: inline-block;
    padding: 3px 11px;
    border-radius: 18px;
    font-size: 0.88em;
    margin: 0.25em 0;
    line-height: 1.25;
  }
  strong {
    color: #E95420;
  }
  em {
    color: #f0a500;
  }
  ul {
    margin: 0.35em 0;
    padding-left: 1.15em;
  }
  ul li {
    margin-bottom: 5px;
    font-size: 0.9em;
    line-height: 1.34;
  }
  ul ul {
    margin: 0.25em 0;
    padding-left: 1em;
  }
  ul ul li {
    margin-bottom: 3px;
    font-size: 0.94em;
    line-height: 1.32;
  }
  blockquote {
    border-left: 5px solid #E95420;
    background: #16213e;
    padding: 8px 14px;
    border-radius: 0 10px 10px 0;
    font-style: italic;
    color: #f0a500;
    font-size: 0.88em;
    line-height: 1.38;
    margin: 0.45em 0;
  }
  table {
    border-collapse: collapse;
    width: 100%;
    font-size: 0.78em;
    line-height: 1.3;
  }
  th {
    background: #E95420;
    color: white;
    padding: 6px 8px;
  }
  td {
    background: #16213e;
    padding: 5px 8px;
    border: 1px solid #333;
  }
  .columns {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 14px 20px;
    font-size: 0.92em;
    line-height: 1.35;
  }
  section.title-slide {
    background: linear-gradient(135deg, #1a1a2e 0%, #16213e 50%, #0f3460 100%);
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    text-align: center;
  }
  section.title-slide h1 {
    font-size: 3em;
    border: none;
  }
  section.cover {
    background: linear-gradient(135deg, #E95420 0%, #77216F 100%);
    color: white;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    text-align: center;
  }
  section.cover h1 {
    color: white;
    border-color: white;
    font-size: 3em;
    line-height: 1.08;
  }
  section.cover h2 {
    color: rgba(255,255,255,0.9);
    font-size: 1.15em;
    line-height: 1.25;
  }
  .badge {
    display: inline-block;
    background: #E95420;
    color: white;
    border-radius: 20px;
    padding: 4px 16px;
    font-size: 0.85em;
    margin: 4px;
  }
  .variant-box {
    background: #16213e;
    border: 2px solid #E95420;
    border-radius: 12px;
    padding: 16px;
    margin: 8px;
    text-align: center;
  }
  /* Slide «Para quem é o Ubuntu?» — caber em 16:9 sem overflow */
  section.slide-quem {
    padding: 18px 36px 22px 36px;
    box-sizing: border-box;
    overflow: hidden;
    font-size: 0.9em;
  }
  section.slide-quem h1 {
    font-size: 1.38em;
    padding-bottom: 3px;
    margin: 0 0 0.28em 0;
    line-height: 1.1;
  }
  section.slide-quem h2 {
    font-size: 0.94em;
    margin: 0.32em 0 0.06em 0;
    line-height: 1.16;
  }
  section.slide-quem p {
    margin: 0 0 0.22em 0;
    font-size: 0.85em;
    line-height: 1.26;
  }
  section.slide-quem .quem-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    column-gap: 22px;
    row-gap: 8px;
    margin-top: 4px;
    align-items: start;
  }
  section.slide-quem .quem-cell h2 {
    margin: 0 0 0.2em 0;
  }
  section.slide-quem .quem-cell p:last-child {
    margin-bottom: 0;
  }
---

<!-- TODO: FIX corrigir o tamanho da letra -->

<!-- _class: cover -->

# 🐧 Ubuntu
## O Sistema Operativo para todas as pessoas. 

### Uma aventura pelo mundo Linux

---

# O que é o Ubuntu? 🤔

> *"Ubuntu"* vem do conceito africano **"Sou o que sou graças ao que somos todos"** — filosofia de comunidade e partilha.


É um **sistema operativo gratuito** — como o Windows ou o macOS — mas com superpoderes:

- 🆓 **Completamente gratuito** — para sempre!
- 🔒 **Seguro** — vírus? Raramente um problema
- ⚡ **Rápido** — mesmo em computadores antigos
- 🌍 **Usado por milhões** em todo o mundo
- 🛠️ **Personalizável** — fazes dele o que quiseres

---

# Windows vs. macOS vs. Ubuntu  

| Característica | Windows | macOS | Ubuntu |
|---|---|---|---|
| 💶 Preço | ~150€ | Incluído no Mac | **Grátis!** |
| 🔒 Segurança | Média | Alta | **Muito Alta** |
| 🦠 Vírus | Frequentes | Raros | **Raríssimos** |
| ⚡ Velocidade | Lento com o tempo | Bom | **Sempre Rápido** |
| 🎮 Jogos | Excelente | Médio | Bom e Melhorando |
| 🔧 Personalização | Limitada | Muito Limitada | **Total!** |

---

<!-- _class: slide-quem -->

# Para quem é o Ubuntu?

<div class="quem-grid">

<div class="quem-cell">
<h2>👨‍💼 Para o Trabalhador do Dia-a-Dia</h2>
<p>Navegar na internet, emails, documentos, videoconferências — tudo funciona!</p>
</div>

<div class="quem-cell">
<h2>👩‍🎓 Para o Estudante</h2>
<p>LibreOffice, ferramentas de programação, todas as aplicações que precisas.</p>
</div>

<div class="quem-cell">
<h2>🎨 Para o Criativo</h2>
<p>Edição de fotos, vídeo, design gráfico — ferramentas profissionais gratuitas.</p>
</div>

<div class="quem-cell">
<h2>👴 Para o Avô ou Avó</h2>
<p>Interface simples, seguro, sem vírus, sem atualizações forçadas na hora errada!</p>
</div>

</div>

---

<!-- _backgroundColor: #16213e -->

# 🌈 As Variantes do Ubuntu
## *"Flavours"* — Para cada gosto, um sabor!

<br>

> O Ubuntu existe em várias versões — cada uma com um **ambiente visual diferente**, mas todas com a mesma base sólida e fiável. É como escolher a decoração da tua casa!

<br>

### As principais variantes:

**Ubuntu** · **Kubuntu** · **Xubuntu** · **Lubuntu** · **Ubuntu MATE** · **Ubuntu Budgie** · **Ubuntu Studio** · **Ubuntu Kylin**

---

# 🟠 Ubuntu (GNOME) — O Original

![bg right:45% contain](https://upload.wikimedia.org/wikipedia/commons/a/ad/Ubuntu_24.04_LTS_default_desktop_-_English.png)

## O mais popular e polido

- Interface **GNOME** — moderna e elegante
- **Ideal para:** utilizadores que querem algo "que funcione"
- Barra lateral com as tuas apps favoritas
- Integração perfeita com Google, calendário, emails
- Busca inteligente no ecrã inicial
- Gestos com o trackpad super intuitivos

### ✅ Recomendado para iniciantes!

---

# 🔵 Kubuntu — A Beleza do KDE

<!-- TODO: FIX corrigir links das imagens -->
![bg right:45% contain](https://upload.wikimedia.org/wikipedia/commons/1/1b/Kubuntu_23.04_English.png)

## Para quem quer o máximo de personalização

- Interface **KDE Plasma** — a mais bonita e configurável
- **Parece-se mais** com o Windows (barra em baixo!)
- Ideal para utilizadores que vêm do Windows
- Personalização **infinita** — cores, temas, widgets
- Muito eficiente mesmo com personalizações
- Excelente gestor de ficheiros (Dolphin)

### 🎨 Para os perfeccionistas visuais!

---

# 🐭 Xubuntu — Leveza com Estilo

![bg right:45% contain](https://upload.wikimedia.org/wikipedia/commons/a/a7/Xubuntu_23.04_Desktop_English.png)

## O equilíbrio perfeito

- Interface **XFCE** — leve mas completa
- **Ideal para:** computadores com 4-8 anos
- Consome pouquíssima memória RAM
- Visual clássico e familiar
- Altamente configurável
- Muito estável — raramente trava!

### ⚖️ O melhor equilíbrio desempenho/funcionalidade!

---

# 🪶 Lubuntu — Velocidade Máxima

![bg right:45% contain](https://upload.wikimedia.org/wikipedia/commons/3/32/Lubuntu_23.10_default_desktop_English.jpg)

## Ressuscita computadores antigos!

- Interface **LXQt** — a mais leve de todas
- **Ideal para:** computadores com 8+ anos ou 1-2GB de RAM
- Inicia em segundos!
- Perfeito para netbooks e portáteis antigos
- Consome 300-400MB de RAM (o Windows usa 2-4GB!)
- Toda a funcionalidade essencial presente

### 🚀 Dá nova vida ao teu computador antigo!

---

# 🍃 Ubuntu MATE — Clássico Moderno

![bg right:45% contain](https://upload.wikimedia.org/wikipedia/commons/3/3a/Ubuntu_MATE_22.04_LTS.png)

## A nostalgia que ainda funciona perfeitamente

- Interface **MATE** — clássica e familiar
- **Ideal para:** quem prefere o layout tradicional
- Muito leve e rápido
- Excelente para o Raspberry Pi!
- Painéis configuráveis ao gosto
- Comunidade muito ativa e simpática

### 🕐 O estilo clássico que nunca passa de moda!

---

# 🪁 Ubuntu Budgie — Elegância Moderna

![bg right:45% contain](https://upload.wikimedia.org/wikipedia/commons/3/3a/Ubuntu_Budgie_23.04_default_desktop_-_English.png)

## Sofisticação visual ao máximo

- Interface **Budgie** — elegante e minimalista
- Inspirado no ChromeOS e macOS
- Painéis inteligentes e widgets úteis
- **Ideal para:** utilizadores modernos e minimalistas
- Animações suaves e agradáveis
- Notificações inteligentes no painel lateral

### ✨ Para quem valoriza a estética e a simplicidade!

---

# 🎵 Ubuntu Studio — Para Criativos

![bg right:45% contain](https://upload.wikimedia.org/wikipedia/commons/0/08/Ubuntu_Studio_22.04_Desktop_en.png)

## A estação de trabalho criativa completa

- Baseado no **KDE Plasma** com kernel de baixa latência
- Vem com centenas de aplicações criativas pré-instaladas:
  - 🎵 **Música:** Ardour, LMMS, Audacity
  - 🎨 **Design:** GIMP, Inkscape, Krita
  - 📹 **Vídeo:** Kdenlive, Blender
  - 📷 **Fotografia:** Darktable, RawTherapee

### 🎬 O estúdio criativo na tua mesa!

---

<!-- _backgroundColor: #16213e -->

# 🛠️ O que posso fazer com o Ubuntu?

<br>

## Tudo o que fazes agora... e mais!

---

# 🌐 Navegar na Internet

![bg right:50% contain](https://upload.wikimedia.org/wikipedia/commons/b/bf/Ubuntu_24.10_Firefox_131.0.2_-_English.png)

## Firefox, Chrome, Brave... todos disponíveis!

- ✅ YouTube, Netflix, Spotify
- ✅ Gmail, Outlook, webmail
- ✅ Redes sociais (Instagram, Facebook, etc.)
- ✅ Google Meet, Zoom, Teams
- ✅ Banco online, finanças, NISS...

> Tudo o que funciona no browser funciona no Ubuntu!

---

# 📄 Trabalhar com Documentos

## LibreOffice — O Office gratuito e completo

<div class="columns">

**📝 Writer**
O teu Word gratuito. Compatível com .docx, perfeito para cartas, relatórios e trabalhos.

**📊 Calc**
O teu Excel gratuito. Tabelas, gráficos, fórmulas — tudo que precisas.

**📽️ Impress**
O teu PowerPoint gratuito. Apresentações profissionais sem pagar nada.

**📐 Draw**
Diagramas, fluxogramas, esquemas técnicos — uma maravilha!

</div>

> Abre e guarda ficheiros do Microsoft Office sem problema!

---

# 🎨 Criatividade sem Limites

## Ferramentas profissionais, preço zero!

| Ferramenta | Para quê? | Equivalente pago |
|---|---|---|
| **GIMP** | Edição de fotos | Photoshop (~300€/ano) |
| **Inkscape** | Design vetorial | Illustrator (~300€/ano) |
| **Krita** | Pintura digital | Procreate |
| **Blender** | 3D e animação | Maya (~2000€/ano!) |
| **Kdenlive** | Edição de vídeo | Premiere (~300€/ano) |
| **Audacity** | Edição de áudio | Adobe Audition |

### 💰 Poupas centenas de euros por ano!

---

# 🎮 Jogos no Ubuntu!

## Steam + Proton = Magia! ✨

- A **Steam** tem versão oficial para Linux
- **Proton** permite jogar jogos Windows no Linux
- Mais de **20.000 jogos** compatíveis!
- **Counter-Strike, Cyberpunk 2077, Elden Ring** funcionam!

![bg right:40% contain](https://upload.wikimedia.org/wikipedia/commons/8/83/Steam_icon_logo.svg)

> O gaming no Linux nunca esteve tão bom — e só melhora!

---

# 📱 Aplicações do Dia-a-Dia

## Ubuntu Software Center — A tua loja de apps!

- **Telegram, Signal, WhatsApp** (via browser/web)
- **Spotify** — versão oficial!
- **Discord** — funciona perfeitamente
- **Zoom, Teams, Meet** — videoconferência sem problemas
- **VLC** — reproduz qualquer vídeo ou música
- **Thunderbird** — email como o Outlook

> Instala apps com 1 clique — como no telemóvel!

---

<!-- _backgroundColor: #0f3460 -->

# 🔒 Segurança & Privacidade

## Porque é que o Ubuntu é mais seguro?

<br>

**1. 🏗️ Arquitetura segura por design**
Utilizadores normais não têm acesso total ao sistema — vírus não conseguem instalar-se sozinhos.

**2. 🔄 Atualizações frequentes e gratuitas**
Vulnerabilidades corrigidas rapidamente, sem custo.

**3. 🎯 Menos alvo para hackers**
A maioria do malware é feita para Windows.

**4. 👁️ Código aberto = Transparente**
Qualquer pessoa pode verificar o código — sem backdoors escondidas!

---

# 📥 Como Instalar o Ubuntu?

## É mais fácil do que parece!

**Passo 1:** Descarrega o Ubuntu em **ubuntu.com** (grátis!)

**Passo 2:** Coloca numa pen USB (usa o Balena Etcher)

**Passo 3:** Reinicia o computador a partir da pen

**Passo 4:** Experimenta sem instalar nada — o Ubuntu funciona direto da pen!

**Passo 5:** Se gostares, clica em "Instalar Ubuntu" e segue o assistente

<br>

> 💡 Podes instalar **ao lado do Windows** — escolhes qual arrancar!

---

# 🆕 Ubuntu LTS — Estabilidade Garantida

## O que significa LTS?

**LTS = Long Term Support (Suporte de Longo Prazo)**

- Versão lançada **de 2 em 2 anos** (ex: 22.04, 24.04)
- **5 anos de suporte** de segurança garantidos
- Ideal para uso diário — estável e testado
- Versão atual: **Ubuntu 24.04 LTS "Noble Numbat"**

<br>

> 🐾 Cada versão tem um nome criativo: animal + adjetivo, em ordem alfabética!
> *Focal Fossa → Groovy Gorilla → Hirsute Hippo → Impish Indri → Jammy Jellyfish → Kinetic Kudu → Lunar Lobster → Mantic Minotaur → Noble Numbat*

---

# 🌍 Comunidade & Suporte

## Nunca estás sozinho!

- **📖 Documentação oficial** excelente em português
- **💬 Fóruns** com milhões de utilizadores ativos
- **🎥 YouTube** cheio de tutoriais em português
- **🤝 Grupos locais** de utilizadores Linux em Portugal
- **🤖 IA** (ChatGPT, Claude) sabem muito de Ubuntu!

<br>

> A comunidade Ubuntu é conhecida por ser **extremamente acolhedora** — não há perguntas estúpidas!

---

# 🎯 Qual Variante Escolher?

| Situação | Variante Recomendada |Interface | Recursos |
|---|---|---|---|
| 🆕 Primeiro contacto com Linux | **Ubuntu** |GNOME |  🟡🟡🟡 |
| 💻 Vens do Windows | **Kubuntu** |KDE Plasma |  🟡🟡🟡 |
| 🖥️ Computador antigo (4-8 anos) | **Xubuntu** |XFCE |  🟡🟡 |
| 🦴 Computador muito antigo | **Lubuntu** |LXQt |  🟡 |
| 🎵 Criação de conteúdo | **Ubuntu Studio** |KDE |  🟡🟡🟡 |
| 😊 Visual clássico e simples | **Ubuntu MATE** |MATE | 🟡🟡 |
| ✨ Elegância e minimalismo | **Ubuntu Budgie** |Budgie | 🟡🟡 |

---

<!-- _backgroundColor: #16213e -->

# 💡 Mitos sobre o Linux

<br>

❌ **"Linux é só para programadores"**
✅ Hoje é tão simples como Windows ou macOS!

❌ **"Nada funciona no Linux"**
✅ 99% das tarefas do dia-a-dia funcionam perfeitamente.

❌ **"Vou perder os meus ficheiros"**
✅ Podes experimentar sem instalar nada, e fazer backup antes.

❌ **"É complicado de instalar"**
✅ O assistente de instalação é mais fácil que o Windows!

❌ **"Não há suporte se tiver problemas"**
✅ A comunidade responde em horas, não dias!

---

# 🚀 Por Onde Começar?

## O teu plano de ação em 3 passos simples:

<br>

### 1️⃣ Esta semana
Vai a **ubuntu.com** e descarrega o Ubuntu. É grátis!

### 2️⃣ Este fim de semana
Cria uma pen USB bootável e experimenta sem instalar. Explora à vontade!

### 3️⃣ Quando estiveres pronto
Instala ao lado do Windows. Testa durante um mês. Não há pressa!

<br>

> **💬 "A única forma de aprender é experimentar!"**

---

<!-- _class: cover -->

# 🐧 Obrigado!

## Bem-vindo ao mundo Ubuntu

<br>

### 🌐 Recursos Úteis

**ubuntu.com** — Download oficial
**ubuntuforums.org** — Fórum da comunidade
**askubuntu.com** — Perguntas e respostas
**wiki.ubuntu.com/pt** — Wiki em português

<br>

*Alguma dúvida? A comunidade está sempre pronta para ajudar!*

