---
layout: page
title: MODELO DIGITAL DO TERRENO (MDT)
description: Modelo Digital do Terreno elaborado para análise topográfica da área de estudo.
img: assets/img/map10_MDT.jpg
importance: 3
category: work
---

<style>
.mdt-hero{
  display:grid;
  grid-template-columns:1fr .75fr;
  gap:38px;
  align-items:center;
  margin:35px 0 65px;
}

.mdt-texto{
  border-left:7px solid #126b4c;
  padding-left:30px;
}

.mdt-label{
  display:inline-flex;
  align-items:center;
  gap:8px;
  color:#126b4c;
  font-weight:800;
  text-transform:uppercase;
  letter-spacing:.08em;
  font-size:.82rem;
  margin-bottom:12px;
}

.mdt-texto h2{
  margin-top:0 !important;
  color:#123b2b;
}

.mdt-texto p{
  font-size:1.15rem !important;
  line-height:1.85;
}

.mdt-dados{
  display:grid;
  grid-template-columns:repeat(3,1fr);
  gap:16px;
}

.mdt-dado{
  background:rgba(255,255,255,.92);
  border-radius:18px;
  padding:22px;
  text-align:center;
  box-shadow:0 4px 16px rgba(0,0,0,.12);
  border-top:5px solid #126b4c;
}

.mdt-dado i{
  font-size:2rem;
  color:#126b4c;
  margin-bottom:10px;
}

.mdt-dado strong{
  display:block;
  font-size:1.8rem;
  color:#123b2b;
  line-height:1.1;
}

.mdt-dado span{
  display:block;
  margin-top:6px;
  font-weight:700;
  color:#40534a;
  font-size:.95rem;
}

.mdt-fluxo{
  display:flex;
  justify-content:center;
  align-items:center;
  gap:16px;
  margin:55px 0;
  flex-wrap:wrap;
}

.mdt-etapa{
  text-align:center;
  min-width:150px;
}

.mdt-etapa-icon{
  width:72px;
  height:72px;
  margin:0 auto 10px;
  border-radius:50%;
  background:rgba(18,107,76,.12);
  color:#126b4c;
  display:flex;
  align-items:center;
  justify-content:center;
  font-size:1.8rem;
  border:1px solid rgba(18,107,76,.25);
}

.mdt-etapa strong{
  display:block;
  color:#123b2b;
  font-size:1rem;
}

.mdt-seta{
  color:#126b4c;
  font-size:1.7rem;
  opacity:.8;
}

.mdt-mapa-bloco{
  margin:65px auto 35px;
  max-width:1100px;
}

.mdt-mapa-topo{
  display:flex;
  justify-content:space-between;
  align-items:center;
  gap:20px;
  margin-bottom:18px;
  border-bottom:2px solid rgba(18,107,76,.25);
  padding-bottom:12px;
}

.mdt-mapa-topo h2{
  margin:0 !important;
  color:#123b2b;
}

.mdt-mapa-topo span{
  font-weight:800;
  color:#126b4c;
  font-size:.95rem;
}

.mdt-mapa{
  position:relative;
  background:rgba(255,255,255,.86);
  padding:16px;
  border-radius:24px;
  box-shadow:0 8px 28px rgba(0,0,0,.18);
}

.mdt-mapa img{
  width:100%;
  height:auto;
  border-radius:16px;
  display:block;
}

.mdt-caption{
  text-align:center;
  font-size:1rem;
  margin-top:14px;
  color:#333;
  font-style:italic;
}

.mdt-downloads{
  display:flex;
  justify-content:center;
  gap:18px;
  margin-top:22px;
  flex-wrap:wrap;
}

.mdt-downloads a{
  display:inline-flex;
  align-items:center;
  gap:9px;
  text-decoration:none !important;
  color:#126b4c !important;
  font-weight:900;
  font-size:1rem;
  padding:10px 16px;
  border-radius:999px;
  background:rgba(255,255,255,.86);
  border:1px solid rgba(18,107,76,.22);
  box-shadow:0 3px 12px rgba(0,0,0,.10);
  transition:.25s ease;
}

