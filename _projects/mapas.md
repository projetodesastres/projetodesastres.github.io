---
layout: page
title: MAPAS DE CARACTERIZAÇÃO
description: Mapas temáticos produzidos no projeto.
img: assets/img/map9_usosolo.jpg
importance: 2
category: work
---

Esta seção reúne os mapas temáticos utilizados no projeto, incluindo localização, comunidades, pedologia, fitofisionomias, clima, geomorfologia, geologia, declividade e uso do solo.

<style>
.solo-box{
  margin-top:22px;
  background:rgba(255,255,255,0.92);
  border-radius:14px;
  padding:18px;
  box-shadow:0 4px 18px rgba(0,0,0,0.12);
  color:#000;
  font-size:0.95rem;
  line-height:1.55;
}

.solo-box details{
  background:rgba(255,255,255,0.75);
  border:1px solid rgba(0,0,0,0.12);
  border-radius:10px;
  padding:12px 14px;
  margin-top:12px;
}

.solo-box summary{
  cursor:pointer;
  font-weight:700;
  color:#0d6b4c;
}

.solo-box ul{
  padding-left:20px;
  margin-bottom:0;
}

.solo-box li{
  margin-bottom:8px;
}

.mapa-img-wrap{
  position:relative;
}

.mapa-img-wrap img{
  width:100%;
  height:auto;
  border-radius:12px;
  box-shadow:0 4px 18px rgba(0,0,0,0.18);
}

.mapa-btn-expandir{
  position:absolute;
  top:14px;
  right:14px;
  width:42px;
  height:42px;
  border:none;
  border-radius:50%;
  background:rgba(255,255,255,0.92);
  backdrop-filter:blur(8px);
  box-shadow:0 4px 14px rgba(0,0,0,.15);
  cursor:pointer;
  display:flex;
  align-items:center;
  justify-content:center;
  transition:.25s ease;
  opacity:.85;
  z-index:2;
}

.mapa-btn-expandir:hover{
  transform:scale(1.08);
  opacity:1;
  background:#fff;
}

.mapa-btn-expandir svg{
  width:18px;
  height:18px;
  stroke:#0d6b4c;
}

.mapa-downloads{
  display:flex;
  gap:14px;
  margin-top:14px;
  flex-wrap:wrap;
}

.mapa-downloads a{
  display:inline-flex;
  align-items:center;
  gap:7px;
  text-decoration:none;
  color:#0d6b4c;
  font-size:.88rem;
  font-weight:700;
  padding:7px 12px;
  border-radius:999px;
  background:rgba(255,255,255,0.78);
  border:1px solid rgba(13,107,76,0.18);
  box-shadow:0 3px 10px rgba(0,0,0,0.08);
  transition:.2s ease;
}

.mapa-downloads a:hover{
  background:#fff;
  color:#084c36;
  transform:translateY(-1px);
  text-decoration:none;
}

.mapa-downloads svg{
  width:16px;
  height:16px;
  stroke:#0d6b4c;
}

.mapa-contexto-wrapper{
  width:100%;
  display:flex;
  justify-content:center;
  margin:35px 0 55px 0;
}

.mapa-contexto-localizacao{
  max-width:850px;
  background:rgba(255,255,255,0.95);
  border-radius:22px;
  padding:30px 38px;
  box-shadow:0 6px 22px rgba(0,0,0,0.12);
  border-top:6px solid #0d6b4c;
  text-align:center;
}

.mapa-contexto-localizacao h3{
  margin-bottom:14px;
  color:#0d6b4c;
}

.mapa-contexto-localizacao p{
  line-height:1.85;
  margin:0;
}

.mapa-lightbox{
  display:none;
  position:fixed;
  inset:0;
  background:rgba(0,0,0,.92);
  z-index:9999;
  justify-content:center;
  align-items:center;
  padding:40px;
}

.mapa-lightbox.ativo{
  display:flex;
}

.mapa-lightbox img{
  max-width:94vw;
  max-height:92vh;
  object-fit:contain;
  border-radius:14px;
  background:white;
  padding:10px;
  box-shadow:0 8px 35px rgba(0,0,0,.35);
}

