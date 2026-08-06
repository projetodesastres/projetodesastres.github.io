---
layout: page
title: PRECIPITAÇÃO (Dados Históricos)
description: Caracterização das estações pluviométricas e da precipitação na Bacia Hidrográfica Litorânea.
img: assets/img/precipitacao.jpg
importance: 3
category: work
---

A precipitação anual de longo termo influencia significativamente o balanço hídrico da bacia hidrográfica e suas disponibilidades hídricas, por afetar o regime de escoamento superficial e as recargas das unidades aquíferas. Os dados de precipitação estão disponíveis em diferentes níveis de detalhamento em várias bases de dados, geralmente de acesso público ou obtidas mediante solicitação.

De acordo com o banco de dados <a href="https://www.snirh.gov.br/hidroweb/apresentacao" target="_blank">Hidroweb</a>, operado pela <a href="https://www.gov.br/ana/pt-br" target="_blank">Agência Nacional de Águas (ANA)</a>, e com informações disponibilizadas pela <a href="https://www.copel.com/site/" target="_blank">Companhia Paranaense de Energia Elétrica (COPEL)</a>, a rede pluviométrica da Bacia Hidrográfica Litorânea é composta por 95 postos fluviométricos cadastrados entre 1975 e 2015, dos quais 72 possuem dados disponíveis. Considerando períodos com falhas e alterações de localização durante o histórico de observação, recomenda-se a análise de 24 estações que continuam em operação.

<style>
.precip-box{
  margin: 35px 0;
  background: rgba(255,255,255,0.94);
  border-radius: 16px;
  padding: 22px;
  box-shadow: 0 4px 18px rgba(0,0,0,0.14);
  color: #000;
}

.precip-kpis{
  display: grid;
  grid-template-columns: repeat(auto-fit,minmax(180px,1fr));
  gap: 14px;
  margin: 30px 0;
}

.precip-kpi{
  background: rgba(255,255,255,0.96);
  border-radius: 14px;
  padding: 18px;
  border-top: 4px solid #0d6b4c;
  box-shadow: 0 4px 14px rgba(0,0,0,0.12);
}

.precip-kpi span{
  display:block;
  font-size:0.9rem;
  font-weight:600;
}

.precip-kpi strong{
  display:block;
  margin-top:8px;
  font-size:1.8rem;
  color:#0d6b4c;
}

.precip-chart{
  height: 620px;
  margin-top: 25px;
}

.precip-map{
  max-width: 900px;
  margin: 45px auto;
  text-align: center;
}

.precip-map img{
  width: 100%;
  height: auto;
  border-radius: 14px;
  box-shadow: 0 4px 18px rgba(0,0,0,0.18);
}

.precip-table{
  width:100%;
  border-collapse: collapse;
  font-size:0.92rem;
}

.precip-table th,
.precip-table td{
  border:1px solid rgba(0,0,0,0.18);
  padding:8px;
  text-align:left;
}

.precip-table th{
  background:#0d6b4c;
  color:#fff;
}

.precip-table tr:nth-child(even){
  background:rgba(0,0,0,0.04);
}

.precip-note{
  font-size:0.9rem;
  margin-top:10px;
  font-style:italic;
}

details.precip-details{
  margin-top: 25px;
  background: rgba(255,255,255,0.9);
  border-radius: 12px;
  padding: 14px 18px;
  border: 1px solid rgba(0,0,0,0.14);
}

details.precip-details summary{
  cursor:pointer;
  font-weight:700;
  color:#0d6b4c;
  font-size:1.05rem;
}

@media(max-width:768px){

  .precip-chart{
    height:520px;
  }

  .precip-table{
    font-size:0.8rem;
  }

  .post-header .post-title{
    text-align:center;
  }

  .precip-box h3,
  .precip-map h3{
    text-align:center;
  }

}
</style>

<div class="precip-kpis">

  <div class="precip-kpi">
    <span>Postos cadastrados</span>
    <strong>95</strong>
  </div>

  <div class="precip-kpi">
    <span>Postos com dados disponíveis</span>
    <strong>72</strong>
  </div>

  <div class="precip-kpi">
    <span>Estações recomendadas para análise</span>
    <strong>24</strong>
  </div>

  <div class="precip-kpi">
    <span>Maior PTAM registrada</span>
    <strong>3.522,8 mm</strong>
  </div>

</div>

<div class="precip-box">

  <h3>Precipitação total anual média nas estações da ANA</h3>

  <p>
    A estação <strong>Véu de Noiva</strong> apresenta os maiores totais pluviométricos da região, com 
    <strong>3.522,8 mm</strong> de precipitação total anual média, valor expressivo no contexto brasileiro.
  </p>

  <div class="precip-chart">
    <canvas id="graficoPrecipitacaoANA"></canvas>
  </div>

  <p class="precip-note">
    PTAM: Precipitação total anual média. Fonte: ÁGUAS PARANÁ; COBRAPE (2018).
  </p>