.mdt-downloads a:hover{
  background:#126b4c;
  color:#fff !important;
  transform:translateY(-2px);
}

.mdt-downloads i{
  font-size:1.25rem;
}

.mdt-nota{
  margin:50px auto 20px;
  max-width:980px;
  padding:26px 30px;
  border-left:6px solid #126b4c;
  background:linear-gradient(135deg, rgba(255,255,255,.9), rgba(235,247,238,.7));
  border-radius:18px;
  box-shadow:0 4px 16px rgba(0,0,0,.10);
}

.mdt-nota p{
  margin:0;
  font-size:1.08rem !important;
  line-height:1.8;
}

@media(max-width:1000px){
  .mdt-hero,
  .mdt-dados{
    grid-template-columns:1fr;
  }

  .mdt-seta{
    display:none;
  }

  .mdt-mapa-topo{
    flex-direction:column;
    align-items:flex-start;
  }
}
</style>

<section class="mdt-hero">

  <div class="mdt-texto">

    <div class="mdt-label">
      <i class="fas fa-mountain"></i>
      Base topográfica
    </div>

    <h2>Modelo Digital do Terreno</h2>

    <p>
      A geração do Modelo Digital do Terreno (MDT) foi realizada a partir de dados do satélite
      <strong>ALOS</strong> (<em>Advanced Land Observing Satellite</em>), operado pela agência espacial japonesa
      <strong>JAXA</strong> (<em>Japan Aerospace Exploration Agency</em>).
    </p>

    <p>
      Para a obtenção das informações altimétricas, utilizou-se o sensor ativo
      <strong>PALSAR</strong> (<em>Phased Array type L-band Synthetic Aperture Radar</em>).
    </p>

  </div>

  <div class="mdt-dados">

    <div class="mdt-dado">
      <i class="fas fa-satellite"></i>
      <strong>ALOS</strong>
      <span>Satélite utilizado</span>
    </div>

    <div class="mdt-dado">
      <i class="fas fa-ruler-combined"></i>
      <strong>12,5 m</strong>
      <span>Resolução espacial</span>
    </div>

    <div class="mdt-dado">
      <i class="fas fa-layer-group"></i>
      <strong>7</strong>
      <span>Imagens integradas</span>
    </div>

  </div>

</section>

<section class="mdt-fluxo">

  <div class="mdt-etapa">
    <div class="mdt-etapa-icon">
      <i class="fas fa-satellite-dish"></i>
    </div>
    <strong>Dados ALOS/PALSAR</strong>
  </div>

  <div class="mdt-seta">→</div>

  <div class="mdt-etapa">
    <div class="mdt-etapa-icon">
      <i class="fas fa-images"></i>
    </div>
    <strong>7 cenas de 2011</strong>
  </div>

  <div class="mdt-seta">→</div>

  <div class="mdt-etapa">
    <div class="mdt-etapa-icon">
      <i class="fas fa-object-group"></i>
    </div>
    <strong>Mosaico altimétrico</strong>
  </div>

  <div class="mdt-seta">→</div>

  <div class="mdt-etapa">
    <div class="mdt-etapa-icon">
      <i class="fas fa-map"></i>
    </div>
    <strong>MDT final</strong>
  </div>

</section>

<div class="mdt-nota">
  <p>
    Foram utilizadas imagens datadas de 2011, com dados de elevação e resolução espacial de
    <strong>12,5 m</strong>, a fim de cobrir toda a região do Litoral do Paraná. A partir dessas cenas,
    foi produzido um mosaico altimétrico contínuo para representar a variação topográfica da área de estudo.
  </p>
</div>

<section class="mdt-mapa-bloco">

  <div class="mdt-mapa-topo">
    <h2>Representação espacial do MDT</h2>
    <span><i class="fas fa-map-marked-alt"></i> Litoral do Paraná</span>
  </div>

  <div class="mdt-mapa">
    <img src="{{ '/assets/img/mdt.jpg' | relative_url }}"
         alt="Modelo Digital do Terreno do Litoral do Paraná">
  </div>

  <div class="mdt-caption">
    Modelo Digital do Terreno (MDT) da área de estudo.
  </div>

</section>