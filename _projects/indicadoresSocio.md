---
layout: page
title: INDICADORES SOCIOECONÔMICOS
description: Indicadores socioeconômicos dos municípios do Litoral do Paraná.
img: assets/img/reuniao4.jpg
importance: 3
category: work
---

A região do Litoral do Paraná é composta pelo conjunto de sete municípios, sendo eles: Matinhos, Pontal do Paraná, Paranaguá, Morretes, Antonina, Guaratuba e Guaraqueçaba. Possui uma população de 301.405 habitantes e um Produto Interno Bruto de R$ 71,36 bilhões.

Os gráficos abaixo apresentam indicadores socioeconômicos dos municípios do Litoral do Paraná, incluindo população, densidade demográfica, PIB per capita, IDHM e áreas territoriais/urbanizadas.

<style>
.painel-indicadores{
  margin-top:35px;
}

.painel-topo{
  display:grid;
  grid-template-columns:1.2fr .8fr;
  gap:22px;
  margin-bottom:24px;
}

.painel-resumo{
  background:rgba(255,255,255,.96);
  border-radius:18px;
  padding:26px;
  box-shadow:0 4px 18px rgba(0,0,0,.12);
  border-left:6px solid #126b4c;
}

.painel-resumo h2{
  margin-top:0;
  margin-bottom:12px;
  color:#126b4c;
}

.painel-resumo p{
  font-size:1.1rem !important;
  line-height:1.75;
  margin-bottom:0;
}

.painel-controle{
  background:linear-gradient(135deg, rgba(18,107,76,.96), rgba(7,56,39,.92));
  color:#fff;
  border-radius:18px;
  padding:26px;
  box-shadow:0 4px 18px rgba(0,0,0,.16);
  display:flex;
  flex-direction:column;
  justify-content:center;
}

.painel-controle label{
  font-size:.95rem;
  font-weight:800;
  text-transform:uppercase;
  letter-spacing:.08em;
  margin-bottom:10px;
}

.painel-controle select{
  width:100%;
  padding:13px 14px;
  border:none;
  border-radius:12px;
  font-size:1.05rem;
  font-weight:700;
  color:#123;
  background:#fff;
}

.painel-kpis{
  display:grid;
  grid-template-columns:repeat(4,1fr);
  gap:16px;
  margin:24px 0;
}

.painel-kpi{
  background:rgba(255,255,255,.96);
  border-radius:16px;
  padding:20px;
  box-shadow:0 4px 16px rgba(0,0,0,.12);
  border-top:5px solid #126b4c;
}

.painel-kpi span{
  display:block;
  font-size:.95rem !important;
  font-weight:800;
  color:#455;
  line-height:1.25;
}

.painel-kpi strong{
  display:block;
  margin-top:10px;
  font-size:1.9rem !important;
  color:#126b4c;
  line-height:1.1;
}

.painel-visual{
  display:grid;
  grid-template-columns:1.45fr .55fr;
  gap:22px;
  align-items:stretch;
  margin-top:28px;
}

.painel-card{
  background:rgba(255,255,255,.97);
  border-radius:18px;
  box-shadow:0 4px 18px rgba(0,0,0,.13);
  overflow:hidden;
}

.painel-card-titulo{
  background:#126b4c;
  color:#fff;
  padding:13px 18px;
  font-size:1.05rem !important;
  font-weight:800;
}

.painel-grafico{
  height:520px;
}

.painel-canvas-wrap{
  height:455px;
  padding:24px 24px 18px 24px;
}

.painel-canvas-wrap canvas{
  width:100% !important;
  height:100% !important;
}

.painel-ranking{
  min-height:520px;
}

#rankingIndicadores{
  padding:16px 18px;
}

.painel-ranking-item{
  display:flex;
  justify-content:space-between;
  align-items:center;
  gap:14px;
  padding:13px 0;
  border-bottom:1px solid rgba(0,0,0,.12);
  font-size:1.05rem !important;
  line-height:1.35 !important;
}

.painel-ranking-item span{
  font-weight:700;
}

.painel-ranking-item strong{
  color:#126b4c;
  white-space:nowrap;
  font-weight:800;
}

.painel-ranking-item:first-child{
  background:rgba(18,107,76,.08);
  margin:0 -8px;
  padding:13px 8px;
  border-radius:10px;
}

.painel-tabela{
  margin-top:32px;
  overflow-x:auto;
}

.painel-tabela table{
  width:100%;
  border-collapse:collapse;
  font-size:1.15rem !important;
}

.painel-tabela th{
  background:#126b4c;
  color:#fff;
  font-weight:800;
  font-size:1.1rem !important;
  padding:15px 14px;
  text-align:center;
}

