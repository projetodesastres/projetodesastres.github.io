---
layout: page
title: CalNatBio.jl
description: Aplicativo de calibração de equações de biomassa em florestas nativas
img: assets/img/calnatbio.png
importance: 1
category: work
---

<style>
.calnat-hero{
  display:grid;
  grid-template-columns:1.05fr .95fr;
  gap:42px;
  align-items:center;
  margin:35px 0 70px;
}

.calnat-hero-img img{
  width:100%;
  border-radius:22px;
  box-shadow:0 8px 28px rgba(0,0,0,.22);
}

.calnat-hero-text{
  border-left:7px solid #126b4c;
  padding-left:34px;
}

.calnat-label{
  display:inline-flex;
  align-items:center;
  gap:8px;
  color:#126b4c;
  font-weight:800;
  text-transform:uppercase;
  letter-spacing:.08em;
  font-size:.85rem;
  margin-bottom:12px;
}

.calnat-hero-text h1{
  margin-top:0 !important;
  margin-bottom:18px;
  font-size:3rem !important;
  color:#123b2b;
}

.calnat-hero-text p{
  font-size:1.18rem !important;
  line-height:1.85;
}

.calnat-actions{
  display:flex;
  flex-wrap:wrap;
  gap:14px;
  margin-top:24px;
}

.calnat-btn{
  display:inline-flex;
  align-items:center;
  gap:9px;
  padding:12px 18px;
  border-radius:999px;
  text-decoration:none !important;
  font-weight:800;
  font-size:.95rem;
  transition:.25s ease;
}

.calnat-btn.primary{
  background:#111;
  color:#fff !important;
}

.calnat-btn.secondary{
  background:rgba(18,107,76,.12);
  color:#126b4c !important;
  border:1px solid rgba(18,107,76,.25);
}

.calnat-btn:hover{
  transform:translateY(-2px);
}

.calnat-section{
  margin:75px 0;
}

.calnat-section h2{
  color:#123b2b;
  margin-bottom:20px;
}

.calnat-flow{
  display:flex;
  align-items:center;
  justify-content:center;
  gap:18px;
  margin:35px 0;
  flex-wrap:wrap;
}

.calnat-step{
  text-align:center;
  min-width:145px;
}

.calnat-step-icon{
  width:76px;
  height:76px;
  margin:0 auto 10px;
  border-radius:50%;
  background:rgba(18,107,76,.12);
  display:flex;
  align-items:center;
  justify-content:center;
  color:#126b4c;
  font-size:1.8rem;
  border:1px solid rgba(18,107,76,.22);
}

.calnat-step strong{
  display:block;
  font-size:1rem;
  color:#123b2b;
}

.calnat-arrow{
  font-size:1.8rem;
  color:#126b4c;
  opacity:.8;
}

.calnat-tags{
  display:flex;
  flex-wrap:wrap;
  gap:12px;
  margin-top:20px;
}

.calnat-tag{
  display:inline-flex;
  align-items:center;
  gap:8px;
  padding:10px 14px;
  border-radius:999px;
  background:rgba(255,255,255,.75);
  border:1px solid rgba(18,107,76,.18);
  color:#123b2b;
  font-weight:800;
  box-shadow:0 3px 10px rgba(0,0,0,.08);
}

.calnat-apps{
  display:grid;
  grid-template-columns:repeat(3,1fr);
  gap:24px;
  margin-top:28px;
}

.calnat-app{
  display:flex;
  gap:16px;
  align-items:flex-start;
  padding:8px 0;
  border-bottom:1px solid rgba(18,107,76,.18);
}

.calnat-app i{
  color:#126b4c;
  font-size:1.5rem;
  margin-top:5px;
}

.calnat-app strong{
  display:block;
  color:#123b2b;
  font-size:1.12rem;
  margin-bottom:4px;
}

.calnat-app span{
  font-size:1rem;
  line-height:1.55;
}

