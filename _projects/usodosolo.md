---
layout: page
title: CLASSIFICAÇÃO DE USO E OCUPAÇÃO DO SOLO
description: Dinâmica temporal do uso e cobertura do solo no Litoral do Paraná.
img: assets/img/map9_usosolo.jpg
importance: 5
category: work
---

<style>
.uso-box{
  margin:35px 0;
  background:rgba(255,255,255,0.94);
  border-radius:16px;
  padding:22px;
  box-shadow:0 4px 18px rgba(0,0,0,0.14);
  color:#000;
}

.uso-kpis, .mudancas-grid{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
  gap:18px;
  margin:30px 0;
}

.uso-kpi, .mudanca-card{
  background:rgba(255,255,255,0.96);
  border-radius:14px;
  padding:20px;
  box-shadow:0 4px 14px rgba(0,0,0,0.12);
  color:#000;
}

.uso-kpi{
  border-top:4px solid #0d6b4c;
}

.uso-kpi span{
  display:block;
  font-size:0.9rem;
  font-weight:600;
}

.uso-kpi strong{
  display:block;
  margin-top:8px;
  font-size:1.7rem;
  color:#0d6b4c;
}

.uso-map{
  max-width:950px;
  margin:45px auto;
  text-align:center;
}

.uso-map img{
  width:100%;
  height:auto;
  border-radius:14px;
  box-shadow:0 4px 18px rgba(0,0,0,0.18);
}

.mudanca-card h4{
  margin-bottom:14px;
  font-weight:700;
}

.mudanca-card p{
  margin:6px 0;
}

.mudanca-card span{
  display:block;
  margin-top:14px;
  font-size:1.4rem;
  font-weight:700;
}

.mudanca-card.positivo{
  border-top:5px solid #0d6b4c;
}

.mudanca-card.positivo span{
  color:#0d6b4c;
}

.mudanca-card.negativo{
  border-top:5px solid #8b1e1e;
}

.mudanca-card.negativo span{
  color:#8b1e1e;
}

.uso-table{
  width:100%;
  border-collapse:collapse;
  font-size:0.9rem;
}

.uso-table th,
.uso-table td{
  border:1px solid rgba(0,0,0,0.18);
  padding:8px;
  text-align:left;
}

.uso-table th{
  background:#0d6b4c;
  color:#fff;
}

.uso-table tr:nth-child(even){
  background:rgba(0,0,0,0.04);
}

details.uso-details{
  margin-top:25px;
  background:rgba(255,255,255,0.9);
  border-radius:12px;
  padding:14px 18px;
  border:1px solid rgba(0,0,0,0.14);
}

details.uso-details summary{
  cursor:pointer;
  font-weight:700;
  color:#0d6b4c;
  font-size:1.05rem;
}

@media(max-width:768px){
  .uso-table{
    font-size:0.78rem;
  }
  .post-header .post-title{
    text-align:center;
  }
  .uso-box h3,
  .uso-map h3,
  .uso-details summary,
  .mudanca-card h4{
    text-align:center;
  }
}
</style>

Os dados de uso e ocupação do solo foram obtidos a partir da plataforma MapBiomas, utilizando a Coleção 9, derivada de imagens Landsat com resolução espacial de 30 metros. A classificação foi realizada através de algoritmos de aprendizado de máquina Random Forest, possibilitando a análise temporal da dinâmica da cobertura do solo entre 1990 e 2023.

<div class="uso-kpis">

  <div class="uso-kpi">
    <span>Período analisado</span>
    <strong>1990–2023</strong>
  </div>

  <div class="uso-kpi">
    <span>Resolução espacial</span>
    <strong>30 m</strong>
  </div>

  <div class="uso-kpi">
    <span>Crescimento urbano</span>
    <strong>+3.996 ha</strong>
  </div>

  <div class="uso-kpi">
    <span>Aumento florestal</span>
    <strong>+2.826 ha</strong>
  </div>

</div>

<div class="uso-box">

  <p>
    As imagens da Coleção 9 do MapBiomas foram processadas na plataforma Google Earth Engine. Foram utilizados mosaicos anuais livres de nuvens e fumaça, posteriormente classificados utilizando o algoritmo Random Forest.
  </p>

</div>

