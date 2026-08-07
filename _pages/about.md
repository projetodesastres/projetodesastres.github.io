---
layout: about
title: Sobre
permalink: /sobre/
nav: true
nav_order: 1
subtitle:

selected_papers: true
social: true

announcements:
  enabled: true
  scrollable: true
  limit: 5

latest_posts:
  enabled: false
  scrollable: true
  limit: 10
---

<style>
.sobre-hero {
  position: relative;
  display: grid;
  grid-template-columns: minmax(0,1fr) minmax(0,1.15fr);
  column-gap: 80px;
  align-items: center;
  min-height: 560px;
  margin: 0;
  padding: 40px 40px 60px;
  overflow: hidden;
  background: #ffffff;
}

.sobre-hero::before{
    display:none;
}

.sobre-hero-texto{

  max-width:760px;
  position:relative;
  z-index:2;

}

.sobre-hero-img{

  max-width:640px;
  position:relative;
  z-index:2;

}

.sobre-tag {
  display: inline-block;
  margin-bottom: 16px;
  padding: 6px 16px;
  border-radius: 999px;
  background: rgba(95, 166, 78, 0.35);
  color: #126b4c;
  font-size: 0.78rem;
  font-weight: 800;
  text-transform: uppercase;
  letter-spacing: .04em;
}

.sobre-hero h1 {
  width: 100%;
  max-width: 100%;
  margin: 0 0 22px 0;
  color: #061a14;
  font-size: clamp(2rem,5vw,3.25rem);
  line-height: 1.08;
  font-weight: 900;
}

.sobre-hero p {
  width: 100%;
  max-width: 100%;
  font-size: 1.05rem;
  line-height: 1.65;
  text-align: justify;
  text-justify: inter-word;
  color: #1d2b27;
}

.sobre-icones {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 34px;
  margin-top: 38px;
  max-width: 680px;
}

.sobre-icone {
  font-size: 0.86rem;
}

.sobre-icone {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  font-size: 1rem;
  line-height: 1.6;
}

.sobre-icone i {
  width: 58px;
  height: 58px;
  margin: 0 auto 14px auto;

  display: flex;
  align-items: center;
  justify-content: center;

  border-radius: 50%;
  background: rgba(18,107,76,0.15);
  border: 1px solid rgba(18,107,76,0.12);

  color: #126b4c;
  font-size: 1.6rem;

  box-shadow: none;
}

.sobre-icone strong {
  display: block;
  margin-bottom: 8px;
  color: #061a14;
  font-size: 1.08rem;
  font-weight: 800;
  text-align: center;
}

.sobre-icone {
  max-width: 190px;
  margin: 0 auto;
}

.sobre-icone p,
.sobre-icone {
  text-align: center;
}

.sobre-icone {
  line-height: 1.65;
}

.sobre-botoes {
  display: flex;
  gap: 16px;
  flex-wrap: wrap;
  margin-top: 32px;
}

.sobre-btn {
  display: inline-flex;
  align-items: center;
  gap: 9px;
  padding: 13px 24px;
  border-radius: 999px;
  font-weight: 800;
  text-decoration: none;
  transition: .25s ease;
}