.calnat-gallery{
  display:grid;
  grid-template-columns:repeat(3,1fr);
  gap:24px;
  margin-top:30px;
}

.calnat-shot{
  position:relative;
}

.calnat-shot img{
  width:100%;
  border-radius:18px;
  box-shadow:0 6px 22px rgba(0,0,0,.18);
}

.calnat-shot-caption{
  margin-top:12px;
  padding-left:14px;
  border-left:4px solid #126b4c;
}

.calnat-shot-caption strong{
  display:block;
  color:#123b2b;
  font-size:1.05rem;
}

.calnat-shot-caption span{
  font-size:.95rem;
  line-height:1.5;
}

.calnat-github-strip{
  margin:75px 0;
  padding:34px 40px;
  border-top:2px solid rgba(18,107,76,.35);
  border-bottom:2px solid rgba(18,107,76,.35);
  display:flex;
  justify-content:space-between;
  align-items:center;
  gap:30px;
}

.calnat-github-strip i{
  font-size:3rem;
  color:#111;
}

.calnat-github-strip h2{
  margin:0 0 8px 0;
}

.calnat-github-strip p{
  margin:0;
  font-size:1.08rem !important;
}

.calnat-certificate{
  margin:70px auto 40px;
  max-width:980px;
  text-align:center;
  padding:42px;
  border:2px solid rgba(18,107,76,.35);
  outline:8px solid rgba(255,255,255,.5);
  background:linear-gradient(135deg, rgba(255,255,255,.9), rgba(239,247,239,.75));
  box-shadow:0 8px 28px rgba(0,0,0,.16);
}

.calnat-certificate .seal{
  width:74px;
  height:74px;
  margin:0 auto 16px;
  border-radius:50%;
  background:#126b4c;
  color:#fff;
  display:flex;
  align-items:center;
  justify-content:center;
  font-size:2rem;
}

.calnat-certificate h2{
  margin-top:0;
  text-transform:uppercase;
  letter-spacing:.06em;
}

.calnat-registro{
  font-size:1.7rem !important;
  font-weight:900;
  color:#126b4c;
  text-align:center !important;
  margin:18px 0 28px;
}

.calnat-cert-img img{
  max-width:88%;
  border-radius:14px;
  box-shadow:0 6px 22px rgba(0,0,0,.18);
}

@media(max-width:1000px){
  .calnat-hero{
    display:flex;
    flex-direction:column;
    gap:28px;
}

.calnat-github-strip .calnat-btn{
    margin:0 auto;
}

.calnat-github-strip > i{
    align-self:center;
    margin:0 auto;
}

.calnat-github-strip{
    flex-direction:column;
    align-items:center;
    justify-content:center;
    text-align:center;
}

.calnat-github-strip h2,
.calnat-github-strip p{
    text-align:center;
}

.calnat-hero-img{
    order:1;
}

.calnat-hero-text{
    order:2;
    border-left:none;
    border-top:5px solid #126b4c;
    padding-left:0;
    padding-top:22px;
}

.calnat-hero-text h1{
    font-size:2rem !important;
    text-align:center;
}

.calnat-label{
    justify-content:center;
}

.calnat-hero-text p{
    font-size:1rem !important;
    text-align:justify;
}

.calnat-actions{
    justify-content:center;
}

.calnat-hero-img img{
    max-width:320px;
    display:block;
    margin:0 auto;
}

.calnat-apps,
.calnat-gallery{
    grid-template-columns:1fr;
}

  .calnat-github-strip{
    flex-direction:column;
    align-items:flex-start;
  }

  .calnat-arrow{
    display:none;
  }
}
</style>

