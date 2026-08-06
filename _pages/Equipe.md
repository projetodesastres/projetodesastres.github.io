---
layout: page
permalink: /equipe/
title: Equipe
description: Equipe técnica e científica do projeto.
nav: false
nav_order: 7
---

<style>

.page-title,
.post-title,
h1{
  text-align:center !important;
}

.post-description,
.page-description{
  text-align:center !important;
  font-size:1.4rem !important;
  margin-bottom:40px !important;
}

.equipe-intro{
  display:none;
}

.equipe-intro p{
  font-size:1.18rem !important;
  line-height:1.85;
  text-align:center;
}

.equipe-filtros{
  display:flex;
  justify-content:center;
  flex-wrap:wrap;
  gap:12px;
  margin:35px 0 55px;
}

.equipe-filtros button{
  border:none;
  padding:11px 20px;
  border-radius:999px;
  background:rgba(255,255,255,.82);
  color:#126b4c;
  font-weight:800;
  cursor:pointer;
  box-shadow:0 3px 12px rgba(0,0,0,.10);
  transition:.25s ease;
}

.equipe-filtros button:hover,
.equipe-filtros button.ativo{
  background:#126b4c;
  color:#fff;
  transform:translateY(-2px);
}

.equipe-secao{
  margin:75px 0;
}

.equipe-secao-titulo{
  display:flex;
  align-items:center;
  gap:12px;
  margin-bottom:30px;
  color:#123b2b;
  border-bottom:2px solid rgba(18,107,76,.25);
  padding-bottom:12px;
}

.equipe-secao-titulo i{
  color:#126b4c;
}

.equipe-grid{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(260px,1fr));
  gap:30px;
}

.equipe-card{
  position:relative;
  overflow:hidden;
  border-radius:24px;
  background:rgba(255,255,255,.96);
  box-shadow:0 6px 22px rgba(0,0,0,.13);
  transition:.3s ease;
}

.equipe-card:hover{
  transform:translateY(-6px);
  box-shadow:0 10px 28px rgba(0,0,0,.18);
}

.equipe-card[data-grupo="coordenacao"]{
  display:grid;
  grid-template-rows:340px 1fr;
}

.equipe-foto{
  height:285px;
  overflow:hidden;
  background:#eef5ef;
}

.equipe-foto img{
  width:100%;
  height:100%;
  object-fit:cover;
  display:block;
  transition:.35s ease;
}

.equipe-foto.contain{
  height:320px;
}

.equipe-foto.contain img{
  object-fit:contain !important;
  background:#eef5ef;
  padding:8px;
}

.equipe-card[data-grupo="coordenacao"] .equipe-foto{
  height:340px;
}

.equipe-card[data-grupo="bolsista"] .equipe-foto{
  height:320px;
}

.equipe-card[data-grupo="bolsista"] .equipe-foto img{
  object-fit:contain !important;
  background:#eef5ef;
  padding:8px;
}

.equipe-card:hover .equipe-foto img{
  transform:scale(1.04);
}

.equipe-info{
  padding:24px 22px;
  text-align:center;
  min-height:210px;
  display:flex;
  flex-direction:column;
  justify-content:center;
}

.equipe-info h3{
  margin:0 0 10px 0 !important;
  color:#123b2b;
  font-size:1.75rem !important;
  line-height:1.25;
}

.equipe-funcao{
  display:inline-flex;
  align-items:center;
  justify-content:center;
  gap:7px;
  padding:7px 13px;
  border-radius:999px;
  background:rgba(18,107,76,.12);
  color:#126b4c;
  font-size:.95rem !important;
  font-weight:800;
  margin:0 auto 14px auto;
}

.equipe-info p{
  font-size:1.18rem !important;
  line-height:1.55;
  text-align:center;
  margin:0;
}

.equipe-hover{
  position:absolute;
  inset:0;
  background:linear-gradient(135deg, rgba(18,107,76,.96), rgba(7,56,39,.97));
  color:#fff;
  opacity:0;
  display:flex;
  flex-direction:column;
  justify-content:center;
  align-items:center;
  text-align:center;
  padding:26px;
  transition:.3s ease;
}

