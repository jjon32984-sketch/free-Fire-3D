<!doctype html>
<html lang="pt-BR"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no,viewport-fit=cover">
<title>Última Queda</title>
<meta name="claude:search" content="Última Queda é um jogo 3D de battle royale para celular. A pessoa salta de um avião, abre o paraquedas, procura armas e enfrenta 30 NPCs usando rifle, sniper e parede de gelo.">
<style>
:root{box-sizing:border-box;--y:#ffc61a;--d:#10243a;color-scheme:light dark;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
html,body{margin:0;height:100%;overflow:hidden;background:var(--d);font:700 15px system-ui,sans-serif;color:#fff;user-select:none;-webkit-user-select:none}
body>canvas{position:fixed;inset:0;touch-action:none}
.u{position:fixed;display:none;text-shadow:0 1px 3px #000}
button,input{font:inherit;border:0;border-radius:14px}
.b{width:66px;height:66px;border-radius:50%;background:#10243acc;border:2px solid #ffffffaa;color:#fff;padding:6px;font-size:10px;touch-action:none}
.b svg{width:30px;height:30px;display:block;margin:auto;fill:none;stroke:currentColor;stroke-width:2.4;stroke-linecap:round;stroke-linejoin:round}
.y{background:var(--y);color:var(--d);text-shadow:none;font-size:24px;padding:16px 38px;box-shadow:0 5px 0 #b98700}
#form{inset:0;background:#000;display:block;text-align:center;padding-top:30vh;z-index:5}
#dia{top:calc(10px + env(safe-area-inset-top,0px));right:10px;background:#10243acc;padding:8px 14px;border-radius:20px;color:#7fe6ff}
#shop{left:16px;bottom:calc(100px + env(safe-area-inset-bottom,0px));font-size:18px;padding:10px 38px}
#store{inset:0;background:#0d1626;text-align:center;overflow:auto;z-index:4;padding-top:50px}
#wheel{position:relative;width:260px;height:260px;border-radius:50%;margin:0 auto 10px;border:6px solid #fff;transition:transform 3s cubic-bezier(.1,.7,.1,1);background:conic-gradient(#e8452c 0 25%,#1f7ae0 0 50%,#35c46a 0 75%,#ffc61a 0)}
#wheel span{position:absolute;width:80px;margin:-40px 0 0 -40px;font-size:17px}
#bag,#acc{left:16px;bottom:calc(162px + env(safe-area-inset-bottom,0px));font-size:18px;padding:10px 24px}#acc{bottom:calc(224px + env(safe-area-inset-bottom,0px))}
#inv,#accs,#box,#send{inset:0;background:#0d1626;text-align:center;overflow:auto;z-index:4;padding-top:60px}#inv button,#accs button,#box button,#send button{display:block;margin:10px auto;padding:12px 22px}
#mail{right:10px;top:calc(56px + env(safe-area-inset-top,0px));width:56px;height:46px;font-size:26px;background:#dfe9f5;border-radius:14px}
#panel{left:150px;bottom:calc(224px + env(safe-area-inset-bottom,0px));font-size:18px;padding:10px 18px}
.card{margin:12px auto;padding:12px;width:220px;background:#1f3350;border-radius:14px}.card.got{background:#555;color:#bbb}.card button:disabled{background:#888;color:#ddd;box-shadow:none}
#store img{width:62px;height:72px;object-fit:cover;border-radius:10px;display:block;margin:auto}
#store button{padding:10px 20px;margin:6px}
input{padding:12px;width:160px;background:#fff;color:#10243a}
#ok{padding:12px;background:#35c46a;color:#fff}
#play{left:16px;bottom:calc(20px + env(safe-area-inset-bottom,0px))}
#exit{left:50%;transform:translateX(-50%);bottom:40px}
#top{top:calc(10px + env(safe-area-inset-top,0px));right:10px;background:#10243acc;padding:8px 12px;border-radius:10px}
#msg{top:18%;left:10px;right:10px;text-align:center;display:block;font-size:17px;pointer-events:none}
#joy{left:20px;bottom:30px;width:110px;height:110px;border-radius:50%;background:#ffffff33;border:2px solid #fff8;touch-action:none}
#knob{position:absolute;left:33px;top:33px;width:44px;height:44px;border-radius:50%;background:#fffc}
#fire{right:22px;bottom:80px;width:86px;height:86px;background:#e8452ccc}#fire svg{width:46px;height:46px}
#run{right:122px;bottom:36px}#ice{right:24px;bottom:184px}#low{right:122px;bottom:126px}#swap{right:24px;bottom:264px}#aim{right:122px;bottom:216px}
#cross{left:50%;top:50%;transform:translate(-50%,-50%);font-size:26px;pointer-events:none}
#end{inset:0;background:#10243add;text-align:center;padding-top:35%;font-size:26px}
#play,#shop,#bag,#acc,#panel{border:2px solid #fff;border-radius:16px;background:linear-gradient(#ffe36b,#ffab0f);box-shadow:0 5px 0 #a86500,0 8px 16px #0007}
#play{width:200px;padding:16px 0;font-size:28px}#shop,#bag{width:200px;padding:10px 0;color:#fff;background:linear-gradient(#b06cff,#6a2bd9);box-shadow:0 5px 0 #3d1787}#bag{background:linear-gradient(#4fd6ff,#1673d1);box-shadow:0 5px 0 #0b4785}
#acc,#panel{width:128px;padding:10px 0;font-size:16px}#panel{left:154px}
#shop::before{content:'🛒 '}#bag::before{content:'🎒 '}#acc::before{content:'👤 '}#panel::before{content:'⚙️ '}#play::before{content:'▶ '}
#prof{left:8px;top:calc(10px + env(safe-area-inset-top,0px));background:none;color:#fff;padding:0;white-space:nowrap}
.av,.bn{display:inline-block;vertical-align:middle;position:relative}.av{width:46px;line-height:46px;border-radius:50%;background:#1f7ae0;border:3px solid #fff;text-align:center;font-size:24px;z-index:1}
.bn{width:104px;line-height:32px;margin-left:8px;border-radius:8px;background:#5b6b80;text-align:center;font-size:13px}
.av.ver{background:#6a2bd9;border-color:#ffd54a;margin:0 14px}.bn.ver{background:linear-gradient(100deg,#6a2bd9 30%,#ffd54a 50%,#6a2bd9 70%);background-size:300% 100%;animation:shine 2s linear infinite;margin-left:14px}
.wg{position:absolute;top:8px;width:30px;height:24px;fill:#fff;right:80%;transform-origin:100% 80%;animation:flap .7s ease-in-out infinite alternate;--s:1}.wg.r{right:auto;left:80%;transform-origin:0 80%;--s:-1}
@keyframes flap{from{transform:scaleX(var(--s)) rotate(-12deg)}to{transform:scaleX(var(--s)) rotate(22deg)}}@keyframes shine{to{background-position:-300% 0}}
#pm{inset:0;background:#0d1626;text-align:center;overflow:auto;z-index:4;padding-top:60px}#pm button{display:block;margin:10px auto;padding:12px 22px}
#acc,#panel,#make{width:112px;padding:10px 0;font-size:14px;left:8px}#panel{left:128px}#make{left:248px;bottom:calc(224px + env(safe-area-inset-bottom,0px));border:2px solid #fff;background:linear-gradient(#7dff9b,#1fae5a)}#make::before{content:'🛠 '}
.av.ver{animation:glow 1.2s ease-in-out infinite alternate;margin:0;background:linear-gradient(135deg,#ff4fd8,#6a2bd9)}.bn{width:130px;line-height:36px;border:2px solid #fff;border-radius:6px 18px}.bn.ver{margin-left:8px;border-color:#ffd54a}@keyframes glow{from{box-shadow:0 0 4px #ffd54a}to{box-shadow:0 0 22px 7px #ffd54a}}
#pm,#accs,#send{background:radial-gradient(circle at 50% 0,#4a2a8a,#0d1626 70%)}#view{margin:20px;transform:scale(1.4)}#opts button,#accs button,#people button{width:260px;background:#22395e;color:#fff;border:2px solid #6f8fc4}#accs #new{background:#ffc61a;color:#10243a}
.who{display:flex!important;align-items:center;gap:12px;text-align:left}.who.on{border-color:#ffc61a!important}.who img{width:50px;height:70px;object-fit:cover;border-radius:8px}small{display:block;opacity:.8}
#load{inset:0;background:#000;z-index:9;text-align:center;padding-top:45vh;font-size:24px}
#up,#dn{right:20px;bottom:110px}#dn{bottom:30px}#bar{top:calc(8px + env(safe-area-inset-top,0px));left:6px;right:6px;text-align:center}#bar button,#tools button,#code2 button{padding:9px;margin:3px}
#tools{bottom:160px;left:6px;right:100px}#code2{left:8px;right:8px;top:64px;background:#1e1e1eee;padding:8px;border-radius:10px;z-index:3}#code2 textarea{width:100%;box-sizing:border-box;height:105px;background:#111;color:#9cdcfe;font:13px monospace}
.px{position:fixed;background:#ffc61acc;color:#10243a;padding:12px;border-radius:12px;border:2px dashed #fff;z-index:3;touch-action:none;transform:translate(-50%,-50%)}
.av svg{width:100%;height:46px;vertical-align:top}.av.adm,.bn.adm{background:#000}.bn.adm{height:40px;overflow:hidden}.bn.adm svg{width:38px;height:38px;animation:walk 2s linear infinite alternate}
@keyframes walk{0%{transform:translateX(-42px) rotate(-14deg)}25%{transform:translateX(-20px) rotate(14deg)}50%{transform:translateX(0) rotate(-14deg)}75%{transform:translateX(20px) rotate(14deg)}100%{transform:translateX(42px) rotate(-14deg)}}
.badge{display:inline-block;vertical-align:middle;margin-left:4px;font-size:14px}.badge svg{width:24px;height:24px;vertical-align:middle}
.opt,.onlyA .bn,.onlyB .av{display:none}.onlyA,.onlyB{margin-top:6px}.lock{filter:grayscale(1);opacity:.55}.who .av,.who .bn{transform:none;margin-right:0}
#items button{display:inline-block!important;width:auto!important}
.av.red{background:#2a0508;margin:0;animation:red 1.2s ease-in-out infinite alternate}.bn.red{height:40px;overflow:hidden;border-color:#ff3b30;margin-left:12px;animation:red 1.2s ease-in-out infinite alternate}.bn.red svg{width:100%;height:100%;display:block}
@keyframes red{from{box-shadow:0 0 4px #ff2020}to{box-shadow:0 0 22px 7px #ff2020}}
.orb,.beam{opacity:0;transform-box:fill-box;transform-origin:center;animation:orb 4s infinite}.beam{transform-origin:left;animation-name:beam}
@keyframes orb{0%{opacity:1;transform:scale(.2)}30%{opacity:1;transform:scale(1.5)}55%{opacity:1;transform:scale(1)}65%,100%{opacity:0}}
@keyframes beam{0%,29%{opacity:0;transform:scaleX(0)}40%,55%{opacity:1;transform:scaleX(1)}65%,100%{opacity:0;transform:scaleX(1)}}
.av.tit{background:#14472a;border-color:#7ff5ff;margin:0 12px;height:46px;vertical-align:middle;box-shadow:0 0 14px #7ff5ff}.av.tit canvas{position:absolute;width:80px;height:80px;left:-17px;top:-22px;pointer-events:none}
.bn.tit{width:150px;height:56px;overflow:hidden;border-color:#7ff5ff;box-shadow:0 0 14px #7ff5ff}.bn.tit canvas{width:100%;height:100%;display:block}
#send .av.tit{overflow:hidden;margin:0}#send .av.tit canvas{width:100%;height:100%;left:0;top:0}#send .av,#send .bn{overflow:hidden;box-shadow:none;animation:none}
.av.tit.dol{background:#0b4f8a}.ex{position:absolute;font:900 10px system-ui,sans-serif;color:#ff1f1f;text-shadow:0 0 2px #fff,0 0 2px #fff;pointer-events:none;white-space:nowrap;line-height:12px}.av .ex{left:50%;transform:translateX(-50%);bottom:-13px;z-index:2}.bn .ex{right:6px;bottom:2px}
.nm{margin-top:14px;font-size:14px}.nm .ex{position:static;font-size:12px;margin-left:4px}.dolb{width:22px;height:22px;vertical-align:middle}
#msg .ex{position:static;font-size:14px}
.av.noite{background:none;border-color:#000;margin:0 6px;box-shadow:0 0 12px #000;height:46px;vertical-align:middle}.av.noite svg{height:46px;overflow:visible}.bn.noite{width:150px;height:56px;overflow:hidden;background:#000;border-color:#000;box-shadow:0 0 14px #000;margin-left:8px}.bn.noite svg{width:100%;height:100%;display:block}
.thief{animation:thief 4s linear infinite}.hero{animation:hero 4s ease-out infinite}.swing{animation:swing 5s linear infinite}.br{animation:br 5s linear infinite}.rope{animation:rope 5s linear infinite}.arm{animation:arm 5s linear infinite}
@keyframes rope{0%,20%{opacity:1}23%,62%{opacity:0}66%,100%{opacity:1}}@keyframes arm{0%,59%{opacity:0}62%,100%{opacity:1}}
@keyframes thief{0%{transform:translate(10px,40px)}45%{transform:translate(85px,40px)}55%{transform:translate(98px,44px) rotate(50deg)}65%,100%{transform:translate(108px,47px) rotate(90deg)}}
@keyframes hero{0%,30%{transform:translate(105px,-20px)}45%,75%{transform:translate(103px,40px)}100%{transform:translate(105px,-20px)}}
@keyframes swing{0%{transform:translateY(-45px)}20%{transform:translateY(1px)}60%,70%{transform:translateY(13px)}95%,100%{transform:translateY(-45px)}}
@keyframes br{0%,20%{transform:none}60%,70%{transform:translateY(12px)}90%,100%{transform:none}}
@media(max-height:500px){#acc,#panel,#make{left:auto;right:10px;bottom:12px}#panel{bottom:66px}#make{bottom:120px}}
#amigo{right:10px;top:calc(112px + env(safe-area-inset-top,0px));font-size:14px;padding:9px 14px;border:2px solid #fff;background:#ff6fb5;color:#fff;border-radius:14px}
#fr{inset:0;background:#0d1626;text-align:center;overflow:auto;z-index:4;padding-top:50px}#fr button{display:block;margin:8px auto;padding:10px 18px}
@media(max-height:500px){#amigo{right:150px;top:auto;bottom:12px}}
#banned{inset:0;background:#b3101c;z-index:6;text-align:center;overflow:auto;padding-top:8vh}#banned button{padding:12px 22px}#banned h2{margin:8px}
.x{position:absolute;inset:0;font:900 40px system-ui;line-height:46px;color:#ff1f1f;text-shadow:0 0 3px #fff;text-align:center;z-index:3}
#fp{inset:0;background:#0d1626;z-index:5;text-align:center;overflow:auto;padding-top:45px}#fp h2{margin:4px}#fp button{padding:10px 22px}
#stage{position:relative;width:320px;height:250px;margin:0 auto}#fbg{position:absolute;left:0;right:0;top:30px;transform:scale(1.9);z-index:1}#fimg{position:absolute;left:100px;bottom:0;width:120px;height:200px;z-index:2}#fav{position:absolute;left:30px;top:80px;transform:scale(1.3);z-index:3}
#life{left:50%;transform:translateX(-50%);bottom:8px;width:170px;height:14px;border:2px solid #fff;border-radius:8px;background:#0008;overflow:hidden;pointer-events:none}#bar2{display:block;height:100%;background:#35d46a}
#med{left:145px;bottom:30px}#fog{inset:0;background:#1673ff44;pointer-events:none}
#heal{left:50%;top:40%;transform:translate(-50%,-50%);text-align:center;pointer-events:none}#heal svg{width:90px;height:90px;fill:none;stroke:#fff;stroke-width:2}#heal div{width:140px;height:10px;background:#0008}#load2{display:block;height:100%;width:0;background:#35d46a}
#end.win{background:#ffd21f;color:#000;text-shadow:none;font-size:36px;font-weight:900}
#end{padding-top:18vh}#end.win{inset:auto;left:50%;top:50%;transform:translate(-50%,-50%);width:260px;padding:14px;border-radius:18px;font-size:24px}#end.win p{margin:4px 0 14px}#end.win button{font-size:16px;padding:10px 16px}
#mapb{left:8px;top:calc(10px + env(safe-area-inset-top,0px));padding:8px 12px;background:#10243acc;color:#fff}#team{left:8px;top:calc(56px + env(safe-area-inset-top,0px));background:#10243acc;padding:6px 10px;border-radius:10px;font-size:13px;white-space:pre}
#med{left:136px}#drive{left:136px;bottom:104px}#open{left:136px;bottom:178px}
#mapa,#mk,#mode{inset:0;background:#0d1626ee;z-index:5;text-align:center;overflow:auto;padding-top:8px}#mapa canvas{max-width:90vw;max-height:65vh}#mapa button,#mk button,#mode button{display:block;margin:8px auto;padding:10px 20px}
#cross{top:40%}#life{bottom:48px}#med{bottom:68px}#drive{bottom:140px}#open{left:210px;bottom:68px}
#slots{left:50%;transform:translateX(-50%);bottom:6px;white-space:nowrap}#slots button{width:44px;height:38px;margin:0 2px;padding:2px;border-radius:8px;background:#10243acc;border:2px solid #fff8;vertical-align:top}#slots button.on{border-color:#ffc61a;background:#5a4a10}#slots svg{width:100%;height:100%}
@media(max-width:500px){#slots button{width:30px;height:32px;margin:0 1px}}
#ranked{left:16px;bottom:96px;width:150px;padding:11px 0;background:linear-gradient(#ff7a45,#d9251c);color:#fff;border:2px solid #fff;font-size:13px}#rank{left:172px;bottom:96px;height:42px;padding:0 10px;border:2px solid #fff;color:#fff;border-radius:8px}
#shop{bottom:150px}#bag{bottom:208px}#acc,#panel,#make{bottom:266px}
#ranks,#skins{inset:0;background:#0d1626;z-index:5;text-align:center;overflow:auto;padding-top:40px}#ranks button,#skins button{margin:6px;padding:10px 18px}#rl div{margin:6px auto;width:240px;padding:10px;border-radius:10px}
#sk{display:flex;justify-content:center;gap:12px}#sk img{width:110px;height:170px;display:block;margin:auto}
#novas{position:absolute;left:10px;top:10px;padding:10px;background:#ffc61a}
.vault{display:flex;justify-content:center;gap:12px}.vault img{width:130px;height:216px}.vault button{display:block;width:170px;margin:5px 0;padding:11px 6px}.vault button.on{background:#ffc61a}#items>div>button{margin:4px}
#pface{left:8px;top:104px;width:48px;height:70px;background:#10243acc;border-radius:8px;pointer-events:none}
#mapa{inset:auto 0 0 0;background:#0d1626cc;padding:6px}#mc{display:block;margin:auto;touch-action:none}#mapa{inset:0;overflow:auto}#ko{left:50%;top:22%;transform:translateX(-50%);background:#ffd21f;border:3px solid #000;border-radius:12px;padding:4px 14px;pointer-events:none;z-index:3}#ko svg{width:96px;height:52px;display:block;animation:drag .5s ease-in-out infinite alternate}@keyframes drag{to{transform:translateX(7px)}}#online .card button{padding:8px}#mapa button{margin:4px auto}
@media(max-height:500px){#ranked{left:228px;bottom:70px}#rank{left:228px;bottom:20px}#shop{bottom:96px}#bag{bottom:154px}#acc{bottom:12px}#panel{bottom:66px}#make{bottom:120px}}
#rank svg{width:30px;height:30px;vertical-align:middle}#rl svg{width:72px;height:72px;display:block;margin:auto}
#opts,#amounts{display:flex;flex-wrap:wrap;justify-content:center;gap:8px;padding:0 8px}#opts>div,#opts>p,#opts>h3,#amounts>h3{width:100%;margin:4px}
#opts>button{width:150px!important;margin:0!important;vertical-align:top}#amounts>button{width:150px;margin:0!important}#amounts>button.rk{width:92px;border:3px solid #6f8fc4;background:#1f3350;color:#fff}.rk svg{width:44px;height:44px}
.av.elite,.bn.elite{background:linear-gradient(120deg,#3b0a6b,#c77dff,#1b0433,#ffd83d,#3b0a6b);background-size:300% 300%;animation:elite 3s linear infinite;border-color:#ffd83d}.av.elite{height:46px;vertical-align:middle;margin:0}.av.elite svg{width:40px;height:40px;margin-top:3px}.bn.elite{height:44px;line-height:40px;margin-left:8px;color:#fff;text-shadow:0 0 4px #000}.bn.elite svg{width:36px;height:36px;vertical-align:middle}@keyframes elite{to{background-position:300% 0}}
#view{transform:none!important;margin:10px 4px!important}#view,.card>div,#opts button,#amounts button{max-width:100%}
#opts button,#amounts>button{overflow:hidden;box-sizing:border-box;text-align:center}
#opts .av,#amounts .av,.card .av,#view .av,#prof .av{margin:0!important;vertical-align:middle;width:46px;height:46px;box-sizing:border-box}
#opts .bn,#amounts .bn,.card .bn,#view .bn,#prof .bn{margin:0 0 0 6px!important;vertical-align:middle;height:46px!important;line-height:42px;box-sizing:border-box}
#opts .bn,#amounts .bn{width:88px!important;margin:4px auto!important}#opts .onlyB .bn,#opts .onlyA .av{display:inline-block}
#opts .av.tit,#amounts .av.tit,.card .av.tit{overflow:hidden}#opts .av.tit canvas,#amounts .av.tit canvas,.card .av.tit canvas{width:100%;height:100%;left:0;top:0}#opts .ex,#amounts .ex{position:static;display:block;transform:none}
.thumb{width:104px;vertical-align:top;border:3px solid #6f8fc4;background:#22395e;color:#fff;padding:4px!important;font-size:12px}.thumb.on{border-color:#ffc61a}.thumb img{width:84px;height:140px;display:block;margin:auto}.thumb span{display:block}
#again{inset:0;background:#000a;text-align:center;padding-top:20vh;z-index:3}#again button{display:block;margin:10px auto;padding:12px 30px}#quit{right:10px;top:56px;padding:9px 14px}
#banim,#bpass{position:absolute;top:10px;padding:10px;background:#ffc61a}#banim{left:50%;transform:translateX(-50%)}#bpass{right:10px}
#letters{display:flex;flex-wrap:wrap;justify-content:center;align-items:stretch;gap:10px;padding:0 8px}#letters .card{width:140px;margin:0;box-sizing:border-box;display:flex;flex-direction:column;justify-content:space-between;gap:4px}#letters .card button{width:100%;margin:6px 0 0;padding:10px 0;font-size:16px}
#emo{left:0;right:0;bottom:14px;text-align:center;z-index:3}#emo button{padding:12px 16px;margin:4px}
#pass{inset:0;background:#2a1a00;z-index:5;text-align:center;overflow:auto;padding-top:40px}#pass button{display:block;margin:8px auto;padding:10px 24px}#pc{display:flex;flex-wrap:wrap;justify-content:center;gap:10px;align-items:center}#pc>div{background:#4a3200;border:2px solid #ffd23b;border-radius:12px;padding:8px;width:130px;min-height:80px}#pc img{width:90px;height:150px}
.av.gold{background:#ffd23b;border-color:#fff3b0;height:46px;overflow:hidden;vertical-align:middle;margin:0}.av.gold svg{width:100%;height:100%;display:block}.bn.gold{width:130px;height:46px;overflow:hidden;border-color:#fff3b0;margin-left:8px;box-shadow:0 0 12px #ffd23b}.bn.gold svg{width:100%;height:100%;display:block}
.fly{width:30px;height:26px;vertical-align:middle;margin-left:4px}
#p2{left:16px;bottom:262px;width:200px;padding:10px 0;background:linear-gradient(#ff3b30,#7a0010);color:#fff;border:2px solid #fff}#acc,#panel,#make{bottom:318px}
#pass2{inset:0;background:#1a0004;z-index:5;text-align:center;overflow:auto;padding-top:40px}#pass2 button{display:block;margin:8px auto;padding:10px 24px}#pc2{display:flex;flex-wrap:wrap;justify-content:center;align-items:center;gap:14px}#pc2 img{width:100px;height:167px}
.av.dark{height:46px;overflow:hidden;vertical-align:middle;border-color:#8d0000;margin:0}.av.dark svg{width:100%;height:100%;display:block}.drip{animation:drip 2.4s ease-in-out infinite alternate;transform-origin:top;transform-box:fill-box}@keyframes drip{from{transform:scaleY(.6)}to{transform:scaleY(1.15)}}
@media(max-height:500px){#p2{left:228px;bottom:122px;width:130px}#acc{bottom:12px}#panel{bottom:66px}#make{bottom:120px}}
.gunc svg{width:90px;height:54px;display:block;margin:auto;filter:drop-shadow(0 0 6px #fff)}
#wheelE{left:50%;top:50%;transform:translate(-50%,-50%);width:220px;height:220px;border-radius:50%;background:#10243ae6;border:4px solid #ffc61a;z-index:3}#wheelE button{position:absolute;width:84px;height:54px;margin:-27px 0 0 -42px;font-size:12px}
#reset{background:#e8252c;color:#fff}
#hackb{left:50%;transform:translateX(-50%);top:calc(64px + env(safe-area-inset-top,0px));background:#000;color:#39ff6a;border:2px solid #39ff6a;padding:7px 12px;z-index:3}
#hackp{inset:0;background:#001a08f2;color:#39ff6a;z-index:5;text-align:center;overflow:auto;padding-top:40px}#hackp button{display:block;margin:10px auto;padding:12px 26px}
#spy{left:50%;transform:translateX(-50%);top:calc(104px + env(safe-area-inset-top,0px));background:#000c;border-radius:10px;padding:5px 10px;font-size:12px;white-space:nowrap;pointer-events:none;z-index:6}
#adm{margin:8px auto}#adm img{width:80px;height:133px;display:block;margin:6px auto}
#br,#crate{inset:0;background:#0d1626f2;z-index:5;text-align:center;overflow:auto;padding-top:10px}#br button,#crate button{display:block;margin:8px auto;padding:8px 18px}
#brgo{width:min(280px,80vw);background:#d9251c;color:#fff;border:3px solid #ffc61a!important}#brgo svg{width:100%;max-height:42vh;border-radius:8px;display:block}#brgo b,#brgo small{display:block}#train{font-size:13px;background:#35c46a;color:#fff}
#door,#opc{left:50%;transform:translateX(-50%);bottom:110px;font-size:17px;padding:10px 20px}#leavet{right:10px;top:10px;padding:9px 14px}
#zin,#zout{display:inline-block!important}#fbn{position:absolute;left:0;right:0;top:4px;z-index:4;font-size:18px;text-shadow:0 0 4px #000}#stage.gray{filter:grayscale(.85) brightness(.75)}#sus{color:#ffcf4a}#sus button{margin:6px auto}
#rp{inset:0;background:#000;z-index:8;text-align:center;overflow:auto;padding-top:6px}#rp h2{margin:4px;font-size:16px}#rpc{width:min(94vw,125vh);border:2px solid #ff3b30;border-radius:8px}#rp p{margin:4px}#rp button{padding:9px 24px}
#arms{left:228px;bottom:208px;padding:10px 14px;background:#333c4d;color:#fff;border:2px solid #ffc61a}
#gunm{inset:0;background:#0d1626;z-index:5;text-align:center;overflow:auto;padding-top:20px}#gunm button{margin:6px;padding:8px}#gunm img{width:150px;height:84px;display:block}#gunm button.on{background:#ffc61a}
.dmg{position:fixed;z-index:3;font:900 24px system-ui;color:#ffe11b;text-shadow:0 0 3px #000,0 0 3px #000;pointer-events:none;animation:dmg .8s forwards}.dmg.h{color:#ff2a2a;font-size:30px}@keyframes dmg{to{transform:translateY(-45px);opacity:0}}
#code2{max-height:70vh;overflow:auto}#ed button{padding:7px;margin:2px}
@media(max-height:500px){#arms{bottom:172px}}
#pw{inset:0;background:#0d1626;z-index:6;text-align:center;overflow:auto;padding-top:10px}#pwl{display:flex;flex-wrap:wrap;justify-content:center;gap:10px}#pwl>div{width:160px;background:#22395e;border-radius:12px;padding:8px;font-size:12px}#pwl img{width:100px;height:167px}#pwl button{padding:9px}#pw>button{margin:8px;padding:9px 20px}
#pbtn{left:210px;bottom:140px;background:#6a2bd9}#csb{background:#1f7ae0;color:#fff}
#jump{right:122px;bottom:216px}#aim{right:190px;bottom:80px}
#letters>.card.mail{width:250px;flex-direction:row;align-items:center}#letters .pv{width:92px;overflow:hidden;font-size:38px}#letters .pv .av,#letters .pv .bn{transform:scale(.62);margin:-4px -26px!important}#letters .pv .bn{display:block}.yl{width:4px;align-self:stretch;background:#ffd21f;border-radius:2px;flex:none}.info{flex:1;font-size:12px}
#det{inset:0;background:#0d1626;z-index:6;text-align:center;overflow:auto;padding-top:20px}#dl{display:flex;flex-wrap:wrap;justify-content:center;gap:14px;align-items:center;font-size:30px}#dl img{width:110px}#det button{margin:14px;padding:10px 24px}
.av.hk{background:#06c23c;border-color:#39ff6a;margin:0;height:46px;box-shadow:0 0 14px #39ff6a}.av.hk::before,.av.hk::after{content:'';position:absolute;top:-10px;width:16px;height:24px;background:#1fe05a;border:2px solid #052e10;border-radius:50% 50% 60% 60%;z-index:2}.av.hk::before{left:-6px;transform:rotate(35deg)}.av.hk::after{right:-6px;transform:rotate(-35deg)}.av.hk svg{width:100%;height:100%;display:block;border-radius:50%}
.bn.hk{width:130px;height:46px;overflow:hidden;background:#000;border-color:#39ff6a;margin-left:8px}.bn.hk svg{width:100%;height:100%;display:block}.mx{animation:mx 2s linear infinite}@keyframes mx{from{transform:translateY(-48px)}to{transform:translateY(0)}}.sk{animation:sk 1.2s ease-in-out infinite alternate}@keyframes sk{to{opacity:.55}}
#amounts>button.pic{overflow:hidden;background:#22395e;color:#fff;border:2px solid #6f8fc4;font-size:12px}#amounts>button.pic img{width:80px;max-height:133px;display:block;margin:auto}#amounts>button.pic b{font-size:30px}
#animb{right:10px;top:calc(160px + env(safe-area-inset-top,0px));padding:9px 12px;background:#6a2bd9;color:#fff;border:2px solid #fff;font-size:13px}#xbtn{left:50%;transform:translateX(-50%);top:calc(12px + env(safe-area-inset-top,0px));padding:10px 20px;background:#d4101c;color:#fff;border:3px solid #fff}
#xm{inset:0;background:linear-gradient(#0b3d24,#07182e);z-index:5;text-align:center;overflow:auto;padding-top:30px}#xm button{margin:6px;padding:10px 20px}#xc img{width:100px;height:167px}
.av.xm,.bn.xm{overflow:hidden;border-color:#fff}.av.xm{height:46px;margin:0;background:none}.bn.xm{width:130px;height:46px;margin-left:8px}.av.xm svg,.bn.xm svg{width:100%;height:100%;display:block}
body.xmas #play,body.xmas #shop,body.xmas #bag{background:linear-gradient(#e8333f,#8d0f1c);color:#fff;border-color:#ffd54a}
</style></head><body>
<div id="dia" class="u"></div><button id="shop" class="u y">LOJA</button>
<div id="store" class="u"><button id="novas">⚡ Skin nova</button><button id="banim">🎭 Animação</button><button id="bpass">👑 Passe</button><div>▼</div><div id="wheel"><span style="left:68%;top:32%">💎 500<br>19%</span><span style="left:68%;top:68%">💎 200<br>30%</span><span style="left:32%;top:68%">💎 100<br>50%</span><span style="left:32%;top:32%"><img id="photo" alt="Skin Guardião Dourado">1%</span></div><div id="prize"></div><button id="spin" class="y"></button><button id="back">Voltar</button><p><input id="code" placeholder="Código secreto"><button id="use">Usar</button></p></div>
<button id="bag" class="u y">PERSONAGEM</button><button id="acc" class="u y">CONTA</button>
<div id="inv" class="u"><h2>Personagem</h2><button id="pwb" class="y">⚡ Poder</button><div id="items"></div><button onclick="show('inv',false)">Voltar</button></div>
<button id="mail" class="u" aria-label="Caixa de correio">📬</button><button id="panel" class="u y">PAINEL</button>
<div id="box" class="u"><h2>Caixa de correio</h2><div id="letters"></div><button onclick="show('box',false)">Voltar</button></div>
<div id="send" class="u"><h2>Painel</h2><div id="people"></div><div id="amounts"></div><p id="sent"></p><button id="go" class="y">Enviar</button><button onclick="show('send',false)">Voltar</button></div>
<button id="prof" class="u" aria-label="Meu perfil"></button>
<div id="pm" class="u"><h2>Meu perfil</h2><div id="view"></div><div id="opts"></div><button onclick="show('pm',false)">Voltar</button><button id="reset">🔄 Reiniciar minha conta</button></div>
<button id="make" class="u y">CRIAR</button><div id="load" class="u">Atualizando...</div>
<div id="bar" class="u"><button id="guib">GUI Menu</button><button id="tb">Toolbox</button><button id="cod" style="display:none">Código</button><button id="pub">Salvar</button><button id="trb">Arrumar treino</button><button id="rst" style="display:none">Reiniciar tela</button><button id="out">Sair</button></div>
<button id="up" class="u b">SUBIR</button><button id="dn" class="u b">DESCER</button><div id="tools" class="u"></div>
<div id="code2" class="u"><textarea id="src" spellcheck="false"></textarea><button id="exec">Executar</button><span id="ed"></span><input id="gal" type="file" accept="image/*" hidden><button id="del">Apagar</button><button onclick="show('code2',false)">Fechar</button></div>
<button id="amigo" class="u">➕ AMIGO</button>
<div id="fr" class="u"><h2>Amigos</h2><input id="fn" placeholder="Nome do amigo"> <button id="find">Procurar</button><div id="found"></div><h3>🟢 Jogadores (do jogo)</h3><div id="online"></div><h3>Meus amigos</h3><div id="friends"></div><button onclick="show('fr',false)">Voltar</button></div>
<div id="banned" class="u"><div style="font-size:110px;line-height:1">✖</div><h2>Você foi banido</h2><p id="until"></p><button id="other">Trocar de conta</button></div>
<div id="fp" class="u"><h2 id="fname"></h2><div id="stage"><div id="fbg" class="onlyB"></div><img id="fimg" alt="Skin do amigo"><div id="fav" class="onlyA"></div><b id="fbn"></b></div><div id="sus"></div><button onclick="show('fp',false)">Voltar</button></div>
<div id="accs" class="u"><h2>Minhas contas</h2><div id="list"></div><input id="nn" maxlength="12" placeholder="Nome da nova conta"><button id="new" class="y">Criar conta de teste</button><button onclick="show('accs',false);banScreen()">Voltar</button></div>
<div id="form" class="u"><h2>Qual é o seu nome?</h2><input id="name" maxlength="12" placeholder="Seu nome"> <button id="ok">Pôr na tela</button></div>
<button id="play" class="u y">JOGAR</button><button id="exit" class="u y">SAIR DO AVIÃO</button>
<div id="top" class="u"></div><div id="msg" class="u"></div><div id="cross" class="u">+</div>
<div id="joy" class="u"><div id="knob"></div></div>
<button id="fire" class="u b" aria-label="Atirar"><svg viewBox="0 0 24 24"><path d="M9 21h6M9 18h6V9c0-3-1.500-5-3-6-1.500 1-3 3-3 6z"/></svg>ATIRAR</button>
<button id="run" class="u b"><svg viewBox="0 0 24 24"><circle cx="15" cy="4" r="2"/><path d="M6 11l4-3 4 1 2 4 4 1M13 9l-3 6 4 3v4M10 15l-3 4H3"/></svg>CORRER</button>
<button id="ice" class="u b" style="color:#9fe8ff"><svg viewBox="0 0 24 24"><path d="M3 6h18v14H3zM3 13h18M9 6v7M15 13v7"/></svg>GELO</button>
<button id="low" class="u b"><svg viewBox="0 0 24 24"><circle cx="12" cy="5" r="2"/><path d="M12 8v5l-5 2v5M12 13l5 2-1 5"/></svg>ABAIXAR</button>
<button id="swap" class="u b">TROCAR ARMA</button><button id="aim" class="u b">MIRA</button>
<div id="life" class="u"><i id="bar2"></i></div><div id="fog" class="u"></div>
<button id="med" class="u b" aria-label="Kit médico"><svg viewBox="0 0 24 24"><rect x="2" y="6" width="20" height="15" rx="3" fill="#fff" stroke="none"/><path d="M8 6V3h8v3" /><path fill="#e8202c" stroke="none" d="M10 9h4v3h3v4h-3v3h-4v-3H7v-4h3z"/></svg><span id="nk"></span></button><div id="heal" class="u"><svg viewBox="0 0 24 24"><rect x="2" y="6" width="20" height="15" rx="3" fill="#fff" stroke="none"/><path d="M8 6V3h8v3" /><path fill="#e8202c" stroke="none" d="M10 9h4v3h3v4h-3v3h-4v-3H7v-4h3z"/></svg><div><i id="load2"></i></div>Curando...</div>
<button id="mapb" class="u">🗺️ MAPA</button><div id="team" class="u"></div><button id="drive" class="u b"></button><button id="open" class="u b">ABRIR LOJA</button>
<div id="mapa" class="u"><canvas id="mc" width="280" height="280"></canvas><div>🟥 carros 🟨 lojas ⚪ você 🟩 parceiro</div><button id="zin">➕ Aproximar</button><button id="zout">➖ Afastar</button><button onclick="show('mapa',false)">Fechar</button></div>
<div id="mk" class="u"><h2>Lojinha</h2><button id="card">💳 Cartão de reviver (sem limite)</button><button id="revive" class="y" disabled>Salvar</button><button onclick="show('mk',false)">Fechar</button></div>
<div id="mode" class="u"><h2>Como quer jogar?</h2><button id="solo" class="y">Jogar sozinho</button><button id="duo" class="y">Jogar com 2</button><div id="squad"></div><button onclick="show('mode',false)">Voltar</button></div>
<div id="slots" class="u"><button></button><button></button><button></button><button></button></div>
<button id="ranked" class="u">🏆 BR RANQUEADA</button><button id="rank" class="u"></button>
<div id="ranks" class="u"><h2>Patentes</h2><div id="rl"></div><button onclick="show('ranks',false)">Voltar</button></div>
<div id="skins" class="u"><h2>Skins novas</h2><div id="sk"></div><button onclick="show('skins',false);bank()">Voltar</button></div><img id="pface" class="u" alt="Meu parceiro">
<div id="again" class="u"><h2 id="who"></h2><button id="rev" class="y">Reviver</button><button id="watchb">Assistir</button></div><button id="quit" class="u">Sair da partida</button>
<div id="pass" class="u"><h2>👑 Passe 1</h2><div id="pc"></div><button id="buy" class="y"></button><button onclick="show('pass',false)">Voltar</button></div>
<div id="emo" class="u"><button id="e1">👑 Trono</button><button id="e2">🚩 Bandeira</button><button id="e0">Fechar</button></div>
<button id="p2" class="u">🔥 PASSE 2</button><div id="pass2" class="u"><h2>🔥 Passe 2</h2><div id="pc2"></div><button id="buy2" class="y"></button><button onclick="show('pass2',false)">Voltar</button></div>
<div id="wheelE" class="u"></div>
<button id="hackb" class="u">💀 HACK</button><div id="spy" class="u"></div>
<div id="hackp" class="u"><h2>💀 Painel de hack</h2><button id="hk">Matar todo mundo</button><button id="he">Pegar Elite</button><p id="hm">Cuidado: o Admin pode ver.</p><button onclick="show('hackp',false)">Fechar</button></div>
<div id="br" class="u"><button id="brgo"><svg viewBox="0 0 200 120"><rect width="200" height="120" fill="#1673d1"/><path fill="#68b453" d="M20 30L70 8l60 6 52 26-8 52-58 22-70-8-32-40z"/><path stroke="#d9c58a" stroke-width="5" fill="none" d="M15 70Q70 40 110 70T190 55M100 10v105"/><g fill="#2f7a46"><circle cx="50" cy="35" r="8"/><circle cx="62" cy="88" r="10"/><circle cx="150" cy="80" r="9"/><circle cx="140" cy="32" r="7"/></g><g fill="#b5473a"><path d="M80 40h16v12H80zM118 82h16v12h-16zM45 60h12v10H45z"/></g></svg><b>🏆 BR RANQUEADA</b><small>Mapa da partida: toque para jogar</small></button><button id="train">🎯 Treinamento</button><button id="csb">⚔️ CS 5 contra 5</button><button onclick="show('br',false)">Voltar</button></div>
<div id="crate" class="u"><h2>📦 Caixa de armas</h2><button id="w1">Rifle</button><button id="w2">Sniper</button><button onclick="show('crate',false)">Fechar</button></div>
<button id="door" class="u y">ENTRAR</button><button id="opc" class="u y">ABRIR CAIXA</button><button id="leavet" class="u">Sair do treino</button>
<div id="rp" class="u"><h2 id="rpn"></h2><canvas id="rpc" width="320" height="190"></canvas><p id="rpw"></p><button id="rpx">Fechar</button></div>
<button id="arms" class="u">🔫 ARMAS</button><div id="gunm" class="u"><h2>Minhas armas</h2><div id="gl"></div><button id="gib">🧊 Gelo</button><h3 id="gt"></h3><div id="gsk"></div><button onclick="show('gunm',false)">Voltar</button></div>
<div id="ko" class="u"><svg viewBox="0 0 96 52" fill="none" stroke="#000" stroke-width="7" stroke-linecap="round"><circle cx="76" cy="17" r="8" fill="#000" stroke="none"/><path d="M63 25L36 31M62 27l8 19h12M54 28l-4 18h-10M36 31L22 45H6M37 31L20 34"/></svg></div>
<div id="pw" class="u"><h2>⚡ Poderes</h2><div id="pwl"></div><button onclick="show('pw',false)">Voltar</button></div><button id="pbtn" class="u b"></button>
<button id="jump" class="u b">⤴️<br>PULAR</button><div id="det" class="u"><h2 id="dt"></h2><div id="dl"></div><button onclick="show('det',false)">Fechar</button></div>
<button id="animb" class="u">🎭 Minhas animações</button><button id="xbtn" class="u">🎄 NATAL</button><div id="xm" class="u"><h2>🎄 Natal</h2><div id="xc"></div><button onclick="show('xm',false);bank()">Voltar</button></div>
<div id="end" class="u"><p id="res"></p><button class="y" onclick="try{sessionStorage.uqhome=1}catch(e){}location.reload()">Voltar ao início</button></div>
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script>
const $=i=>document.getElementById(i),show=(i,v=true)=>$(i).style.display=v?'block':'none';
const T=THREE,R=Math.random,sc=new T.Scene(),cam=new T.PerspectiveCamera(65,1,.5,1800),rd=new T.WebGLRenderer({antialias:true});
document.body.prepend(rd.domElement);rd.setPixelRatio(Math.min(devicePixelRatio,2));
function size(){rd.setSize(innerWidth,innerHeight);cam.aspect=innerWidth/innerHeight;cam.updateProjectionMatrix()}addEventListener('resize',size);size();
sc.background=new T.Color(0x8fd0f5);sc.fog=new T.Fog(0x8fd0f5,250,900);
sc.add(new T.HemisphereLight(0xffffff,0x4a6b3a,.85));const sun=new T.DirectionalLight(0xfff0d0,.7);sun.position.set(1,2,1);sc.add(sun);
const mats={},M=c=>mats[c]||(mats[c]=new T.MeshLambertMaterial({color:c}));
function add(p,g,c,x=0,y=0,z=0){const m=new T.Mesh(g,M(c));m.position.set(x,y,z);p.add(m);return m}
const cyl=(a,b,h)=>new T.CylinderGeometry(a,b,h,10),ball=r=>new T.SphereGeometry(r,14,10),box=(x,y,z)=>new T.BoxGeometry(x,y,z);
add(sc,new T.CircleGeometry(850,80),0x68b453).rotation.x=-Math.PI/2;


function gun(sniper){const g=new T.Group(),body=sniper?0x3f5a3a:0x2b2f38;
add(g,box(.18,.26,.9),body);add(g,cyl(.05,.05,sniper?1.500:.8),0x15171c,0,.04,sniper?1.150:.8).rotation.x=Math.PI/2;
add(g,box(.14,.3,.45),0x9a6335,0,-.08,-.62).rotation.x=-.25;add(g,box(.12,.34,.16),0x9a6335,0,-.26,-.18).rotation.x=.3;
if(sniper){add(g,cyl(.1,.1,.6),0x15171c,0,.25,.1).rotation.x=Math.PI/2;add(g,ball(.08),0x55ccff,0,.25,.42)}
else{add(g,box(.13,.42,.2),0xd98a1f,0,-.3,.2).rotation.x=-.35;add(g,box(.06,.08,.5),0xd98a1f,0,.18,0)}add(g,box(.2,.08,.7),0x596273,0,.14,.3);add(g,cyl(.08,.08,.2),0x596273,0,.04,sniper?1.950:1.250).rotation.x=Math.PI/2;add(g,box(.04,.14,.05),0x15171c,0,.22,sniper?.6:.55);return g}
function person(shirt){const g=new T.Group(),b=new T.Group();g.add(b);const skin=0xd99a6c;
add(b,cyl(.45,.36,1),shirt,0,1.550);add(b,cyl(.37,.38,.25),0x222a3a,0,1);add(b,ball(.38),skin,0,2.450);
for(const s of[-1,1]){add(b,ball(.05),0x111111,s*.13,2.500,.35)}
add(b,box(.74,.62,.2),0x3d4a2f,0,1.620,.34);for(const s of[-.22,0,.22])add(b,box(.17,.22,.1),0x2a331f,s,1.400,.47);add(b,box(.66,.75,.34),0x4a3b28,0,1.650,-.52);add(b,cyl(.4,.4,.12),0x15171c,0,1.130);add(b,box(.14,.1,.06),0xffc61a,0,1.130,.41);add(b,cyl(.15,.17,.2),skin,0,2.080);add(b,ball(.39),0x2b1a10,0,2.500,-.08);add(b,box(.2,.04,.05),0x5a2a1a,0,2.300,.36);add(b,ball(.06),skin,0,2.400,.38);for(const s of[-1,1]){add(b,box(.14,.04,.05),0x2b1a10,s*.13,2.590,.36);add(b,ball(.21),0x3d4a2f,s*.5,1.980)}
add(b,new T.SphereGeometry(.41,14,8,0,7,0,1.500),0xe5322d,0,2.550);add(b,box(.42,.06,.36),0xe5322d,0,2.580,-.48).rotation.x=-.15;
const limb=(x,y,c,e)=>{const p=new T.Group();p.position.set(x,y,0);b.add(p);add(p,cyl(.14,.12,.95),c,0,-.45);add(p,ball(.16),e,0,-.95,.03);return p};
const boots=p=>{add(p,box(.3,.24,.46),0x3a2a1c,0,-.93,.08);add(p,box(.26,.2,.1),0x15171c,0,-.45,.11)};
g.arms=[limb(-.57,1.950,shirt,skin),limb(.57,1.950,shirt,skin)];g.legs=[limb(-.22,.98,0x2c3b57,0x1a1a1a),limb(.22,.98,0x2c3b57,0x1a1a1a)];g.legs.forEach(boots);
const ch=new T.Group();add(ch,new T.SphereGeometry(2.400,16,6,0,7,0,1.100),0xffa21f,0,4.200);
for(const s of[-1,1]){const l=add(ch,cyl(.02,.02,2.900),0xffffff,s*1.350,3.900);l.rotation.z=-s*.55}ch.visible=false;g.add(ch);for(const x of[-.14,.14]){add(b,ball(.085),0xffffff,x,2.5,.32);add(b,ball(.045),0x3a2412,x,2.5,.39)}add(b,new T.TorusGeometry(.09,.022,6,12,3.14),0x7a2d20,0,2.32,.36).rotation.z=Math.PI;for(const x of[-.37,.37])add(b,ball(.09),skin,x,2.45,0);for(const[x,y]of[[-.25,2.66],[-.08,2.7],[.1,2.69],[.26,2.64]])add(b,ball(.1),0x2b1a10,x,y,.27);add(b,new T.TorusGeometry(.2,.055,8,16),shirt,0,2.04).rotation.x=Math.PI/2;for(const x of[-.2,.2])add(b,box(.05,.7,.05),0x15171c,x,1.8,.46);
for(const a of g.arms){add(a,ball(.18),shirt,0,0);add(a,cyl(.135,.135,.2),0x15171c,0,-.78);add(a,ball(.175),0x222222,0,-.97,.03)}for(const l of g.legs){add(l,ball(.17),0x222a3a,0,-.5,.04);add(l,box(.33,.08,.5),0xf2f2f2,0,-1.02,.09)}g.body=b;g.chute=ch;sc.add(g);return g}
const plane=new T.Group();sc.add(plane);
const P=0x66715a,W=0x565f4c;add(plane,cyl(3,3,18),P).rotation.x=Math.PI/2;add(plane,ball(3),P,0,0,9).scale.z=1.500;add(plane,cyl(3,1,9),P,0,.8,-13).rotation.x=Math.PI/2;add(plane,box(3.600,1,1),0x1c2b3a,0,1.500,12);add(plane,box(36,.45,4.500),W,0,2.600,1);add(plane,box(13,.35,3),W,0,2,-15.500);add(plane,box(.4,7,3.500),W,0,5,-15.500);add(plane,box(3.500,.3,5),0x2a2f26,0,-2.600,-11).rotation.x=.3;for(const s of[-1,1])for(let i=-3;i<5;i++)add(plane,ball(.35),0x9fd8ff,s*2.900,.8,i*2);
const props=[];for(const x of[-14,-8,8,14]){add(plane,cyl(.9,.75,4),0x3d4438,x,2,3).rotation.x=Math.PI/2;const h=new T.Group();h.position.set(x,2,5.300);plane.add(h);add(h,ball(.45),0x15171c);add(h,box(4.200,.25,.1),0x222222);add(h,box(.25,4.200,.1),0x222222);props.push(h)}
const flames=[];for(const x of[-8,8]){const f=new T.Mesh(new T.ConeGeometry(1,6,10),new T.MeshBasicMaterial({color:0xff7b00}));f.rotation.x=-Math.PI/2;f.position.set(x,2,-2);plane.add(f);flames.push(f)}
plane.position.set(0,130,-650);plane.visible=false;
const mk=(o,name)=>Object.assign(o,{name,hp:100,st:'plane',gun:null,cd:0,alive:true});
const me=mk(person(0x1f7ae0),'');me.guns=[];
const npcs=[...Array(30)].map((_,i)=>{const n=mk(person([0x8e44ad,0x16a085,0xd35400,0x7f8c8d,0xc0392b][i%5]),'NPC '+(i+1));n.visible=false;n.jump=1+R()*11;n.tx=R()*1200-600;n.tz=R()*1200-600;return n});
const loot=[...Array(230)].map((_,i)=>{const s=i%4==0,g=gun(s);g.sniper=s;g.position.set(R()*1300-650,1,R()*1300-650);const r=add(g,new T.TorusGeometry(.9,.07,6,20),s?0x55ccff:0xffc61a,0,-.7);r.rotation.x=Math.PI/2;g.scale.set(1.300,1.300,1.300);sc.add(g);return g});
let pal=null,state='lobby',yaw=0,pitch=0,kills=0,clock=0,low=false,zoom=false,iceWait=0;var solid;const walls=[],tracers=[],key={},joy={x:0,y:0};
function equip(p,s){if(p.held)p.body.remove(p.held);p.gun=s?'sniper':'rifle';p.held=gun(s);if(p==me&&skinOn(s))shine(p.held,s);p.held.position.set(.28,1.420,.72);p.held.scale.set(1.200,1.200,1.200);p.body.add(p.held)}
function say(t){$('msg').textContent=t;if(t==me.name&&save.pass)$('msg').insertAdjacentHTML('beforeend',' '+FLY);if(t==me.name&&save.dolphin)$('msg').insertAdjacentHTML('beforeend',' '+DOL+' <i class="ex">Exclusivo</i>')}
show('form');try{$('name').value=localStorage.getItem('uq')||''}catch(e){}
me.visible=false;
const ped=add(sc,cyl(1.700,2,.3),0x8a4dff,0,-.1,0);ped.visible=false;
$('ok').onclick=()=>{me.name=$('name').value.trim()||'Jogador';setTimeout(banScreen);try{localStorage.setItem('uq',me.name)}catch(e){}me.visible=true;ped.visible=true;sc.background.set(0x3b2a6e);sc.fog.color.set(0x3b2a6e);show('form',false);for(const i of['play','shop','bag','dia','mail','prof','amigo','ranked','rank','p2','arms'])show(i);if(db.code){show('acc');show('panel');show('make');show('make')}save.name=me.name;bank();apply();say(me.name)};
const fresh=name=>({name,dia:500,spins:2,skin:false});let db,rot=0;try{db=JSON.parse(localStorage.getItem('uqdb'))}catch(e){}
if(!db){let old;try{old=JSON.parse(localStorage.getItem('uqs'))}catch(e){}db={cur:0,code:false,acc:[old||fresh('')]}}
if(!db.v3){db={v2:1,v3:1,cur:0,code:false,acc:[fresh('')]};try{for(const k of['uq','uqs','uqdb'])localStorage.removeItem(k);localStorage.setItem('uqdb',JSON.stringify(db))}catch(e){}$('name').value=''}
if(!db.v2){db.v2=1;db.code=false}
let save=db.acc[db.cur];if(save.name)$('name').value=save.name;
const fig=(extra,arms)=>'<svg viewBox="0 0 40 40" fill="none" stroke="#b45cff" stroke-width="4" stroke-linecap="round">'+'<circle cx="20" cy="9" r="5" fill="#b45cff"/><path d="M20 15v12'+arms+'"/>'+extra+'</svg>';
const RAISE=fig('','M20 27l-6 10M20 27l6 10M20 18l-8 8M20 18l9-13');
const WALK=fig('<path d="M31 22l8-17M28 19l8 4" stroke="#eee" stroke-width="2.5"/>','M20 27l-11 6 2 6M20 27l9 3-1 9M20 18l-10-4M20 18l11 4');
const BADGE='<span class="badge"><svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="12" fill="#000"/><path d="M6 8l3 2M18 8l-3 2M7 15q5 5 10 0" stroke="#fff" stroke-width="2" fill="none"/></svg>✅</span>';
const FIST='<svg viewBox="0 0 40 40"><g fill="#e8202c" stroke="#fff" stroke-width="1.5"><path d="M13 30h15v8H13z"/><rect x="8" y="10" width="7" height="14" rx="3.5"/><rect x="15" y="8" width="7" height="15" rx="3.5"/><rect x="22" y="9" width="7" height="14" rx="3.5"/><rect x="29" y="11" width="6" height="13" rx="3"/><path d="M8 21h27v5q-2 6-9 6H15q-7-2-7-11z"/><path d="M8 22q10-3 17 2l-3 4q-6-3-12-1z"/></g></svg>';
const FOREST='<svg viewBox="0 0 130 36" preserveAspectRatio="xMidYMid slice"><path fill="#12351f" d="M0 0h130v36H0z"/><path fill="#2f8a46" d="M2 32L14 6l12 26zM30 32l9-20 9 20zM62 32L74 3l12 29zM90 32l10-22 10 22zM108 32l12-27 12 27z"/><path fill="#5a3a22" d="M0 31h130v5H0z"/><g stroke="#3fa9ff" stroke-width="3" stroke-linecap="round" fill="none"><path d="M26 19v9M26 28l-5 6M26 28l6 6M26 21h11"/></g><circle cx="26" cy="14" r="4.5" fill="#d99a6c"/><path fill="#1b1b1b" d="M20 13l1-7 3 3 3-5 2 5 4-2-2 6-4-3z"/><circle class="orb" cx="40" cy="21" r="5" fill="#ffd54a"/><path class="beam" fill="#ff5a2a" stroke="#ffe36b" stroke-width="2" d="M40 17h90v8H40z"/></svg>';
const DOL='<svg class="dolb" viewBox="0 0 32 32"><path fill="#1e9bff" stroke="#fff" stroke-width="1.5" d="M3 27q0-6 4-11Q11 8 19 8l2-6q4 3 4 7 3 2 6 6l-6 1q-2 6-9 6l-3 5-1-6q-3 0-5 3l-1 6-3-3z"/><path fill="none" stroke="#fff" stroke-width="2.5" d="M11 15l3 3 6-6"/></svg>';
const hero='<path fill="#5b1fa8" d="M-2-6L-9 8l8-3z"/><path stroke="#1b1b2e" stroke-width="3.5" stroke-linecap="round" fill="none" d="M0-5v8l-3 7M0 3l4 7"/><circle cy="-9" r="4" fill="#d99a6c"/><path fill="#ffd21f" d="M-4-11h8v3h-8z"/>';
const NOITE='<svg viewBox="0 0 150 56" preserveAspectRatio="xMidYMid slice"><path fill="#05060d" d="M0 0h150v56H0z"/><circle cx="132" cy="11" r="6" fill="#f4f1c9"/><path fill="#171b30" d="M0 48V18h16v12h10V10h18v26h12V22h20v16h10V14h16v22h12V24h18v14h18v10z"/><path stroke="#ffd95a" stroke-width="2" stroke-dasharray="2 5" d="M5 24h8M29 16h13M29 24h13M61 28h13M91 20h11M121 30h11"/><path fill="#333" d="M0 48h150v8H0z"/><text x="5" y="11" fill="#fff" font-size="10" font-weight="900">ADMIN</text><g class="thief"><path stroke="#ddd" stroke-width="3.5" stroke-linecap="round" fill="none" d="M0-5v8l-5 7M0 3l5 7M0-2l7 3"/><circle cy="-9" r="4" fill="#d99a6c"/><path fill="#111" stroke="#fff" stroke-width=".5" d="M-4-11h8v3h-8z"/><circle cx="-6" cy="-1" r="4.5" fill="#9a7a3a"/></g><g class="hero">'+hero+'<path stroke="#1b1b2e" stroke-width="3.5" d="M0-3h-10"/><circle cx="-11" cy="-3" r="2.5" fill="#d99a6c"/></g></svg>';
const RIO='<svg viewBox="0 0 40 40" overflow="visible"><circle cx="20" cy="20" r="20" fill="#7fd0ff"/><path fill="#2f7a46" d="M2 29q3-9 8-6 2-17 9-15 6 4 6 20l5-9q6 1 8 10z"/><path fill="#1673d1" d="M1.5 28h37A20 20 0 011.500 28z"/><g class="br"><path fill="#139a43" stroke="#fff" d="M11 14l7-3 4 3 5-1 8 7-4 3-2 7-6 7-3-4 2-4-6-3-1-4-6-1z"/><path fill="#ffd91a" d="M13 20l10-6 10 6-10 7z"/><circle cx="23" cy="20" r="3.500" fill="#1d3f9a"/></g><g class="swing"><path class="rope" stroke="#fff" stroke-width="1.5" d="M20-60V-14"/><g transform="translate(20 0)">'+hero+'<path class="arm" stroke="#1b1b2e" stroke-width="3" stroke-linecap="round" d="M0-4V-17"/></g></g></svg>';
function draw(p,u=save){p.textContent='';const A=+u.eqA||0,B=+u.eqB||0;
const a=el('span',p,A==2?'':(u.name||'?')[0].toUpperCase(),['av','av ver','av adm','av red','av tit','av tit dol','av noite','av elite','av gold','av dark','av hk'][A]),b=el('span',p,['Comum','Verificado','','','','','','','','',''][B],['bn','bn ver','bn adm','bn red','bn tit','bn tit','bn noite','bn elite','bn gold','bn tit','bn hk'][B]);
if(A==2)a.innerHTML=RAISE;if(B==2)b.innerHTML=WALK;if(A==3)a.innerHTML=FIST;if(B==3)b.innerHTML=FOREST;if(A==4)a.innerHTML='<canvas class="tit" data-k="0" width="160" height="160"></canvas>';if(B==4)b.innerHTML='<canvas class="tit" data-k="1" width="300" height="112"></canvas>';if(A==5)a.innerHTML='<canvas class="tit" data-k="2" width="160" height="160"></canvas><i class="ex">Exclusivo</i>';if(B==5)b.innerHTML='<canvas class="tit" data-k="3" width="300" height="112"></canvas><i class="ex">Exclusivo</i>';
if(A==6)a.innerHTML=RIO;if(B==6)b.innerHTML=NOITE;if(A==7)a.innerHTML=emblem(6);if(B==7)b.innerHTML=emblem(6)+' <b>ELITE</b>';if(A==10)a.innerHTML=SKULL;if(B==10)b.innerHTML=MATRIX;if(A==9)a.innerHTML=DARK;if(B==9)b.innerHTML='<canvas class="tit" data-k="4" width="300" height="112"></canvas>';if(A==8)a.innerHTML=GOLDA;if(B==8)b.innerHTML=GOLDB;if(u.pass)p.insertAdjacentHTML('beforeend',FLY);if(u.admin)p.insertAdjacentHTML('beforeend',BADGE);if(u.banX)a.insertAdjacentHTML('beforeend','<i class="x">✖</i>')}
function prof(){draw($('view'));const O=$('opts');O.textContent='';if(!save.ver&&!save.admin&&!save.punch&&!save.titan&&!save.dolphin&&!save.noite&&!save.elite&&!save.pass&&!save.pro&&!save.hx)el('p',O,'Você ainda não tem nenhuma foto ou banner especial.');
const tb=el('div',O,'');for(const[k,n]of[['eqA','Foto'],['eqB','Banner']]){const t=el('button',tb,(tab==k?'● ':'')+n,'tab');t.onclick=()=>{tab=k;prof()}}for(const k of[tab]){['Comum','Verificado','Admin que ajudou','Soco Vermelho','Titã de Cristal','Golfinho','ADMIN Noturno','Elite','Passe de Ouro','Passe 2 Pro','Admin Hack'].forEach((t,v)=>{const has=[true,save.ver,save.admin,save.punch,save.titan,save.dolphin,save.noite,save.elite,save.pass,save.pro,save.hx][v],c=el('button',O,((+save[k]||0)==v?'✔ ':'')+t+(has?'':' 🔒'),has?'':'lock');draw(el('div',c,'',k=='eqA'?'onlyA':'onlyB'),{name:save.name,eqA:v,eqB:v});c.disabled=!has;c.onclick=()=>{save[k]=v;bank();prof()}})}}
$('prof').onclick=()=>{tab='eqA';prof();show('pm')};
function bank(){rewards();rankUI();if(state=='lobby'&&me.name)say(me.name);if(!save.gift){save.gift=true;(save.mail=save.mail||[]).push({from:'Jogo',v:'shirts',got:false})}paint();draw($('prof'));$('mail').style.background=(save.mail||[]).some(m=>!m.got)?'#e8252c':'#dfe9f5';try{localStorage.setItem('uqdb',JSON.stringify(db))}catch(e){}$('dia').textContent='💎 '+save.dia;$('spin').textContent=save.spins?'Girar grátis ('+save.spins+')':'Giros usados';$('spin').disabled=!save.spins}
function gold(p){const b=new T.Group(),G=0xffc61a;p.body.add(b);add(b,box(.82,.75,.22),G,0,1.650,.39);add(b,ball(.14),0x55eeff,0,1.720,.5);add(b,new T.SphereGeometry(.46,14,8,0,7,0,1.600),G,0,2.580);add(b,box(.62,.14,.1),0x55eeff,0,2.500,.4);add(b,box(.95,1.500,.07),0xb01e3c,0,1.300,-.74).rotation.x=.15;for(const s of[-1,1])add(b,ball(.27),G,s*.53,2);return b}
me.gold=gold(me);me.gold.visible=save.skin;
$('bag').onclick=()=>{$('items').textContent=save.skin?'Skin Guardião Dourado (equipada)':'Você ainda não tem nada.';show('inv')};
$('use').onclick=()=>{if($('code').value.replace(/\s/g,'').toLowerCase()!='roblox157'){$('prize').textContent='Código errado';return}db.code=true;bank();show('acc');show('panel');$('prize').textContent='Código certo! O botão CONTA apareceu.'};
function el(tag,p,text,cls){const e=document.createElement(tag);e.textContent=text;if(cls)e.className=cls;p.append(e);return e}
function letters(){const L=$('letters');L.textContent='';const all=save.mail||[];if(!all.length)el('p',L,'Ninguém enviou nada ainda.');
for(const m of [...all].reverse()){const c=el('div',L,'',m.got?'card got':'card');el('div',c,RW[m.v]?'🎁':m.v=='friend'?'🤝':m.v=='noite'?'🌃':m.v=='dolphin'?'🐬':m.v=='titan'?'🗿':m.v=='punch'?'👊':m.v=='shirts'?'👕':m.v=='admin'?'⚫':m.v=='upd'?'🛠️':m.v=='ver'?'✅':'💎');el('div',c,'De: '+m.from);el('div',c,RW[m.v]?RW[m.v]:m.v=='friend'?'Pedido de amizade':m.v=='noite'?'ADMIN Noturno (o mais exclusivo)':m.v=='dolphin'?'Golfinho (exclusivo)':m.v=='titan'?'Titã de Cristal (super raro)':m.v=='punch'?'Soco Vermelho (foto e banner)':m.v=='shirts'?'7 camisetas coloridas':m.v=='admin'?'Admin que ajudou':m.v=='upd'?'Nova atualização do mapa':m.v=='ver'?'Verificado (foto e banner)':m.v+' diamantes');const b=el('button',c,m.got?'Recebido':m.v=='friend'?'Aceitar':m.v=='upd'||m.v=='xmas'?'Atualizar':m.v=='ev'?'Aceitar':'Receber','y');b.disabled=m.got;b.onclick=()=>{if(m.got)return;m.got=true;if(m.v=='upd'){save.map=db.upd;bank();show('load');setTimeout(()=>location.reload(),2500);return}if(m.v=='friend'){addF(save,m.from);const o=db.acc.find(a=>a.name==m.from);if(o)addF(o,save.name)}else if(m.v=='ev'){save.evDay=new Date().setHours(24,0,0,0)}else if(m.v=='xmas'){save.xmas=true;(save.mail=save.mail||[]).push({from:'Feliz Natal! 🎅',v:500,got:false});show('load');setTimeout(()=>{show('load',false);letters()},2000)}else if(RW[m.v])save[m.v]=true;else if(m.v=='noite')save.noite=true;else if(m.v=='dolphin')save.dolphin=true;else if(m.v=='titan')save.titan=true;else if(m.v=='punch')save.punch=true;else if(m.v=='shirts')save.shirts=true;else if(m.v=='ver')save.ver=true;else if(m.v=='admin')save.admin=true;else save.dia+=m.v;bank();letters()}}}
$('mail').onclick=()=>{letters();show('box')};
let to=null,amount=0,sv=false,sa=false,sp=false,st=false,sg=false,sn=false;
function panel(){const P=$('people'),A=$('amounts');P.textContent=A.textContent='';if(db.acc.length<2)el('p',P,'Crie outra conta no botão CONTA primeiro.');
db.acc.forEach((a,i)=>{const b=el('button',P,'','who'+(to==i?' on':''));el('img',b,'').src=snap(a.skin,shirtOf(a));const t=el('span',b,a.name+(i==db.cur?' (eu)':''));el('small',t,a.skin?'Skin: Guardião Dourado':'Skin: Padrão');draw(el('div',t,''),a);if(left(a))el('small',t,'🚫 Banido: '+(a.ban>=8e15?'permanente':left(a)+' dia(s)'));b.onclick=()=>{to=i;amount=0;sv=sa=sp=st=sg=sn=false;$('sent').textContent='';panel()}});
if(to!=null){for(const v of[100,500,1000,5000])el('button',A,(amount==v?'✔ ':'')+'💎 '+v).onclick=()=>{amount=amount==v?0:v;$('sent').textContent='';panel()};el('button',A,(sv?'✔ ':'')+'✅ Verificado').onclick=()=>{sv=!sv;$('sent').textContent='';panel()};draw(el('div',A.lastChild,''),{name:db.acc[to].name,eqA:1,eqB:1});const x=el('button',A,(sa?'✔ ':'')+'Admin que ajudou ');x.insertAdjacentHTML('beforeend',BADGE);draw(el('div',x,''),{name:db.acc[to].name,eqA:2,eqB:2});x.onclick=()=>{sa=!sa;$('sent').textContent='';panel()};const y=el('button',A,(sp?'✔ ':'')+'Soco Vermelho');draw(el('div',y,''),{name:db.acc[to].name,eqA:3,eqB:3});y.onclick=()=>{sp=!sp;$('sent').textContent='';panel()};const ok=Date.now()<db.limit,w=el('button',A,ok?(st?'✔ ':'')+'💎 Titã de Cristal (só hoje!)':'Titã de Cristal: acabou');w.disabled=!ok;draw(el('div',w,''),{name:db.acc[to].name,eqA:4,eqB:4});w.onclick=()=>{st=!st;$('sent').textContent='';panel()};const z=el('button',A,(sg?'✔ ':'')+'🐬 Golfinho (exclusivo)');draw(el('div',z,''),{name:db.acc[to].name,eqA:5,eqB:5});z.onclick=()=>{sg=!sg;$('sent').textContent='';panel()};const q=el('button',A,(sn?'✔ ':'')+'⬛ ADMIN Noturno');draw(el('div',q,''),{name:db.acc[to].name,eqA:6,eqB:6});q.onclick=()=>{sn=!sn;$('sent').textContent='';panel()};el('h3',A,'Patente');RK.forEach((r,i)=>{const a=db.acc[to],b=el('button',A,'','rk');b.innerHTML=emblem(i)+'<br>'+r[0];if(RK.filter(x=>(a.pts||0)>=x[1]).pop()==r)b.style.borderColor='#ffc61a';b.onclick=()=>{a.pts=r[1];bank();panel();$('sent').textContent='Patente alterada para '+r[0]}});for(const v of['ig','ir'])(()=>{const b=el('button',A,'','pic');el('img',b,'').src=icePic(v[1]);el('div',b,RW[v]);return b})().onclick=()=>{const a=db.acc[to];(a.mail=a.mail||[]).push({from:save.name,v,got:false});bank();$('sent').textContent=RW[v]+' enviado!'};el('h3',A,'Enviar qualquer coisa');for(const v of['hx','skin','rich','f1','f2','pro','pass','elite','tD','tM','shirts'])(()=>{const b=el('button',A,'','pic');if(v=='shirts')el('img',b,'').src=pic({shirts:true,shirt:0,eq:{}});else showImgs(b,{v},false);el('div',b,v=='shirts'?'7 camisetas':v=='elite'?'Elite':RW[v]);return b})().onclick=()=>{const a=db.acc[to];(a.mail=a.mail||[]).push({from:save.name,v,got:false});bank();$('sent').textContent='Enviado!'};if(to!=db.cur)banUI(A,db.acc[to])}}
$('panel').onclick=()=>{to=null;amount=0;sv=sa=sp=st=sg=sn=false;$('sent').textContent='';panel();show('send')};
$('go').onclick=()=>{if(to==null||!(amount||sv||sa||sp||st||sg||sn)){$('sent').textContent='Escolha a pessoa e o presente';return}const m=db.acc[to].mail||(db.acc[to].mail=[]);for(const v of[amount,sv&&'ver',sa&&'admin',sp&&'punch',st&&Date.now()<db.limit&&'titan',sg&&'dolphin',sn&&'noite'])if(v)m.push({from:save.name,v,got:false});bank();amount=0;sv=sa=sp=st=sg=sn=false;panel();$('sent').textContent='Já foi enviado!'};
function use(i){db.cur=i;save=db.acc[i];me.name=save.name;me.gold.visible=save.skin;noPal();banScreen();bank();apply();say(me.name);list()}
function list(){$('list').textContent='';db.acc.forEach((a,i)=>{const e=document.createElement('button');e.textContent=(i?'Teste: ':'Conta real: ')+a.name+' | 💎 '+a.dia+(i==db.cur?' ✔':'');e.onclick=()=>use(i);$('list').append(e)})}
$('acc').onclick=()=>{list();show('accs')};$('new').onclick=()=>{db.acc.push(fresh($('nn').value.trim()||'Teste '+db.acc.length));use(db.acc.length-1)};
function snap(g){const s=new T.Scene(),p=person(0x222a3a);if(g)gold(p);p.rotation.y=.35;s.add(p);s.background=new T.Color(0x243b63);s.add(new T.HemisphereLight(0xffffff,0x555555,1.100));const c=new T.PerspectiveCamera(40,cam.aspect,.1,50);c.position.set(0,1.800,7);c.lookAt(0,1.600,0);rd.render(s,c);return rd.domElement.toDataURL()}
function photo(){$('photo').src=snap(true)}
$('shop').onclick=()=>{photo();bank();$('prize').textContent='';show('store')};$('back').onclick=()=>show('store',false);
$('spin').onclick=()=>{if(!save.spins)return;save.spins--;const n=R()*100,won=n>=99,v=n<19?500:n<49?200:100;if(won){save.skin=true;save.eq={h:'gold',s:'gold',p:'gold'}}else save.dia+=v;
const slot=won?3:n<19?0:n<49?1:2;rot=Math.ceil(rot/360)*360+1800-(slot*90+15+R()*60);$('wheel').style.transform='rotate('+rot+'deg)';bank();$('spin').disabled=$('back').disabled=true;$('dia').style.visibility='hidden';$('prize').textContent='Girando...';
setTimeout(()=>{$('prize').textContent=won?'Você ganhou a skin Guardião Dourado!':'Você ganhou '+v+' diamantes!';$('dia').style.visibility='';$('back').disabled=false;bank()},3100)};
$('play').onclick=()=>{state='plane';for(const i of['play','shop','bag','acc','dia','mail','panel','prof','make','amigo','ranked','rank','p2','arms'])show(i,false);ped.visible=false;sc.background.set(0x8fd0f5);sc.fog.color.set(0x8fd0f5);show('exit');show('top');me.visible=false;plane.visible=true;say('Aperte para saltar')};
function leave(){if(me.st!='plane')return;state='game';me.st='fall';me.visible=true;me.position.copy(plane.position);show('exit',false);show('joy');say('Use o controle para escolher onde cair')}
$('exit').onclick=leave;
function hud(){if(cs)return;$('top').textContent='Vivos '+(1+npcs.filter(n=>n.alive).length+(pal&&pal.alive?1:0))+'  |  Abates '+kills}
function blocked(a,b){const side=(p,q,r)=>(q.x-p.x)*(r.z-p.z)-(q.z-p.z)*(r.x-p.x);return [...walls,...(solid||[])].some(w=>side(a,b,w.a)*side(a,b,w.b)<0&&side(w.a,w.b,a)*side(w.a,w.b,b)<0)}
function shot(a,b){const up=new T.Vector3(0,1.600,0),g=new T.BufferGeometry().setFromPoints([a.position.clone().add(up),b.clone().add(up)]),l=new T.Line(g,new T.LineBasicMaterial({color:0xffee55}));sc.add(l);tracers.push([l,.08])}
function hurt(t,d,by){if(t===me&&me.wood>0)return;t.hp-=d;if(t.hp>0||!t.alive)return;t.alive=false;t.visible=false;if(t===pal)say('💀 '+t.name+' morreu! Reviva em uma lojinha');if(by==me){kills++;say('Você eliminou '+t.name+(ranked?'  +20 pontos':''))}
if(t==me)died(by);else if(npcs.every(n=>!n.alive))finish('Vitória, '+me.name+'!')}
function finish(t){state='end';const win=t.startsWith('Vitória');$('res').textContent=(win?'VITÓRIA!':t)+' Abates: '+kills;if(ranked){const g=kills*20+(win?100:0);save.pts=(save.pts||0)+g;ranked=false;bank();$('res').textContent+=' | +'+g+' pontos ('+tier()[0]+')'}show('end');if(win)$('end').classList.add('win')}
function fire(){if(car||me.st!='ground'||me.cd>0)return;if(!me.gun){say('Pegue uma arma ou toque num quadradinho');return}
const s=me.gun=='sniper';me.cd=s?1.300:.22;let best,bd=s?220:80;
for(const n of npcs){if(!n.alive||n.st!='ground'||n.blue)continue;const dx=n.position.x-me.position.x,dz=n.position.z-me.position.z,d=Math.hypot(dx,dz),a=Math.atan2(dx,dz)-yaw;
if(d<bd&&Math.abs(Math.atan2(Math.sin(a),Math.cos(a)))<(s?.07:.14)+1/d&&!blocked(me.position,n.position)){best=n;bd=d}}
shot(me,best?best.position:me.position.clone().add(new T.Vector3(Math.sin(yaw)*60,0,Math.cos(yaw)*60)));if(best)hit(best,s)}
function ice(){if(me.st!='ground'||iceWait>0)return;iceWait=3;const f=new T.Vector3(Math.sin(yaw),0,Math.cos(yaw)),r=new T.Vector3(f.z,0,-f.x),c=me.position.clone().addScaledVector(f,3);
const m=iceWall();m.position.set(c.x,0,c.z);m.rotation.y=yaw;sc.add(m);
walls.push({m,t:15,a:c.clone().addScaledVector(r,3),b:c.clone().addScaledVector(r,-3)});show('low')}
function walk(p,dx,dz){const o=p.position.clone();p.position.x+=dx;p.position.z+=dz;if(blocked(o,p.position))p.position.copy(o)}
function pose(p,dt,moving,fast){const a=p.arms,l=p.legs,air=p.st=='fall',ch=p.st=='chute';p.body.rotation.x=air?1.200:moving&&fast?.3:0;p.chute.visible=ch;
a[0].rotation.z=air?-1.600:ch?-2.650:0;a[1].rotation.z=-a[0].rotation.z;const s=moving?Math.sin(clock*(fast?17:11))*(fast?1.250:.8):0;
l[0].rotation.x=s;l[1].rotation.x=-s;a[0].rotation.x=-s;a[1].rotation.x=s;if(p.gun&&p.st=='ground'){a[0].rotation.x=a[1].rotation.x=-1.150;a[0].rotation.z=.5;a[1].rotation.z=-.15}}
function descend(p,dt){p.position.y-=(p.st=='fall'?22:9)*dt;if(p.st=='fall'&&p.position.y<45){p.st='chute';if(p==me)say('Paraquedas aberto!')}
if(p.position.y<=0){p.position.y=0;p.st='ground';if(p==me){say('Cace uma arma! Passe por cima para pegar');for(const i of['fire','run','ice','cross','slots'])show(i)}}}
function bot(n,dt){if(n.down){crawl(n,dt);return}if(n.st=='plane'){if(clock>n.jump){n.st='fall';n.visible=true;n.position.copy(plane.position)}return}
if(n.st!='ground'){const dx=n.tx-n.position.x,dz=n.tz-n.position.z,d=Math.hypot(dx,dz)||1;n.position.x+=dx/d*9*dt;n.position.z+=dz/d*9*dt;descend(n,dt);pose(n);return}
let goal,d=1e9;if(!n.gun){for(const g of loot){const k=n.position.distanceTo(g.position);if(g.visible&&k<d){d=k;goal=g}}
if(goal&&d<2){goal.visible=false;equip(n,goal.sniper)}}
else{for(const o of[me,...npcs,...(pal?[pal]:[])]){const k=n.position.distanceTo(o.position);if(o!=n&&o.alive&&o.st=='ground'&&k<d){d=k;goal=o}}}
let move=false;const far=Math.hypot(n.position.x,n.position.z);if(far>zr-6){goal={position:new T.Vector3()};d=far}if(goal){const dx=goal.position.x-n.position.x,dz=goal.position.z-n.position.z;n.rotation.y=Math.atan2(dx,dz);
if(!goal.alive||!n.gun||d>28){walk(n,dx/d*6*dt,dz/d*6*dt);move=true}
n.cd-=dt;if(goal.alive&&n.gun&&d<40&&n.cd<0&&!blocked(n.position,goal.position)){n.cd=(n.gun=='sniper'?2.500:1)+R();shot(n,goal.position);if(R()<(goal==me&&low?.2:.4))hurt(goal,goal==me?8:20,n)}}
pose(n,dt,move)}
function step(dt){if(state=='lobby'){me.rotation.y+=dt*.6;cam.position.set(0,2.600,7);cam.lookAt(0,1.700,0);return}
if(state=='end')return;if(state=='edit'){fly(dt);return}clock+=dt;plane.position.z+=35*dt;flames.forEach(f=>f.scale.y=.7+R()*.7);props.forEach(h=>h.rotation.z+=dt*25);
if(me.st=='plane'){if(plane.position.z>600)leave();cam.position.set(30,plane.position.y+12,plane.position.z-30);cam.lookAt(plane.position)}
powerStep(dt);jumpStep(dt);if(cs)csStep(dt);else if(train)trainStep(dt);else{npcs.forEach(n=>n.alive&&bot(n,dt));gas(dt)}if(pal&&pal.alive&&me.st!='plane')ally(dt);
if(me.st!='plane'&&me.st!='dead'&&state=='game'){let x=joy.x+(key.d?1:0)-(key.a?1:0),y=joy.y+(key.w?1:0)-(key.s?1:0);const k=Math.max(1,Math.hypot(x,y));x/=k;y/=k;
const sp=car?28:me.st!='ground'?16:low?3:key.run?(me.gun?10.500:13):7;walk(me,(Math.sin(yaw)*y-Math.cos(yaw)*x)*sp*dt,(Math.cos(yaw)*y+Math.sin(yaw)*x)*sp*dt);me.rotation.y=yaw;
me.position.x=Math.max(-800,Math.min(800,me.position.x));me.position.z=Math.max(-800,Math.min(800,me.position.z));
if(me.st!='ground')descend(me,dt);else for(const g of loot){if(!car&&g.visible&&g.position.distanceTo(me.position)<2.500){const t=g.sniper?'sniper':'rifle';if(!me.guns.includes(t)){g.visible=false;me.guns.push(t);equip(me,g.sniper);say('Pegou: '+t);slots();if(g.sniper){show('aim');kits=40;show('med');medText();say('Sniper! Você ganhou 40 kits médicos')}}}}
pose(me,dt,me.st=='ground'&&(x||y),key.run&&!low&&!car);me.body.scale.y=low?.65:1;me.cd-=dt;iceWait-=dt;if(key.fire)fire();
const z=zoom&&me.gun=='sniper',fov=z?22:65;if(cam.fov!=fov){cam.fov=fov;cam.updateProjectionMatrix()}
const f=new T.Vector3(Math.sin(yaw),0,Math.cos(yaw)),r=new T.Vector3(-f.z,0,f.x),p=me.position;
const air=me.st!='ground',side=z||air?0:1.100,d=z?12:air?0:5;cam.position.copy(p).addScaledVector(f,z?0:air?-9:car?-13:-6.500).addScaledVector(r,side);cam.position.y+=z?2.400:air?1.800:car?4.500:2.300;cam.lookAt(p.x+f.x*d+r.x*side,p.y+(z?2.300:1.500)+pitch*(d+7),p.z+f.z*d+r.z*side)}
loot.forEach(g=>g.rotation.y+=dt);
for(let i=walls.length;i--;)if((walls[i].t-=dt)<0){sc.remove(walls[i].m);walls.splice(i,1)}
for(let i=tracers.length;i--;)if((tracers[i][1]-=dt)<0){sc.remove(tracers[i][0]);tracers[i][0].geometry.dispose();tracers.splice(i,1)}
hud()}
function hold(id,on,off){const e=$(id);e.onpointerdown=v=>{v.preventDefault();e.setPointerCapture(v.pointerId);on(v)};e.onpointerup=e.onpointercancel=()=>off&&off()}
hold('fire',()=>{key.fire=1;fire()},()=>key.fire=0);hold('ice',ice);
hold('run',()=>{key.run=!key.run;$('run').style.background=key.run?'#35c46a':''});
hold('low',()=>{low=!low;$('low').style.background=low?'#35c46a':''});
hold('aim',()=>zoom=!zoom);
hold('swap',()=>{const t=me.guns.find(g=>g!=me.gun);if(t){equip(me,t=='sniper');say('Arma: '+t)}});
const J=$('joy'),move=v=>{const r=J.getBoundingClientRect();let x=(v.clientX-r.left-55)/45,y=(v.clientY-r.top-55)/45,k=Math.max(1,Math.hypot(x,y));joy.x=x/k;joy.y=-y/k;$('knob').style.transform=`translate(${x/k*35}px,${y/k*35}px)`};
hold('joy',move,()=>{joy.x=joy.y=0;$('knob').style.transform=''});J.onpointermove=v=>{if(J.hasPointerCapture(v.pointerId))move(v)};
let drag;const C=rd.domElement;C.onpointerdown=v=>{down=[v.clientX,v.clientY];drag=[v.pointerId,v.clientX,v.clientY];C.setPointerCapture(v.pointerId)};
C.onpointermove=v=>{if(drag&&drag[0]==v.pointerId){if(state=='edit')tilt=Math.max(-1,Math.min(.6,tilt-(v.clientY-drag[2])*.004));if(state=='game')pitch=Math.max(-.45,Math.min(.6,pitch-(v.clientY-drag[2])*.0035));yaw-=(v.clientX-drag[1])*(zoom?.002:.007);drag=[v.pointerId,v.clientX,v.clientY]}};
C.onpointerup=v=>{drag=null;if(state=='edit'&&Math.hypot(v.clientX-down[0],v.clientY-down[1])<8)pick(v)};C.onpointercancel=()=>drag=null;
onkeydown=e=>{const k=e.key.toLowerCase();key[k]=1;if(k=='shift')key.run=1;if(k==' ')fire();if(k=='g')ice()};onkeyup=e=>{const k=e.key.toLowerCase();key[k]=0;if(k=='shift')key.run=0};
const K={
'Árvore':g=>{add(g,ball(2.2),0x2f8a46,0,4);add(g,cyl(.4,.6,3),0x7a5232,0,1.5);add(g,ball(1.5),0x43a457,.8,5.4)},
'Casa':g=>{add(g,box(9,5,8),0xf2d9b0,0,2.5);add(g,new T.ConeGeometry(7.5,3.5,4),0xb5473a,0,6.7).rotation.y=Math.PI/4;add(g,box(2,3,.2),0x5a3a28,0,1.5,4.1)},
'Pinheiro':g=>{add(g,new T.ConeGeometry(2.2,4,9),0x1f6b3a,0,4);add(g,new T.ConeGeometry(1.6,3,9),0x2a8049,0,6);add(g,cyl(.4,.5,2),0x6a4528,0,1)},
'Pedra':g=>{add(g,new T.DodecahedronGeometry(2),0x8a919c,0,1.2).scale.y=.7},
'Torre':g=>{add(g,cyl(2,2.5,10),0xb8b0a0,0,5);add(g,new T.ConeGeometry(3,3,10),0x35557a,0,11.5)},
'Carro':g=>{const D=0x101216,ext=(pts,w,c,b)=>{const h=new T.Shape();h.moveTo(pts[0],pts[1]);for(let i=2;i<pts.length;i+=4)h.quadraticCurveTo(pts[i],pts[i+1],pts[i+2],pts[i+3]);const q=new T.ExtrudeGeometry(h,{depth:w,bevelEnabled:true,bevelSize:b,bevelThickness:b,bevelSegments:4,curveSegments:14});q.translate(0,0,-w/2);const m=add(g,q,c);m.rotation.y=-Math.PI/2;return m};
ext([-2.8,.7, -3,1.6,-2.5,1.7, -.6,1.85,1.2,1.7, 2.7,1.45,3,1, 3.1,.6,2.6,.6, 0,.55,-2.8,.7],2.5,0xe5322d,.22);ext([-1.7,1.7, -1,2.7,-.2,2.7, .7,2.65,1.5,1.7, 0,1.65,-1.7,1.7],2.1,0x1d3a55,.14);ext([-1,2.62, -.4,2.86,.5,2.64, -.2,2.72,-1,2.62],2.2,0xe5322d,.05);
add(g,box(3,.1,.5),D,0,2.05,-2.6);for(const x of[-1,1]){add(g,box(.1,.35,.1),D,x,1.85,-2.6);add(g,box(.6,.2,.1),0xfff6b0,x*.8,1.2,3.02);add(g,box(.6,.18,.1),0xff2222,x*.8,1.35,-2.95)}
for(const x of[-1.45,1.45])for(const z of[-1.8,1.9]){add(g,new T.TorusGeometry(.55,.24,10,20),D,x,.76,z).rotation.y=Math.PI/2;add(g,cyl(.4,.4,.3),0xe8edf3,x,.76,z).rotation.z=Math.PI/2;for(let i=0;i<3;i++)add(g,box(.34,.7,.1),0x8b95a5,x,.76,z).rotation.x=i*1.05}},
'Fonte':g=>{add(g,cyl(3,3.3,1),0xcfd5de,0,.5);add(g,cyl(2.5,2.5,.2),0x3fb8ff,0,1.1);add(g,cyl(.3,.5,3),0xcfd5de,0,2);add(g,ball(.8),0x3fb8ff,0,3.6)}};
const dummy=(g,c)=>{g.add(person(c))};
K['Bloco']=g=>add(g,box(3,3,3),0xd9a25c,0,1.5);K['Parede']=g=>add(g,box(8,4,.6),0x9aa3b2,0,2);K['NPC alvo']=g=>dummy(g,0xc0392b);K['NPC inimigo']=g=>dummy(g,0x8e44ad);
const rnd=()=>Math.round(R()*340-170);
if(!db.base)db.base=[...Array(124)].map((_,i)=>[i<110?'Árvore':'Casa',rnd(),0,rnd(),0,1,null]);
let objs=[],list0=[],draft,sel=-1,tilt=-.3,down=[0,0],up=0;const eye=new T.Vector3();
function build(o){const g=new T.Group();K[o[0]](g);g.position.set(o[1],o[2],o[3]);g.rotation.y=o[4]*Math.PI/180;g.scale.set(o[5]*(o[7]||1),o[5]*(o[8]||1),o[5]*(o[9]||1));if(o[6]!=null)g.children[0].material=M(o[6]);if(o[10]){const m=texMat(o[10]);g.traverse(q=>{if(q.isMesh)q.material=m})}sc.add(g);return g}
function load(l){objs.forEach(g=>sc.remove(g));list0=l;objs=l.map(build)}
load(save.map?save.map.objs:db.base);
const IDS=['play','shop','bag','acc','panel','make','mail','prof','dia','amigo','ranked','rank','p2','arms'];
function apply(){load(save.map?save.map.objs:db.base);const G=save.map?save.map.gui:{};for(const i of IDS){const e=$(i).style,p=G[i];e.left=p?'clamp(0px, calc('+p[0]*100+'% - 40px), calc(100% - 90px))':'';e.top=p?p[1]*100+'%':'';e.right=e.bottom=p?'auto':''}
me.position.x=G.char?(G.char[0]-.5)*8.9*cam.aspect:0;ped.position.x=me.position.x}
$('make').onclick=()=>{state='edit';sel=-1;mark();draft=db.draft||{objs:JSON.parse(JSON.stringify(save.map?save.map.objs:db.base)),gui:{...(save.map&&save.map.gui)}};load(draft.objs);
for(const i of[...IDS,'msg'])show(i,false);me.visible=ped.visible=false;for(const i of['bar','up','dn','joy'])show(i);eye.set(0,14,30);yaw=Math.PI;tilt=-.3};
function fly(dt){const x=joy.x,y=joy.y,v=28*dt;eye.x+=(Math.sin(yaw)*y-Math.cos(yaw)*x)*v;eye.z+=(Math.cos(yaw)*y+Math.sin(yaw)*x)*v;eye.y=Math.max(2,Math.min(80,eye.y+up*18*dt));
cam.position.copy(eye);cam.lookAt(eye.x+Math.sin(yaw),eye.y+tilt,eye.z+Math.cos(yaw))}
hold('up',()=>up=1,()=>up=0);hold('dn',()=>up=-1,()=>up=0);
function keep(){if(trmode){db.tr=draft.objs;bank();return}db.draft=draft;bank()}
function code(){const o=draft.objs[sel];if(!o)return;const c=o[6]==null?null:[o[6]>>16,o[6]>>8&255,o[6]&255];
$('src').value='-- '+o[0]+'\npart.Position = Vector3.new('+o[1]+', '+o[2]+', '+o[3]+')\npart.Rotation = '+o[4]+'\npart.Size = '+o[5]+'\npart.Color = Color3.fromRGB('+(c||'255, 200, 0')+')';if(!c)$('src').value=$('src').value.replace('part.Color','-- part.Color');show('code2')}
function pick(v){const r=new T.Raycaster();r.setFromCamera({x:v.clientX/innerWidth*2-1,y:1-v.clientY/innerHeight*2},cam);const h=r.intersectObjects(objs,true)[0];if(!h)return;let g=h.object;while(g.parent!=sc)g=g.parent;sel=objs.indexOf(g);mark()}
$('exec').onclick=()=>{const o=draft.objs[sel];if(!o)return;const t=$('src').value.replace(/--.*$/gm,''),get=r=>{const m=t.match(r);return m&&m.slice(1).map(Number).filter(n=>!isNaN(n))};
const p=get(/Position\s*=\s*Vector3\.new\(([-\d.]+),\s*([-\d.]+),\s*([-\d.]+)\)/),a=get(/Rotation\s*=\s*([-\d.]+)/),z=get(/Size\s*=\s*([\d.]+)/),c=get(/fromRGB\((\d+),\s*(\d+),\s*(\d+)\)/);
if(p)o.splice(1,3,...p);if(a)o[4]=a[0];if(z)o[5]=Math.max(.2,Math.min(6,z[0]||1));if(c)o[6]=c[0]*65536+c[1]*256+c[2];sc.remove(objs[sel]);objs[sel]=build(o);mark();keep()};
$('del').onclick=()=>{if(sel<0)return;sc.remove(objs[sel]);objs.splice(sel,1);draft.objs.splice(sel,1);sel=-1;mark();show('code2',false);keep()};
for(const k in K)el('button',$('tools'),k).onclick=()=>{const o=[k,Math.round(eye.x+Math.sin(yaw)*18),0,Math.round(eye.z+Math.cos(yaw)*18),0,1,null];draft.objs.push(o);objs.push(build(o));sel=objs.length-1;keep();show('tools',false);mark()};
$('tb').onclick=()=>show('tools',$('tools').style.display!='block');
let proxies=[];function noGui(){proxies.forEach(p=>p.remove());proxies=[];$('rst').style.display='none'}
$('rst').onclick=()=>{draft.gui={};if(save.map)save.map.gui={};keep();noGui();alertMsg('A tela inicial voltou ao normal!')};
$('guib').onclick=()=>{if(proxies.length){noGui();return}$('rst').style.display='';const names={play:'JOGAR',shop:'LOJA',bag:'MOCHILA',acc:'CONTA',panel:'PAINEL',make:'CRIAR',mail:'CORREIO',prof:'PERFIL',dia:'DIAMANTES',char:'PERSONAGEM'};
Object.keys(names).forEach((i,n)=>{const d=el('div',document.body,names[i],'px'),set=(x,y)=>{d.style.left=x*100+'%';d.style.top=y*100+'%'};set(...(draft.gui[i]||[n%2?.7:.3,.18+Math.floor(n/2)*.13]));proxies.push(d);
d.onpointerdown=e=>d.setPointerCapture(e.pointerId);d.onpointermove=e=>{if(!d.hasPointerCapture(e.pointerId))return;const p=[Math.max(.1,Math.min(.9,e.clientX/innerWidth)),Math.max(.08,Math.min(.9,e.clientY/innerHeight))];draft.gui[i]=p;set(...p)};d.onpointerup=keep})};
$('pub').onclick=()=>{keep();db.upd=JSON.parse(JSON.stringify(draft));for(const a of db.acc)(a.mail=(a.mail||[]).filter(m=>m.v!='upd')).push({from:save.name,v:'upd',got:false});bank();alertMsg('Salvo! A atualização foi para o correio de todos.')};
function alertMsg(t){say(t);show('msg');setTimeout(()=>{if(state=='edit')show('msg',false)},2500)}
$('out').onclick=()=>{state='lobby';sel=-1;mark();noGui();for(const i of['bar','up','dn','joy','tools','code2'])show(i,false);me.visible=ped.visible=true;me.position.set(0,0,0);apply();for(const i of['play','shop','bag','dia','mail','prof','acc','panel','make','amigo','ranked','rank','p2','arms','msg'])show(i);say(me.name)};
const giz=new T.Group(),sbox=new T.BoxHelper(undefined,0x00a2ff);let grab=null;
[0xff3b30,0x34c759,0x2a7bff].forEach((c,i)=>{const a=new T.Group(),m=new T.MeshBasicMaterial({color:c,depthTest:false});for(const[g,y]of[[cyl(.18,.18,5),2.5],[new T.ConeGeometry(.7,1.6,10),5.6]]){const x=new T.Mesh(g,m);x.position.y=y;x.renderOrder=9;x.userData.ax=i;a.add(x)}if(i==0)a.rotation.z=-Math.PI/2;if(i==2)a.rotation.x=Math.PI/2;giz.add(a)});
function mark(){sc.remove(giz,sbox);$('cod').style.display=sel<0?'none':'';if(sel<0)return;const g=objs[sel];giz.position.copy(g.position);giz.scale.setScalar(Math.max(.6,cam.position.distanceTo(g.position)/28));sbox.setFromObject(g);sc.add(giz,sbox)}
$('cod').onclick=code;
const od=C.onpointerdown,om=C.onpointermove,ou=C.onpointerup,scr=p=>{const q=p.clone().project(cam);return[(q.x+1)*innerWidth/2,(1-q.y)*innerHeight/2]};
C.onpointerdown=v=>{if(state=='edit'&&sel>=0){const r=new T.Raycaster();r.setFromCamera({x:v.clientX/innerWidth*2-1,y:1-v.clientY/innerHeight*2},cam);const h=r.intersectObject(giz,true)[0];if(h){grab={ax:h.object.userData.ax,x:v.clientX,y:v.clientY};C.setPointerCapture(v.pointerId);return}}od(v)};
C.onpointermove=v=>{if(!grab)return om(v);const o=draft.objs[sel],p=objs[sel].position,k='xyz'[grab.ax],q=p.clone();q[k]+=1;const a=scr(p),b=scr(q),sx=b[0]-a[0],sy=b[1]-a[1];
p[k]+=((v.clientX-grab.x)*sx+(v.clientY-grab.y)*sy)/Math.max(1,sx*sx+sy*sy);o[1+grab.ax]=Math.round(p[k]*10)/10;grab.x=v.clientX;grab.y=v.clientY;mark()};
C.onpointerup=v=>{if(grab){grab=null;keep()}else ou(v)};
const COL=[0xe5322d,0xff8c1a,0xffd91a,0x2fbf4a,0x22c7d6,0x8a3ffc,0xff4fa8],NOMES=['Vermelha','Laranja','Amarela','Verde','Azul-claro','Roxa','Rosa'];
function shirtOf(a){return a.shirts&&a.shirt!=null?[0xe5322d,0xff8c1a,0xffd91a,0x2fbf4a,0x22c7d6,0x8a3ffc,0xff4fa8][a.shirt]:0x1f7ae0}
function dress(p,a){if(!p.sm){const by=c=>{const l=[];p.traverse(o=>{if(o.material===M(c))l.push(o)});return l};p.sm={s:by(0x1f7ae0),p:[...by(0x2c3b57),...by(0x222a3a)],h:by(0xe5322d)}}
const e=a.eq||(a.skin?{h:'gold',s:'gold',p:'gold'}:{}),col={s:shirtOf(a),p:0x2c3b57,h:0xe5322d};for(const k in col){const c=KIT[e[k]]?KIT[e[k]][k]:col[k];p.sm[k].forEach(o=>o.material=M(c))}deco(p,e.s,e.h);
if(p.gold){p.gold.visible=true;p.gold.children.forEach((o,i)=>o.visible=(i==2||i==3?e.h:e.s)=='gold')}}
function paint(){dress(me,save)}
const KIT={gold:{n:'Guardião Dourado',s:0xffc61a,p:0xb8860b,h:0xffc61a},f1:{n:'Craque do Drible',s:0x1d4ed8,p:0xffffff,h:0xf5e04a},f2:{n:'Artilheiro Lendário',s:0x8e1b3a,p:0x161616,h:0xffffff},tD:{n:'Camiseta Cristal',s:0x111111},tM:{n:'Camiseta Fogo',s:0x111111},rich:{n:'Magnata de Ouro',s:0x5b1a8a,p:0xffd23b,h:0xffd23b},cp:{n:'Copeta',s:0x0d0d0f,p:0x0d0d0f,h:0x0d0d0f},xm:{n:'Papai Noel',s:0xd4101c,p:0xd4101c,h:0xd4101c},hx:{n:'Admin Hack',s:0x0b8a2a,p:0x111111,h:0x111111},pro:{n:'Pro Player',s:0x2fbf4a,p:0x111111,h:0x111111}};
var RW={ev:'Evento de Natal (começa amanhã)',xmas:'Atualizar o menu: Natal!',cp:'Skin Copeta',hx:'Admin Hack (exclusivo)',pass:'Foto e banner de ouro',rich:'Skin Magnata de Ouro',pro:'Skin e banner Pro',f1:'Craque do Drible',f2:'Artilheiro Lendário',skin:'Guardião Dourado',ig:'Gelo verde Hack',ir:'Gelo Galena',tD:'Camiseta preta Cristal',tM:'Camiseta preta de Fogo',elite:'Foto e banner Elite'};
function rewards(){const p=save.pts||0,w=save.rw=save.rw||{},give=(k,min,v)=>{if(p>=min&&!w[k]){w[k]=1;(save.mail=save.mail||[]).push({from:'Ranqueada',v,got:false})}};give('o',500,200000);give('d',1800,'tD');give('m',3000,'tM');give('e',4500,200000);give('e2',4500,'elite')}
function deco(p,s,h){if(p.deco)p.body.remove(p.deco);const g=p.deco=new T.Group();p.body.add(g);if(h=='rich'){add(g,cyl(.3,.34,.2),0xffd23b,0,3.02);for(let i=0;i<6;i++){const a=i*1.047;add(g,new T.ConeGeometry(.08,.3,6),0xffd23b,Math.sin(a)*.27,3.25,Math.cos(a)*.27)}add(g,new T.OctahedronGeometry(.09),0xe8202c,0,3.03,.34)}if(s=='rich'){add(g,new T.TorusGeometry(.27,.05,8,20),0xffd23b,0,1.85,.5);add(g,box(.9,1.5,.07),0x9b111e,0,1.3,-.74)}if(h=='xm'){add(g,new T.ConeGeometry(.42,.8,12),0xd4101c,0,3.15).rotation.z=-.25;add(g,new T.TorusGeometry(.38,.09,8,18),0xffffff,0,2.77).rotation.x=Math.PI/2;add(g,ball(.12),0xffffff,.13,3.55)}if(s=='xm'){add(g,box(.82,.9,.08),0xd4101c,0,1.62,.5);add(g,box(.14,.9,.04),0xffffff,0,1.62,.56);add(g,cyl(.45,.45,.15),0x111111,0,1.12);add(g,box(.22,.17,.06),0xffc61a,0,1.12,.46)}if(s=='hx'){add(g,box(.8,.85,.08),0x0b8a2a,0,1.6,.5);for(const[x,y,r]of[[-.24,1.74,-.8],[-.24,1.56,.8],[.24,1.74,.8],[.24,1.56,-.8],[0,1.65,-.35]])add(g,box(.06,.25,.04),0x39ff6a,x,y,.57).rotation.z=r}const wide=s=='pro'||s=='cp'?1.3:1;p.legs.forEach(l=>l.scale.set(wide,1,wide));if(h=='cp'){add(g,new T.SphereGeometry(.44,16,8,0,7,0,1.6),0x0d0d0f,0,2.6).scale.y=1.25;add(g,cyl(.45,.45,.16),0x26262b,0,2.66)}if(s=='cp'){add(g,box(.82,.9,.08),0x0d0d0f,0,1.62,.5);add(g,cyl(.44,.44,.16),0x1ed45a,0,1.12);add(g,cyl(.16,.16,.08),0xffffff,0,1.12,.46).rotation.x=Math.PI/2;add(g,box(.05,.1,.03),0x0a8a35,-.05,1.1,.52).rotation.z=.75;add(g,box(.05,.19,.03),0x0a8a35,.04,1.13,.52).rotation.z=-.65}if(h=='pro'){add(g,box(.82,.34,.82),0x111111,0,2.82);add(g,box(.5,.08,.42),0x111111,0,2.7,-.58)}if(s=='pro'){add(g,box(.8,.85,.08),0x2fbf4a,0,1.6,.5);const st=new T.Shape();for(let i=0;i<10;i++){const a=i*Math.PI/5,q=i%2?.1:.25;st[i?'lineTo':'moveTo'](Math.sin(a)*q,Math.cos(a)*q)}add(g,new T.ShapeGeometry(st),0xffffff,0,1.68,.55);for(const y of[1.36,1.27])add(g,box(.36,.05,.02),0xffffff,0,y,.55);add(g,cyl(.43,.43,.14),0xffc61a,0,1.12);add(g,box(.18,.14,.08),0xfff0a0,0,1.12,.44)}if(s!='tD'&&s!='tM')return;add(g,box(.8,.85,.08),0x111111,0,1.6,.5);if(s=='tD'){add(g,new T.OctahedronGeometry(.24),0x52f3ff,0,1.65,.58)}else for(const[x,h,c]of[[-.17,.4,0xff4a1a],[.17,.42,0xff4a1a],[0,.62,0xff8c1a],[0,.34,0xffe13b]]){const f=add(g,new T.ConeGeometry(.15,h,8),c,x,1.35+h/2,c==0xffe13b?.66:.57);f.userData.f=1}}
function pic(a,ex){if(!pr){pr=new T.WebGLRenderer({alpha:true,antialias:true});pr.setSize(240,400,false)}const sn=new T.Scene(),p=person(0x1f7ae0),c=new T.PerspectiveCamera(40,.6,.1,50);p.gold=gold(p);dress(p,a);p.rotation.y=.3;sn.add(p,new T.HemisphereLight(0xffffff,0x555555,1.1));c.position.set(0,1.8,6.5);c.lookAt(0,1.5,0);if(ex)ex(sn,p);pr.render(sn,c);return pr.domElement.toDataURL()}
let cat='all';
function bagUI(){const I=$('items');I.textContent='';save.eq=save.eq||(save.skin?{h:'gold',s:'gold',p:'gold'}:{});const row=el('div',I,'','vault');el('img',row,'').src=pic(save);const side=el('div',row,'');
for(const[k,n]of[['all','⭐ Skin completa'],['h','🧢 Cabeça'],['s','👕 Camiseta'],['p','👖 Calça']]){const now=KIT[save.eq[k=='all'?'s':k]];el('button',side,n+(k!='all'&&now?': '+now.n:''),cat==k?'on':'').onclick=()=>{cat=k;bagUI()}}
const L=el('div',I,''),set=v=>{if(cat=='all')save.eq=v?{h:v,s:v,p:v}:{};else save.eq[cat]=v;bank();bagUI()};
const thumb=(t,o,fn,on)=>{const b=el('button',L,'','thumb'+(on?' on':''));el('img',b,'').src=pic(o);el('span',b,t);b.onclick=fn},try_=v=>({shirts:save.shirts,shirt:save.shirt,eq:cat=='all'?(v?{h:v,s:v,p:v}:{}):{...save.eq,[cat]:v}}),cur=save.eq[cat=='all'?'s':cat];thumb('Padrão',try_(null),()=>set(null),!cur);for(const v in KIT)if((v=='gold'?save.skin:save[v])&&v!='tino'&&(cat=='s'||KIT[v].p!=null))thumb(KIT[v].n,try_(v),()=>set(v),cur==v);
if(cat=='s'&&save.shirts)COL.forEach((c,i)=>thumb(NOMES[i],{shirts:true,shirt:i,eq:{...save.eq,s:null}},()=>{save.shirt=i;set(null)},!cur&&save.shirt==i))}
$('bag').onclick=()=>{bagUI();show('inv')};
const left=a=>Math.max(0,Math.ceil(((a.ban||0)-Date.now())/864e5));let banOpen=-1;
function banUI(A,a){el('h3',A,'Banimento');if(left(a)){el('p',A,'Motivo: '+(a.why||'não informado')).style.width='100%';el('button',A,'Desbanir').onclick=()=>{a.ban=0;bank();panel()};return}
el('button',A,'🚫 Banir').onclick=()=>{banOpen=to;panel()};if(banOpen==to){el('p',A,'Motivo do banimento:').style.width='100%';for(const r of WHY)el('button',A,(why==r?'✔ ':'')+r).onclick=()=>{why=r;panel()};el('p',A,'Por quanto tempo?').style.width='100%'}if(banOpen==to)for(const d of[1,3,7,30,0])el('button',A,d?d+(d>1?' dias':' dia'):'Permanente').onclick=()=>{a.ban=d?Date.now()+d*864e5:8e15;a.why=why;addRep(a.name,why);banOpen=-1;bank();panel();$('sent').textContent=a.name+' foi banido!'}}
const jogar=$('play').onclick;$('play').onclick=()=>{if(left(save)){banScreen()}else{jogar();if(pal)pal.visible=false}};
if(!db.limit)db.limit=new Date().setHours(24,0,0,0);
function titan(p){const g=new T.Group(),S=0x6f7890,C=0x52f3ff;p.add(g);add(g,new T.DodecahedronGeometry(1.2),S,0,2.3);add(g,new T.DodecahedronGeometry(.55),S,0,3.7,.2);for(const x of[-.2,.2])add(g,ball(.09),C,x,3.8,.72);add(g,new T.OctahedronGeometry(.4),C,0,2.4,1.1);for(const x of[-.8,.8]){add(g,new T.ConeGeometry(.3,1,5),C,x,3.5,-.2).rotation.z=-x*.5;add(g,cyl(.45,.35,1.2),S,x*.7,.6)}
g.arms=[-1,1].map(s=>{const a=new T.Group();a.position.set(s*1.3,2.9,0);g.add(a);add(a,cyl(.3,.4,1.6),S,0,-.8);add(a,new T.DodecahedronGeometry(.65),S,0,-1.8);return a});return g}
let views;function makeViews(){views=[0,1,2,3,4].map(k=>{const r=new T.WebGLRenderer({alpha:true,antialias:true}),s=new T.Scene(),c=new T.PerspectiveCamera(40,k%2?300/112:1,.1,100),l=new T.DirectionalLight(0xffffff,.8);r.setSize(k%2?300:160,k%2?112:160,false);l.position.set(2,4,3);s.add(l,new T.HemisphereLight(0xffffff,0x665544,.7));
if(k==4)return combat(r,s,c);if(k>1)return beach(r,s,c,k);if(k){s.background=new T.Color(0xffb45c);add(s,box(60,.2,30),0xe0b060,0,-.1);for(const x of[-9,8])add(s,new T.ConeGeometry(3.5,4,4),0xc78d3f,x,2,-8);for(const x of[-5,5]){add(s,cyl(.3,.3,2.6),0x2f8a46,x,1.3,-1);add(s,cyl(.18,.18,1),0x2f8a46,x+.5,2,-1)}}
else for(const x of[-1.9,1.9])for(const z of[-1,-2.5]){add(s,new T.ConeGeometry(.8,2.4,8),0x2f9a50,x,1.8,z);add(s,cyl(.15,.2,.8),0x6a4528,x,.4,z)}
const g=titan(s),rocks=k?[-3,-2,2,3].map(x=>add(s,new T.DodecahedronGeometry(.35),0x9a6a30,x,0,1)):[];return{r,s,c,g,rocks}})}
function beach(r,s,c,k){const d=new T.Group();s.add(d);const B=0x4a8fc4;
add(d,ball(1),B).scale.set(1.7,.65,.6);add(d,ball(.8),0xd8ecf7,.2,-.22,.05).scale.set(1.7,.45,.6);add(d,cyl(.12,.28,.9),B,1.9,-.1).rotation.z=-Math.PI/2;add(d,new T.ConeGeometry(.3,.9,6),B,-.1,.8).rotation.z=.5;add(d,new T.ConeGeometry(.55,.9,4),B,-1.9,0).rotation.z=Math.PI/2;add(d,ball(.09),0x08131f,1.2,.2,.5);
if(k==3){s.background=new T.Color(0xff9e7a);const sun=new T.Mesh(ball(2.4),new T.MeshBasicMaterial({color:0xffe45c}));sun.position.set(0,1.6,-14);s.add(sun);add(s,box(70,.2,40),0x1795d4,0,-.1,-8);
for(const x of[-8,8]){add(s,cyl(.2,.35,4),0x8a5a32,x,2,-1).rotation.z=x*.02;for(let i=0;i<6;i++){const a=i*1.05,l=add(s,ball(1),0x25a04a,x-x*.01+Math.cos(a),3.9,-1+Math.sin(a));l.scale.set(1.3,.18,.4);l.rotation.y=-a}add(s,ball(.3),0x6a4020,x,3.6,-.6)}}
else add(s,cyl(2,2,.3),0x1795d4,0,.2,0);return{r,s,c,d}}
function swim(v,k,u,t){const{d,c}=v,j=Math.min(1,u/.6),h=Math.sin(j*Math.PI);if(k==3){d.position.set(-4+j*8,-1.5+h*4.5,0);d.rotation.z=Math.cos(j*Math.PI)*.9;c.position.set(Math.sin(t/2000)*2,2.8,11);c.lookAt(0,1.6,0)}
else{d.position.set(0,-1+h*3,h*3.5);d.rotation.set(0,-.7,Math.cos(j*Math.PI)*.8);d.scale.setScalar(.9);c.position.set(0,2.5,10);c.lookAt(0,1.6,0)}}
function animTitan(t){const list=[...document.querySelectorAll('canvas.tit')].filter(e=>e.getClientRects().length);if(!list.length)return;if(!views)makeViews();
views.forEach((v,k)=>{const u=(t/1000%4)/4,{g,c}=v;if(k==4)fight(v,u);else if(k>1)swim(v,k,u,t);else if(k){const lift=u<.3?u/.3:u<.37?1-(u-.3)/.07:0,hit=u>=.37&&u<.65?1-(u-.37)/.28:0;for(const a of g.arms)a.rotation.x=-lift*2.7-(u>=.37&&u<.65?.8:0);g.position.y=lift*.5;
const sh=Math.sin(t/18)*hit*.35;c.position.set(Math.sin(t/1800)*3+sh,3.2+sh,10);c.lookAt(sh,2,0);v.rocks.forEach(r=>r.position.y=Math.sin(hit*Math.PI)*1.6)}
else{const out=u<.55?Math.sin(u/.55*Math.PI):0;g.position.set(0,-out*.8,out*3);g.rotation.y=Math.sin(t/900)*.4;g.arms[0].rotation.z=-out;g.arms[1].rotation.z=out;c.position.set(0,2.8,11);c.lookAt(0,2.3,0)}v.r.render(v.s,c)});
for(const e of list){const x=e.getContext('2d');x.clearRect(0,0,e.width,e.height);x.drawImage(views[e.dataset.k].r.domElement,0,0,e.width,e.height);const u=(t/1000%4)/4;if(e.dataset.k==4&&u>.34&&u<.62){x.font='900 34px system-ui';x.lineWidth=6;x.strokeStyle='#000';x.fillStyle='#ffd21f';x.strokeText('CAPA!',170,40);x.fillText('CAPA!',170,40)}}}
(function tick(t){animTitan(t||0);requestAnimationFrame(tick)})();
function addF(a,n){a.friends=a.friends||[];if(!a.friends.includes(n))a.friends.push(n)}
function noPal(){if(pal){if(pal.car)sc.remove(pal.car);sc.remove(pal);pal=null}}
function friends(){const L=$('friends');L.textContent='';const all=save.friends||[];if(!all.length)el('p',L,'Nenhum amigo ainda.');
for(const n of all){const a=db.acc.find(x=>x.name==n);if(!a)continue;const c=el('div',L,'','card');el('b',c,n+' 🟢 Online 👆');draw(el('div',c,''),look(a));c.onclick=e=>{if(e.target.tagName!='BUTTON')friendUI(a)};if(a.ban>=8e15)el('p',c,'⛔ CONTA BANIDA PERMANENTE').style.color='#ff5a5f';const inv=el('button',c,left(a)?(a.ban>=8e15?'🚫 Banimento permanente':'🚫 Amigo banido'):'🎮 Convidar para jogar','y');inv.disabled=!!left(a);inv.onclick=()=>{noPal();pal=mk(person(shirtOf(a)),a.name);if(a.bot){pal.rich=true;pal.hp=400}if(a.skin)gold(pal);pal.position.set(me.position.x+2.200,0,0);show('fr',false);say(a.name+' entrou na sua equipe!')}}}
$('amigo').onclick=()=>{$('found').textContent='';friends();show('fr')};
$('find').onclick=()=>{const F=$('found');F.textContent='';const q=$('fn').value.trim().toLowerCase(),a=db.acc.find(x=>x!=save&&x.name.toLowerCase()==q);
if(!a){el('p',F,'Não achei esse nome neste aparelho.');return}const c=el('div',F,'','card');el('b',c,a.name);draw(el('div',c,''),look(a));
if(a.ban>=8e15)el('p',c,'🚫 Banimento permanente');else el('button',c,'Pedir amizade','y').onclick=e=>{a.mail=(a.mail||[]).filter(m=>!(m.v=='friend'&&m.from==save.name));a.mail.push({from:save.name,v:'friend',got:false});bank();e.target.textContent='Pedido enviado!'}};
function ally(dt){if(pal.rich&&pal.st=='ground'){rich(dt);return}if(pal.st=='plane'){pal.st='fall';pal.visible=true;pal.position.copy(me.position).x+=3}
let move=false;if(pal.st!='ground'){pal.position.x+=(me.position.x+3-pal.position.x)*dt*2;pal.position.z+=(me.position.z-pal.position.z)*dt*2;descend(pal,dt);if(pal.st=='ground')equip(pal,false)}
else{const dx=me.position.x-pal.position.x,dz=me.position.z-pal.position.z,d=Math.hypot(dx,dz);let best,bd=40;for(const n of npcs){const k=pal.position.distanceTo(n.position);if(n.alive&&n.st=='ground'&&k<bd){bd=k;best=n}}
let hunt=null,hd=1e9;for(const n of npcs){const k=pal.position.distanceTo(n.position);if(n.alive&&n.st=='ground'&&k<hd){hd=k;hunt=n}}const out=Math.hypot(pal.position.x,pal.position.z)>zr-8,goal=out?{x:0,z:0}:hunt&&hunt.position;if(goal){const gx=goal.x-pal.position.x,gz=goal.z-pal.position.z,g=Math.hypot(gx,gz)||1;pal.rotation.y=Math.atan2(gx,gz);if(out||hd>25){walk(pal,gx/g*8*dt,gz/g*8*dt);move=true}}
pal.cd-=dt;if(best&&pal.cd<0&&!blocked(pal.position,best.position)){pal.cd=1.200;shot(pal,best.position);if(R()<.4)hurt(best,20,pal)}}
pose(pal,dt,move)}
function look(a){return left(a)?{name:a.name,banX:true}:a}
function banScreen(){const on=left(save)>0;show('banned',on);if(!on)return;noPal();const d=new Date(save.ban);$('until').textContent=save.ban>=8e15?'Banimento permanente.':'Você pode voltar no dia '+d.toLocaleDateString('pt-BR')+' às '+d.toLocaleTimeString('pt-BR',{hour:'2-digit',minute:'2-digit'})+'.'}
$('other').onclick=()=>{show('banned',false);list();show('accs')};
let pr;function friendUI(a){if(!pr){pr=new T.WebGLRenderer({alpha:true,antialias:true});pr.setSize(240,400,false)}
const s=new T.Scene(),p=person(shirtOf(a)),c=new T.PerspectiveCamera(40,.6,.1,50);if(a.skin)gold(p);p.rotation.y=.3;s.add(p,new T.HemisphereLight(0xffffff,0x555555,1.100));c.position.set(0,1.800,6.500);c.lookAt(0,1.500,0);pr.render(s,c);$('fimg').src=pr.domElement.toDataURL();
$('fname').textContent=a.name;draw($('fbg'),look(a));draw($('fav'),look(a));suspect(a);show('fp')}
let zr=850,kits=0,healing=0;
const zone=new T.Mesh(new T.CylinderGeometry(1,1,70,64,1,true),new T.MeshBasicMaterial({color:0x1e8bff,transparent:true,opacity:.45,side:T.DoubleSide,depthWrite:false}));zone.position.y=35;zone.visible=false;sc.add(zone);
function medText(){$('nk').textContent='x'+kits}
function gas(dt){zr=Math.max(6,850-Math.max(0,clock-25)*5);zone.visible=true;zone.scale.set(zr,1,zr);
const hit=(1+Math.floor((850-zr)/140))*2*dt,out=p=>p.alive&&p.st=='ground'&&Math.hypot(p.position.x,p.position.z)>zr,G={name:'gás'};
for(const p of[...npcs,...(pal?[pal]:[]),me])if(state!='end'&&out(p))hurt(p,hit,G);
show('life');$('bar2').style.width=Math.max(0,me.hp)+'%';show('fog',state!='end'&&out(me));
if(healing>0&&!car&&moving()){healing=0;show('heal',false);say('Kit cancelado: fique parado')}if(healing>0){healing-=dt;$('load2').style.width=(1-healing/1.2)*100+'%';if(healing<=0){me.hp=100;kits--;medText();show('heal',false)}}
extra(dt);if(state=='end')for(const i of['life','fog','heal','med','drive','open','mapb','team','mapa','mk','slots','pface'])show(i,false)}
hold('med',()=>{if(!car&&moving()){say('Pare de andar para usar o kit');return}if(kits>0&&healing<=0&&me.hp<100){healing=1.2;show('heal')}});
try{if(sessionStorage.uqhome){delete sessionStorage.uqhome;setTimeout(()=>$('ok').click())}}catch(e){}
let car=null;
const moving=()=>Math.hypot(joy.x,joy.y)>.2||!!(key.w||key.a||key.s||key.d);
const cars=[...Array(16)].map(()=>build(['Carro',rnd()*2.8,0,rnd()*2.8,Math.round(R()*360),1,null]));
const shops=[[110,70],[-220,160],[240,-200],[-130,-270],[20,330],[-370,-40]].map(([x,z])=>{const g=new T.Group();for(const y of[2,2.9,3.8])for(const q of[-1.5,1.5]){add(g,box(5,.18,.18),0xffc61a,0,y,q);add(g,box(.18,.18,3),0xffc61a,q>0?2.5:-2.5,y,0)}for(let i=-2.5;i<=2.5;i+=1)for(const q of[-1.5,1.5])add(g,box(.14,2,.14),0xffc61a,i,2.9,q);add(g,box(5,.2,3),0x8b95a5,0,1.9);add(g,box(.25,3,.25),0x8b95a5,-3,3.2);add(g,box(.3,.3,3.4),0xe5322d,-3.1,4.7);for(const i of[-2,2])for(const q of[-1.2,1.2]){add(g,cyl(.55,.55,.35),0x15171c,i,.55,q).rotation.x=Math.PI/2;add(g,box(.18,1,.18),0x8b95a5,i,1.3,q)}g.position.set(x,0,z);sc.add(g);return g});
const near=(l,d)=>l.find(o=>Math.hypot(o.position.x-me.position.x,o.position.z-me.position.z)<d);
function extra(dt){const on=state=='game'&&me.st=='ground',c=on&&(car||near(cars,5));show('drive',!!c);$('drive').textContent=car?'SAIR DO CARRO':'DIRIGIR';show('open',!!(on&&!car&&near(shops,7)));
if(car){car.position.set(me.position.x,0,me.position.z);car.rotation.y=yaw;me.visible=false;if(moving())for(const n of npcs)if(n.alive&&n.st=='ground'&&n.position.distanceTo(me.position)<3.500){hurt(n,200,me);if(state=='end')break}}
show('pface',!!pal&&state=='game');if(pal&&state=='game'){show('team');$('team').textContent=me.name+' ❤ '+Math.ceil(Math.max(0,me.hp))+'\n'+pal.name+(pal.alive?' ❤ '+Math.ceil(pal.hp):' 💀 morreu')}
if($('mapa').style.display=='block')draw2d()}
$('drive').onclick=()=>{if(car){car=null;me.visible=true;me.position.x+=3}else{car=near(cars,5);if(car){me.position.set(car.position.x,0,car.position.z);low=false}}};
$('mapb').onclick=()=>show('mapa');$('open').onclick=()=>{$('revive').disabled=true;show('mk')};
$('card').onclick=()=>$('revive').disabled=false;
$('revive').onclick=()=>{show('mk',false);if(!pal){say('Você está jogando sozinho');return}if(pal.alive){say(pal.name+' ainda está vivo');return}pal.alive=true;pal.hp=100;pal.st='fall';pal.visible=true;pal.position.set(me.position.x+3,90,me.position.z);say(pal.name+' foi salvo e está caindo do céu!')};
const start=$('play').onclick;var go=function(){show('mode',false);start();show('mapb');if(pal)pal.visible=false};
$('play').onclick=()=>{if(left(save)){banScreen();return}$('squad').textContent='';show('mode')};
$('solo').onclick=()=>{noPal();go()};
$('duo').onclick=()=>{const S=$('squad');S.textContent='';if(!pal){const a=db.acc.find(x=>x!=save&&(save.friends||[]).includes(x.name)&&!left(x));pal=mk(person(a?shirtOf(a):0x2fbf4a),a?a.name:'Parceiro');if(a&&a.bot){pal.rich=true;pal.hp=400}pal.position.set(me.position.x+2.200,0,0)}
el('h3',S,'Minha equipe');el('p',S,'🙂 '+me.name+'  +  🙂 '+pal.name);el('button',S,'Começar partida','y').onclick=go};
const ICON={rifle:'<svg viewBox="0 0 40 24"><path fill="#d8dee8" d="M2 9h7l3-3h16v3h10v3H26v3h-8l-2-3h-4l-5 6H2z"/><path fill="#d98a1f" d="M18 14h6l3 8h-5z"/></svg>',
sniper:'<svg viewBox="0 0 40 24"><path fill="#8fbf7a" d="M1 11h8l3-2h16v2h12v2H28l-2 2H14l-5 6H1z"/><path stroke="#55ccff" stroke-width="4" d="M13 5h13"/><path stroke="#d8dee8" stroke-width="2" d="M17 6v4M23 6v4"/></svg>'};
function slots(){[...$('slots').children].forEach((b,i)=>{const t=me.guns[i];b.innerHTML=t?ICON[t]:'';b.className=t&&me.gun==t?'on':'';b.setAttribute('aria-label',t||'vazio');
b.onclick=()=>{if(!t)return;if(me.gun==t){me.body.remove(me.held);me.held=null;me.gun=null;zoom=false;say('Arma guardada: você corre um pouco mais rápido')}else{equip(me,t=='sniper');say('Arma: '+t)}show('aim',me.gun=='sniper');slots()}})}
slots();
let ranked=false,tab='eqA';
const RK=[['Bronze',0,'#8a5a32'],['Prata',200,'#8e9aab'],['Ouro',500,'#c99a12'],['Platina',1000,'#2a9d9a'],['Diamante',1800,'#2f6fe0'],['Mestre',3000,'#b3202c'],['Elite',4500,'#3b1466']];
function emblem(i){const M=[['#cd7f32','#7a4518'],['#e3e9f2','#8e9aab'],['#ffd83d','#b98700'],['#5ff0e0','#178f8a'],['#8fd0ff','#2457d6'],['#ff5a5f','#8d0f1c'],['#c77dff','#3b0a6b']][i],
S=['M20 3L35 9V22Q33 33 20 38Q7 33 5 22V9Z','M20 2L36 8L33 27L20 38L7 27L4 8Z','M20 2L26 8L37 8L34 26L20 38L6 26L3 8L14 8Z','M20 1L36 12L32 30L20 39L8 30L4 12Z','M10 5H30L39 16L20 39L1 16Z','M2 6L12 12L20 1L28 12L38 6L34 28L20 39L6 28Z','M20 0L26 9L39 4L34 17L40 24L29 29L20 40L11 29L0 24L6 17L1 4L14 9Z'][i],
star=(x,y,r)=>'<path fill="#fff" d="M'+[...Array(10)].map((_,k)=>{const a=k*Math.PI/5,q=k%2?r*.45:r;return(x+Math.sin(a)*q).toFixed(1)+' '+(y-Math.cos(a)*q).toFixed(1)}).join('L')+'Z"/>';
return '<svg viewBox="-1 -1 42 42"><path d="'+S+'" fill="'+M[0]+'" stroke="'+M[1]+'" stroke-width="2.5"/>'+(i<3?[...Array(i+1)].map((_,k)=>star(20+(k-i/2)*9,19,4.5)).join(''):i==3?'<path fill="#fff" d="M20 9l8 11-8 11-8-11z"/>':i==4?'<path fill="#fff" d="M13 11h14l5 6-12 15L8 17z"/>':i==5?'<path fill="#ffd83d" d="M11 27l-1-13 6 6 4-9 4 9 6-6-1 13z"/>':star(20,20,11))+'</svg>'}
function tier(){return RK.filter(r=>(save.pts||0)>=r[1]).pop()}
function rankUI(){const t=tier();$('rank').innerHTML=emblem(RK.indexOf(t))+' '+t[0]+' '+(save.pts||0);$('rank').style.background=t[2]}
$('rank').onclick=()=>{const L=$('rl');L.textContent='';RK.forEach((r,i)=>{const d=el('div',L,'');d.style.background='#1f3350';d.style.border='3px solid '+r[2];d.innerHTML=emblem(i);el('b',d,r[0]+(tier()==r?' ✔':''));el('small',d,r[1]+' pontos');el('small',d,['','','🎁 200.000 diamantes','','🎁 Camiseta preta Cristal','🎁 Camiseta preta de Fogo','🎁 200.000 diamantes + foto e banner Elite'][i])});el('p',L,'Abate: 20 pontos. Vitória: 100 pontos.');show('ranks')};
function skinsUI(){const S=$('sk');S.textContent='';for(const k of['f1','f2']){const c=el('div',S,'');el('img',c,'').src=pic({eq:{h:k,s:k,p:k}});el('div',c,KIT[k].n);const b=el('button',c,save[k]?'Está no cofre':'Comprar 💎 200','y');b.style.fontSize='14px';b.disabled=!!save[k];b.onclick=()=>{if(save.dia<200){b.textContent='Faltam diamantes';return}save.dia-=200;save[k]=true;bank();skinsUI()}}}
$('novas').onclick=()=>{skinsUI();show('skins')};
const play2=$('play').onclick;$('play').onclick=()=>{ranked=false;play2()};
$('ranked').onclick=()=>{if(left(save)){banScreen();return}noPal();ranked=true;go()};
const go0=go;go=()=>{go0();if(pal)$('pface').src=pic({shirts:true,shirt:null})};
const marks=[];function mk3(col,o,person3){const g=new T.Group(),m=new T.MeshBasicMaterial({color:col,fog:false});const a=new T.Mesh(person3?cyl(4,6,16):new T.ConeGeometry(7,18,8),m);a.rotation.x=person3?0:Math.PI;a.position.y=24;g.add(a);if(person3){const h=new T.Mesh(ball(5),m);h.position.y=37;g.add(h)}g.visible=false;sc.add(g);marks.push([g,o])}
cars.forEach(c=>mk3(0xe5322d,()=>c));shops.forEach(c=>mk3(0xffd21f,()=>c));mk3(0xffffff,()=>me,true);mk3(0x2fff6a,()=>pal&&pal.alive?pal:null,true);
function mapCam(){blink();for(const w of walls)w.m.scale.y=Math.min(1,(performance.now()-w.m.userData.t)/220);deadCam();emoteStep();if(me.held)me.held.children.forEach((o,i)=>{if(o.userData.sp)o.scale.setScalar(Math.max(.1,Math.sin(performance.now()/120+i*2)))});if(me.deco)me.deco.children.forEach((o,i)=>{if(o.userData.f)o.scale.set(1,1+Math.sin(performance.now()/80+i*2)*.25,1)});const on=false;for(const[g,o]of marks){const t=o();g.visible=on&&!!t;if(g.visible)g.position.set(t.position.x,0,t.position.z)}sc.fog.far=on?3000:900;sc.fog.near=on?2000:250;if(on){cam.position.set(panx,880/mzoom,panz+560/mzoom);cam.lookAt(panx,0,panz)}}
let used=false,waiting=false,carry=0,watch=null;
const HUD=['joy','fire','run','ice','cross','low','slots','med','aim','fog','drive','open'];
function died(by){if(cs){finish('Derrota!');return}car=null;me.st='dead';me.visible=false;for(const i of HUD)show(i,false);
if(!used){used=true;if(pal&&pal.rich&&pal.alive){waiting=true;say(pal.name+' está indo salvar você!')}else{watch=by;$('who').textContent='Você caiu!';show('again')}}else spectate(by)}
function revive(){me.alive=true;me.hp=