.mapa-lightbox-fechar{
  position:absolute;
  top:24px;
  right:28px;
  width:50px;
  height:50px;
  border:none;
  border-radius:50%;
  background:rgba(255,255,255,.15);
  color:white;
  font-size:1.8rem;
  cursor:pointer;
  backdrop-filter:blur(10px);
  transition:.25s;
}

.mapa-lightbox-fechar:hover{
  background:rgba(255,255,255,.25);
}
.clima-legenda{
  margin-top:18px;
  background:rgba(255,255,255,0.90);
  border-radius:12px;
  padding:16px 18px;
  box-shadow:0 4px 16px rgba(0,0,0,0.10);
  color:#000;
}

.clima-legenda h4{
  margin-bottom:10px;
  color:#0d6b4c;
  font-size:1.05rem;
}

.clima-legenda ul{
  padding-left:20px;
  margin-bottom:0;
}

.clima-legenda li{
  margin-bottom:8px;
  line-height:1.55;
}
</style>

<div class="row row-cols-1 row-cols-md-2">

  <div class="col mb-5">
    <h3>Localização</h3>
    <div class="mapa-img-wrap">
      <img src="{{ '/assets/img/map1_loc.jpg' | relative_url }}" alt="Mapa de localização">
      <button class="mapa-btn-expandir" onclick="abrirMapa('{{ '/assets/img/map1_loc.jpg' | relative_url }}')" aria-label="Expandir mapa de localização">
        <svg fill="none" viewBox="0 0 24 24" stroke-width="2" stroke="currentColor">
          <path stroke-linecap="round" stroke-linejoin="round" d="M15 3h6m0 0v6m0-6L14 10M9 21H3m0 0v-6m0 6l7-7"/>
        </svg>
      </button>
    </div>
  </div>

  <div class="col mb-5">
    <h3>Comunidades</h3>
    <div class="mapa-img-wrap">
      <img src="{{ '/assets/img/map2_comunidades.png' | relative_url }}" alt="Mapa de comunidades">
      <button class="mapa-btn-expandir" onclick="abrirMapa('{{ '/assets/img/map2_comunidades.png' | relative_url }}')" aria-label="Expandir mapa de comunidades">
        <svg fill="none" viewBox="0 0 24 24" stroke-width="2" stroke="currentColor">
          <path stroke-linecap="round" stroke-linejoin="round" d="M15 3h6m0 0v6m0-6L14 10M9 21H3m0 0v-6m0 6l7-7"/>
        </svg>
      </button>
    </div>
  </div>

</div>

<div class="mapa-contexto-wrapper">
  <div class="mapa-contexto-localizacao">
    <h3>Abrangência territorial do projeto</h3>

    <p>
      O projeto abrange o litoral do Paraná, com atividades concentradas no município de
      <strong>Morretes</strong> e áreas adjacentes conectadas pela
      <strong>BR-277</strong>. A área de estudo insere-se no corredor
      <strong>Serra do Mar – planície litorânea</strong>, envolvendo comunidades
      distribuídas entre os municípios litorâneos e setores de elevada relevância
      ambiental, caracterizados pela presença de remanescentes de vegetação natural,
      recursos hídricos e áreas de ocupação antrópica identificadas ao longo das
      diferentes décadas analisadas.
    </p>
  </div>
</div>