.equipe-card:hover .equipe-hover{
  opacity:1;
}

.equipe-hover h3{
  color:#fff;
  margin:0 0 12px 0 !important;
  font-size:1.55rem !important;
}

.equipe-hover p{
  color:#fff;
  font-size:1.02rem !important;
  text-align:center;
  line-height:1.55;
  margin:0;
  max-height:210px;
  overflow:auto;
}

.equipe-links{
  display:flex;
  flex-wrap:wrap;
  justify-content:center;
  gap:10px;
  margin-top:18px;
}

.equipe-links a{
  color:#fff !important;
  text-decoration:none;
  transition:.25s ease;
}

.equipe-links a:hover{
  color:#d8f5df !important;
  transform:translateY(-2px) scale(1.12);
}

.equipe-links i{
  font-size:2.2rem;
}

.equipe-card.oculto{
  display:none;
}

@media(max-width:900px){
  .equipe-grid{
    grid-template-columns:1fr;
  }

  .equipe-foto,
  .equipe-foto.contain,
  .equipe-card[data-grupo="coordenacao"] .equipe-foto,
  .equipe-card[data-grupo="bolsista"] .equipe-foto{
    height:300px;
  }
}
</style>

<div class="equipe-filtros">
  <button class="ativo" onclick="filtrarEquipe('todos', this)">Todos</button>
  <button onclick="filtrarEquipe('coordenacao', this)">Coordenação</button>
  <button onclick="filtrarEquipe('pesquisador', this)">Pesquisadores</button>
  <button onclick="filtrarEquipe('bolsista', this)">Bolsistas</button>
  <button onclick="filtrarEquipe('estudante', this)">Estudantes</button>
  <button onclick="filtrarEquipe('colaborador', this)">Colaboradores</button>
</div>

<div id="equipeContainer"></div>

