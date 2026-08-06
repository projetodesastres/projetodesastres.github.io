---
layout: page
title: ATIVIDADES DE CAMPO
description: Levantamentos de campo, voos com ARPs, inventário florestal e processamento de dados.
img: assets/img/voo/1.jpg
importance: 6
category: work
---

<style>

.campo-titulo{
    text-align:center;
    margin-bottom:30px;
}

.atividades-grid{
    display:grid;
    grid-template-columns:1.1fr 1fr;
    gap:35px;
    align-items:center;
    margin:60px 0;
}

.atividades-fotos{
    display:grid;
    grid-template-columns:repeat(4,1fr);
    gap:18px;
}

.atividades-fotos img{
    width:100%;
    height:240px;
    object-fit:cover;
    border-radius:14px;
    box-shadow:0 4px 18px rgba(0,0,0,.15);
}

@media (max-width:768px){

    .atividades-grid{
        grid-template-columns:1fr;
        gap:22px;
    }
    .atividades-fotos img{
        height:170px;
    }
    .atividades-fotos{
        grid-template-columns:1fr 1fr;
    }
    

}

.campo-hero{
  display:grid;
  grid-template-columns:1.2fr 1fr;
  gap:30px;
  align-items:center;
  margin:40px 0 60px 0;
}

.campo-hero-text{
  background:rgba(255,255,255,0.92);
  border-radius:18px;
  padding:28px;
  box-shadow:0 4px 18px rgba(0,0,0,0.14);
}

.campo-hero-text h2{
  margin-bottom:18px;
}

.campo-hero-img img{
  width:100%;
  border-radius:18px;
  box-shadow:0 4px 18px rgba(0,0,0,0.18);
}

.campo-cards{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
  gap:22px;
  margin:40px 0;
}

.campo-card{
  position:relative;
  background:rgba(255,255,255,0.95);
  border-radius:16px;
  padding:24px;
  box-shadow:0 4px 18px rgba(0,0,0,0.12);
  border-top:5px solid #0d6b4c;
}

.campo-card h3{
  margin-bottom:14px;
}

.campo-manual{
  position:absolute;
  top:14px;
  right:14px;
  width:34px;
  height:34px;
  border-radius:50%;
  display:flex;
  align-items:center;
  justify-content:center;
  text-decoration:none;
  background:rgba(13,107,76,.08);
  color:#0d6b4c;
  font-size:1rem;
  font-weight:700;
  transition:.25s ease;
}

.campo-manual:hover{
  background:#0d6b4c;
  color:white;
  transform:scale(1.08);
}

.campo-grid-img{
  display:grid;
  grid-template-columns:repeat(2,1fr);
  gap:20px;
  margin:35px 0;
}

.campo-grid-img img{
  width:100%;
  height:320px;
  object-fit:cover;
  border-radius:14px;
  box-shadow:0 4px 18px rgba(0,0,0,0.16);
}

.campo-box{
  background:rgba(255,255,255,0.94);
  border-radius:18px;
  padding:28px;
  margin:45px 0;
  box-shadow:0 4px 18px rgba(0,0,0,0.14);
}

.campo-table{
  width:100%;
  border-collapse:collapse;
  margin-top:20px;
  font-size:0.9rem;
}

.campo-table th,
.campo-table td{
  border:1px solid rgba(0,0,0,0.15);
  padding:10px;
}

.campo-table th{
  background:#0d6b4c;
  color:#fff;
}

.campo-table tr:nth-child(even){
  background:rgba(0,0,0,0.04);
}

.campo-highlight{
  display:flex;
  gap:25px;
  align-items:center;
  margin:45px 0;
}

.campo-highlight img{
  width:45%;
  border-radius:14px;
  box-shadow:0 4px 18px rgba(0,0,0,0.16);
}

.campo-highlight-text{
  flex:1;
}

.campo-number{
  font-size:3rem;
  font-weight:700;
  color:#0d6b4c;
  line-height:1;
}

.campo-timeline{
  position:relative;
  margin:40px 0;
  padding-left:30px;
  border-left:4px solid #0d6b4c;
}

.campo-timeline-item{
  margin-bottom:35px;
  position:relative;
}

.campo-timeline-item::before{
  content:"";
  width:16px;
  height:16px;
  background:#0d6b4c;
  border-radius:50%;
  position:absolute;
  left:-39px;
  top:6px;
}

@media(max-width:900px){

  .campo-hero{
    grid-template-columns:1fr;
  }

  .campo-grid-img{
    grid-template-columns:1fr;
  }

  .campo-highlight{
    flex-direction:column;
  }

  .campo-highlight img{
    width:100%;
  }

.post-title{
    text-align:center;
}

}

</style>

