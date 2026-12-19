<!DOCTYPE html>
<html lang="pt">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#8e244d">
<title>Mônica & Gamboa ❤️</title>
<link rel="icon" href="data:image/svg+xml,[STRIPPED]">
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@600;800&family=Poppins:wght@300;400;600&display=swap" rel="stylesheet">
<style>
*{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth}
body{font-family:Poppins,sans-serif;background:#fdf7f4;color:#3d2c2e;text-align:center;overflow-x:hidden}
body.escuro{background:#1a0f14;color:#f3e2e8}
body.escuro .card{background:#2a1820;box-shadow:none}
body.escuro .pessoa,body.escuro .item,body.escuro .stat{background:#38202b;border-color:#4a2b38}
body.escuro nav{background:#2a1820ee}
body.escuro select,body.escuro input,body.escuro textarea{background:#38202b;color:#fff;border-color:#4a2b38}
h1,h2{font-family:'Playfair Display',serif}
nav{position:sticky;top:0;z-index:50;background:#ffffffee;backdrop-filter:blur(8px);padding:12px 8px;box-shadow:0 2px 14px #0001}
nav b{font-family:'Playfair Display',serif;color:#c94f7c;font-size:19px}
nav a{color:#c94f7c;text-decoration:none;font-size:12px;margin:0 6px;font-weight:600}
#tema,#instalar{width:auto;display:inline-block;padding:6px 14px;font-size:13px;margin:6px 3px 0}
.hero{background:linear-gradient(160deg,#5c1230,#8e244d 55%,#c94f7c);color:#fff;padding:42px 18px 52px;border-radius:0 0 44px 44px;position:relative;z-index:2}
.hero small{letter-spacing:4px;text-transform:uppercase;color:#f6c9d8;font-size:12px}
#capa{width:76vw;max-width:270px;height:340px;object-fit:cover;object-position:center top;border-radius:150px 150px 24px 24px;border:4px solid #e9c46a;box-shadow:0 18px 40px #0006;background:#e8b4c4;margin-top:18px}
.hero h1{font-size:44px;margin:18px 0 6px}
.hero p{color:#ffe3ec;line-height:1.7;font-weight:300}
.linha{width:64px;height:3px;background:#e9c46a;border-radius:3px;margin:16px auto}
section{max-width:720px;margin:0 auto;padding:8px 14px}
.card{background:#fff;margin:18px 0;padding:28px 20px;border-radius:28px;box-shadow:0 10px 30px #8e244d14;position:relative;z-index:2}
.card h2{color:#c94f7c;font-size:28px;margin-bottom:8px}
.sub{color:#b08a94;font-size:14px;margin-bottom:16px}
#fraseDia,#versiculo{font-family:'Playfair Display',serif;font-size:21px;line-height:1.6;color:#c94f7c;font-style:italic}
#contador{font-family:'Playfair Display',serif;font-size:34px;font-weight:800;color:#c94f7c;line-height:1.35}
#totalDias,#proxAno,#encontroContagem{color:#b08a94;margin-top:10px;line-height:1.7}
#encontroContagem{font-size:20px;font-weight:600;color:#c94f7c}
#mensagemAno{display:none;background:linear-gradient(135deg,#8e244d,#c94f7c);color:#fff;padding:18px;border-radius:20px;font-weight:600;margin-bottom:16px}
.stats{display:grid;grid-template-columns:1fr 1fr 1fr;gap:10px;margin-top:18px}
.stat{background:#fdf0f3;border-radius:18px;padding:14px 4px}
.stat b{display:block;font-size:22px;color:#c94f7c}
.stat span{font-size:12px;color:#b08a94}
button,.btn{display:block;border:0;border-radius:999px;padding:16px 20px;font-size:16px;font-weight:600;cursor:pointer;margin:10px 0;width:100%;font-family:Poppins,sans-serif;text-decoration:none}
button:active,.btn:active{transform:scale(.98)}
.rosa{background:linear-gradient(135deg,#8e244d,#c94f7c);color:#fff;box-shadow:0 8px 20px #8e244d44}
.branco{background:#fdf0f3;color:#8e244d}
.pequeno{background:#ffffff22;color:#fff;width:auto;display:inline-block;padding:10px 20px;font-size:13px;border:1px solid #ffffff66}
input[type=file]{position:absolute;opacity:0;width:1px;height:1px}
input[type=text],input[type=datetime-local],textarea{width:100%;padding:15px;border-radius:16px;border:2px solid #f3d7df;font-size:16px;margin:8px 0;font-family:Poppins,sans-serif;background:#fdf7f4}
textarea{height:90px;resize:none}
select{width:100%;padding:15px;border-radius:16px;border:2px solid #f3d7df;font-size:16px;margin:8px 0;background:#fdf7f4;font-family:Poppins,sans-serif}
.pessoa{background:#fdf7f4;border:1px solid #f3d7df;border-radius:20px;padding:20px;margin:12px 0}
.nome{font-family:'Playfair Display',serif;font-size:24px;color:#c94f7c}
.idade{font-weight:600;font-size:18px;margin-top:6px}
.faltam{color:#b08a94;margin-top:4px;font-size:14px}
.tempo{text-align:left;margin:8px 0 0 8px;border-left:3px solid #f3d7df;padding-left:22px}
.evento{position:relative;padding:12px 0}
.evento:before{content:'❤️';position:absolute;left:-36px;top:12px;font-size:15px}
.evento b{color:#c94f7c}
.evento p{color:#b08a94;font-size:14px}
.galeria{display:grid;grid-template-columns:1fr 1fr;gap:12px}
.item{background:#fdf7f4;border:1px solid #f3d7df;border-radius:20px;overflow:hidden;padding-bottom:12px}
.item img,.item video{width:100%;height:210px;object-fit:cover;display:block;background:#000;cursor:pointer}
.item input{width:92%;border:0;border-radius:12px;padding:10px;margin-top:10px;text-align:center;font-family:Poppins,sans-serif}
.item small{color:#b08a94;display:block;margin-top:8px;line-height:1.6}
.curtir{background:#fff;color:#c94f7c;width:auto;margin:10px auto 0;padding:8px 18px;font-size:15px;border:2px solid #f3d7df}
.apagar{background:#3d2c2e;color:#fff;padding:8px 18px;width:auto;margin:8px auto 0;font-size:13px}
.carta{display:none;text-align:left;background:#fffaf0;color:#3d2c2e;border:1px solid #f0e2c4;padding:22px;border-radius:20px;line-height:1.8}
.carta p{margin-bottom:12px}
.recado{text-align:left;background:#fdf0f3;border-radius:18px;padding:14px 16px;margin:10px 0;line-height:1.6}
body.escuro .recado,body.escuro .sonho{background:#38202b}
.recado b{color:#c94f7c}
.recado small{color:#b08a94}
.sonho{display:flex;align-items:center;gap:10px;text-align:left;background:#fdf0f3;border-radius:16px;padding:14px;margin:10px 0}
.sonho span{flex:1}
.sonho .feito{text-decoration:line-through;opacity:.6}
.sonho button{width:auto;padding:6px 12px;margin:0;font-size:14px}
.opcao{background:#fdf0f3;color:#8e244d}
#estado{color:#c94f7c;font-weight:600}
#saudades{font-family:'Playfair Display',serif;font-size:34px;font-weight:800;color:#c94f7c}
#destaque{width:100%;max-height:420px;object-fit:cover;border-radius:22px;display:none}
#roletaResultado,#jogoResultado{font-family:'Playfair Display',serif;font-size:23px;color:#c94f7c;min-height:66px;line-height:1.5}
.dois{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.humores{display:grid;grid-template-columns:repeat(3,1fr);gap:8px}
.humores button{padding:14px 4px;font-size:24px;margin:0}
.barra{background:#fdf0f3;border-radius:999px;height:20px;overflow:hidden;margin:14px 0}
#barraNivel{background:linear-gradient(90deg,#8e244d,#e9c46a);height:100%;width:0%;transition:.6s}
#nivelTexto{font-family:'Playfair Display',serif;font-size:26px;color:#c94f7c;font-weight:800}
audio{width:100%;margin-top:10px}
.coracao{position:fixed;bottom:-40px;z-index:1;opacity:.4;animation:subir linear forwards;pointer-events:none}
@keyframes subir{to{transform:translateY(-110vh) rotate(40deg)}}
#telaCheia{display:none;position:fixed;inset:0;background:#1a0a10ee;z-index:99;align-items:center;justify-content:center;flex-direction:column}
#telaCheia img,#telaCheia video{max-width:96vw;max-height:82vh;border-radius:18px}
#fechar{width:auto;background:#fff;color:#8e244d;padding:10px 26px}
#senhaTela{position:fixed;inset:0;z-index:200;background:linear-gradient(160deg,#5c1230,#c94f7c);color:#fff;display:flex;flex-direction:column;align-items:center;justify-content:center;padding:24px}
#senhaTela h1{font-size:40px;margin-bottom:10px}
#senhaTela input{width:220px;text-align:center;font-size:26px;letter-spacing:8px}
#senhaTela button{width:220px;background:#fff;color:#8e244d}
footer{background:#5c1230;color:#f6c9d8;padding:38px 18px;margin-top:26px;border-radius:44px 44px 0 0;position:relative;z-index:2;line-height:1.9}
footer h2{color:#fff}
</style>
</head>
<body>

<div id="senhaTela">
<div style="font-size:54px">🔐❤️</div>
<h1>Mônica &amp; Gamboa</h1>
<p>Site só nosso. Qual é a nossa data?</p>
<input id="senha" type="text" inputmode="numeric" maxlength="4" placeholder="••••">
<button onclick="entrar()">Entrar ❤️</button>
<p id="erroSenha"></p>
</div>

<nav><b>M &amp; G ❤️</b><br>
<a href="#inicio">Início</a><a href="#recados">Recados</a><a href="#lembrancas">Lembranças</a><a href="#cartas">Cartas</a><a href="#quiz">Quiz</a><br>
<button id="tema" class="branco" onclick="document.body.classList.toggle('escuro')">🌙 Modo escuro</button>
<button id="instalar" class="branco" onclick="instalarApp()">📱 Instalar app</button>
</nav>

<div class="hero" id="inicio">
<small>Our Love Story</small><br>
<img id="capa" alt="Mônica e Gamboa"><br>
<label class="btn pequeno" for="fotoCapa">📷 Trocar nossa foto</label>
<input id="fotoCapa" type="file" accept="image/*">
<h1>Mônica &amp; Gamboa</h1>
<div class="linha"></div>
<p>Me and my girlfriend ❤️<br>Desde 19 de Dezembro de 2025</p>
</div>

<section>
<div class="card">
<h2>Nível do Casal</h2><p class="sub">Usem o site e subam juntos 🏆</p>
<div id="nivelTexto">Nível 1</div>
<div class="barra"><div id="barraNivel"></div></div>
<p id="pontosTexto" style="color:#b08a94"></p>
</div>

<div class="card">
<h2>Humor do Dia</h2><p class="sub">Como estás hoje, mor? 😊</p>
<select id="autorHumor">
<option value="Gamboa">👨 Gamboa</option>
<option value="Mônica">👩 Mônica</option>
</select>
<div class="humores">
<button class="branco" onclick="marcarHumor('😍 Apaixonado(a)')">😍</button>
<button class="branco" onclick="marcarHumor('😊 Feliz')">😊</button>
<button class="branco" onclick="marcarHumor('🥹 Com saudades')">🥹</button>
<button class="branco" onclick="marcarHumor('😴 Cansado(a)')">😴</button>
<button class="branco" onclick="marcarHumor('😢 Triste')">😢</button>
<button class="branco" onclick="marcarHumor('🙏 Grato(a)')">🙏</button>
</div>
<div id="listaHumor"></div>
</div>

<div class="card">
<h2>Próximo Encontro</h2><p class="sub">A contar para te ver 📅❤️</p>
<div id="encontroContagem">Ainda sem encontro marcado</div>
<input id="nomeEncontro" type="text" placeholder="Ex: Passeio juntos 😍">
<input id="dataEncontro" type="datetime-local">
<button class="rosa" onclick="marcarEncontro()">Marcar encontro 📅</button>
</div>

<div class="card">
<h2>Foto em Destaque</h2><p class="sub">Uma lembrança vossa, todos os dias 🌟</p>
<img id="destaque">
<p id="destaqueLegenda" style="color:#b08a94;margin-top:10px"></p>
</div>

<div class="card">
<h2>Frase do Dia</h2><p class="sub">Para ti, mor 💌</p>
<p id="fraseDia"></p>
</div>

<div class="card">
<h2>Versículo do Dia</h2><p class="sub">Para nós dois 🙏</p>
<p id="versiculo"></p>
</div>

<div class="card">
<h2>Playlist Nossa</h2><p class="sub">As músicas de Mônica e Gamboa 🎶</p>
<div id="listaMusicas"></div>
<label class="btn branco" for="ficheiroMusica">🎵 Adicionar música</label>
<input id="ficheiroMusica" type="file" accept="audio/*">
<p id="estadoMusica" style="color:#b08a94"></p>
</div>

<div class="card">
<div id="mensagemAno"></div>
<h2>Juntos Há</h2><p class="sub">E a contar, todos os dias ⏳</p>
<div id="contador"></div><div id="totalDias"></div><div id="proxAno"></div>
<div class="stats">
<div class="stat"><b id="stDias">0</b><span>Dias</span></div>
<div class="stat"><b id="stFotos">0</b><span>Lembranças</span></div>
<div class="stat"><b id="stSaudades">0</b><span>Saudades</span></div>
</div>
<p style="margin-top:16px">E cada dia contigo é o melhor dia, Mônica ❤️</p>
</div>

<div class="card">
<h2>Abraços e Beijos</h2><p class="sub">Quem manda mais? 🤗💋</p>
<div class="stats" style="grid-template-columns:1fr 1fr">
<div class="stat"><b id="totalAbraços">0</b><span>Abraços 🤗</span></div>
<div class="stat"><b id="totalBeijos">0</b><span>Beijos 💋</span></div>
</div>
<div class="dois">
<button class="rosa" onclick="mandarCarinho('abraco')">Mandar abraço 🤗</button>
<button class="rosa" onclick="mandarCarinho('beijo')">Mandar beijo 💋</button>
</div>
</div>

<div class="card" id="recados">
<h2>Mural de Recados</h2><p class="sub">Escreve para o teu amor 💬</p>
<select id="autorRecado">
<option value="Gamboa">👨 Gamboa</option>
<option value="Mônica">👩 Mônica</option>
</select>
<textarea id="textoRecado" placeholder="Mor, só passei para dizer que te amo... ❤️"></textarea>
<button class="rosa" onclick="enviarRecado()">Enviar recado 💌</button>
<button class="branco" id="btnVoz" onclick="gravarVoz()">🎙️ Gravar recado de voz</button>
<p id="estadoVoz" style="color:#b08a94"></p>
<div id="listaVoz"></div>
<div id="listaRecados"></div>
</div>

<div class="card">
<h2>Verdade ou Desafio</h2><p class="sub">Versão casal 🔥</p>
<p id="jogoResultado">Escolhe um, mor 😏</p>
<div class="dois">
<button class="rosa" onclick="jogar('verdade')">Verdade 💬</button>
<button class="branco" onclick="jogar('desafio')">Desafio 🔥</button>
</div>
</div>

<div class="card">
<h2>Desafio 30 Dias</h2><p class="sub">Um desafio de amor por dia 💪❤️</p>
<p id="desafioHoje" style="font-weight:600;color:#c94f7c;margin-bottom:12px"></p>
<div id="listaDesafios"></div>
</div>

<div class="card">
<h2>Diário de Gratidão</h2><p class="sub">Hoje agradeço por ti porque... 🙏</p>
<textarea id="textoGratidao" placeholder="Hoje agradeço porque você... ❤️"></textarea>
<button class="rosa" onclick="enviarGratidao()">Guardar gratidão 🙏</button>
<div id="listaGratidao"></div>
</div>

<div class="card">
<h2>Cápsula do Tempo</h2><p class="sub">Só abre em 19.12.2027, nos 2 anos ⏳🔐</p>
<div style="font-size:44px">📦❤️</div>
<p id="capsulaInfo" style="color:#b08a94;margin:10px 0"></p>
<textarea id="textoCapsula" placeholder="Para nós, daqui a 1 ano... escreve com o coração 🥹"></textarea>
<button class="rosa" onclick="enviarCapsula()">Guardar na cápsula 🔐</button>
<div id="listaCapsula"></div>
</div>

<div class="card">
<h2>Roleta do Encontro</h2><p class="sub">Não sabem o que fazer? Gira 🎡</p>
<p id="roletaResultado">Toca no botão, mor 😍</p>
<button class="rosa" onclick="girarRoleta()">Girar 🎡</button>
</div>

<div class="card">
<h2>Nossa História</h2><p class="sub">Os nossos momentos 📅</p>
<div class="tempo">
<div class="evento"><b>19.12.2025</b><p>O dia em que tudo começou 👩‍❤️‍👨</p></div>
<div class="evento"><b>04.02</b><p>Aniversário da Mônica 🎂</p></div>
<div class="evento"><b>17.08</b><p>Aniversário do Gamboa 🎂</p></div>
<div class="evento"><b>19.12.2026</b><p>1 ano de namoro 🎉 O nosso milagre</p></div>
<div class="evento"><b>19.12.2027</b><p>2 anos e abertura da cápsula 📦</p></div>
<div class="evento"><b>Para sempre</b><p>O próximo capítulo, juntos 💞</p></div>
</div>
</div>

<div class="card">
<h2>Nossos Sonhos</h2><p class="sub">Metas juntos, um passo de cada vez 💭</p>
<input id="novoSonho" type="text" placeholder="Ex: Viajar juntos ✈️">
<button class="rosa" onclick="adicionarSonho()">Adicionar sonho ✨</button>
<div id="listaSonhos"></div>
</div>

<div class="card">
<h2>Nossos Lugares</h2><p class="sub">Sítios especiais de vocês 📍</p>
<input id="novoLugar" type="text" placeholder="Ex: Onde nos conhecemos ❤️">
<button class="rosa" onclick="adicionarLugar()">Adicionar lugar 📍</button>
<div id="listaLugares"></div>
</div>

<div class="card">
<h2>Nossos Filmes</h2><p class="sub">O que viram juntos 🎬</p>
<input id="novoFilme" type="text" placeholder="Nome do filme ou série 🎬">
<select id="estrelasFilme">
<option value="5">⭐⭐⭐⭐⭐ Amei</option>
<option value="4">⭐⭐⭐⭐ Muito bom</option>
<option value="3">⭐⭐⭐ Bom</option>
<option value="2">⭐⭐ Mais ou menos</option>
<option value="1">⭐ Não gostei</option>
</select>
<button class="rosa" onclick="adicionarFilme()">Adicionar filme 🎬</button>
<div id="listaFilmes"></div>
</div>

<div class="card">
<h2>Botão da Saudade</h2><p class="sub">Quando sentires saudades, toca. O outro vai ver 🥹</p>
<div id="saudades">0 saudades</div>
<p id="ultimaSaudade" style="color:#b08a94;margin:8px 0"></p>
<button class="rosa" onclick="sentirSaudade()">Estou com saudades 🥹❤️</button>
</div>

<div class="card">
<h2>Nossos Aniversários</h2><p class="sub">Datas que celebramos juntos 🎂</p>
<div class="pessoa"><div class="nome">Mônica</div><p>04 de Fevereiro de 2005</p><div class="idade" id="idadeMonica"></div><div class="faltam" id="aniversarioMonica"></div></div>
<div class="pessoa"><div class="nome">Gamboa</div><p>17 de Agosto de 2003</p><div class="idade" id="idadeGamboa"></div><div class="faltam" id="aniversarioGamboa"></div></div>
</div>

<div class="card" id="lembrancas">
<h2>Nossas Lembranças</h2><p class="sub">O nosso álbum, só nosso 📸</p>
<p>Quem está a adicionar?</p>
<select id="autor">
<option value="Gamboa">👨 Gamboa</option>
<option value="Mônica">👩 Mônica</option>
</select>
<label class="btn rosa" for="ficheiros">➕ Adicionar fotos e vídeos</label>
<input id="ficheiros" type="file" accept="image/*,video/*" multiple>
<button class="branco" onclick="slideshow()">🎞️ Ver slideshow</button>
<p id="estado"></p>
<div id="galeria" class="galeria"></div>
<p id="vazio" style="color:#b08a94">A carregar lembranças... ❤️</p>
<p style="color:#b08a94;margin-top:12px"><small>Toca numa foto para ver grande 🖼️</small></p>
</div>

<div class="card" id="quiz">
<h2>Quiz do Casal</h2><p class="sub">Quem conhece melhor o outro? ❓</p>
<div id="quizCaixa"></div>
<p id="quizResultado" style="font-weight:600;color:#c94f7c;margin-top:12px"></p>
</div>

<div class="card" id="cartas">
<h2>Carta para Mônica</h2><p class="sub">Do teu Gamboa 💌</p>
<button class="branco" id="btnCarta" onclick="abrirCarta('carta','btnCarta')">Abre quando sentires saudades 💌</button>
<div id="carta" class="carta"><p><b>Minha Mônica,</b></p><p>Desde 19.12.2025 que tu és a primeira coisa que penso quando acordo e a última quando vou dormir.</p><p>Obrigado por seres minha namorada, minha melhor amiga e minha paz.</p><p style="text-align:right"><b>Teu Gamboa ❤️</b></p></div>
</div>

<div class="card">
<h2>Carta da Mônica</h2><p class="sub">19.12.2026, nosso 1 ano 🥹</p>
<button class="branco" id="btnCartaDela" onclick="abrirCarta('cartaDela','btnCartaDela')">Ler a carta da mor 💌</button>
<div id="cartaDela" class="carta">
<p>Que lindo, amei amei 🤩 Obrigada amor. Te amo 🥹</p>
<p>Sou muito grata por fazer parte da sua jornada. Obrigada por me permitir dividir cada momento, cada sonho, cada plano ao teu lado 🫂❤️</p>
<p>Esta data é muito especial, pois me traz a boa recordação de ter-te na my life, como meu amor, namorado, amigo, companheiro, professor, pois tenho aprendido muito ao seu lado.</p>
<p>Não somos perfeitos, disso eu e você sabemos muito bem ❣️, mas em Cristo somos aperfeiçoados, e isso é perfeito 💞</p>
<p>Que essa nossa jornada venha a ser cheia de paz, alegria e amor, sabedoria e graça. O mundo pode até não saber nem se lembrar desse dia, pois não faz parte do milagre deles. Essa data é em especial a nossa, em comemoração ao aniversário do nosso namoro.</p>
<p>Pois pelo menos sei quando eu decidi me juntar a você 😅❤️ para em todos os momentos...</p>
<p>Essa carta aberta é para ti, meu amor. Feliz nosso dia 🥰🎁🥹👩‍❤️‍👨</p>
<p style="text-align:right"><b>Para meu amor Gamboa 💑<br>Tua Mônica ❤️</b></p>
</div>
</div>

<div class="card">
<h2>Carta do Gamboa</h2><p class="sub">19.12.2026, nosso 1 ano 🥹</p>
<button class="branco" id="btnCartaMeu" onclick="abrirCarta('cartaMeu','btnCartaMeu')">Ler a carta do mor 💌</button>
<div id="cartaMeu" class="carta">
<p><b>Minha mor,</b></p>
<p>Hoje faz 1 ano que Deus me deu o maior presente da minha vida: você.</p>
<p>Obrigado por escolher ficar, por me amar nos dias bons e nos difíceis, e por fazer do teu coração a minha casa.</p>
<p>Você é meu amor, minha namorada, minha melhor amiga, minha companheira e minha paz. Contigo aprendi que não somos perfeitos, mas em Cristo somos aperfeiçoados, e isso é perfeito 💞</p>
<p>Que a nossa jornada continue cheia de paz, alegria, amor, sabedoria e graça. Esta data é nossa, é o nosso milagre.</p>
<p>Eu não quero só um ano contigo, mor. Eu quero a vida inteira.</p>
<p>Feliz nosso dia 🥰🎁🥹👩‍❤️‍👨</p>
<p style="text-align:right"><b>Te amo, minha Mônica ❤️<br>Teu Gamboa 💑</b></p>
</div>
</div>

<div class="card" id="pergunta">
<h2>Uma Pergunta</h2><p class="sub">Mônica, responde com o coração ❓</p>
<p style="font-size:18px;margin-bottom:14px">Queres continuar a ser minha namorada para sempre?</p>
<button class="rosa" onclick="sim()">SIM! ❤️</button>
<button class="branco" id="nao" onclick="fugir()">Não 😢</button>
<p id="resposta" style="font-size:20px;font-weight:600;color:#c94f7c;margin-top:12px"></p>
</div>
</section>

<footer>
<h2>Mônica &amp; Gamboa</h2>
<p>Feito com ❤️ por Gamboa<br>Para Mônica, o amor da minha vida<br>19.12.2025, para sempre<br><small>Versão 14</small></p>
</footer>

<div id="telaCheia" onclick="fecharTela()"><div id="conteudoTela"></div><button id="fechar">Fechar ✕</button></div>

<script>
const sb = supabase.createClient(
'https://kuxcuwrtbkumklzywcoi.supabase.co',
'sb_publishable_GRJqy9x48PmyAgc3dzYkAQ_QdZnvPeI'
);

if(sessionStorage.getItem('entrouMG')==='sim')senhaTela.style.display='none';
function entrar(){
 if(senha.value==='1912'){sessionStorage.setItem('entrouMG','sim');senhaTela.style.display='none';chover();}
 else erroSenha.textContent='Não é essa, mor 😅 Dica: dia e mês que começámos';
}
let promptInstalar=null;
window.addEventListener('beforeinstallprompt',function(e){e.preventDefault();promptInstalar=e;});
function instalarApp(){
 if(promptInstalar)promptInstalar.prompt();
 else alert('No Chrome, toca nos 3 pontinhos ⋮ e escolhe "Adicionar ao ecrã principal" 📱❤️');
}

const frases=["Mor, você é a minha paz em forma de pessoa ❤️","Te amo hoje mais do que ontem, Mônica 🥹","Deus caprichou quando te colocou na minha vida 🙏❤️","Teu sorriso é o meu lugar favorito 😍","Contigo, até o dia normal vira especial 💞","Você não é só minha namorada, é minha melhor amiga 🫂","1 ano contigo e eu quero a vida inteira 👩‍❤️‍👨","Mor, teu coração é a minha casa ❤️","Obrigado por escolher ficar, todos os dias 🥹","Em Cristo, o nosso amor fica mais forte 💞","Saudades de ti mesmo quando estás perto 😅❤️","Mônica, você é o meu milagre favorito ✨","Cada plano meu tem você dentro, mor 💭❤️","Te amo, te amo, te amo. Só isso mesmo 😍"];
const versiculos=['"O amor é paciente, o amor é bondoso." 1 Coríntios 13:4 🙏','"Acima de tudo, revistam-se do amor, que é o elo perfeito." Colossenses 3:14 🙏','"Dois são melhores do que um." Eclesiastes 4:9 🙏','"Eu sou do meu amado, e o meu amado é meu." Cânticos 6:3 🙏','"O cordão de três dobras não se rompe com facilidade." Eclesiastes 4:12 🙏','"Alegrem-se na esperança, sejam pacientes na tribulação." Romanos 12:12 🙏','"O amor nunca falha." 1 Coríntios 13:8 🙏','"Ponha-me como selo sobre o seu coração." Cânticos 8:6 🙏','"Sejam bondosos e compassivos uns para com os outros." Efésios 4:32 🙏','"O fruto do Espírito é amor, alegria, paz." Gálatas 5:22 🙏','"Confie no Senhor de todo o seu coração." Provérbios 3:5 🙏','"A bondade e a fidelidade te acompanharão." Salmos 23:6 🙏','"Maridos, amem suas mulheres, como Cristo amou a igreja." Efésios 5:25 🙏','"Este é o dia que o Senhor fez; alegremo-nos nele." Salmos 118:24 🙏'];
const hoje=new Date();
const diaAno=Math.floor((hoje-new Date(hoje.getFullYear(),0,0))/86400000);
fraseDia.textContent='"'+frases[diaAno%frases.length]+'"';
versiculo.textContent=versiculos[diaAno%versiculos.length];

const ideias=["Comer gelado juntos 🍦","Ver o pôr do sol 🌅","Caminhar de mãos dadas 🚶‍♀️🚶","Cozinhar juntos 🍳❤️","Ver um filme abraçados 🎬","Tirar 10 fotos novas 📸","Orar juntos 🙏","Dançar a nossa música 💃🕺","Escrever cartas um para o outro 💌","Piquenique simples 🧺","Visitar um lugar novo 📍","Contar como foi o dia, sem celular 📵❤️","Comprar um mimo um para o outro 🎁","Ver as estrelas ✨"];
function girarRoleta(){
 let voltas=0;
 const t=setInterval(function(){
   roletaResultado.textContent=ideias[Math.floor(Math.random()*ideias.length)];
   if(++voltas>14){clearInterval(t);chover();}
 },90);
}
const verdades=["Qual foi o momento em que soubeste que me amavas? 🥹","O que mais admiras em mim? 😍","Qual é a tua memória favorita nossa? 📸","O que te faz sentir mais amado(a) por mim? ❤️","Qual é o teu maior sonho para nós dois? 💭","Quando sentiste mais saudades minhas? 🥹","O que aprendeste comigo neste 1 ano? 🙏","Se pudesses reviver 1 dia nosso, qual seria? ✨"];
const desafios=["Manda um áudio a dizer te amo 🎙️❤️","Escreve 3 coisas que amas no outro 💌","Dá um abraço de 20 segundos 🤗","Tira uma selfie engraçada e manda 📸😅","Canta um pedaço da nossa música 🎵","Faz um elogio bem bonito agora 😍","Ora pelo outro em voz alta 🙏","Desenha um coração e manda foto ❤️✏️"];
function jogar(tipo){
 const lista=tipo==='verdade'?verdades:desafios;
 jogoResultado.textContent=lista[Math.floor(Math.random()*lista.length)];
 chover();
}
const desafios30=["Dizer te amo logo ao acordar ❤️","Mandar uma foto antiga vossa 📸","Elogiar o sorriso do outro 😍","Orar juntos 🙏","Escrever um recado no mural 💌","Mandar abraço no site 🤗","Contar uma memória boa ✨","Ouvir a nossa música 🎵","Agradecer por 1 coisa 🙏","Tirar selfie juntos 📸","Dizer o que admiras no outro 💞","Planear um encontro 📅","Mandar áudio de bom dia 🎙️","Ver o pôr do sol 🌅","Cozinhar ou comer juntos 🍽️","Escrever na gratidão 🙏","Curtir 3 fotos ❤️","Contar um sonho 💭","Fazer o quiz juntos ❓","Girar a roleta 🎡","Mandar beijo no site 💋","Ler um versículo juntos 📖","Recordar o 19.12.2025 🥹","Fazer um mimo 🎁","Caminhar juntos 🚶","Escrever carta curta 💌","Ver um filme 🎬","Dizer obrigado por ficar ❤️","Adicionar uma lembrança 📸","Celebrar vocês dois 🎉"];
desafioHoje.textContent='Hoje: '+desafios30[diaAno%30];

setInterval(function(){
 const c=document.createElement('div');c.className='coracao';c.textContent='❤️';
 c.style.left=Math.random()*96+'vw';c.style.fontSize=(12+Math.random()*18)+'px';
 c.style.animationDuration=(7+Math.random()*6)+'s';
 document.body.appendChild(c);setTimeout(()=>c.remove(),13000);
},1100);

const inicio=new Date(2025,11,19);
let encontroData=null,encontroNome='';
function atualizar(){
 const a=new Date();let anos=a.getFullYear()-inicio.getFullYear(),meses=a.getMonth()-inicio.getMonth(),dias=a.getDate()-inicio.getDate();
 if(dias<0){meses--;dias+=new Date(a.getFullYear(),a.getMonth(),0).getDate()}
 if(meses<0){anos--;meses+=12}
 contador.innerHTML=anos+(anos==1?" ano":" anos")+"<br>"+meses+(meses==1?" mês":" meses")+" e "+dias+(dias==1?" dia":" dias");
 const total=Math.floor((a-inicio)/86400000);
 totalDias.innerHTML="❤️ "+total+" dias juntos no total<br>"+a.getHours()+"h : "+a.getMinutes()+"m : "+a.getSeconds()+"s";
 stDias.textContent=total;
 let prox=new Date(a.getFullYear(),11,19);
 if(a>new Date(a.getFullYear(),11,19,23,59))prox=new Date(a.getFullYear()+1,11,19);
 const faltam=Math.ceil((prox-new Date(a.getFullYear(),a.getMonth(),a.getDate()))/86400000);
 const proxAnos=prox.getFullYear()-2025;
 proxAno.innerHTML=faltam===0?"🎉 Hoje fazemos "+proxAnos+(proxAnos==1?" ano":" anos")+"!":"🎉 Faltam "+faltam+" dias para "+proxAnos+(proxAnos==1?" ano":" anos")+" juntos";
 if(a.getDate()===19&&a.getMonth()===11&&anos>=1){mensagemAno.style.display='block';mensagemAno.innerHTML="🎉 Feliz "+anos+(anos==1?" ano":" anos")+" juntos, Mônica! ❤️"}
 if(encontroData){
   const diff=encontroData-a;
   if(diff<=0)encontroContagem.innerHTML='🎉 É hoje: '+encontroNome+' ❤️';
   else{
     const d=Math.floor(diff/86400000),h=Math.floor(diff/3600000)%24,m=Math.floor(diff/60000)%60,s=Math.floor(diff/1000)%60;
     encontroContagem.innerHTML=encontroNome+'<br>❤️ '+d+' dias, '+h+'h '+m+'m '+s+'s';
   }
 }
}
setInterval(atualizar,1000);atualizar();

function aniversario(nome,nasc,idI,idC){
 const h=new Date();h.setHours(0,0,0,0);
 let idade=h.getFullYear()-nasc.getFullYear();
 let prox=new Date(h.getFullYear(),nasc.getMonth(),nasc.getDate());
 if(h>prox)prox=new Date(h.getFullYear()+1,nasc.getMonth(),nasc.getDate());else if(h<prox)idade--;
 const faltam=Math.round((prox-h)/86400000);
 document.getElementById(idI).innerHTML=idade+" anos";
 document.getElementById(idC).innerHTML=faltam===0?"🎉 Hoje é aniversário de "+nome+"! ❤️":"Faltam "+faltam+" dias para fazer "+(idade+1)+" anos 🎂";
}
aniversario("Mônica",new Date(2005,1,4),"idadeMonica","aniversarioMonica");
aniversario("Gamboa",new Date(2003,7,17),"idadeGamboa","aniversarioGamboa");

function comprimir(ficheiro){
 return new Promise(function(resolve){
   if(!ficheiro.type.startsWith('image'))return resolve(ficheiro);
   const img=new Image();
   img.onload=function(){
     const escala=Math.min(1,1280/Math.max(img.width,img.height));
     const canvas=document.createElement('canvas');
     canvas.width=img.width*escala;canvas.height=img.height*escala;
     canvas.getContext('2d').drawImage(img,0,0,canvas.width,canvas.height);
     canvas.toBlob(function(blob){
       resolve(blob?new File([blob],'foto.jpg',{type:'image/jpeg'}):ficheiro);
     },'image/jpeg',0.82);
   };
   img.onerror=function(){resolve(ficheiro)};
   img.src=URL.createObjectURL(ficheiro);
 });
}
async function enviar(ficheiroOriginal,tipo,autorNome){
 const ficheiro=await comprimir(ficheiroOriginal);
 const ext=(ficheiro.name.split('.').pop()||'jpg').toLowerCase();
 const caminho=Date.now()+'-'+Math.random().toString(36).slice(2)+'.'+ext;
 const up=await sb.storage.from('lembrancas').upload(caminho,ficheiro);
 if(up.error)throw up.error;
 const url=sb.storage.from('lembrancas').getPublicUrl(caminho).data.publicUrl;
 const ins=await sb.from('lembrancas').insert({url:url,caminho:caminho,tipo:tipo,legenda:'',autor:autorNome||autor.value}).select().single();
 if(ins.error)throw ins.error;
 return ins.data;
}
async function inserir(tipo,legenda,autorNome){
 const r=await sb.from('lembrancas').insert({url:'',caminho:'',tipo:tipo,legenda:legenda,autor:autorNome});
 if(r.error)throw r.error;
}

fotoCapa.onchange=async function(){
 const f=this.files[0];if(!f)return;
 estado.textContent='A guardar foto de capa... ❤️';
 try{const item=await enviar(f,'capa');capa.src=item.url;estado.textContent='Foto de capa guardada ❤️';}
 catch(e){alert('Erro: '+e.message)} this.value='';
};
ficheiroMusica.onchange=async function(){
 const f=this.files[0];if(!f)return;
 estadoMusica.textContent='A guardar música... 🎵';
 try{await enviar(f,'musica');estadoMusica.textContent='Música guardada na playlist 🎶❤️';carregar();}
 catch(e){alert('Erro: '+e.message)} this.value='';
};

let gravador=null,pedacos=[];
async function gravarVoz(){
 if(gravador&&gravador.state==='recording'){gravador.stop();return;}
 try{
   const stream=await navigator.mediaDevices.getUserMedia({audio:true});
   gravador=new MediaRecorder(stream);pedacos=[];
   gravador.ondataavailable=function(e){pedacos.push(e.data)};
   gravador.onstop=async function(){
     stream.getTracks().forEach(function(t){t.stop()});
     btnVoz.textContent='🎙️ Gravar recado de voz';
     estadoVoz.textContent='A guardar a tua voz... ❤️';
     try{
       const blob=new Blob(pedacos,{type:pedacos[0]?pedacos[0].type:'audio/webm'});
       const ext=blob.type.includes('mp4')?'m4a':'webm';
       await enviar(new File([blob],'voz.'+ext,{type:blob.type}),'voz',autorRecado.value);
       estadoVoz.textContent='Recado de voz guardado 🎙️❤️';carregar();
     }catch(e){alert('Erro: '+e.message);estadoVoz.textContent='';}
   };
   gravador.start();
   btnVoz.textContent='⏹️ Parar e enviar';
   estadoVoz.textContent='A gravar... fala, mor 🎙️';
 }catch(e){alert('Permite o microfone para gravar 🎙️');}
}

async function marcarHumor(humor){
 try{await inserir('humor',humor,autorHumor.value);carregar();chover();}
 catch(e){alert('Erro: '+e.message)}
}
async function marcarEncontro(){
 if(!dataEncontro.value){alert('Escolhe a data do encontro 📅');return}
 try{
   await inserir('encontro',(nomeEncontro.value.trim()||'Nosso encontro ❤️')+'|'+dataEncontro.value,autor.value);
   nomeEncontro.value='';carregar();
 }catch(e){alert('Erro: '+e.message)}
}
async function enviarRecado(){
 if(!textoRecado.value.trim()){alert('Escreve o recado primeiro, mor ❤️');return}
 try{await inserir('recado',textoRecado.value.trim(),autorRecado.value);textoRecado.value='';carregar();}
 catch(e){alert('Erro: '+e.message)}
}
async function enviarGratidao(){
 if(!textoGratidao.value.trim())return;
 try{await inserir('gratidao',textoGratidao.value.trim(),autorRecado.value);textoGratidao.value='';carregar();}
 catch(e){alert('Erro: '+e.message)}
}
async function enviarCapsula(){
 if(!textoCapsula.value.trim())return;
 if(!confirm('Guardar na cápsula? Só abre em 19.12.2027 🔐'))return;
 try{await inserir('capsula',textoCapsula.value.trim(),autorRecado.value);textoCapsula.value='';carregar();alert('Guardado na cápsula 📦❤️ Até 2027, mor!');}
 catch(e){alert('Erro: '+e.message)}
}
async function adicionarSonho(){
 if(!novoSonho.value.trim())return;
 try{await inserir('sonho',novoSonho.value.trim(),autor.value);novoSonho.value='';carregar();}
 catch(e){alert('Erro: '+e.message)}
}
async function adicionarLugar(){
 if(!novoLugar.value.trim())return;
 try{await inserir('lugar',novoLugar.value.trim(),autor.value);novoLugar.value='';carregar();}
 catch(e){alert('Erro: '+e.message)}
}
async function adicionarFilme(){
 if(!novoFilme.value.trim())return;
 try{await inserir('filme',novoFilme.value.trim()+'|'+estrelasFilme.value,autor.value);novoFilme.value='';carregar();}
 catch(e){alert('Erro: '+e.message)}
}

let totalSaudades=0,nAbraços=0,nBeijos=0;
function mostrarSaudades(){
 saudades.textContent=totalSaudades+(totalSaudades==1?' saudade':' saudades')+' 🥹';
 stSaudades.textContent=totalSaudades;
}
async function sentirSaudade(){
 try{await inserir('saudade','',autor.value);}catch(e){alert('Erro: '+e.message);return}
 totalSaudades++;mostrarSaudades();
 ultimaSaudade.textContent='Última: '+autor.value+' sentiu saudades agora ❤️';chover();
}
async function mandarCarinho(tipo){
 try{await inserir(tipo,'',autor.value);}catch(e){alert('Erro: '+e.message);return}
 if(tipo==='abraco'){nAbraços++;document.getElementById('totalAbraços').textContent=nAbraços;}
 else{nBeijos++;document.getElementById('totalBeijos').textContent=nBeijos;}
 chover();
}

let fotosSlides=[],slideTimer=null;
function abrirTela(item){
 conteudoTela.innerHTML=item.tipo.startsWith('video')
  ?`<video src="${item.url}" controls autoplay playsinline></video>`
  :`<img src="${item.url}">`;
 telaCheia.style.display='flex';
}
function fecharTela(){telaCheia.style.display='none';conteudoTela.innerHTML='';clearInterval(slideTimer)}
function slideshow(){
 if(!fotosSlides.length){alert('Ainda não há fotos para o slideshow 📸');return}
 let i=0;abrirTela(fotosSlides[0]);
 slideTimer=setInterval(function(){i=(i+1)%fotosSlides.length;abrirTela(fotosSlides[i])},3000);
}

let curtidas={};
function mostrar(item){
 const div=document.createElement('div');div.className='item';
 const data=new Date(item.created_at).toLocaleDateString('pt-PT');
 div.innerHTML=(item.tipo.startsWith('video')
  ?`<video src="${item.url}" playsinline preload="metadata"></video>`
  :`<img src="${item.url}" loading="lazy">`)+
  `<input placeholder="Legenda... ❤️" value="${(item.legenda||'').replace(/"/g,'&quot;')}">
   <small>Adicionado por ${item.autor||''} ❤️<br>${data}</small>
   <button class="curtir">❤️ ${curtidas[item.id]||0}</button>
   <button class="apagar">Apagar</button>`;
 div.querySelector('img,video').onclick=function(){abrirTela(item)};
 div.querySelector('input').onchange=async function(){
   await sb.from('lembrancas').update({legenda:this.value}).eq('id',item.id);
 };
 div.querySelector('.curtir').onclick=async function(){
   curtidas[item.id]=(curtidas[item.id]||0)+1;
   this.textContent='❤️ '+curtidas[item.id];chover();
   await inserir('curtida',String(item.id),autor.value);
 };
 div.querySelector('.apagar').onclick=async function(){
   if(!confirm('Apagar esta lembrança?'))return;
   await sb.storage.from('lembrancas').remove([item.caminho]);
   await sb.from('lembrancas').delete().eq('id',item.id);
   div.remove();verificar();
 };
 galeria.appendChild(div);
}
function verificar(){
 vazio.style.display=galeria.children.length?'none':'block';
 if(!galeria.children.length)vazio.innerHTML='Ainda não há nada aqui.<br>Adiciona a vossa primeira foto 😍';
 stFotos.textContent=galeria.children.length;
}
function caixaTexto(lista,item,emoji){
 const d=document.createElement('div');d.className='recado';
 d.innerHTML='<b>'+item.autor+' '+emoji+'</b><br>'+item.legenda.replace(/</g,'&lt;')+
  '<br><small>'+new Date(item.created_at).toLocaleDateString('pt-PT')+'</small>';
 lista.appendChild(d);
}

async function carregar(){
 const r=await sb.from('lembrancas').select('*').order('created_at',{ascending:false});
 if(r.error){vazio.textContent='Erro ao carregar: '+r.error.message;return}
 galeria.innerHTML='';listaRecados.innerHTML='';listaGratidao.innerHTML='';listaVoz.innerHTML='';
 listaSonhos.innerHTML='';listaLugares.innerHTML='';listaMusicas.innerHTML='';listaCapsula.innerHTML='';
 listaFilmes.innerHTML='';listaHumor.innerHTML='';listaDesafios.innerHTML='';
 totalSaudades=0;nAbraços=0;nBeijos=0;curtidas={};fotosSlides=[];
 let ultima=null,nCapsulas=0,pontos=0;
 const capsulaAberta=new Date()>=new Date(2027,11,19);
 const humoresFeitos={},desafiosFeitos=new Set();
 encontroData=null;
 r.data.forEach(function(item){
   if(item.tipo==='curtida')curtidas[item.legenda]=(curtidas[item.legenda]||0)+1;
   if(item.tipo==='desafio')desafiosFeitos.add(item.legenda);
 });
 r.data.forEach(function(item){
   if(item.tipo==='capa'){if(!capa.src)capa.src=item.url;}
   else if(item.tipo==='musica'){
     const a=document.createElement('audio');a.controls=true;a.src=item.url;listaMusicas.appendChild(a);pontos+=15;
   }
   else if(item.tipo==='voz'){
     const d=document.createElement('div');d.className='recado';
     d.innerHTML='<b>'+item.autor+' 🎙️</b><br><small>'+new Date(item.created_at).toLocaleDateString('pt-PT')+'</small>';
     const a=document.createElement('audio');a.controls=true;a.src=item.url;d.appendChild(a);
     listaVoz.appendChild(d);pontos+=20;
   }
   else if(item.tipo==='humor'){
     if(!humoresFeitos[item.autor]){humoresFeitos[item.autor]=item;caixaTexto(listaHumor,item,'');}
     pontos+=5;
   }
   else if(item.tipo==='encontro'){
     const partes=item.legenda.split('|');
     const data=new Date(partes[1]);
     if(!encontroData&&data>new Date()){encontroData=data;encontroNome=partes[0];}
   }
   else if(item.tipo==='saudade'){totalSaudades++;if(!ultima)ultima=item;pontos+=5;}
   else if(item.tipo==='abraco'){nAbraços++;pontos+=2;}
   else if(item.tipo==='beijo'){nBeijos++;pontos+=2;}
   else if(item.tipo==='recado'){caixaTexto(listaRecados,item,'❤️');pontos+=10;}
   else if(item.tipo==='gratidao'){caixaTexto(listaGratidao,item,'🙏');pontos+=10;}
   else if(item.tipo==='capsula'){nCapsulas++;pontos+=25;if(capsulaAberta)caixaTexto(listaCapsula,item,'📦');}
   else if(item.tipo==='filme'){
     const partes=item.legenda.split('|');
     const d=document.createElement('div');d.className='sonho';
     d.innerHTML='<span>🎬 '+partes[0].replace(/</g,'&lt;')+'<br>'+'⭐'.repeat(Number(partes[1]||5))+'</span><button class="branco">🗑️</button>';
     d.querySelector('button').onclick=async function(){await sb.from('lembrancas').delete().eq('id',item.id);carregar();};
     listaFilmes.appendChild(d);pontos+=10;
   }
   else if(item.tipo==='lugar'){
     const d=document.createElement('div');d.className='sonho';
     d.innerHTML='<span>📍 '+item.legenda.replace(/</g,'&lt;')+'</span><button class="branco">🗑️</button>';
     d.querySelector('button').onclick=async function(){await sb.from('lembrancas').delete().eq('id',item.id);carregar();};
     listaLugares.appendChild(d);pontos+=10;
   }
   else if(item.tipo==='sonho'||item.tipo==='sonho_feito'){
     const d=document.createElement('div');d.className='sonho';
     d.innerHTML='<button class="branco">'+(item.tipo==='sonho_feito'?'✅':'⬜')+'</button>'+
      '<span class="'+(item.tipo==='sonho_feito'?'feito':'')+'">'+item.legenda.replace(/</g,'&lt;')+'</span>'+
      '<button class="branco">🗑️</button>';
     const botoes=d.querySelectorAll('button');
     botoes[0].onclick=async function(){
       await sb.from('lembrancas').update({tipo:item.tipo==='sonho'?'sonho_feito':'sonho'}).eq('id',item.id);carregar();
     };
     botoes[1].onclick=async function(){await sb.from('lembrancas').delete().eq('id',item.id);carregar();};
     listaSonhos.appendChild(d);pontos+=10;
   }
   else if(item.tipo!=='curtida'&&item.tipo!=='desafio'){
     mostrar(item);pontos+=20;
     if(item.tipo.startsWith('image'))fotosSlides.push(item);
   }
 });
 desafios30.forEach(function(texto,i){
   const feito=desafiosFeitos.has(String(i));
   if(feito)pontos+=15;
   const d=document.createElement('div');d.className='sonho';
   d.innerHTML='<button class="branco">'+(feito?'✅':'⬜')+'</button><span class="'+(feito?'feito':'')+'">Dia '+(i+1)+': '+texto+'</span>';
   d.querySelector('button').onclick=async function(){
     if(feito)return;
     await inserir('desafio',String(i),autor.value);carregar();chover();
   };
   listaDesafios.appendChild(d);
 });
 const nivel=Math.floor(pontos/200)+1;
 nivelTexto.textContent='Nível '+nivel+' '+(nivel>=10?'👑 Casal Lendário':nivel>=7?'💎 Casal Diamante':nivel>=5?'🥇 Casal Ouro':nivel>=3?'🥈 Casal Prata':'🥉 Casal Bronze');
 barraNivel.style.width=((pontos%200)/2)+'%';
 pontosTexto.textContent=pontos+' pontos ❤️ Faltam '+(200-(pontos%200))+' para o nível '+(nivel+1);
 if(fotosSlides.length){
   const foto=fotosSlides[diaAno%fotosSlides.length];
   destaque.src=foto.url;destaque.style.display='block';
   destaqueLegenda.textContent=(foto.legenda||'Nossa lembrança ❤️')+' · por '+(foto.autor||'');
 }else destaqueLegenda.textContent='Adiciona fotos e uma aparece aqui todos os dias 🌟';
 capsulaInfo.textContent=capsulaAberta
   ?'A cápsula abriu! 🎉 '+nCapsulas+' cartas para ler'
   :nCapsulas+(nCapsulas==1?' carta guardada':' cartas guardadas')+' 🔐 Ninguém lê até 19.12.2027';
 if(!encontroData)encontroContagem.textContent='Ainda sem encontro marcado';
 if(!listaMusicas.children.length)listaMusicas.innerHTML='<p style="color:#b08a94">Ainda sem músicas. Adiciona a primeira 🎵</p>';
 if(!listaHumor.children.length)listaHumor.innerHTML='<p style="color:#b08a94;margin-top:12px">Marca o teu humor de hoje 😊</p>';
 if(!listaRecados.children.length&&!listaVoz.children.length)listaRecados.innerHTML='<p style="color:#b08a94">Ainda sem recados. Escreve o primeiro 💌</p>';
 if(!listaGratidao.children.length)listaGratidao.innerHTML='<p style="color:#b08a94">Escreve a primeira gratidão 🙏</p>';
 if(!listaSonhos.children.length)listaSonhos.innerHTML='<p style="color:#b08a94">Adiciona o vosso primeiro sonho ✨</p>';
 if(!listaLugares.children.length)listaLugares.innerHTML='<p style="color:#b08a94">Adiciona o vosso primeiro lugar 📍</p>';
 if(!listaFilmes.children.length)listaFilmes.innerHTML='<p style="color:#b08a94">Adiciona o primeiro filme 🎬</p>';
 mostrarSaudades();
 document.getElementById('totalAbraços').textContent=nAbraços;
 document.getElementById('totalBeijos').textContent=nBeijos;
 if(ultima)ultimaSaudade.textContent='Última: '+ultima.autor+' em '+new Date(ultima.created_at).toLocaleDateString('pt-PT')+' ❤️';
 verificar();atualizar();
}
carregar();
setInterval(carregar,20000);
try{
 sb.channel('tempo-real')
  .on('postgres_changes',{event:'*',schema:'public',table:'lembrancas'},function(){carregar();})
  .subscribe();
}catch(e){}

ficheiros.onchange=async function(){
 for(const f of this.files){
   estado.textContent='A enviar '+f.name+'... espera ❤️';
   try{await enviar(f,f.type);estado.textContent='Guardado para os dois ❤️';}
   catch(e){alert('Não guardou: '+e.message);estado.textContent='';}
 }
 this.value='';carregar();
};

const quiz=[
{q:'Quando começámos a namorar? 👩‍❤️‍👨',o:['19.12.2025','14.02.2025','01.01.2026'],c:0},
{q:'Aniversário da Mônica? 🎂',o:['17.08','04.02','19.12'],c:1},
{q:'Aniversário do Gamboa? 🎂',o:['04.02','25.12','17.08'],c:2},
{q:'Como o Gamboa chama a Mônica? 😍',o:['Mor','Princesa','Amiga'],c:0},
{q:'O nosso amor é aperfeiçoado em quem? 🙏',o:['Na sorte','Em Cristo','No destino'],c:1}
];
let quizAtual=0,quizPontos=0;
function mostrarQuiz(){
 if(quizAtual>=quiz.length){
   quizCaixa.innerHTML='';
   quizResultado.innerHTML='Fizeste '+quizPontos+' de '+quiz.length+' ❤️'+(quizPontos===quiz.length?'<br>Perfeito, mor! Conheces-nos de cor 😍':'<br>Tenta outra vez, mor 😅');
   if(quizPontos===quiz.length)chover();
   return;
 }
 const item=quiz[quizAtual];
 quizCaixa.innerHTML='<p style="font-size:18px;margin-bottom:10px"><b>'+(quizAtual+1)+'. '+item.q+'</b></p>';
 item.o.forEach(function(opcao,i){
   const b=document.createElement('button');b.className='opcao';b.textContent=opcao;
   b.onclick=function(){if(i===item.c)quizPontos++;quizAtual++;mostrarQuiz();};
   quizCaixa.appendChild(b);
 });
}
mostrarQuiz();

function abrirCarta(id,btn){document.getElementById(id).style.display='block';document.getElementById(btn).style.display='none'}
function sim(){resposta.innerHTML='Eu sabia, Mônica! ❤️❤️❤️<br>Te amo para sempre!';chover()}
function fugir(){nao.style.position='relative';nao.style.left=(Math.random()*120-60)+'px';nao.textContent='Não 😢 tenta outra vez'}
function chover(){for(let i=0;i<30;i++){let c=document.createElement('div');c.textContent='❤️';c.style.cssText='position:fixed;top:-30px;z-index:99;font-size:30px;left:'+Math.random()*100+'vw';document.body.appendChild(c);let y=-30,t=setInterval(()=>{y+=5;c.style.top=y+'px';if(y>innerHeight){clearInterval(t);c.remove()}},30)}}
</script>
</body>
</html>
