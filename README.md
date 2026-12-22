<!DOCTYPE html>
<html lang="pt">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#8e244d">
<title>Mônica & Gamboa ❤️</title>
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@600;800&family=Poppins:wght@300;400;600&display=swap" rel="stylesheet">
<style>
*{box-sizing:border-box;margin:0;padding:0}html{scroll-behavior:smooth}
body{font-family:Poppins,sans-serif;background:#fdf7f4;color:#3d2c2e;text-align:center;overflow-x:hidden}
body.escuro{background:#1a0f14;color:#f3e2e8}body.escuro .card{background:#2a1820;box-shadow:none}
body.escuro .pessoa,body.escuro .item,body.escuro .stat{background:#38202b;border-color:#4a2b38}
body.escuro nav{background:#2a1820ee}body.escuro select,body.escuro input,body.escuro textarea{background:#38202b;color:#fff;border-color:#4a2b38}
h1,h2{font-family:'Playfair Display',serif}
nav{position:sticky;top:0;z-index:50;background:#ffffffee;backdrop-filter:blur(8px);padding:12px 8px;box-shadow:0 2px 14px #0001}
nav b{font-family:'Playfair Display',serif;color:#c94f7c;font-size:19px}
nav a{color:#c94f7c;text-decoration:none;font-size:12px;margin:0 6px;font-weight:600}
#tema,#instalar{width:auto;display:inline-block;padding:6px 14px;font-size:13px;margin:6px 3px 0}
.hero{background:linear-gradient(160deg,#5c1230,#8e244d 55%,#c94f7c);color:#fff;padding:42px 18px 52px;border-radius:0 0 44px 44px;position:relative;z-index:2}
.hero small{letter-spacing:4px;text-transform:uppercase;color:#f6c9d8;font-size:12px}
#capa{width:76vw;max-width:270px;height:340px;object-fit:cover;object-position:center top;border-radius:150px 150px 24px 24px;border:4px solid #e9c46a;box-shadow:0 18px 40px #0006;background:#e8b4c4;margin-top:18px}
.hero h1{font-size:44px;margin:18px 0 6px}.hero p{color:#ffe3ec;line-height:1.7;font-weight:300}
.linha{width:64px;height:3px;background:#e9c46a;border-radius:3px;margin:16px auto}
section{max-width:720px;margin:0 auto;padding:8px 14px}
.card{background:#fff;margin:18px 0;padding:28px 20px;border-radius:28px;box-shadow:0 10px 30px #8e244d14;position:relative;z-index:2}
.card h2{color:#c94f7c;font-size:28px;margin-bottom:8px}.sub{color:#b08a94;font-size:14px;margin-bottom:16px}
#fraseDia,#versiculo{font-family:'Playfair Display',serif;font-size:21px;line-height:1.6;color:#c94f7c;font-style:italic}
#contador{font-family:'Playfair Display',serif;font-size:34px;font-weight:800;color:#c94f7c;line-height:1.35}
#totalDias,#proxAno,#encontroContagem{color:#b08a94;margin-top:10px;line-height:1.7}
#encontroContagem{font-size:20px;font-weight:600;color:#c94f7c}
#mensagemAno{display:none;background:linear-gradient(135deg,#8e244d,#c94f7c);color:#fff;padding:18px;border-radius:20px;font-weight:600;margin-bottom:16px}
.stats{display:grid;grid-template-columns:1fr 1fr 1fr;gap:10px;margin-top:18px}
.stat{background:#fdf0f3;border-radius:18px;padding:14px 4px}.stat b{display:block;font-size:22px;color:#c94f7c}.stat span{font-size:12px;color:#b08a94}
button,.btn{display:block;border:0;border-radius:999px;padding:16px 20px;font-size:16px;font-weight:600;cursor:pointer;margin:10px 0;width:100%;font-family:Poppins,sans-serif;text-decoration:none}
button:active{transform:scale(.98)}
.rosa{background:linear-gradient(135deg,#8e244d,#c94f7c);color:#fff;box-shadow:0 8px 20px #8e244d44}
.branco{background:#fdf0f3;color:#8e244d}
.pequeno{background:#ffffff22;color:#fff;width:auto;display:inline-block;padding:10px 20px;font-size:13px;border:1px solid #ffffff66}
input[type=file]{position:absolute;opacity:0;width:1px;height:1px}
input[type=text],input[type=number],input[type=date],input[type=datetime-local],textarea{width:100%;padding:15px;border-radius:16px;border:2px solid #f3d7df;font-size:16px;margin:8px 0;font-family:Poppins,sans-serif;background:#fdf7f4}
textarea{height:90px;resize:none}
select{width:100%;padding:15px;border-radius:16px;border:2px solid #f3d7df;font-size:16px;margin:8px 0;background:#fdf7f4;font-family:Poppins,sans-serif}
.pessoa{background:#fdf7f4;border:1px solid #f3d7df;border-radius:20px;padding:20px;margin:12px 0}
.nome{font-family:'Playfair Display',serif;font-size:24px;color:#c94f7c}.idade{font-weight:600;font-size:18px;margin-top:6px}.faltam{color:#b08a94;margin-top:4px;font-size:14px}
.tempo{text-align:left;margin:8px 0 0 8px;border-left:3px solid #f3d7df;padding-left:22px}
.evento{position:relative;padding:12px 0}.evento:before{content:'❤️';position:absolute;left:-36px;top:12px;font-size:15px}
.evento b{color:#c94f7c}.evento p{color:#b08a94;font-size:14px}
.galeria{display:grid;grid-template-columns:1fr 1fr;gap:12px}
.item{background:#fdf7f4;border:1px solid #f3d7df;border-radius:20px;overflow:hidden;padding-bottom:12px}
.item img,.item video{width:100%;height:210px;object-fit:cover;display:block;background:#000;cursor:pointer}
.item input{width:92%;border:0;border-radius:12px;padding:10px;margin-top:10px;text-align:center;font-family:Poppins,sans-serif}
.item small{color:#b08a94;display:block;margin-top:8px;line-height:1.6}
.curtir{background:#fff;color:#c94f7c;width:auto;display:inline-block;margin:10px 3px 0;padding:8px 18px;font-size:15px;border:2px solid #f3d7df}
.apagar{background:#3d2c2e;color:#fff;padding:8px 18px;width:auto;margin:8px auto 0;font-size:13px}
.carta{display:none;text-align:left;background:#fffaf0;color:#3d2c2e;border:1px solid #f0e2c4;padding:22px;border-radius:20px;line-height:1.8}.carta p{margin-bottom:12px}
.recado{text-align:left;background:#fdf0f3;border-radius:18px;padding:14px 16px;margin:10px 0;line-height:1.6}
body.escuro .recado,body.escuro .sonho{background:#38202b}.recado b{color:#c94f7c}.recado small{color:#b08a94}
.sonho{display:flex;align-items:center;gap:10px;text-align:left;background:#fdf0f3;border-radius:16px;padding:14px;margin:10px 0}
.sonho span{flex:1}.sonho .feito{text-decoration:line-through;opacity:.6}.sonho button{width:auto;padding:6px 12px;margin:0;font-size:14px}
.opcao{background:#fdf0f3;color:#8e244d}#estado{color:#c94f7c;font-weight:600}
#saudades{font-family:'Playfair Display',serif;font-size:34px;font-weight:800;color:#c94f7c}
#destaque,#surpresaImg,#desenhoGuardado{width:100%;max-height:420px;object-fit:cover;border-radius:22px;display:none}
#roletaResultado,#jogoResultado{font-family:'Playfair Display',serif;font-size:23px;color:#c94f7c;min-height:66px;line-height:1.5}
.dois{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.humores{display:grid;grid-template-columns:repeat(3,1fr);gap:8px}.humores button{padding:14px 4px;font-size:24px;margin:0}
.barra{background:#fdf0f3;border-radius:999px;height:20px;overflow:hidden;margin:14px 0}
#barraNivel,#barraCompat{background:linear-gradient(90deg,#8e244d,#e9c46a);height:100%;width:0%;transition:.6s}
#nivelTexto,#compatTexto,#foguinho{font-family:'Playfair Display',serif;font-size:26px;color:#c94f7c;font-weight:800}
audio{width:100%;margin-top:10px}
.coracao{position:fixed;bottom:-40px;z-index:1;opacity:.4;animation:subir linear forwards;pointer-events:none}
@keyframes subir{to{transform:translateY(-110vh) rotate(40deg)}}
#telaCheia{display:none;position:fixed;inset:0;background:#1a0a10ee;z-index:99;align-items:center;justify-content:center;flex-direction:column}
#telaCheia img,#telaCheia video{max-width:96vw;max-height:82vh;border-radius:18px}
#fechar{width:auto;background:#fff;color:#8e244d;padding:10px 26px}
#senhaTela{position:fixed;inset:0;z-index:200;background:linear-gradient(160deg,#5c1230,#c94f7c);color:#fff;display:flex;flex-direction:column;align-items:center;justify-content:center;padding:24px}
#senhaTela h1{font-size:40px;margin-bottom:10px}#senhaTela input{width:220px;text-align:center;font-size:26px;letter-spacing:8px}
#senhaTela button{width:220px;background:#fff;color:#8e244d}#senhaTela select{width:220px}
footer{background:#5c1230;color:#f6c9d8;padding:38px 18px;margin-top:26px;border-radius:44px 44px 0 0;position:relative;z-index:2;line-height:1.9}footer h2{color:#fff}
.cal{display:grid;grid-template-columns:repeat(7,1fr);gap:6px}.cal div{padding:10px 0;border-radius:12px;background:#fdf0f3;font-size:14px}.cal .marcado{background:#c94f7c;color:#fff;font-weight:700}.cal .hoje{outline:3px solid #e9c46a}
.grade{display:grid;grid-template-columns:repeat(3,1fr);gap:8px}.grade button{margin:0;padding:22px 4px;font-size:26px}
.memoria{display:grid;grid-template-columns:repeat(4,1fr);gap:8px}.memoria button{margin:0;height:80px;padding:0;overflow:hidden;background:#c94f7c;color:#fff;font-size:28px}.memoria img{width:100%;height:100%;object-fit:cover}
#puzzle{display:grid;grid-template-columns:repeat(3,1fr);gap:3px}.puzzlePeca{height:100px;background-size:300% 300%;border-radius:8px;cursor:pointer}
canvas#quadro{width:100%;height:300px;background:#fff;border:2px solid #f3d7df;border-radius:20px;touch-action:none}
</style>
</head>
<body>
<div id="senhaTela">
<div style="font-size:54px">🔐❤️</div><h1>Mônica &amp; Gamboa</h1>
<p>Site só nosso. Quem és tu?</p>
<select id="quemSou"><option value="Gamboa">👨 Gamboa</option><option value="Mônica">👩 Mônica</option></select>
<p>Qual é a nossa data?</p>
<input id="senha" type="text" inputmode="numeric" maxlength="4" placeholder="••••">
<button onclick="entrar()">Entrar ❤️</button><p id="erroSenha"></p>
</div>

<nav><b>M &amp; G ❤️</b><br>
<a href="#inicio">Início</a><a href="#recados">Recados</a><a href="#lembrancas">Lembranças</a><a href="#cartas">Cartas</a><a href="#quiz">Quiz</a><br>
<button id="tema" class="branco" onclick="document.body.classList.toggle('escuro');registarAcao('Mudou o tema 🌙')">🌙 Modo escuro</button>
<button id="instalar" class="branco" onclick="instalarApp()">📱 Instalar app</button>
</nav>

<div class="hero" id="inicio">
<small>Our Love Story</small><br><img id="capa" alt="Mônica e Gamboa"><br>
<label class="btn pequeno" for="fotoCapa">📷 Trocar nossa foto</label>
<input id="fotoCapa" type="file" accept="image/*">
<h1>Mônica &amp; Gamboa</h1><div class="linha"></div>
<p>Me and my girlfriend ❤️<br>Desde 19 de Dezembro de 2025</p>
</div>

<section>
<div class="card"><h2>Hoje Vocês Estão</h2><p class="sub">Compatibilidade do dia 💘</p>
<div id="compatTexto"></div><div class="barra"><div id="barraCompat"></div></div><p id="compatFrase" style="color:#b08a94"></p>
<div class="linha"></div><div id="foguinho">🔥 0 dias</div><p style="color:#b08a94">Foguinho: entrem os dois todos os dias para não apagar 🔥</p></div>

<div class="card"><h2>Pergunta do Dia</h2><p class="sub">Respondam sem ver a resposta do outro 💬</p>
<p id="perguntaDia" style="font-size:19px;font-weight:600;color:#c94f7c"></p>
<textarea id="respostaDia" placeholder="A tua resposta, mor... ❤️"></textarea>
<button class="rosa" onclick="responderDia()">Guardar resposta 🔐</button>
<div id="respostasDia"></div></div>

<div class="card"><h2>Distância Entre Vocês</h2><p class="sub">Onde estás agora, mor? 📍</p>
<div id="distanciaTexto" style="font-size:20px;font-weight:600;color:#c94f7c">Toquem os dois em "Estou aqui"</div>
<button class="rosa" onclick="estouAqui()">📍 Estou aqui</button></div>

<div class="card"><h2>Botão Surpresa</h2><p class="sub">Uma memória ao acaso 🎁</p>
<img id="surpresaImg"><p id="surpresaTexto" style="color:#b08a94;margin:10px 0"></p>
<button class="rosa" onclick="surpresa()">Surpreende-me 🎁</button></div>

<div class="card"><h2>Nível do Casal</h2><p class="sub">Usem o site e subam juntos 🏆</p>
<div id="nivelTexto">Nível 1</div><div class="barra"><div id="barraNivel"></div></div>
<p id="pontosTexto" style="color:#b08a94"></p></div>

<div class="card"><h2>Quem Ama Mais?</h2><p class="sub">Beijos, abraços e saudades 📊</p><div id="quemAma"></div></div>

<div class="card"><h2>Humor do Dia</h2><p class="sub">Como estás hoje, mor? 😊</p>
<select id="autorHumor"><option value="Gamboa">👨 Gamboa</option><option value="Mônica">👩 Mônica</option></select>
<div class="humores">
<button class="branco" onclick="marcarHumor('😍 Apaixonado(a)')">😍</button>
<button class="branco" onclick="marcarHumor('😊 Feliz')">😊</button>
<button class="branco" onclick="marcarHumor('🥹 Com saudades')">🥹</button>
<button class="branco" onclick="marcarHumor('😴 Cansado(a)')">😴</button>
<button class="branco" onclick="marcarHumor('😢 Triste')">😢</button>
<button class="branco" onclick="marcarHumor('🙏 Grato(a)')">🙏</button></div>
<div id="listaHumor"></div></div>

<div class="card"><h2>Próximo Encontro</h2><p class="sub">A contar para te ver 📅❤️</p>
<div id="encontroContagem">Ainda sem encontro marcado</div>
<input id="nomeEncontro" type="text" placeholder="Ex: Passeio juntos 😍">
<input id="dataEncontro" type="datetime-local">
<button class="rosa" onclick="marcarEncontro()">Marcar encontro 📅</button>
<button class="branco" onclick="editarEncontro()">✏️ Editar encontro</button>
<h2 style="margin-top:22px;font-size:22px">Lista do Encontro 🛒</h2>
<input id="novoItemLista" type="text" placeholder="Ex: Comprar gelado 🍦">
<button class="branco" onclick="adicionarLista()">Adicionar à lista ✅</button>
<div id="listaEncontro"></div></div>

<div class="card"><h2>Foto em Destaque</h2><p class="sub">Uma lembrança vossa, todos os dias 🌟</p>
<img id="destaque"><p id="destaqueLegenda" style="color:#b08a94;margin-top:10px"></p></div>

<div class="card"><h2>Frase do Dia</h2><p class="sub">Para ti, mor 💌</p><p id="fraseDia"></p></div>
<div class="card"><h2>Versículo do Dia</h2><p class="sub">Para nós dois 🙏</p><p id="versiculo"></p></div>

<div class="card"><h2>Calendário do Amor</h2><p class="sub">Dias com memórias este mês 📅❤️</p><div id="calendario" class="cal"></div></div>

<div class="card"><h2>Playlist Nossa</h2><p class="sub">As músicas de Mônica e Gamboa 🎶</p>
<div id="listaMusicas"></div>
<label class="btn branco" for="ficheiroMusica">🎵 Adicionar música</label>
<input id="ficheiroMusica" type="file" accept="audio/*"><p id="estadoMusica" style="color:#b08a94"></p>
<h2 style="margin-top:22px;font-size:22px">Votação da Música 🎵</h2>
<input id="musicaVoto" type="text" placeholder="Nome da música para votar 🎶">
<button class="branco" onclick="votarMusica()">Votar 🎵</button><div id="listaVotos"></div></div>

<div class="card"><div id="mensagemAno"></div>
<h2>Juntos Há</h2><p class="sub">E a contar, todos os dias ⏳</p>
<div id="contador"></div><div id="totalDias"></div><div id="proxAno"></div>
<div class="stats"><div class="stat"><b id="stDias">0</b><span>Dias</span></div>
<div class="stat"><b id="stFotos">0</b><span>Lembranças</span></div>
<div class="stat"><b id="stSaudades">0</b><span>Saudades</span></div></div>
<p style="margin-top:16px">E cada dia contigo é o melhor dia, Mônica ❤️</p></div>

<div class="card"><h2>Retrospectiva Nossa</h2><p class="sub">O vosso ano em números 🎬</p><div id="retrospectiva"></div></div>

<div class="card"><h2>Abraços e Beijos</h2><p class="sub">Quem manda mais? 🤗💋</p>
<div class="stats" style="grid-template-columns:1fr 1fr">
<div class="stat"><b id="totalAbraços">0</b><span>Abraços 🤗</span></div>
<div class="stat"><b id="totalBeijos">0</b><span>Beijos 💋</span></div></div>
<div class="dois"><button class="rosa" onclick="mandarCarinho('abraco')">Mandar abraço 🤗</button>
<button class="rosa" onclick="mandarCarinho('beijo')">Mandar beijo 💋</button></div></div>

<div class="card" id="recados"><h2>Mural de Recados</h2><p class="sub">Escreve para o teu amor 💬</p>
<select id="autorRecado"><option value="Gamboa">👨 Gamboa</option><option value="Mônica">👩 Mônica</option></select>
<textarea id="textoRecado" placeholder="Mor, só passei para dizer que te amo... ❤️"></textarea>
<button class="rosa" onclick="enviarRecado()">Enviar recado 💌</button>
<button class="branco" id="btnVoz" onclick="gravarVoz()">🎙️ Gravar recado de voz</button>
<p id="estadoVoz" style="color:#b08a94"></p><div id="listaVoz"></div><div id="listaRecados"></div></div>

<div class="card"><h2>Desenho a Dois</h2><p class="sub">Desenha com o dedo para o teu amor 🎨</p>
<canvas id="quadro" width="600" height="300"></canvas>
<div class="dois"><button class="branco" onclick="limparDesenho()">Limpar 🧽</button>
<button class="rosa" onclick="guardarDesenho()">Guardar desenho 🎨</button></div>
<img id="desenhoGuardado"><p id="desenhoInfo" style="color:#b08a94;margin-top:8px"></p></div>

<div class="card"><h2>Verdade ou Desafio</h2><p class="sub">Versão casal 🔥</p>
<p id="jogoResultado">Escolhe um, mor 😏</p>
<div class="dois"><button class="rosa" onclick="jogar('verdade')">Verdade 💬</button>
<button class="branco" onclick="jogar('desafio')">Desafio 🔥</button></div></div>

<div class="card"><h2>Desafio 30 Dias</h2><p class="sub">Um desafio de amor por dia 💪❤️</p>
<p id="desafioHoje" style="font-weight:600;color:#c94f7c;margin-bottom:12px"></p><div id="listaDesafios"></div>
<p id="desafioSemana" style="font-weight:600;color:#c94f7c;margin-top:16px"></p></div>

<div class="card"><h2>Bingo do Casal</h2><p class="sub">Completem a cartela juntos ✅</p><div id="bingo" class="grade"></div></div>

<div class="card"><h2>Jogo da Memória</h2><p class="sub">Acha os pares das vossas fotos 🃏</p>
<div id="memoria" class="memoria"></div><p id="memoriaInfo" style="color:#b08a94;margin-top:10px"></p>
<button class="rosa" onclick="jogoMemoria()">Começar jogo 🃏</button></div>

<div class="card"><h2>Quebra-Cabeça</h2><p class="sub">Toca em duas peças para trocar 🧩</p>
<div id="puzzle"></div><p id="puzzleInfo" style="color:#b08a94;margin-top:10px"></p>
<button class="rosa" onclick="jogoPuzzle()">Nova foto 🧩</button></div>

<div class="card"><h2>Diário de Gratidão</h2><p class="sub">Hoje agradeço por ti porque... 🙏</p>
<textarea id="textoGratidao" placeholder="Hoje agradeço porque você... ❤️"></textarea>
<button class="rosa" onclick="enviarGratidao()">Guardar gratidão 🙏</button><div id="listaGratidao"></div></div>

<div class="card"><h2>Carta Programada</h2><p class="sub">Escreve hoje, abre só na data 🎂💌</p>
<input id="dataCarta" type="date">
<textarea id="textoCartaProg" placeholder="Para ti, no futuro... 🥹"></textarea>
<button class="rosa" onclick="enviarCartaProg()">Programar carta 💌</button><div id="listaCartasProg"></div></div>

<div class="card"><h2>Cofre de Segredos</h2><p class="sub">Só vossos, com a nossa senha 🔐</p>
<textarea id="textoSegredo" placeholder="Um segredo só nosso... 🤫"></textarea>
<button class="rosa" onclick="enviarSegredo()">Guardar segredo 🔐</button>
<button class="branco" onclick="abrirCofre()">Abrir cofre 🔓</button><div id="listaSegredos"></div></div>

<div class="card"><h2>Cápsula do Tempo</h2><p class="sub">Só abre em 19.12.2027, nos 2 anos ⏳🔐</p>
<div style="font-size:44px">📦❤️</div><p id="capsulaInfo" style="color:#b08a94;margin:10px 0"></p>
<textarea id="textoCapsula" placeholder="Para nós, daqui a 1 ano... 🥹"></textarea>
<button class="rosa" onclick="enviarCapsula()">Guardar na cápsula 🔐</button><div id="listaCapsula"></div></div>

<div class="card"><h2>Roleta do Encontro</h2><p class="sub">Não sabem o que fazer? Gira 🎡</p>
<p id="roletaResultado">Toca no botão, mor 😍</p><button class="rosa" onclick="girarRoleta()">Girar 🎡</button></div>

<div class="card"><h2>Nossa História</h2><p class="sub">Os nossos momentos 📅</p><div class="tempo">
<div class="evento"><b>19.12.2025</b><p>O dia em que tudo começou 👩‍❤️‍👨</p></div>
<div class="evento"><b>04.02</b><p>Aniversário da Mônica 🎂</p></div>
<div class="evento"><b>17.08</b><p>Aniversário do Gamboa 🎂</p></div>
<div class="evento"><b>19.12.2026</b><p>1 ano de namoro 🎉 O nosso milagre</p></div>
<div class="evento"><b>19.12.2027</b><p>2 anos e abertura da cápsula 📦</p></div>
<div class="evento"><b>Para sempre</b><p>O próximo capítulo, juntos 💞</p></div></div>
<h2 style="margin-top:22px;font-size:22px">Linha do Tempo das Fotos 🕰️</h2><div id="linhaTempo"></div></div>

<div class="card"><h2>Nossos Sonhos</h2><p class="sub">Metas juntos 💭</p>
<input id="novoSonho" type="text" placeholder="Ex: Viajar juntos ✈️">
<button class="rosa" onclick="adicionarSonho()">Adicionar sonho ✨</button><div id="listaSonhos"></div>
<h2 style="margin-top:22px;font-size:22px">Cofrinho dos Sonhos 💰</h2>
<input id="nomeCofrinho" type="text" placeholder="Para quê? Ex: Viagem ✈️">
<input id="valorCofrinho" type="number" placeholder="Quanto já juntaram? MT">
<input id="metaCofrinho" type="number" placeholder="Meta total MT">
<button class="branco" onclick="adicionarCofrinho()">Guardar cofrinho 💰</button><div id="listaCofrinho"></div></div>

<div class="card"><h2>Nossos Lugares</h2><p class="sub">Toca para abrir no mapa 📍</p>
<input id="novoLugar" type="text" placeholder="Ex: Onde nos conhecemos ❤️">
<button class="rosa" onclick="adicionarLugar()">Adicionar lugar 📍</button><div id="listaLugares"></div></div>

<div class="card"><h2>Nossos Filmes</h2><p class="sub">O que viram juntos 🎬</p>
<input id="novoFilme" type="text" placeholder="Nome do filme ou série 🎬">
<select id="estrelasFilme"><option value="5">⭐⭐⭐⭐⭐ Amei</option><option value="4">⭐⭐⭐⭐ Muito bom</option><option value="3">⭐⭐⭐ Bom</option><option value="2">⭐⭐ Mais ou menos</option><option value="1">⭐ Não gostei</option></select>
<button class="rosa" onclick="adicionarFilme()">Adicionar filme 🎬</button><div id="listaFilmes"></div></div>

<div class="card"><h2>Botão da Saudade</h2><p class="sub">Quando sentires saudades, toca 🥹</p>
<div id="saudades">0 saudades</div><p id="ultimaSaudade" style="color:#b08a94;margin:8px 0"></p>
<button class="rosa" onclick="sentirSaudade()">Estou com saudades 🥹❤️</button></div>

<div class="card"><h2>Nossos Aniversários</h2><p class="sub">Datas que celebramos juntos 🎂</p>
<div class="pessoa"><div class="nome">Mônica</div><p>04 de Fevereiro de 2005</p><div class="idade" id="idadeMonica"></div><div class="faltam" id="aniversarioMonica"></div></div>
<div class="pessoa"><div class="nome">Gamboa</div><p>17 de Agosto de 2003</p><div class="idade" id="idadeGamboa"></div><div class="faltam" id="aniversarioGamboa"></div></div></div>

<div class="card" id="lembrancas"><h2>Nossas Lembranças</h2><p class="sub">O nosso álbum, só nosso 📸</p>
<p>Quem está a adicionar?</p>
<select id="autor"><option value="Gamboa">👨 Gamboa</option><option value="Mônica">👩 Mônica</option></select>
<label class="btn rosa" for="ficheiros">➕ Adicionar fotos e vídeos</label>
<input id="ficheiros" type="file" accept="image/*,video/*" multiple>
<div class="dois"><button class="branco" onclick="slideshow()">🎞️ Slideshow</button>
<button class="branco" onclick="modoCinema()">🎬 Modo Cinema</button></div>
<input id="pesquisa" type="text" placeholder="Pesquisar lembranças 🔍" oninput="renderGaleria()">
<select id="filtro" onchange="renderGaleria()">
<option value="todos">Ver tudo</option><option value="Gamboa">Só do Gamboa 👨</option>
<option value="Mônica">Só da Mônica 👩</option><option value="image">Só fotos 📸</option>
<option value="video">Só vídeos 🎥</option><option value="favorito">Favoritos ⭐</option></select>
<p id="estado"></p><div id="galeria" class="galeria"></div>
<p id="vazio" style="color:#b08a94">A carregar lembranças... ❤️</p>
<p style="color:#b08a94;margin-top:12px"><small>Toca numa foto para ver grande 🖼️ ⭐ favoritar · legenda editável ✏️</small></p></div>

<div class="card" id="quiz"><h2>Quiz do Casal</h2><p class="sub">Quem conhece melhor o outro? ❓</p>
<div id="quizCaixa"></div><p id="quizResultado" style="font-weight:600;color:#c94f7c;margin-top:12px"></p></div>

<div class="card"><h2>Histórico Nosso</h2><p class="sub">Tudo o que fizeram no site 📜❤️</p><div id="listaAcoes"></div></div>

<div class="card" id="cartas"><h2>Carta para Mônica</h2><p class="sub">Do teu Gamboa 💌</p>
<button class="branco" id="btnCarta" onclick="abrirCarta('carta','btnCarta')">Abre quando sentires saudades 💌</button>
<div id="carta" class="carta"><p><b>Minha Mônica,</b></p><p>Desde 19.12.2025 que tu és a primeira coisa que penso quando acordo e a última quando vou dormir.</p><p>Obrigado por seres minha namorada, minha melhor amiga e minha paz.</p><p style="text-align:right"><b>Teu Gamboa ❤️</b></p></div></div>

<div class="card"><h2>Carta da Mônica</h2><p class="sub">19.12.2026, nosso 1 ano 🥹</p>
<button class="branco" id="btnCartaDela" onclick="abrirCarta('cartaDela','btnCartaDela')">Ler a carta da mor 💌</button>
<div id="cartaDela" class="carta">
<p>Que lindo, amei amei 🤩 Obrigada amor. Te amo 🥹</p>
<p>Sou muito grata por fazer parte da sua jornada. Obrigada por me permitir dividir cada momento, cada sonho, cada plano ao teu lado 🫂❤️</p>
<p>Esta data é muito especial, pois me traz a boa recordação de ter-te na my life, como meu amor, namorado, amigo, companheiro, professor, pois tenho aprendido muito ao seu lado.</p>
<p>Não somos perfeitos, disso eu e você sabemos muito bem ❣️, mas em Cristo somos aperfeiçoados, e isso é perfeito 💞</p>
<p>Que essa nossa jornada venha a ser cheia de paz, alegria e amor, sabedoria e graça. O mundo pode até não saber nem se lembrar desse dia, pois não faz parte do milagre deles. Essa data é em especial a nossa, em comemoração ao aniversário do nosso namoro.</p>
<p>Pois pelo menos sei quando eu decidi me juntar a você 😅❤️ para em todos os momentos...</p>
<p>Essa carta aberta é para ti, meu amor. Feliz nosso dia 🥰🎁🥹👩‍❤️‍👨</p>
<p style="text-align:right"><b>Para meu amor Gamboa 💑<br>Tua Mônica ❤️</b></p></div></div>

<div class="card"><h2>Carta do Gamboa</h2><p class="sub">19.12.2026, nosso 1 ano 🥹</p>
<button class="branco" id="btnCartaMeu" onclick="abrirCarta('cartaMeu','btnCartaMeu')">Ler a carta do mor 💌</button>
<div id="cartaMeu" class="carta"><p><b>Minha mor,</b></p>
<p>Hoje faz 1 ano que Deus me deu o maior presente da minha vida: você.</p>
<p>Obrigado por escolher ficar, por me amar nos dias bons e nos difíceis, e por fazer do teu coração a minha casa.</p>
<p>Você é meu amor, minha namorada, minha melhor amiga, minha companheira e minha paz. Contigo aprendi que não somos perfeitos, mas em Cristo somos aperfeiçoados, e isso é perfeito 💞</p>
<p>Que a nossa jornada continue cheia de paz, alegria, amor, sabedoria e graça. Esta data é nossa, é o nosso milagre.</p>
<p>Eu não quero só um ano contigo, mor. Eu quero a vida inteira.</p>
<p>Feliz nosso dia 🥰🎁🥹👩‍❤️‍👨</p>
<p style="text-align:right"><b>Te amo, minha Mônica ❤️<br>Teu Gamboa 💑</b></p></div></div>

<div class="card" id="pergunta"><h2>Uma Pergunta</h2><p class="sub">Mônica, responde com o coração ❓</p>
<p style="font-size:18px;margin-bottom:14px">Queres continuar a ser minha namorada para sempre?</p>
<button class="rosa" onclick="sim()">SIM! ❤️</button>
<button class="branco" id="nao" onclick="fugir()">Não 😢</button>
<p id="resposta" style="font-size:20px;font-weight:600;color:#c94f7c;margin-top:12px"></p></div>
</section>

<footer><h2>Mônica &amp; Gamboa</h2>
<p>Feito com ❤️ por Gamboa<br>Para Mônica, o amor da minha vida<br>19.12.2025, para sempre<br><small>Versão 16</small></p></footer>

<div id="telaCheia" onclick="fecharTela()"><div id="conteudoTela"></div><button id="fechar">Fechar ✕</button></div>

<script>
const sb=supabase.createClient('https://kuxcuwrtbkumklzywcoi.supabase.co','sb_publishable_GRJqy9x48PmyAgc3dzYkAQ_QdZnvPeI');
const hoje=new Date();
const diaAno=Math.floor((hoje-new Date(hoje.getFullYear(),0,0))/86400000);
const chaveDia=hoje.getFullYear()+'-'+diaAno;
if(localStorage.getItem('quemSouMG'))quemSou.value=localStorage.getItem('quemSouMG');
function aplicarQuem(){[autor,autorRecado,autorHumor].forEach(function(s){s.value=quemSou.value});}
if(sessionStorage.getItem('entrouMG')==='sim'){senhaTela.style.display='none';aplicarQuem();}
async function entrar(){
 if(senha.value!=='1912'){erroSenha.textContent='Não é essa, mor 😅 Dica: dia e mês que começámos';return}
 sessionStorage.setItem('entrouMG','sim');localStorage.setItem('quemSouMG',quemSou.value);
 senhaTela.style.display='none';aplicarQuem();chover();
 if(localStorage.getItem('entradaMG')!==chaveDia+quemSou.value){
   localStorage.setItem('entradaMG',chaveDia+quemSou.value);
   try{await inserir('entrada',chaveDia,quemSou.value);registarAcao('Entrou no site ❤️');carregar();}catch(e){}
 }
}
let promptInstalar=null;
window.addEventListener('beforeinstallprompt',function(e){e.preventDefault();promptInstalar=e;});
function instalarApp(){if(promptInstalar)promptInstalar.prompt();else alert('No Chrome, toca nos 3 pontinhos ⋮ e escolhe "Adicionar ao ecrã principal" 📱❤️');}

const frases=["Mor, você é a minha paz em forma de pessoa ❤️","Te amo hoje mais do que ontem, Mônica 🥹","Deus caprichou quando te colocou na minha vida 🙏❤️","Teu sorriso é o meu lugar favorito 😍","Contigo, até o dia normal vira especial 💞","Você não é só minha namorada, é minha melhor amiga 🫂","1 ano contigo e eu quero a vida inteira 👩‍❤️‍👨","Mor, teu coração é a minha casa ❤️","Obrigado por escolher ficar, todos os dias 🥹","Em Cristo, o nosso amor fica mais forte 💞","Saudades de ti mesmo quando estás perto 😅❤️","Mônica, você é o meu milagre favorito ✨","Cada plano meu tem você dentro, mor 💭❤️","Te amo, te amo, te amo. Só isso mesmo 😍"];
const versiculos=['"O amor é paciente, o amor é bondoso." 1 Coríntios 13:4 🙏','"Acima de tudo, revistam-se do amor, que é o elo perfeito." Colossenses 3:14 🙏','"Dois são melhores do que um." Eclesiastes 4:9 🙏','"Eu sou do meu amado, e o meu amado é meu." Cânticos 6:3 🙏','"O cordão de três dobras não se rompe com facilidade." Eclesiastes 4:12 🙏','"Alegrem-se na esperança, sejam pacientes na tribulação." Romanos 12:12 🙏','"O amor nunca falha." 1 Coríntios 13:8 🙏','"Ponha-me como selo sobre o seu coração." Cânticos 8:6 🙏','"Sejam bondosos e compassivos uns para com os outros." Efésios 4:32 🙏','"O fruto do Espírito é amor, alegria, paz." Gálatas 5:22 🙏','"Confie no Senhor de todo o seu coração." Provérbios 3:5 🙏','"A bondade e a fidelidade te acompanharão." Salmos 23:6 🙏','"Maridos, amem suas mulheres, como Cristo amou a igreja." Efésios 5:25 🙏','"Este é o dia que o Senhor fez; alegremo-nos nele." Salmos 118:24 🙏'];
fraseDia.textContent='"'+frases[diaAno%frases.length]+'"';
versiculo.textContent=versiculos[diaAno%versiculos.length];
const compat=90+(diaAno*7)%11;
compatTexto.textContent=compat+'% apaixonados 💘';barraCompat.style.width=compat+'%';
compatFrase.textContent=compat>=98?'Hoje estão inseparáveis 😍':compat>=95?'Dia de muito amor, mor ❤️':'Amor forte como sempre 🥹';

const perguntasDia=["O que mais amas em mim? 😍","Qual é a tua memória favorita nossa? 📸","O que te fez sorrir hoje? 😊","Qual sonho queres realizar comigo primeiro? 💭","Quando sentiste mais saudades minhas? 🥹","O que aprendeste comigo? 🙏","Se pudéssemos viajar hoje, para onde? ✈️","O que mais admiras em mim? ❤️","Qual foi o nosso melhor encontro? 📅","O que queres que eu saiba hoje? 💌","Como posso te amar melhor? 🫂","Qual música te lembra de nós? 🎵","O que agradeces a Deus por nós? 🙏","Daqui a 5 anos, como nos imaginas? 👩‍❤️‍👨"];
perguntaDia.textContent=perguntasDia[diaAno%perguntasDia.length];

const ideias=["Comer gelado juntos 🍦","Ver o pôr do sol 🌅","Caminhar de mãos dadas 🚶‍♀️🚶","Cozinhar juntos 🍳❤️","Ver um filme abraçados 🎬","Tirar 10 fotos novas 📸","Orar juntos 🙏","Dançar a nossa música 💃🕺","Escrever cartas um para o outro 💌","Piquenique simples 🧺","Visitar um lugar novo 📍","Contar como foi o dia, sem celular 📵❤️","Comprar um mimo um para o outro 🎁","Ver as estrelas ✨"];
function girarRoleta(){let v=0;const t=setInterval(function(){roletaResultado.textContent=ideias[Math.floor(Math.random()*ideias.length)];if(++v>14){clearInterval(t);chover();registarAcao('Roleta: '+roletaResultado.textContent);}},90);}
const verdades=["Qual foi o momento em que soubeste que me amavas? 🥹","O que mais admiras em mim? 😍","Qual é a tua memória favorita nossa? 📸","O que te faz sentir mais amado(a) por mim? ❤️","Qual é o teu maior sonho para nós dois? 💭","Quando sentiste mais saudades minhas? 🥹","O que aprendeste comigo neste 1 ano? 🙏","Se pudesses reviver 1 dia nosso, qual seria? ✨"];
const desafiosJogo=["Manda um áudio a dizer te amo 🎙️❤️","Escreve 3 coisas que amas no outro 💌","Dá um abraço de 20 segundos 🤗","Tira uma selfie engraçada e manda 📸😅","Canta um pedaço da nossa música 🎵","Faz um elogio bem bonito agora 😍","Ora pelo outro em voz alta 🙏","Desenha um coração e manda foto ❤️✏️"];
function jogar(tipo){const l=tipo==='verdade'?verdades:desafiosJogo;const r=l[Math.floor(Math.random()*l.length)];jogoResultado.textContent=r;registarAcao((tipo==='verdade'?'Verdade: ':'Desafio: ')+r);chover();}
const desafios30=["Dizer te amo logo ao acordar ❤️","Mandar uma foto antiga vossa 📸","Elogiar o sorriso do outro 😍","Orar juntos 🙏","Escrever um recado no mural 💌","Mandar abraço no site 🤗","Contar uma memória boa ✨","Ouvir a nossa música 🎵","Agradecer por 1 coisa 🙏","Tirar selfie juntos 📸","Dizer o que admiras no outro 💞","Planear um encontro 📅","Mandar áudio de bom dia 🎙️","Ver o pôr do sol 🌅","Cozinhar ou comer juntos 🍽️","Escrever na gratidão 🙏","Curtir 3 fotos ❤️","Contar um sonho 💭","Fazer o quiz juntos ❓","Girar a roleta 🎡","Mandar beijo no site 💋","Ler um versículo juntos 📖","Recordar o 19.12.2025 🥹","Fazer um mimo 🎁","Caminhar juntos 🚶","Escrever carta curta 💌","Ver um filme 🎬","Dizer obrigado por ficar ❤️","Adicionar uma lembrança 📸","Celebrar vocês dois 🎉"];
desafioHoje.textContent='Hoje: '+desafios30[diaAno%30];
const desafiosSemana=["Foto a rir juntos 😂📸","Foto de mãos dadas 🤝📸","Foto no vosso lugar favorito 📍📸","Selfie engraçada 😜📸","Foto a comer juntos 🍦📸","Foto do pôr do sol 🌅📸","Foto abraçados 🤗📸","Foto com a melhor roupa 😍📸"];
desafioSemana.textContent='📸 Desafio da Foto da Semana: '+desafiosSemana[Math.floor(diaAno/7)%desafiosSemana.length];
const bingoItens=["Abraço hoje 🤗","Foto juntos 📸","Orar juntos 🙏","Dizer te amo ❤️","Comer juntos 🍦","Ouvir nossa música 🎵","Elogio bonito 😍","Caminhar juntos 🚶","Ver filme 🎬"];

setInterval(function(){const c=document.createElement('div');c.className='coracao';c.textContent='❤️';c.style.left=Math.random()*96+'vw';c.style.fontSize=(12+Math.random()*18)+'px';c.style.animationDuration=(7+Math.random()*6)+'s';document.body.appendChild(c);setTimeout(()=>c.remove(),13000);},1100);

const inicio=new Date(2025,11,19);let encontroData=null,encontroNome='';
function atualizar(){
 const a=new Date();let anos=a.getFullYear()-inicio.getFullYear(),meses=a.getMonth()-inicio.getMonth(),dias=a.getDate()-inicio.getDate();
 if(dias<0){meses--;dias+=new Date(a.getFullYear(),a.getMonth(),0).getDate()}if(meses<0){anos--;meses+=12}
 contador.innerHTML=anos+(anos==1?" ano":" anos")+"<br>"+meses+(meses==1?" mês":" meses")+" e "+dias+(dias==1?" dia":" dias");
 const total=Math.floor((a-inicio)/86400000);
 totalDias.innerHTML="❤️ "+total+" dias juntos no total<br>"+a.getHours()+"h : "+a.getMinutes()+"m : "+a.getSeconds()+"s";
 stDias.textContent=total;
 let prox=new Date(a.getFullYear(),11,19);if(a>new Date(a.getFullYear(),11,19,23,59))prox=new Date(a.getFullYear()+1,11,19);
 const faltam=Math.ceil((prox-new Date(a.getFullYear(),a.getMonth(),a.getDate()))/86400000);
 const proxAnos=prox.getFullYear()-2025;
 proxAno.innerHTML=faltam===0?"🎉 Hoje fazemos "+proxAnos+(proxAnos==1?" ano":" anos")+"!":"🎉 Faltam "+faltam+" dias para "+proxAnos+(proxAnos==1?" ano":" anos")+" juntos";
 if(a.getDate()===19&&a.getMonth()===11&&anos>=1){mensagemAno.style.display='block';mensagemAno.innerHTML="🎉 Feliz "+anos+(anos==1?" ano":" anos")+" juntos, Mônica! ❤️"}
 if(encontroData){const diff=encontroData-a;
   if(diff<=0)encontroContagem.innerHTML='🎉 É hoje: '+encontroNome+' ❤️';
   else{const d=Math.floor(diff/86400000),h=Math.floor(diff/3600000)%24,m=Math.floor(diff/60000)%60,s=Math.floor(diff/1000)%60;
   encontroContagem.innerHTML=encontroNome+'<br>❤️ '+d+' dias, '+h+'h '+m+'m '+s+'s';}}
}
setInterval(atualizar,1000);atualizar();
function aniversario(nome,nasc,idI,idC){
 const h=new Date();h.setHours(0,0,0,0);let idade=h.getFullYear()-nasc.getFullYear();
 let prox=new Date(h.getFullYear(),nasc.getMonth(),nasc.getDate());
 if(h>prox)prox=new Date(h.getFullYear()+1,nasc.getMonth(),nasc.getDate());else if(h<prox)idade--;
 const faltam=Math.round((prox-h)/86400000);
 document.getElementById(idI).innerHTML=idade+" anos";
 document.getElementById(idC).innerHTML=faltam===0?"🎉 Hoje é aniversário de "+nome+"! ❤️":"Faltam "+faltam+" dias para fazer "+(idade+1)+" anos 🎂";
}
aniversario("Mônica",new Date(2005,1,4),"idadeMonica","aniversarioMonica");
aniversario("Gamboa",new Date(2003,7,17),"idadeGamboa","aniversarioGamboa");

function comprimir(f){return new Promise(function(resolve){
 if(!f.type.startsWith('image'))return resolve(f);
 const img=new Image();
 img.onload=function(){const e=Math.min(1,1280/Math.max(img.width,img.height));const c=document.createElement('canvas');
 c.width=img.width*e;c.height=img.height*e;c.getContext('2d').drawImage(img,0,0,c.width,c.height);
 c.toBlob(function(b){resolve(b?new File([b],'foto.jpg',{type:'image/jpeg'}):f)},'image/jpeg',0.82);};
 img.onerror=function(){resolve(f)};img.src=URL.createObjectURL(f);});}
async function enviar(fOriginal,tipo,autorNome){
 const f=await comprimir(fOriginal);
 const ext=(f.name.split('.').pop()||'jpg').toLowerCase();
 const caminho=Date.now()+'-'+Math.random().toString(36).slice(2)+'.'+ext;
 const up=await sb.storage.from('lembrancas').upload(caminho,f);if(up.error)throw up.error;
 const url=sb.storage.from('lembrancas').getPublicUrl(caminho).data.publicUrl;
 const ins=await sb.from('lembrancas').insert({url:url,caminho:caminho,tipo:tipo,legenda:'',autor:autorNome||autor.value}).select().single();
 if(ins.error)throw ins.error;return ins.data;
}
async function inserir(tipo,legenda,autorNome){
 const r=await sb.from('lembrancas').insert({url:'',caminho:'',tipo:tipo,legenda:legenda,autor:autorNome});
 if(r.error)throw r.error;
}
async function registarAcao(texto){try{await inserir('acao',texto,autorRecado.value);}catch(e){}}
async function editarLegenda(item){
 const partes=String(item.legenda).split('|');
 const novo=prompt('Editar ✏️',partes[0]);
 if(novo===null||!novo.trim())return;
 partes[0]=novo.trim();
 await sb.from('lembrancas').update({legenda:partes.join('|')}).eq('id',item.id);
 registarAcao('Editou: '+novo.trim()+' ✏️');carregar();
}
async function apagarItem(item){
 if(!confirm('Apagar isto? 🗑️'))return;
 if(item.caminho)await sb.storage.from('lembrancas').remove([item.caminho]);
 await sb.from('lembrancas').delete().eq('id',item.id);
 registarAcao('Apagou algo 🗑️');carregar();
}

fotoCapa.onchange=async function(){const f=this.files[0];if(!f)return;estado.textContent='A guardar foto de capa... ❤️';
 try{const item=await enviar(f,'capa');capa.src=item.url;estado.textContent='Foto de capa guardada ❤️';registarAcao('Trocou a foto de capa 📷');}
 catch(e){alert('Erro: '+e.message)}this.value='';};
ficheiroMusica.onchange=async function(){const f=this.files[0];if(!f)return;estadoMusica.textContent='A guardar música... 🎵';
 try{await enviar(f,'musica');estadoMusica.textContent='Música guardada 🎶❤️';registarAcao('Adicionou uma música 🎵');carregar();}
 catch(e){alert('Erro: '+e.message)}this.value='';};

let gravador=null,pedacos=[];
async function gravarVoz(){
 if(gravador&&gravador.state==='recording'){gravador.stop();return;}
 try{const stream=await navigator.mediaDevices.getUserMedia({audio:true});
 gravador=new MediaRecorder(stream);pedacos=[];
 gravador.ondataavailable=function(e){pedacos.push(e.data)};
 gravador.onstop=async function(){stream.getTracks().forEach(function(t){t.stop()});
  btnVoz.textContent='🎙️ Gravar recado de voz';estadoVoz.textContent='A guardar a tua voz... ❤️';
  try{const blob=new Blob(pedacos,{type:pedacos[0]?pedacos[0].type:'audio/webm'});
  const ext=blob.type.includes('mp4')?'m4a':'webm';
  await enviar(new File([blob],'voz.'+ext,{type:blob.type}),'voz',autorRecado.value);
  estadoVoz.textContent='Recado de voz guardado 🎙️❤️';registarAcao('Gravou recado de voz 🎙️');carregar();}
  catch(e){alert('Erro: '+e.message);estadoVoz.textContent='';}};
 gravador.start();btnVoz.textContent='⏹️ Parar e enviar';estadoVoz.textContent='A gravar... fala, mor 🎙️';
 }catch(e){alert('Permite o microfone para gravar 🎙️');}
}

async function simples(tipo,texto,autorNome,acao){try{await inserir(tipo,texto,autorNome);if(acao)registarAcao(acao);carregar();chover();}catch(e){alert('Erro: '+e.message)}}
function marcarHumor(h){simples('humor',h,autorHumor.value,'Humor: '+h);}
async function marcarEncontro(){
 if(!dataEncontro.value){alert('Escolhe a data e a hora 📅');return}
 if(new Date(dataEncontro.value)<=new Date()){alert('Essa data já passou, mor 😅 Escolhe uma futura 📅');return}
 try{await inserir('encontro',(nomeEncontro.value.trim()||'Nosso encontro ❤️')+'|'+dataEncontro.value,autorRecado.value);
 nomeEncontro.value='';dataEncontro.value='';alert('Encontro guardado 📅❤️');registarAcao('Marcou encontro 📅');carregar();}
 catch(e){alert('Erro: '+e.message)}
}
async function editarEncontro(){
 const r=await sb.from('lembrancas').select('*').eq('tipo','encontro').order('created_at',{ascending:false}).limit(1);
 if(!r.data||!r.data.length){alert('Ainda sem encontro 📅');return}
 const item=r.data[0],p=item.legenda.split('|');
 const nome=prompt('Nome do encontro 📅',p[0]);if(nome===null)return;
 const data=prompt('Data e hora (ano-mês-diaThora:minuto)',p[1]);if(data===null)return;
 await sb.from('lembrancas').update({legenda:nome+'|'+data}).eq('id',item.id);
 registarAcao('Editou o encontro 📅');carregar();
}
function enviarRecado(){if(!textoRecado.value.trim()){alert('Escreve o recado primeiro ❤️');return}const t=textoRecado.value.trim();textoRecado.value='';simples('recado',t,autorRecado.value,'Escreveu um recado 💌');}
function enviarGratidao(){if(!textoGratidao.value.trim())return;const t=textoGratidao.value.trim();textoGratidao.value='';simples('gratidao',t,autorRecado.value,'Escreveu gratidão 🙏');}
async function enviarCapsula(){if(!textoCapsula.value.trim())return;if(!confirm('Guardar na cápsula? Só abre em 19.12.2027 🔐'))return;const t=textoCapsula.value.trim();textoCapsula.value='';await simples('capsula',t,autorRecado.value,'Guardou na cápsula 📦');alert('Guardado na cápsula 📦❤️');}
function adicionarSonho(){if(!novoSonho.value.trim())return;const t=novoSonho.value.trim();novoSonho.value='';simples('sonho',t,autor.value,'Novo sonho: '+t);}
function adicionarLugar(){if(!novoLugar.value.trim())return;const t=novoLugar.value.trim();novoLugar.value='';simples('lugar',t,autor.value,'Novo lugar: '+t);}
function adicionarFilme(){if(!novoFilme.value.trim())return;const t=novoFilme.value.trim();novoFilme.value='';simples('filme',t+'|'+estrelasFilme.value,autor.value,'Filme: '+t);}
function adicionarLista(){if(!novoItemLista.value.trim())return;const t=novoItemLista.value.trim();novoItemLista.value='';simples('lista',t,autorRecado.value,'Lista do encontro: '+t);}
function votarMusica(){if(!musicaVoto.value.trim())return;const t=musicaVoto.value.trim();musicaVoto.value='';simples('voto',t,autorRecado.value,'Votou na música: '+t);}
function adicionarCofrinho(){if(!nomeCofrinho.value.trim())return;const t=nomeCofrinho.value.trim()+'|'+(valorCofrinho.value||0)+'|'+(metaCofrinho.value||0);nomeCofrinho.value='';valorCofrinho.value='';metaCofrinho.value='';simples('cofrinho',t,autorRecado.value,'Atualizou o cofrinho 💰');}
function responderDia(){if(!respostaDia.value.trim())return;const t=respostaDia.value.trim();respostaDia.value='';simples('perg',chaveDia+'|'+t,autorRecado.value,'Respondeu à Pergunta do Dia 💬');}
function enviarCartaProg(){if(!dataCarta.value||!textoCartaProg.value.trim()){alert('Escolhe a data e escreve a carta 💌');return}const t=dataCarta.value+'|'+textoCartaProg.value.trim();textoCartaProg.value='';simples('carta_prog',t,autorRecado.value,'Programou uma carta 💌');}
function enviarSegredo(){if(!textoSegredo.value.trim())return;const t=textoSegredo.value.trim();textoSegredo.value='';simples('segredo',t,autorRecado.value,'Guardou um segredo 🔐');}
let segredosArr=[];
function abrirCofre(){
 if(prompt('Senha do cofre 🔐')!=='1912'){alert('Senha errada, mor 😅');return}
 listaSegredos.innerHTML='';registarAcao('Abriu o cofre 🔓');
 if(!segredosArr.length)listaSegredos.innerHTML='<p style="color:#b08a94">Cofre vazio 🤫</p>';
 segredosArr.forEach(function(i){caixaTexto(listaSegredos,i,'🤫')});chover();
}
function estouAqui(){
 if(!navigator.geolocation){alert('Telemóvel sem localização 📍');return}
 distanciaTexto.textContent='A procurar onde estás... 📍';
 navigator.geolocation.getCurrentPosition(async function(p){
   try{await inserir('local',p.coords.latitude+'|'+p.coords.longitude,autorRecado.value);
   registarAcao('Marcou onde está 📍');carregar();}catch(e){alert('Erro: '+e.message)}
 },function(){alert('Permite a localização para usar 📍');});
}

let totalSaudades=0,nAbraços=0,nBeijos=0;
function mostrarSaudades(){saudades.textContent=totalSaudades+(totalSaudades==1?' saudade':' saudades')+' 🥹';stSaudades.textContent=totalSaudades;}
async function sentirSaudade(){try{await inserir('saudade','',autor.value);}catch(e){alert('Erro: '+e.message);return}
 totalSaudades++;mostrarSaudades();ultimaSaudade.textContent='Última: '+autor.value+' sentiu saudades agora ❤️';registarAcao('Sentiu saudades 🥹');chover();}
async function mandarCarinho(tipo){try{await inserir(tipo,'',autor.value);}catch(e){alert('Erro: '+e.message);return}
 if(tipo==='abraco'){nAbraços++;document.getElementById('totalAbraços').textContent=nAbraços;}
 else{nBeijos++;document.getElementById('totalBeijos').textContent=nBeijos;}
 registarAcao(tipo==='abraco'?'Mandou abraço 🤗':'Mandou beijo 💋');chover();}

const ctx=quadro.getContext('2d');ctx.lineWidth=5;ctx.lineCap='round';ctx.strokeStyle='#c94f7c';let desenhando=false;
function posDesenho(e){const r=quadro.getBoundingClientRect();return{x:(e.clientX-r.left)*600/r.width,y:(e.clientY-r.top)*300/r.height};}
quadro.addEventListener('pointerdown',function(e){desenhando=true;const p=posDesenho(e);ctx.beginPath();ctx.moveTo(p.x,p.y);});
quadro.addEventListener('pointermove',function(e){if(!desenhando)return;const p=posDesenho(e);ctx.lineTo(p.x,p.y);ctx.stroke();});
quadro.addEventListener('pointerup',function(){desenhando=false});
function limparDesenho(){ctx.clearRect(0,0,600,300);}
function guardarDesenho(){quadro.toBlob(async function(b){
 try{await enviar(new File([b],'desenho.png',{type:'image/png'}),'desenho',autorRecado.value);
 alert('Desenho guardado 🎨❤️');registarAcao('Fez um desenho 🎨');carregar();}
 catch(e){alert('Erro: '+e.message)}},'image/png');}

let fotosSlides=[],slideTimer=null,galeriaItens=[],recadosArr=[];
function abrirTela(item){
 conteudoTela.innerHTML=item.tipo.startsWith('video')?`<video src="${item.url}" controls autoplay playsinline></video>`:`<img src="${item.url}">`;
 telaCheia.style.display='flex';
}
function fecharTela(){telaCheia.style.display='none';conteudoTela.innerHTML='';clearInterval(slideTimer)}
function slideshow(){if(!fotosSlides.length){alert('Ainda não há fotos 📸');return}
 let i=0;abrirTela(fotosSlides[0]);registarAcao('Viu o slideshow 🎞️');
 slideTimer=setInterval(function(){i=(i+1)%fotosSlides.length;abrirTela(fotosSlides[i])},3000);}
function modoCinema(){slideshow();const a=document.querySelector('#listaMusicas audio');if(a)a.play();registarAcao('Modo Cinema 🎬🎶');}
function surpresa(){
 const tudo=fotosSlides.concat(recadosArr);
 if(!tudo.length){alert('Ainda sem memórias 🎁');return}
 const i=tudo[Math.floor(Math.random()*tudo.length)];registarAcao('Abriu o Botão Surpresa 🎁');chover();
 if(i.url){surpresaImg.src=i.url;surpresaImg.style.display='block';surpresaTexto.textContent=(i.legenda||'Nossa lembrança ❤️')+' · '+new Date(i.created_at).toLocaleDateString('pt-PT');}
 else{surpresaImg.style.display='none';surpresaTexto.textContent=i.autor+': "'+i.legenda+'" 💌';}
}

let curtidas={},favoritos=new Set();
function mostrar(item){
 const div=document.createElement('div');div.className='item';
 const data=new Date(item.created_at).toLocaleDateString('pt-PT');
 div.innerHTML=(item.tipo.startsWith('video')?`<video src="${item.url}" playsinline preload="metadata"></video>`:`<img src="${item.url}" loading="lazy">`)+
 `<input placeholder="Legenda... ❤️" value="${(item.legenda||'').replace(/"/g,'&quot;')}">
 <small>Adicionado por ${item.autor||''} ❤️<br>${data}</small>
 <button class="curtir">❤️ ${curtidas[item.id]||0}</button>
 <button class="curtir">${favoritos.has(String(item.id))?'⭐ Favorito':'☆ Favoritar'}</button>
 <button class="apagar">Apagar</button>`;
 div.querySelector('img,video').onclick=function(){abrirTela(item)};
 div.querySelector('input').onchange=async function(){await sb.from('lembrancas').update({legenda:this.value}).eq('id',item.id);item.legenda=this.value;registarAcao('Editou uma legenda ✏️');};
 const botoes=div.querySelectorAll('.curtir');
 botoes[0].onclick=async function(){curtidas[item.id]=(curtidas[item.id]||0)+1;this.textContent='❤️ '+curtidas[item.id];chover();await inserir('curtida',String(item.id),autor.value);registarAcao('Curtiu uma lembrança ❤️');};
 botoes[1].onclick=async function(){await inserir('favorito',String(item.id),autor.value);favoritos.add(String(item.id));this.textContent='⭐ Favorito';registarAcao('Favoritou uma foto ⭐');};
 div.querySelector('.apagar').onclick=function(){apagarItem(item)};
 galeria.appendChild(div);
}
function renderGaleria(){
 galeria.innerHTML='';
 const termo=(pesquisa.value||'').toLowerCase(),f=filtro.value;
 galeriaItens.filter(function(i){
   if(f==='Gamboa'||f==='Mônica')return i.autor===f;
   if(f==='image')return i.tipo.startsWith('image');
   if(f==='video')return i.tipo.startsWith('video');
   if(f==='favorito')return favoritos.has(String(i.id));
   return true;
 }).filter(function(i){return !termo||(i.legenda||'').toLowerCase().includes(termo)||(i.autor||'').toLowerCase().includes(termo);})
 .forEach(mostrar);
 vazio.style.display=galeria.children.length?'none':'block';
 if(!galeria.children.length)vazio.innerHTML='Nada aqui ainda 😍';
 stFotos.textContent=galeriaItens.length;
}
function caixaTexto(lista,item,emoji){
 const d=document.createElement('div');d.className='recado';
 d.innerHTML='<b>'+item.autor+' '+emoji+'</b><br>'+String(item.legenda).replace(/</g,'&lt;')+
 '<br><small>'+new Date(item.created_at).toLocaleDateString('pt-PT')+'</small>'+
 '<br><button class="curtir">✏️ Editar</button><button class="curtir">🗑️ Apagar</button>';
 const b=d.querySelectorAll('button');
 b[0].onclick=function(){editarLegenda(item)};
 b[1].onclick=function(){apagarItem(item)};
 lista.appendChild(d);
}
function linhaCheck(lista,item,texto,feito,tipoToggle){
 const d=document.createElement('div');d.className='sonho';
 d.innerHTML='<button class="branco">'+(feito?'✅':'⬜')+'</button><span class="'+(feito?'feito':'')+'">'+texto+'</span><button class="branco">✏️</button><button class="branco">🗑️</button>';
 const b=d.querySelectorAll('button');
 b[0].onclick=async function(){if(tipoToggle){await sb.from('lembrancas').update({tipo:tipoToggle}).eq('id',item.id);registarAcao('Marcou: '+texto.replace(/<[^>]*>/g,''));carregar();}};
 b[1].onclick=function(){editarLegenda(item)};
 b[2].onclick=function(){apagarItem(item)};
 lista.appendChild(d);
}

function jogoMemoria(){
 if(fotosSlides.length<3){alert('Precisam de pelo menos 3 fotos 📸');return}
 const escolhidas=fotosSlides.slice(0,6);
 let cartas=escolhidas.concat(escolhidas).sort(function(){return Math.random()-.5});
 memoria.innerHTML='';memoriaInfo.textContent='Acha os pares 🃏';registarAcao('Jogou Memória 🃏');
 let aberta=null,pares=0,bloqueado=false;
 cartas.forEach(function(foto){
   const b=document.createElement('button');b.textContent='❤️';
   b.onclick=function(){
     if(bloqueado||b.innerHTML.includes('img'))return;
     b.innerHTML='<img src="'+foto.url+'">';
     if(!aberta){aberta={b:b,url:foto.url};return}
     if(aberta.url===foto.url){pares++;aberta=null;memoriaInfo.textContent=pares+' pares ❤️';
       if(pares===escolhidas.length){memoriaInfo.textContent='Ganhaste, mor! 😍🏆';chover();registarAcao('Ganhou o Jogo da Memória 🏆');}}
     else{bloqueado=true;const a=aberta;aberta=null;
       setTimeout(function(){a.b.innerHTML='❤️';b.innerHTML='❤️';bloqueado=false;},800);}
   };
   memoria.appendChild(b);
 });
}
let puzzleOrdem=[],puzzleSel=null,puzzleFoto='';
function jogoPuzzle(){
 if(!fotosSlides.length){alert('Adiciona fotos primeiro 📸');return}
 puzzleFoto=fotosSlides[Math.floor(Math.random()*fotosSlides.length)].url;
 puzzleOrdem=[0,1,2,3,4,5,6,7,8].sort(function(){return Math.random()-.5});
 puzzleSel=null;desenharPuzzle();puzzleInfo.textContent='Monta a nossa foto 🧩';registarAcao('Jogou Quebra-Cabeça 🧩');
}
function desenharPuzzle(){
 puzzle.innerHTML='';
 puzzleOrdem.forEach(function(peca,pos){
   const d=document.createElement('div');d.className='puzzlePeca';
   d.style.backgroundImage='url('+puzzleFoto+')';
   d.style.backgroundPosition=(peca%3*50)+'% '+(Math.floor(peca/3)*50)+'%';
   if(puzzleSel===pos)d.style.outline='4px solid #e9c46a';
   d.onclick=function(){
     if(puzzleSel===null){puzzleSel=pos;}
     else{const t=puzzleOrdem[puzzleSel];puzzleOrdem[puzzleSel]=puzzleOrdem[pos];puzzleOrdem[pos]=t;puzzleSel=null;
       if(puzzleOrdem.every(function(v,i){return v===i})){puzzleInfo.textContent='Montaste, mor! 😍🏆';chover();registarAcao('Completou o Quebra-Cabeça 🏆');}}
     desenharPuzzle();
   };
   puzzle.appendChild(d);
 });
}

async function carregar(){
 const r=await sb.from('lembrancas').select('*').order('created_at',{ascending:false});
 if(r.error){vazio.textContent='Erro ao carregar: '+r.error.message;return}
 ['listaRecados','listaGratidao','listaVoz','listaSonhos','listaLugares','listaMusicas','listaCapsula','listaFilmes','listaHumor','listaDesafios','listaAcoes','listaEncontro','listaCofrinho','listaVotos','listaCartasProg','respostasDia','linhaTempo'].forEach(function(id){document.getElementById(id).innerHTML='';});
 totalSaudades=0;nAbraços=0;nBeijos=0;curtidas={};favoritos=new Set();fotosSlides=[];galeriaItens=[];recadosArr=[];segredosArr=[];
 let ultima=null,nCapsulas=0,pontos=0,capaManual='';
 const capsulaAberta=new Date()>=new Date(2027,11,19);
 const humoresFeitos={},desafiosFeitos=new Set(),bingoFeitos=new Set(),entradas={},locais={},votos={},pergHoje={};
 const carinho={Gamboa:0,'Mônica':0};const diasMarcados=new Set();const meses={};
 encontroData=null;
 r.data.forEach(function(item){
   if(item.tipo==='curtida')curtidas[item.legenda]=(curtidas[item.legenda]||0)+1;
   if(item.tipo==='favorito')favoritos.add(item.legenda);
   if(item.tipo==='desafio')desafiosFeitos.add(item.legenda);
   if(item.tipo==='bingo')bingoFeitos.add(item.legenda);
   if(item.tipo==='entrada'){entradas[item.legenda]=entradas[item.legenda]||new Set();entradas[item.legenda].add(item.autor);}
   const d=new Date(item.created_at);
   if(d.getMonth()===hoje.getMonth()&&d.getFullYear()===hoje.getFullYear())diasMarcados.add(d.getDate());
 });
 r.data.forEach(function(item){
   if(item.tipo==='capa'){if(!capaManual)capaManual=item.url;}
   else if(item.tipo==='musica'){
     const d=document.createElement('div');d.className='recado';
     d.innerHTML='<b>🎵 Música de '+item.autor+'</b>';
     const a=document.createElement('audio');a.controls=true;a.src=item.url;d.appendChild(a);
     const b=document.createElement('button');b.className='curtir';b.textContent='🗑️ Apagar música';
     b.onclick=function(){apagarItem(item)};d.appendChild(b);
     listaMusicas.appendChild(d);pontos+=15;}
   else if(item.tipo==='voz'){
     const d=document.createElement('div');d.className='recado';
     d.innerHTML='<b>'+item.autor+' 🎙️</b><br><small>'+new Date(item.created_at).toLocaleDateString('pt-PT')+'</small>';
     const a=document.createElement('audio');a.controls=true;a.src=item.url;d.appendChild(a);
     const b=document.createElement('button');b.className='curtir';b.textContent='🗑️ Apagar';
     b.onclick=function(){apagarItem(item)};d.appendChild(b);
     listaVoz.appendChild(d);pontos+=20;}
   else if(item.tipo==='desenho'){
     if(!desenhoGuardado.src||desenhoGuardado.dataset.id!==String(item.id)){
       desenhoGuardado.src=item.url;desenhoGuardado.dataset.id=item.id;desenhoGuardado.style.display='block';
       desenhoInfo.innerHTML='Último desenho de '+item.autor+' 🎨 <button class="curtir" onclick="apagarDesenho('+item.id+')">🗑️ Apagar</button>';}pontos+=15;}
   else if(item.tipo==='humor'){if(!humoresFeitos[item.autor]){humoresFeitos[item.autor]=item;caixaTexto(listaHumor,item,'');}pontos+=5;}
   else if(item.tipo==='encontro'){const p=item.legenda.split('|');const data=new Date(p[1]);
     if(!encontroData&&!isNaN(data)){encontroData=data;encontroNome=p[0];}}
   else if(item.tipo==='local'){if(!locais[item.autor])locais[item.autor]=item.legenda.split('|').map(Number);}
   else if(item.tipo==='perg'){const p=item.legenda.split('|');if(p[0]===chaveDia&&!pergHoje[item.autor])pergHoje[item.autor]={texto:p.slice(1).join('|'),item:item};pontos+=10;}
   else if(item.tipo==='saudade'){totalSaudades++;if(!ultima)ultima=item;pontos+=5;if(carinho[item.autor]!==undefined)carinho[item.autor]++;}
   else if(item.tipo==='abraco'){nAbraços++;pontos+=2;if(carinho[item.autor]!==undefined)carinho[item.autor]++;}
   else if(item.tipo==='beijo'){nBeijos++;pontos+=2;if(carinho[item.autor]!==undefined)carinho[item.autor]++;}
   else if(item.tipo==='recado'){caixaTexto(listaRecados,item,'❤️');recadosArr.push(item);pontos+=10;}
   else if(item.tipo==='gratidao'){caixaTexto(listaGratidao,item,'🙏');pontos+=10;}
   else if(item.tipo==='acao'){if(listaAcoes.children.length<30)caixaTexto(listaAcoes,item,'📜');}
   else if(item.tipo==='segredo'){segredosArr.push(item);pontos+=10;}
   else if(item.tipo==='carta_prog'){const p=item.legenda.split('|');const abre=new Date(p[0]+'T00:00:00');
     if(hoje>=abre)caixaTexto(listaCartasProg,{id:item.id,autor:item.autor,legenda:p.slice(1).join('|'),created_at:item.created_at},'💌');
     else{const d=document.createElement('div');d.className='recado';
       d.innerHTML='<b>'+item.autor+' 💌</b><br>🔐 Só abre em '+abre.toLocaleDateString('pt-PT')+'<br><button class="curtir">✏️ Editar data</button><button class="curtir">🗑️ Apagar</button>';
       const b=d.querySelectorAll('button');
       b[0].onclick=async function(){const nova=prompt('Nova data (ano-mês-dia)',p[0]);if(!nova)return;
         await sb.from('lembrancas').update({legenda:nova+'|'+p.slice(1).join('|')}).eq('id',item.id);registarAcao('Editou carta programada 💌');carregar();};
       b[1].onclick=function(){apagarItem(item)};
       listaCartasProg.appendChild(d);}pontos+=15;}
   else if(item.tipo==='capsula'){nCapsulas++;pontos+=25;if(capsulaAberta)caixaTexto(listaCapsula,item,'📦');}
   else if(item.tipo==='voto'){votos[item.legenda]=votos[item.legenda]||[];votos[item.legenda].push(item);}
   else if(item.tipo==='cofrinho'){const p=item.legenda.split('|');const perc=p[2]>0?Math.min(100,Math.round(p[1]/p[2]*100)):0;
     const d=document.createElement('div');d.className='recado';
     d.innerHTML='<b>💰 '+String(p[0]).replace(/</g,'&lt;')+'</b><br>'+p[1]+' MT de '+p[2]+' MT ('+perc+'%)<div class="barra"><div style="background:linear-gradient(90deg,#8e244d,#e9c46a);height:100%;width:'+perc+'%"></div></div><button class="curtir">✏️ Editar valores</button><button class="curtir">🗑️ Apagar</button>';
     const bc=d.querySelectorAll('button');
     bc[0].onclick=async function(){
       const nome=prompt('Para quê? 💰',p[0]);if(nome===null)return;
       const valor=prompt('Quanto já juntaram? MT',p[1]);if(valor===null)return;
       const meta=prompt('Meta total MT',p[2]);if(meta===null)return;
       await sb.from('lembrancas').update({legenda:nome+'|'+valor+'|'+meta}).eq('id',item.id);
       registarAcao('Editou o cofrinho 💰');carregar();};
     bc[1].onclick=function(){apagarItem(item)};
     listaCofrinho.appendChild(d);}
   else if(item.tipo==='lista'||item.tipo==='lista_feito'){
     linhaCheck(listaEncontro,item,String(item.legenda).replace(/</g,'&lt;'),item.tipo==='lista_feito',item.tipo==='lista'?'lista_feito':'lista');}
   else if(item.tipo==='filme'){const p=item.legenda.split('|');
     linhaCheck(listaFilmes,item,'🎬 '+String(p[0]).replace(/</g,'&lt;')+'<br>'+'⭐'.repeat(Number(p[1]||5)),false,null);pontos+=10;}
   else if(item.tipo==='lugar'){
     const d=document.createElement('div');d.className='sonho';
     d.innerHTML='<span>📍 <a href="https://www.google.com/maps/search/?api=1&query='+encodeURIComponent(item.legenda)+'" target="_blank" style="color:#8e244d">'+String(item.legenda).replace(/</g,'&lt;')+' 🗺️</a></span><button class="branco">✏️</button><button class="branco">🗑️</button>';
     const bl=d.querySelectorAll('button');
     bl[0].onclick=function(){editarLegenda(item)};
     bl[1].onclick=function(){apagarItem(item)};
     listaLugares.appendChild(d);pontos+=10;}
   else if(item.tipo==='sonho'||item.tipo==='sonho_feito'){
     linhaCheck(listaSonhos,item,String(item.legenda).replace(/</g,'&lt;'),item.tipo==='sonho_feito',item.tipo==='sonho'?'sonho_feito':'sonho');pontos+=10;}
   else if(['curtida','desafio','favorito','bingo','entrada'].indexOf(item.tipo)===-1){
     galeriaItens.push(item);pontos+=20;
     if(item.tipo.startsWith('image')){fotosSlides.push(item);
       const chave=new Date(item.created_at).toLocaleDateString('pt-PT',{month:'long',year:'numeric'});
       meses[chave]=(meses[chave]||0)+1;}
   }
 });
 renderGaleria();
 if(fotosSlides.length){capa.src=fotosSlides[diaAno%fotosSlides.length].url;}
 else if(capaManual)capa.src=capaManual;
 if(pergHoje.Gamboa&&pergHoje['Mônica']){
   respostasDia.innerHTML='';
   caixaTexto(respostasDia,{id:pergHoje.Gamboa.item.id,autor:'Gamboa 👨',legenda:pergHoje.Gamboa.texto,created_at:pergHoje.Gamboa.item.created_at},'');
   caixaTexto(respostasDia,{id:pergHoje['Mônica'].item.id,autor:'Mônica 👩',legenda:pergHoje['Mônica'].texto,created_at:pergHoje['Mônica'].item.created_at},'');
 }else respostasDia.innerHTML='<p style="color:#b08a94">🔐 '+(Object.keys(pergHoje).length?'Um já respondeu. Falta o outro 🥹':'Ninguém respondeu ainda hoje')+'</p>';
 let streak=0;
 for(let i=0;i<365;i++){const d=new Date(hoje);d.setDate(hoje.getDate()-i);
   const chave=d.getFullYear()+'-'+Math.floor((d-new Date(d.getFullYear(),0,0))/86400000);
   const quem=entradas[chave];
   if(quem&&quem.has('Gamboa')&&quem.has('Mônica'))streak++;
   else if(i===0)continue;else break;}
 foguinho.textContent='🔥 '+streak+(streak===1?' dia':' dias')+' seguidos';
 if(locais.Gamboa&&locais['Mônica']){
   const R=6371,dLa=(locais['Mônica'][0]-locais.Gamboa[0])*Math.PI/180,dLo=(locais['Mônica'][1]-locais.Gamboa[1])*Math.PI/180;
   const a=Math.sin(dLa/2)**2+Math.cos(locais.Gamboa[0]*Math.PI/180)*Math.cos(locais['Mônica'][0]*Math.PI/180)*Math.sin(dLo/2)**2;
   const km=R*2*Math.atan2(Math.sqrt(a),Math.sqrt(1-a));
   distanciaTexto.textContent=km<0.3?'Estão juntinhos ❤️':km<1?Math.round(km*1000)+' metros um do outro 📍':km.toFixed(1)+' km um do outro 📍🥹';
 }
 const totalCarinho=carinho.Gamboa+carinho['Mônica']||1;
 quemAma.innerHTML='<div class="recado"><b>Gamboa 👨</b> '+carinho.Gamboa+' carinhos<div class="barra"><div style="background:#8e244d;height:100%;width:'+(carinho.Gamboa/totalCarinho*100)+'%"></div></div><b>Mônica 👩</b> '+carinho['Mônica']+' carinhos<div class="barra"><div style="background:#c94f7c;height:100%;width:'+(carinho['Mônica']/totalCarinho*100)+'%"></div></div>'+(carinho.Gamboa===carinho['Mônica']?'Empate de amor 😍':(carinho.Gamboa>carinho['Mônica']?'Gamboa está a ganhar 😏':'Mônica está a ganhar 😏'))+'</div>';
 retrospectiva.innerHTML='<div class="stats"><div class="stat"><b>'+galeriaItens.length+'</b><span>Lembranças</span></div><div class="stat"><b>'+recadosArr.length+'</b><span>Recados</span></div><div class="stat"><b>'+totalSaudades+'</b><span>Saudades</span></div><div class="stat"><b>'+nBeijos+'</b><span>Beijos</span></div><div class="stat"><b>'+nAbraços+'</b><span>Abraços</span></div><div class="stat"><b>'+streak+' 🔥</b><span>Foguinho</span></div></div>';
 calendario.innerHTML='';
 const diasMes=new Date(hoje.getFullYear(),hoje.getMonth()+1,0).getDate();
 for(let d=1;d<=diasMes;d++){const div=document.createElement('div');div.textContent=diasMarcados.has(d)?d+' ❤️':d;
   if(diasMarcados.has(d))div.className='marcado';if(d===hoje.getDate())div.classList.add('hoje');calendario.appendChild(div);}
 Object.keys(meses).forEach(function(m){const d=document.createElement('div');d.className='recado';
   d.innerHTML='<b style="text-transform:capitalize">'+m+'</b><br>'+meses[m]+(meses[m]===1?' foto':' fotos')+' 📸';linhaTempo.appendChild(d);});
 if(!linhaTempo.children.length)linhaTempo.innerHTML='<p style="color:#b08a94">Adiciona fotos e a história aparece aqui 🕰️</p>';
 Object.keys(votos).sort(function(a,b){return votos[b].length-votos[a].length}).forEach(function(m){
   const d=document.createElement('div');d.className='recado';
   d.innerHTML='🎵 <b>'+m.replace(/</g,'&lt;')+'</b> · '+votos[m].length+(votos[m].length===1?' voto':' votos')+'<br><button class="curtir">✏️ Editar</button><button class="curtir">🗑️ Apagar voto</button>';
   const b=d.querySelectorAll('button');
   b[0].onclick=function(){editarLegenda(votos[m][0])};
   b[1].onclick=function(){apagarItem(votos[m][0])};
   listaVotos.appendChild(d);});
 if(!listaVotos.children.length)listaVotos.innerHTML='<p style="color:#b08a94">Votem na música da semana 🎵</p>';
 bingo.innerHTML='';
 bingoItens.forEach(function(texto,i){const feito=bingoFeitos.has(String(i));
   const b=document.createElement('button');b.className=feito?'rosa':'branco';b.style.fontSize='13px';
   b.textContent=(feito?'✅ ':'')+texto;
   b.onclick=async function(){if(feito)return;await inserir('bingo',String(i),autorRecado.value);registarAcao('Bingo: '+texto);carregar();chover();};
   bingo.appendChild(b);});
 desafios30.forEach(function(texto,i){const feito=desafiosFeitos.has(String(i));if(feito)pontos+=15;
   const d=document.createElement('div');d.className='sonho';
   d.innerHTML='<button class="branco">'+(feito?'✅':'⬜')+'</button><span class="'+(feito?'feito':'')+'">Dia '+(i+1)+': '+texto+'</span>';
   d.querySelector('button').onclick=async function(){if(feito)return;await inserir('desafio',String(i),autor.value);registarAcao('Desafio dia '+(i+1)+' ✅');carregar();chover();};
   listaDesafios.appendChild(d);});
 const nivel=Math.floor(pontos/200)+1;
 nivelTexto.textContent='Nível '+nivel+' '+(nivel>=10?'👑 Casal Lendário':nivel>=7?'💎 Casal Diamante':nivel>=5?'🥇 Casal Ouro':nivel>=3?'🥈 Casal Prata':'🥉 Casal Bronze');
 barraNivel.style.width=((pontos%200)/2)+'%';
 pontosTexto.textContent=pontos+' pontos ❤️ Faltam '+(200-(pontos%200))+' para o nível '+(nivel+1);
 if(fotosSlides.length){const foto=fotosSlides[diaAno%fotosSlides.length];
   destaque.src=foto.url;destaque.style.display='block';
   destaqueLegenda.textContent=(foto.legenda||'Nossa lembrança ❤️')+' · por '+(foto.autor||'');}
 else destaqueLegenda.textContent='Adiciona fotos e uma aparece aqui todos os dias 🌟';
 capsulaInfo.textContent=capsulaAberta?'A cápsula abriu! 🎉 '+nCapsulas+' cartas para ler':nCapsulas+(nCapsulas==1?' carta guardada':' cartas guardadas')+' 🔐 Ninguém lê até 19.12.2027';
 if(!encontroData)encontroContagem.textContent='Ainda sem encontro marcado';
 if(!listaMusicas.children.length)listaMusicas.innerHTML='<p style="color:#b08a94">Ainda sem músicas 🎵</p>';
 if(!listaHumor.children.length)listaHumor.innerHTML='<p style="color:#b08a94;margin-top:12px">Marca o teu humor de hoje 😊</p>';
 if(!listaRecados.children.length&&!listaVoz.children.length)listaRecados.innerHTML='<p style="color:#b08a94">Ainda sem recados 💌</p>';
 if(!listaGratidao.children.length)listaGratidao.innerHTML='<p style="color:#b08a94">Escreve a primeira gratidão 🙏</p>';
 if(!listaSonhos.children.length)listaSonhos.innerHTML='<p style="color:#b08a94">Adiciona o vosso primeiro sonho ✨</p>';
 if(!listaLugares.children.length)listaLugares.innerHTML='<p style="color:#b08a94">Adiciona o vosso primeiro lugar 📍</p>';
 if(!listaFilmes.children.length)listaFilmes.innerHTML='<p style="color:#b08a94">Adiciona o primeiro filme 🎬</p>';
 if(!listaAcoes.children.length)listaAcoes.innerHTML='<p style="color:#b08a94">Façam algo no site e aparece aqui 📜</p>';
 if(!listaEncontro.children.length)listaEncontro.innerHTML='<p style="color:#b08a94">Lista vazia 🛒</p>';
 mostrarSaudades();
 document.getElementById('totalAbraços').textContent=nAbraços;
 document.getElementById('totalBeijos').textContent=nBeijos;
 if(ultima)ultimaSaudade.textContent='Última: '+ultima.autor+' em '+new Date(ultima.created_at).toLocaleDateString('pt-PT')+' ❤️';
 atualizar();
}
async function apagarDesenho(id){if(!confirm('Apagar desenho? 🗑️'))return;await sb.from('lembrancas').delete().eq('id',id);desenhoGuardado.style.display='none';desenhoGuardado.src='';carregar();}
carregar();setInterval(carregar,20000);
setInterval(function(){if(fotosSlides.length)capa.src=fotosSlides[Math.floor(Math.random()*fotosSlides.length)].url;},8000);
try{sb.channel('tempo-real').on('postgres_changes',{event:'*',schema:'public',table:'lembrancas'},function(){carregar();}).subscribe();}catch(e){}

ficheiros.onchange=async function(){
 for(const f of this.files){estado.textContent='A enviar '+f.name+'... espera ❤️';
  try{await enviar(f,f.type);estado.textContent='Guardado para os dois ❤️';registarAcao('Adicionou uma lembrança 📸');}
  catch(e){alert('Não guardou: '+e.message);estado.textContent='';}}
 this.value='';carregar();
};

const quiz=[
{q:'Quando começámos a namorar? 👩‍❤️‍👨',o:['19.12.2025','14.02.2025','01.01.2026'],c:0},
{q:'Aniversário da Mônica? 🎂',o:['17.08','04.02','19.12'],c:1},
{q:'Aniversário do Gamboa? 🎂',o:['04.02','25.12','17.08'],c:2},
{q:'Como o Gamboa chama a Mônica? 😍',o:['Mor','Princesa','Amiga'],c:0},
{q:'O nosso amor é aperfeiçoado em quem? 🙏',o:['Na sorte','Em Cristo','No destino'],c:1}];
let quizAtual=0,quizPontos=0;
function mostrarQuiz(){
 if(quizAtual>=quiz.length){quizCaixa.innerHTML='';
  quizResultado.innerHTML='Fizeste '+quizPontos+' de '+quiz.length+' ❤️'+(quizPontos===quiz.length?'<br>Perfeito, mor! 😍':'<br>Tenta outra vez 😅');
  registarAcao('Quiz: '+quizPontos+' de '+quiz.length+' ❓');
  if(quizPontos===quiz.length)chover();return;}
 const item=quiz[quizAtual];
 quizCaixa.innerHTML='<p style="font-size:18px;margin-bottom:10px"><b>'+(quizAtual+1)+'. '+item.q+'</b></p>';
 item.o.forEach(function(opcao,i){const b=document.createElement('button');b.className='opcao';b.textContent=opcao;
  b.onclick=function(){if(i===item.c)quizPontos++;quizAtual++;mostrarQuiz();};quizCaixa.appendChild(b);});
}
mostrarQuiz();
function abrirCarta(id,btn){document.getElementById(id).style.display='block';document.getElementById(btn).style.display='none';registarAcao('Abriu uma carta 💌');}
function sim(){resposta.innerHTML='Eu sabia, Mônica! ❤️❤️❤️<br>Te amo para sempre!';registarAcao('Disse SIM para sempre ❤️');chover();}
function fugir(){nao.style.position='relative';nao.style.left=(Math.random()*120-60)+'px';nao.textContent='Não 😢 tenta outra vez';registarAcao('Tentou dizer não 😅');}
function chover(){for(let i=0;i<30;i++){let c=document.createElement('div');c.textContent='❤️';c.style.cssText='position:fixed;top:-30px;z-index:99;font-size:30px;left:'+Math.random()*100+'vw';document.body.appendChild(c);let y=-30,t=setInterval(()=>{y+=5;c.style.top=y+'px';if(y>innerHeight){clearInterval(t);c.remove()}},30)}}
</script>
</body>
</html>