<div class="row row-cols-1 row-cols-md-2">

  <div class="col mb-5">
    <h3>Pedologia</h3>

    <div class="mapa-img-wrap">
      <img src="{{ '/assets/img/map3_pedologia.jpg' | relative_url }}" alt="Mapa de pedologia">
      <button class="mapa-btn-expandir" onclick="abrirMapa('{{ '/assets/img/map3_pedologia.jpg' | relative_url }}')" aria-label="Expandir mapa de pedologia">
        <svg fill="none" viewBox="0 0 24 24" stroke-width="2" stroke="currentColor">
          <path stroke-linecap="round" stroke-linejoin="round" d="M15 3h6m0 0v6m0-6L14 10M9 21H3m0 0v-6m0 6l7-7"/>
        </svg>
      </button>
    </div>

    <div class="solo-box">
      <p>
        Os solos são formados pela interação entre material de origem, relevo, clima, organismos e tempo.
        No Litoral do Paraná, a diversidade desses fatores resulta em uma ampla variedade de classes de solos.
      </p>

      <details>
        <summary>Argissolos</summary>
        <p>Solos constituídos por material mineral, apresentando horizonte B textural imediatamente abaixo do A ou E.</p>
        <ul>
          <li><strong>Argissolos Vermelho-Amarelos Alumínicos:</strong> solos de cores vermelho-amareladas e/ou amarelo-avermelhadas, com caráter alumínico na maior parte dos primeiros 100 cm do horizonte B.</li>
          <li><strong>Argissolos Vermelho-Amarelos Distróficos:</strong> solos de cores vermelho-amareladas e/ou amarelo-avermelhadas, com saturação por bases inferior a 50% na maior parte dos primeiros 100 cm do horizonte B.</li>
        </ul>
      </details>

      <details>
        <summary>Cambissolos</summary>
        <p>Solos constituídos por material mineral com horizonte B incipiente subjacente a qualquer tipo de horizonte superficial.</p>
        <ul>
          <li><strong>Cambissolos Háplicos Alumínicos:</strong> solos sem horizonte A húmico e sem caráter flúvico dentro de 150 cm da superfície, com caráter alumínico no horizonte B.</li>
          <li><strong>Cambissolos Flúvicos Tb Distróficos:</strong> solos com caráter flúvico dentro de 150 cm da superfície, argila de atividade baixa e saturação por bases inferior a 50%.</li>
        </ul>
      </details>

      <details>
        <summary>Espodossolos</summary>
        <p>Solos constituídos por material mineral, apresentando horizonte B espódico abaixo de horizonte E, A ou hístico.</p>
        <ul>
          <li><strong>Espodossolos Humilúvicos Órticos:</strong> solos com presença de horizonte espódico identificado pelos sufixos Bh e/ou Bhm, sem enquadramento como Hidro-hiperespessos, Hidromórficos ou Hiperespessos.</li>
        </ul>
      </details>

      <details>
        <summary>Gleissolos</summary>
        <p>Solos constituídos por material mineral, com horizonte glei iniciando-se nos primeiros 50 cm da superfície ou até 150 cm em condições específicas.</p>
        <ul>
          <li><strong>Gleissolos Háplicos Tb Distróficos:</strong> solos com argila de atividade baixa e saturação por bases inferior a 50%.</li>
          <li><strong>Gleissolos Sálicos Sódicos:</strong> solos com caráter sálico e caráter sódico em um ou mais horizontes dentro de 100 cm da superfície.</li>
        </ul>
      </details>

      <details>
        <summary>Neossolos</summary>
        <p>Solos pouco evoluídos, constituídos por material mineral ou orgânico, sem horizonte B diagnóstico.</p>
        <ul>
          <li><strong>Neossolos Litólicos Distróficos:</strong> solos com contato lítico ou lítico fragmentário dentro de 50 cm da superfície, com saturação por bases inferior a 50%.</li>
        </ul>
      </details>
    </div>
  </div>

  <div class="col mb-5">
    <h3>Fitofisionomias</h3>

    <div class="mapa-img-wrap">
      <img src="{{ '/assets/img/map4_fitofisionomias.jpg' | relative_url }}" alt="Mapa de fitofisionomias">
      <button class="mapa-btn-expandir" onclick="abrirMapa('{{ '/assets/img/map4_fitofisionomias.jpg' | relative_url }}')" aria-label="Expandir mapa de fitofisionomias">
        <svg fill="none" viewBox="0 0 24 24" stroke-width="2" stroke="currentColor">
          <path stroke-linecap="round" stroke-linejoin="round" d="M15 3h6m0 0v6m0-6L14 10M9 21H3m0 0v-6m0 6l7-7"/>
        </svg>
      </button>
    </div>

    <div style="height:420px; margin-top:25px;">
      <canvas id="graficoFitofisionomias"></canvas>
    </div>
  </div>

  <div class="col mb-5">
    <h3>Hidrografia</h3>

    <div class="mapa-img-wrap">
      <img src="{{ '/assets/img/map11_hidro.jpg' | relative_url }}" alt="Mapa da hidrografia">
      <button class="mapa-btn-expandir" onclick="abrirMapa('{{ '/assets/img/map11_hidro.jpg' | relative_url }}')" aria-label="Expandir mapa de hidrografia">
        <svg fill="none" viewBox="0 0 24 24" stroke-width="2" stroke="currentColor">
          <path stroke-linecap="round" stroke-linejoin="round" d="M15 3h6m0 0v6m0-6L14 10M9 21H3m0 0v-6m0 6l7-7"/>
        </svg>
      </button>
    </div>
