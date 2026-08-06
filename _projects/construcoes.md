---
layout: page
title: MAPEAMENTO DAS CONSTRUÇÕES
description: Mapeamento temporal das construções ao longo das rodovias no Litoral do Paraná.
img: assets/img/mapaconstrucoes.jpg
importance: 3
category: work
---

<style>
.constr-page{
  margin-top:30px;
}

.constr-abertura{
  display:grid;
  grid-template-columns:1fr .95fr;
  gap:42px;
  align-items:center;
  margin:35px 0 70px;
}

.constr-img-principal{
    display:flex;
    justify-content:center;
    align-items:center;
}

.constr-img-principal img{
    width:85%;          /* ajuste entre 50% e 80% */
    max-width:850px;    /* tamanho máximo */
    height:auto;

    display:block;

    border-radius:0;

    box-shadow:0 8px 28px rgba(0,0,0,.18);
}

.constr-texto{
  border-left:7px solid #126b4c;
  padding-left:32px;
}

.constr-label{
  display:inline-flex;
  align-items:center;
  gap:8px;
  color:#126b4c;
  font-weight:900;
  text-transform:uppercase;
  letter-spacing:.08em;
  font-size:.85rem;
  margin-bottom:12px;
}

.constr-texto h2{
  margin-top:0 !important;
  color:#123b2b;
  text-align:center;
}

.constr-texto p{
  font-size:1.28rem !important;
  line-height:1.9;
}

.constr-fluxo p{
  font-size:1.24rem !important;
  line-height:1.9;
}

.constr-bloco-texto p{
  font-size:1.24rem !important;
  line-height:1.9;
}

.constr-img-larga img{
  width:65%;
  display:block;
  margin:0 auto;
  border-radius:20px;
  box-shadow:0 8px 28px rgba(0,0,0,.18);
}

.constr-caption{
  text-align:center;
  font-style:italic;
  font-size:1rem;
  margin-top:12px;
}

.constr-metricas{
  display:grid;
  grid-template-columns:repeat(4,1fr);
  gap:0;
  margin:55px 0;
  border-top:2px solid rgba(18,107,76,.35);
  border-bottom:2px solid rgba(18,107,76,.35);
}

.constr-metrica{
  padding:24px 18px;
  text-align:center;
  border-right:1px solid rgba(18,107,76,.22);
}

.constr-metrica:last-child{
  border-right:none;
}

.constr-metrica i{
  display:block;
  color:#126b4c;
  font-size:2rem;
  margin-bottom:10px;
}

.constr-metrica strong{
  display:block;
  color:#123b2b;
  font-size:2.2rem;
  line-height:1.1;
}

.constr-metrica span{
  display:block;
  font-weight:800;
  color:#43564b;
  margin-top:8px;
}

.constr-fluxo{
  margin:70px 0;
}

.constr-fluxo h2{
  color:#123b2b;
  margin-bottom:25px;
  text-align:center;
}

.constr-fluxo p{
  font-size:1.13rem !important;
  line-height:1.85;
  margin-bottom:45px;
}

.constr-linha{
  display:grid;
  grid-template-columns:repeat(6,1fr);
  gap:0;
  border-top:3px solid #126b4c;
  padding-top:28px;
}

.constr-etapa{
  position:relative;
  padding:0 14px;
  text-align:center;
}

.constr-etapa::before{
  content:"";
  position:absolute;
  top:-38px;
  left:50%;
  transform:translateX(-50%);
  width:18px;
  height:18px;
  border-radius:50%;
  background:#126b4c;
  box-shadow:0 0 0 7px rgba(18,107,76,.14);
}

.constr-etapa i{
  font-size:1.9rem;
  color:#126b4c;
  margin-bottom:10px;
}

.constr-etapa strong{
  display:block;
  color:#123b2b;
  font-size:1.02rem;
  margin-bottom:8px;
  line-height:1.35;
}

.constr-etapa span{
  font-size:.95rem;
  line-height:1.5;
}

.constr-imagem-unica{
    margin:65px 0;
    text-align:center;
}

.constr-imagem-unica img{
    width:100%;
    max-width:1000px;      /* ajuste se quiser maior ou menor */
    height:auto;

    border-radius:18px;

    box-shadow:0 8px 24px rgba(0,0,0,.18);

    display:block;
    margin:0 auto;
}

.constr-bloco-texto{
  margin:50px 0;
  padding:26px 0;
  border-top:1px solid rgba(18,107,76,.25);
  border-bottom:1px solid rgba(18,107,76,.25);
}

.constr-bloco-texto p{
  font-size:1.13rem !important;
  line-height:1.85;
}

.constr-painel{
  margin:75px 0 40px;
}

