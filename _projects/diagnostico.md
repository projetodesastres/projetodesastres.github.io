---
layout: page
title: DIAGNÓSTICO DOS EFEITOS DA PRECIPITAÇÃO E DESASTRES
description: Eventos adversos, áreas de risco e desastres no sistema viário do Litoral do Paraná.
img: assets/img/CEDEC.jpg
importance: 4
category: work
---

<style>
  .diagnostico {
    --diagnostico-destaque: #8b1e1e;
    --diagnostico-fundo: #fff;
    --diagnostico-texto: #222;
    --diagnostico-borda: rgba(0, 0, 0, 0.16);
  }

  .diagnostico .desastre-kpis {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(min(100%, 170px), 1fr));
    gap: 14px;
    margin: 24px 0 12px;
  }

  .diagnostico .desastre-kpi,
  .diagnostico .desastre-box {
    background: var(--diagnostico-fundo);
    color: var(--diagnostico-texto);
    box-shadow: 0 4px 18px rgba(0, 0, 0, 0.13);
  }

  .diagnostico .desastre-kpi {
    border-top: 4px solid var(--diagnostico-destaque);
    border-radius: 14px;
    padding: 16px;
  }

  .diagnostico .desastre-kpi span {
    display: block;
    font-size: 0.9rem;
    font-weight: 600;
  }

  .diagnostico .desastre-kpi strong {
    display: block;
    margin-top: 6px;
    font-size: 1.6rem;
    line-height: 1.15;
    color: var(--diagnostico-destaque);
  }

  .diagnostico .desastre-box {
    margin: 28px 0;
    border-radius: 16px;
    padding: clamp(14px, 3vw, 24px);
  }

  .diagnostico .desastre-box h2,
  .diagnostico .desastre-box h3 {
    color: var(--diagnostico-texto);
    line-height: 1.25;
  }

  .diagnostico .desastre-box h2 {
    font-size: 1.45rem;
    margin: 0 0 14px;
  }

  .diagnostico .desastre-box h3 {
    font-size: 1.18rem;
    margin: 22px 0 10px;
  }

  .diagnostico .desastre-nav ul {
    display: flex;
    flex-wrap: wrap;
    gap: 8px 18px;
    list-style: none;
    margin: 16px 0 0;
    padding: 0;
  }

  .diagnostico .desastre-nav a,
  .diagnostico .desastre-map a {
    color: var(--diagnostico-destaque);
    text-decoration: underline;
    text-underline-offset: 0.15em;
  }

  .diagnostico section[id] {
    scroll-margin-top: 6rem;
  }

  .diagnostico .desastre-table-wrap {
    max-width: 100%;
    overflow-x: auto;
    margin: 16px 0 8px;
  }

  .diagnostico .desastre-table {
    width: 100%;
    min-width: 520px;
    border-collapse: collapse;
    color: var(--diagnostico-texto);
    font-size: 0.9rem;
  }

  .diagnostico .desastre-table.grande {
    min-width: 720px;
  }

  .diagnostico .desastre-table caption {
    caption-side: top;
    color: var(--diagnostico-texto);
    text-align: left;
    font-weight: 700;
  }

  .diagnostico .desastre-table th,
  .diagnostico .desastre-table td {
    border: 1px solid var(--diagnostico-borda);
    padding: 8px 10px;
    vertical-align: top;
  }

  .diagnostico .desastre-table thead th {
    background: var(--diagnostico-destaque);
    color: #fff;
  }

  .diagnostico .desastre-table tbody tr:nth-child(even) {
    background: #f8f4f4;
  }

  .diagnostico .desastre-table .numero {
    text-align: right;
    white-space: nowrap;
    font-variant-numeric: tabular-nums;
  }

  .diagnostico .desastre-table .total {
    font-weight: 700;
  }

  .diagnostico .desastre-nota {
    font-size: 0.88rem;
    line-height: 1.5;
    margin: 6px 0 12px;
  }

  .diagnostico .desastre-map {
    max-width: 900px;
    margin: 24px auto;
  }

  .diagnostico .desastre-map img {
    display: block;
    width: 100%;
    height: auto;
    border: 1px solid var(--diagnostico-borda);
    border-radius: 12px;
    background: #fff;
  }

  .diagnostico .desastre-map .desastre-grafico {
    width: min(100%, 605px);
    margin-inline: auto;
  }

  .diagnostico .desastre-map figcaption {
    margin-top: 10px;
    font-size: 0.9rem;
    line-height: 1.5;
  }

  .diagnostico .desastre-map figcaption span {
    display: block;
    margin-top: 4px;
  }

  .diagnostico .precip-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(min(100%, 300px), 1fr));
    gap: 14px;
    align-items: start;
  }

  .diagnostico .desastre-details {
    margin-top: 16px;
    padding: 12px 14px;
    border: 1px solid var(--diagnostico-borda);
    border-radius: 12px;
  }

  .diagnostico .desastre-details summary {
    cursor: pointer;
    font-weight: 700;
    color: var(--diagnostico-destaque);
  }

  .diagnostico .desastre-details[open] summary {
    margin-bottom: 12px;
  }

  .diagnostico :is(a, summary, .desastre-table-wrap):focus-visible {
    outline: 2px solid currentColor;
    outline-offset: 3px;
  }
