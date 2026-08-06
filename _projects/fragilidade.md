---
layout: page
title: FRAGILIDADE AMBIENTAL
description: Análise integrada da fragilidade ambiental potencial do Litoral do Paraná.
img: assets/img/fragilidademediaponderada.jpg
importance: 5
category: work
---

<style>

/* ==========================================================
   CONFIGURAÇÕES GERAIS
========================================================== */

.frag-page{
  --frag-verde:#126b4c;
  --frag-verde-escuro:#123b2b;
  --frag-verde-claro:#e8f3ee;
  --frag-texto:#26382f;
  --frag-cinza:#66766e;
  --frag-borda:rgba(18,107,76,.18);
  --frag-sombra:0 14px 38px rgba(16,58,42,.13);

  width:100%;
  color:var(--frag-texto);
}

.frag-page *,
.frag-page *::before,
.frag-page *::after{
  box-sizing:border-box;
}

.frag-section{
  position:relative;
  margin:95px 0;
}

.frag-section-header{
  display:flex;
  align-items:flex-start;
  gap:18px;
  margin-bottom:25px;
}

.frag-section-icon{
  width:58px;
  height:58px;
  flex:0 0 58px;

  display:flex;
  align-items:center;
  justify-content:center;

  border-radius:18px;
  background:linear-gradient(145deg,#126b4c,#0b513a);
  color:white;

  font-size:1.45rem;
  box-shadow:0 10px 24px rgba(18,107,76,.22);
}

.frag-section-title{
  margin:0 !important;
  color:var(--frag-verde-escuro);
  font-size:2.15rem;
  line-height:1.15;
  font-weight:900;
}

.frag-section-kicker{
  display:block;
  margin-bottom:5px;

  color:var(--frag-verde);
  font-size:.78rem;
  font-weight:900;
  text-transform:uppercase;
  letter-spacing:.12em;
}

.frag-section-line{
  width:100%;
  height:1px;
  margin-top:18px;
  background:linear-gradient(
    90deg,
    rgba(18,107,76,.55),
    rgba(18,107,76,.08),
    transparent
  );
}

.frag-section-lead{
  max-width:980px;
  margin:0 0 40px;
  padding:0 0 0 24px;

  border-left:4px solid var(--frag-verde);

  font-size:1.17rem;
  line-height:1.9;
  color:#43564c;
}

/* ==========================================================
   HERO / ABERTURA
========================================================== */

.frag-hero{
  position:relative;
  overflow:hidden;

  display:grid;
  grid-template-columns:1.25fr .75fr;
  gap:45px;
  align-items:center;

  margin:35px 0 90px;
  padding:58px;

  border-radius:32px;

  background:
    linear-gradient(
      120deg,
      rgba(8,57,40,.97),
      rgba(18,107,76,.94) 55%,
      rgba(38,126,88,.90)
    );

  box-shadow:0 24px 55px rgba(12,65,46,.24);
}

.frag-hero::before{
  content:"";
  position:absolute;
  inset:0;

  background:
    radial-gradient(
      circle at 85% 10%,
      rgba(255,255,255,.18),
      transparent 28%
    ),
    radial-gradient(
      circle at 15% 85%,
      rgba(255,255,255,.09),
      transparent 30%
    );

  pointer-events:none;
}

.frag-hero::after{
  content:"";
  position:absolute;
  right:-120px;
  bottom:-170px;

  width:430px;
  height:430px;

  border:70px solid rgba(255,255,255,.055);
  border-radius:50%;

  pointer-events:none;
}

.frag-hero-content,
.frag-hero-data{
  position:relative;
  z-index:2;
}

.frag-eyebrow{
  display:inline-flex;
  align-items:center;
  gap:9px;

  margin-bottom:18px;
  padding:8px 14px;

  border:1px solid rgba(255,255,255,.22);
  border-radius:999px;

  background:rgba(255,255,255,.11);
  backdrop-filter:blur(10px);

  color:#fff;
  font-size:.8rem;
  font-weight:900;
  text-transform:uppercase;
  letter-spacing:.1em;
}

.frag-hero h1{
  max-width:760px;
  margin:0 0 22px !important;

  color:white;
  font-size:3.25rem;
  line-height:1.05;
  font-weight:900;
  letter-spacing:-.025em;
}

.frag-hero-subtitle{
  max-width:760px;
  margin:0;

  color:rgba(255,255,255,.91);
  font-size:1.25rem;
  line-height:1.85;
}

.frag-hero-actions{
  display:flex;
  flex-wrap:wrap;
  gap:14px;
  margin-top:30px;
}

.frag-link{
  display:inline-flex;
  align-items:center;
  gap:10px;

  padding:13px 19px;
  border-radius:13px;

  background:white;
  color:var(--frag-verde-escuro) !important;

  text-decoration:none !important;
  font-weight:900;

  box-shadow:0 9px 22px rgba(0,0,0,.13);
  transition:transform .25s ease, box-shadow .25s ease;
}

.frag-link:hover{
  transform:translateY(-3px);
  box-shadow:0 13px 30px rgba(0,0,0,.18);
}

.frag-link-secundario{
  background:rgba(255,255,255,.12);
  color:white !important;
  border:1px solid rgba(255,255,255,.24);
  backdrop-filter:blur(10px);
}

.frag-hero-data{
  display:grid;
  gap:15px;
}

.frag-stat{
  position:relative;
  overflow:hidden;

  display:grid;
  grid-template-columns:56px 1fr;
  gap:16px;
  align-items:center;

  min-height:92px;
  padding:18px 20px;

  border:1px solid rgba(255,255,255,.18);
  border-radius:20px;

  background:rgba(255,255,255,.12);
  backdrop-filter:blur(14px);

  transition:transform .25s ease, background .25s ease;
}

.frag-stat:hover{
  transform:translateX(-5px);
  background:rgba(255,255,255,.17);
}

.frag-stat-icon{
  width:54px;
  height:54px;

  display:flex;
  align-items:center;
  justify-content:center;

  border-radius:16px;
  background:rgba(255,255,255,.16);

  color:white;
  font-size:1.35rem;
}

.frag-stat-label{
  display:block;
  margin-bottom:3px;

  color:rgba(255,255,255,.78);
  font-size:.82rem;
  font-weight:800;
  text-transform:uppercase;
  letter-spacing:.06em;
}

.frag-stat strong{
  display:block;
  color:white;
  font-size:1.75rem;
  line-height:1.1;
  font-weight:900;
}

/* ==========================================================
   FLUXO METODOLÓGICO
========================================================== */

.frag-flow{
  position:relative;

  display:grid;
  grid-template-columns:repeat(4,1fr);
  gap:0;

  margin-top:50px;
  padding:38px 0 10px;
}

.frag-flow::before{
  content:"";
  position:absolute;
  top:67px;
  left:10%;
  right:10%;

  height:4px;
  border-radius:999px;

  background:linear-gradient(
    90deg,
    #126b4c,
    #279269,
    #126b4c
  );

  box-shadow:0 0 0 7px rgba(18,107,76,.07);
}

.frag-step{
  position:relative;
  z-index:2;

  padding:0 18px;
  text-align:center;
}

.frag-step-circle{
  width:62px;
  height:62px;
  margin:0 auto 22px;

  display:flex;
  align-items:center;
  justify-content:center;

  border:6px solid #e4f1eb;
  border-radius:50%;

  background:linear-gradient(145deg,#126b4c,#0b5039);
  color:white;

  font-size:1.35rem;
  box-shadow:0 9px 24px rgba(18,107,76,.22);

  transition:transform .25s ease;
}

.frag-step:hover .frag-step-circle{
  transform:translateY(-6px) scale(1.05);
}

.frag-step small{
  display:block;
  margin-bottom:6px;

  color:var(--frag-verde);
  font-size:.72rem;
  font-weight:900;
  text-transform:uppercase;
  letter-spacing:.09em;
}

.frag-step strong{
  display:block;
  margin-bottom:7px;

  color:var(--frag-verde-escuro);
  font-size:1.12rem;
  font-weight:900;
}

.frag-step span{
  display:block;
  max-width:210px;
  margin:0 auto;

  color:var(--frag-cinza);
  font-size:.9rem;
  line-height:1.55;
}

/* ==========================================================
   CLASSES DE FRAGILIDADE
========================================================== */

.frag-scale-wrap{
  margin-top:45px;
  padding:34px;

  border:1px solid var(--frag-borda);
  border-radius:25px;

  background:
    linear-gradient(
      145deg,
      rgba(255,255,255,.98),
      rgba(240,247,243,.94)
    );

  box-shadow:var(--frag-sombra);
}

.frag-scale-direction{
  display:flex;
  justify-content:space-between;
  align-items:center;
  gap:20px;

  margin-bottom:17px;

  color:#43564d;
  font-size:.85rem;
  font-weight:900;
  text-transform:uppercase;
  letter-spacing:.07em;
}

.frag-scale-direction-line{
  flex:1;
  height:2px;

  background:linear-gradient(
    90deg,
    #1f7a1f,
    #68b44a,
    #d5ad27,
    #de7628,
    #ae2024
  );
}

.frag-classes{
  display:grid;
  grid-template-columns:repeat(5,1fr);
  gap:0;

  overflow:hidden;
  border-radius:19px;

  box-shadow:0 12px 27px rgba(0,0,0,.14);
}

.frag-class{
  position:relative;

  min-height:128px;
  padding:23px 14px;

  display:flex;
  flex-direction:column;
  align-items:center;
  justify-content:center;

  color:white;
  text-align:center;

  transition:transform .25s ease, filter .25s ease;
}

.frag-class:not(:last-child){
  border-right:1px solid rgba(255,255,255,.34);
}

.frag-class:hover{
  z-index:2;
  transform:scale(1.045);
  filter:brightness(1.07);
}

.frag-class-number{
  width:34px;
  height:34px;
  margin-bottom:9px;

  display:flex;
  align-items:center;
  justify-content:center;

  border-radius:50%;
  background:rgba(255,255,255,.20);
  border:1px solid rgba(255,255,255,.34);

  font-size:.93rem;
  font-weight:900;
}

.frag-class strong{
  display:block;
  font-size:1.23rem;
  font-weight:900;
}

.frag-class span{
  display:block;
  margin-top:6px;

  color:rgba(255,255,255,.92);
  font-size:.87rem;
  font-weight:700;
}

.frag-c1{
  background:linear-gradient(145deg,#176c23,#258e2b);
}

.frag-c2{
  background:linear-gradient(145deg,#4e9d3d,#70bd50);
}

.frag-c3{
  background:linear-gradient(145deg,#c59a18,#dfba31);
}

.frag-c4{
  background:linear-gradient(145deg,#cb641d,#e5832d);
}

.frag-c5{
  background:linear-gradient(145deg,#971a1d,#bc282b);
}

.frag-scale-note{
  display:flex;
  align-items:flex-start;
  gap:12px;

  margin-top:24px;
  padding-top:22px;

  border-top:1px solid rgba(18,107,76,.15);

  color:#4b5f54;
  font-size:.98rem;
  line-height:1.65;
}

.frag-scale-note i{
  margin-top:3px;
  color:var(--frag-verde);
  font-size:1.05rem;
}

/* ==========================================================
   RESPONSIVIDADE DA PRIMEIRA PARTE
========================================================== */

@media(max-width:1000px){

  .frag-hero{
    grid-template-columns:1fr;
    padding:42px 32px;
  }

  .frag-hero h1{
    font-size:2.6rem;
  }

  .frag-flow{
    grid-template-columns:1fr 1fr;
    gap:35px 10px;
  }

  .frag-flow::before{
    display:none;
  }

  .frag-classes{
    grid-template-columns:1fr;
    gap:7px;
    overflow:visible;
    box-shadow:none;
  }

  .frag-class{
    min-height:95px;
    border-radius:15px;
    box-shadow:0 8px 19px rgba(0,0,0,.12);
  }

  .frag-class:not(:last-child){
    border-right:none;
  }
}

@media(max-width:650px){

  .frag-section{
    margin:70px 0;
  }

  .frag-hero{
    margin-top:20px;
    padding:36px 23px;
    border-radius:23px;
  }

  .frag-hero h1{
    font-size:2.18rem;
  }

  .frag-hero-subtitle{
    font-size:1.05rem;
  }

  .frag-hero-actions{
    flex-direction:column;
  }

  .frag-link{
    justify-content:center;
    width:100%;
  }

  .frag-flow{
    grid-template-columns:1fr;
  }

  .frag-scale-wrap{
    padding:22px 17px;
  }

  .frag-scale-direction{
    font-size:.7rem;
  }

  .frag-section-title{
    font-size:1.72rem;
  }

  .frag-section-lead{
    font-size:1.04rem;
  }
}

</style>

<div class="frag-page">

<!-- ========================================================
     ABERTURA
========================================================= -->

<section class="frag-hero">

  <div class="frag-hero-content">

    <div class="frag-eyebrow">
      <i class="fas fa-leaf"></i>
      Análise ambiental integrada
    </div>

    <h1>Fragilidade Ambiental do Litoral do Paraná</h1>

    <p class="frag-hero-subtitle">
      A análise identifica áreas com diferentes níveis de estabilidade
      ambiental, considerando as características do relevo, dos solos e da
      cobertura da superfície.
    </p>

    <p class="frag-hero-subtitle" style="margin-top:14px;">
      A integração dessas informações permite reconhecer setores mais
      suscetíveis à erosão, aos movimentos de massa, às enxurradas e a outros
      processos que podem comprometer a paisagem.
    </p>

    <div class="frag-hero-actions">

    </div>

  </div>

  <div class="frag-hero-data">

    <div class="frag-stat">
      <div class="frag-stat-icon">
        <i class="fas fa-layer-group"></i>
      </div>

      <div>
        <span class="frag-stat-label">Parâmetros integrados</span>
        <strong>3 camadas</strong>
      </div>
    </div>

    <div class="frag-stat">
      <div class="frag-stat-icon">
        <i class="fas fa-sliders-h"></i>
      </div>

      <div>
        <span class="frag-stat-label">Escala de fragilidade</span>
        <strong>Notas de 1 a 5</strong>
      </div>
    </div>

    <div class="frag-stat">
      <div class="frag-stat-icon">
        <i class="fas fa-project-diagram"></i>
      </div>

      <div>
        <span class="frag-stat-label">Modelos comparados</span>
        <strong>2 cenários</strong>
      </div>
    </div>

  </div>

</section>

<!-- ========================================================
     FLUXO METODOLÓGICO
========================================================= -->

<section class="frag-section" id="frag-fluxo">

  <div class="frag-section-header">

    <div class="frag-section-icon">
      <i class="fas fa-route"></i>
    </div>

    <div>
      <span class="frag-section-kicker">Etapas da análise</span>
      <h2 class="frag-section-title">Fluxo metodológico</h2>
      <div class="frag-section-line"></div>
    </div>

  </div>

  <p class="frag-section-lead">
    Cada componente ambiental recebeu uma nota de fragilidade. Em seguida,
    as camadas foram combinadas em ambiente SIG para gerar dois modelos
    finais: um baseado em média aritmética e outro em média ponderada.
  </p>

  <div class="frag-flow">

    <div class="frag-step">

      <div class="frag-step-circle">
        <i class="fas fa-mountain"></i>
      </div>

      <small>Etapa 01</small>
      <strong>Declividade</strong>

      <span>
        Avaliação da influência da inclinação do terreno.
      </span>

    </div>

    <div class="frag-step">

      <div class="frag-step-circle">
        <i class="fas fa-layer-group"></i>
      </div>

      <small>Etapa 02</small>
      <strong>Pedologia</strong>

      <span>
        Classificação da resistência e das características dos solos.
      </span>

    </div>

    <div class="frag-step">

      <div class="frag-step-circle">
        <i class="fas fa-tree"></i>
      </div>

      <small>Etapa 03</small>
      <strong>Uso e ocupação do solo</strong>

      <span>
        Análise da proteção e da transformação da superfície.
      </span>

    </div>

    <div class="frag-step">

      <div class="frag-step-circle">
        <i class="fas fa-map"></i>
      </div>

      <small>Etapa 04</small>
      <strong>Integração em SIG</strong>

      <span>
        Combinação das camadas e geração dos modelos finais.
      </span>

    </div>

  </div>

</section>

<!-- ========================================================
     CLASSES DE FRAGILIDADE
========================================================= -->

<section class="frag-section">

  <div class="frag-section-header">

    <div class="frag-section-icon">
      <i class="fas fa-signal"></i>
    </div>

    <div>
      <span class="frag-section-kicker">Escala de classificação</span>
      <h2 class="frag-section-title">
        Classes de fragilidade ambiental
      </h2>
      <div class="frag-section-line"></div>
    </div>

  </div>

  <p class="frag-section-lead">
    A classificação varia de muito baixa a muito alta. As notas mais elevadas
    representam ambientes menos estáveis e com maior suscetibilidade a
    processos erosivos, enxurradas, movimentos de massa e deslizamentos.
  </p>

  <div class="frag-scale-wrap">

    <div class="frag-scale-direction">

      <span>Maior estabilidade</span>

      <div class="frag-scale-direction-line"></div>

      <span>Maior fragilidade</span>

    </div>

    <div class="frag-classes">

      <div class="frag-class frag-c1">
        <div class="frag-class-number">1</div>
        <strong>Muito baixa</strong>
        <span>Ambiente mais estável</span>
      </div>

      <div class="frag-class frag-c2">
        <div class="frag-class-number">2</div>
        <strong>Baixa</strong>
        <span>Baixa instabilidade</span>
      </div>

      <div class="frag-class frag-c3">
        <div class="frag-class-number">3</div>
        <strong>Média</strong>
        <span>Condição intermediária</span>
      </div>

      <div class="frag-class frag-c4">
        <div class="frag-class-number">4</div>
        <strong>Alta</strong>
        <span>Instabilidade elevada</span>
      </div>

      <div class="frag-class frag-c5">
        <div class="frag-class-number">5</div>
        <strong>Muito alta</strong>
        <span>Ambiente mais suscetível</span>
      </div>

    </div>

    <div class="frag-scale-note">

      <i class="fas fa-info-circle"></i>

      <span>
        A escala funciona como uma legenda contínua: os tons verdes indicam
        maior estabilidade ambiental, enquanto os tons amarelos, laranjas e
        vermelhos representam o aumento progressivo da fragilidade.
      </span>

    </div>

  </div>

</section>

<!-- ========================================================
     ESTILOS — COMPONENTES DA FRAGILIDADE
========================================================= -->

<style>

/* ==========================================================
   ESTRUTURA DOS COMPONENTES
========================================================== */

.frag-componentes{
  display:grid;
  grid-template-columns:repeat(3,minmax(0,1fr));
  gap:26px;
  align-items:stretch;
  margin-top:45px;
}

.frag-componente-card{
  position:relative;
  overflow:hidden;

  display:flex;
  flex-direction:column;

  min-width:0;
  height:100%;

  border:1px solid rgba(18,107,76,.14);
  border-radius:27px;

  background:
    linear-gradient(
      160deg,
      rgba(255,255,255,.99),
      rgba(241,247,244,.97)
    );

  box-shadow:
    0 15px 38px rgba(18,67,48,.12);

  transition:
    transform .35s ease,
    box-shadow .35s ease,
    border-color .35s ease;
}

.frag-componente-card:hover{
  transform:translateY(-9px);

  border-color:rgba(18,107,76,.33);

  box-shadow:
    0 25px 50px rgba(18,67,48,.18);
}

/* Linha superior colorida */

.frag-componente-card::before{
  content:"";
  position:absolute;
  top:0;
  left:0;
  right:0;

  height:7px;

  background:
    linear-gradient(
      90deg,
      #0b513a,
      #16815a,
      #4ba57f
    );

  z-index:2;
}

/* Efeito decorativo de fundo */

.frag-componente-card::after{
  content:"";
  position:absolute;
  top:-85px;
  right:-85px;

  width:190px;
  height:190px;

  border-radius:50%;

  background:
    radial-gradient(
      circle,
      rgba(18,107,76,.10),
      rgba(18,107,76,0) 70%
    );

  pointer-events:none;
}

/* ==========================================================
   CABEÇALHO DOS COMPONENTES
========================================================== */

.frag-componente-header{
  position:relative;
  z-index:1;

  display:flex;
  align-items:flex-start;
  gap:17px;

  padding:31px 27px 19px;
}

.frag-componente-icon{
  width:62px;
  height:62px;
  flex:0 0 62px;

  display:flex;
  align-items:center;
  justify-content:center;

  border-radius:19px;

  background:
    linear-gradient(
      145deg,
      #126b4c,
      #0a4c36
    );

  color:white;
  font-size:1.55rem;

  box-shadow:
    0 11px 24px rgba(18,107,76,.24);

  transition:
    transform .3s ease,
    box-shadow .3s ease;
}

.frag-componente-card:hover .frag-componente-icon{
  transform:translateY(-4px) rotate(-3deg);

  box-shadow:
    0 16px 30px rgba(18,107,76,.30);
}

.frag-componente-heading{
  min-width:0;
  padding-top:2px;
}

.frag-componente-tag{
  display:inline-flex;
  align-items:center;
  gap:6px;

  margin-bottom:7px;

  color:#126b4c;

  font-size:.72rem;
  font-weight:900;
  text-transform:uppercase;
  letter-spacing:.11em;
}

.frag-componente-tag::before{
  content:"";

  width:18px;
  height:3px;

  border-radius:999px;
  background:#126b4c;
}

.frag-componente-card h3{
  margin:0 !important;

  color:#123b2b;

  font-size:1.48rem;
  line-height:1.2;
  font-weight:900;
}

/* ==========================================================
   CONTEÚDO TEXTUAL
========================================================== */

.frag-componente-content{
  display:flex;
  flex-direction:column;
  flex:1;

  padding:0 27px 27px;
}

.frag-componente-text{
  margin:0 0 20px;

  color:#4b5f55;

  font-size:.98rem;
  line-height:1.78;
}

/* Destaques internos */

.frag-destaque{
  position:relative;

  display:flex;
  align-items:flex-start;
  gap:11px;

  min-height:74px;
  margin-bottom:23px;
  padding:15px 16px;

  border-radius:15px;

  font-size:.88rem;
  line-height:1.5;
  font-weight:850;
}

.frag-destaque i{
  flex:0 0 auto;
  margin-top:3px;
  font-size:1rem;
}

.frag-destaque.vermelho{
  border:1px solid rgba(157,35,35,.16);
  background:rgba(178,34,34,.09);
  color:#8d2424;
}

.frag-destaque.laranja{
  border:1px solid rgba(196,99,25,.18);
  background:rgba(222,119,39,.11);
  color:#974a13;
}

.frag-destaque.verde{
  border:1px solid rgba(18,107,76,.18);
  background:rgba(18,107,76,.09);
  color:#126b4c;
}

/* ==========================================================
   ÁREA DO MAPA
========================================================== */

.frag-img-wrap{
  position:relative;
  overflow:hidden;

  width:100%;
  margin-top:auto;

  border:1px solid rgba(18,107,76,.12);
  border-radius:19px;

  background:#eef4f1;

  box-shadow:
    0 10px 24px rgba(14,57,41,.13);
}

.frag-img-wrap::after{
  content:"";
  position:absolute;
  inset:0;

  border-radius:inherit;

  box-shadow:
    inset 0 0 0 1px rgba(255,255,255,.45);

  pointer-events:none;
}

.frag-componente-card .frag-img-wrap img{
  display:block;

  width:100%;
  height:320px;

  padding:8px;

  border-radius:18px;

  background:white;

  object-fit:contain;

  transition:
    transform .45s ease,
    filter .45s ease;
}

.frag-componente-card:hover .frag-img-wrap img{
  transform:scale(1.025);
  filter:saturate(1.04);
}

/* Faixa inferior sobre o mapa */

.frag-map-footer{
  position:absolute;
  left:0;
  right:0;
  bottom:0;

  z-index:3;

  display:flex;
  align-items:center;
  justify-content:space-between;
  gap:10px;

  padding:12px 15px;

  background:
    linear-gradient(
      90deg,
      rgba(8,54,38,.94),
      rgba(18,107,76,.90)
    );

  backdrop-filter:blur(8px);

  color:white;
}

.frag-map-footer span{
  display:flex;
  align-items:center;
  gap:8px;

  color:rgba(255,255,255,.94);

  font-size:.77rem;
  font-weight:800;
  letter-spacing:.02em;
}

.frag-map-footer i{
  font-size:.83rem;
}

/* ==========================================================
   BOTÃO PARA AMPLIAR O MAPA
========================================================== */

.frag-btn-mapa{
  position:absolute;
  top:14px;
  right:14px;

  z-index:5;

  width:45px;
  height:45px;

  display:flex;
  align-items:center;
  justify-content:center;

  border:1px solid rgba(255,255,255,.75);
  border-radius:50%;

  background:rgba(255,255,255,.94);
  backdrop-filter:blur(10px);

  color:#126b4c;

  cursor:pointer;

  box-shadow:
    0 8px 21px rgba(0,0,0,.18);

  transition:
    transform .25s ease,
    background .25s ease,
    box-shadow .25s ease;
}

.frag-btn-mapa:hover{
  transform:scale(1.1) rotate(3deg);

  background:white;

  box-shadow:
    0 12px 26px rgba(0,0,0,.23);
}

.frag-btn-mapa:focus-visible{
  outline:3px solid rgba(18,107,76,.35);
  outline-offset:3px;
}

.frag-btn-mapa svg{
  width:19px;
  height:19px;

  fill:none;
  stroke:currentColor;
}

/* ==========================================================
   BLOCO EXPLICATIVO ABAIXO DOS COMPONENTES
========================================================== */

.frag-componentes-summary{
  position:relative;
  overflow:hidden;

  display:grid;
  grid-template-columns:auto 1fr;
  gap:20px;
  align-items:center;

  margin-top:35px;
  padding:25px 28px;

  border:1px solid rgba(18,107,76,.17);
  border-radius:21px;

  background:
    linear-gradient(
      120deg,
      rgba(232,244,238,.95),
      rgba(250,252,251,.98)
    );

  box-shadow:
    0 10px 28px rgba(18,67,48,.09);
}

.frag-componentes-summary::after{
  content:"";

  position:absolute;
  right:-45px;
  top:-75px;

  width:170px;
  height:170px;

  border:35px solid rgba(18,107,76,.045);
  border-radius:50%;
}

.frag-summary-icon{
  position:relative;
  z-index:2;

  width:55px;
  height:55px;

  display:flex;
  align-items:center;
  justify-content:center;

  border-radius:17px;

  background:#126b4c;
  color:white;

  font-size:1.3rem;

  box-shadow:
    0 10px 22px rgba(18,107,76,.22);
}

.frag-componentes-summary p{
  position:relative;
  z-index:2;

  margin:0;

  color:#40554a;

  font-size:1rem;
  line-height:1.7;
}

.frag-componentes-summary strong{
  color:#123b2b;
}

/* ==========================================================
   RESPONSIVIDADE
========================================================== */

@media(max-width:1150px){

  .frag-componentes{
    grid-template-columns:repeat(2,minmax(0,1fr));
  }

  .frag-componente-card:last-child{
    grid-column:1 / -1;
    max-width:calc(50% - 13px);
    width:100%;
    justify-self:center;
  }
}

@media(max-width:850px){

  .frag-componentes{
    grid-template-columns:1fr;
  }

  .frag-componente-card:last-child{
    grid-column:auto;
    max-width:none;
  }

  .frag-componente-card .frag-img-wrap img{
    height:auto;
    max-height:530px;
  }
}

@media(max-width:650px){

  .frag-componentes{
    gap:21px;
    margin-top:32px;
  }

  .frag-componente-card{
    border-radius:22px;
  }

  .frag-componente-header{
    padding:28px 21px 17px;
  }

  .frag-componente-content{
    padding:0 21px 22px;
  }

  .frag-componente-icon{
    width:54px;
    height:54px;
    flex-basis:54px;

    border-radius:16px;

    font-size:1.3rem;
  }

  .frag-componente-card h3{
    font-size:1.3rem;
  }

  .frag-componente-text{
    font-size:.95rem;
  }

  .frag-componentes-summary{
    grid-template-columns:1fr;
    padding:22px;
  }

  .frag-summary-icon{
    width:49px;
    height:49px;
  }
}

</style>

<!-- ========================================================
     COMPONENTES DA FRAGILIDADE
========================================================= -->

<section class="frag-section">

  <div class="frag-section-header">

    <div class="frag-section-icon">
      <i class="fas fa-layer-group"></i>
    </div>

    <div>

      <span class="frag-section-kicker">
        Base do modelo
      </span>

      <h2 class="frag-section-title">
        Componentes da Fragilidade Ambiental
      </h2>

      <div class="frag-section-line"></div>

    </div>

  </div>

  <p class="frag-section-lead">

    O modelo de fragilidade ambiental foi desenvolvido a partir da integração
    de três componentes fundamentais da paisagem. Cada variável representa um
    controle distinto sobre a estabilidade do ambiente e, quando combinadas,
    permitem representar espacialmente a suscetibilidade do território aos
    processos de degradação.

  </p>

  <div class="frag-componentes">

<!-- ===================================================== -->
<!-- DECLIVIDADE -->
<!-- ===================================================== -->

<div class="frag-componente-card">

<div class="frag-componente-header">

<div class="frag-componente-icon">
<i class="fas fa-mountain"></i>
</div>

<div class="frag-componente-heading">

<div class="frag-componente-tag">
Parâmetro 01
</div>

<h3>Declividade</h3>

</div>

</div>

<div class="frag-componente-content">

<p class="frag-componente-text">

A declividade representa o principal controle topográfico da fragilidade
ambiental. Terrenos planos apresentam maior estabilidade, enquanto áreas
íngremes favorecem processos erosivos, movimentos de massa e
deslizamentos.

</p>

<div class="frag-destaque vermelho">

<i class="fas fa-exclamation-triangle"></i>

<span>

As maiores fragilidades concentram-se nas encostas da Serra do Mar,
onde predominam elevadas declividades.

</span>

</div>

<div class="frag-img-wrap">

<img
src="{{ '/assets/img/DECLIVIDADE.jpg' | relative_url }}"
alt="Mapa de declividade">

<button
class="frag-btn-mapa"
onclick="abrirMapa('{{ '/assets/img/DECLIVIDADE.jpg' | relative_url }}')">

<svg viewBox="0 0 24 24" stroke-width="2">

<path
stroke-linecap="round"
stroke-linejoin="round"
d="M15 3h6m0 0v6m0-6L14 10M9 21H3m0 0v-6m0 6l7-7"/>

</svg>

</button>

<div class="frag-map-footer">

<span>

<i class="fas fa-chart-area"></i>

Controle do relevo

</span>

</div>

</div>

</div>

</div>

<!-- ===================================================== -->
<!-- PEDOLOGIA -->
<!-- ===================================================== -->

<div class="frag-componente-card">

<div class="frag-componente-header">

<div class="frag-componente-icon">
<i class="fas fa-layer-group"></i>
</div>

<div class="frag-componente-heading">

<div class="frag-componente-tag">

Parâmetro 02

</div>

<h3>Pedologia</h3>

</div>

</div>

<div class="frag-componente-content">

<p class="frag-componente-text">

Os diferentes tipos de solos apresentam capacidades distintas de
resistência à erosão. Solos rasos, hidromórficos ou pouco estruturados
elevam significativamente a vulnerabilidade ambiental.

</p>

<div class="frag-destaque laranja">

<i class="fas fa-water"></i>

<span>

Neossolos e Gleissolos apresentam os maiores níveis de fragilidade
ambiental.

</span>

</div>

<div class="frag-img-wrap">

<img
src="{{ '/assets/img/fragilidadepedologia.jpg' | relative_url }}"
alt="Mapa de pedologia">

<button
class="frag-btn-mapa"
onclick="abrirMapa('{{ '/assets/img/fragilidadepedologia.jpg' | relative_url }}')">

<svg viewBox="0 0 24 24" stroke-width="2">

<path
stroke-linecap="round"
stroke-linejoin="round"
d="M15 3h6m0 0v6m0-6L14 10M9 21H3m0 0v-6m0 6l7-7"/>

</svg>

</button>

<div class="frag-map-footer">

<span>

<i class="fas fa-globe-americas"></i>

Controle dos solos

</span>

</div>

</div>

</div>

</div>

<!-- ===================================================== -->
<!-- USO DO SOLO -->
<!-- ===================================================== -->

<div class="frag-componente-card">

<div class="frag-componente-header">

<div class="frag-componente-icon">
<i class="fas fa-tree"></i>
</div>

<div class="frag-componente-heading">

<div class="frag-componente-tag">

Parâmetro 03

</div>

<h3>Uso e Ocupação do Solo</h3>

</div>

</div>

<div class="frag-componente-content">

<p class="frag-componente-text">

A cobertura da superfície atua diretamente na proteção do solo.
Ecossistemas naturais reduzem a fragilidade, enquanto áreas urbanizadas,
mineração e solo exposto favorecem a degradação ambiental.

</p>

<div class="frag-destaque verde">

<i class="fas fa-leaf"></i>

<span>

A vegetação nativa representa um importante fator de proteção da
paisagem.

</span>

</div>

<div class="frag-img-wrap">

<img
src="{{ '/assets/img/fragilidadeusosolo.jpg' | relative_url }}"
alt="Mapa de uso do solo">

<button
class="frag-btn-mapa"
onclick="abrirMapa('{{ '/assets/img/fragilidadeusosolo.jpg' | relative_url }}')">

<svg viewBox="0 0 24 24" stroke-width="2">

<path
stroke-linecap="round"
stroke-linejoin="round"
d="M15 3h6m0 0v6m0-6L14 10M9 21H3m0 0v-6m0 6l7-7"/>

</svg>

</button>

<div class="frag-map-footer">

<span>

<i class="fas fa-seedling"></i>

Cobertura da superfície

</span>

</div>

</div>

</div>

</div>

</div>

<div class="frag-componentes-summary">

<div class="frag-summary-icon">

<i class="fas fa-lightbulb"></i>

</div>

<p>

<strong>Interpretação do modelo:</strong>

Cada variável controla um aspecto distinto da estabilidade ambiental.
A combinação entre relevo, solos e cobertura da superfície permite
representar de forma integrada o comportamento da paisagem frente aos
processos erosivos e aos desastres.

</p>

</div>

</section>

<!-- ========================================================
     ESTILOS — INTEGRAÇÃO E MODELAGEM FINAL
========================================================= -->

<style>

/* ==========================================================
   PAINEL DE RESULTADOS PRINCIPAIS
========================================================== */

.frag-results-panel{
  position:relative;
  overflow:hidden;

  display:grid;
  grid-template-columns:1.25fr .75fr;
  gap:30px;
  align-items:center;

  margin:42px 0 38px;
  padding:36px;

  border:1px solid rgba(18,107,76,.16);
  border-radius:27px;

  background:
    linear-gradient(
      125deg,
      rgba(235,246,240,.98),
      rgba(255,255,255,.98)
    );

  box-shadow:
    0 16px 40px rgba(18,67,48,.11);
}

.frag-results-panel::before{
  content:"";

  position:absolute;
  top:-120px;
  right:-80px;

  width:300px;
  height:300px;

  border:55px solid rgba(18,107,76,.045);
  border-radius:50%;

  pointer-events:none;
}

.frag-results-intro{
  position:relative;
  z-index:2;
}

.frag-results-label{
  display:inline-flex;
  align-items:center;
  gap:8px;

  margin-bottom:12px;
  padding:7px 12px;

  border-radius:999px;

  background:rgba(18,107,76,.10);
  color:#126b4c;

  font-size:.75rem;
  font-weight:900;
  text-transform:uppercase;
  letter-spacing:.09em;
}

.frag-results-intro h3{
  margin:0 0 13px !important;

  color:#123b2b;

  font-size:1.75rem;
  line-height:1.25;
  font-weight:900;
}

.frag-results-intro p{
  max-width:720px;
  margin:0;

  color:#4b5f55;

  font-size:1rem;
  line-height:1.8;
}

/* Indicadores principais */

.frag-results-stats{
  position:relative;
  z-index:2;

  display:grid;
  grid-template-columns:1fr 1fr;
  gap:14px;
}

.frag-result-stat{
  min-height:124px;
  padding:20px;

  display:flex;
  flex-direction:column;
  justify-content:center;

  border:1px solid rgba(18,107,76,.14);
  border-radius:19px;

  background:rgba(255,255,255,.92);

  box-shadow:
    0 9px 23px rgba(18,67,48,.09);

  transition:
    transform .25s ease,
    box-shadow .25s ease;
}

.frag-result-stat:hover{
  transform:translateY(-5px);

  box-shadow:
    0 14px 28px rgba(18,67,48,.14);
}

.frag-result-stat span{
  display:block;
  margin-bottom:5px;

  color:#68796f;

  font-size:.74rem;
  font-weight:900;
  text-transform:uppercase;
  letter-spacing:.07em;
}

.frag-result-stat strong{
  display:block;

  color:#126b4c;

  font-size:2rem;
  line-height:1;
  font-weight:900;
}

.frag-result-stat small{
  display:block;
  margin-top:7px;

  color:#52665b;

  font-size:.79rem;
  line-height:1.35;
}

/* ==========================================================
   COMPARAÇÃO DOS MODELOS
========================================================== */

.frag-modelo-comparativo{
  display:grid;
  grid-template-columns:repeat(2,minmax(0,1fr));
  gap:28px;
  align-items:stretch;

  margin-top:32px;
}

.frag-modelo-card{
  position:relative;
  overflow:hidden;

  display:flex;
  flex-direction:column;

  min-width:0;
  height:100%;

  border:1px solid rgba(18,107,76,.15);
  border-radius:28px;

  background:
    linear-gradient(
      160deg,
      rgba(255,255,255,.99),
      rgba(241,247,244,.97)
    );

  box-shadow:
    0 16px 40px rgba(18,67,48,.12);

  transition:
    transform .35s ease,
    box-shadow .35s ease,
    border-color .35s ease;
}

.frag-modelo-card:hover{
  transform:translateY(-8px);

  border-color:rgba(18,107,76,.32);

  box-shadow:
    0 25px 52px rgba(18,67,48,.18);
}

/* Modelo principal */

.frag-modelo-card.principal{
  border:2px solid rgba(18,107,76,.32);

  box-shadow:
    0 18px 45px rgba(18,107,76,.17);
}

.frag-modelo-card.principal::before{
  content:"Modelo de referência";

  position:absolute;
  top:18px;
  right:-39px;

  z-index:5;

  width:160px;
  padding:7px 5px;

  transform:rotate(42deg);

  background:#126b4c;
  color:white;

  text-align:center;
  font-size:.61rem;
  font-weight:900;
  text-transform:uppercase;
  letter-spacing:.06em;

  box-shadow:0 5px 13px rgba(0,0,0,.17);
}

/* Faixa superior */

.frag-modelo-top{
  position:relative;
  overflow:hidden;

  padding:31px 30px 27px;

  background:
    linear-gradient(
      130deg,
      #103f2f,
      #126b4c
    );

  color:white;
}

.frag-modelo-card:not(.principal) .frag-modelo-top{
  background:
    linear-gradient(
      130deg,
      #3d5148,
      #62736a
    );
}

.frag-modelo-top::after{
  content:"";

  position:absolute;
  right:-55px;
  bottom:-90px;

  width:190px;
  height:190px;

  border:35px solid rgba(255,255,255,.06);
  border-radius:50%;
}

.frag-modelo-kicker{
  position:relative;
  z-index:2;

  display:inline-flex;
  align-items:center;
  gap:7px;

  margin-bottom:12px;

  color:rgba(255,255,255,.78);

  font-size:.72rem;
  font-weight:900;
  text-transform:uppercase;
  letter-spacing:.1em;
}

.frag-modelo-top h3{
  position:relative;
  z-index:2;

  margin:0 0 9px !important;

  color:white;

  font-size:1.85rem;
  line-height:1.15;
  font-weight:900;
}

.frag-modelo-top p{
  position:relative;
  z-index:2;

  margin:0;

  color:rgba(255,255,255,.84);

  font-size:.92rem;
  line-height:1.6;
}

/* Corpo do modelo */

.frag-modelo-body{
  display:flex;
  flex-direction:column;
  flex:1;

  padding:27px 28px 29px;
}

.frag-modelo-description{
  margin:0 0 21px;

  color:#4a5e53;

  font-size:.98rem;
  line-height:1.78;
}

/* Indicador numérico */

.frag-modelo-number{
  display:grid;
  grid-template-columns:auto 1fr;
  gap:15px;
  align-items:center;

  margin-bottom:22px;
  padding:17px 18px;

  border:1px solid rgba(18,107,76,.15);
  border-radius:17px;

  background:rgba(18,107,76,.065);
}

.frag-modelo-card:not(.principal) .frag-modelo-number{
  border-color:rgba(79,98,88,.16);
  background:rgba(79,98,88,.07);
}

.frag-modelo-number strong{
  display:block;

  color:#126b4c;

  font-size:2.15rem;
  line-height:1;
  font-weight:900;
}

.frag-modelo-card:not(.principal) .frag-modelo-number strong{
  color:#4a6256;
}

.frag-modelo-number span{
  display:block;

  color:#53675c;

  font-size:.85rem;
  line-height:1.45;
  font-weight:750;
}

/* Lista de características */

.frag-modelo-list{
  display:grid;
  gap:10px;

  margin:0 0 24px;
  padding:0;

  list-style:none;
}

.frag-modelo-list li{
  display:flex;
  align-items:flex-start;
  gap:10px;

  color:#4b5f55;

  font-size:.9rem;
  line-height:1.55;
}

.frag-modelo-list i{
  flex:0 0 auto;
  margin-top:4px;

  color:#126b4c;
}

.frag-modelo-card:not(.principal) .frag-modelo-list i{
  color:#64786c;
}

/* ==========================================================
   MAPAS DOS MODELOS
========================================================== */

.frag-modelo-card .frag-img-wrap{
  margin-top:auto;
}

.frag-modelo-card .frag-img-wrap img{
  display:block;

  width:100%;
  height:425px;

  padding:9px;

  border-radius:18px;

  background:white;

  object-fit:contain;

  transition:
    transform .45s ease,
    filter .45s ease;
}

.frag-modelo-card:hover .frag-img-wrap img{
  transform:scale(1.018);
  filter:saturate(1.04);
}

.frag-modelo-card .frag-map-footer{
  padding:13px 15px;
}

/* ==========================================================
   SÍNTESE COMPARATIVA
========================================================== */

.frag-comparison-summary{
  display:grid;
  grid-template-columns:auto 1fr;
  gap:20px;
  align-items:flex-start;

  margin-top:32px;
  padding:25px 28px;

  border-left:5px solid #126b4c;
  border-radius:0 19px 19px 0;

  background:
    linear-gradient(
      90deg,
      rgba(18,107,76,.09),
      rgba(255,255,255,.95)
    );

  box-shadow:
    0 10px 27px rgba(18,67,48,.08);
}

.frag-comparison-summary-icon{
  width:51px;
  height:51px;

  display:flex;
  align-items:center;
  justify-content:center;

  border-radius:16px;

  background:#126b4c;
  color:white;

  font-size:1.2rem;

  box-shadow:
    0 9px 21px rgba(18,107,76,.21);
}

.frag-comparison-summary h4{
  margin:0 0 7px !important;

  color:#123b2b;

  font-size:1.08rem;
  font-weight:900;
}

.frag-comparison-summary p{
  margin:0;

  color:#4a5e53;

  font-size:.96rem;
  line-height:1.7;
}

/* ==========================================================
   RESPONSIVIDADE
========================================================== */

@media(max-width:1050px){

  .frag-results-panel{
    grid-template-columns:1fr;
  }

  .frag-modelo-comparativo{
    grid-template-columns:1fr;
  }

  .frag-modelo-card .frag-img-wrap img{
    height:auto;
    max-height:620px;
  }
}

@media(max-width:650px){

  .frag-results-panel{
    padding:25px 20px;
    border-radius:22px;
  }

  .frag-results-stats{
    grid-template-columns:1fr;
  }

  .frag-modelo-card{
    border-radius:22px;
  }

  .frag-modelo-top{
    padding:28px 22px 23px;
  }

  .frag-modelo-body{
    padding:23px 21px 24px;
  }

  .frag-modelo-top h3{
    font-size:1.55rem;
  }

  .frag-modelo-number{
    grid-template-columns:1fr;
  }

  .frag-comparison-summary{
    grid-template-columns:1fr;
    padding:22px;
  }
 
  .post-header .post-title,
  .frag-section-title,
  .frag-hero h1,
  .frag-results-intro h3,
  .frag-modelo-top h3,
  .frag-componente-card h3,
  .frag-comparison-summary h4{
    text-align:center;
  }

  .frag-section-header{
    justify-content:center;
  }

  .frag-section-header > div:last-child{
    text-align:center;
  }

  .frag-section-line{
    margin-left:auto;
    margin-right:auto;
  }
}

</style>

<!-- ========================================================
     INTEGRAÇÃO E MODELAGEM FINAL
========================================================= -->

<section class="frag-section" id="frag-modelagem">

  <div class="frag-section-header">

    <div class="frag-section-icon">
      <i class="fas fa-project-diagram"></i>
    </div>

    <div>

      <span class="frag-section-kicker">
        Síntese espacial
      </span>

      <h2 class="frag-section-title">
        Integração e Modelagem Final
      </h2>

      <div class="frag-section-line"></div>

    </div>

  </div>

  <p class="frag-section-lead">

    Após a classificação individual dos componentes ambientais, as camadas
    foram integradas em ambiente SIG. Foram gerados dois cenários de
    fragilidade: um modelo por média aritmética, no qual todos os parâmetros
    possuem a mesma influência, e um modelo por média ponderada, cujos pesos
    foram ajustados com base na relação entre os parâmetros ambientais e os
    registros de desastres.

  </p>

  <!-- ======================================================
       RESULTADOS PRINCIPAIS
  ======================================================= -->

  <div class="frag-results-panel">

    <div class="frag-results-intro">

      <div class="frag-results-label">
        <i class="fas fa-chart-pie"></i>
        Resultados principais
      </div>

      <h3>
        A ponderação dos parâmetros alterou a distribuição espacial das
        classes de fragilidade
      </h3>

      <p>

        O modelo ponderado apresentou maior concentração da classe de baixa
        fragilidade, enquanto o modelo aritmético ampliou a participação da
        classe média. Essa diferença demonstra que a atribuição dos pesos
        influencia diretamente a interpretação espacial da estabilidade
        ambiental.

      </p>

    </div>

    <div class="frag-results-stats">

      <div class="frag-result-stat">

        <span>Modelo ponderado</span>

        <strong>69,8%</strong>

        <small>
          da área classificada com baixa fragilidade
        </small>

      </div>

      <div class="frag-result-stat">

        <span>Modelo aritmético</span>

        <strong>28,7%</strong>

        <small>
          da área classificada com fragilidade média
        </small>

      </div>

    </div>

  </div>

  <!-- ======================================================
       COMPARAÇÃO DOS MODELOS
  ======================================================= -->

  <div class="frag-modelo-comparativo">

    <!-- ====================================================
         MÉDIA PONDERADA
    ===================================================== -->

    <article class="frag-modelo-card principal">

      <div class="frag-modelo-top">

        <div class="frag-modelo-kicker">
          <i class="fas fa-balance-scale"></i>
          Modelo calibrado
        </div>

        <h3>Média ponderada</h3>

        <p>
          Integração baseada em pesos diferenciados para cada componente
          ambiental.
        </p>

      </div>

      <div class="frag-modelo-body">

        <p class="frag-modelo-description">

          Neste modelo, a influência de cada variável foi ajustada a partir
          da correlação com os desastres registrados na região.
          Dessa forma, os componentes mais relacionados à ocorrência dos
          eventos receberam maior peso na composição da fragilidade final.

        </p>

        <div class="frag-modelo-number">

          <strong>69,8%</strong>

          <span>
            Predomínio territorial da classe de baixa fragilidade ambiental.
          </span>

        </div>

        <ul class="frag-modelo-list">

          <li>
            <i class="fas fa-check-circle"></i>
            <span>
              Considera diferentes níveis de influência entre os parâmetros.
            </span>
          </li>

          <li>
            <i class="fas fa-check-circle"></i>
            <span>
              Incorpora a relação espacial com registros de desastres.
            </span>
          </li>

          <li>
            <i class="fas fa-check-circle"></i>
            <span>
              Produz uma representação calibrada para as condições regionais.
            </span>
          </li>

        </ul>

        <div class="frag-img-wrap">

          <img
            src="{{ '/assets/img/fragilidademediaponderada.jpg' | relative_url }}"
            alt="Mapa de fragilidade ambiental pelo modelo de média ponderada"
          >

          <button
            class="frag-btn-mapa"
            onclick="abrirMapa('{{ '/assets/img/fragilidademediaponderada.jpg' | relative_url }}')"
            aria-label="Ampliar mapa do modelo de média ponderada"
          >

            <svg viewBox="0 0 24 24" stroke-width="2">

              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                d="M15 3h6m0 0v6m0-6L14 10M9 21H3m0 0v-6m0 6l7-7"
              />

            </svg>

          </button>

          <div class="frag-map-footer">

            <span>
              <i class="fas fa-map-marked-alt"></i>
              Modelo ponderado
            </span>

          </div>

        </div>

      </div>

    </article>

    <!-- ====================================================
         MÉDIA ARITMÉTICA
    ===================================================== -->

    <article class="frag-modelo-card">

      <div class="frag-modelo-top">

        <div class="frag-modelo-kicker">
          <i class="fas fa-equals"></i>
          Modelo comparativo
        </div>

        <h3>Média aritmética</h3>

        <p>
          Integração baseada na mesma influência para todos os componentes.
        </p>

      </div>

      <div class="frag-modelo-body">

        <p class="frag-modelo-description">

          O modelo aritmético atribui o mesmo peso à declividade, à pedologia
          e ao uso e ocupação do solo. Essa abordagem permite avaliar a
          fragilidade sem priorizar nenhum dos parâmetros utilizados na
          análise.

        </p>

        <div class="frag-modelo-number">

          <strong>28,7%</strong>

          <span>
            Participação territorial da classe de fragilidade média.
          </span>

        </div>

        <ul class="frag-modelo-list">

          <li>
            <i class="fas fa-circle"></i>
            <span>
              Todos os parâmetros contribuem igualmente para o resultado.
            </span>
          </li>

          <li>
            <i class="fas fa-circle"></i>
            <span>
              Não utiliza calibração baseada nos registros de desastres.
            </span>
          </li>

          <li>
            <i class="fas fa-circle"></i>
            <span>
              Permite comparar os efeitos da ponderação sobre o mapa final.
            </span>
          </li>

        </ul>

        <div class="frag-img-wrap">

          <img
            src="{{ '/assets/img/fragilidademediaaritmetica.jpg' | relative_url }}"
            alt="Mapa de fragilidade ambiental pelo modelo de média aritmética"
          >

          <button
            class="frag-btn-mapa"
            onclick="abrirMapa('{{ '/assets/img/fragilidademediaaritmetica.jpg' | relative_url }}')"
            aria-label="Ampliar mapa do modelo de média aritmética"
          >

            <svg viewBox="0 0 24 24" stroke-width="2">

              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                d="M15 3h6m0 0v6m0-6L14 10M9 21H3m0 0v-6m0 6l7-7"
              />

            </svg>

          </button>

          <div class="frag-map-footer">

            <span>
              <i class="fas fa-map"></i>
              Modelo aritmético
            </span>

          </div>

        </div>

      </div>

    </article>

  </div>

  <!-- ======================================================
       SÍNTESE DA COMPARAÇÃO
  ======================================================= -->

  <div class="frag-comparison-summary">

    <div class="frag-comparison-summary-icon">
      <i class="fas fa-search-location"></i>
    </div>

    <div>

      <h4>Interpretação comparativa</h4>

      <p>

        A comparação entre os modelos evidencia que a distribuição das
        classes de fragilidade depende do método utilizado para combinar os
        componentes ambientais. O modelo ponderado busca representar com
        maior aderência as condições observadas na região, enquanto o modelo
        aritmético funciona como cenário de referência para avaliar o efeito
        da atribuição de pesos.

      </p>

    </div>

  </div>

</section>

<!-- ========================================================
     LIGHTBOX DOS MAPAS
========================================================= -->

<div id="fragLightbox" class="frag-lightbox" aria-hidden="true">

    <button
        class="frag-lightbox-fechar"
        onclick="fecharMapa()"
        aria-label="Fechar visualização">

        <i class="fas fa-times"></i>

    </button>

    <img
        id="fragLightboxImg"
        src=""
        alt="Mapa ampliado">

</div>

<style>

/* ==========================================================
   LIGHTBOX
========================================================== */

.frag-lightbox{

    position:fixed;
    inset:0;

    display:flex;
    justify-content:center;
    align-items:center;

    padding:40px;

    background:rgba(7,15,12,.93);

    backdrop-filter:blur(8px);

    opacity:0;
    visibility:hidden;

    transition:
        opacity .35s ease,
        visibility .35s ease;

    z-index:99999;

}

.frag-lightbox.ativo{

    opacity:1;
    visibility:visible;

}

.frag-lightbox img{

    max-width:94vw;
    max-height:92vh;

    object-fit:contain;

    border-radius:18px;

    background:white;

    padding:10px;

    box-shadow:
        0 25px 65px rgba(0,0,0,.45);

    transform:scale(.92);

    transition:transform .35s ease;

}

.frag-lightbox.ativo img{

    transform:scale(1);

}

.frag-lightbox-fechar{

    position:absolute;

    top:24px;
    right:26px;

    width:54px;
    height:54px;

    border:none;
    border-radius:50%;

    background:rgba(255,255,255,.14);

    color:white;

    font-size:1.25rem;

    cursor:pointer;

    backdrop-filter:blur(8px);

    transition:
        background .25s ease,
        transform .25s ease;

}

.frag-lightbox-fechar:hover{

    background:rgba(255,255,255,.26);

    transform:rotate(90deg);

}

body.frag-lock{

    overflow:hidden;

}

/* ==========================================================
   ANIMAÇÃO SUAVE DAS SEÇÕES
========================================================== */

.frag-section{

    animation:fragFade .7s ease;

}

@keyframes fragFade{

    from{

        opacity:0;
        transform:translateY(18px);

    }

    to{

        opacity:1;
        transform:none;

    }

}

</style>

<script>

/* ==========================================================
   LIGHTBOX
========================================================== */

const fragLightbox =
    document.getElementById("fragLightbox");

const fragImg =
    document.getElementById("fragLightboxImg");

function abrirMapa(src){

    fragImg.src = src;

    fragLightbox.classList.add("ativo");

    fragLightbox.setAttribute("aria-hidden","false");

    document.body.classList.add("frag-lock");

}

function fecharMapa(){

    fragLightbox.classList.remove("ativo");

    fragLightbox.setAttribute("aria-hidden","true");

    document.body.classList.remove("frag-lock");

    setTimeout(function(){

        fragImg.src="";

    },250);

}

/* ==========================================================
   FECHAR AO CLICAR FORA
========================================================== */

fragLightbox.addEventListener("click",function(e){

    if(e.target===fragLightbox){

        fecharMapa();

    }

});

/* ==========================================================
   TECLA ESC
========================================================== */

document.addEventListener("keydown",function(e){

    if(e.key==="Escape"){

        fecharMapa();

    }

});

/* ==========================================================
   ANIMAÇÃO DOS CARDS AO ENTRAR NA TELA
========================================================== */

const fragObserver = new IntersectionObserver(function(entries){

    entries.forEach(function(entry){

        if(entry.isIntersecting){

            entry.target.animate(

                [

                    {

                        opacity:0,

                        transform:"translateY(30px)"

                    },

                    {

                        opacity:1,

                        transform:"translateY(0)"

                    }

                ],

                {

                    duration:650,

                    easing:"ease-out",

                    fill:"forwards"

                }

            );

            fragObserver.unobserve(entry.target);

        }

    });

},

{

    threshold:.15

});

document.querySelectorAll(

".frag-componente-card,.frag-modelo-card,.frag-result-stat"

).forEach(function(el){

    fragObserver.observe(el);

});

</script>

</div>