.constr-controle{
  display:flex;
  justify-content:space-between;
  align-items:center;
  gap:24px;
  margin-bottom:22px;
  padding-bottom:16px;
  border-bottom:2px solid rgba(18,107,76,.28);
}

.constr-controle h2{
  margin:0 !important;
  color:#123b2b;
  text-align:center;
  width:100%;
}

.constr-select-wrap{
  display:flex;
  align-items:center;
  gap:10px;
}

.constr-select-wrap label{
  font-weight:900;
  color:#126b4c;
}

.constr-select-wrap select{
  padding:11px 15px;
  border-radius:999px;
  border:2px solid rgba(18,107,76,.35);
  background:white;
  font-weight:800;
  color:#123b2b;
}

.constr-visual{
  display:grid;
  grid-template-columns:1.45fr .55fr;
  gap:28px;
  align-items:start;
}

.constr-grafico{
  height:480px;
  padding:20px 0;
}

.constr-ranking{
  border-left:4px solid #126b4c;
  padding-left:22px;
}

.constr-ranking h3{
  margin-top:0 !important;
  color:#123b2b;
}

.constr-ranking-item{
  display:flex;
  justify-content:space-between;
  gap:12px;
  padding:12px 0;
  border-bottom:1px solid rgba(0,0,0,.14);
  font-size:1.08rem;
}

.constr-ranking-item span{
  font-weight:800;
}

.constr-ranking-item strong{
  color:#126b4c;
  white-space:nowrap;
}

.constr-tabela{
  margin-top:55px;
  overflow-x:auto;
}

.constr-tabela h2{
  color:#123b2b;
  text-align:center;
}

.constr-tabela table{
  width:100%;
  border-collapse:collapse;
  font-size:1.08rem;
}

.constr-tabela th{
  background:#126b4c;
  color:white;
  text-align:center;
  padding:14px;
}

.constr-tabela td{
  padding:13px;
  text-align:center;
  border:1px solid rgba(0,0,0,.14);
}

.constr-tabela tr:nth-child(even){
  background:rgba(18,107,76,.045);
}

.constr-tabela tr:last-child{
  font-weight:900;
  background:rgba(18,107,76,.13);
}

@media(max-width:1000px){
  .constr-abertura,
  .constr-dupla,
  .constr-visual,
  .constr-metricas,
  .constr-linha{
    grid-template-columns:1fr;
  }

  .constr-metrica{
    border-right:none;
    border-bottom:1px solid rgba(18,107,76,.22);
  }

  .constr-controle{
    flex-direction:column;
    align-items:flex-start;
  }

  .constr-linha{
    border-top:none;
    gap:28px;
  }

  .constr-etapa::before{
    display:none;
  }
  .post-header .post-title{
    text-align:center;
  }
}
</style>

<div class="constr-page">

<section class="constr-abertura">

  <div class="constr-texto">
    <div class="constr-label">
      <i class="fas fa-road"></i>
      Ocupação ao longo das rodovias
    </div>

    <h2>Mapeamento de construções no Litoral do Paraná</h2>

    <p>
      Esta seção apresenta o mapeamento das construções localizadas ao longo das principais rodovias do Litoral do Paraná, permitindo visualizar a distribuição das ocupações na área de influência da malha viária.
    </p>

    <p>
      A delimitação da área de estudo foi baseada na <strong>Área de Influência Indireta (AII)</strong> definida no <strong>Relatório de Impacto Ambiental</strong> da rodovia <strong>PR-340</strong>, no trecho entre a <strong>BR-277</strong> e o município de <strong>Antonina</strong>.
    </p>
  </div>

  <div class="constr-img-principal">
    <img src="{{ '/assets/img/construcoes.jpg' | relative_url }}" alt="Construções ao longo das rodovias">
    
  </div>

</section>

<section class="constr-metricas">

  <div class="constr-metrica">
    <i class="fas fa-calendar-alt"></i>
    <strong>2010–2013</strong>
    <span>Primeiro intervalo</span>
  </div>

  <div class="constr-metrica">
    <i class="fas fa-calendar-check"></i>
    <strong>2019–2023</strong>
    <span>Segundo intervalo</span>
  </div>

  <div class="constr-metrica">
    <i class="fas fa-draw-polygon"></i>
    <strong>210 m</strong>
    <span>Buffer a partir do eixo</span>
  </div>

  <div class="constr-metrica">
    <i class="fas fa-arrow-trend-up"></i>
    <strong>45,70%</strong>
    <span>Aumento relativo</span>
  </div>

</section>

