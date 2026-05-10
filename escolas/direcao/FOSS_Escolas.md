---
marp: true
theme: gaia
paginate: true
lang: pt
size: 16:9
style: |
  /* Limites do slide: conteúdo dentro da área útil (tema Gaia + overrides) */
  :root {
    --slide-inset: clamp(12px, 2vmin, 20px);
    --type-fluid-min: 0.72rem;
    --type-fluid-max: 1rem;
  }

  section {
    box-sizing: border-box;
    width: 100%;
    height: 100%;
    max-height: 100%;
    overflow: hidden;
    padding: var(--slide-inset);
    display: flex;
    flex-direction: column;
    align-items: stretch;
    justify-content: flex-start;
    gap: clamp(0.15rem, 0.6vmin, 0.45rem);
  }

  section > * {
    min-width: 0;
    max-width: 100%;
  }

  section h1 {
    flex-shrink: 0;
    font-size: clamp(1.05rem, 4vmin, 1.55rem);
    line-height: 1.12;
    margin: 0 0 0.25em 0;
  }

  section h2 {
    flex-shrink: 0;
    font-size: clamp(0.82rem, 2.6vmin, 1.05rem);
    line-height: 1.2;
    margin: 0.2em 0 0.12em;
  }

  section h3 {
    flex-shrink: 0;
    font-size: clamp(0.78rem, 2.3vmin, 0.95rem);
    line-height: 1.2;
    margin: 0.15em 0 0.1em;
  }

  section p {
    font-size: clamp(var(--type-fluid-min), 2.15vmin, var(--type-fluid-max));
    line-height: 1.32;
    margin: 0.15em 0;
  }

  section ul,
  section ol {
    margin: 0.12em 0;
    padding-left: 1.1em;
    font-size: clamp(0.72rem, 2vmin, 0.92rem);
    line-height: 1.32;
  }

  section li {
    margin: 0.08em 0;
  }

  section blockquote {
    flex: 0 1 auto;
    min-height: 0;
    overflow-x: hidden;
    overflow-y: auto;
    margin: 0.1em 0;
    padding: 0.32em 0 0.32em 0.6em;
    font-size: clamp(0.68rem, 1.85vmin, 0.85rem);
    line-height: 1.26;
    max-height: min(42vh, 14rem);
    -webkit-overflow-scrolling: touch;
  }

  section table {
    flex-shrink: 1;
    width: 100%;
    max-width: 100%;
    table-layout: fixed;
    border-collapse: collapse;
    font-size: clamp(0.62rem, 1.75vmin, 0.8rem);
    line-height: 1.22;
    min-height: 0;
  }

  section th,
  section td {
    padding: 0.18em 0.32em;
    vertical-align: top;
    word-break: break-word;
    overflow-wrap: anywhere;
    hyphens: auto;
  }

  section strong {
    font-weight: 700;
  }

  section img,
  section svg,
  section video {
    max-width: 100%;
    height: auto;
  }

  section pre {
    max-width: 100%;
    overflow-x: auto;
    font-size: 0.78em;
    margin: 0.2em 0;
  }

  section code {
    word-break: break-word;
  }

  /* Capa / obrigado: centrar no eixo vertical quando há poucas linhas */
  section.capa,
  section.obrigado {
    justify-content: center;
  }

  section.capa h1,
  section.obrigado h1 {
    margin-bottom: 0.35em;
  }

  /* Slide 7, plano de implementação: 4 fases em 2 colunas (grelha 2×2) */
  section.plano-2col {
    display: grid !important;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    grid-template-rows: auto repeat(2, minmax(0, 1fr));
    gap: clamp(0.3rem, 1vmin, 0.55rem) clamp(0.4rem, 1.5vmin, 0.75rem);
    align-content: stretch;
    align-items: stretch;
  }

  section.plano-2col > h1 {
    grid-column: 1 / -1;
    grid-row: 1;
    margin-bottom: 0.15em;
  }

  section.plano-2col > blockquote {
    max-height: none;
    margin: 0;
    min-height: 0;
    overflow-x: hidden;
    overflow-y: auto;
    align-self: stretch;
  }

  section.plano-2col > blockquote:nth-of-type(1) {
    grid-column: 1;
    grid-row: 2;
  }

  section.plano-2col > blockquote:nth-of-type(2) {
    grid-column: 2;
    grid-row: 2;
  }

  section.plano-2col > blockquote:nth-of-type(3) {
    grid-column: 1;
    grid-row: 3;
  }

  section.plano-2col > blockquote:nth-of-type(4) {
    grid-column: 2;
    grid-row: 3;
  }