</div>

<div class="col mb-5">
  <h3>Clima</h3>

  <div class="mapa-img-wrap">
    <img src="{{ '/assets/img/map5_climas.jpg' | relative_url }}" alt="Mapa de climas">
    <button class="mapa-btn-expandir" onclick="abrirMapa('{{ '/assets/img/map5_climas.jpg' | relative_url }}')" aria-label="Expandir mapa de clima">
      <svg fill="none" viewBox="0 0 24 24" stroke-width="2" stroke="currentColor">
        <path stroke-linecap="round" stroke-linejoin="round" d="M15 3h6m0 0v6m0-6L14 10M9 21H3m0 0v-6m0 6l7-7"/>
      </svg>
    </button>
  </div>

<div class="solo-box">

  <details>
    <summary>Af</summary>
    <p>
      Clima tropical úmido, sem estação seca definida, com chuvas bem distribuídas
      ao longo do ano.
    </p>
  </details>

  <details>
    <summary>Cfa</summary>
    <p>
      Clima subtropical úmido, sem estação seca definida, com verão quente.
    </p>
  </details>

  <details>
    <summary>Cfa/Af</summary>
    <p>
      Área de transição entre o clima subtropical úmido de verão quente
      e o clima tropical úmido.
    </p>
  </details>

  <details>
    <summary>Cfa/Cfb</summary>
    <p>
      Área de transição entre o clima subtropical úmido de verão quente
      e o clima subtropical úmido de verão ameno.
    </p>
  </details>

  <details>
    <summary>Cfb</summary>
    <p>
      Clima subtropical úmido, sem estação seca definida, com verão ameno.
    </p>
  </details>

  <details>
    <summary>Cfb/Cfa</summary>
    <p>
      Área de transição entre o clima subtropical úmido de verão ameno
      e o clima subtropical úmido de verão quente.
    </p>
  </details>

</div> <!-- fecha solo-box -->

</div> <!-- fecha coluna Clima -->

  <div class="col mb-5">
    <h3>Geomorfologia</h3>

    <div class="mapa-img-wrap">
      <img src="{{ '/assets/img/map6_geomorfologia.jpg' | relative_url }}" alt="Mapa de geomorfologia">
      <button class="mapa-btn-expandir" onclick="abrirMapa('{{ '/assets/img/map6_geomorfologia.jpg' | relative_url }}')" aria-label="Expandir mapa de geomorfologia">
        <svg fill="none" viewBox="0 0 24 24" stroke-width="2" stroke="currentColor">
          <path stroke-linecap="round" stroke-linejoin="round" d="M15 3h6m0 0v6m0-6L14 10M9 21H3m0 0v-6m0 6l7-7"/>
        </svg>
      </button>
    </div>