<div class="uso-map">

  <h3>Uso e cobertura do solo</h3>

  <img src="{{ '/assets/img/map9_usosolo.jpg' | relative_url }}"
       alt="Uso e cobertura do solo no Litoral do Paraná">

  <div class="caption">
    Uso e cobertura do solo na região do Litoral do Paraná nos anos de 1990 e 2023.
  </div>

</div>

<div class="uso-box">

  <h3>Resumo das mudanças no uso e cobertura do solo</h3>

  <div class="mudancas-grid">

    <div class="mudanca-card positivo">
      <h4>Floresta</h4>
      <p><strong>1990:</strong> 488.425,18 ha</p>
      <p><strong>2023:</strong> 491.255,04 ha</p>
      <span>+2.826,86 ha</span>
    </div>

    <div class="mudanca-card negativo">
      <h4>Agropecuária</h4>
      <p><strong>1990:</strong> 38.529,87 ha</p>
      <p><strong>2023:</strong> 33.107,21 ha</p>
      <span>-5.422,66 ha</span>
    </div>

    <div class="mudanca-card positivo">
      <h4>Área não vegetada</h4>
      <p><strong>1990:</strong> 5.596,95 ha</p>
      <p><strong>2023:</strong> 9.885,94 ha</p>
      <span>+4.288,99 ha</span>
    </div>

    <div class="mudanca-card negativo">
      <h4>Corpos d’água</h4>
      <p><strong>1990:</strong> 68.508,64 ha</p>
      <p><strong>2023:</strong> 66.757,51 ha</p>
      <span>-1.751,13 ha</span>
    </div>

  </div>

</div>

<div class="uso-box">

  <h3>Principais resultados</h3>

  <ul>
    <li>A cobertura florestal aumentou 2.826,86 ha entre 1990 e 2023.</li>
    <li>A classe Formação Florestal apresentou crescimento contínuo ao longo dos anos analisados.</li>
    <li>Mangue e Restinga Arbórea apresentaram redução de área.</li>
    <li>A cobertura agropecuária reduziu gradualmente durante o período analisado.</li>
    <li>A Área Urbanizada apresentou o maior crescimento entre as classes antropizadas.</li>
    <li>A cobertura de corpos d’água apresentou redução de 1.751,13 ha.</li>
  </ul>

</div>

<div class="uso-box">

  <h3>Interpretação dos resultados</h3>

  <p>
    As áreas não vegetadas foram as que apresentaram maior crescimento relativo no período analisado, impulsionadas principalmente pela expansão urbana.
  </p>

  <p>
    Em contrapartida, a agropecuária apresentou redução de cobertura ao longo do período, enquanto a vegetação florestal demonstrou tendência de expansão.
  </p>

  <p>
    Os resultados obtidos permitem compreender a dinâmica territorial do Litoral do Paraná e subsidiam estudos ambientais, territoriais e de planejamento regional.
  </p>

</div>

<details class="uso-details">
  <summary>Tabela de áreas por classe de uso e ocupação do solo (ha)</summary>

  <div style="overflow-x:auto; margin-top:20px;">

    <table class="uso-table">

      <thead>
        <tr>
          <th>Classe</th>
          <th>2023</th>
          <th>2010</th>
          <th>2000</th>
          <th>1990</th>
        </tr>
      </thead>

      <tbody>
        <tr><td>Formação Florestal</td><td>337.095,63</td><td>336.782,73</td><td>335.515,63</td><td>331.116,20</td></tr>
        <tr><td>Mangue</td><td>19.963,92</td><td>19.658,15</td><td>20.057,21</td><td>21.922,52</td></tr>
        <tr><td>Restinga Arbórea</td><td>134.195,49</td><td>135.589,84</td><td>135.306,02</td><td>135.386,46</td></tr>
        <tr><td>Pastagem</td><td>6.121,60</td><td>5.641,20</td><td>5.608,37</td><td>5.393,46</td></tr>
        <tr><td>Mosaico de Usos</td><td>25.602,84</td><td>26.956,12</td><td>27.994,93</td><td>31.727,06</td></tr>
        <tr><td>Área Urbanizada</td><td>8.735,65</td><td>7.353,50</td><td>6.696,71</td><td>4.739,41</td></tr>
        <tr><td>Rio, Lago e Oceano</td><td>66.757,51</td><td>66.736,88</td><td>67.490,67</td><td>68.508,64</td></tr>
      </tbody>

    </table>

  </div>

</details>