<script>
const equipe = [
  {
    grupo:"coordenacao",
    nome:"Ana Paula Dalla Corte",
    funcao:"Coordenação",
    instituicao:"Universidade Federal do Paraná (UFPR)",
    local:"Curitiba, Paraná",
    imagem:"{{ '/assets/img/ana.gif' | relative_url }}",
    fotoClasse:"contain",
    resumo:"Engenheira Florestal, professora do Departamento de Ciências Florestais da UFPR e pesquisadora CNPq. Atua em sensoriamento remoto, LiDAR, fotogrametria, inventário florestal, biomassa e carbono.",
    links:[
      {tipo:"Lattes", url:"http://lattes.cnpq.br/9528175326712747", icone:"ai ai-lattes"},
      {tipo:"ORCID", url:"https://orcid.org/0000-0001-8529-5554", icone:"ai ai-orcid"},
      {tipo:"LinkedIn", url:"https://www.linkedin.com/in/ana-paula-dalla-corte-93a28515/", icone:"fab fa-linkedin"},
      {tipo:"Instagram", url:"https://www.instagram.com/anapauladallacorte/", icone:"fab fa-instagram"},
      {tipo:"E-mail", url:"https://mail.google.com/mail/?view=cm&fs=1&to=anapaulacorte@gmail.com", icone:"fas fa-envelope"}
    ]
  },
  {
    grupo:"coordenacao",
    nome:"Carlos Roberto Sanquetta",
    funcao:"Coordenação",
    instituicao:"Universidade Federal do Paraná (UFPR)",
    local:"Curitiba, Paraná",
    imagem:"{{ '/assets/img/sanquetta.webp' | relative_url }}",
    fotoClasse:"contain",
    resumo:"Professor Titular da UFPR e pesquisador CNPq. Atua em manejo florestal, ecologia, mudanças climáticas, certificações florestais e ambientais, biomassa e carbono.",
    links:[
      {tipo:"Lattes", url:"http://lattes.cnpq.br/9641517111540508", icone:"ai ai-lattes"},
      {tipo:"ORCID", url:"https://orcid.org/0000-0001-6277-6371", icone:"ai ai-orcid"},
      {tipo:"LinkedIn", url:"https://www.linkedin.com/in/carlos-sanquetta-7a585237/", icone:"fab fa-linkedin"},
      {tipo:"Instagram", url:"https://www.instagram.com/drsanquetta/", icone:"fab fa-instagram"},
      {tipo:"E-mail", url:"https://mail.google.com/mail/?view=cm&fs=1&to=carlossanquetta@gmail.com", icone:"fas fa-envelope"}
    ]
  },

  {
    grupo:"pesquisador",
    nome:"Eben North Broadbent",
    funcao:"Pesquisador",
    instituicao:"University of Florida (UFL)",
    local:"Flórida, EUA",
    imagem:"{{ '/assets/img/eben.jfif' | relative_url }}",
    resumo:"Professor associado de Ecologia Florestal e Geomática na Universidade da Flórida, com atuação em ecologia florestal, conservação e sensoriamento remoto em regiões tropicais.",
    links:[
      {tipo:"Perfil científico", url:"https://sciprofiles.com/profile/ebenbroadbent", icone:"fas fa-user-graduate"},
      {tipo:"ORCID", url:"https://orcid.org/0000-0002-4488-4237", icone:"ai ai-orcid"},
      {tipo:"LinkedIn", url:"https://www.linkedin.com/in/ebenbroadbent/", icone:"fab fa-linkedin"}
    ]
  },
  {
    grupo:"pesquisador",
    nome:"Elias Fernando Berra",
    funcao:"Pesquisador",
    instituicao:"Universidade Federal do Paraná (UFPR)",
    local:"Curitiba, Paraná",
    imagem:"{{ '/assets/img/elias.jfif' | relative_url }}",
    resumo:"Engenheiro Florestal, mestre e doutor em Sensoriamento Remoto. Professor da UFPR na área de Geotecnologias, com experiência em processamento e interpretação de dados ópticos.",
    links:[
      {tipo:"Lattes", url:"http://lattes.cnpq.br/5392383672857589", icone:"ai ai-lattes"},
      {tipo:"LinkedIn", url:"https://www.linkedin.com/in/eliasberra/", icone:"fab fa-linkedin"}
    ]
  },
  {
    grupo:"pesquisador",
    nome:"Jaime Wojciechowski",
    funcao:"Pesquisador",
    instituicao:"Universidade Federal do Paraná (UFPR)",
    local:"Curitiba, Paraná",
    imagem:"{{ '/assets/img/jaime.gif' | relative_url }}",
    resumo:"Professor Titular da UFPR, com atuação em desenvolvimento de sistemas, engenharia de software, inteligência artificial e aplicações computacionais em estimativas de carbono.",
    links:[
      {tipo:"Lattes", url:"http://lattes.cnpq.br/0397967877373558", icone:"ai ai-lattes"},
      {tipo:"LinkedIn", url:"https://www.linkedin.com/in/jaime-wojciechowski-822ab874/", icone:"fab fa-linkedin"}
    ]
  },
  {
    grupo:"pesquisador",
    nome:"José Augusto Spiazzi Favarin",
    funcao:"Membro",
    instituicao:"4P Ciência e Engenharia",
    local:"Curitiba, Paraná",
    imagem:"{{ '/assets/img/jose.gif' | relative_url }}",
    resumo:"Doutor em Engenharia Florestal, com experiência em sensoriamento remoto, geomática, LiDAR, geoprocessamento e mensuração florestal.",
    links:[
      {tipo:"Lattes", url:"http://lattes.cnpq.br/8279714190173249", icone:"ai ai-lattes"},
      {tipo:"LinkedIn", url:"https://www.linkedin.com/in/jaspiazzi/", icone:"fab fa-linkedin"}
    ]
  },
  {
    grupo:"pesquisador",
    nome:"Iací Dandara Santos Brasil",
    funcao:"Membro",
    instituicao:"Universidade Federal Rural da Amazônia (UFRA)",
    local:"Capitão Poço, Pará",
    imagem:"{{ '/assets/img/iaci.gif' | relative_url }}",
    resumo:"Engenheira Florestal, mestre e doutora em Engenharia Florestal, com atuação em geotecnologias, SIG, inventário florestal, manejo e restauração de ecossistemas.",
    links:[
      {tipo:"Lattes", url:"http://lattes.cnpq.br/7574592329626300", icone:"ai ai-lattes"},
      {tipo:"LinkedIn", url:"https://www.linkedin.com/in/iac%C3%AD-dandara-santos-brasil-24542117a/", icone:"fab fa-linkedin"}
    ]
  },
  {
    grupo:"pesquisador",
    nome:"Maria Emilia Martins Ferreira",
    funcao:"Suporte Laboratorial",
    instituicao:"Universidade Federal do Paraná (UFPR)",
    local:"Curitiba, Paraná",
    imagem:"{{ '/assets/img/maria.jfif' | relative_url }}",
    resumo:"Doutora em Engenharia Florestal pela UFPR, com formação em Engenharia Civil e experiência em apoio técnico e laboratorial.",
    links:[
      {tipo:"Lattes", url:"http://lattes.cnpq.br/7966002631520007", icone:"ai ai-lattes"},
      {tipo:"LinkedIn", url:"https://www.linkedin.com/in/mariaemiliamartinsferreira/", icone:"fab fa-linkedin"}
    ]
  },

  {
    grupo:"colaborador",
    nome:"Adriana Alexandria Machado",
    funcao:"Colaboradora",
    instituicao:"Universidade Federal do Paraná (UFPR)",
    local:"Curitiba, Paraná",
    imagem:"{{ '/assets/img/adriana.gif' | relative_url }}",
    fotoClasse:"contain",
    resumo:"Pós-doutora e doutora em Ciências Geodésicas, com experiência em cartografia, geossemântica, SIG, infraestruturas de dados espaciais, bancos de dados geoespaciais e mapeamento colaborativo.",
    links:[
      {tipo:"Lattes", url:"http://lattes.cnpq.br/0783917718622317", icone:"ai ai-lattes"}
    ]
  },
  {
    grupo:"bolsista",
    nome:"Flavia Camargo de Oliveira",
    funcao:"Bolsista DTI-A",
    instituicao:"Universidade Federal do Paraná (UFPR)",
    local:"Curitiba, Paraná",
    imagem:"{{ '/assets/img/flavia.gif' | relative_url }}",
    fotoClasse:"contain",
    resumo:"Bióloga, mestre em Biologia Vegetal e doutora em Estudos Ambientais, com atuação em etnobotânica, conservação florestal, governança de recursos comuns e justiça socioambiental.",
    links:[
      {tipo:"Lattes", url:"http://lattes.cnpq.br/1494926622075610", icone:"ai ai-lattes"}
    ]
  },
  {
    grupo:"bolsista",
    nome:"Emerson Eduardo Oliveira de Souza",
    funcao:"Bolsista DTI-B",
    instituicao:"Universidade Federal do Paraná (UFPR)",
    local:"Curitiba, Paraná",
    imagem:"{{ '/assets/img/eduardo.jpeg' | relative_url }}",
    fotoClasse:"contain",
    resumo:"Engenheiro Florestal e mestre em Ciências Florestais, com atuação em mensuração, manejo florestal, LiDAR, inventário de árvores urbanas, carbono e prevenção de desastres naturais.",
    links:[
      {tipo:"Lattes", url:"http://lattes.cnpq.br/8624018008470565", icone:"ai ai-lattes"},
      {tipo:"LinkedIn", url:"https://www.linkedin.com/in/emerson-eduardo-oliveira-de-souza/", icone:"fab fa-linkedin"},
      {tipo:"E-mail", url:"https://mail.google.com/mail/?view=cm&fs=1&to=oliveiraeduardo199@gmail.com", icone:"fas fa-envelope"}
    ]
  },
  {
    grupo:"bolsista",
    nome:"Rafael Vinicius de São José",
    funcao:"Bolsista DTI-B",
    instituicao:"Universidade Federal do Paraná (UFPR)",
    local:"Curitiba, Paraná",
    imagem:"{{ '/assets/img/rafael.jfif' | relative_url }}",
    fotoClasse:"contain",
    resumo:"Doutor em Ciências da Terra e em Geografia Física, com atuação em climatologia, hidroclimatologia, disponibilidade hídrica, eventos hidrometeorológicos e redução de riscos de desastres.",
    links:[
      {tipo:"Lattes", url:"http://lattes.cnpq.br/7426415708178235", icone:"ai ai-lattes"},
      {tipo:"LinkedIn", url:"https://www.linkedin.com/in/rafael-vinicius-de-s%C3%A3o-jos%C3%A9-1038a8317/", icone:"fab fa-linkedin"},
      {tipo:"E-mail", url:"https://mail.google.com/mail/?view=cm&fs=1&to=saojoserafaelvinicius16@gmail.com", icone:"fas fa-envelope"}
    ]
  },

  {
    grupo:"estudante",
    nome:"Jordan L. C. Modesto Pereira",
    funcao:"Doutorando",
    instituicao:"Universidade Federal do Paraná (UFPR)",
    local:"Curitiba, Paraná",
    imagem:"{{ '/assets/img/jordan.gif' | relative_url }}",
    resumo:"Doutorando em Engenharia Florestal pela UFPR, com experiência em sensoriamento remoto, geoprocessamento e inventário florestal.",
    links:[
      {tipo:"Lattes", url:"http://lattes.cnpq.br/4164239872195964", icone:"ai ai-lattes"}
    ]
  },
  {
    grupo:"estudante",
    nome:"Arandi Diego Dallarosa",
    funcao:"Mestrando",
    instituicao:"Universidade Federal do Paraná (UFPR)",
    local:"Curitiba, Paraná",
    imagem:"{{ '/assets/img/arandi.gif' | relative_url }}",
    resumo:"Engenheiro Florestal e mestrando em Engenharia Florestal, com interesse em programação, inteligência artificial, visão computacional e reconhecimento de espécies arbóreas.",
    links:[
      {tipo:"Lattes", url:"http://lattes.cnpq.br/0093874955591711", icone:"ai ai-lattes"}
    ]
  },
  {
    grupo:"estudante",
    nome:"Natiele Caumo Mezacasa",
    funcao:"Mestranda",
    instituicao:"Universidade Federal do Paraná (UFPR)",
    local:"Curitiba, Paraná",
    imagem:"{{ '/assets/img/natiele.gif' | relative_url }}",
    resumo:"Mestranda em Engenharia Florestal pela Universidade Federal do Paraná.",
    links:[
      {tipo:"Lattes", url:"http://lattes.cnpq.br/5327228190690774", icone:"ai ai-lattes"}
    ]
  },
  {
    grupo:"estudante",
    nome:"Isabella Volpini",
    funcao:"Graduanda",
    instituicao:"Universidade Federal do Paraná (UFPR)",
    local:"Curitiba, Paraná",
    imagem:"{{ '/assets/img/isabela.gif' | relative_url }}",
    resumo:"Graduanda em Engenharia Florestal pela Universidade Federal do Paraná, com experiência na área de recursos florestais.",
    links:[
      {tipo:"Lattes", url:"http://lattes.cnpq.br/5208340747777694", icone:"ai ai-lattes"}
    ]
  },
  {
    grupo:"estudante",
    nome:"André Leopoldino",
    funcao:"Graduando",
    instituicao:"Universidade Federal do Paraná (UFPR)",
    local:"Curitiba, Paraná",
    imagem:"{{ '/assets/img/andre.gif' | relative_url }}",
    resumo:"Graduando em Engenharia Florestal, com experiência em manejo, inventário, sensoriamento remoto, geotecnologias, restauração ambiental e licenciamento.",
    links:[
      {tipo:"Lattes", url:"http://lattes.cnpq.br/7830249507200762", icone:"ai ai-lattes"}
    ]
  },
  {
    grupo:"estudante",
    nome:"Darcy M. C. L. Santos",
    funcao:"Doutoranda",
    instituicao:"Universidade Federal do Paraná (UFPR)",
    local:"Curitiba, Paraná",
    imagem:"{{ '/assets/img/darcy.gif' | relative_url }}",
    resumo:"Doutoranda em Manejo Florestal, com foco em desastres naturais, mudanças climáticas, biomassa e carbono em florestas plantadas e nativas.",
    links:[
      {tipo:"Lattes", url:"http://lattes.cnpq.br/0873288313142305", icone:"ai ai-lattes"}
    ]
  },

  {
    grupo:"colaborador",
    nome:"Emmanoella Costa Guaraná Araujo",
    funcao:"Colaboradora",
    instituicao:"Universidade Federal Rural de Pernambuco (UFRPE)",
    local:"Recife, Pernambuco",
    imagem:"{{ '/assets/img/emmanoella.gif' | relative_url }}",
    resumo:"Professora da UFRPE, com atuação em silvicultura, colheita florestal, economia florestal, extensão rural, biomassa e carbono em agroecossistemas.",
    links:[
      {tipo:"Lattes", url:"http://lattes.cnpq.br/1659011614593700", icone:"ai ai-lattes"},
      {tipo:"LinkedIn", url:"https://www.linkedin.com/in/emmanoella-guaran%C3%A1-824aa220b/", icone:"fab fa-linkedin"}
    ]
  },
  {
    grupo:"colaborador",
    nome:"Hassan Camil David",
    funcao:"Colaborador",
    instituicao:"Universidade Federal do Paraná (UFPR)",
    local:"Curitiba, Paraná",
    imagem:"{{ '/assets/img/hassan.gif' | relative_url }}",
    resumo:"Engenheiro Florestal, mestre e doutor em Engenharia Florestal, com atuação em manejo, inventário, mensuração, aprendizado de máquina, sensoriamento remoto, biomassa e carbono.",
    links:[
      {tipo:"Lattes", url:"http://lattes.cnpq.br/7660751361478896", icone:"ai ai-lattes"}
    ]
  },
  {
    grupo:"colaborador",
    nome:"Jonathan Trautenmüller",
    funcao:"Colaborador",
    instituicao:"Universidade Federal do Paraná (UFPR)",
    local:"Curitiba, Paraná",
    imagem:"{{ '/assets/img/jonathan.gif' | relative_url }}",
    resumo:"Engenheiro Florestal, mestre e doutor em Engenharia Florestal, com pesquisas em inventário, modelagem de biomassa, carbono e estimadores florestais em florestas tropicais.",
    links:[
      {tipo:"Lattes", url:"http://lattes.cnpq.br/6947013056451478", icone:"ai ai-lattes"},
      {tipo:"LinkedIn", url:"https://www.linkedin.com/in/jonathan-trautenm%C3%BCller-818150125/", icone:"fab fa-linkedin"}
    ]
  },
  {
    grupo:"colaborador",
    nome:"Ana Luiza de Castilho Pogogelski",
    funcao:"Colaboradora",
    instituicao:"Universidade Católica do Paraná (PUC PR)",
    local:"Curitiba, Paraná",
    imagem:"{{ '/assets/img/anap.gif' | relative_url }}",
    resumo:"Engenheira Civil e mestre em Geotecnia, com atuação em infraestrutura viária, engenharia geotécnica, gestão ambiental, pesquisa e desenvolvimento no DER/PR.",
    links:[
      {tipo:"Lattes", url:"http://lattes.cnpq.br/6964763623672801", icone:"ai ai-lattes"}
    ]
  },
  {
    grupo:"colaborador",
    nome:"Larissa Vieira",
    funcao:"Colaboradora",
    instituicao:"Departamento de Estradas de Rodagem do Estado do Paraná (DER-PR)",
    local:"Curitiba, Paraná",
    imagem:"{{ '/assets/img/larissa.gif' | relative_url }}",
    resumo:"Engenheira Civil e mestre em Geotecnia, com experiência em infraestrutura viária, engenharia geotécnica, gestão ambiental e projetos públicos.",
    links:[
      {tipo:"Lattes", url:"http://lattes.cnpq.br/4179090637094760", icone:"ai ai-lattes"}
    ]
  },
  {
    grupo:"colaborador",
    nome:"Luciene Pimentel da Silva",
    funcao:"Pesquisadora",
    instituicao:"Universidade Católica do Paraná (PUC PR)",
    local:"Curitiba, Paraná",
    imagem:"{{ '/assets/img/luciene.gif' | relative_url }}",
    resumo:"Professora e pesquisadora nas áreas de hidrologia, meio ambiente, sistemas urbanos, emergências climáticas, gestão de riscos e adaptação urbana.",
    links:[
      {tipo:"Lattes", url:"http://lattes.cnpq.br/5649390252824515", icone:"ai ai-lattes"}
    ]
  },
  {
    grupo:"colaborador",
    nome:"Murilo Noli da Fonseca",
    funcao:"Colaborador",
    instituicao:"Universidade Católica do Paraná (PUC PR)",
    local:"Curitiba, Paraná",
    imagem:"{{ '/assets/img/murilo.gif' | relative_url }}",
    resumo:"Geógrafo com atuação em gestão urbana, riscos de desastres, planejamento territorial, eventos climáticos extremos, comunicação de risco, SIG, geoprocessamento e análise territorial.",
    links:[
      {tipo:"Lattes", url:"http://lattes.cnpq.br/8044427709165005", icone:"ai ai-lattes"}
    ]
  }
];