<section class="calnat-hero">

  <div class="calnat-hero-img">
    <img src="{{ '/assets/img/calnatbio.png' | relative_url }}" alt="Interface do CalNatBio.jl">
    <div class="caption">
      Interface do aplicativo CalNatBio.jl.
    </div>
  </div>

  <div class="calnat-hero-text">

    <div class="calnat-label">
      <i class="fas fa-tree"></i>
      Software científico florestal
    </div>

    <h1>CalNatBio.jl</h1>

    <p>
      O <strong>CalNatBio.jl</strong> é um aplicativo científico desenvolvido para auxiliar na calibração de equações alométricas de biomassa em florestas nativas do Sul do Brasil.
    </p>

    <p>
      A ferramenta integra biometria florestal, modelagem estatística e modelos de efeitos mistos em uma plataforma voltada à estimativa de biomassa e carbono em ecossistemas florestais nativos.
    </p>

    <div class="calnat-actions">

      <a class="calnat-btn primary" href="https://github.com/renilsonlisboa/CalNatBio.jl" target="_blank">
        <i class="fab fa-github"></i>
        GitHub
      </a>

      <a class="calnat-btn secondary" href="https://acervodigital.ufpr.br/xmlui/handle/1884/95315" target="_blank">
        <i class="fas fa-graduation-cap"></i>
        Tese de doutorado
      </a>

      <a class="calnat-btn secondary" href="https://creaweb3.crea-pr.org.br/webcrea/biblioteca_virtual/arquivos_BV/2025/36_TCC-Renilson.pdf" target="_blank">
        <i class="fas fa-file-alt"></i>
        TCC
      </a>

    </div>

  </div>

</section>

<section class="calnat-section">

  <h2>Fluxo de calibração</h2>

  <p>
    O aplicativo organiza o processo de calibração em uma sequência lógica, desde a informação de campo até a obtenção de modelos calibrados para estimativa de biomassa acima do solo.
  </p>

  <div class="calnat-flow">

    <div class="calnat-step">
      <div class="calnat-step-icon">
        <i class="fas fa-tree"></i>
      </div>
      <strong>Inventário</strong>
    </div>

    <div class="calnat-arrow">→</div>

    <div class="calnat-step">
      <div class="calnat-step-icon">
        <i class="fas fa-table"></i>
      </div>
      <strong>Dados de biomassa</strong>
    </div>

    <div class="calnat-arrow">→</div>

    <div class="calnat-step">
      <div class="calnat-step-icon">
        <i class="fas fa-cogs"></i>
      </div>
      <strong>Calibração</strong>
    </div>

    <div class="calnat-arrow">→</div>

    <div class="calnat-step">
      <div class="calnat-step-icon">
        <i class="fas fa-chart-line"></i>
      </div>
      <strong>Modelo misto</strong>
    </div>

    <div class="calnat-arrow">→</div>

    <div class="calnat-step">
      <div class="calnat-step-icon">
        <i class="fas fa-leaf"></i>
      </div>
      <strong>Biomassa estimada</strong>
    </div>

  </div>

</section>

<section class="calnat-section">

  <h2>Recursos técnicos</h2>

  <p>
    O CalNatBio.jl transforma procedimentos estatísticos complexos em uma ferramenta prática para pesquisadores, estudantes e profissionais da área florestal, especialmente em situações com amostras reduzidas.
  </p>

  <div class="calnat-tags">
    <span class="calnat-tag"><i class="fas fa-seedling"></i> Biomassa acima do solo</span>
    <span class="calnat-tag"><i class="fas fa-chart-bar"></i> Modelos de efeitos mistos</span>
    <span class="calnat-tag"><i class="fas fa-database"></i> Pequenas amostras</span>
    <span class="calnat-tag"><i class="fas fa-tree"></i> Florestas nativas</span>
    <span class="calnat-tag"><i class="fas fa-cloud"></i> Carbono florestal</span>
    <span class="calnat-tag"><i class="fas fa-code"></i> Julia Language</span>
  </div>

</section>

