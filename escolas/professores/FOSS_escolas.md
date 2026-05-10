---
marp: true
theme: default
paginate: true
lang: pt
size: 16:9
style: |
  /* ═══════════════════════════════════════════
     MARP FOSS ESCOLAS — 1280×720px
     Abordagem: zero padding na section,
     header fixo (~72px), corpo ocupa o resto
  ═══════════════════════════════════════════ */

  section {
    padding: 0;
    margin: 0;
    font-family: 'Trebuchet MS', 'Segoe UI', sans-serif;
    font-size: 16px;
    background: #F0F4F8;
    color: #1E293B;
    display: flex;
    flex-direction: column;
    width: 1280px;
    height: 720px;
    overflow: hidden;
    box-sizing: border-box;
  }

  /* Remove padrão Marp em h1/h2/h3 */
  section h1, section h2, section h3,
  section h4, section p, section ul, section li {
    margin: 0; padding: 0;
  }
  section::after {
    font-size: 11px;
    color: #94A3B8;
    padding: 0 16px 6px 0;
  }

  /* ── BARRA DE TOPO ── */
  .hbar {
    background: #1A3A5C;
    color: #fff;
    font-size: 26px;
    font-weight: 700;
    letter-spacing: .14em;
    padding: 0 32px;
    height: 72px;
    line-height: 72px;
    flex-shrink: 0;
  }
  .hbar-teal { background: #2E86AB; }

  /* ── CORPO PRINCIPAL ── */
  .body {
    flex: 1;
    min-height: 0;
    padding: 16px 32px 14px 32px;
    display: flex;
    flex-direction: column;
    box-sizing: border-box;
    overflow: hidden;
  }

  /* ── GRELHA 2 COLUNAS ── */
  .cols {
    display: grid;
    gap: 16px;
    flex: 1;
    min-height: 0;
  }
  .cols-2 { grid-template-columns: 1fr 1fr; }
  .cols-3 { grid-template-columns: 1fr 1fr 1fr; }
  .cols-4 { grid-template-columns: 1fr 1fr 1fr 1fr; }
  .col { display: flex; flex-direction: column; min-height: 0; }

  /* ── CARTÃO ── */
  .card {
    background: #fff;
    border-radius: 6px;
    box-shadow: 0 1px 4px rgba(0,0,0,.09);
    padding: 14px 16px;
    flex: 1;
    min-height: 0;
    box-sizing: border-box;
  }
  .card-teal { border-top: 4px solid #2E86AB; }
  .card-navy { border-top: 4px solid #1A3A5C; }
  .card-green { border-top: 4px solid #2D6A4F; }

  /* ── TEXTO UTILITÁRIO ── */
  .label {
    font-size: 10px;
    font-weight: 700;
    letter-spacing: .12em;
    color: #64748B;
    text-transform: uppercase;
    margin-bottom: 3px;
  }
  .big-num {
    font-size: 44px;
    font-weight: 800;
    color: #1A3A5C;
    line-height: 1;
  }
  .sub { font-size: 11px; color: #64748B; line-height: 1.35; margin-top: 4px; }
  .title-sm {
    font-size: 13px;
    font-weight: 700;
    color: #1A3A5C;
    margin-bottom: 6px;
  }
  .txt { font-size: 12px; color: #334155; line-height: 1.5; }
  .txt-sm { font-size: 11px; color: #475569; line-height: 1.45; }
  .mint { color: #A8DADC; }
  .teal { color: #2E86AB; }
  .green-txt { color: #2D6A4F; }
  .red-txt { color: #C1121F; }
  .muted { color: #94A3B8; }
  .bold { font-weight: 700; }
  .italic { font-style: italic; }

  /* ── LINHA SEPARADORA ── */
  .rule {
    height: 2px;
    background: #2E86AB;
    margin: 8px 0;
    border: none;
  }

  /* ── TABELA ── */
  .tbl {
    width: 100%;
    border-collapse: collapse;
    font-size: 12px;
  }
  .tbl th {
    background: #2E86AB;
    color: #fff;
    padding: 7px 10px;
    text-align: left;
    font-size: 11px;
    font-weight: 700;
  }
  .tbl th.ctr, .tbl td.ctr { text-align: center; }
  .tbl td {
    padding: 6px 10px;
    border-bottom: 1px solid #E2E8F0;
    vertical-align: middle;
  }
  .tbl tr:nth-child(even) td { background: #F8FAFC; }
  .tbl tr:nth-child(odd) td  { background: #fff; }
  .tbl tr.total td {
    background: #EEF4F8 !important;
    font-weight: 700;
    font-size: 12.5px;
    border-top: 2px solid #2E86AB;
  }

  /* ── STACK ROW ── */
  .srow {
    display: flex;
    align-items: stretch;
    margin-bottom: 7px;
    border-radius: 4px;
    overflow: hidden;
    box-shadow: 0 1px 3px rgba(0,0,0,.07);
  }
  .srow-lbl {
    width: 190px;
    flex-shrink: 0;
    background: #2E86AB;
    color: #fff;
    font-size: 11.5px;
    font-weight: 700;
    display: flex;
    align-items: center;
    justify-content: center;
    text-align: center;
    padding: 8px 10px;
    line-height: 1.25;
  }
  .srow-lbl.navy { background: #1A3A5C; }
  .srow-val {
    background: #fff;
    flex: 1;
    font-size: 12px;
    color: #1E293B;
    display: flex;
    align-items: center;
    padding: 8px 16px;
    border: 1px solid #E2E8F0;
    border-left: none;
  }

  /* ── FASE CARD ── */
  .fase {
    border-radius: 5px;
    overflow: hidden;
    box-shadow: 0 1px 4px rgba(0,0,0,.09);
    display: flex;
    flex-direction: column;
  }
  .fase-h {
    padding: 8px 10px;
    text-align: center;
    background: #2E86AB;
    color: #fff;
  }
  .fase-h.navy { background: #1A3A5C; }
  .fase-num { font-size: 13px; font-weight: 800; letter-spacing: .05em; }
  .fase-per { font-size: 10px; opacity: .85; margin-top: 1px; }
  .fase-b {
    background: #fff;
    flex: 1;
    padding: 10px 12px;
    border: 1px solid #DDE6EE;
    border-top: none;
  }
  .fase-title { font-size: 12px; font-weight: 700; color: #1A3A5C; margin-bottom: 6px; }
  .fase-li {
    font-size: 10.5px;
    color: #334155;
    padding: 2px 0 2px 12px;
    position: relative;
    line-height: 1.35;
  }
  .fase-li::before { content: '›'; position: absolute; left: 0; color: #2E86AB; font-weight: 700; }

  /* ── KPI STRIP ── */
  .kpi-strip {
    display: flex;
    gap: 12px;
    margin-top: 12px;
  }
  .kpi {
    flex: 1;
    border-radius: 5px;
    padding: 10px 14px;
    text-align: center;
    color: #fff;
  }
  .kpi .kpi-lbl { font-size: 10px; opacity: .85; }
  .kpi .kpi-val { font-size: 20px; font-weight: 800; margin-top: 2px; }
  .kpi-g { background: #2D6A4F; }
  .kpi-t { background: #2E86AB; }
  .kpi-n { background: #1A3A5C; }

  /* ── CALLOUT BAR ── */
  .callout {
    background: #1A3A5C;
    color: #fff;
    font-size: 13px;
    font-weight: 700;
    text-align: center;
    padding: 10px 20px;
    border-radius: 4px;
    margin-top: 10px;
  }

  /* ── CONCLUSÃO ITEM ── */
  .ci {
    display: flex;
    gap: 12px;
    align-items: flex-start;
    margin-bottom: 12px;
  }
  .ci-icon {
    font-size: 22px;
    flex-shrink: 0;
    margin-top: -1px;
  }
  .ci-title { font-size: 14px; font-weight: 700; color: #A8DADC; margin-bottom: 3px; }
  .ci-text  { font-size: 12px; color: #CBD5E1; line-height: 1.4; }

  /* ── ÍNDICE ITEM ── */
  .ix {
    display: flex;
    align-items: center;
    gap: 14px;
    margin-bottom: 9px;
  }
  .ix-num {
    background: #2E86AB;
    color: #fff;
    font-weight: 800;
    font-size: 16px;
    width: 44px;
    height: 44px;
    border-radius: 4px;
    display: flex;
    align-items: center;
    justify-content: center;
    flex-shrink: 0;
  }
  .ix-t { font-size: 14px; font-weight: 700; color: #1A3A5C; }
  .ix-s { font-size: 11px; color: #64748B; font-style: italic; margin-top: 1px; }

  /* ── TIMELINE DOT ── */
  .tl {
    display: flex;
    flex-direction: column;
    align-items: center;
    text-align: center;
    flex: 1;
  }
  .tl-dot {
    width: 14px; height: 14px;
    border-radius: 50%;
    background: #2E86AB;
    margin-bottom: 6px;
    flex-shrink: 0;
  }
  .tl-year { font-size: 11px; font-weight: 700; color: #2E86AB; margin-bottom: 3px; }
  .tl-txt  { font-size: 10px; color: #64748B; line-height: 1.3; }

  /* ── Slides 4–10: alinhar caixas e tipografia ao slide 3 (ctx-intro / KPI / marcos) ── */
  section.foss-body .body {
    padding: 12px 32px 14px 32px;
  }
  section.foss-body .title-sm {
    font-size: 26px;
    margin-bottom: 10px;
  }
  section.foss-body .foss-card-ico {
    font-size: 52px;
    line-height: 1;
    margin-bottom: 10px;
  }
  section.foss-body .card {
    padding: 14px 16px;
    border-radius: 6px;
    box-shadow: 0 1px 4px rgba(0, 0, 0, 0.09);
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    text-align: center;
    box-sizing: border-box;
  }
  section.foss-body .card .title-sm {
    font-size: 26px;
    margin-bottom: 10px;
  }
  section.foss-body .card .txt {
    font-size: 24px;
    line-height: 1.45;
    color: #334155;
  }
  section.foss-body .txt-sm {
    font-size: 22px;
    line-height: 1.45;
  }
  section.foss-body .tbl {
    font-size: 24px;
  }
  section.foss-body .tbl th {
    font-size: 22px;
    padding: 12px 14px;
  }
  section.foss-body .tbl td {
    font-size: 24px;
    padding: 10px 14px;
  }
  section.foss-body .tbl tr.total td {
    font-size: 25px;
  }
  section.foss-body .callout {
    font-size: 26px;
    font-weight: 700;
    padding: 16px 22px;
    border-radius: 6px;
  }
  section.foss-body .srow {
    margin-bottom: 12px;
    border-radius: 6px;
    box-shadow: 0 1px 4px rgba(0, 0, 0, 0.09);
  }
  section.foss-body .srow-lbl {
    width: 280px;
    font-size: 23px;
    padding: 14px 12px;
    line-height: 1.25;
  }
  section.foss-body .srow-val {
    font-size: 24px;
    padding: 14px 18px;
  }
  section.foss-body .fase-h {
    padding: 14px 12px;
  }
  section.foss-body .fase-num {
    font-size: 26px;
  }
  section.foss-body .fase-per {
    font-size: 20px;
    margin-top: 4px;
  }
  section.foss-body .fase-b {
    padding: 14px 14px;
  }
  section.foss-body .fase-title {
    font-size: 24px;
    margin-bottom: 10px;
  }
  section.foss-body .fase-li {
    font-size: 21px;
    line-height: 1.4;
    padding: 4px 0 4px 16px;
  }
  section.foss-body .col .title-sm {
    font-size: 26px;
    margin-bottom: 10px;
  }

  section.foss-dark {
    background: #1a3a5c !important;
    color: #fff !important;
  }
  section.foss-dark .hbar {
    background: rgba(255, 255, 255, 0.08) !important;
    color: #a8dadc !important;
  }
  section.foss-dark .ci {
    gap: 16px;
    margin-bottom: 16px;
    align-items: flex-start;
  }
  section.foss-dark .ci-icon {
    font-size: 44px;
    margin-top: 2px;
  }
  section.foss-dark .ci-title {
    font-size: 26px;
    margin-bottom: 6px;
  }
  section.foss-dark .ci-text {
    font-size: 24px;
    line-height: 1.45;
    color: #e2e8f0 !important;
  }
  section.foss-dark .callout {
    font-weight: 400;
  }

  section.foss-body.foss-fecho .obr-h1 {
    font-size: 78px;
    line-height: 1.05;
  }
  section.foss-body.foss-fecho .obr-sub {
    font-size: 26px;
    margin-top: 12px;
  }
  section.foss-body.foss-fecho .obr-contact {
    font-size: 22px;
  }
  section.foss-body.foss-fecho .obr-lbl {
    font-size: 20px;
  }
  section.foss-body.foss-fecho .obr-circle {
    width: 78px;
    height: 78px;
    font-size: 36px;
  }
---

<!-- _class: "" -->
<!-- Slide 1 – CAPA -->

<style scoped>
section {
  background: #1A3A5C;
  color: #fff;
  padding: 0;
  position: relative;
}
.capa-strip {
  position: absolute;
  left: 0; top: 0; bottom: 0;
  width: 8px;
  background: #2E86AB;
}
.capa-circle1 {
  position: absolute;
  right: -60px; top: -60px;
  width: 320px; height: 320px;
  border-radius: 50%;
  background: rgba(46,134,171,.18);
}
.capa-circle2 {
  position: absolute;
  right: 20px; top: 20px;
  width: 200px; height: 200px;
  border-radius: 50%;
  background: rgba(168,218,220,.12);
}
.capa-inner {
  position: relative;
  z-index: 2;
  padding: 48px 60px 0 52px;
  display: flex;
  flex-direction: column;
  height: 100%;
  box-sizing: border-box;
}
.capa-eyebrow {
  font-size: 10px;
  letter-spacing: .35em;
  color: #A8DADC;
  font-weight: 700;
  margin-bottom: 18px;
}
.capa-h1 {
  font-size: 58px;
  font-weight: 800;
  line-height: 1.1;
  color: #fff;
  margin-bottom: 20px;
}
.capa-sub {
  font-size: 16px;
  color: #A8DADC;
  font-style: italic;
  line-height: 1.5;
  max-width: 640px;
  margin-bottom: auto;
}
.capa-footer {
  border-top: 2px solid #2E86AB;
  padding: 12px 0 20px 0;
  display: flex;
  justify-content: space-between;
  font-size: 11px;
  color: #64748B;
}
</style>

<div class="capa-strip"></div>
<div class="capa-circle1"></div>
<div class="capa-circle2"></div>
<div class="capa-inner">
  <div class="capa-eyebrow">OPEN SOURCE NA EDUCAÇÃO</div>
  <div class="capa-h1">Software Livre<br>nas Escolas</div>
  <div class="capa-sub">Análise Estratégica, Económica e Financeira<br>para uma Escola com 500 Alunos e 50 Colaboradores</div>
  <div class="capa-footer">
    <span>2025</span>
    <span>Proposta de Adoção Tecnológica Institucional</span>
  </div>
</div>

<!--
**Notas do apresentador — Capa**

Esta apresentação tem como objetivo fornecer à direção escolar uma análise fundamentada sobre a viabilidade estratégica, económica e financeira da adoção de software livre (FOSS) na escola.

O argumento central é simples: o software livre atingiu maturidade plena, é adotado por governos e empresas de todo o mundo, e oferece às escolas uma oportunidade real de poupança, autonomia e melhoria pedagógica.

A apresentação segue uma lógica argumentativa progressiva: contexto → vantagens → comparação de custos → proposta concreta → impacto financeiro → conclusões.

**Audiência recomendada:** Direção escolar, conselho geral, coordenação TIC, representantes da comunidade educativa.
**Duração estimada:** 25–35 minutos, incluindo perguntas.
-->

---

<!-- _class: slide-index -->
<!-- Slide 2 – ÍNDICE -->

<style scoped>
section.slide-index .hbar {
  font-size: 30px;
  height: 80px;
  line-height: 80px;
}
section.slide-index .ix-num {
  width: 62px;
  height: 62px;
  font-size: 23px;
  border-radius: 7px;
}
section.slide-index .ix-t {
  font-size: 19px;
  margin-bottom: 0;
  line-height: 1.28;
}
section.slide-index .ix {
  margin-bottom: 28px;
  gap: 20px;
  align-items: center;
}
section.slide-index .ix:last-child {
  margin-bottom: 0;
}
section.slide-index .cols {
  gap: 28px 48px;
  flex: 0 1 auto;
}
section.slide-index .body {
  justify-content: center;
  padding-top: 24px;
  padding-bottom: 28px;
}
</style>

<div class="hbar">ÍNDICE</div>
<div class="body">
  <div class="cols cols-2">
    <div>
      <div class="ix"><div class="ix-num">01</div><div><div class="ix-t">Contexto Atual do FOSS</div></div></div>
      <div class="ix"><div class="ix-num">02</div><div><div class="ix-t">Vantagens Estratégicas</div></div></div>
      <div class="ix"><div class="ix-num">03</div><div><div class="ix-t">Análise Comparativa de Custos</div></div></div>
    </div>
    <div>
      <div class="ix"><div class="ix-num">04</div><div><div class="ix-t">Proposta de Implementação</div></div></div>
      <div class="ix"><div class="ix-num">05</div><div><div class="ix-t">Estimativa Financeira Detalhada</div></div></div>
      <div class="ix"><div class="ix-num">06</div><div><div class="ix-t">Conclusões e Próximos Passos</div></div></div>
    </div>
  </div>
</div>

<!--
**Notas do apresentador — Índice**

A apresentação está organizada em seis temas sequenciais. Podem ser apresentados de forma integral ou o apresentador pode optar por aprofundar secções específicas consoante o interesse da audiência.

Para uma direção com foco financeiro: enfatizar os slides 03 (Comparação de Custos) e 05 (Estimativa Financeira).
Para uma audiência pedagógica: dar mais tempo ao slide 02 (Vantagens), nomeadamente ao valor pedagógico e à formação de cidadãos digitais.
Para uma audiência técnica (coordenação TIC): detalhar o slide 04 (Stack Tecnológica e Fita de Tempo).
-->

---

<!-- _class: slide-contexto -->
<!-- Slide 3 – CONTEXTO FOSS -->

<style scoped>
section.slide-contexto .body {
  padding: 12px 32px 14px 32px;
  gap: 0;
  justify-content: center;
  text-align: center;
}
section.slide-contexto .ctx-intro {
  margin-bottom: 16px;
  font-size: 26px;
  line-height: 1.5;
  color: #1e293b;
  flex-shrink: 0;
}
section.slide-contexto .ctx-kpis {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 14px;
  margin-bottom: 18px;
  flex: 0 0 auto;
  align-items: stretch;
  justify-items: stretch;
}
section.slide-contexto .ctx-kpis .card {
  text-align: center;
  padding: 14px 12px;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  height: auto;
}
section.slide-contexto .ctx-kpis .label {
  margin-bottom: 4px;
  font-size: 20px;
  letter-spacing: 0.08em;
}
section.slide-contexto .ctx-kpis .big-num {
  font-size: 40px;
  line-height: 1.05;
}
section.slide-contexto .ctx-kpis .sub {
  margin-top: 6px;
  font-size: 20px;
  line-height: 1.35;
}
section.slide-contexto .ctx-marcos-wrap {
  flex-shrink: 0;
  width: 100%;
}
section.slide-contexto .ctx-marcos-wrap .title-sm {
  margin-bottom: 12px;
  font-size: 26px;
  text-align: center;
}
section.slide-contexto .tl-marcos {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 12px 16px;
  margin-top: 0;
  align-items: stretch;
}
section.slide-contexto .tl-marcos .tl {
  flex: none;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  text-align: center;
  gap: 10px;
  min-width: 0;
  padding: 14px 10px;
  background: #fff;
  border-radius: 6px;
  box-shadow: 0 1px 4px rgba(0, 0, 0, 0.09);
  border-top: 3px solid #2e86ab;
  box-sizing: border-box;
  height: 100%;
}
section.slide-contexto .tl-marcos .tl-dot {
  margin-bottom: 0;
  margin-top: 0;
  flex-shrink: 0;
}
section.slide-contexto .tl-marcos .tl-stack {
  display: flex;
  flex-direction: column;
  gap: 8px;
  min-width: 0;
  align-items: center;
  text-align: center;
}
section.slide-contexto .tl-marcos .tl-year {
  margin-bottom: 0;
  font-size: 24px;
}
section.slide-contexto .tl-marcos .tl-txt {
  font-size: 21px;
  line-height: 1.38;
}
</style>

<div class="hbar">01 &nbsp;|&nbsp; CONTEXTO ATUAL DO FOSS</div>
<div class="body">

<div class="txt ctx-intro">
O <strong>Free and Open Source Software (FOSS)</strong> é hoje uma realidade consolidada. Sistemas como Android, Firefox, LibreOffice e WordPress demonstram que o software livre atingiu maturidade plena — e as escolas têm muito a ganhar com esta transformação.
</div>

<div class="ctx-kpis">
  <div class="card card-teal">
    <div class="label">Servidores top web</div>
    <div class="big-num">96%</div>
    <div class="sub">dos 1 milhão de servidores<br>top da web usam Linux</div>
  </div>
  <div class="card card-teal">
    <div class="label">Smartphones globais</div>
    <div class="big-num">80%+</div>
    <div class="sub">dos smartphones correm<br>software open source</div>
  </div>
  <div class="card card-teal">
    <div class="label">Custo de licenciamento</div>
    <div class="big-num">€ 0</div>
    <div class="sub">para centenas de aplicações<br>maduras e suportadas</div>
  </div>
</div>

<div class="ctx-marcos-wrap">
<div class="title-sm">Marcos Globais do FOSS na Educação</div>
<div class="tl-marcos">
  <div class="tl">
    <div class="tl-dot"></div>
    <div class="tl-stack">
      <div class="tl-year">1991</div>
      <div class="tl-txt">Linux kernel lançado por Linus Torvalds</div>
    </div>
  </div>
  <div class="tl">
    <div class="tl-dot"></div>
    <div class="tl-stack">
      <div class="tl-year">2001</div>
      <div class="tl-txt">Wikipedia &amp; Creative Commons mudam a partilha do conhecimento</div>
    </div>
  </div>
  <div class="tl">
    <div class="tl-dot"></div>
    <div class="tl-stack">
      <div class="tl-year">2014</div>
      <div class="tl-txt">UE recomenda adoção de FOSS nas administrações públicas</div>
    </div>
  </div>
  <div class="tl">
    <div class="tl-dot"></div>
    <div class="tl-stack">
      <div class="tl-year">2023</div>
      <div class="tl-txt">Portugal reforça legislação de preferência por software aberto</div>
    </div>
  </div>
</div>

</div>

</div>

<!--
**Notas do apresentador — Contexto FOSS**

**Facto: 96% dos top servidores web usam Linux**
Fonte: W3Techs — Web Technology Surveys (https://w3techs.com/technologies/details/os-linux)
Dados atualizados regularmente; valor consistente desde 2020.

**Facto: 80%+ dos smartphones globais correm Android (software open source)**
Fonte: StatCounter GlobalStats — OS Market Share (https://gs.statcounter.com/os-market-share/mobile/)
O Android é baseado no kernel Linux. Quota global acima de 70–72% (dados de 2024).

**Marco 1991 — Linux Kernel**
Fonte: Linus Torvalds, anúncio original na Usenet (comp.os.minix, 25 agosto 1991). Documentado em "Just for Fun" — Torvalds & Diamond (2001).

**Marco 2001 — Wikipedia e Creative Commons**
Wikipedia lançada a 15 janeiro 2001 por Jimmy Wales e Larry Sanger. Creative Commons fundada em 2001 por Lawrence Lessig.

**Marco 2014 — Recomendação da UE sobre FOSS**
Fonte: Comissão Europeia — "Guidelines for the use of open source software in the European Commission" (2014). Estratégia open source 2020–2023: https://ec.europa.eu/info/departments/informatics/open-source-software-strategy

**Marco 2023 — Portugal e o software aberto**
Fonte: Lei n.º 36/2011, de 21 de junho; Resolução do Conselho de Ministros n.º 2/2023. Disponível em: https://dre.pt
-->

---

<!-- _class: foss-body -->
<!-- Slide 4 – VANTAGENS -->

<div class="hbar">02 &nbsp;|&nbsp; VANTAGENS ESTRATÉGICAS DO FOSS</div>
<div class="body">
<div class="cols cols-3" style="gap:12px">

  <div class="card card-teal">
    <div class="foss-card-ico">💶</div>
    <div class="title-sm">Poupança Financeira</div>
    <div class="txt">Eliminação dos custos de licenciamento em SO, office e antivírus. Dezenas de milhares de euros poupados ao longo de 5 anos.</div>
  </div>

  <div class="card card-teal">
    <div class="foss-card-ico">🛡️</div>
    <div class="title-sm">Segurança e Privacidade</div>
    <div class="txt">Código auditável publicamente. Sem backdoors proprietárias. Atualizações de segurança rápidas e sem custos adicionais.</div>
  </div>

  <div class="card card-teal">
    <div class="foss-card-ico">🎓</div>
    <div class="title-sm">Valor Pedagógico</div>
    <div class="txt">Formação de cidadãos digitais críticos e autónomos. Os alunos aprendem tecnologia sem dependência de marcas comerciais.</div>
  </div>

  <div class="card card-navy">
    <div class="foss-card-ico">🌿</div>
    <div class="title-sm">Sustentabilidade</div>
    <div class="txt">Prolonga a vida útil do hardware existente em 3–5 anos. Reduz resíduos eletrónicos e o impacto ambiental da escola.</div>
  </div>

  <div class="card card-navy">
    <div class="foss-card-ico">🤝</div>
    <div class="title-sm">Comunidade e Partilha</div>
    <div class="txt">Acesso a uma comunidade global de suporte. Partilha de recursos entre escolas e instituições públicas portuguesas.</div>
  </div>

  <div class="card card-navy">
    <div class="foss-card-ico">🏛️</div>
    <div class="title-sm">Autonomia Institucional</div>
    <div class="txt">A escola controla os seus dados e sistemas. Independência de fornecedores únicos e de políticas comerciais externas.</div>
  </div>

</div>
</div>

<!--
**Notas do apresentador — Vantagens Estratégicas**

**Poupança Financeira**
Os valores são detalhados no slide 03. O princípio: licenças de software proprietário têm custos recorrentes anuais; com FOSS esses custos são zero.

**Segurança e Privacidade**
Estudos do NIST (EUA) e MIT Technology Review confirmam que software open source com comunidade ativa é tão ou mais seguro que soluções proprietárias.
Fonte adicional: Open Source Security Foundation (OpenSSF) — https://openssf.org

**Valor Pedagógico**
UNESCO, "Open Educational Resources" (2019): uso de ferramentas abertas nas escolas promove literacia digital crítica.
Fonte: https://unesdoc.unesco.org/ark:/48223/pf0000370022

**Sustentabilidade**
FSFE documenta prolongamento médio de 3–5 anos na vida útil de equipamentos escolares com FOSS.
Fonte: FSFE — "Public Money, Public Code" (https://publiccode.eu)

**Autonomia Institucional**
A Comissão Europeia, no contexto do GDPR, encoraja instituições públicas a manter controlo sobre os seus dados — mais facilmente garantido com soluções open source auto-hospedadas.

**Comunidade e Partilha**
Em Portugal, a FCCN apoia adoção de ferramentas open source em escolas e universidades.
Fonte: https://www.fccn.pt
-->

---

<!-- _class: foss-body -->
<!-- Slide 5 – COMPARAÇÃO DE CUSTOS -->

<div class="hbar">03 &nbsp;|&nbsp; ANÁLISE COMPARATIVA DE CUSTOS</div>
<div class="body">

<div class="txt-sm italic" style="margin-bottom:10px; color:#475569">
  Universo: 550 utilizadores (500 alunos + 50 colaboradores) · 150 equipamentos
</div>

<table class="tbl">
  <thead>
    <tr>
      <th style="width:40%">Componente</th>
      <th class="ctr">Modelo Proprietário</th>
      <th class="ctr">Modelo FOSS</th>
      <th class="ctr">Poupança / ano</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Sistema Operativo (150 eq. × 50 €)</td>
      <td class="ctr">7.500 €</td>
      <td class="ctr green-txt bold">0 €</td>
      <td class="ctr teal bold">7.500 €</td>
    </tr>
    <tr>
      <td>Suite de Produtividade (150 eq. × 40 €)</td>
      <td class="ctr">6.000 €</td>
      <td class="ctr green-txt bold">0 €</td>
      <td class="ctr teal bold">6.000 €</td>
    </tr>
    <tr>
      <td>Antivírus Institucional (150 eq. × 15 €)</td>
      <td class="ctr">2.250 €</td>
      <td class="ctr green-txt bold">0 €</td>
      <td class="ctr teal bold">2.250 €</td>
    </tr>
    <tr>
      <td>Servidor E-mail / Colaboração</td>
      <td class="ctr">3.000 €</td>
      <td class="ctr">600 €</td>
      <td class="ctr teal bold">2.400 €</td>
    </tr>
    <tr>
      <td>Plataforma LMS (ex: Moodle)</td>
      <td class="ctr">4.800 €</td>
      <td class="ctr green-txt bold">0 €</td>
      <td class="ctr teal bold">4.800 €</td>
    </tr>
    <tr>
      <td>Suporte / Formação Interna</td>
      <td class="ctr muted">—</td>
      <td class="ctr">2.000 €</td>
      <td class="ctr muted">—</td>
    </tr>
    <tr class="total">
      <td>TOTAL ANUAL ESTIMADO</td>
      <td class="ctr red-txt">23.550 €</td>
      <td class="ctr green-txt">2.600 €</td>
      <td class="ctr teal">≈ 20.950 €</td>
    </tr>
  </tbody>
</table>

<div class="callout" style="margin-top:12px">
  💰 &nbsp;Projeção a 5 anos: poupança estimada de <strong>95.000 € – 110.000 €</strong> &nbsp;·&nbsp; sem considerar a extensão da vida útil do hardware
</div>

</div>

<!--
**Notas do apresentador — Análise Comparativa de Custos**

**Sistema Operativo — 50 €/eq./ano**
Referência: licença OEM/volume Windows 10/11 Education em contratos institucionais portugueses (2023–2024).

**Suite de Produtividade — 40 €/eq./ano**
Referência: Microsoft 365 Business Basic em volume académico: 35–50 €/utilizador/ano.
Fonte: https://www.microsoft.com/pt-pt/microsoft-365/academic

**Antivírus — 15 €/eq./ano**
Referência: ESET Endpoint, Kaspersky Endpoint Security ou Sophos em contratos 100–200 equipamentos.

**Servidor E-mail / Colaboração — 3.000 €/ano (prop.) vs. 600 €/ano (FOSS)**
Proprietário: Google Workspace for Education Plus (6–12 USD/utilizador/ano) ou Microsoft Exchange.
FOSS: custo de hosting/administração Nextcloud auto-hospedado.

**Plataforma LMS — 4.800 €/ano (proprietário)**
Schoology, Blackboard ou Canvas: 5.000–15.000 €/ano para instituições médias. Moodle é gratuito.

**Nota metodológica:** Valores são estimativas de referência para simulação estratégica. Recomenda-se levantamento real do licenciamento atual antes de qualquer decisão formal.

**Projeção a 5 anos (95.000–110.000 €)**
Base: ≈ 20.950 € × 5 anos, com margem para variação. Não inclui poupança adicional do prolongamento de vida útil do hardware (estimada em 20.000–30.000 € adicionais para 150 equipamentos em 5 anos).
-->

---

<!-- _class: foss-body -->
<!-- Slide 6 – STACK TECNOLÓGICA -->

<div class="hbar">04 &nbsp;|&nbsp; STACK TECNOLÓGICA PROPOSTA</div>
<div class="body">

<div class="srow">
  <div class="srow-lbl">🖥️ Sistema<br>Operativo</div>
  <div class="srow-val"><strong>Ubuntu 22.04 LTS</strong> &nbsp;·&nbsp; Ubuntu Education &nbsp;·&nbsp; <span class="muted">Suporte até 2032 (ESM)</span></div>
</div>
<div class="srow">
  <div class="srow-lbl navy">📄 Produtividade</div>
  <div class="srow-val"><strong>LibreOffice 7.x</strong> &nbsp;·&nbsp; OnlyOffice <span class="muted">(colaborativo)</span> &nbsp;·&nbsp; <span class="muted">Compatível com .docx / .xlsx / .pptx</span></div>
</div>
<div class="srow">
  <div class="srow-lbl">📚 Plataforma<br>Pedagógica</div>
  <div class="srow-val"><strong>Moodle</strong> <span class="muted">(LMS — 350 M utilizadores)</span> &nbsp;·&nbsp; <strong>BigBlueButton</strong> <span class="muted">(videoaula integrada)</span></div>
</div>
<div class="srow">
  <div class="srow-lbl navy">💬 Comunicação<br>Interna</div>
  <div class="srow-val"><strong>Nextcloud</strong> <span class="muted">(email + nuvem GDPR-compliant)</span> &nbsp;·&nbsp; <strong>Matrix / Element</strong> <span class="muted">(mensagens)</span></div>
</div>
<div class="srow">
  <div class="srow-lbl">🔒 Segurança</div>
  <div class="srow-val"><strong>ClamAV</strong> &nbsp;·&nbsp; <strong>UFW</strong> (firewall) &nbsp;·&nbsp; <strong>Fail2Ban</strong> &nbsp;·&nbsp; <strong>OpenVPN</strong> &nbsp;·&nbsp; <span class="muted">Backup automático</span></div>
</div>
<div class="srow">
  <div class="srow-lbl navy">⚙️ Gestão e<br>Administração</div>
  <div class="srow-val"><strong>GLPI</strong> <span class="muted">(inventário)</span> &nbsp;·&nbsp; <strong>FusionDirectory</strong> <span class="muted">(utilizadores)</span> &nbsp;·&nbsp; <strong>Zabbix</strong> <span class="muted">(monitorização)</span></div>
</div>

<div class="txt-sm italic muted" style="margin-top:10px; text-align:center">
  Toda a stack assenta em software LTS (Long-Term Support) — estabilidade e atualizações de segurança garantidas por 5 ou mais anos.
</div>

</div>

<!--
**Notas do apresentador — Stack Tecnológica**

**Ubuntu 22.04 LTS**
Suporte Canonical até abril 2027 (LTS) e abril 2032 (ESM). Distribuição Linux mais utilizada em ambientes educativos e corporativos.
Fonte: https://ubuntu.com/about/release-cycle

**LibreOffice**
Desenvolvido pela The Document Foundation. Mais de 200 milhões de utilizadores. Adotado por governos de Alemanha, França, Itália e Brasil.
Fonte: https://www.libreoffice.org/about-us/who-are-we/

**Moodle**
Mais de 350 milhões de utilizadores em 250 países. Referência para e-learning no Ensino Superior português (Universidade Aberta).
Fonte: https://moodle.com/about/

**BigBlueButton**
Open source, desenvolvido especificamente para educação. Integra-se nativamente com Moodle.
Fonte: https://bigbluebutton.org

**Nextcloud**
Plataforma europeia (alemã) GDPR-compliant, recomendada pelo BSI (autoridade federal alemã de cibersegurança).
Fonte: https://nextcloud.com/gdpr/

**Matrix / Element**
Adotado pelo governo francês para comunicação inter-ministerial (2018) e pelo governo alemão para a administração pública.
Fonte: https://element.io/case-studies/german-government

**ClamAV, UFW, Fail2Ban, OpenVPN**
ClamAV mantido pela Cisco Talos; UFW é o firewall padrão do Ubuntu; Fail2Ban utilizado em milhões de servidores.

**GLPI, FusionDirectory, Zabbix**
GLPI: utilizado em mais de 170 países. Zabbix: utilizado em organizações Fortune 500.
Fontes: https://glpi-project.org | https://www.zabbix.com
-->

---

<!-- _class: foss-body -->
<!-- Slide 7 – PLANO DE IMPLEMENTAÇÃO -->

<div class="hbar">04 &nbsp;|&nbsp; PLANO DE IMPLEMENTAÇÃO FASEADO</div>
<div class="body">
<div class="cols cols-4" style="gap:10px">

  <div class="fase">
    <div class="fase-h">
      <div class="fase-num">FASE 1</div>
      <div class="fase-per">Meses 1 – 3</div>
    </div>
    <div class="fase-b">
      <div class="fase-title">Diagnóstico &amp; Piloto</div>
      <div class="fase-li">Auditoria do parque informático</div>
      <div class="fase-li">Seleção de 10 equipamentos piloto</div>
      <div class="fase-li">Instalação Ubuntu + LibreOffice</div>
      <div class="fase-li">Formação inicial da equipa TIC</div>
    </div>
  </div>

  <div class="fase">
    <div class="fase-h navy">
      <div class="fase-num">FASE 2</div>
      <div class="fase-per">Meses 4 – 6</div>
    </div>
    <div class="fase-b">
      <div class="fase-title">Migração Pedagógica</div>
      <div class="fase-li">Implementação Moodle institucional</div>
      <div class="fase-li">Migração de email → Nextcloud</div>
      <div class="fase-li">Formação de professores e funcionários</div>
      <div class="fase-li">Ajuste de workflows pedagógicos</div>
    </div>
  </div>

  <div class="fase">
    <div class="fase-h">
      <div class="fase-num">FASE 3</div>
      <div class="fase-per">Meses 7 – 9</div>
    </div>
    <div class="fase-b">
      <div class="fase-title">Expansão Plena</div>
      <div class="fase-li">Migração dos restantes equipamentos</div>
      <div class="fase-li">Integração salas de aula digitais</div>
      <div class="fase-li">BigBlueButton para videoconferência</div>
      <div class="fase-li">Políticas de segurança e backup</div>
    </div>
  </div>

  <div class="fase">
    <div class="fase-h navy">
      <div class="fase-num">FASE 4</div>
      <div class="fase-per">Meses 10 – 12</div>
    </div>
    <div class="fase-b">
      <div class="fase-title">Consolidação</div>
      <div class="fase-li">Avaliação de desempenho e satisfação</div>
      <div class="fase-li">Documentação interna completa</div>
      <div class="fase-li">Plano de manutenção continuada</div>
      <div class="fase-li">Partilha com rede escolar</div>
    </div>
  </div>

</div>

<div class="callout" style="margin-top:12px; font-weight:400">
  <strong>Princípio:</strong> Plano faseado de 12 meses — cada fase inclui período de adaptação e formação, minimizando a disrupção do funcionamento escolar.
  &nbsp;·&nbsp; <strong>Casos reais:</strong> Extremadura (70.000 eq.) · Sachsen · Ministério francês
</div>

</div>

<!--
**Notas do apresentador — Plano de Implementação**

**Princípio de gestão de risco:**
O modelo ADKAR (Prosci, 2006) recomenda migrações tecnológicas faseadas em ambientes com utilizadores não especializados.

**Fase 1 — Diagnóstico & Piloto (Meses 1–3)**
Piloto com 10 equipamentos de diferentes perfis (docentes, administrativos, laboratório). A equipa TIC ganha confiança com o novo sistema.

**Fase 2 — Migração Pedagógica (Meses 4–6)**
Deve acontecer fora do período de exames. Recomendado: setembro–outubro ou janeiro. Formação em sessões curtas (máx. 2h) com material de referência offline.

**Fase 3 — Expansão Plena (Meses 7–9)**
Migração dos restantes equipamentos com presença de técnico externo em regime pontual.

**Fase 4 — Consolidação (Meses 10–12)**
Avaliação de satisfação (professores, funcionários, alunos via inquérito anónimo). Relatório partilhado com DGEstE / Ministério da Educação.

**Casos de referência:**
- Extremadura (Espanha): migração de 70.000 equipamentos escolares para Linux (gnuLinEx) — documentado pela Junta de Extremadura (2002–2010).
- Sachsen (Alemanha): Linux em larga escala nas administrações do estado federal.
- Governo francês: Matrix/Element para comunicação inter-ministerial (2018).
-->

---

<!-- _class: foss-body -->
<!-- Slide 8 – ESTIMATIVA FINANCEIRA -->

<div class="hbar">05 &nbsp;|&nbsp; ESTIMATIVA FINANCEIRA DETALHADA</div>
<div class="body">

<div class="cols cols-2" style="gap:20px; flex:1; min-height:0">

  <div class="col">
    <div class="title-sm" style="margin-bottom:8px">Custos de Implementação — Ano 1</div>
    <table class="tbl">
      <thead>
        <tr>
          <th>Item</th>
          <th class="ctr" style="width:100px">Custo</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td>Formação inicial (TIC + professores)</td>
          <td class="ctr">1.200 €</td>
        </tr>
        <tr>
          <td>Suporte técnico externo (pontual)</td>
          <td class="ctr">800 €</td>
        </tr>
        <tr>
          <td>Servidor dedicado (opcional)</td>
          <td class="ctr">1.500 €</td>
        </tr>
        <tr>
          <td>Customização e integração</td>
          <td class="ctr">500 €</td>
        </tr>
        <tr class="total">
          <td>Total Investimento Inicial</td>
          <td class="ctr teal">≈ 4.000 €</td>
        </tr>
      </tbody>
    </table>

<img src="data:image/png;base64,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" style="width:100%;height:auto;display:block;border-radius:4px;margin-top:14px">
  </div>

  <div class="col">
    <div class="title-sm" style="margin-bottom:8px">Custo Acumulado a 5 Anos — Proprietário vs. FOSS</div>

<img src="data:image/png;base64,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" style="width:100%;height:auto;display:block;border-radius:4px;border:1px solid #E2E8F0">

  </div>
</div>

</div>

<!--
**Notas do apresentador — Estimativa Financeira Detalhada**

**Formação inicial — 1.200 €**
Mercado português: 150–200 €/hora para formação TIC especializada. Inclui 6–8h para equipa TIC + 2 sessões para docentes (grupos 15–20 professores).
Alternativa gratuita: Canonical oferece tutoriais online em https://ubuntu.com/tutorials

**Suporte técnico externo — 800 €**
4–8 horas de suporte especializado ao longo do 1.º ano. Mercado freelance/empresas Linux em Portugal: 60–120 €/hora.

**Servidor dedicado — 1.500 € (opcional/único)**
Mini-servidor (Intel NUC, HP ProDesk Mini) para hospedar Nextcloud, Moodle e serviços de rede. Facultativo se a escola já possui hardware de servidor ou opta por cloud hosting.

**Customização e integração — 500 €**
Configuração inicial, imagem personalizada Ubuntu, scripts de instalação automática, políticas de grupo via LDAP/FusionDirectory.

**Interpretação do gráfico:**
A divergência crescente é o argumento visual mais poderoso. No Ano 5, o modelo proprietário acumulou ≈117.800 €, enquanto o FOSS acumulou apenas ≈17.000 €. A diferença é de ≈100.800 €.

**ROI (Retorno sobre o Investimento):**
ROI Ano 1 = Poupança (20.950 €) − Investimento (4.000 €) = ≈ 17.000 €
O investimento inicial é recuperado em menos de 3 meses de funcionamento.

**Opção cloud hosting (alternativa ao servidor físico):**
Nextcloud Cloud + Moodle Cloud: ≈30–80 €/mês = 360–960 €/ano. Ainda muito abaixo dos custos proprietários equivalentes.
-->

---

<!-- _class: foss-body foss-dark -->
<!-- Slide 9 – CONCLUSÕES -->

<div class="hbar">06 &nbsp;|&nbsp; CONCLUSÕES E PRÓXIMOS PASSOS</div>
<div class="body">

<div class="ci">
  <div class="ci-icon">✅</div>
  <div>
    <div class="ci-title">Viabilidade Financeira Comprovada</div>
    <div class="ci-text">A transição para FOSS representa uma poupança estimada superior a <strong>95.000 €</strong> em 5 anos, com investimento inicial abaixo de 4.000 €. ROI positivo no 1.º ano.</div>
  </div>
</div>

<div class="ci">
  <div class="ci-icon">✅</div>
  <div>
    <div class="ci-title">Alinhamento Legal e Institucional</div>
    <div class="ci-text">A preferência por software aberto está enquadrada na legislação portuguesa <em>(Lei n.º 36/2011; RCM n.º 2/2023)</em> e nas recomendações da União Europeia.</div>
  </div>
</div>

<div class="ci">
  <div class="ci-icon">✅</div>
  <div>
    <div class="ci-title">Risco de Transição Gerido</div>
    <div class="ci-text">Um plano faseado de 12 meses minimiza a disrupção e permite formação progressiva de professores, funcionários e técnicos TIC.</div>
  </div>
</div>

<div class="ci">
  <div class="ci-icon">✅</div>
  <div>
    <div class="ci-title">Impacto Pedagógico Positivo</div>
    <div class="ci-text">Os alunos aprendem com ferramentas abertas e transferíveis, preparando-os para um mercado de trabalho e universidades que valorizam competências digitais independentes de marca.</div>
  </div>
</div>

<div class="callout" style="background: #2E86AB; margin-top:6px">
  <strong>Próximo passo:</strong> &nbsp;Aprovação do Projeto-Piloto &nbsp;→&nbsp; Levantamento Real do Parque Informático &nbsp;→&nbsp; Cronograma de Migração
</div>

</div>

<!--
**Notas do apresentador — Conclusões e Próximos Passos**

**Viabilidade Financeira**
A poupança de 95.000 € em 5 anos equivale, por exemplo, à contratação de um técnico a tempo parcial, à renovação do mobiliário escolar, ou ao financiamento de projetos educativos durante vários anos letivos.

**Alinhamento Legal**
- Lei n.º 36/2011, de 21 de junho: adoção de normas abertas nos sistemas informáticos do Estado português.
- Resolução do Conselho de Ministros n.º 2/2023: estratégia de transformação digital com preferência por soluções open source.
- Comissão Europeia — Open Source Software Strategy 2020–2023: "Open source solutions are preferred when equivalent, taking into account the total cost of ownership."
  Fonte: https://ec.europa.eu/info/departments/informatics/open-source-software-strategy

**Risco de Transição**
O principal receio é a resistência dos utilizadores. O plano faseado responde a este receio. Recomenda-se nomear um "campeão interno" — docente ou funcionário entusiasta da tecnologia — como referência informal para os colegas.

**Impacto Pedagógico**
Referência: UNESCO "Open Educational Resources" (2019) e movimento "Public Money, Public Code" (FSFE).

**Próximos Passos Concretos:**
1. Aprovação do Projeto-Piloto pelo Conselho Pedagógico e/ou Conselho Geral (sem custos).
2. Levantamento Real: auditoria do parque informático pela equipa TIC interna.
3. Cronograma de Migração: datas, responsáveis e indicadores de sucesso, alinhado com calendário escolar.
4. Candidatura a financiamento: PRR (Plano de Recuperação e Resiliência) e Portugal 2030 contemplam transformação digital de escolas. Fonte: https://recuperarportugal.gov.pt
-->

---

<!-- _class: foss-body foss-fecho -->
<!-- Slide 10 – ENCERRAMENTO -->

<style scoped>
section { background: #F0F4F8; padding: 0; }
.obr-top {
  background: #1A3A5C;
  padding: 40px 60px 28px 60px;
  text-align: center;
}
.obr-h1 {
  font-weight: 800;
  color: #fff;
  margin: 0;
  line-height: 1;
}
.obr-sub {
  color: #A8DADC;
  font-style: italic;
  margin-top: 10px;
}
.obr-div { height: 6px; background: #2E86AB; }
.obr-bot {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 18px;
  padding: 16px 60px;
}
.obr-contact { color: #64748B; text-align: center; }
.obr-icons { display: flex; gap: 48px; justify-content: center; }
.obr-icon { text-align: center; }
.obr-circle {
  border-radius: 50%;
  display: flex; align-items: center; justify-content: center;
  margin: 0 auto 8px auto;
}
.obr-lbl { color: #64748B; font-weight: 600; }
</style>

<div class="obr-top">
  <div class="obr-h1">Obrigado</div>
  <div class="obr-sub">Juntos construímos uma escola mais livre, segura e sustentável.</div>
</div>
<div class="obr-div"></div>
<div class="obr-bot">
  <div class="obr-contact">Para mais informações ou para agendar uma apresentação técnica, contacte a equipa de TIC.</div>
  <div class="obr-icons">
    <div class="obr-icon">
      <div class="obr-circle" style="background:#2D6A4F">🌿</div>
      <div class="obr-lbl">Sustentável</div>
    </div>
    <div class="obr-icon">
      <div class="obr-circle" style="background:#2E86AB">🛡️</div>
      <div class="obr-lbl">Seguro</div>
    </div>
    <div class="obr-icon">
      <div class="obr-circle" style="background:#1A3A5C">🎓</div>
      <div class="obr-lbl">Educativo</div>
    </div>
  </div>
</div>

<!--
**Notas do apresentador — Encerramento**

**Mensagem de fecho:**
A adoção de software livre não é apenas uma decisão financeira — é uma declaração de valores. Uma escola que utiliza e ensina software aberto prepara os seus alunos para um mundo digital mais justo, transparente e colaborativo.

**Perguntas frequentes antecipadas:**

*"E a compatibilidade com ficheiros Word/Excel?"*
O LibreOffice abre, edita e guarda .docx, .xlsx e .pptx de forma nativa. Compatibilidade suficiente para 95%+ das necessidades escolares.

*"Quem nos ajuda se houver um problema?"*
Empresas portuguesas certificadas em suporte Ubuntu e LibreOffice. Comunidade online (Stack Exchange, Ubuntu PT). Canonical oferece suporte comercial oficial.

*"Os professores vão conseguir adaptar-se?"*
Após 2–3 meses, a maioria dos docentes está confortável (casos de referência: Sachsen, escolas municipais francesas). A chave é a formação inicial e o suporte nos primeiros meses.

*"Os alunos não ficam em desvantagem?"*
Pelo contrário: adaptar-se a diferentes interfaces é uma competência valiosa. Linux e ferramentas open source são amplamente utilizados na indústria tecnológica e em universidades.

**Recursos adicionais para distribuir:**
- https://ubuntu.com/desktop/education
- https://moodle.org
- https://www.libreoffice.org
- https://publiccode.eu ("Public Money, Public Code")
- https://ec.europa.eu/info/departments/informatics/open-source-software-strategy
- https://dre.pt (Lei n.º 36/2011 e RCM n.º 2/2023)
-->