const secoesEquipe = [
  {grupo:"coordenacao", titulo:"Coordenação", icone:"fas fa-user-tie"},
  {grupo:"pesquisador", titulo:"Pesquisadores e membros técnicos", icone:"fas fa-flask"},
  {grupo:"bolsista", titulo:"Bolsistas", icone:"fas fa-laptop-code"},
  {grupo:"estudante", titulo:"Estudantes", icone:"fas fa-user-graduate"},
  {grupo:"colaborador", titulo:"Colaboradores", icone:"fas fa-handshake"}
];

function criarLinks(links){
  return links.map(link => `
    <a href="${link.url}" target="_blank" title="${link.tipo}">
      <i class="${link.icone}"></i>
    </a>
  `).join("");
}

function criarCard(membro){
  const fotoClasse = membro.fotoClasse ? membro.fotoClasse : "";

  return `
    <div class="equipe-card" data-grupo="${membro.grupo}">
      <div class="equipe-foto ${fotoClasse}">
        <img src="${membro.imagem}" alt="${membro.nome}">
      </div>

      <div class="equipe-info">
        <h3>${membro.nome}</h3>

        <div class="equipe-funcao">
          <i class="${iconeGrupo(membro.grupo)}"></i>
          ${membro.funcao}
        </div>

        <p>${membro.instituicao}<br>${membro.local}</p>
      </div>

      <div class="equipe-hover">
        <h3>${membro.nome}</h3>
        <p>${membro.resumo}</p>

        <div class="equipe-links">
          ${criarLinks(membro.links)}
        </div>
      </div>
    </div>
  `;
}