.sobre-btn.principal {
  background: linear-gradient(135deg, #2f8a4b, #126b4c);
  color: white;
}

.sobre-btn.secundario {
  border: 1px solid #126b4c;
  color: #126b4c;
  background: rgba(255,255,255,0.45);
}

.sobre-btn:hover {
  transform: translateY(-2px);
}

.sobre-hero-img {
  height: 100%;
  min-height: 560px;
  overflow: hidden;
}

.sobre-hero-img img {

  width:100%;
  height:100%;
  object-fit:cover;

  border-radius:18px;

  box-shadow:
      0 18px 45px rgba(0,0,0,.22);

  transition:
      transform .45s ease,
      box-shadow .45s ease,
      filter .45s ease;

}

.sobre-hero-img:hover img{

    transform:scale(1.03);

    box-shadow:
        0 28px 60px rgba(0,0,0,.30);

    filter:
        brightness(1.04)
        saturate(1.08);

}

.sobre-legenda{

    position:absolute;

    right:8px;
    bottom:8px;

    max-width:180px;

    padding:8px 10px;

    border-radius:8px;

    background:rgba(4,35,29,.42);

    color:#fff;

    backdrop-filter:blur(4px);
    -webkit-backdrop-filter:blur(4px);

    border:1px solid rgba(255,255,255,.12);

    box-shadow:0 3px 10px rgba(0,0,0,.15);

}

.sobre-legenda p{

    margin:0;

    font-size:0.60rem !important;

    line-height:1.2;

    color:#fff;

}

.sobre-legenda i{

    margin-right:4px;

    font-size:0.60rem;

}

.sobre-cards {
  display: grid;
  grid-template-columns: 1.1fr 1.9fr;
  justify-content: center;
  gap: 34px;
  max-width: 1200px;
  width: 100%;
  margin: 25px auto 55px auto;
  padding: 0 40px;
}

.sobre-card {
  position: relative;
  overflow: hidden;
  min-height: 260px;
  padding: 34px 36px;
  border-radius: 24px;
  background: rgba(255,255,255,0.86);
  box-shadow: 0 14px 38px rgba(0,0,0,0.13);
  border: 1px solid rgba(18,107,76,0.10);
}
.metodologia-card{
    width: 100%; !important;
    max-width: 100%; !important;
}

.sobre-card::before {
  content: "";
  position: absolute;
  width: 170px;
  height: 170px;
  border-radius: 50%;
  left: -45px;
  top: -45px;
  background: rgba(18,107,76,0.11);
}

.sobre-card h3 {
  position: relative;
  z-index: 2;
  margin: 0 0 16px 0;
  color: #126b4c;
  font-size: 1.65rem;
  font-weight: 900;
}

.sobre-card p {
  position: relative;
  z-index: 2;
  max-width: 520px;
  margin-bottom: 0;
  line-height: 1.7;
  text-align: left;
  color: #1d2b27;
  font-size: 1.02rem;
}

.sobre-card-icon {
  position: relative;
  z-index: 2;
  width: 78px;
  height: 78px;
  margin-bottom: 18px;
  border-radius: 50%;
  background: rgba(18,107,76,0.13);
  color: #126b4c;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 2rem;
}

.sobre-card-img {
  position: absolute;
  left: 0;
  bottom: 0;
  width: 100%;
  height: 105px;
  object-fit: cover;
  object-position: center;
  opacity: 0.95;
  z-index: 1;
}

.metodologia-card {
  min-height: 260px;
}

.metodologia-card .sobre-card-img {
  width: 38%;
  max-height: 210px;
  object-fit: contain;
  right: 20px;
  bottom: 16px;
}

.metodologia-link {
  position: absolute;
  top: 18px;
  right: 22px;
  z-index: 4;
  display: flex;
  align-items: center;
  gap: 6px;
  padding: 6px 13px;
  border-radius: 999px;
  background: rgba(18,107,76,0.10);
  text-decoration: none;
  color: #126b4c;
  opacity: .9;
  transition: .25s ease;
}

.metodologia-link:hover {
  opacity: 1;
  transform: translateY(-1px);
}

.metodologia-link span {
  font-size: 0.68rem;
  font-weight: 800;
  text-transform: uppercase;
  letter-spacing: .4px;
}

.metodologia-link svg {
  width: 15px;
  height: 15px;
}

  .undrr-editorial {
  display: grid;
  grid-template-columns: 340px 1fr;
  gap: 46px;
  align-items: center;
  margin: 70px 0;
  padding: 42px 36px;
  border-radius: 22px;
  background: linear-gradient(
    135deg,
    rgba(255,255,255,0.78),
    rgba(235,245,235,0.55)
  );
  border: 1px solid rgba(47,111,62,0.16);
}

.undrr-visual {
  display: flex;
  justify-content: center;
  align-items: center;
}

.undrr-visual img {
  width: 380px;
  max-width: 100%;
  
}

.undrr-label {
  display: inline-block;
  margin-bottom: 12px;
  color: #2f6f3e;
  font-weight: 800;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  font-size: 0.78rem;
}

.undrr-texto h2 {
  margin: 0 0 28px 0;
  color: #1f4f2d;
  font-size: 1.75rem;
  line-height: 1.25;
}

.undrr-linha {
  position: relative;
  padding-left: 28px;
}

.undrr-linha::before {
  content: "";
  position: absolute;
  left: 6px;
  top: 4px;
  bottom: 6px;
  width: 2px;
  background: linear-gradient(#2f6f3e, rgba(47,111,62,0.12));
}

.undrr-linha p {
  position: relative;
  margin: 0 0 18px 0;
  line-height: 1.75;
  text-align: justify;
}

.undrr-linha p::before {
  content: "";
  position: absolute;
  left: -27px;
  top: 0.65em;
  width: 12px;
  height: 12px;
  border-radius: 50%;
  background: #2f6f3e;
  box-shadow: 0 0 0 5px rgba(47,111,62,0.13);
}

.metodologia-card{
  position: relative;
}

.metodologia-link{
  position:absolute;
  top:14px;
  right:16px;

  display:flex;
  align-items:center;
  gap:6px;

  text-decoration:none;

  color:#2f6f3e;

  opacity:.85;

  transition:.25s ease;
}

.metodologia-link:hover{
  opacity:1;
  transform:translateY(-1px);
}

.metodologia-link span{
  font-size:0.68rem;
  font-weight:600;
  text-transform:uppercase;
  letter-spacing:.4px;
}

.metodologia-link svg{
  width:15px;
  height:15px;
}
.metodologia-card {
  padding: 34px 36px !important;
}

.metodologia-conteudo {
    display: grid;
    grid-template-columns: minmax(0,1fr) minmax(0,360px);
    align-items: center;
    gap: 45px;
}

.metodologia-texto p {
  max-width: 560px;
}

.metodologia-imagem img {
  width: 300px;
  height: auto;
  display: block;
}

.sobre-banner{
    width: calc(100% + 100px);
    margin: 45px -50px 55px -50px;

    overflow: hidden;
    border-radius: 0px;
}

.sobre-banner img{

    width:100%;

    display:block;

    object-fit:cover;
}

.foresteyes-editorial{

    display:grid;

    grid-template-columns:340px 1fr;

    gap:45px;

    align-items:center;

    margin:70px 0;

    padding:42px 36px;

    border-radius:22px;

    background:linear-gradient(
        135deg,
        rgba(255,255,255,.82),
        rgba(236,245,239,.55)
    );

    border:1px solid rgba(18,107,76,.10);

}

.foresteyes-visual{

    display:flex;

    justify-content:center;

    align-items:center;

}

.foresteyes-visual img{

    width:280px;

    max-width:100%;

}

.foresteyes-label{

    display:inline-block;

    margin-bottom:10px;

    color:#2f6f3e;

    font-size:.78rem;

    font-weight:800;

    text-transform:uppercase;

    letter-spacing:.08em;

}

.foresteyes-texto h2{

    margin:0 0 20px;

    color:#111;

    font-size:2rem;

}

.foresteyes-texto p{

    line-height:1.8;

    text-align:justify;

    margin-bottom:16px;

}

.foresteyes-redes{

    display:flex;
    align-items:center;
    gap:18px;
    margin-top:28px;

}

.foresteyes-redes a{

    width:48px;
    height:48px;

    display:flex;
    align-items:center;
    justify-content:center;

    text-decoration:none;

    transition:.25s ease;

}

.foresteyes-redes a:hover{

    transform:translateY(-4px) scale(1.08);

}

.foresteyes-redes i{

    font-size:42px;

}

/* Instagram */
.fa-instagram{

    color:#E4405F;

}

/* LinkedIn */
.fa-linkedin{

    color:#0A66C2;

}

/* X */
.fa-x-twitter{

    color:#000000;

}

.site-link img{

    width:42px;
    height:42px;

    border-radius:50%;

    object-fit:cover;

    border:2px solid #126b4c;

    transition:.25s;

}

.site-link:hover img{

    border-color:#0A66C2;
    transform:scale(1.08);

}

.sobre-card-unico{
    position:relative;
    overflow:hidden;

    max-width:1180px;
    min-height:430px;

    margin:25px auto 55px auto;
    padding:46px 52px 90px 52px;

    border-radius:26px;

    background:rgba(255,255,255,.90);

    border:1px solid rgba(18,107,76,.12);

    box-shadow:0 18px 45px rgba(0,0,0,.12);
}

.card-unico-conteudo{
    position:relative;
    z-index:3;

    display:grid;
    grid-template-columns:minmax(0,1.2fr) minmax(0,.8fr);
    align-items:center;
    gap:45px;
}

.card-unico-label{
    display:inline-flex;
    align-items:center;

    margin-bottom:14px;
    padding:7px 16px;

    border-radius:999px;

    background:rgba(18,107,76,.10);

    color:#126b4c;

    font-size:.72rem;
    font-weight:900;
    text-transform:uppercase;
    letter-spacing:.08em;
}

.card-unico-texto h3{

    margin:26px 0 18px 0;

    color:#111;

    font-size:2.15rem;

    font-weight:900;

    line-height:1.15;

    letter-spacing:-0.02em;

    text-align:left;

    text-wrap:balance;

}

.card-unico-texto p{
    max-width:760px;

    margin:0;

    color:#1d2b27;

    font-size:1.04rem;
    line-height:1.8;
    text-align:justify;
    text-justify:inter-word;
}

.card-unico-visual{
    display:flex;
    justify-content:center;
    align-items:center;
}

.card-unico-visual img{
    width:330px;
    max-width:100%;
    height:auto;
    display:block;
}

.card-floresta-img{

    position:absolute;

    left:0;
    bottom:-10px;

    width:100%;
    height:150px;

    object-fit:cover;
    object-position:center 35%;

    z-index:1;

    opacity:.95;

}

.sobre-card-unico::before{
    content:"";
    position:absolute;

    width:190px;
    height:190px;

    left:-60px;
    top:-60px;

    border-radius:50%;

    background:rgba(18,107,76,.10);

    z-index:1;
}

@media (max-width:900px){

.sobre-hero,
.sobre-cards,
.undrr-editorial,
.foresteyes-editorial,
.card-unico-conteudo,
.metodologia-conteudo{

    grid-template-columns:1fr;

}

.sobre-hero{

    padding:40px 20px;
    margin:0;

}

.sobre-hero h1{

    margin:0 0 22px;

    color:#061a14;

    font-size:2.15rem;

    line-height:1.12;

    font-weight:900;

    letter-spacing:-0.02em;

    text-align:center;

}

.sobre-hero p{

    width:100%;
    max-width:100%;
    text-align:center;

}

.sobre-tag{

    display:block;

    width:max-content;

    margin:0 auto 16px;

}

.sobre-hero-img{

    min-height:auto;

}

.sobre-icones{

    grid-template-columns:1fr;

}

.sobre-banner{

    width:100%;
    margin:40px 0;

}

.sobre-card-unico{

    padding:35px 25px 90px;

}

.metodologia-imagem img,
.card-unico-visual img,
.undrr-visual img,
.foresteyes-visual img{

    width:100%;
    max-width:300px;
    margin:auto;

}

.sobre-hero > *,
.card-unico-conteudo > *,
.metodologia-conteudo > *,
.undrr-editorial > *,
.foresteyes-editorial > *{

    min-width:0;

}

.sobre-hero-texto{

    max-width:100%;

}

.sobre-hero h1{

    font-size:2.15rem;

    line-height:1.15;

}

}


</style>

<div class="sobre-hero">

  <div class="sobre-hero-texto">

    <span class="sobre-tag">Projeto</span>

    <h1>Monitoramento de Carbono e Desastres na Serra do Mar (PR)</h1>

    <p>
      Integramos tecnologia, ciência e meio ambiente para compreender riscos,
      proteger territórios e promover um futuro mais sustentável para o litoral do Paraná.
    </p>

    <div class="sobre-icones">

      <div class="sobre-icone">
        <i class="fas fa-satellite"></i>
        <strong>Tecnologia</strong>
        Sensoriamento remoto, geotecnologias e análise ambiental avançada.
      </div>

      <div class="sobre-icone">
        <i class="fas fa-shield-alt"></i>
        <strong>Prevenção</strong>
        Zoneamento de riscos e apoio à prevenção de desastres.
      </div>

      <div class="sobre-icone">
        <i class="fas fa-users"></i>
        <strong>Impacto Social</strong>
        Pesquisa aplicada para beneficiar comunidades e gestores públicos.
      </div>

    </div>

  </div>

  <div class="sobre-hero-img">

    <img src="{{ '/assets/img/ia.png' | relative_url }}" alt="Serra do Mar - Paraná">

    <div class="sobre-legenda">
      <p>
        <i class="fas fa-camera"></i> Foto: Lucas Pontes
      </p>
    </div>

  </div>

</div>

<div class="sobre-card-unico" id="objetivo">

  <img class="card-floresta-img"
       src="{{ '/assets/img/obj.png' | relative_url }}"
       alt="Floresta no litoral do Paraná">

  <a class="metodologia-link"
     href="{{ '/projects/campo/' | relative_url }}"
     title="Ver detalhes da metodologia">

    <span>Ver detalhes da metodologia</span>

    <svg fill="none" viewBox="0 0 24 24" stroke-width="2" stroke="currentColor">
      <path stroke-linecap="round"
            stroke-linejoin="round"
            d="M13 5h6m0 0v6m0-6L10 14"/>
      <path stroke-linecap="round"
            stroke-linejoin="round"
            d="M5 19h10"/>
    </svg>

  </a>

  <div class="card-unico-conteudo">

    <div class="card-unico-texto">
      
      <h3>Como o projeto transforma dados em prevenção</h3>

      <p>
        Este projeto tem como objetivo identificar e mapear áreas do litoral do Paraná mais suscetíveis a desastres, avaliando seus possíveis impactos sobre a população e o meio ambiente. Para isso, são integrados trabalhos de campo, sensoriamento remoto, drones, geotecnologias e análises espaciais. Os resultados contribuem para ações de prevenção, planejamento territorial e tomada de decisão, promovendo maior segurança e sustentabilidade para a região.
      </p>

    </div>

    <div class="card-unico-visual">
      <img src="{{ '/assets/img/met.png' | relative_url }}"
           alt="Camadas de análise ambiental">
    </div>

  </div>

</div>

<div class="sobre-banner">

    <img src="{{ '/assets/img/banner-metodologia.png' | relative_url }}"
         alt="Atividades de campo do Projeto DESASTRES">

</div>

<section class="undrr-editorial">

  <div class="undrr-visual">
    <img src="{{ '/assets/img/UNDRR.png' | relative_url }}" alt="UNDRR">
  </div>

  <div class="undrr-texto">

    <span class="undrr-label">UNDRR · Marco de Sendai</span>

    <h2>Conexão com agendas internacionais de redução de riscos</h2>

    <div class="undrr-linha">

      <p>
        Este projeto converge com os interesses da
        <a href="https://www.undrr.org/" target="_blank">United Nations Office for Disaster Risk Reduction</a>,
        principal instituição das Nações Unidas para a coordenação da redução do risco de desastres.
      </p>

      <p>
        A iniciativa contribui para as metas do
        <a href="https://www.preventionweb.net/sendai-framework/sendai-framework-at-a-glance" target="_blank">Marco de Sendai</a>
        ao produzir conhecimento técnico-científico, mapear vulnerabilidades e desenvolver inovações para a gestão do risco geo-hidro-meteorológico.
      </p>

      <p>
        O projeto atua como ponte entre protocolos internacionais e a realidade local, oferecendo suporte técnico ao fortalecimento dos Planos Municipais de Redução de Riscos no litoral do Paraná.
      </p>

      <p>
        As ações atendem especialmente às prioridades 1, compreensão do risco, e 2, fortalecimento da governança, do Marco de Sendai.
      </p>

    </div>

  </div>

</section>

---

# BIOFIX

<div style="float:left; width:420px; margin:0 30px 20px 0;">

  <img src="{{ '/assets/img/biofix.webp' | relative_url }}"
     alt="Laboratório BIOFIX"
     style="
        width:min(320px,100%);
        height:280px;
        object-fit:cover;
        object-position:center 20%;
        border-radius:14px;
        box-shadow:0 4px 18px rgba(0,0,0,.18);
        display:block;
     ">

</div>

<p>
O Centro de Excelência em Pesquisa de Biomassa e Carbono (BIOFIX) é um Laboratório da UFPR criado a partir de um convênio com a Petrobras S/A Petróleo Brasileiro no âmbito da Rede Temática de Mudanças Climáticas, instituída para dar apoio científico às decisões estratégicas do país sobre o tema fixação de carbono na biomassa. O Centro BIOFIX tem como alicerce a implantação de um laboratório de referência, de alcance nacional, para pesquisa avançada sobre fixação de carbono na biomassa, visando desenvolver tecnologias de plantio e manejo empregados nas atividades agroflorestais, visa também desenvolver pesquisas associadas à fixação de carbono em produtos agroflorestais.

O laboratório está situado no Campus III da UFPR – Jardim Botânico, e compreende uma área de edificação de mais de cerca de 680 m², com ambientes criados para análises de carbono em plantas, solos e em outros componentes dos sistemas agroflorestais naturais ou artificiais. 

O centro conta com diversos equipamentos de ponta que o tornaram uma referência nacional nessa temática. 
</p>

<p>
  <i class="fas fa-user-tie" style="font-size: 0.9rem; margin-right: 8px;"></i>
  <strong>Coordenadores:</strong> Carlos Roberto Sanquetta, Ana Paula Dalla Corte
</p>

<p>
  <i class="fas fa-user-cog" style="font-size: 0.9rem; margin-right: 8px;"></i>
  <strong>Técnico:</strong> Maria Emilia Martins Ferreira
</p>

<p>
  <i class="fas fa-phone-alt" style="font-size: 0.9rem; margin-right: 8px;"></i>
  <strong>Telefone:</strong> (41) 3360-4264 / 3360-4338
</p>

<p>
  <i class="fas fa-envelope" style="font-size: 0.9rem; margin-right: 8px;"></i>
  <strong>E-mail:</strong>
  carlossanquetta@gmail.com;
  anapaulacorte@gmail.com;
  revistabiofix@ufpr.br
</p>

---

<section class="foresteyes-editorial">

  <div class="foresteyes-visual">

    <img src="{{ '/assets/img/15.png'| relative_url }}"
         alt="Grupo de Pesquisa ForestEyes">

  </div>

  <div class="foresteyes-texto">

    <span class="foresteyes-label">
      Grupo de Pesquisa
    </span>

    <h2>ForestEyes</h2>

    <p>
      O <strong>ForestEyes</strong> é um grupo de pesquisa certificado pelo CNPq desde 2018 e vinculado ao Setor de Ciências Agrárias da Universidade Federal do Paraná (UFPR), reunindo pesquisadores dedicados ao desenvolvimento de soluções inovadoras para o monitoramento de florestas.
    </p>

    <p>
      O grupo integra geotecnologias, sensoriamento remoto, inteligência artificial, LiDAR e inventário florestal para produzir informações de alta precisão que apoiam pesquisas científicas, conservação ambiental e gestão sustentável dos recursos naturais.
    </p>

    <p>
      As pesquisas abrangem desde levantamentos em campo até o processamento avançado de dados ópticos, multiespectrais, hiperespectrais e LiDAR (ALS, UAV, TLS e MLS), buscando desenvolver novas metodologias para monitoramento ambiental e estimativas florestais.
    </p>

    <p>
      O grupo é coordenado pela Professora Doutora
      <strong>Ana Paula Dalla Corte</strong>.
    </p>

<div class="foresteyes-redes">

    <a href="https://gpforesteyes.github.io/"
       target="_blank"
       class="site-link"
       title="Site do ForestEyes">

        <img src="{{ '/assets/img/prof_pic.png' | relative_url }}" alt="ForestEyes">

    </a>

    <a href="https://www.instagram.com/gpforesteyes/"
       target="_blank"
       title="Instagram">

        <i class="fab fa-instagram"></i>

    </a>

    <a href="https://www.linkedin.com/in/gpforesteyes/"
       target="_blank"
       title="LinkedIn">

        <i class="fab fa-linkedin"></i>

    </a>

    <a href="https://x.com/gpforesteyes"
       target="_blank"
       title="X">

        <i class="fab fa-x-twitter"></i>

    </a>

    </div>

  </div>

</section>

---

<h1><strong>BIOFIX Scientific Journal</strong></h1>

<p>
O laboratório também coordena a <a href="https://revistas.ufpr.br/biofix/index" target="_blank">BIOFIX Scientific Journal</a>, periódico científico voltado à divulgação de pesquisas nas áreas de biomassa, bioenergia, mensuração e manejo florestal, sensoriamento remoto, ecologia, geotecnologias e ciências ambientais aplicadas. A revista atua como um espaço de integração científica para pesquisadores nacionais e internacionais, promovendo a disseminação de estudos voltados ao monitoramento ambiental e à sustentabilidade dos ecossistemas.
</p>

<p>
BIOFIX Scientific Journal. ISSN Eletrônico (e-ISSN): 2525-9725
</p>

<p>
  <strong>SJIF 2017 (Scientific Journal Impact Factor):</strong>
  4.978
  <a href="https://sjifactor.com/passport.php?id=19682" target="_blank">
    <i class="fas fa-external-link-alt" style="font-size: 0.8rem; margin-left: 6px;"></i>
  </a>
</p>

<p>
  <strong>Index Copernicus Value (ICV) 2019:</strong>
  51.65
  <a href="https://journals.indexcopernicus.com/search/details?id=46378" target="_blank">
    <i class="fas fa-external-link-alt" style="font-size: 0.8rem; margin-left: 6px;"></i>
  </a>
</p>

<div style="text-align:center; margin:40px 0; clear:both;">

  <img src="{{ '/assets/img/revbiofix.png' | relative_url }}"
       alt="BIOFIX Scientific Journal"
       style="max-width:850px; width:100%; border-radius:14px; box-shadow: 0 4px 18px rgba(0,0,0,0.15);">

</div>