.painel-tabela td{
  padding:14px;
  border:1px solid rgba(0,0,0,.14);
  text-align:center;
  font-size:1.08rem !important;
}

.painel-tabela tr:nth-child(even){
  background:rgba(0,0,0,.035);
}

@media(max-width:1000px){
  .painel-topo,
  .painel-visual,
  .painel-kpis{
    grid-template-columns:1fr;
  }

  .painel-grafico,
  .painel-ranking{
    height:auto;
    min-height:auto;
  }

  .painel-canvas-wrap{
    height:430px;
  }

  .post-header .post-title{
    text-align:center;
  }

  .painel-resumo h2,
  .painel-card-titulo{
    text-align:center;
  }
}

</style>

<div class="painel-indicadores">

  <div class="painel-topo">

    <div class="painel-resumo">
      <h2>Painel socioeconômico do Litoral do Paraná</h2>
      <p>
        Selecione um indicador para comparar os sete municípios da região. O gráfico, os destaques e o ranking são atualizados automaticamente conforme o indicador escolhido.
      </p>
    </div>

    <div class="painel-controle">
      <label for="indicadorSelect">Selecionar indicador</label>

      <select id="indicadorSelect">
        <option value="populacao">População (habitantes) - 2022</option>
        <option value="densidade">Densidade demográfica (hab/km²) - 2022</option>
        <option value="pib">PIB per capita (R$) - 2023</option>
        <option value="idhm">IDHM - 2010</option>
        <option value="area">Área territorial (km²) - 2025</option>
        <option value="urbanizada">Área urbanizada (km²) - 2019</option>
      </select>
    </div>

  </div>

  <div class="painel-kpis">

    <div class="painel-kpi">
      <span>Indicador selecionado</span>
      <strong id="kpiIndicador">População</strong>
    </div>

    <div class="painel-kpi">
      <span>Maior valor</span>
      <strong id="kpiMaior">145.829</strong>
    </div>

    <div class="painel-kpi">
      <span>Município destaque</span>
      <strong id="kpiMunicipio">Paranaguá</strong>
    </div>

    <div class="painel-kpi">
      <span>Menor valor</span>
      <strong id="kpiMenor">7.430</strong>
    </div>

  </div>

  <div class="painel-visual">

    <div class="painel-card painel-grafico">
      <div class="painel-card-titulo" id="graficoTitulo">
        População (habitantes) - 2022
      </div>

      <div class="painel-canvas-wrap">
        <canvas id="graficoIndicadores"></canvas>
      </div>
    </div>

    <div class="painel-card painel-ranking">
      <div class="painel-card-titulo">Ranking municipal</div>
      <div id="rankingIndicadores"></div>
    </div>

  </div>

  <div class="painel-card painel-tabela">
    <div class="painel-card-titulo">Tabela de indicadores</div>

    <table>
      <thead>
        <tr>
          <th>Município</th>
          <th>Área territorial (km²) - 2025</th>
          <th>Área urbanizada</th>
          <th>População</th>
          <th>Densidade</th>
          <th>PIB per capita - 2023</th>
          <th>IDHM</th>
        </tr>
      </thead>

      <tbody>
        <tr><td>Antonina</td><td>890,065</td><td>7,92</td><td>18.091</td><td>20,29</td><td>R$ 55.368,68</td><td>0,687</td></tr>
        <tr><td>Guaraqueçaba</td><td>2.011,256</td><td>3,21</td><td>7.430</td><td>3,69</td><td>R$ 19.660,96</td><td>0,587</td></tr>
        <tr><td>Guaratuba</td><td>1.320,951</td><td>21,54</td><td>42.062</td><td>31,70</td><td>R$ 29.027,37</td><td>0,717</td></tr>
        <tr><td>Matinhos</td><td>117,479</td><td>20,26</td><td>39.259</td><td>332,99</td><td>R$ 29.246,91</td><td>0,743</td></tr>
        <tr><td>Morretes</td><td>686,489</td><td>11,43</td><td>18.309</td><td>26,74</td><td>R$ 29.204,87</td><td>0,686</td></tr>
        <tr><td>Paranaguá</td><td>821,427</td><td>39,00</td><td>145.829</td><td>177,23</td><td>R$ 104.860,51</td><td>0,750</td></tr>
        <tr><td>Pontal do Paraná</td><td>202,242</td><td>22,46</td><td>30.425</td><td>151,81</td><td>R$ 26.613,26</td><td>0,738</td></tr>
      </tbody>
    </table>
  </div>

</div>

<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>