function iconeGrupo(grupo){
  if(grupo === "coordenacao") return "fas fa-user-tie";
  if(grupo === "pesquisador") return "fas fa-flask";
  if(grupo === "bolsista") return "fas fa-laptop-code";
  if(grupo === "estudante") return "fas fa-user-graduate";
  return "fas fa-handshake";
}

function renderizarEquipe(){
  const container = document.getElementById("equipeContainer");

  container.innerHTML = secoesEquipe.map(secao => {
    const membros = equipe
      .filter(membro => membro.grupo === secao.grupo)
      .map(criarCard)
      .join("");

    return `
      <section class="equipe-secao">
        <h2 class="equipe-secao-titulo">
          <i class="${secao.icone}"></i>
          ${secao.titulo}
        </h2>

        <div class="equipe-grid">
          ${membros}
        </div>
      </section>
    `;
  }).join("");
}

function filtrarEquipe(grupo, botao){
  const cards = document.querySelectorAll(".equipe-card");
  const secoes = document.querySelectorAll(".equipe-secao");
  const botoes = document.querySelectorAll(".equipe-filtros button");

  botoes.forEach(btn => btn.classList.remove("ativo"));
  botao.classList.add("ativo");

  cards.forEach(card => {
    if(grupo === "todos" || card.dataset.grupo === grupo){
      card.classList.remove("oculto");
    } else {
      card.classList.add("oculto");
    }
  });

  secoes.forEach(secao => {
    const visiveis = secao.querySelectorAll(".equipe-card:not(.oculto)");
    secao.style.display = visiveis.length > 0 ? "block" : "none";
  });
}

renderizarEquipe();
</script>