<div class="campo-hero">

  <div class="campo-hero-text">

  <h1 class="campo-titulo">Levantamentos de campo e aquisição de dados</h1>
  
  <p>
  As atividades de campo envolveram levantamentos florestais, aquisição de dados LiDAR e multiespectrais com Aeronaves Remotamente Pilotadas (ARPs), instalação de parcelas permanentes e coleta de dados GNSS para correção posicional.
  </p>

  <p>
  As operações foram realizadas em propriedades localizadas nas comunidades do Rio Sagrado e Mundo Novo, no município de Morretes (PR), utilizando sensores embarcados capazes de registrar informações estruturais e espectrais da vegetação.
  </p>

  </div>

  <div class="campo-hero-img">
    <img src="{{ '/assets/img/voo/1.jpg' | relative_url }}">
  </div>

</div>

<h1 class="campo-titulo">Aeronaves Remotamente Pilotadas</h1>

<div class="campo-cards">

  <div class="campo-card">

    <a class="campo-manual"
       href="https://dl.djicdn.com/downloads/matrice-300/20200908/M300_RTK_User_Manual_PTPT_v1.4.pdf"
       target="_blank"
       title="Manual DJI Matrice 300 RTK">
      ↗
    </a>

    <h3>DJI Matrice 300 RTK</h3>

    <p>
      Plataforma aérea utilizada para aquisição de dados LiDAR através do sensor DJI Zenmuse L1.
    </p>

    <div class="campo-number">567</div>

    <p>pontos/m² de densidade LiDAR</p>

  </div>

  <div class="campo-card">

    <a class="campo-manual"
       href="https://dl.djicdn.com/downloads/Zenmuse_L1/20220119UM/Zenmuse_L1%20_User%20Manual_PT_v1.2.pdf"
       target="_blank"
       title="Manual DJI Zenmuse L1">
      ↗
    </a>

    <h3>DJI Zenmuse L1</h3>

    <p>
      Sensor LiDAR ativo capaz de emitir pulsos laser para modelagem estrutural da floresta.
    </p>

    <div class="campo-number">905</div>

    <p>nm de comprimento de onda</p>

  </div>

  <div class="campo-card">

    <a class="campo-manual"
       href="https://dl.djicdn.com/downloads/DJI_Mavic_3_Enterprise/20230531/DJI_Mavic_3M_UM-pt-br_v1.2.pdf"
       target="_blank"
       title="Manual DJI Mavic 3M">
      ↗
    </a>

    <h3>DJI Mavic 3M</h3>

    <p>
      Plataforma equipada com câmera RGB e sensor multiespectral de quatro bandas.
    </p>

    <div class="campo-number">4</div>

    <p>bandas espectrais</p>

  </div>

</div>

<div class="campo-grid-img">

  <div>
    <img src="{{ '/assets/img/voo/1.jpg' | relative_url }}">
    <div class="caption">DJI Matrice 300 RTK.</div>
  </div>

  <div>
    <img src="{{ '/assets/img/voo/3.jpg' | relative_url }}">
    <div class="caption">Operação do DJI Matrice 300 RTK.</div>
  </div>

</div>

<div class="campo-grid-img">

  <div>
    <img src="{{ '/assets/img/voo/2.jpg' | relative_url }}">
    <div class="caption">DJI Mavic 3M.</div>
  </div>

  <div>
    <img src="{{ '/assets/img/voo/4.jpg' | relative_url }}">
    <div class="caption">Operação do DJI Mavic 3M.</div>
  </div>

</div>


<h1 class="campo-titulo">Execução dos voos</h1>

<div class="campo-timeline">

  <div class="campo-timeline-item">
    <h3>Inspeção da área</h3>
    <p>
      Definição do Home Point e verificação de obstáculos, relevo e interferências eletromagnéticas.
    </p>
  </div>

  <div class="campo-timeline-item">
    <h3>Instalação da estação DRTK-2</h3>
    <p>
      Coleta das observáveis GNSS para posterior correção posicional dos dados.
    </p>
  </div>

  <div class="campo-timeline-item">
    <h3>Execução dos voos</h3>
    <p>
      Operações realizadas conforme condições meteorológicas e disponibilidade dos proprietários.
    </p>
  </div>

  <div class="campo-timeline-item">
    <h3>Transferência e processamento</h3>
    <p>
      Organização dos dados em ambiente computacional e correção posicional via IBGE-PPP.
    </p>
  </div>

</div>

---

<h1 class="campo-titulo">INVENTÁRIO FLORESTAL</h1>

<div style="
background:rgba(255,255,255,0.96);
padding:35px;
border-radius:20px;
box-shadow:0 4px 18px rgba(0,0,0,0.12);
margin:40px 0;
">

<p style="font-size:1.05rem; line-height:1.9;">

O inventário florestal foi realizado nas mesmas propriedades onde foram executados os voos com ARP. A metodologia adotada foi baseada no Inventário Florestal Nacional, que utiliza parcelas em formato de cruz, com subparcelas distribuídas nas extremidades dos braços.

</p>

<div style="margin-top:18px;">