</style>

<div class="diagnostico">
  <p>O diagnóstico reúne registros de desastres nos sete municípios do litoral do Paraná, áreas de risco identificadas pela Defesa Civil e um estudo do evento de março de 2011 em Morretes e no entorno.</p>

  <div class="desastre-kpis" role="group" aria-label="Indicadores da CEDEC-PR">
    <div class="desastre-kpi">
      <span>Ocorrências registradas</span>
      <strong>652</strong>
      <span>418 naturais e 234 tecnológicas</span>
    </div>
    <div class="desastre-kpi">
      <span>Ocorrências geo-hidrológicas</span>
      <strong>195</strong>
      <span>46,7% dos desastres naturais</span>
    </div>
    <div class="desastre-kpi">
      <span>Pessoas afetadas</span>
      <strong>237.839</strong>
      <span>Nos registros geo-hidrológicos</span>
    </div>
    <div class="desastre-kpi">
      <span>Prejuízo declarado</span>
      <strong>R$ 6,73 bi</strong>
      <span>Em eventos geo-hidrológicos</span>
    </div>
  </div>
  <p class="desastre-nota">Fonte dos indicadores: CEDEC (2026), registros de 01/01/1980 a 04/11/2026.</p>

  <nav class="desastre-nav" aria-label="Nesta página">
    <ul>
      <li><a href="#historico-desastres">Histórico e fontes</a></li>
      <li><a href="#desastres-geo-hidrologicos">Tipologias e impactos</a></li>
      <li><a href="#areas-de-risco">Áreas de risco</a></li>
      <li><a href="#sistema-viario">Sistema viário</a></li>
      <li><a href="#aguas-de-marco">Águas de Março</a></li>
    </ul>
  </nav>

  <section class="desastre-box" id="historico-desastres">
    <h2>Histórico e caracterização dos desastres</h2>
    <p>O levantamento consultou duas bases oficiais. A <strong>CEDEC-PR</strong>, Coordenadoria Estadual de Proteção e Defesa Civil do Paraná, registra também eventos localizados e recorrentes. Os dados foram extraídos do painel estadual e conferidos com os relatórios do Sistema Informatizado de Defesa Civil (SISDC). O <strong>S2iD</strong>, Sistema Integrado de Informações sobre Desastres do Governo Federal, reúne os registros formais dos municípios e estados e detalha danos humanos e materiais.</p>
    <p>Segundo os registros estaduais, os desastres naturais representaram 64,1% das ocorrências e os tecnológicos, 35,9%. Entre os naturais, destacaram-se vendavais (150), alagamentos (81), enxurradas (49), deslizamentos (36), granizo (30) e inundações (20). Os desastres tecnológicos foram sobretudo acidentes no transporte rodoviário de produtos perigosos. Entre os desastres naturais, 54 resultaram em decreto municipal, sendo 50 de situação de emergência e quatro de estado de calamidade pública.</p>

    <div class="desastre-table-wrap" role="region" tabindex="0" aria-labelledby="tabela-10">
      <table class="desastre-table">
        <caption id="tabela-10">Tabela 10. Ocorrências de desastres registradas pela CEDEC-PR nos municípios do litoral do Paraná entre 1980 e 2026, por grupo da COBRADE.</caption>
        <thead>
          <tr>
            <th scope="col">Grupo</th>
            <th scope="col">Ocorrências</th>
            <th scope="col">Pessoas afetadas</th>
            <th scope="col">Óbitos</th>
            <th scope="col">Prejuízo (R$ milhões)</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <th scope="row">Meteorológico</th>
            <td class="numero">207</td><td class="numero">120.778</td><td class="numero">6</td><td class="numero">346,0</td>
          </tr>
          <tr>
            <th scope="row">Hidrológico</th>
            <td class="numero">150</td><td class="numero">227.144</td><td class="numero">9</td><td class="numero">6.725,1</td>
          </tr>
          <tr>
            <th scope="row">Geológico</th>
            <td class="numero">45</td><td class="numero">10.695</td><td class="numero">0</td><td class="numero">8,5</td>
          </tr>
          <tr>
            <th scope="row">Biológico</th>
            <td class="numero">10</td><td class="numero">18.613</td><td class="numero">61</td><td class="numero">23,5</td>
          </tr>
          <tr>
            <th scope="row">Climatológico</th>
            <td class="numero">6</td><td class="numero">14.645</td><td class="numero">0</td><td class="numero">0,0</td>
          </tr>
          <tr class="total">
            <th scope="row">Subtotal – desastres naturais</th>
            <td class="numero">418</td><td class="numero">391.875</td><td class="numero">76</td><td class="numero">7.103,2</td>
          </tr>
          <tr>
            <th scope="row">Tecnológico</th>
            <td class="numero">234</td><td class="numero">31.352</td><td class="numero">86</td><td class="numero">6,9</td>
          </tr>
          <tr class="total">
            <th scope="row">Total</th>
            <td class="numero">652</td><td class="numero">423.227</td><td class="numero">162</td><td class="numero">7.110,1</td>
          </tr>
        </tbody>
      </table>
    </div>
    <p class="desastre-nota">Fonte: elaborado pelos autores a partir de CEDEC (2026).</p>
    <p class="desastre-nota">Nota: registros de 01/01/1980 a 04/11/2026. Os óbitos do grupo biológico referem-se a doenças infecciosas virais. Os valores de afetados e de prejuízo são os declarados nos registros.</p>

    <p>Entre as décadas de 1980 e 2010, os registros de desastres naturais passaram de 7 para 206. Os de desastres geo-hidrológicos passaram de 5 para 107. A melhora nos sistemas de notificação ajuda a explicar esse crescimento. Subnotificação, lacunas de preenchimento e mudanças nos critérios de registro, sobretudo antes da consolidação dos sistemas digitais, limitam a comparação direta entre décadas (Batista et al., 2021).</p>

    <figure class="desastre-map" id="figura-24">
      <img class="desastre-grafico" src="{{ '/assets/img/figura24.png' | relative_url }}" width="605" height="282" alt="Gráfico por década das ocorrências de desastres naturais e geo-hidrológicos no litoral do Paraná" loading="lazy">
      <figcaption>
        <strong>Figura 24. Ocorrências de desastres naturais e geo-hidrológicos registradas pela CEDEC-PR nos municípios do litoral do Paraná, por década.</strong>
        <span>Fonte: elaborado pelos autores a partir de CEDEC (2026).</span>
        <span>Nota: * período de 2020 a novembro de 2026.</span>
        <span><a href="{{ '/assets/img/figura24.png' | relative_url }}" target="_blank" rel="noopener">Abrir a Figura 24 em tamanho original</a></span>
      </figcaption>
    </figure>

    <h3>Comparação entre as bases estadual e federal</h3>
    <p>Entre 1991 e 2025, a CEDEC-PR registrou 372 ocorrências hidrológicas, meteorológicas e geológicas no litoral. No mesmo período, o Atlas Digital de Desastres no Brasil, que consolida registros do S2iD, apresentou 69 protocolos: 25 de vendavais e ciclones, 20 de enxurradas, sete de alagamentos, sete de granizo, seis de chuvas intensas, dois de inundações e dois de movimentos de massa. O Atlas registrou ainda 12 óbitos, 32.990 desalojados e desabrigados, 371 feridos e enfermos e 33.400 pessoas diretamente afetadas. Guaratuba e Morretes registraram, respectivamente, seis e três óbitos e cerca de 13 mil e 12,6 mil desalojados e desabrigados (Brasil, 2026).</p>

    <div class="desastre-table-wrap" role="region" tabindex="0" aria-labelledby="tabela-11">
      <table class="desastre-table">
        <caption id="tabela-11">Tabela 11. Comparação entre os registros da CEDEC-PR e do S2iD para os desastres hidrológicos, meteorológicos e geológicos nos municípios do litoral do Paraná, entre 1991 e 2025.</caption>
        <thead>
          <tr>
            <th scope="col">Indicador</th>
            <th scope="col">CEDEC-PR</th>
            <th scope="col">S2iD (Atlas Digital)</th>
          </tr>
        </thead>
        <tbody>
          <tr><th scope="row">Registros</th><td>372 ocorrências</td><td>69 protocolos</td></tr>
          <tr><th scope="row">Registros com decreto municipal</th><td>40</td><td>–</td></tr>
          <tr><th scope="row">Registros com reconhecimento federal</th><td>31</td><td>–</td></tr>
          <tr><th scope="row">Óbitos</th><td>15</td><td>12</td></tr>
          <tr><th scope="row">Pessoas afetadas</th><td>345.631</td><td>33.400 (diretamente afetados)</td></tr>
          <tr><th scope="row">Desalojados e desabrigados</th><td>–</td><td>32.990</td></tr>
          <tr><th scope="row">Feridos e enfermos</th><td>–</td><td>371</td></tr>
          <tr>
            <th scope="row">Prejuízos e danos (R$ milhões)</th>
            <td>7.030,9 (prejuízo declarado)</td>
            <td>570,95 (danos materiais) e 493,05 (prejuízos público e privado)</td>
          </tr>
        </tbody>
      </table>
    </div>
    <p class="desastre-nota">Fonte: elaborado pelos autores a partir de CEDEC (2026) e BRASIL (2026).</p>
    <p class="desastre-nota">Nota: – = informação não disponível na base. As bases adotam conceitos diferentes de pessoas afetadas e de prejuízo, de modo que esses valores não são diretamente comparáveis.</p>

    <p>A análise a seguir utiliza principalmente a CEDEC-PR pela maior cobertura temporal e pelo maior número de ocorrências registradas nos municípios. Os conceitos de pessoas afetadas, danos materiais e prejuízos variam entre as bases.</p>
  </section>

  <section class="desastre-box" id="desastres-geo-hidrologicos">
    <h2>Tipologias de desastres e impactos associados</h2>
    <p>Os 195 eventos geo-hidrológicos registrados somaram 237.839 pessoas afetadas, nove óbitos e R$ 6,73 bilhões em prejuízos declarados. Os alagamentos responderam por 51,55% das pessoas afetadas, e as enxurradas, por 99,56% do prejuízo. Dezesseis ocorrências (8,2%) tiveram decreto municipal, sendo 15 de situação de emergência e uma de estado de calamidade pública. Quinze receberam reconhecimento federal.</p>

    <div class="desastre-table-wrap" role="region" tabindex="0" aria-labelledby="tabela-12">
      <table class="desastre-table grande">
        <caption id="tabela-12">Tabela 12. Desastres geo-hidrológicos registrados pela CEDEC-PR nos municípios do litoral do Paraná entre 1980 e 2026, por tipologia.</caption>
        <thead>
          <tr>
            <th scope="col">Tipologia</th>
            <th scope="col">Ocorrências</th>
            <th scope="col">Pessoas afetadas</th>
            <th scope="col">Afetados (%)</th>
            <th scope="col">Óbitos</th>
            <th scope="col">Prejuízo (R$ milhões)</th>
            <th scope="col">Prejuízo (%)</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <th scope="row">Alagamentos</th>
            <td class="numero">81</td><td class="numero">122.611</td><td class="numero">51,55</td>
            <td class="numero">2</td><td class="numero">16,57</td><td class="numero">0,25</td>
          </tr>
          <tr>
            <th scope="row">Enxurradas</th>
            <td class="numero">49</td><td class="numero">62.602</td><td class="numero">26,32</td>
            <td class="numero">7</td><td class="numero">6.704,28</td><td class="numero">99,56</td>
          </tr>
          <tr>
            <th scope="row">Deslizamentos</th>
            <td class="numero">36</td><td class="numero">10.330</td><td class="numero">4,34</td>
            <td class="numero">0</td><td class="numero">8,53</td><td class="numero">0,13</td>
          </tr>
          <tr>
            <th scope="row">Inundações</th>
            <td class="numero">20</td><td class="numero">41.931</td><td class="numero">17,63</td>
            <td class="numero">0</td><td class="numero">4,24</td><td class="numero">0,06</td>
          </tr>
          <tr>
            <th scope="row">Corridas de massa – rocha/detrito</th>
            <td class="numero">3</td><td class="numero">129</td><td class="numero">0,05</td>
            <td class="numero">0</td><td class="numero">0,00</td><td class="numero">0,00</td>
          </tr>
          <tr>
            <th scope="row">Erosão de margem fluvial</th>
            <td class="numero">3</td><td class="numero">75</td><td class="numero">0,03</td>
            <td class="numero">0</td><td class="numero">0,00</td><td class="numero">0,00</td>
          </tr>
          <tr>
            <th scope="row">Subsidências e colapsos</th>
            <td class="numero">2</td><td class="numero">141</td><td class="numero">0,06</td>
            <td class="numero">0</td><td class="numero">0,00</td><td class="numero">0,00</td>
          </tr>
          <tr>
            <th scope="row">Erosão costeira/marinha</th>
            <td class="numero">1</td><td class="numero">20</td><td class="numero">0,01</td>
            <td class="numero">0</td><td class="numero">0,00</td><td class="numero">0,00</td>
          </tr>
          <tr class="total">
            <th scope="row">Total</th>
            <td class="numero">195</td><td class="numero">237.839</td><td class="numero">100,00</td>
            <td class="numero">9</td><td class="numero">6.733,63</td><td class="numero">100,00</td>
          </tr>
        </tbody>
      </table>
    </div>
    <p class="desastre-nota">Fonte: elaborado pelos autores a partir de CEDEC (2026).</p>

    <p>Paranaguá (41 ocorrências), Morretes (39) e Guaratuba (38) concentram o maior número de registros geo-hidrológicos. Os alagamentos predominam em Paranaguá, Guaratuba, Matinhos e Pontal do Paraná. Em Morretes e Guaraqueçaba, predominam as enxurradas. Os deslizamentos se destacam em Morretes e Antonina.</p>

    <figure class="desastre-map" id="figura-25">
      <img class="desastre-grafico" src="{{ '/assets/img/figura25.png' | relative_url }}" width="605" height="282" alt="Gráfico dos desastres geo-hidrológicos por município e tipologia no litoral do Paraná" loading="lazy">
      <figcaption>
        <strong>Figura 25. Desastres geo-hidrológicos registrados pela CEDEC-PR nos municípios do litoral do Paraná entre 1980 e 2026, por tipologia.</strong>
        <span>Fonte: elaborado pelos autores a partir de CEDEC (2026).</span>
        <span>Nota: “Outros” inclui corridas de massa, erosões de margem fluvial e costeira/marinha, e subsidências e colapsos.</span>
        <span><a href="{{ '/assets/img/figura25.png' | relative_url }}" target="_blank" rel="noopener">Abrir a Figura 25 em tamanho original</a></span>
      </figcaption>
    </figure>
  </section>

  <section class="desastre-box" id="areas-de-risco">
    <h2>Áreas de risco e população exposta</h2>
    <p>Os planos de contingência municipais, atualizados entre 2020 e 2022 e publicados pela CEDEC-PR em 2022, cadastraram 136 áreas de risco nos sete municípios do litoral. A tabela mostra o número de residências e a população exposta que consta nesse cadastro.</p>

    <div class="desastre-table-wrap" role="region" tabindex="0" aria-labelledby="tabela-areas-risco">
      <table class="desastre-table">
        <caption id="tabela-areas-risco">Áreas de risco cadastradas no litoral do Paraná (CEDEC-PR, 2022)</caption>
        <thead>
          <tr>
            <th scope="col">Tipo de risco</th>
            <th scope="col">Áreas cadastradas</th>
            <th scope="col">Residências</th>
            <th scope="col">Pessoas expostas</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <th scope="row">Inundação</th>
            <td class="numero">46</td><td class="numero">4.821</td><td class="numero">21.452</td>
          </tr>
          <tr>
            <th scope="row">Deslizamento</th>
            <td class="numero">52</td><td class="numero">2.502</td><td class="numero">10.733</td>
          </tr>
          <tr>
            <th scope="row">Alagamento</th>
            <td class="numero">38</td><td class="numero">8.565</td><td class="numero">30.287</td>
          </tr>
        </tbody>
      </table>
    </div>
    <p class="desastre-nota">Fonte: CEDEC (2022).</p>

    <h3>Áreas de atenção na bacia do Rio Sagrado</h3>
    <p>No cadastro de 2022, a área de deslizamento denominada “Rio Sagrado SISMAAR”, em Morretes, tinha 600 residências e cerca de 2.400 pessoas. O cadastro também registrava duas áreas na mesma bacia, uma associada ao fluxo de detritos do Rio Sagrado – Candonga (50 residências e cerca de 200 pessoas) e outra à deposição de detritos (100 residências e cerca de 400 pessoas).</p>
    <p>No plano de contingência de Morretes de 2025, a área denominada “Rio Sagrado SISMAAR” deixou de constar. O plano mantém as áreas de fluxo de detritos e deposição, que somam 150 residências e cerca de 600 pessoas (Morretes, 2025).</p>
    <p>As áreas SISMAAR 08 e 10 da Figura 26 correspondem às delimitações da MINEROPAR disponibilizadas no Portal GeoPR. Os quantitativos de população do cadastro da CEDEC-PR se referem aos perímetros daquele cadastro.</p>

    <figure class="desastre-map" id="figura-26">
      <img src="{{ '/assets/img/figura26_2.png' | relative_url }}" width="7299" height="5598" alt="Mapa das áreas SISMAAR 08 e 10, da suscetibilidade a fluxo de detritos e das residências no entorno de Morretes" loading="lazy">
      <figcaption>
        <strong>Figura 26. Áreas do Sistema de Monitoramento, Alerta e Alarme (SISMAAR), áreas com alta suscetibilidade a fluxo de detritos e residências no entorno de Morretes (PR), com destaque para a bacia do Rio Sagrado.</strong>
        <span>Fonte: elaborado pelos autores a partir de dados do SISMAAR disponibilizados no Portal GeoPR (IAT, 2025), de MINEROPAR (2014c) e do IBGE (2017a, 2022b).</span>
        <span><a href="{{ '/assets/img/figura26_2.png' | relative_url }}" target="_blank" rel="noopener">Abrir a Figura 26 em tamanho original</a></span>
      </figcaption>
    </figure>
  </section>

  <section class="desastre-box" id="sistema-viario">
    <h2>Mapeamento de desastres no sistema viário</h2>
    <p>Foram consultados registros da Defesa Civil do Paraná e, quando faltavam coordenadas ou endereços precisos, notícias sobre os eventos. O levantamento apresentado abaixo tem 11 pontos com local identificado, sendo 10 em rodovias e um em ferrovia. Um mesmo registro pode corresponder a vários pontos. Há pontos recorrentes na PR-410 e na BR-277.</p>

    <details class="desastre-details">
      <summary>Ver tabela do sistema viário</summary>
      <div class="desastre-table-wrap" role="region" tabindex="0" aria-labelledby="tabela-sistema-viario">
        <table class="desastre-table grande">
          <caption id="tabela-sistema-viario">Registros do levantamento no sistema viário</caption>
          <thead>
            <tr>
              <th scope="col">Município</th>
              <th scope="col">Tipo de desastre</th>
              <th scope="col">Data</th>
              <th scope="col">Ocorrência</th>
              <th scope="col">Local</th>
            </tr>
          </thead>
          <tbody>
            <tr><th scope="row">Guaraqueçaba</th><td>Enxurradas</td><td>26/02/2024</td><td>90/2024</td><td>Não informado</td></tr>
            <tr><th scope="row">Morretes</th><td>Enxurradas</td><td>24/02/2024</td><td>84/2024</td><td>Não informado</td></tr>
            <tr><th scope="row">Paranaguá</th><td>Enxurradas</td><td>15/01/2024</td><td>13/2024</td><td>Não informado</td></tr>
            <tr><th scope="row">Paranaguá</th><td>Deslizamento</td><td>17/01/2024</td><td>30/2024</td><td>Não informado</td></tr>
            <tr><th scope="row">Guaratuba</th><td>Deslizamento</td><td>28/11/2022</td><td>675/2022</td><td>BR-376 - km 669</td></tr>
            <tr><th scope="row">Morretes</th><td>Deslizamento</td><td>23/07/2023</td><td>103/2023</td><td>PR-410 - km 8</td></tr>
            <tr><th scope="row">Morretes</th><td>Deslizamento</td><td>23/07/2023</td><td>103/2023</td><td>PR-410 - km 12</td></tr>
            <tr><th scope="row">Morretes</th><td>Deslizamento</td><td>23/07/2023</td><td>103/2023</td><td>BR-277 - km 33/sentido litoral</td></tr>
            <tr><th scope="row">Morretes</th><td>Deslizamento</td><td>30/11/2022</td><td>671/2022</td><td>PR-410 - km 8</td></tr>
            <tr><th scope="row">Morretes</th><td>Corridas de Massa - Rocha/Detrito</td><td>15/10/2022</td><td>558/2022</td><td>BR-277 - km 42/sentido litoral</td></tr>
            <tr><th scope="row">Morretes</th><td>Deslizamento</td><td>21/01/2018</td><td>53/2018</td><td>Ferrovia - Ponte São João</td></tr>
            <tr><th scope="row">Morretes</th><td>Deslizamento</td><td>20/01/2018</td><td>54/2018</td><td>BR-277 - km 41/sentido litoral</td></tr>
            <tr><th scope="row">Morretes</th><td>Deslizamento</td><td>13/03/2014</td><td>90/2014</td><td>PR-410 - km 10</td></tr>
            <tr><th scope="row">Morretes</th><td>Deslizamento</td><td>13/03/2014</td><td>90/2014</td><td>PR-410 - km 12</td></tr>
            <tr><th scope="row">Morretes</th><td>Deslizamento</td><td>26/02/2010</td><td>111/2010</td><td>BR-277 - km 31/sentido Curitiba</td></tr>
          </tbody>
        </table>
      </div>
    </details>

    <figure class="desastre-map">
      <img src="{{ '/assets/img/Desastres_SistemaViario.jpg' | relative_url }}" alt="Mapa dos pontos de desastre identificados no sistema viário do litoral do Paraná" loading="lazy">
      <figcaption>Desastres identificados no sistema viário do litoral do Paraná.</figcaption>
    </figure>
  </section>

  <section class="desastre-box" id="aguas-de-marco">
    <h2>Evento “Águas de Março” de 2011</h2>
    <p>Em março de 2011, chuvas intensas em curto intervalo de tempo provocaram danos ambientais, sociais e econômicos no litoral do Paraná. O Plano da Bacia Hidrográfica Litorânea atribui ao evento mais de R$ 200 milhões em prejuízos. Para o conjunto do litoral em 2011, o S2iD registra R$ 322 milhões em danos materiais e cerca de 13,1 mil desalojados e desabrigados (Brasil, 2026).</p>
    <p>Na CEDEC-PR, as enxurradas de março de 2011 tiveram prejuízos declarados de R$ 4,53 bilhões em Antonina, R$ 1,60 bilhão em Morretes e R$ 223 milhões em Paranaguá. Esses registros concentram cerca de 94% do prejuízo geo-hidrológico da série estadual analisada. Os valores do Plano da Bacia, do S2iD e da CEDEC-PR têm recortes e definições próprios.</p>

    <figure class="desastre-map">
      <img src="{{ '/assets/img/Desastres_Risco.jpg' | relative_url }}" alt="Mapa dos desastres registrados na localidade do Rio Sagrado, em Morretes" loading="lazy">
      <figcaption>Desastres registrados na localidade do Rio Sagrado, em Morretes (PR).</figcaption>
    </figure>

    <h3>Acúmulos de precipitação em Morretes</h3>
    <figure class="desastre-map">
      <div class="precip-grid">
        <img src="{{ '/assets/img/dia2.png' | relative_url }}" alt="Gráfico dos acúmulos diários de precipitação em Morretes em 2011" loading="lazy">
        <img src="{{ '/assets/img/semana2.png' | relative_url }}" alt="Gráfico dos acúmulos semanais de precipitação em Morretes em 2011" loading="lazy">
      </div>
      <figcaption>Acúmulos diários e semanais de precipitação em 2011, estação ANA 2548000, Morretes (PR).</figcaption>
    </figure>
  </section>

  <section class="desastre-box">
    <h2>Contribuição para o projeto</h2>
    <p>Os registros de movimentos de massa, as cicatrizes de deslizamentos e os mapeamentos de suscetibilidade ajudaram a orientar os trabalhos de campo e a delimitar as áreas de estudo. Na bacia do Rio Sagrado, o diagnóstico contextualiza a exposição das comunidades a fluxos de detritos. No sistema viário, os registros mostram como os deslizamentos podem afetar a circulação de pessoas e cargas.</p>
  </section>
</div>