<script>
const municipios = [
  "Antonina",
  "Guaraqueçaba",
  "Guaratuba",
  "Matinhos",
  "Morretes",
  "Paranaguá",
  "Pontal do Paraná"
];

const indicadores = {
  populacao: {
    nomeCurto: "População",
    label: "População (habitantes) - 2022",
    dados: [18091, 7430, 42062, 39259, 18309, 145829, 30425]
  },

  densidade: {
    nomeCurto: "Densidade",
    label: "Densidade demográfica (hab/km²) - 2022",
    dados: [20.29, 3.69, 31.70, 332.99, 26.74, 177.23, 151.81]
  },

  pib: {
    nomeCurto: "PIB per capita",
    label: "PIB per capita (R$) - 2023",
    dados: [55368.68, 19660.96, 29027.37, 29246.91, 29204.87, 104860.51, 26613.26]
  },

  idhm: {
    nomeCurto: "IDHM",
    label: "IDHM - 2010",
    dados: [0.687, 0.587, 0.717, 0.743, 0.686, 0.750, 0.738]
  },

  area: {
    nomeCurto: "Área",
    label: "Área territorial (km²) - 2025",
    dados: [890.065, 2011.256, 1320.951, 117.479, 686.489, 821.427, 202.242]
  },

  urbanizada: {
    nomeCurto: "Área urbanizada",
    label: "Área urbanizada (km²) - 2019",
    dados: [7.92, 3.21, 21.54, 20.26, 11.43, 39.00, 22.46]
  }
};

function formatarValor(valor, chave) {
  if (chave === "pib") {
    return "R$ " + valor.toLocaleString("pt-BR", {
      minimumFractionDigits: 2,
      maximumFractionDigits: 2
    });
  }

  if (chave === "idhm") {
    return valor.toLocaleString("pt-BR", {
      minimumFractionDigits: 3,
      maximumFractionDigits: 3
    });
  }

  if (chave === "densidade" || chave === "area" || chave === "urbanizada") {
    return valor.toLocaleString("pt-BR", {
      minimumFractionDigits: 2,
      maximumFractionDigits: 2
    });
  }

  return valor.toLocaleString("pt-BR");
}

const ctx = document.getElementById("graficoIndicadores");

let grafico = new Chart(ctx, {
  type: "bar",

  data: {
    labels: municipios,
    datasets: [{
      label: indicadores.populacao.label,
      data: indicadores.populacao.dados,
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

    animation: {
      duration: 650
    },

    plugins: {
      legend: {
        display: false
      },

      tooltip: {
        titleFont: {
          size: 15,
          weight: "bold"
        },
        bodyFont: {
          size: 15
        },
        callbacks: {
          label: function(context) {
            const chave = document.getElementById("indicadorSelect").value;
            return formatarValor(context.raw, chave);
          }
        }
      }
    },

    scales: {
      x: {
        grid: {
          display: false,
          drawBorder: false
        },

        ticks: {
          color: "#111",
          font: {
            size: 15,
            weight: "700"
          },
          maxRotation: 35,
          minRotation: 0
        }
      },

      y: {
        beginAtZero: true,

        grid: {
          display: false,
          drawBorder: false
        },

        ticks: {
          color: "#111",
          font: {
            size: 15,
            weight: "700"
          },
          callback: function(value) {
            return value.toLocaleString("pt-BR");
          }
        }
      }
    }
  }
});

function atualizarRanking(chave) {
  const container = document.getElementById("rankingIndicadores");

  const dados = indicadores[chave].dados
    .map((valor, index) => ({
      municipio: municipios[index],
      valor: valor
    }))
    .sort((a, b) => b.valor - a.valor);

  container.innerHTML = dados.map((item, index) => `
    <div class="painel-ranking-item">
      <span>${index + 1}. ${item.municipio}</span>
      <strong>${formatarValor(item.valor, chave)}</strong>
    </div>
  `).join("");

  document.getElementById("kpiMaior").textContent = formatarValor(dados[0].valor, chave);
  document.getElementById("kpiMunicipio").textContent = dados[0].municipio;
  document.getElementById("kpiMenor").textContent = formatarValor(dados[dados.length - 1].valor, chave);
}

function atualizarGrafico(chave) {
  grafico.data.datasets[0].label = indicadores[chave].label;
  grafico.data.datasets[0].data = indicadores[chave].dados;
  grafico.update();

  document.getElementById("graficoTitulo").textContent = indicadores[chave].label;
  document.getElementById("kpiIndicador").textContent = indicadores[chave].nomeCurto;

  atualizarRanking(chave);
}

document.getElementById("indicadorSelect").addEventListener("change", function() {
  atualizarGrafico(this.value);
});

atualizarGrafico("populacao");
</script>