<section class="calnat-section">

  <h2>Aplicações do CalNatBio.jl</h2>

  <div class="calnat-apps">

    <div class="calnat-app">
      <i class="fas fa-clipboard-list"></i>
      <div>
        <strong>Inventários florestais</strong>
        <span>Apoio à estimativa de biomassa em levantamentos de campo.</span>
      </div>
    </div>

    <div class="calnat-app">
      <i class="fas fa-chart-line"></i>
      <div>
        <strong>Modelagem estatística</strong>
        <span>Calibração de equações alométricas com efeitos mistos.</span>
      </div>
    </div>

    <div class="calnat-app">
      <i class="fas fa-leaf"></i>
      <div>
        <strong>Carbono florestal</strong>
        <span>Subsídio a estudos de estoque de biomassa e carbono.</span>
      </div>
    </div>

    <div class="calnat-app">
      <i class="fas fa-flask"></i>
      <div>
        <strong>Pesquisa científica</strong>
        <span>Ferramenta aplicada a estudos acadêmicos e experimentais.</span>
      </div>
    </div>

    <div class="calnat-app">
      <i class="fas fa-laptop-code"></i>
      <div>
        <strong>Software aberto</strong>
        <span>Código-fonte disponível para consulta e desenvolvimento.</span>
      </div>
    </div>

    <div class="calnat-app">
      <i class="fas fa-map-marked-alt"></i>
      <div>
        <strong>Florestas nativas</strong>
        <span>Aplicação voltada às formações florestais do Sul do Brasil.</span>
      </div>
    </div>

  </div>

</section>

<section class="calnat-section">

  <h2>Interface e etapas do aplicativo</h2>

  <p>
    As telas do aplicativo organizam o fluxo de trabalho em etapas hierárquicas, permitindo selecionar a tipologia florestal, inserir dados de biomassa e visualizar os resultados da calibração.
  </p>

  <div class="calnat-gallery">

    <div class="calnat-shot">
      <img src="{{ '/assets/img/calnatbio.png' | relative_url }}" alt="Seleção da tipologia no CalNatBio.jl">
      <div class="calnat-shot-caption">
        <strong>Seleção hierárquica</strong>
        <span>Escolha da tipologia florestal para aplicação da calibração.</span>
      </div>
    </div>

    <div class="calnat-shot">
      <img src="{{ '/assets/img/calnatbio2.png' | relative_url }}" alt="Inserção de dados no CalNatBio.jl">
      <div class="calnat-shot-caption">
        <strong>Entrada de dados</strong>
        <span>Inserção das informações de biomassa utilizadas no ajuste.</span>
      </div>
    </div>

    <div class="calnat-shot">
      <img src="{{ '/assets/img/calnatbio3.png' | relative_url }}" alt="Resultados da calibração no CalNatBio.jl">
      <div class="calnat-shot-caption">
        <strong>Resultados</strong>
        <span>Apresentação dos parâmetros e métricas da calibração.</span>
      </div>
    </div>

  </div>

</section>

<section class="calnat-github-strip">

  <div>
    <h2>Código-fonte disponível</h2>
    <p>
      O código do aplicativo <strong>CalNatBio.jl</strong> está disponível publicamente no GitHub.
    </p>
  </div>

  <i class="fab fa-github"></i>

  <a class="calnat-btn primary" href="https://github.com/renilsonlisboa/CalNatBio.jl" target="_blank">
    Acessar repositório
  </a>

</section>

<section class="calnat-certificate">

  <div class="seal">
    <i class="fas fa-certificate"></i>
  </div>

  <h2>Registro do Programa de Computador</h2>

  <p>
    O aplicativo <strong>CalNatBio.jl</strong> possui registro de programa de computador.
  </p>

  <p class="calnat-registro">
    Nº BR512025006124-2
  </p>

  <div class="calnat-cert-img">
    <img src="{{ '/assets/img/cal.png' | relative_url }}" alt="Registro do CalNatBio.jl">
  </div>

</section>