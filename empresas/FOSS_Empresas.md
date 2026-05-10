---
marp: true
theme: default
paginate: true
style: |
  /* ── Paleta ──────────────────────────────────────────── */
  :root {
    --azul-fundo:    #E8F4F8;
    --azul-titulo:   #0D4A6B;
    --azul-medio:    #1C7293;
    --verde-agua:    #00A896;
    --verde-claro:   #E0F5F3;
    --cinza-suave:   #4A6572;
    --cinza-claro:   #F0F8FA;
    --branco:        #FFFFFF;
    --texto:         #1A2E3C;
  }

  section {
    background: var(--azul-fundo);
    color: var(--texto);
    font-family: 'Calibri', 'Segoe UI', Arial, sans-serif;
    font-size: 22px;
    padding: 30px 44px;
  }

  section::before {
    content: '';
    display: block;
    position: absolute;
    top: 0; left: 0; right: 0;
    height: 6px;
    background: var(--verde-agua);
  }

  h1 {
    font-size: 2em;
    color: var(--azul-titulo);
    margin-bottom: 0.1em;
    font-weight: 700;
  }

  h2 {
    font-size: 1.35em;
    color: var(--azul-medio);
    border-left: 4px solid var(--verde-agua);
    padding-left: 0.5em;
    margin-top: 0.1em;
    margin-bottom: 0.2em;
    font-style: italic;
    font-weight: 400;
  }

  h3 {
    font-size: 1.05em;
    color: var(--verde-agua);
    font-weight: 700;
    margin-bottom: 0.1em;
    margin-top: 0.4em;
  }

  ul { list-style: none; padding-left: 0; }
  ul li::before { content: '▸ '; color: var(--verde-agua); font-weight: bold; }
  ul li { margin-bottom: 0.25em; line-height: 1.4; }
  ol li { margin-bottom: 0.25em; line-height: 1.4; }

  blockquote {
    border-left: 4px solid var(--verde-agua);
    background: var(--verde-claro);
    color: var(--azul-titulo);
    padding: 0.4em 0.8em;
    margin: 0.4em 0;
    border-radius: 0 6px 6px 0;
    font-style: italic;
  }

  table { width: 100%; border-collapse: collapse; font-size: 0.95em; margin-top: 0.4em; }
  th { background: var(--azul-titulo); color: var(--branco); padding: 0.35em 0.6em; text-align: left; font-weight: 600; }
  td { padding: 0.3em 0.6em; border-bottom: 1px solid #C8E0EA; }
  tr:nth-child(even) td { background: var(--cinza-claro); }

  code { background: var(--verde-claro); color: var(--azul-titulo); padding: 0.1em 0.35em; border-radius: 3px; font-size: 0.9em; }

  section::after { color: var(--cinza-suave); font-size: 0.75em; }

  section.capa {
    background: var(--azul-titulo);
    color: var(--branco);
    display: flex; flex-direction: column; justify-content: center;
  }
  section.capa h1 { color: var(--branco); font-size: 2.6em; line-height: 1.15; margin-bottom: 0.2em; }
  section.capa h2 { color: var(--verde-agua); border-left: 4px solid var(--verde-agua); font-size: 1.1em; font-style: italic; }
  section.capa p { color: #A8C8D8; font-size: 0.9em; margin-top: 0.5em; }
  section.capa strong { color: var(--branco); }

  section.seccao {
    background: var(--azul-medio);
    color: var(--branco);
    display: flex; flex-direction: column; justify-content: center;
  }
  section.seccao h1 { color: var(--verde-agua); font-size: 3em; font-weight: 800; margin: 0; }
  section.seccao h2 { color: var(--branco); border-left: 4px solid var(--verde-agua); font-size: 1.5em; font-style: normal; font-weight: 600; margin-top: 0.2em; }
  section.seccao p { color: #A8C8D8; font-style: italic; margin-top: 1em; }

  section.fecho {
    background: var(--azul-titulo);
    color: var(--branco);
    text-align: center;
    display: flex; flex-direction: column; justify-content: center;
  }
  section.fecho h1 { color: var(--branco); font-size: 1.8em; }
  section.fecho h2 { color: var(--verde-agua); border: none; padding: 0; font-size: 1.8em; font-style: normal; font-weight: 700; }
  section.fecho blockquote { background: transparent; border-left: none; color: #A8C8D8; font-size: 0.95em; }
  section.fecho p { color: #A8C8D8; font-size: 0.88em; }
  section.fecho strong { color: var(--branco); font-size: 1.2em; }

  .cols3 {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
    gap: 0.8em;
    margin-top: 0.4em;
  }
  .cols3 .col {
    background: var(--branco);
    border-radius: 6px;
    padding: 0.6em 0.8em;
    border-top: 3px solid var(--verde-agua);
  }

  .grid2x2 {
    display: grid;
    grid-template-columns: 1fr 1fr;
    grid-template-rows: 1fr 1fr;
    gap: 0.45em;
    margin-top: 0.2em;
  }
  .grid2x2 .cell {
    background: var(--branco);
    border-radius: 6px;
    padding: 0.3em 0.7em;
    border-top: 3px solid var(--verde-agua);
  }
  .grid2x2 .cell h3 { margin-top: 0.15em; margin-bottom: 0.1em; }
  .grid2x2 .cell ul li { margin-bottom: 0.15em; line-height: 1.3; }

  .cols2 {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 0.8em;
    margin-top: 0.4em;
  }

  .fecho-quotes {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 0.6em;
    margin-top: 0.8em;
    text-align: left;
  }
  .fecho-quotes blockquote {
    background: transparent;
    border-left: 2px solid var(--verde-agua);
    color: #A8C8D8;
    font-size: 0.78em;
    font-style: italic;
    padding: 0.3em 0.7em;
    margin: 0;
  }

  .frases2x2 {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 0.8em;
    margin-top: 0.4em;
  }
  .frases2x2 blockquote {
    background: rgba(0, 168, 150, 0.12);
    border: 1px solid var(--verde-agua);
    border-radius: 8px;
    color: var(--branco);
    font-size: 1em;
    font-style: italic;
    line-height: 1.4;
    padding: 0.6em 0.8em;
    margin: 0;
    text-align: center;
  }

  .tabela-compacta table { font-size: 0.78em; margin-top: 0.2em; }
  .tabela-compacta th { padding: 0.25em 0.5em; }
  .tabela-compacta td { padding: 0.18em 0.5em; }
---

<!-- _class: capa -->

# Free and Open Source Software para Empresas

## Uma alternativa viável e estratégica

**[Nome apresentador]**

Oficina de Democracia e Ecologia Tecnológicas · União Setubalense

<!--
NOTAS DO ORADOR — SLIDE DE CAPA

Comece por situar o público no tema sem usar jargão técnico.

Sugestão de abertura:
"Quem aqui usa o telemóvel? Quem usa o Gmail, o Google Maps, ou o YouTube?
Pois bem — todos esses serviços funcionam sobre software livre. Linux, Python,
Kubernetes, Android. O open source não é uma curiosidade de programadores.
É a fundação invisível de quase tudo o que usamos digitalmente."

Nota de enquadramento:
O título usa deliberadamente "Free and Open Source" — não apenas "open source".
O "Free" não significa grátis: significa liberdade. Liberdade de usar, estudar,
modificar e redistribuir. É uma distinção filosófica importante para este público.

Tempo estimado deste slide: 1–2 minutos.
-->

---

# Quem Sou

- [Fazer breve descrição 0].
- [Fazer breve descrição 1].
- [Fazer breve descrição 2].


> *[identidade internet], 🌐 [página web]*

<!--
NOTAS DO ORADOR — QUEM SOU

Seja breve — o público quer ouvir o tema, não uma biografia.
Dois ou três minutos no máximo.

Pontos a personalizar:
- Mencione um projecto concreto em que usou FOSS (um servidor, uma ferramenta
  que construiu, uma comunidade de que faz parte).
- Se tiver uma história de "primeira vez que usei Linux" ou "primeira
  vez que contribuí para um projecto open source", partilhe-a em 30 segundos.
  Cria empatia e credibilidade em simultâneo.
- Termine com uma frase de ligação ao tema:
  "Estou aqui porque acredito que o software livre é uma atitude altruísta e de  generosidade."

Tempo estimado deste slide: 2–3 minutos.
-->

---

# Porquê falar de FOSS hoje?


| Dimensão | Factos |
|---|---|
| **Adoção global** | Mais de 90% das empresas Fortune 500 usam software livre |
| **Crescimento** | O mercado FOSS cresce entre 16% e 17% ao ano (CAGR 2025–2033) |
| **Impacto económico UE** | 65 000–95 000 M€ de impacto com investimento de apenas 1 000 M€ |
| **Soberania digital** | Independência de gigantes tecnológicas é uma escolha estratégica, não apenas técnica |
| **Democracia** | A infraestrutura digital molda o espaço público — quem a controla tem poder |


<!--
NOTAS DO ORADOR — PORQUÊ FALAR DE FOSS HOJE?

FONTES DOS DADOS:
- "90% das Fortune 500": NBER Working Paper 31668 (Conti et al., 2023);
  confirmado por BCG e EPAM (que citam 99% em estudos mais recentes).
  Use "mais de 90%" — é o valor mais conservador e verificável.
  Fonte: https://www.nber.org/papers/w31668
- "Crescimento 16–17% ao ano": múltiplos relatórios de mercado (IMARC Group,
  Market Research Future, The Business Research Company), todos convergem
  entre 15% e 18% da Taxa de Crescimento Anual Composta(CAGR) para 2025–2033. Valor seguro: "entre 16% e 17%".
- "€65–95 mil milhões": estudo da Comissão Europeia, conduzido pelo
  Fraunhofer ISI e OpenForum Europe, publicado em Setembro de 2021.
  Investimento de €1 mil milhão gerou este retorno estimado.
  Fonte oficial: https://digital-strategy.ec.europa.eu/en/news/commission-publishes-study-impact-open-source-european-economy

Como explorar estes números em palco:
- Sobre os 90%: "Não estamos a falar de startups na garagem. Estamos a falar
  das maiores empresas do mundo — e a pergunta é porque é que elas usam FOSS
  e muitas PMEs portuguesas ainda não o fazem."
- Sobre o crescimento: "Não é uma moda. É uma tendência estrutural com
  crescimento consistente de dois dígitos há mais de uma década."
- Sobre o estudo da UE: "Para contextualizar: o valor económico do software
  livre na UE é equivalente ao transporte aéreo e marítimo combinados.
  Não é anedótico — é infraestrutura económica."

Tempo estimado deste slide: 4–5 minutos.
-->

---

<!-- _class: seccao -->

# 1

## A Diversidade e Evolução do FOSS nas Empresas

Do servidor ao telemóvel, do ERP à IA — o software livre está em todo o lado.

<!--
NOTAS DO ORADOR — SLIDE DE SECÇÃO 1

Slide de transição. Use-o para criar expectativa.

Sugestão de frase de transição:
"Quando digo que o FOSS está em todo o lado nas empresas, não é retórica.
Vou mostrar-vos o ecossistema — da contratação de pessoal à inteligência artificial."

Tempo estimado deste slide: 30 segundos.
-->

---

# Amplitude de Soluções FOSS

## O ecossistema é vasto e maduro

| Área | Soluções FOSS |
|---|---|
| **Gestão de Pessoal (RH)** | OrangeHRM · Open HRMS · Odoo HR |
| **Logística e Supply Chain** | Odoo · OpenBoxes · Dolibarr |
| **Gestão Financeira** | GNUcash · Odoo Finance · Akaunting |
| **Operações e Produção** | Odoo MRP · ERPNext · Dolibarr |
| **ERP · CRM · Intranet** | Odoo · ERPNext · SuiteCRM · Nextcloud |
| **DevOps · Data Science · IA** | GitLab · Jupyter · TensorFlow · MLflow · Hugging Face |
| **Segurança** | Wazuh · ClamAV · Bitwarden (self-hosted) |

> *Estes são apenas exemplos. O ecossistema inclui milhares de projectos activos e mantidos por comunidades globais.*

<!--
NOTAS DO ORADOR — AMPLITUDE DE SOLUÇÕES FOSS

O objectivo deste slide é desfazer o mito de que o FOSS é só para
programadores ou para servidores. Mostre a amplitude com exemplos concretos.

Por área — o que dizer:
- RH: "O OrangeHRM é usado por mais de 5 milhões de utilizadores em todo o mundo.
  Tem módulos de recrutamento, avaliação de desempenho e gestão de ausências."
- Logística: "O Odoo tem módulos de armazém, compras e cadeia de fornecimento
  usados por PMEs em todo o mundo. Dolibarr é especialmente popular em França
  e em países lusófonos."
- Financeira: "O GNUcash existe desde 1998 e é usado por pequenas empresas
  e organizações sem fins lucrativos como alternativa robusta ao Excel ou ao Sage."
- ERP/CRM: "O Odoo é provavelmente o caso de sucesso mais relevante —
  nasceu em Bélgica, é open source na sua versão Community, e tem uma versão
  Enterprise com suporte pago. Usado por mais de 12 milhões de utilizadores."
- IA e Data Science: "Tudo o que ouvem sobre inteligência artificial — GPT,
  modelos de linguagem, machine learning — é construído sobre Python, TensorFlow,
  PyTorch, Jupyter. Todo software livre."

Nota importante:
Não é necessário conhecer todos estes produtos em detalhe. Se alguém perguntar
por um específico, seja honesto: "Não sou especialista neste, mas posso
reencaminhar para a documentação oficial."

Tempo estimado deste slide: 4–5 minutos.
-->

---

# Da Startup à Empresa Consolidada

## O FOSS acompanha todas as fases de crescimento

<div class="cols3">
<div class="col">

### Startup
#### Custos mínimos, velocidade máxima.
- Infraestrutura: Linux + Docker + PostgreSQL
- CI/CD: GitLab CE · Comunicação: Matrix / Element
- Produtividade: Nextcloud + LibreOffice

</div>
<div class="col">

### Scale-up
#### Processos a formalizar.
- ERP: Odoo Community ou ERPNext · CRM: SuiteCRM
- Analytics: Metabase · Monitorização: Prometheus + Grafana

</div>
<div class="col">

### Enterprise
#### Suporte profissional disponível.
- Red Hat Enterprise Linux · SUSE · Canonical Ubuntu Pro
- Segurança: OpenSCAP · Wazuh SIEM
- Big Data: Apache Spark · Airflow · IA/ML: MLflow · Hugging Face

</div>
</div>

<!--
NOTAS DO ORADOR — DA STARTUP À EMPRESA CONSOLIDADA

O argumento central deste slide:
O FOSS não é apenas para quem não tem dinheiro para software pago.
É a escolha estratégica de empresas em todas as fases — incluindo as maiores do mundo. Google, Meta, LinkedIn, Netflix — toda a sua infraestrutura crítica corre em software livre.

Por fase — o que enfatizar:
- Startup: "Uma startup pode arrancar com infraestrutura de nível profissional   com custo de licenças zero. O que paga é o servidor — e muitas vezes nem isso,   com créditos cloud gratuitos do AWS, GCP ou Azure."
- Scale-up: "Quando os processos crescem, o Odoo ou o ERPNext entram como   ERP completo. A versão Community é gratuita; a Enterprise tem custo mas   ainda assim inferior às alternativas proprietárias como SAP ou Microsoft Dynamics."
- Enterprise: "Red Hat foi comprada pela IBM por 34 mil milhões de dólares em 2019.
  É software livre — e é um negócio de 34 mil milhões. Isso diz tudo sobre a   maturidade do modelo empresarial em torno do FOSS."

Fonte do dado Red Hat/IBM:
IBM anunciou a aquisição da Red Hat em Outubro de 2018 por $34 mil milhões, concluída em Julho de 2019. Fonte: IBM press release, Outubro 2018.

Tempo estimado deste slide: 3–4 minutos.
-->

---

<!-- _class: seccao -->

# 2

## O Verdadeiro Custo do FOSS

*"Gratuito não significa sem custo. Mas o ROI é real."*

<!--
NOTAS DO ORADOR — SLIDE DE SECÇÃO 2

Esta secção é crucial para a credibilidade da apresentação.
O público empresarial tem uma objecção imediata ao FOSS: "se é de graça,
alguma coisa há-de falhar." Antecipe essa objecção com honestidade.

Frase de transição sugerida:
"Vou ser completamente honesto convosco sobre os custos. Porque se vos dissesse
que o FOSS é gratuito e pronto, estaria a mentir — e isso não vos seria útil."

Tempo estimado deste slide: 30 segundos.
-->

---

# TCO — Total Cost of Ownership

## O que realmente se paga (e o que se poupa)

| Componente | Nível | Detalhe |
|---|---|---|
| **Aquisição** | `€0 – Baixo` | Licenças gratuitas; algumas edições Enterprise são pagas |
| **Implementação** | `Médio – Alto` | Setup, customização, migração de dados, integrações |
| **Manutenção** | `Recorrente` | Actualizações, patches, gestão de infra e equipa interna |
| **Suporte profissional** | `Opcional` | Red Hat, SUSE, Canonical, Odoo SA, Nextcloud GmbH |
| **Custo de migração** | `Pontual` | Formação, adaptação de processos, período de transição |
| **ROI esperado** | `Positivo` | Poupança em licenças + flexibilidade + sem vendor lock-in |

> **Conclusão:** O custo real do FOSS está na implementação e nas pessoas — não nas licenças. O TCO a médio prazo é frequentemente inferior ao software proprietário equivalente.

<!--
NOTAS DO ORADOR — TCO

O conceito de TCO (Custo Total de Propriedade) é o argumento mais importante
desta secção. Explique-o de forma simples antes de avançar na tabela.

Como explicar TCO em linguagem acessível:
"O TCO é a diferença entre o preço de compra de um carro e o que realmente
custa tê-lo durante 5 anos: combustível, seguros, manutenção, portagens.
Com software acontece o mesmo. O preço de licença é só a ponta do icebergue."

Dados de referência para contextualizar:
- Uma licença Microsoft 365 Business Standard custa cerca de €12,50/utilizador/mês
  (dados Microsoft, 2026). Para uma empresa de 50 pessoas: €7.500/ano — só em
  licenças de email e produtividade. Uma alternativa como Nextcloud + Collabora
  pode ser auto-gerida com custo de servidor de €50–100/mês.
- Um estudo IDC de 2024 documentou poupanças de 25–40% no custo total
  após migração para Linux em empresas enterprise.
  Fonte: IDC, "The Business Value of Red Hat Enterprise Linux", 2024.

Sobre suporte profissional:
"A existência de suporte empresarial pago não invalida a natureza livre do software.
Red Hat vende suporte, não o software. O código continua público e livre.
Este é um modelo de negócio sustentável que prova que FOSS e lucro são compatíveis."

Nota de honestidade para o orador:
Não minimize os custos de implementação. Uma migração de ERP mal gerida —
seja para software livre ou proprietário — pode ser cara e traumática.
O que muda é o destino do investimento: em FOSS, paga-se talento e tempo,
não dependência perpétua de licenças.

Tempo estimado deste slide: 5–6 minutos.
-->

---

<!-- _class: seccao -->

# 3

## Benefícios da Adoção de FOSS

*Técnicos · Económicos · Estratégicos · De Inovação*

<!--
NOTAS DO ORADOR — SLIDE DE SECÇÃO 3

Frase de transição sugerida:
"Já falámos do que custa. Agora falemos do que vale — e o valor vai muito
além do dinheiro."

Tempo estimado deste slide: 30 segundos.
-->

---

# Benefícios da Adoção FOSS

## Quatro dimensões de valor

<div class="grid2x2">
<div class="cell">

### Técnicos
- Código auditável e transparente — sem backdoors ou telemetria oculta.
- Personalização total; interoperabilidade e standards abertos.
- Stack moderno, actualizado por comunidades activas.

</div>
<div class="cell">

### Económicos
- Sem custos de licenciamento por utilizador ou por máquina.
- Sem vendor lock-in; escala sem custo adicional.
- Reafectação de budget para talento interno e inovação.

</div>
<div class="cell">

### Estratégicos
- Independência de fornecedores; soberania tecnológica.
- Conformidade com regulação europeia (GDPR, Cyber Resilience Act).
- Reputação de transparência e contribuição para os commons digitais.

</div>
<div class="cell">

### Inovação
- Acesso imediato à fronteira do estado da arte (IA, Data Science).
- Atracção de talento — programadores preferem ambientes FOSS.
- Comunidade global como parceiro de inovação permanente.

</div>
</div>

<!--
NOTAS DO ORADOR — BENEFÍCIOS

Este slide tem muito conteúdo. Não leia a lista. Escolha dois ou três pontos
por dimensão e desenvolva-os com exemplos ou histórias.

Sugestões de desenvolvimento por dimensão:

TÉCNICOS — "auditável e sem backdoors":
"Em 2013, Edward Snowden revelou que a NSA tinha acesso a backdoors em software
proprietário de grandes empresas americanas. Com software livre, qualquer pessoa
pode auditar o código. Não é garantia de perfeição — mas é transparência.
E transparência é poder."

ECONÓMICOS — "sem vendor lock-in":
"Vendor lock-in é quando uma empresa fica refém de um fornecedor porque mudar
custaria demasiado. Já aconteceu a autarquias portuguesas que migraram para
Microsoft Office e depois não conseguiam abrir os seus próprios documentos
noutro software. Com formatos abertos e FOSS, os dados pertencem à empresa —
não ao fornecedor."

ESTRATÉGICOS — "soberania tecnológica":
"A França e a Alemanha investem activamente em FOSS para a administração pública.
A cidade de Munique migrou toda a administração para Linux e LibreOffice — o
projecto LiMux — e poupou dezenas de milhões de euros. Mais tarde reverteu
por razões políticas, não técnicas. O debate continua."
Fonte: Relatório da Câmara de Munique, 2017.

INOVAÇÃO — "IA e Data Science":
"Não existe uma única ferramenta dominante de IA que seja proprietária em núcleo.
Python, TensorFlow, PyTorch, Hugging Face, LangChain — tudo software livre.
Quem adopta FOSS não precisa de pedir permissão para inovar."

Fonte sobre preferência de programadores:
Stack Overflow Developer Survey 2024: Linux é o sistema operativo preferido
por 47% dos developers profissionais; VS Code (open source da Microsoft) é
o editor mais usado com 73% de adopção.
Fonte: https://survey.stackoverflow.co/2024/

Tempo estimado deste slide: 6–8 minutos.
-->

---

<!-- _class: seccao -->

# 4

## O Lado Contraditório

## Objeções e Respostas Honestas

*O FOSS tem desafios reais — e há respostas sólidas para eles.*

<!--
NOTAS DO ORADOR — SLIDE DE SECÇÃO 4

Este é um dos slides mais importantes para a credibilidade do orador.
Um defensor que não reconhece fraquezas não é credível.
Um defensor que as reconhece e as responde com honestidade, sim.

Frase de transição sugerida:
"Seria desonesto da minha parte não vos dizer que o FOSS tem também as suas
dificuldades. Vou apresentar as objeções mais comuns — e as respostas que
considero mais honestas."

Tempo estimado deste slide: 30 segundos.
-->

---

# Objeções Comuns — e Respostas Honestas

## O FOSS tem desafios reais. Há respostas para eles.

| Objecção | Resposta |
|---|---|
| *"Não há suporte garantido"* | Há: Red Hat, Canonical, Odoo SA oferecem SLAs empresariais. A comunidade responde mais rápido do que muitos tickets de suporte proprietário. |
| *"É menos seguro"* | O código aberto permite auditorias independentes. Falhas como Heartbleed foram detectadas e corrigidas mais rapidamente do que em software fechado. |
| *"Falta qualidade de UX"* | LibreOffice, GNOME, VS Code, Figma (parcialmente): a qualidade atingiu nível profissional. Depende do projecto — como no software proprietário. |
| *"É muito complexo"* | Muitas soluções têm versões hosted (SaaS) com onboarding simples. A complexidade existe — e é gerível com planeamento e parceiro de implementação. |
| *"A equipa não conhece"* | Formação é um investimento. E ao contrário do software proprietário, o conhecimento adquirido não fica refém de uma licença. |

<!--
NOTAS DO ORADOR — Objeções E RESPOSTAS

Desenvolva cada objecção com um exemplo concreto. Não apresse este slide.

OBJECÇÃO 1 — "Não há suporte":
"A Red Hat tem SLAs de resposta garantida em horas para clientes enterprise.
Mas há um aspecto que o suporte proprietário raramente iguala: quando há um bug
crítico numa ferramenta open source amplamente usada, centenas de programadores
em todo o mundo trabalham nele simultaneamente. A velocidade de resposta
da comunidade pode ser superior à de qualquer equipa de suporte centralizado."

OBJECÇÃO 2 — "É menos seguro" / Heartbleed:
"O Heartbleed foi uma vulnerabilidade crítica na biblioteca OpenSSL, descoberta
em Abril de 2014. Afectava dois terços dos servidores web do mundo. Foi
detectada por investigadores independentes precisamente porque o código era
público — e corrigida em horas após a divulgação. Uma vulnerabilidade equivalente
num sistema fechado pode demorar meses a ser sequer detectada internamente."
Fonte: CVE-2014-0160, OpenSSL Security Advisory, Abril 2014.

Nota importante de honestidade:
"Código aberto não é automaticamente mais seguro. É auditável. A segurança
depende de quem faz as auditorias e com que frequência. Um projecto FOSS
pequeno e pouco mantido pode ser menos seguro do que um produto proprietário
bem gerido. O tamanho e actividade da comunidade importam."

OBJECÇÃO 3 — "Falta qualidade de UX":
"VS Code — o editor de código mais usado no mundo com 73% de adopção
entre developers (Stack Overflow 2024) — é open source da Microsoft.
GIMP não é Photoshop, mas para 80% das tarefas de edição de imagem numa PME,
é mais do que suficiente. LibreOffice abre e guarda documentos .docx e .xlsx
sem problemas. A questão já não é qualidade — é hábito."

OBJECÇÃO 4 — "É muito complexo":
"O Nextcloud tem versões cloud geridas por parceiros onde a empresa nem sequer
precisa de instalar nada. O Odoo tem uma versão SaaS. O GitLab tem GitLab.com.
A complexidade é opcional — e proporcional ao controlo que a empresa quer ter."

OBJECÇÃO 5 — "A equipa não conhece":
"Esta objecção aplica-se igualmente a qualquer mudança de software.
Uma empresa que muda de SAP para Microsoft Dynamics também precisa de formação.
A diferença: quando a equipa aprende FOSS, esse conhecimento é portável,
certificável e valorizado no mercado de trabalho. Não fica refém de uma versão
específica de um produto proprietário."

Tempo estimado deste slide: 7–10 minutos (é um slide de debate — deixe espaço para perguntas).
-->

---

<!-- _class: seccao -->

# 5

## Dois Casos de Uso Práticos

*Teoria é importante. Na prática, como funciona?*

<!--
NOTAS DO ORADOR — SLIDE DE SECÇÃO 5

Frase de transição sugerida:
"Chega de abstracto. Vou mostrar-vos dois cenários concretos:
criar uma empresa do zero com FOSS, e migrar uma empresa já existente."

Tempo estimado deste slide: 30 segundos.
-->

---

# Caso 1 — Criar uma Empresa do Zero com FOSS

## Stack completo, custo zero em licenças

<div class="cols2">
<div class="tabela-compacta">

### Stack recomendado

| Função | Ferramenta FOSS |
|---|---|
| ERP / CRM | Odoo Community |
| Contabilidade | Odoo Finance / Akaunting |
| Comunicação interna | Element (protocolo Matrix) |
| Ficheiros e cloud privada | Nextcloud |
| Email e calendário | Mailcow + Nextcloud Calendar |
| Desenvolvimento e versionamento | GitLab CE |
| Infraestrutura | Ubuntu Server + Docker + Nginx |
| Analytics e dashboards | Metabase |
| Gestão de passwords | Bitwarden (self-hosted) |

</div>
<div>

### Linha do tempo orientativa
1. **Mês 1–2** — Definir requisitos · Escolher stack · Setup de infraestrutura
2. **Mês 3–4** — Configurar · Migrar dados · Formação da equipa
3. **Mês 5–6** — Go-live faseado · Ajustes · Documentação interna
4. **Mês 7+** — Optimizações · Eventual contribuição para a comunidade

> **Custo de licenças: €0.** Investimento real: equipa, tempo e planeamento.

</div>
</div>

<!--
NOTAS DO ORADOR — CASO 1: EMPRESA DO ZERO

Este slide é mais eficaz se for apresentado como uma história ou um cenário.

Narrativa sugerida:
"Imaginem que hoje decidem criar uma empresa de consultoria com 8 pessoas.
Precisam de email, partilha de ficheiros, gestão de clientes, facturação,
videoconferência e controlo de código se tiverem developers. Com software
proprietário, só em licenças Microsoft 365 Business pagariam €1.200/ano
para 8 pessoas — e ainda precisariam de CRM, ERP e tudo o resto separado.
Com o stack que vos mostro, o custo de licenças é zero."

Por ferramenta — o que destacar:
- Odoo: "É o coração do stack. ERP modular — começa pequeno e cresce com a empresa.
  A versão Community é gratuita. Mais de 12 milhões de utilizadores em 2024."
  Fonte: Odoo, relatório anual 2024.
- Nextcloud: "A alternativa europeia ao Google Drive e Dropbox.
  Instalado no vosso servidor — os dados ficam convosco."
- Element/Matrix: "O Slack não guarda as vossas mensagens em servidores vossos.
  O Element usa o protocolo Matrix — federado, encriptado, controlado por vós."
- Bitwarden: "Gestão de passwords self-hosted — crítico para segurança
  e conformidade com GDPR."

Sobre a linha do tempo:
"4 a 6 meses pode parecer muito. Mas uma implementação de SAP numa PME
demora facilmente 12 a 18 meses — e custa dezenas de vezes mais.
O FOSS tem a vantagem de poder ser instalado e testado sem compromisso."

Custo estimado real para 8 pessoas (orientativo):
- Servidor VPS: €50–100/mês
- Domínio: €15/ano
- Técnico de implementação: €2.000–5.000 (único, pontual)
- Formação: €500–1.500
Total primeiro ano: €3.000–8.000 vs. dezenas de milhares em alternativas proprietárias equivalentes.

Tempo estimado deste slide: 5–6 minutos.
-->

---

# Caso 2 — Migrar uma Empresa estabelecida para FOSS

## Desafios reais · Estratégia provada · Resultados mensuráveis

<div class="cols2">
<div>

###         ANTES       →    DEPOIS

| Software Proprietário | Alternativa FOSS |
|---|---|
| Microsoft 365 / Office | Nextcloud + LibreOffice + Collabora Online |
| Windows Server + Active Directory | Ubuntu Server + LDAP / Samba |
| Sage / SAP (licença) | Odoo ERP Community |
| Salesforce CRM | SuiteCRM / Odoo CRM |
| Antivírus comercial | ClamAV + Wazuh SIEM |

</div>
<div>

### Estratégia de migração em 3 fases

1. **Fase 1 — Inventário e piloto**
   Auditar software actual · Seleccionar equipa *early-adopters* · Testar alternativas FOSS em paralelo.

2. **Fase 2 — Migração faseada por departamento**
   Começar pelas ferramentas com menor fricção · Formar utilizadores · Documentar processos.

3. **Fase 3 — Desactivação gradual do software proprietário**
   Reduzir licenças à medida que a migração avança · Medir poupanças · Celebrar as vitórias.

> **Princípio-chave:** nunca fazer big-bang. Migração faseada reduz risco e aumenta adesão da equipa.

</div>
</div>

<!--
NOTAS DO ORADOR — CASO 2: MIGRAÇÃO

Este é o cenário mais relevante para a maioria das empresas na sala.
A resistência à mudança é o maior obstáculo — não a tecnologia.

Sobre a tabela "Antes → Depois":
Não leia a tabela. Escolha dois ou três exemplos e desenvolva-os.

Microsoft 365 → Nextcloud + LibreOffice:
"Este é o passo mais comum e mais visível. LibreOffice é compatível com
os formatos .docx e .xlsx. Não é idêntico ao Word — é diferente.
E a diferença é gerível com formação. Nextcloud substitui o OneDrive
com a vantagem dos dados ficarem nos vossos servidores."

Windows Server → Ubuntu + LDAP:
"Este é o passo mais técnico e o que mais assusta os gestores de IT.
Mas é também onde a poupança é maior. Uma licença Windows Server 2022
custa entre €500 e €1.000+ dependendo da edição. Ubuntu Server é gratuito.
Com suporte comercial da Canonical: a partir de €25/servidor/ano."

Sobre a estratégia de 3 fases:
"O erro mais comum nas migrações é o 'big bang' — desligar tudo de uma vez
num fim-de-semana e rezar para que corra bem. Raramente corre.
A abordagem certa é faseada: um departamento de cada vez, começando pelo
que tem menor fricção cultural."

Caso real de referência — Zaragoza (Espanha):
A autarquia de Zaragoza migrou 3.000 computadores para GNU/Linux e LibreOffice
entre 2005 e 2009, poupando €1,5 milhões em licenças.
Fonte: Relatório "Migración a software libre en el Ayuntamiento de Zaragoza", 2009.

Caso real de referência — INPI (Portugal):
O Instituto Nacional da Propriedade Industrial migrou servidores críticos
para software livre. Caso documentado pela Agência para a Modernização Administrativa.

Sobre "celebrar as vitórias":
"Quando um departamento terminar a migração com sucesso, torne-o visível.
Partilhe os resultados internamente. A mudança cultural precisa de heróis
internos — não só de decisão top-down."

Tempo estimado deste slide: 6–8 minutos.
-->

---

<!-- _class: seccao -->

# 6

## Conclusão — O que Reter

*"O open source não é uma alternativa. É a fundação."*

<!--
NOTAS DO ORADOR — SLIDE DE SECÇÃO 6

Momento de transição para o fecho. Baixe o ritmo — não acelere.

Frase de transição sugerida:
"Antes de terminar, quero deixar-vos cinco ideias que espero que levem convosco.
Não são mandamentos — são pontos de partida para uma conversa que devem continuar
nas vossas organizações."

Tempo estimado deste slide: 30 segundos.
-->

---

# Os 5 Pontos a Reter

## Leve isto consigo quando sair desta sala

1. **FOSS é uma opção viável para qualquer empresa**
   Da micro-empresa à multinacional — o ecossistema está maduro e pronto para produção.

2. **"Gratuito" não significa sem investimento**
   O custo real está na implementação, formação e manutenção. Mas o TCO é frequentemente menor.

3. **A soberania digital começa nas ferramentas**
   Não depender de gigantes tecnológicas é uma escolha estratégica — não apenas técnica.

4. **A migração é um processo, não um evento**
   Fases, pilotos, formação contínua.  Necessário planeamento e persistência.

5. **Contribuir é mais valioso do que consumir**
   A força do FOSS é a comunidade. Reportar bugs, documentar, contribuir código — cada acto conta.

<!--
NOTAS DO ORADOR — OS 5 PONTOS A RETER

Este slide é o resumo executivo da apresentação. Use-o para criar
um momento de síntese — não de repetição. Cada ponto deve ser dito
de forma diferente do que foi apresentado antes.

Ponto 1 — "Opção viável para qualquer empresa":
"Quando digo 'qualquer', incluo as vossas. Uma loja, um escritório de
advogados, uma cooperativa, uma associação. O tamanho não é desculpa."

Ponto 2 — "Não significa sem investimento":
"Se ficarem só com uma ideia desta apresentação, que seja esta.
O FOSS não é uma solução mágica de custo zero. É uma forma diferente
de distribuir os custos — e habitualmente mais favorável a longo prazo."

Ponto 3 — "Soberania digital":
"Cada vez que uma empresa ou instituição pública usa exclusivamente software
de duas ou três empresas americanas ou chinesas, está a ceder soberania.
Dados, processos, histórico — tudo fica fora do seu controlo.
O FOSS é a resposta estrutural a esse problema."

Ponto 4 — "Processo, não evento":
"A resistência à mudança é humana e legítima. Ninguém muda de hábitos do dia
para a noite. Uma migração bem planeada demora meses — e vale cada semana."

Ponto 5 — "Contribuir":
"Este ponto é especialmente relevante para quem está nesta sala.
a comunidade open source, os grupos de utilizadores —
todos dependem de pessoas que contribuem. Não é preciso saber programar.
Documentar, traduzir, testar, reportar bugs, divulgar — tudo conta."

Apelo final antes do slide de fecho:
"E agora — qual é o próximo passo concreto que cada um de vós pode dar?
Não digo migrar tudo amanhã. Digo: instalar o LibreOffice num computador.
Criar uma conta no Nextcloud. Explorar o Odoo. Um passo pequeno é um começo real."

Tempo estimado deste slide: 5–6 minutos.
-->

---

<!-- _class: fecho -->

# "A dependência tecnológica é a nova colonização. 

## A soberania digital, a nova independência."

> — Proposta para ODET, União Setubalense

<div class="fecho-quotes">

> *"Free software is a matter of liberty, not price. Think of 'free' as in 'free speech', not as in 'free beer'."*
> — Richard Stallman, Free Software Foundation

> *"Information is power. But like all power, there are those who want to keep it for themselves."*
> — Aaron Swartz, Guerilla Open Access Manifesto (2008)

> *"Given enough eyeballs, all bugs are shallow."*
> — Eric S. Raymond, The Cathedral and the Bazaar (1997)

> *"Code is law."*
> — Lawrence Lessig, Code and Other Laws of Cyberspace (1999)

</div>


---

**Obrigado — e agora partilhem!**

`opensource.org` · `fsf.org` · `joinup.ec.europa.eu`

*Esta apresentação é software livre. Partilhe-a livremente.*

> 🌐 [página web onde encontrar esta apresentação] 

<!--
NOTAS DO ORADOR — SLIDE DE FECHO

Este slide é o momento de maior impacto emocional da apresentação.
A citação é da ODET — devolve a palavra à organização que vos convidou.
É um gesto de respeito e de alinhamento.

Como terminar:
Diga a citação em voz alta, devagar. Faça uma pausa de dois a três segundos
antes de dizer "Obrigado."

Sobre os recursos partilhados:
- opensource.org: site da Open Source Initiative, com licenças e recursos educativos
- fsf.org: Free Software Foundation, a referência filosófica do movimento FOSS
- joinup.ec.europa.eu: plataforma da Comissão Europeia para software livre
  na administração pública — muito relevante para casos de uso institucionais em Portugal

Sobre "Esta apresentação é software livre":
É uma afirmação com peso simbólico para este público. Significa que podem
reutilizar, adaptar e redistribuir este conteúdo. Idealmente, partilhe o
ficheiro fonte (Markdown) e não apenas o PDF — para que outros possam modificá-lo.

Gestão de tempo para Q&A:
Reserve pelo menos 10–15 minutos para perguntas. Este é um público curioso
e comprometido. As melhores conversas acontecem depois do slide final.

Perguntas frequentes a antecipar:
1. "Por onde começo?" → Nextcloud ou LibreOffice são os passos mais acessíveis.
2. "E o suporte técnico?" → Existem empresas portuguesas especializadas em FOSS.
   A ANSOL (Associação Nacional para o Software Livre) pode ajudar a encontrá-las.
3. "E os dados — ficam seguros?" → Mais seguros do que numa plataforma
   americana sujeita ao Cloud Act dos EUA, que permite ao governo americano
   aceder a dados de qualquer empresa com sede nos EUA.
4. "O Estado português usa FOSS?" → Sim, parcialmente. A Agência para a
   Modernização Administrativa tem orientações de preferência por software livre
   na contratação pública. A prática é inconsistente, mas a política existe.

Tempo estimado deste slide + Q&A: 15–20 minutos.

──────────────────────────────────────────────────────────────
RESUMO DE FONTES DA APRESENTAÇÃO

1. ">90% das Fortune 500 usam FOSS"
   Fonte: NBER Working Paper 31668, Conti et al. (2023)
   URL: https://www.nber.org/papers/w31668
   Confirmado também por BCG e EPAM (citam 99% em estudos mais recentes)

2. "Mercado FOSS cresce 16–17% ao ano"
   Fonte: múltiplos relatórios convergentes — IMARC Group, Market Research Future,
   The Business Research Company (2024–2025)
   CAGR consensual para 2025–2033: 15% a 18%

3. "€65–95 mil milhões de impacto económico na UE"
   Fonte: Estudo da Comissão Europeia, Fraunhofer ISI + OpenForum Europe,
   Setembro de 2021. Autores: Blind, K. et al.
   URL: https://digital-strategy.ec.europa.eu/en/news/commission-publishes-study-impact-open-source-european-economy

4. "IBM adquiriu a Red Hat por $34 mil milhões"
   Fonte: IBM Press Release, Outubro 2018; concluída Julho 2019

5. "Poupanças de 25–40% após migração para Linux"
   Fonte: IDC, "The Business Value of Red Hat Enterprise Linux", 2024

6. "Heartbleed — CVE-2014-0160"
   Fonte: OpenSSL Security Advisory, 7 de Abril de 2014
   URL: https://www.openssl.org/news/secadv/20140407.txt

7. "VS Code usado por 73% dos developers; Linux preferido por 47%"
   Fonte: Stack Overflow Developer Survey 2024
   URL: https://survey.stackoverflow.co/2024/

8. "Odoo — mais de 12 milhões de utilizadores"
   Fonte: Odoo S.A., dados oficiais 2024
   URL: https://www.odoo.com/about-us

9. "Zaragoza poupou €1,5 milhões com migração para GNU/Linux"
   Fonte: Ayuntamiento de Zaragoza, relatório de migração, 2009
──────────────────────────────────────────────────────────────
-->
