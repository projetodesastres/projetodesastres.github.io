---
layout: page
title: Início
permalink: /
nav: false
---

<style>
  .post {
    padding: 0 !important;
    margin: 0 !important;
    max-width: none !important;
  }

  .post-header {
    display: none !important;
  }

  .container {
    max-width: none !important;
    padding-left: 0 !important;
    padding-right: 0 !important;
  }

  footer {
    display: none !important;
  }

  main {
    padding: 0 !important;
    margin: 0 !important;
  }

  html,
  body {
    margin: 0;
    padding: 0;

    overflow: hidden !important;

    width: 100%;
    height: 100%;
  }

  .home-video-full {
    width: 100vw;
    height: calc(100vh - 72px);
    margin: 0;
    padding: 0;
    overflow: hidden;
    background: #000;
    position: relative;
    left: 50%;
    transform: translateX(-50%);
  }

.hero-background{

    position:absolute;

    inset:0;

    width:100%;

    height:100%;

    object-fit:cover;

    object-position:center;

    display:block;

    z-index:1;

}

  footer {
    display: none !important;
  }

  /* QUADRO INFERIOR DIREITO */

/* ==========================================================
   CARD INSTITUCIONAL
========================================================== */

.hero-info-box{

    position:absolute;

    right:35px;

    bottom:35px;

    width:420px;

    max-width:90vw;

    padding:28px;

    background:rgba(18,59,43,.58);

    backdrop-filter:blur(18px);

    -webkit-backdrop-filter:blur(18px);

    border:1px solid rgba(255,255,255,.15);

    border-radius:18px;

    box-shadow:0 18px 45px rgba(0,0,0,.35);

    z-index:20;

    overflow:hidden;

}

.hero-info-box::before{

    content:"";

    position:absolute;

    left:0;

    top:0;

    width:6px;

    height:100%;

    background:#22d17d;

}

/* ÍCONE */

.hero-badge{

    width:46px;

    height:46px;

    border-radius:50%;

    background:rgba(255,255,255,.10);

    display:flex;

    align-items:center;

    justify-content:center;

    margin-bottom:22px;

}

.hero-badge i{

    color:#7ff0b5;

    font-size:1rem;

}

/* TÍTULO */

.hero-info-box h3{

    margin:0;

    color:#ffffff;

    font-size:2rem;

    font-weight:700;

    line-height:1.25;

    text-transform:uppercase;

}

/* LINHA VERDE */

.hero-divider{

    width:70px;

    height:4px;

    margin:22px 0;

    border-radius:20px;

    background:#26d483;

}

/* ITENS */

.hero-item{

    display:flex;

    align-items:flex-start;

    gap:14px;

    margin-bottom:18px;

}

.hero-item:last-child{

    margin-bottom:0;

}

.hero-item i{

    width:18px;

    margin-top:5px;

    color:#7ff0b5;

}

.hero-item span{

    color:#ffffff;

    font-size:1rem;

    line-height:1.7;

}

.hero-item strong{

    color:#7ff0b5;

    font-weight:700;

}

/* ==========================================================
   LOGO CENTRAL
========================================================== */

.hero-logo{

    position:absolute;

    left:50%;

    top:50%;

    transform:translate(-50%,-50%);

    width:620px;

    max-width:60vw;

    z-index:8;

    animation:logoFloat 6s ease-in-out infinite;

}

.hero-logo img{

    width:100%;

    display:block;

    transition:
        transform .35s ease,
        filter .35s ease;

    filter:drop-shadow(0 18px 35px rgba(0,0,0,.30));

}

.hero-logo:hover img{

    transform:scale(1.05);

    filter:
        drop-shadow(0 22px 45px rgba(0,0,0,.45))
        brightness(1.04);

}

@keyframes logoFloat{

    0%{

        transform:
            translate(-50%,-50%);

    }

    50%{

        transform:
            translate(-50%,-53%);

    }

    100%{

        transform:
            translate(-50%,-50%);

    }

}

@media(max-width:768px){

    .hero-info-box{

        width:92%;

        left:50%;

        right:auto;

        bottom:18px;

        transform:translateX(-50%);

        padding:22px;

    }

    .hero-info-box h3{

        font-size:1.45rem;

    }

    .hero-item span{

        font-size:.92rem;

    }

    .hero-logo{

        width:88vw;
        max-width:480px;
        top:31%;
        left:50%;
        transform:translate(-50%,-50%);

}

}

.hero-effects{

    position:absolute;

    inset:0;

    overflow:hidden;

    z-index:2;

}

/* grade */

.hero-grid{

    position:absolute;

    inset:-200px;

    opacity:.08;

    background-image:

        linear-gradient(rgba(255,255,255,.45) 1px, transparent 1px),

        linear-gradient(90deg, rgba(255,255,255,.45) 1px, transparent 1px);

    background-size:90px 90px;

    animation:gridMove 35s linear infinite;

}

/* brilho */

.hero-light{

    position:absolute;

    inset:-40%;

    background:

        linear-gradient(

            110deg,

            transparent 35%,

            rgba(255,255,255,.18) 50%,

            transparent 65%

        );

    animation:lightMove 12s linear infinite;

}

}

</style>

<section class="home-video-full">

<img
    class="hero-background"
    src="{{ '/assets/img/fundo_mapas.png' | relative_url }}"
    alt="Mapas do projeto">

<div class="hero-effects">

    <div class="hero-grid"></div>

    <div class="hero-light"></div>

</div>

<div class="hero-logo">

    <img
        src="{{ '/assets/img/logo_desastres.png' | relative_url }}"
        alt="Projeto Serra do Mar">

</div>

<div class="hero-info-box">

    <div class="hero-badge">
        <i class="fas fa-university"></i>
    </div>

    <h3>
        UNIVERSIDADE FEDERAL<br>
        DO PARANÁ
    </h3>

    <div class="hero-divider"></div>

    <div class="hero-item">

        <i class="fas fa-flask"></i>

        <span>
            Centro de Excelência em Pesquisa de Biomassa e Carbono
            <strong>BIOFIX</strong>
        </span>

    </div>

    <div class="hero-item">

        <i class="fas fa-map-marker-alt"></i>

        <span>
            Curitiba • Paraná • Brasil
        </span>

    </div>

</div>

</section>