</div>


  <div class="col mb-5">
    <h3>Geologia</h3>

    <div class="mapa-img-wrap">
      <img src="{{ '/assets/img/mapas_caracterizacao/MAPA1.1.png' | relative_url }}" alt="Mapa de geologia" style="aspect-ratio: 2296 / 2176; object-fit: contain; object-position: top; background: white;">
      <button class="mapa-btn-expandir" onclick="abrirMapa('{{ '/assets/img/mapas_caracterizacao/MAPA1.1.png' | relative_url }}')" aria-label="Expandir mapa de geologia">
        <svg fill="none" viewBox="0 0 24 24" stroke-width="2" stroke="currentColor">
          <path stroke-linecap="round" stroke-linejoin="round" d="M15 3h6m0 0v6m0-6L14 10M9 21H3m0 0v-6m0 6l7-7"/>
        </svg>
      </button>
    </div>
  </div>

  <div class="col mb-5">
    <h3>Declividade</h3>

    <div class="mapa-img-wrap">
      <img src="{{ '/assets/img/map8_declividade.jpg' | relative_url }}" alt="Mapa de declividade">
      <button class="mapa-btn-expandir" onclick="abrirMapa('{{ '/assets/img/map8_declividade.jpg' | relative_url }}')" aria-label="Expandir mapa de declividade">
        <svg fill="none" viewBox="0 0 24 24" stroke-width="2" stroke="currentColor">
          <path stroke-linecap="round" stroke-linejoin="round" d="M15 3h6m0 0v6m0-6L14 10M9 21H3m0 0v-6m0 6l7-7"/>
        </svg>
      </button>
    </div>
  </div>

</div> <!-- fecha a row dos mapas -->

<div id="mapaLightbox" class="mapa-lightbox">
  <button class="mapa-lightbox-fechar" onclick="fecharMapa()" aria-label="Fechar mapa">×</button>
  <img id="mapaLightboxImg" src="" alt="Mapa ampliado">
</div>

<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>

<script>
function abrirMapa(src){
  document.getElementById("mapaLightboxImg").src = src;
  document.getElementById("mapaLightbox").classList.add("ativo");
}

function fecharMapa(){
  document.getElementById("mapaLightbox").classList.remove("ativo");
  document.getElementById("mapaLightboxImg").src = "";
}

document.getElementById("mapaLightbox").addEventListener("click", function(e){
  if(e.target.id === "mapaLightbox"){
    fecharMapa();
  }
});

document.addEventListener("keydown", function(e){
  if(e.key === "Escape"){
    fecharMapa();
  }
});

const ctxFitofisionomias = document.getElementById("graficoFitofisionomias");

new Chart(ctxFitofisionomias, {
  type: "bar",
  data: {
    labels: [
      "Fl. Omb. Den. Alto-Montana",
      "Fl. Omb. Den. Montana",
      "Fl. Omb. Den. Submontana",
      "Fl. Omb. Den. Terras Baixas",
      "Fl. Omb. Mista Montana",
      "Ref. Veg. Alto-Montano Herbáceo",
      "Form. Pion. fluvial/lacustre",
      "Form. Pion. fluviomarinha arbórea",
      "Vegetação Secundária",
      "Agropecuária",
      "Influência Urbana"
    ],
    datasets: [{
      label: "Área (km²)",
      data: [166.15, 1280.20, 1732.89, 940.66, 19.78, 3.11, 4.71, 403.46, 349.61, 446.14, 101.26],
      backgroundColor: "rgba(18,107,76,0.82)",
      borderColor: "rgba(10,75,52,1)",
      borderWidth: 1,
      borderRadius: 4
    }]
  },
  options: {
    indexAxis: "y",
    responsive: true,
    maintainAspectRatio: false,
    plugins: {
      legend: {
        display: false
      },
      title: {
        display: true,
        text: "Áreas ocupadas pelas fitofisionomias no Litoral do Paraná",
        color: "#000",
        font: {
          size: 16,
          weight: "bold"
        }
      },
      tooltip: {
        callbacks: {
          label: function(context) {
            return context.raw.toLocaleString("pt-BR", {
              minimumFractionDigits: 2,
              maximumFractionDigits: 2
            }) + " km²";
          }
        }
      }
    },
    scales: {
      x: {
        beginAtZero: true,
        grid: {
          display: false
        },
        ticks: {
          color: "#000"
        },
        title: {
          display: true,
          text: "Área (km²)",
          color: "#000"
        }
      },
      y: {
        grid: {
          display: false
        },
        ticks: {
          color: "#000",
          font: {
            size: 10
          }
        }
      }
    }
  }
});
</script>