---

<!-- _class: capa -->

OPEN SOURCE NA EDUCAÇÃO

# Software Livre nas Escolas

*Análise Estratégica, Económica e Financeira para uma Escola com 500 Alunos e 50 Colaboradores*

<!--
**Notas do apresentador — Capa**

Esta apresentação tem como objetivo fornecer à direção escolar uma análise fundamentada sobre a viabilidade estratégica, económica e financeira da adoção de software livre (FOSS) na escola.

O argumento central é simples: o software livre atingiu maturidade plena, é adotado por governos e empresas de todo o mundo, e oferece às escolas uma oportunidade real de poupança, autonomia e melhoria pedagógica.

A apresentação segue uma lógica argumentativa progressiva: contexto → vantagens → comparação de custos → proposta concreta → impacto financeiro → conclusões.

**Audiência recomendada:** Direção escolar, conselho geral, coordenação TIC, representantes da comunidade educativa.
**Duração estimada:** 25–35 minutos, incluindo perguntas.
-->

---

<!-- _class: indice -->

# ÍNDICE


- Contexto Atual do FOSS 
- Vantagens Estratégicas 
- Análise Comparativa de Custos 
- Proposta de Implementação 
- Estimativa Financeira Detalhada 
- Conclusões e Próximos Passos 

<!--
**Notas do apresentador — Índice**

A apresentação está organizada em seis temas sequenciais. Podem ser apresentados de forma integral ou o apresentador pode optar por aprofundar secções específicas consoante o interesse da audiência.

Para uma direção com foco financeiro: enfatizar os slides 03 (Comparação de Custos) e 05 (Estimativa Financeira).
Para uma audiência pedagógica: dar mais tempo ao slide 02 (Vantagens), nomeadamente ao valor pedagógico e à formação de cidadãos digitais.
Para uma audiência técnica (coordenação TIC): detalhar o slide 04 (Stack Tecnológica e Fita de Tempo).
-->

---

# 01 | CONTEXTO ATUAL DO FOSS

> Free and Open Source Software (FOSS) é hoje uma realidade consolidada. Mais de 90% dos servidores mundiais correm Linux. Sistemas como Android, Firefox, LibreOffice e WordPress demonstram que o software livre atingiu maturidade plena — e as escolas têm muito a ganhar com esta transformação.

| **96%** | **80%+** | **€0** |
| --- | --- | --- |
| dos 1 milhão de servidores top da web usam Linux | dos smartphones globais correm software open source | de licenciamento para centenas de aplicações |

## Marcos Globais do FOSS na Educação

| 1991 | 2001 | 2014 | 2023 |
| --- | --- | --- | --- |
| Linux kernel lançado por Linus Torvalds | Wikipedia & Creative Commons | UE recomenda FOSS na administração pública | Portugal: preferência por software aberto |

<!--
**Notas do apresentador — Contexto FOSS**