<section class="constr-fluxo">

  <h2>Procedimento metodológico</h2>

  <p>
    Este produto apresenta o <strong>mapeamento das construções</strong> localizadas na faixa de influência das rodovias do Litoral do Paraná, permitindo analisar a evolução da ocupação do território em diferentes períodos. As informações foram obtidas por meio da interpretação de imagens históricas do <strong>Google Earth Pro</strong>, possibilitando identificar a expansão das edificações ao longo dos principais eixos rodoviários da região.
  </p>

  <div class="constr-linha">

    <div class="constr-etapa">
      <i class="fas fa-road"></i>
      <strong>1. Definição das rodovias</strong>
    </div>

    <div class="constr-etapa">
      <i class="fas fa-expand-arrows-alt"></i>
      <strong>2. Criação do buffer</strong>
     </div>

    <div class="constr-etapa">
      <i class="fas fa-globe-americas"></i>
      <strong>3. Seleção das imagens</strong>
     </div>

    <div class="constr-etapa">
      <i class="fas fa-draw-polygon"></i>
      <strong>4. Vetorização das construções</strong>
     </div>

    <div class="constr-etapa">
      <i class="fas fa-city"></i>
      <strong>5. Exclusão da mancha urbana</strong>
     </div>

    <div class="constr-etapa">
      <i class="fas fa-chart-column"></i>
      <strong>6. Comparação temporal</strong>
    </div>

  </div>

</section>

<div class="constr-img-larga">
  <img src="{{ '/assets/img/mapaconstrucoes.jpg' | relative_url }}" alt="Mapa das construções mapeadas">
  <div class="constr-caption">Mapeamento das construções ao longo das rodovias na Região do Litoral do Paraná.</div>
</div>

<section class="constr-bloco-texto">

  <p>
    O mapeamento contempla uma faixa de <strong>210 metros</strong> ao longo das rodovias do Litoral do Paraná, abrangendo a área de influência utilizada para a análise da ocupação do território. Essa delimitação permite representar de forma padronizada as construções localizadas nas proximidades dos principais eixos viários da região.
  </p>

  <p>
     Para avaliar a <strong>evolução da ocupação ao longo do tempo</strong>, foram considerados <strong>dois períodos de análise</strong>, com aproximadamente dez anos de intervalo. Em razão da disponibilidade das imagens de alta resolução, foram utilizadas cenas compreendidas entre <strong>2010 e 2013</strong> para o primeiro período e entre <strong>2019 e 2023</strong> para o segundo, possibilitando comparar a expansão das edificações ao longo das rodovias.
  </p>

</section>

<section class="constr-imagem-unica">

    <img src="{{ '/assets/img/const.jpg' | relative_url }}"
         alt="Mapeamento das construções">

</section>

<section class="constr-bloco-texto">

  <p>
    O critério de mapeamento considerou construções isoladas e conjuntos de construções. Construções próximas entre si,
    porém não contíguas, foram consideradas distintas. Já construções com continuidade da área construída e mesma cobertura,
    sem possibilidade de distinção visual, foram registradas como uma única construção.
  </p>

  <p>
     O levantamento concentrou-se nas construções localizadas fora dos perímetros urbanos, priorizando as áreas diretamente influenciadas pelas rodovias. Nas proximidades dos centros urbanos, onde as edificações formam conjuntos contínuos e caracterizam a malha urbana, essas áreas foram consideradas como parte da ocupação consolidada dos municípios.
  </p>

</section>

<section class="constr-painel">

  <div class="constr-controle">
    <h2>Análise quantitativa por rodovia</h2>

    <div class="constr-select-wrap">
      <label for="construcaoSelect">Indicador</label>
      <select id="construcaoSelect">
        <option value="periodo1">Nº edificações 2010–2013</option>
        <option value="periodo2">Nº edificações 2019–2023</option>
        <option value="aumento">Aumento no nº de edificações</option>
        <option value="percentual">Aumento em %</option>
      </select>
    </div>
  </div>

  <div class="constr-visual">

    <div class="constr-grafico">
      <canvas id="graficoConstrucoes"></canvas>
    </div>

    <div class="constr-ranking">
      <h3 id="graficoConstrucoesTitulo">Nº edificações 2010–2013</h3>
      <div id="rankingConstrucoes"></div>
    </div>

  </div>

</section>

