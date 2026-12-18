<!DOCTYPE html>
<html lang="pt">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Mônica ❤️ Gamboa</title>
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<style>
*{box-sizing:border-box;font-family:Arial,sans-serif}
body{margin:0;background:#fff0f5;color:#333;text-align:center}
.hero{background:linear-gradient(180deg,#ff4d6d,#ff8fa3);color:#fff;padding:30px 15px;border-radius:0 0 35px 35px}
#capa{width:78vw;max-width:260px;height:320px;object-fit:cover;object-position:center top;border-radius:25px;border:5px solid #fff;background:#ffd6e0}
.hero h1{font-size:38px;margin:15px 0 5px}
.card{background:#fff;margin:14px;padding:20px;border-radius:22px;box-shadow:0 4px 15px #0002}
#contador{font-size:28px;font-weight:bold;color:#ff4d6d;line-height:1.4}
#totalDias{color:#888;margin-top:8px;line-height:1.6}
#mensagemAno{display:none;background:#ff4d6d;color:#fff;padding:16px;border-radius:18px;font-weight:bold;margin-bottom:14px}
button,.btn{display:block;border:0;border-radius:25px;padding:16px 20px;font-size:17px;font-weight:bold;cursor:pointer;margin:8px 0;width:100%}
.rosa{background:#ff4d6d;color:#fff}
.branco{background:#ffe5ec;color:#ff4d6d}
.pequeno{background:#fff;color:#ff4d6d;width:auto;display:inline-block;padding:10px 18px;font-size:14px}
input[type=file]{position:absolute;opacity:0;width:1px;height:1px}
select{width:100%;padding:14px;border-radius:16px;border:2px solid #ffd6e0;font-size:16px;margin:8px 0;background:#fff0f5}
.pessoa{background:#fff0f5;border-radius:18px;padding:16px;margin:10px 0}
.nome{font-size:22px;font-weight:bold;color:#ff4d6d}
.idade{font-weight:bold;font-size:18px}
.faltam{color:#888;margin-top:6px}
.galeria{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.item{background:#fff0f5;border-radius:18px;overflow:hidden;padding-bottom:10px}
.item img,.item video{width:100%;height:200px;object-fit:cover;display:block;background:#000}
.item input{width:92%;border:0;border-radius:12px;padding:10px;margin-top:8px;text-align:center}
.apagar{background:#333;color:#fff;padding:8px;width:auto;margin:8px auto}
#carta{display:none;text-align:left;background:#fff8e1;padding:16px;border-radius:16px;line-height:1.6}
#estado{color:#ff4d6d;font-weight:bold}
</style>
</head>
<body>
<div class="hero">
<img id="capa" alt="Mônica e Gamboa"><br>
<label class="btn pequeno" for="fotoCapa">📷 Escolher nossa foto</label>
<input id="fotoCapa" type="file" accept="image/*">
<h1>Mônica &amp; Gamboa</h1>
<p>Me and my girlfriend ❤️<br>Desde 19 de Dezembro de 2025</p>
</div>

<div class="card">
<div id="mensagemAno"></div>
<h2>⏳ Juntos há...</h2>
<div id="contador"></div><div id="totalDias"></div>
<p>E cada dia contigo é o melhor dia, Mônica ❤️</p>
</div>

<div class="card">
<h2>🎂 Nossos Aniversários</h2>
<div class="pessoa"><div class="nome">👩 Mônica</div><p>04 de Fevereiro de 2005</p><div class="idade" id="idadeMonica"></div><div class="faltam" id="aniversarioMonica"></div></div>
<div class="pessoa"><div class="nome">👨 Gamboa</div><p>17 de Agosto de 2003</p><div class="idade" id="idadeGamboa"></div><div class="faltam" id="aniversarioGamboa"></div></div>
</div>

<div class="card">
<h2>📸 Nossas Lembranças</h2>
<p>Quem está a adicionar?</p>
<select id="autor">
<option value="Gamboa">👨 Gamboa</option>
<option value="Mônica">👩 Mônica</option>
</select>
<label class="btn rosa" for="ficheiros">➕ Adicionar fotos e vídeos</label>
<input id="ficheiros" type="file" accept="image/*,video/*" multiple>
<p id="estado"></p>
<div id="galeria" class="galeria"></div>
<p id="vazio" style="color:#999">A carregar lembranças... ❤️</p>
</div>

<div class="card">
<h2>💌 Carta para Mônica</h2>
<button class="branco" id="btnCarta" onclick="abrirCarta()">Abre quando sentires saudades 💌</button>
<div id="carta"><p><b>Minha Mônica,</b></p><p>Desde 19.12.2025 que tu és a primeira coisa que penso quando acordo e a última quando vou dormir.</p><p>Obrigado por seres minha namorada, minha melhor amiga e minha paz.</p><p style="text-align:right"><b>Teu Gamboa ❤️</b></p></div>
</div>

<div class="card">
<h2>❓ Uma pergunta, Mônica...</h2>
<p>Queres continuar a ser minha namorada para sempre?</p>
<button class="rosa" onclick="sim()">SIM! ❤️</button>
<button class="branco" id="nao" onclick="fugir()">Não 😢</button>
<p id="resposta" style="font-size:20px;font-weight:bold;color:#ff4d6d"></p>
</div>

<p style="color:#999;padding:20px">Feito com ❤️ por Gamboa<br>Para Mônica, o amor da minha vida<br><small>Versão 7</small></p>

<script>
const sb = supabase.createClient(
'https://kuxcuwrtbkumklzywcoi.supabase.co',
'sb_publishable_GRJqy9x48PmyAgc3dzYkAQ_QdZnvPeI'
);

const inicio=new Date(2025,11,19);
function atualizar(){
 const a=new Date();let anos=a.getFullYear()-inicio.getFullYear(),meses=a.getMonth()-inicio.getMonth(),dias=a.getDate()-inicio.getDate();
 if(dias<0){meses--;dias+=new Date(a.getFullYear(),a.getMonth(),0).getDate()}
 if(meses<0){anos--;meses+=12}
 contador.innerHTML=anos+(anos==1?" ano":" anos")+"<br>"+meses+(meses==1?" mês":" meses")+" e "+dias+(dias==1?" dia":" dias");
 totalDias.innerHTML="❤️ "+Math.floor((a-inicio)/86400000)+" dias juntos no total<br>"+a.getHours()+"h : "+a.getMinutes()+"m : "+a.getSeconds()+"s";
 if(a.getDate()===19&&a.getMonth()===11&&anos>=1){mensagemAno.style.display='block';mensagemAno.innerHTML="🎉 Feliz "+anos+(anos==1?" ano":" anos")+" juntos, Mônica! ❤️"}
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

async function enviar(ficheiro,tipo){
 const ext=(ficheiro.name.split('.').pop()||'jpg').toLowerCase();
 const caminho=Date.now()+'-'+Math.random().toString(36).slice(2)+'.'+ext;
 const up=await sb.storage.from('lembrancas').upload(caminho,ficheiro);
 if(up.error)throw up.error;
 const url=sb.storage.from('lembrancas').getPublicUrl(caminho).data.publicUrl;
 const ins=await sb.from('lembrancas').insert({
   url:url,caminho:caminho,tipo:tipo,
   legenda:'',autor:autor.value
 }).select().single();
 if(ins.error)throw ins.error;
 return ins.data;
}

fotoCapa.onchange=async function(){
 const f=this.files[0];if(!f)return;
 estado.textContent='A guardar foto de capa... ❤️';
 try{
   const item=await enviar(f,'capa');
   capa.src=item.url;
   estado.textContent='Foto de capa guardada ❤️';
 }catch(e){alert('Erro: '+e.message)}
 this.value='';
};

function mostrar(item){
 const div=document.createElement('div');div.className='item';
 const data=new Date(item.created_at).toLocaleDateString('pt-PT');
 div.innerHTML=(item.tipo.startsWith('video')
  ?`<video src="${item.url}" controls playsinline preload="metadata"></video>`
  :`<img src="${item.url}">`)+
  `<input placeholder="Legenda... ❤️" value="${(item.legenda||'').replace(/"/g,'&quot;')}">
   <br><small>Adicionado por ${item.autor||''} ❤️<br>${data}</small>
   <button class="apagar">Apagar</button>`;
 div.querySelector('input').onchange=async function(){
   await sb.from('lembrancas').update({legenda:this.value}).eq('id',item.id);
 };
 div.querySelector('.apagar').onclick=async function(){
   if(!confirm('Apagar esta lembrança?'))return;
   await sb.storage.from('lembrancas').remove([item.caminho]);
   await sb.from('lembrancas').delete().eq('id',item.id);
   div.remove();verificar();
 };
 galeria.appendChild(div);
}
function verificar(){vazio.style.display=galeria.children.length?'none':'block';
 if(!galeria.children.length)vazio.innerHTML='Ainda não há nada aqui.<br>Adiciona a vossa primeira foto 😍';}

async function carregar(){
 const r=await sb.from('lembrancas').select('*').order('created_at',{ascending:false});
 if(r.error){vazio.textContent='Erro ao carregar: '+r.error.message;return}
 galeria.innerHTML='';
 r.data.forEach(function(item){
   if(item.tipo==='capa'){if(!capa.src)capa.src=item.url;}
   else mostrar(item);
 });
 verificar();
}
carregar();

ficheiros.onchange=async function(){
 for(const f of this.files){
   estado.textContent='A enviar '+f.name+'... espera ❤️';
   try{
     await enviar(f,f.type);
     estado.textContent='Guardado para os dois ❤️';
   }catch(e){alert('Não guardou: '+e.message);estado.textContent='';}
 }
 this.value='';
 carregar();
};

function abrirCarta(){carta.style.display='block';btnCarta.style.display='none'}
function sim(){resposta.innerHTML='Eu sabia, Mônica! ❤️❤️❤️<br>Te amo para sempre!';chover()}
function fugir(){nao.style.position='relative';nao.style.left=(Math.random()*120-60)+'px';nao.textContent='Não 😢 tenta outra vez'}
function chover(){for(let i=0;i<30;i++){let c=document.createElement('div');c.textContent='❤️';c.style.cssText='position:fixed;top:-30px;z-index:99;font-size:30px;left:'+Math.random()*100+'vw';document.body.appendChild(c);let y=-30,t=setInterval(()=>{y+=5;c.style.top=y+'px';if(y>innerHeight){clearInterval(t);c.remove()}},30)}}
</script>
</body>
</html>