</div>

<div class="precip-map">

  <h3>Mapa de precipitação</h3>

  <img src="{{ '/assets/img/precipitacao.jpg' | relative_url }}"
       alt="Mapa de precipitação">

  <div class="caption">
    Distribuição espacial da precipitação na região de estudo.
  </div>

</div>

<div class="precip-box">

  <h3>Estações Pluviométricas da ANA</h3>

  <table class="precip-table">
    <thead>
      <tr>
        <th>Código</th>
        <th>Nome</th>
        <th>PTAM (mm)</th>
      </tr>
    </thead>

    <tbody>
      <tr><td>02548000</td><td>Morretes</td><td>2.217,4</td></tr>
      <tr><td>02548002</td><td>Véu de Noiva</td><td>3.522,8</td></tr>
      <tr><td>02548003</td><td>Colônia do Cachoeira</td><td>2.625,0</td></tr>
      <tr><td>02548010</td><td>Paranaguá</td><td>2.212,7</td></tr>
      <tr><td>02548020</td><td>Pedra Branca do Araraquara</td><td>2.536,1</td></tr>
      <tr><td>02548023</td><td>Guaraqueçaba</td><td>2.623,8</td></tr>
      <tr><td>02548027</td><td>Marumbi</td><td>1.989,2</td></tr>
      <tr><td>02548035</td><td>Morro Grande</td><td>2.259,3</td></tr>
      <tr><td>02548036</td><td>Posto Fiscal - km 309</td><td>2.002,8</td></tr>
      <tr><td>02548038</td><td>Morretes (Est. Exp. Frutas Trop.)</td><td>1.965,9</td></tr>
      <tr><td>02548039</td><td>Guaraqueçaba</td><td>2.395,3</td></tr>
      <tr><td>02548042</td><td>Rio Guaraqueçaba</td><td>2.848,0</td></tr>
      <tr><td>02548043</td><td>Bananal</td><td>2.590,7</td></tr>
      <tr><td>02548044</td><td>Passo do Vau</td><td>2.359,0</td></tr>
      <tr><td>02548046</td><td>Fazenda Bom Jesus</td><td>2.563,6</td></tr>
      <tr><td>02548047</td><td>São João da Graciosa</td><td>2.667,2</td></tr>
      <tr><td>02548049</td><td>Colônia Santa Cruz</td><td>2.050,4</td></tr>
      <tr><td>02548050</td><td>Pilão de Pedra</td><td>2.256,2</td></tr>
      <tr><td>02548052</td><td>Ilha do Rio Claro</td><td>2.075,2</td></tr>
      <tr><td>02548053</td><td>Guaratuba</td><td>2.347,1</td></tr>
      <tr><td>02548068</td><td>Antonina</td><td>2.104,9</td></tr>
      <tr><td>02548070</td><td>Antonina</td><td>2.596,8</td></tr>
      <tr><td>02549007</td><td>UHE Guaricana</td><td>2.446,1</td></tr>
      <tr><td>02549008</td><td>Vossoroca</td><td>1.732,2</td></tr>
    </tbody>
  </table>

</div>