<section class="constr-tabela">

  <h2>Tabela síntese do mapeamento</h2>

  <table>
    <thead>
      <tr>
        <th>Rodovia</th>
        <th>2010–2013</th>
        <th>2019–2023</th>
        <th>Aumento</th>
        <th>Aumento (%)</th>
      </tr>
    </thead>
    <tbody>
      <tr><td>BR-277</td><td>706</td><td>1.058</td><td>352</td><td>49,86</td></tr>
      <tr><td>PR-340</td><td>478</td><td>702</td><td>224</td><td>46,86</td></tr>
      <tr><td>PR-400</td><td>103</td><td>146</td><td>43</td><td>41,75</td></tr>
      <tr><td>PR-405</td><td>718</td><td>803</td><td>85</td><td>11,84</td></tr>
      <tr><td>PR-407</td><td>131</td><td>227</td><td>96</td><td>73,28</td></tr>
      <tr><td>PR-408</td><td>283</td><td>476</td><td>193</td><td>68,20</td></tr>
      <tr><td>PR-410</td><td>275</td><td>433</td><td>158</td><td>57,45</td></tr>
      <tr><td>PR-411</td><td>456</td><td>679</td><td>223</td><td>48,90</td></tr>
      <tr><td>PR-508</td><td>439</td><td>705</td><td>266</td><td>60,59</td></tr>
      <tr><td>Total</td><td>3.589</td><td>4.171</td><td>1.640</td><td>45,70</td></tr>
    </tbody>
  </table>

</section>

</div>

<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>

<script>
const rodovias = [
  "BR-277", "PR-340", "PR-400", "PR-405", "PR-407",
  "PR-408", "PR-410", "PR-411", "PR-508"
];

const construcoes = {
  periodo1: {
    label: "Nº edificações 2010–2013",
    dados: [706, 478, 103, 718, 131, 283, 275, 456, 439]
  },
  periodo2: {
    label: "Nº edificações 2019–2023",
    dados: [1058, 702, 146, 803, 227, 476, 433, 679, 705]
  },
  aumento: {
    label: "Aumento no nº de edificações",
    dados: [352, 224, 43, 85, 96, 193, 158, 223, 266]
  },
  percentual: {
    label: "Aumento em %",
    dados: [49.86, 46.86, 41.75, 11.84, 73.28, 68.20, 57.45, 48.90, 60.59]
  }
};

function formatarConstrucao(valor, chave) {
  if (chave === "percentual") {
    return valor.toLocaleString("pt-BR", {
      minimumFractionDigits: 2,
      maximumFractionDigits: 2
    }) + "%";
  }

  return valor.toLocaleString("pt-BR");
}

const ctxConstrucoes = document.getElementById("graficoConstrucoes");

let graficoConstrucoes = new Chart(ctxConstrucoes, {
  type: "bar",
  data: {
    labels: rodovias,
    datasets: [{
      label: construcoes.periodo1.label,
      data: construcoes.periodo1.dados,
      backgroundColor: "rgba(18,107,76,0.86)",
      borderColor: "rgba(7,56,39,1)",
      borderWidth: 1,
      borderRadius: 7,
      barPercentage: 0.72,
      categoryPercentage: 0.72
    }]
  },
  options: {
    responsive: true,
    maintainAspectRatio: false,
    animation: { duration: 650 },
    plugins: {
      legend: { display: false },
      tooltip: {
        titleFont: { size: 15, weight: "bold" },
        bodyFont: { size: 15 },
        callbacks: {
          label: function(context) {
            const chave = document.getElementById("construcaoSelect").value;
            return formatarConstrucao(context.raw, chave);
          }
        }
      }
    },
    scales: {
      x: {
        grid: { display: false },
        ticks: {
          color:"#111",
          font:{ size:15, weight:"700" }
        }
      },
      y: {
        beginAtZero: true,
        grid: { display: false },
        ticks: {
          color:"#111",
          font:{ size:15, weight:"700" },
          callback:function(value){
            return value.toLocaleString("pt-BR");
          }
        }
      }
    }
  }
});

function atualizarRankingConstrucoes(chave) {
  const container = document.getElementById("rankingConstrucoes");

  const dados = construcoes[chave].dados
    .map((valor, index) => ({
      rodovia: rodovias[index],
      valor: valor
    }))
    .sort((a, b) => b.valor - a.valor);

  container.innerHTML = dados.map((item, index) => `
    <div class="constr-ranking-item">
      <span>${index + 1}. ${item.rodovia}</span>
      <strong>${formatarConstrucao(item.valor, chave)}</strong>
    </div>
  `).join("");
}

function atualizarGraficoConstrucoes(chave) {
  graficoConstrucoes.data.datasets[0].label = construcoes[chave].label;
  graficoConstrucoes.data.datasets[0].data = construcoes[chave].dados;
  graficoConstrucoes.update();

  document.getElementById("graficoConstrucoesTitulo").textContent = construcoes[chave].label;
  atualizarRankingConstrucoes(chave);
}

document.getElementById("construcaoSelect").addEventListener("change", function() {
  atualizarGraficoConstrucoes(this.value);
});

atualizarRankingConstrucoes("periodo1");
</script>