<a href="https://snif.florestal.gov.br/images/pdf/publicacoes/publicacoes_ifn/manual_de_campo/Manual_de_Campo_IFN__Versao_7_4_1.pdf"
target="_blank"
style="
display:inline-flex;
align-items:center;
gap:10px;
padding:12px 20px;
background:#0d6b4c;
color:white;
border-radius:12px;
text-decoration:none;
font-weight:600;
box-shadow:0 4px 12px rgba(0,0,0,0.15);
">

↗ Manual de Campo do IFN

</a>

</div>

</div>

<!-- IMAGEM IFN -->

<div style="margin:45px auto; max-width:950px; text-align:center;">

  <img src="{{ '/assets/img/ifn.jpg' | relative_url }}"
       alt="Unidade amostral do Inventário Florestal Nacional"
       style="
       width:100%;
       border-radius:18px;
       box-shadow:0 4px 20px rgba(0,0,0,0.18);
       ">

  <div class="caption">
    Unidade amostral do Inventário Florestal Nacional. Fonte: adaptado de SFB (2021).
    <a href="https://snif.florestal.gov.br/images/pdf/publicacoes/publicacoes_ifn/manual_de_campo/Manual_de_Campo_IFN__Versao_7_4_1.pdf"
       target="_blank"
       style="margin-left:8px; text-decoration:none; font-weight:bold;">
       ↗ PDF
    </a>
  </div>

</div>

<!-- ESQUEMA DAS PARCELAS -->

<div style="
background:rgba(255,255,255,0.96);
padding:35px;
border-radius:20px;
box-shadow:0 4px 18px rgba(0,0,0,0.12);
margin:50px 0;
text-align:center;
">

<h2 style="margin-bottom:25px;">
Esquematização das parcelas
</h2>

<img src="{{ '/assets/img/parcelas.jpg' | relative_url }}"
     alt="Esquematização das parcelas"
     style="
     width:100%;
     max-width:900px;
     border-radius:18px;
     box-shadow:0 4px 18px rgba(0,0,0,0.18);
     ">

<div class="caption">
  Esquematização das parcelas para medições e coletas de amostras.
</div>

</div>

<h1 class="campo-titulo">Atividades executadas</h1>

<div>

<p style="line-height:2;">

Foram inventariadas dez parcelas durante campanhas realizadas entre maio de 2023 e junho de 2024.

</p>

<p style="line-height:2;">

As parcelas foram distribuídas em diferentes classes de declividade, tornando o deslocamento em campo mais lento e exigindo, em alguns casos, o uso de cordas para garantir a segurança da equipe.

</p>


</div>

<hr style="margin:40px 0; border:none; border-top:1px solid rgba(0,0,0,.12);">

<div class="atividades-fotos" style="max-width:900px; margin:0 auto;">

<img src="{{ '/assets/img/campo1.jpg' | relative_url }}"
     style="width:100%; height:240px; object-fit:cover; border-radius:14px; box-shadow:0 4px 18px rgba(0,0,0,0.15);">

<img src="{{ '/assets/img/campo2.jpg' | relative_url }}"
     style="width:100%; height:240px; object-fit:cover; border-radius:14px; box-shadow:0 4px 18px rgba(0,0,0,0.15);">

<img src="{{ '/assets/img/campo6.jpg' | relative_url }}"
     style="width:100%; height:240px; object-fit:cover; border-radius:14px; box-shadow:0 4px 18px rgba(0,0,0,0.15);">

<img src="{{ '/assets/img/campo8.jpg' | relative_url }}"
     style="width:100%; height:240px; object-fit:cover; border-radius:14px; box-shadow:0 4px 18px rgba(0,0,0,0.15);">

</div>


<!-- CARDS RESULTADOS -->

<div style="
display:grid;
grid-template-columns:repeat(auto-fit,minmax(240px,1fr));
gap:24px;
margin:60px 0;
">

<div style="
background:white;
padding:28px;
border-radius:18px;
text-align:center;
box-shadow:0 4px 18px rgba(0,0,0,0.12);
border-top:6px solid #0d6b4c;
">

<div style="font-size:3rem; font-weight:700; color:#0d6b4c;">
851
</div>

<p>árvores inventariadas</p>

</div>

<div style="
background:white;
padding:28px;
border-radius:18px;
text-align:center;
box-shadow:0 4px 18px rgba(0,0,0,0.12);
border-top:6px solid #0d6b4c;
">

<div style="font-size:3rem; font-weight:700; color:#0d6b4c;">
774
</div>

<p>árvores com DAP ≥ 10 cm</p>

</div>

<div style="
background:white;
padding:28px;
border-radius:18px;
text-align:center;
box-shadow:0 4px 18px rgba(0,0,0,0.12);
border-top:6px solid #0d6b4c;
">

<div style="font-size:3rem; font-weight:700; color:#0d6b4c;">
236,7
</div>

<p>Mg.ha⁻¹ de biomassa acima do solo</p>

</div>

</div>