<div class="precip-box">

  <h3>Dados subdiários e sub-horários</h3>

  <p>
    Além do banco de dados HIDROWEB, com registros diários, há disponibilidade de dados horários do Instituto Nacional de Meteorologia (INMET). No período mais recente, também existem dados sub-horários do Sistema Meteorológico do Paraná (SIMEPAR) e do Centro Nacional de Monitoramento e Alerta de Desastres Naturais (CEMADEN), disponíveis desde 2012.
  </p>

  <p>
    No caso de desastres geo-hidrológicos, os dados subdiários e sub-horários são fundamentais para a verificação e definição de eventos pluviométricos críticos com potencial para causar desastres.
  </p>

  <details class="precip-details">
    <summary>Estações Pluviométricas do SIMEPAR</summary>

    <table class="precip-table" style="margin-top:15px;">
      <thead>
        <tr>
          <th>Nome da estação</th>
          <th>UF</th>
          <th>Entidade</th>
          <th>Tipo</th>
          <th>Lat.</th>
          <th>Long.</th>
        </tr>
      </thead>

      <tbody>
        <tr><td>Reserva Natural Salto Morato</td><td>PR</td><td>SIMEPAR</td><td>Automática</td><td>-25,18</td><td>-48,29</td></tr>
        <tr><td>Antonina</td><td>PR</td><td>SIMEPAR</td><td>Automática</td><td>-25,22</td><td>-48,8</td></tr>
        <tr><td>APPA Antonina</td><td>PR</td><td>SIMEPAR</td><td>Automática</td><td>-25,45</td><td>-48,69</td></tr>
        <tr><td>Paranaguá</td><td>PR</td><td>SIMEPAR</td><td>Automática</td><td>-25,54</td><td>-48,53</td></tr>
        <tr><td>Guaratuba</td><td>PR</td><td>SIMEPAR</td><td>Automática</td><td>-25,85</td><td>-48,58</td></tr>
        <tr><td>Techint</td><td>PR</td><td>SIMEPAR</td><td>Automática</td><td>-</td><td>-</td></tr>
      </tbody>
    </table>
  </details>

  <details class="precip-details">
    <summary>Estações Pluviométricas do CEMADEN</summary>

    <table class="precip-table" style="margin-top:15px;">
      <thead>
        <tr>
          <th>Nome da estação</th>
          <th>Código CEMADEN</th>
          <th>Código INMET</th>
          <th>Lat.</th>
          <th>Long.</th>
          <th>Intervalo</th>
        </tr>
      </thead>

      <tbody>
        <tr><td>Antonina - Batel</td><td>410120004A</td><td>D2698</td><td>-25.433</td><td>-48.725</td><td>10 min</td></tr>
        <tr><td>Antonina - Centro</td><td>410120001A</td><td>D2695</td><td>-25.429</td><td>-48.71</td><td>10 min</td></tr>
        <tr><td>Antonina - Jardim Maria Luiza</td><td>410120003A</td><td>D2697</td><td>-25.436</td><td>-48.711</td><td>10 min</td></tr>
        <tr><td>Antonina - Rua Profeta Otilia Ferrarine</td><td>410120002A</td><td>D2696</td><td>-25.462</td><td>-48.687</td><td>10 min</td></tr>
        <tr><td>Paranagua - Padre Jackson</td><td>411820403A</td><td>D2770</td><td>-25.517</td><td>-48.543</td><td>10 min</td></tr>
        <tr><td>Paranagua - Vila Do Povo</td><td>411820401A</td><td>D2768</td><td>-25.542</td><td>-48.547</td><td>10 min</td></tr>
        <tr><td>Paranagua - Ponta Do Caju</td><td>411820402A</td><td>D2769</td><td>-25.523</td><td>-48.509</td><td>10 min</td></tr>
        <tr><td>Morretes - America De Baixo</td><td>411620803A</td><td>D2766</td><td>-25.49</td><td>-48.855</td><td>10 min</td></tr>
        <tr><td>Morretes - Vila Dos Ferroviarios</td><td>411620802A</td><td>D2765</td><td>-25.478</td><td>-48.834</td><td>10 min</td></tr>
        <tr><td>Morretes - Parque Breckenfeld</td><td>411620801A</td><td>D2764</td><td>-25.437</td><td>-48.877</td><td>10 min</td></tr>
      </tbody>
    </table>
  </details>

</div>

<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>

<script>
const ctxPrecipitacaoANA = document.getElementById("graficoPrecipitacaoANA");

new Chart(ctxPrecipitacaoANA, {
  type: "bar",

  data: {
    labels: [
      "Morretes",
      "Véu de Noiva",
      "Colônia do Cachoeira",
      "Paranaguá",
      "Pedra Branca do Araraquara",
      "Guaraqueçaba",
      "Marumbi",
      "Morro Grande",
      "Posto Fiscal - km 309",
      "Morretes (Est. Exp. Frutas Trop.)",
      "Guaraqueçaba",
      "Rio Guaraqueçaba",
      "Bananal",
      "Passo do Vau",
      "Fazenda Bom Jesus",
      "São João da Graciosa",
      "Colônia Santa Cruz",
      "Pilão de Pedra",
      "Ilha do Rio Claro",
      "Guaratuba",
      "Antonina",
      "Antonina",
      "UHE Guaricana",
      "Vossoroca"
    ],

    datasets: [{
      label: "PTAM (mm)",
      data: [
        2217.4,
        3522.8,
        2625.0,
        2212.7,
        2536.1,
        2623.8,
        1989.2,
        2259.3,
        2002.8,
        1965.9,
        2395.3,
        2848.0,
        2590.7,
        2359.0,
        2563.6,
        2667.2,
        2050.4,
        2256.2,
        2075.2,
        2347.1,
        2104.9,
        2596.8,
        2446.1,
        1732.2
      ],
      backgroundColor: "rgba(30, 100, 180, 0.82)",
      borderColor: "rgba(20, 70, 130, 1)",
      borderWidth: 1,
      borderRadius: 4
    }]
  },

  options: {
    indexAxis: "x",
    responsive: true,
    maintainAspectRatio: false,

    plugins: {
      legend: {
        display: false
      },

      title: {
        display: true,
        text: "Precipitação total anual média das estações ANA",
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
              minimumFractionDigits: 1,
              maximumFractionDigits: 1
            }) + " mm";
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
          text: "PTAM (mm)",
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