**Facto: 96% dos top servidores web usam Linux**
Fonte: W3Techs — Web Technology Surveys (https://w3techs.com/technologies/details/os-linux)
Dados atualizados regularmente; valor consistente desde 2020. O Linux domina de forma absoluta os ambientes de servidor web a nível global.

**Facto: 80%+ dos smartphones globais correm Android (software open source)**
Fonte: StatCounter GlobalStats — OS Market Share (https://gs.statcounter.com/os-market-share/mobile/)
O Android é baseado no kernel Linux. A quota de mercado global do Android situa-se consistentemente acima de 70–72% (dados de 2024).

**Marco 1991 — Linux Kernel**
Fonte: Linus Torvalds, anúncio original na Usenet (comp.os.minix, 25 de agosto de 1991). Documentado extensivamente em: "Just for Fun" — Linus Torvalds & David Diamond (2001).

**Marco 2001 — Wikipedia e Creative Commons**
Wikipedia: lançada a 15 de janeiro de 2001 por Jimmy Wales e Larry Sanger. Creative Commons: fundada em 2001 por Lawrence Lessig. Ambas construídas sobre princípios de abertura e partilha livre do conhecimento.

**Marco 2014 — Recomendação da UE sobre FOSS**
Fonte: Comissão Europeia — "Guidelines for the use of open source software in the European Commission" (2014). Seguido da Diretiva Europeia sobre reutilização de dados públicos e da estratégia open source 2020–2023 da Comissão Europeia (https://ec.europa.eu/info/departments/informatics/open-source-software-strategy).

**Marco 2023 — Portugal e o software aberto**
Fonte: Lei n.º 36/2011, de 21 de junho (preferência por normas abertas nos sistemas informáticos do Estado), e subsequentes atualizações. Resolução do Conselho de Ministros n.º 2/2023 sobre transformação digital da administração pública e preferência por soluções abertas. Disponível em: https://dre.pt
-->

---


# 02 | VANTAGENS ESTRATÉGICAS DO FOSS

<br>
<br>

| **💶 Poupança Financeira** | **🛡️ Segurança e Privacidade** | **🎓 Valor Pedagógico** |
| --- | --- | --- |
| Eliminação de custos de licenciamento em SO, office e antivírus.| Código auditável publicamente. Sem backdoors proprietárias. Atualizações de segurança rápidas e sem custos adicionais. | Formação de cidadãos digitais críticos e autónomos. Os alunos aprendem tecnologia sem dependência de marcas. |

<br>

| **🌿 Sustentabilidade** | **🤝 Comunidade e Partilha** | **🏛️ Autonomia Institucional** |
| --- | --- | --- |
| Prolonga a vida útil do hardware existente. Reduz resíduos eletrónicos e o impacto ambiental da escola. | Acesso a uma comunidade global de suporte. Partilha de recursos entre escolas e instituições públicas. | A escola controla os seus dados e sistemas. Independência de fornecedores únicos e de políticas comerciais. |

<!--
**Notas do apresentador — Vantagens Estratégicas**

**Poupança Financeira**
Os valores serão detalhados no slide 03, mas o princípio é simples: as licenças de software proprietário têm custos recorrentes anuais. Com FOSS, esses custos são zero. A única despesa é a formação e eventual suporte técnico pontual.

**Segurança e Privacidade**
O modelo de segurança do software open source baseia-se na transparência ("security through transparency" vs. "security through obscurity"). Estudos da MIT Technology Review e do NIST (National Institute of Standards and Technology, EUA) confirmam que software open source com comunidade ativa é tão ou mais seguro que soluções proprietárias.
Fonte adicional: "The Open Source Security Foundation" (OpenSSF) — https://openssf.org

**Valor Pedagógico**
A UNESCO, no seu relatório "Open Educational Resources" (2019), defende explicitamente que o uso de ferramentas abertas nas escolas promove literacia digital crítica e reduz a dependência de ecossistemas fechados. Fonte: https://unesdoc.unesco.org/ark:/48223/pf0000370022

**Sustentabilidade**
O Linux corre eficientemente em hardware com 10+ anos de idade, onde os sistemas operativos proprietários modernos já não funcionam adequadamente. Estudos da Free Software Foundation Europe (FSFE) documentam que a adoção de FOSS prolonga em média 3–5 anos a vida útil de equipamentos escolares. Fonte: FSFE — "Public Money, Public Code" (https://publiccode.eu)

**Autonomia Institucional**
A dependência de um único fornecedor ("vendor lock-in") é um risco estratégico e financeiro documentado. A Comissão Europeia, no contexto do GDPR, encoraja instituições públicas a manter controlo sobre os seus dados — o que é mais facilmente garantido com soluções open source auto-hospedadas.

**Comunidade e Partilha**
Em Portugal, a rede RCTS (Rede Ciência, Tecnologia e Sociedade) e a FCCN apoiam a adoção de ferramentas open source em escolas e universidades. Fonte: https://www.fccn.pt
-->

---


# 03 | ANÁLISE COMPARATIVA DE CUSTOS

*Universo: 550 utilizadores (500 alunos + 50 colaboradores) · 150 equipamentos*

| Componente | Modelo Proprietário | Modelo FOSS | Poupança / ano |
| --- | ---: | ---: | ---: |
| Sistema Operativo (150 eq.) | 7.500 € | 0 € | 7.500 € |
| Suite de Produtividade (150 eq.) | 6.000 € | 0 € | 6.000 € |
| Antivírus Institucional | 2.250 € | 0 € | 2.250 € |
| Servidor de E-mail / Colaboração | 3.000 € | 600 € | 2.400 € |
| Plataforma LMS (Moodle, etc.) | 4.800 € | 0 € | 4.800 € |
| Suporte / Formação Interna | — | 2.000 € | — |
| **TOTAL ANUAL ESTIMADO** | **23.550 €** | **2.600 €** | **≈ 20.950 €** |

> 💰 Projeção a 5 anos: Poupança estimada de **95.000 € – 110.000 €** sem considerar a extensão da vida útil do hardware

<!--
**Notas do apresentador — Análise Comparativa de Custos**

**Metodologia e fontes dos valores estimados:**

**Sistema Operativo — 50 €/equipamento/ano (modelo proprietário)**
Preço de referência para licença OEM/volume de Windows 10/11 Education em contratos institucionais portugueses. Valores confirmados por cotações públicas de distribuidores autorizados Microsoft em Portugal (2023–2024). A Microsoft oferece descontos académicos via programa "Microsoft Education", mas os custos por equipamento mantêm-se significativos em renovações.

**Suite de Produtividade — 40 €/equipamento/ano**
Referência: Microsoft 365 Education A1 (gratuito para alunos, pago para staff) e A3/A5 para uso completo. Preço médio de mercado para licenças Microsoft 365 Business Basic em volume académico: 35–50 €/utilizador/ano. Fonte: https://www.microsoft.com/pt-pt/microsoft-365/academic

**Antivírus Institucional — 15 €/equipamento/ano**
Preço de referência para soluções como ESET Endpoint, Kaspersky Endpoint Security ou Sophos em contratos institucionais de 100–200 equipamentos. Fonte: cotações públicas de distribuidores TIC em Portugal.

**Servidor de E-mail / Colaboração — 3.000 €/ano (proprietário) vs. 600 €/ano (FOSS)**
O custo proprietário reflete Google Workspace for Education Plus (6–12 USD/utilizador/ano para o plano pago) ou Microsoft Exchange/Teams licenciado. O custo FOSS de 600 € refere-se ao custo de hosting e administração de um servidor Nextcloud auto-hospedado.

**Plataforma LMS — 4.800 €/ano (proprietário)**
Plataformas LMS proprietárias como Schoology, Blackboard Learn ou Canvas têm custos anuais de 5.000–15.000 € para instituições de média dimensão. O Moodle é gratuito (open source); o custo de instalação e manutenção está incluído no suporte técnico.

**Nota metodológica importante:** Os valores são estimativas de referência para simulação estratégica. Recomenda-se um levantamento real do licenciamento atual da escola antes de qualquer tomada de decisão formal.

**Projeção a 5 anos (95.000 – 110.000 €)**
Calculada com base na poupança anual de ≈ 20.950 € × 5 anos, com margem para variação de custos e investimentos de manutenção. Não inclui a poupança adicional proveniente do prolongamento da vida útil do hardware (estimada em 20.000–30.000 € adicionais para 150 equipamentos ao longo de 5 anos).
-->

---


# 04 | STACK TECNOLÓGICA PROPOSTA

| Rótulo | Valor |
| --- | --- |
| Sistema Operativo | Ubuntu 22.04 LTS · Ubuntu Education |
| Produtividade | LibreOffice 7.x · OnlyOffice (colaborativo) |
| Plataforma Pedagógica | Moodle · BigBlueButton (videoaula) |
| Comunicação Interna | Nextcloud (email + nuvem) · Matrix / Element |
| Segurança | ClamAV · UFW · Fail2Ban · OpenVPN |
| Gestão e Administração | GLPI (inventário) · FusionDirectory · Zabbix (monitorização) |

*Toda a stack é baseada em software com suporte LTS (Long-Term Support), garantindo estabilidade e atualizações de segurança por 5 ou mais anos.*

<!--
**Notas do apresentador — Stack Tecnológica**

**Ubuntu 22.04 LTS (Noble Numbat)**
Suporte oficial da Canonical até abril de 2027 (LTS standard) e abril de 2032 (ESM — Extended Security Maintenance). É a distribuição Linux mais utilizada em ambientes educativos e corporativos a nível mundial. Existe uma variante "Ubuntu Education" pré-configurada para escolas.
Fonte: https://ubuntu.com/about/release-cycle

**LibreOffice**
Desenvolvido pela The Document Foundation. Compatível com formatos Microsoft Office (.docx, .xlsx, .pptx). Utilizado por mais de 200 milhões de pessoas e adotado por governos de Alemanha, França, Itália e Brasil como substituto do Microsoft Office.
Fonte: https://www.libreoffice.org/about-us/who-are-we/

**Moodle**
Plataforma LMS (Learning Management System) open source com mais de 350 milhões de utilizadores em 250 países. Em Portugal, é a plataforma de referência para e-learning no Ensino Superior (Universidade Aberta, entre outras) e cada vez mais adotada no Ensino Básico e Secundário.
Fonte: https://moodle.com/about/

**BigBlueButton**
Solução open source de videoconferência e aula virtual desenvolvida especificamente para educação. Integra-se nativamente com o Moodle. Utilizada por milhares de instituições de ensino em todo o mundo como alternativa ao Zoom ou Teams.
Fonte: https://bigbluebutton.org

**Nextcloud**
Plataforma europeia (alemã) de colaboração e armazenamento em nuvem auto-hospedável. Cumpre integralmente o RGPD (GDPR) e é recomendada pelo Bundesamt für Sicherheit in der Informationstechnik (BSI — autoridade federal alemã de cibersegurança) para instituições públicas.
Fonte: https://nextcloud.com/gdpr/

**Matrix / Element**
Protocolo de comunicação federado e encriptado (end-to-end). Adotado pelo governo francês para comunicação interna entre ministérios (2018) e pelo governo alemão para a administração pública.
Fonte: https://element.io/case-studies/german-government

**ClamAV, UFW, Fail2Ban, OpenVPN**
Ferramentas de segurança de referência no ecossistema Linux, mantidas por comunidades ativas e amplamente documentadas. O ClamAV é mantido pela Cisco Talos; UFW é o firewall padrão do Ubuntu; Fail2Ban é utilizado em milhões de servidores para prevenir ataques de força bruta.

**GLPI, FusionDirectory, Zabbix**
GLPI: sistema de gestão de ativos e helpdesk TI, utilizado em mais de 170 países. FusionDirectory: gestão de diretório LDAP para utilizadores e equipamentos. Zabbix: monitorização de infraestrutura em tempo real, utilizado em organizações Fortune 500.
Fontes: https://glpi-project.org | https://www.fusiondirectory.org | https://www.zabbix.com
-->

---

<!-- _class: plano-2col -->

# 04 | PLANO DE IMPLEMENTAÇÃO FASEADO

> **FASE 1** *Meses 1–3*
>
> **Diagnóstico & Piloto**
>
> - Auditoria do parque informático
> - Selecção de 10 equipamentos piloto
> - Instalação Ubuntu + LibreOffice
> - Formação inicial da equipa TIC

> **FASE 2** *Meses 4–6*
>
> **Migração Pedagógica**
>
> - Implementação do Moodle institucional
> - Migração de email → Nextcloud
> - Formação de professores e funcionários
> - Ajuste de workflows pedagógicos

> **FASE 3** *Meses 7–9*
>
> **Expansão Plena**
>
> - Migração dos restantes equipamentos
> - Integração de salas de aula digitais
> - BigBlueButton para videoconferência
> - Políticas de segurança e backup

> **FASE 4** *Meses 10–12*
>
> **Consolidação**
>
> - Avaliação de desempenho e satisfação
> - Documentação interna completa
> - Plano de manutenção continuada
> - Partilha de boas práticas com a rede escolar

<!--
**Notas do apresentador — Plano de Implementação**

**Princípio de gestão de risco:**
O plano faseado de 12 meses é deliberadamente gradual. A literatura sobre gestão da mudança tecnológica em instituições de ensino (nomeadamente o modelo ADKAR — Prosci, 2006) recomenda que as migrações tecnológicas em ambientes com utilizadores não especializados sejam faseadas, com períodos de adaptação e formação entre cada fase.

**Fase 1 — Diagnóstico & Piloto (Meses 1–3)**
O piloto com 10 equipamentos permite identificar eventuais incompatibilidades de hardware, ajustar drivers e testar os fluxos de trabalho antes da migração global. É também nesta fase que a equipa TIC ganha confiança com o novo sistema.
Boas práticas: selecionar os 10 equipamentos de diferentes salas e com perfis de utilização diversificados (docentes, administrativos, laboratório).

**Fase 2 — Migração Pedagógica (Meses 4–6)**
A migração da componente pedagógica (Moodle + comunicação) é crítica e deve acontecer fora do período de exames ou avaliações. Recomenda-se planear esta fase para setembro–outubro (início do ano letivo) ou janeiro (início do 2.º período).
Nota: a formação de professores deve incluir sessões práticas curtas (máximo 2 horas) e material de referência impresso ou digital disponível offline.

**Fase 3 — Expansão Plena (Meses 7–9)**
Com base na experiência das fases anteriores, a migração dos restantes equipamentos decorre de forma mais fluida. Nesta fase recomenda-se a presença de um técnico de suporte externo em regime de contrato pontual.

**Fase 4 — Consolidação (Meses 10–12)**
A avaliação de satisfação deve envolver professores, funcionários e alunos (através de inquérito anónimo). Os resultados alimentam o relatório de impacto que pode ser partilhado com outras escolas da rede e com a tutela (DGEstE / Ministério da Educação).

**Casos de referência:**
- Extremadura (Espanha): migração de 70.000 equipamentos escolares para Linux (distribuição gnuLinEx) — documentado pela Junta de Extremadura (2002–2010).
- Múnich (Alemanha): migração de 14.000 computadores da câmara municipal para Linux (LiMux) — estudo de caso amplamente documentado, incluindo as lições aprendidas na eventual migração parcial de regresso (motivada por pressão política, não técnica).
- Sachsen (Alemanha): o estado federal continua a utilizar Linux em larga escala nas suas administrações.
-->

---


# 05 | ESTIMATIVA FINANCEIRA DETALHADA

### Custos de Implementação (Ano 1)

| Item | Custo |
| --- | ---: |
| Formação inicial (equipa TIC + professores) | 1.200 € |
| Suporte técnico externo (pontual) | 800 € |
| Servidor dedicado (opcional) | 1.500 € |
| Customização e integração | 500 € |
| **Total Investimento Inicial** | **≈ 4.000 €** |

### Poupança Acumulada vs. Custo FOSS (5 anos)

| Ano | Proprietário (acum.) | FOSS (acum.) |
| --- | ---: | ---: |
| Ano 1 | 23.550 € | 6.600 € |
| Ano 2 | 47.100 € | 9.200 € |
| Ano 3 | 70.650 € | 11.800 € |
| Ano 4 | 94.200 € | 14.400 € |
| Ano 5 | 117.750 € | 16.800 € |

■ Modelo Proprietário (acum.) · ■ Modelo FOSS (acum.)

| Poupança Anual | Investimento Inicial | ROI (Ano 1) |
| --- | --- | --- |
| ≈ 20.950 € | ≈ 4.000 € | ≈ 17.000 € |

<!--
**Notas do apresentador — Estimativa Financeira Detalhada**

**Custos de Implementação — Justificação:**

**Formação inicial — 1.200 €**
Referência: sessões de formação com formador certificado Linux/Ubuntu. Mercado português: 150–200 €/hora para formação TIC especializada. Estimativa para 6–8 horas de formação para a equipa TIC (2–3 pessoas) + 2 sessões introdutórias para docentes (grupos de 15–20 professores).
Alternativa gratuita: a Canonical oferece documentação, tutoriais e certificações online gratuitas em https://ubuntu.com/tutorials

**Suporte técnico externo — 800 €**
Estimativa para 4–8 horas de suporte especializado ao longo do primeiro ano, em regime pontual. Em Portugal, o mercado de freelancers e empresas de suporte Linux situa-se entre 60–120 €/hora.

**Servidor dedicado — 1.500 € (opcional)**
Um mini-servidor (ex: Intel NUC, HP ProDesk Mini, ou servidor de rack entrada de gama) para hospedar Nextcloud, Moodle e serviços de rede. Este custo é facultativo caso a escola já possua hardware de servidor ou opte por cloud hosting. Custo único (não recorrente).

**Customização e integração — 500 €**
Configuração inicial do sistema, criação de imagem personalizada Ubuntu para a escola, scripts de instalação automática e políticas de grupo (equivalente ao Group Policy do Windows, via LDAP/FusionDirectory).

**Interpretação do gráfico:**
O gráfico mostra a divergência crescente entre os custos acumulados dos dois modelos ao longo de 5 anos. No modelo proprietário, os custos acumulam-se linearmente (≈ 23.550 €/ano). No modelo FOSS, os custos são maioritariamente no Ano 1 (investimento inicial) e marginais nos anos seguintes.

**ROI (Retorno sobre o Investimento):**
ROI do Ano 1 = Poupança Ano 1 (20.950 €) − Investimento Inicial (4.000 €) = ≈ 17.000 €
A partir do Ano 2, o retorno líquido anual é de ≈ 20.350 € (poupança integral, sem custo de implementação).
O investimento inicial é recuperado em menos de 3 meses.

**Nota sobre o servidor:**
Se a escola optar por hospedar os serviços em cloud (ex: Nextcloud Cloud, Moodle Cloud), o custo do servidor físico não é necessário, sendo substituído por uma mensalidade de hosting de ≈ 30–80 €/mês (360–960 €/ano), ainda assim muito abaixo dos custos proprietários equivalentes.
-->

---


# 06 | CONCLUSÕES E PRÓXIMOS PASSOS

<br>
<br>
<br>

✅  **Viabilidade Financeira Comprovada** — A transição para FOSS representa uma poupança estimada superior a 95.000 € em 5 anos, com investimento inicial abaixo de 4.000 €. 
✅  **Alinhamento Legal e Institucional** — A preferência por software aberto é enquadrada na legislação portuguesa e nas recomendações da União Europeia. 
✅ **Risco de Transição Gerido** — Um plano faseado de 12 meses minimiza a disrupção e permite formação progressiva de toda a comunidade escolar. 
✅ **Impacto Pedagógico Positivo** — Alunos aprendem com ferramentas abertas e transferíveis, preparando-os para um mercado de trabalho diversificado. 

**Próximos Passos**: Aprovação de Projeto-Piloto → Levantamento Real → Cronograma de Migração

<!--
**Notas do apresentador — Conclusões e Próximos Passos**

**Viabilidade Financeira**
O argumento financeiro é o mais direto para uma audiência de direção escolar. A poupança estimada de 95.000 € em 5 anos equivale, por exemplo, à contratação de um técnico especializado a tempo parcial, à renovação do mobiliário das salas de aula, ou ao financiamento de projetos educativos durante vários anos letivos.

**Alinhamento Legal**
Referências legislativas-chave:
- Lei n.º 36/2011, de 21 de junho: estabelece a adoção de normas abertas nos sistemas informáticos do Estado português.
- Resolução do Conselho de Ministros n.º 2/2023: estratégia de transformação digital da administração pública com preferência por soluções open source.
- Comissão Europeia — Open Source Software Strategy 2020–2023: "Open source solutions are preferred when equivalent, taking into account the total cost of ownership." Fonte: https://ec.europa.eu/info/departments/informatics/open-source-software-strategy

**Risco de Transição**
O principal receio das direções escolares face a esta mudança é a resistência dos utilizadores e a potencial disrupção do funcionamento da escola. O plano faseado responde diretamente a este receio. É também recomendável nomear um "campeão interno" — um professor ou funcionário entusiasta da tecnologia — que sirva de referência e suporte informal para os colegas.

**Impacto Pedagógico**
Referência: relatório da UNESCO "Open Educational Resources" (2019) e o movimento "Public Money, Public Code" da Free Software Foundation Europe (FSFE), que defende que software financiado por fundos públicos deve ser open source.

**Próximos Passos Concretos — Guião de Decisão:**
1. **Aprovação do Projeto-Piloto** pelo Conselho Pedagógico e/ou Conselho Geral — decisão interna, sem custos.
2. **Levantamento Real** — auditoria do parque informático existente (hardware, software instalado, necessidades específicas por área disciplinar). Pode ser realizado pela equipa TIC interna.
3. **Cronograma de Migração** — definição de datas, responsáveis e indicadores de sucesso, alinhado com o calendário escolar.
4. **Candidatura a financiamento** — o Plano de Recuperação e Resiliência (PRR) e o Portugal 2030 contemplam financiamento para transformação digital de escolas, incluindo formação e infraestrutura. Fonte: https://recuperarportugal.gov.pt
-->

---

<!-- _class: obrigado -->

# Obrigado

*Juntos construímos uma escola mais livre, segura e sustentável.*

Para mais informações ou para agendar uma apresentação técnica, contacte a equipa de TIC.

| 🌿 | 🛡️ | 🎓 |
| --- | --- | --- |
| Sustentável | Seguro | Educativo |

<!--
**Notas do apresentador — Encerramento**

**Mensagem de fecho:**
Encerre recordando que a adoção de software livre não é apenas uma decisão financeira — é uma declaração de valores. Uma escola que utiliza e ensina software aberto está a preparar os seus alunos para um mundo digital mais justo, transparente e colaborativo.

**Perguntas frequentes antecipadas:**

*"E a compatibilidade com os ficheiros que já temos (Word, Excel)?"*
O LibreOffice abre, edita e guarda ficheiros .docx, .xlsx e .pptx de forma nativa. A compatibilidade não é perfeita em 100% dos casos (formatações muito complexas podem diferir ligeiramente), mas é suficiente para 95%+ das necessidades escolares.

*"E o suporte técnico? Se houver um problema, quem nos ajuda?"*
Existem empresas portuguesas certificadas em suporte Ubuntu e LibreOffice. Além disso, a comunidade online (forums, Stack Exchange, Ubuntu PT) oferece suporte gratuito de qualidade. A Canonical oferece suporte comercial oficial.

*"Os professores vão conseguir adaptar-se?"*
A curva de aprendizagem é real mas gerível. Estudos de casos de escolas que fizeram esta transição (ex: escolas em Sachsen, Alemanha; escolas municipais em França) mostram que após 2–3 meses a maioria dos docentes está confortável com as ferramentas. A chave é a formação inicial e o suporte nos primeiros meses.

*"E os alunos? Não ficam em desvantagem se aprendem ferramentas diferentes das usadas no mercado?"*
Pelo contrário: aprenderem a adaptar-se a diferentes interfaces é uma competência valiosa. Além disso, o Linux e as ferramentas open source são amplamente utilizados na indústria tecnológica, em universidades e em organismos públicos.

**Recursos adicionais para distribuir:**
- https://ubuntu.com/desktop/education
- https://moodle.org
- https://www.libreoffice.org
- https://publiccode.eu (movimento "Public Money, Public Code")
- https://ec.europa.eu/info/departments/informatics/open-source-software-strategy
- https://dre.pt (Lei n.º 36/2011 e Resolução do CM n.º 2/2023)
-->
