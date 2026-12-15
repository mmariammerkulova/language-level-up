# Page template

This is the page template for the language-practice-page skill. Read this file with a script, take the text between the opening ````html fence and the closing ```` fence exactly as it is, and use it as the page's HTML (see SKILL.md, Step 4). Never retype it.

````html
<!DOCTYPE html>
<html lang="en"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Language Practice</title>
<link rel="preconnect" href="https://fonts.googleapis.com"><link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Fredoka:wght@400..700&family=Noto+Sans:wght@400;500&display=swap">
<style>/* NIGHT ARCADE — glowing kawaii objects floating in a dark room: hanging stars, sparkles, sticker windows, chromatic glow. */
:root{color-scheme:dark;
 --bg:#140C20;--panel:rgba(38,24,56,.78);--solid:#27183C;--soft:rgba(255,236,248,.06);--field:rgba(255,236,248,.07);
 --ink:#FFF1F7;--title:#FFF5EC;--line:rgba(255,200,230,.20);--edge:rgba(255,200,230,.5);--muted:#C9B5D6;
 --btn:linear-gradient(135deg,#FF8AB6,#FFA472);--acc-ink:#2A0E22;--btn-sh:0 4px 0 #B8436E,0 0 24px rgba(255,138,182,.45);
 --btn2:linear-gradient(135deg,#86E6F0,#BBA3FF);--acc2-ink:#1B1030;--btn2-sh:0 4px 0 #5A64B8,0 0 22px rgba(134,230,240,.35);
 --hi:#FF8AB6;--hi-ink:#2A0E22;--you:linear-gradient(135deg,#3C58D6,#8558D9);--you-ink:#FFFFFF;--mark:rgba(255,211,110,.26);
 --ok:#8EF0B4;--bad:#FF8F80;--focus:#86E6F0;--hover:rgba(255,255,255,.08);--track:rgba(255,255,255,.09);
 --grad:linear-gradient(90deg,#86E6F0,#FF8AB6 55%,#FFD36E);
 --orb:radial-gradient(circle at 50% 46%,rgba(255,138,182,.30),rgba(134,230,240,.12) 36%,transparent 66%);
 --screen:#1C1130;--screen-in:rgba(134,230,240,.18);
 --navbg:rgba(30,18,46,.88);--scrim:rgba(10,5,16,.55);--blur:blur(12px);
 --glow:0 0 0 1px rgba(255,138,182,.06),0 24px 60px -24px rgba(255,138,182,.40);
 --card-glow:0 0 0 2px rgba(255,138,182,.25),0 20px 60px -16px rgba(255,138,182,.45);
 --portal:radial-gradient(circle closest-side,#1B1030 84%,transparent 87%),conic-gradient(from 200deg,#FF8AB6,#FFD36E,#86E6F0,#BBA3FF,#FF8AB6);
 --portal-sh:0 0 34px rgba(255,138,182,.5);--chip:rgba(255,255,255,.09);
 --title-fx:-2px 0 0 rgba(134,230,240,.8),2px 0 0 rgba(255,95,162,.8),0 0 28px rgba(255,138,182,.55);
 --mascot-fx:drop-shadow(-2px 0 0 rgba(134,230,240,.75)) drop-shadow(2px 0 0 rgba(255,95,162,.7)) drop-shadow(0 0 16px rgba(255,170,120,.5));
 --deco-fx:drop-shadow(0 0 7px currentColor);
 --d1:#FF8AB6;--d2:#FFA472;--d3:#86E6F0;--d4:#FFD36E;--d5:#FFF4EC;
 --stk1:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24'%3E%3Cpath d='M12 0C13 8 16 11 24 12C16 13 13 16 12 24C11 16 8 13 0 12C8 11 11 8 12 0Z' fill='%23FFD36E'/%3E%3C/svg%3E");--stk2:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 32 24'%3E%3Ccircle cx='9' cy='9' r='7.5' fill='%23FF8AB6'/%3E%3Ccircle cx='21' cy='9' r='7.5' fill='%2386E6F0' fill-opacity='.9'/%3E%3Ccircle cx='15' cy='17' r='7' fill='%23FFD36E' fill-opacity='.9'/%3E%3C/svg%3E");
 --orb-blur:70px;--orb-o:.5;--grain-o:.2;--grain-mode:overlay;
 --stars:radial-gradient(1.4px 1.4px at 22px 34px,#fff,transparent),radial-gradient(1px 1px at 140px 90px,#FFE6B0,transparent),radial-gradient(1.2px 1.2px at 80px 160px,#CFE0FF,transparent),radial-gradient(1px 1px at 190px 200px,#FFC6E0,transparent);
 --stars-size:230px 240px}
.sky .o1{width:44vmax;height:44vmax;right:-16vmax;top:-18vmax;background:radial-gradient(circle,#FF6FA8,#C8306E 50%,transparent 70%)}
.sky .o2{width:54vmax;height:54vmax;left:-22vmax;bottom:-26vmax;background:radial-gradient(circle,#4A6BFF,#2A2FA0 50%,transparent 70%)}
.sky .o3{width:22vmax;height:22vmax;right:6vmax;top:52vh;background:radial-gradient(circle,#FFA472,transparent 70%);opacity:.35}
.sky .o4{width:16vmax;height:16vmax;left:16vw;top:8vh;background:radial-gradient(circle,#BBA3FF,transparent 70%);opacity:.3}
.sky .stars{opacity:.6}

:root{--display:"Fredoka","Noto Sans JP",system-ui,sans-serif;--latin:"Fredoka","Noto Sans JP",system-ui,sans-serif;--body:"Noto Sans JP","Hiragino Sans","Hiragino Kaku Gothic ProN","Yu Gothic UI","Yu Gothic","Meiryo",system-ui,sans-serif;--r:24px;
 --spk:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24'%3E%3Cpath d='M12 0C13 8 16 11 24 12C16 13 13 16 12 24C11 16 8 13 0 12C8 11 11 8 12 0Z' fill='%23000'/%3E%3C/svg%3E")}
*{box-sizing:border-box;min-width:0}
html{background:var(--bg)}
body{margin:0;background:var(--bg);color:var(--ink);font:400 16px/1.6 var(--latin);overflow-x:clip;min-height:100vh}
/* target language: always the plain, regular-weight, even-stroke font that mainstream textbooks use (the matching Noto Sans family, chosen by script) — never stylized, never bold */
.tl,.tl *{font-family:var(--body)!important;font-weight:400!important;letter-spacing:0!important;text-transform:none!important}
b,strong{font-weight:600}
button,textarea,input,select{font:inherit;color:inherit}button{cursor:pointer}
a{color:var(--ink);text-decoration-color:var(--hi)}a:hover{color:var(--hi)}
:focus-visible{outline:3px solid var(--focus);outline-offset:2px}
::selection{background:var(--hi);color:var(--hi-ink)}
[hidden],p.note:empty{display:none!important}
.sky,.deco{position:fixed;inset:0;z-index:0;pointer-events:none;overflow:hidden}
.sky i{position:absolute;border-radius:50%;filter:blur(var(--orb-blur));opacity:var(--orb-o);animation:drift 40s ease-in-out infinite alternate}
.sky .o2{animation-duration:52s;animation-direction:alternate-reverse}.sky .o3{animation-duration:34s}.sky .o4{animation-duration:46s;animation-direction:alternate-reverse}
.sky .stars{position:absolute;inset:0;background-image:var(--stars);background-size:var(--stars-size)}
.sky .grain{position:absolute;inset:0;width:100%;height:100%;opacity:var(--grain-o);mix-blend-mode:var(--grain-mode)}
@keyframes drift{to{transform:translate(5vw,-4vh) scale(1.1)}}
.deco span,.hd{position:absolute;display:block;color:var(--c);filter:var(--deco-fx);pointer-events:none}
.deco svg,.hd svg{display:block;width:100%;height:auto;overflow:visible}
.fl{animation:fl 7s ease-in-out infinite alternate}.tw{animation:tw 3.8s ease-in-out infinite}.sw{transform-origin:50% 0;animation:sw 6s ease-in-out infinite alternate}
@keyframes fl{to{transform:translateY(-10px) rotate(7deg)}}@keyframes tw{50%{transform:scale(.68);opacity:.55}}@keyframes sw{from{transform:rotate(-5deg)}to{transform:rotate(5deg)}}
.wrap{position:relative;z-index:1;max-width:1180px;margin:0 auto;padding:40px max(4vw,16px) 72px}
header{position:relative;display:grid;grid-template-columns:auto minmax(0,1fr) auto;gap:24px;align-items:center;padding:0 0 26px}
#avatar{width:118px;height:118px;flex:none;border-radius:50%;background:var(--portal);display:grid;place-items:center;box-shadow:var(--portal-sh)}
#avatar svg{width:98px;height:106px;overflow:visible;filter:var(--mascot-fx);margin-top:-4px}
.cb{transform-origin:50% 100%;animation:bob 2.8s ease-in-out infinite}.m-thinking .cb{animation:tilt 1.8s ease-in-out infinite}.m-surprised .cb{animation:hop .6s ease-out 2}
@keyframes bob{50%{transform:translateY(-3px)}}@keyframes tilt{25%{transform:rotate(-3deg)}75%{transform:rotate(3deg)}}@keyframes hop{40%{transform:translateY(-10px)}}
.kick{display:inline-flex;gap:10px;align-items:center;margin:0 0 12px;padding:6px 14px;border-radius:999px;background:var(--chip);font:500 13px/1 var(--latin);color:var(--ink)}
.kick .tl{font-size:14px}.kick::before{content:"";width:12px;height:12px;background:var(--hi);-webkit-mask:var(--spk) center/contain no-repeat;mask:var(--spk) center/contain no-repeat}
h1{font:700 clamp(32px,6.4vw,64px)/1 var(--display);margin:0;color:var(--title);text-shadow:var(--title-fx);letter-spacing:-.01em;text-wrap:balance}
.sub{margin:10px 0 0;color:var(--muted);line-height:1.5;max-width:54ch;text-wrap:pretty}
nav{display:flex;gap:4px;margin:0 0 26px;padding:6px;border-radius:999px;background:var(--panel);box-shadow:inset 0 0 0 2px var(--line);width:max-content;max-width:100%;-webkit-backdrop-filter:var(--blur);backdrop-filter:var(--blur)}
.tab{border:0;border-radius:999px;background:transparent;padding:10px 20px;min-height:46px;font:500 15px/1 var(--latin);color:var(--muted);display:flex;gap:8px;align-items:center}
.tab:hover{color:var(--ink);background:var(--hover)}
.tab[aria-selected=true]{background:var(--btn);color:var(--acc-ink);box-shadow:var(--btn-sh)}
.tab[aria-selected=true]::before{content:"";width:12px;height:12px;flex:none;background:currentColor;-webkit-mask:var(--spk) center/contain no-repeat;mask:var(--spk) center/contain no-repeat}
.panel{background:var(--panel);border:2px solid var(--line);border-radius:var(--r);box-shadow:var(--glow);-webkit-backdrop-filter:var(--blur);backdrop-filter:var(--blur)}
#chatBox,.flash>.panel:first-child,.drill>.panel:first-child{position:relative}
#chatBox::before,.flash>.panel:first-child::before,.drill>.panel:first-child::before{content:"";position:absolute;z-index:2;width:48px;height:48px;top:-24px;right:30px;background:var(--stk1) center/contain no-repeat;filter:var(--deco-fx);pointer-events:none;animation:tw 4.2s ease-in-out infinite}
#chatBox::after,.flash>.panel:first-child::after,.drill>.panel:first-child::after{content:"";position:absolute;z-index:2;width:56px;height:42px;bottom:-18px;left:-16px;background:var(--stk2) center/contain no-repeat;filter:var(--deco-fx);pointer-events:none;animation:fl 7s ease-in-out infinite alternate}
.grid,.flash,.drill{display:grid;gap:24px;align-items:start}
.grid{grid-template-columns:minmax(0,1.55fr) minmax(0,1fr)}.flash,.drill{grid-template-columns:minmax(0,1.3fr) minmax(0,1fr)}
#chatBox{display:flex;flex-direction:column;height:min(72vh,760px)}
#log{flex:1;overflow-y:auto;padding:22px;display:flex;flex-direction:column;gap:14px}
.msg{max-width:86%;display:flex;flex-direction:column;gap:6px}.msg.b{align-self:flex-start}.msg.u{align-self:flex-end;align-items:flex-end}
.bub{border:2px solid var(--line);border-radius:22px;padding:12px 18px;font-size:18px;line-height:1.95;background:var(--soft)}
.b .bub{border-top-left-radius:6px}.u .bub{background:var(--you);color:var(--you-ink);border-color:transparent;border-top-right-radius:6px}
rt{font-size:.55em;color:var(--muted)}.u rt{color:inherit;opacity:.8}
body.kc:not(.furi) rt{display:none}
.kj{cursor:pointer;border-radius:6px;text-decoration:underline dotted var(--muted);text-decoration-thickness:1px;text-underline-offset:6px}.kj:hover,.kj.on{background:var(--mark)}
.w .kj{text-decoration:none}
#kback{position:fixed;inset:0;z-index:49;background:var(--scrim);cursor:pointer}
#kcard{position:fixed;z-index:50;left:50%;bottom:max(16px,env(safe-area-inset-bottom));transform:translateX(-50%);width:min(440px,calc(100vw - 20px));padding:22px;max-height:60vh;overflow-y:auto;background:var(--solid);box-shadow:var(--card-glow)}
#kcard .kw{display:flex;align-items:baseline;gap:14px;flex-wrap:wrap;padding-right:48px}#kcard .kw .tl{font-size:34px;line-height:1.3}#kcard .kr{font-size:18px;color:var(--muted)}
#kcard .km{margin:6px 0 12px;font-size:16px}
.kc1{display:grid;grid-template-columns:56px minmax(0,1fr);gap:12px;align-items:center;border-top:2px dashed var(--line);padding:10px 0}.kc1 .kb{font-size:40px;line-height:1;text-align:center}.kc1 p{margin:0;font-size:14px;line-height:1.5}
#gloss{display:block;padding-right:60px}#gloss .kc1 p .tl{font-size:inherit}#kX,#gX{position:absolute;top:12px;right:12px;width:44px;height:44px;border:0;border-radius:50%;background:var(--hover);color:var(--ink);font-size:22px;line-height:1;display:flex;align-items:center;justify-content:center;padding:0}
.tools{display:flex;gap:18px;flex-wrap:wrap;align-items:center;margin-top:2px}
.tr{font-size:14px;color:var(--muted);padding-left:12px;border-left:3px solid var(--d3)}
.fb{font-size:14px;max-width:100%;text-align:left;background:var(--soft);border:2px dashed var(--line);border-radius:16px;padding:8px 14px;display:flex;flex-direction:column;gap:6px}
.fb.ok{border-style:solid;border-color:var(--ok)}
.note{font-size:13px;color:var(--muted)}.typing{color:var(--muted);font-size:15px;animation:pulse 2.4s ease-in-out infinite}@keyframes pulse{50%{opacity:.45}}
form.say{display:flex;gap:12px;padding:16px;border-top:2px solid var(--line);align-items:stretch}
textarea,input[type=text]{border:2px solid var(--edge);border-radius:18px;padding:12px 16px;background:var(--field);font-size:17px;color:var(--ink)}
textarea::placeholder,input::placeholder{color:var(--muted)}
textarea:focus,input[type=text]:focus{outline:none;border-color:var(--focus)}
textarea{flex:1;resize:none;min-height:52px;max-height:160px}
.btn{border:0;border-radius:999px;background:var(--btn);color:var(--acc-ink);padding:12px 22px;font:600 15px/1.2 var(--latin);min-height:48px;white-space:nowrap;box-shadow:var(--btn-sh);display:inline-flex;align-items:center;justify-content:center;gap:8px;transition:transform .15s,filter .15s}
.btn:hover{filter:brightness(1.07);transform:translateY(-1px)}.btn:active{transform:translateY(3px);box-shadow:none}
.btn.acc{background:var(--btn2);color:var(--acc2-ink);box-shadow:var(--btn2-sh)}
.btn.ghost{background:transparent;color:var(--ink);box-shadow:inset 0 0 0 2px var(--edge)}.btn.ghost:hover{background:var(--hover)}
.btn:disabled{opacity:.45;cursor:default;transform:none}
.mic.on{background:var(--btn2);color:var(--acc2-ink)}
.bar{display:flex;gap:20px;flex-wrap:wrap;padding:14px 22px 0;align-items:center}.bar:not(:has(> :not([hidden]))){display:none}
select{border:2px solid var(--edge);border-radius:12px;background:var(--field);color:var(--ink);padding:4px 10px;min-height:36px;font-size:13px}
aside{position:sticky;top:14px;padding:22px;display:flex;flex-direction:column;gap:12px;max-height:calc(100vh - 28px);overflow-y:auto}
aside>div:empty{display:none}
h2{font:600 24px/1.1 var(--display);margin:0 0 4px;color:var(--title)}
h3{font:500 14px/1.2 var(--latin);margin:20px 0 10px;color:var(--muted);display:flex;gap:8px;align-items:center}
h3::before{content:"";width:10px;height:10px;flex:none;background:var(--d4);-webkit-mask:var(--spk) center/contain no-repeat;mask:var(--spk) center/contain no-repeat}
.empty{color:var(--muted);font-size:15px}
.mis{border:2px solid var(--line);border-radius:16px;padding:12px 14px;background:var(--soft);display:flex;flex-direction:column;gap:4px}
.wrong{text-decoration:line-through;text-decoration-color:var(--bad);text-decoration-thickness:2px}.right{color:var(--ok)}
ul{margin:4px 0;padding-left:20px}li{margin:4px 0}
.hist button{display:block;width:100%;text-align:left;border:0;border-bottom:2px dashed var(--line);background:none;padding:10px 0;font-size:14px;color:var(--ink)}.hist button:hover{color:var(--hi)}
.start{margin:auto;text-align:center;padding:28px;display:flex;flex-direction:column;gap:16px;align-items:center;max-width:440px}
.start .tl{font-size:22px!important;line-height:1.9}
.pad{padding:24px}
.cardbox{position:relative;min-height:320px;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:12px;text-align:center;padding:40px 28px 28px;cursor:pointer;border:3px solid var(--line);border-radius:28px;background:var(--orb),var(--screen);box-shadow:inset 0 0 40px var(--screen-in)}
.cardbox::before{content:"";position:absolute;top:14px;left:18px;width:44px;height:10px;background:radial-gradient(circle at 5px 5px,var(--d1) 4px,transparent 4.5px),radial-gradient(circle at 21px 5px,var(--d5) 4px,transparent 4.5px),radial-gradient(circle at 37px 5px,var(--d3) 4px,transparent 4.5px)}
.cardbox:hover{border-color:var(--hi)}
.big{font-size:clamp(44px,10vw,76px);line-height:1.15;color:var(--title)}
.rd{font-size:22px;color:var(--muted)}.mn{font-size:20px;font-weight:500}
.row{display:flex;gap:16px;flex-wrap:wrap;align-items:center}.row>.btn,.row>input{min-height:48px}
.q{font-size:clamp(32px,6vw,50px);line-height:1.2;color:var(--title)}
.form{display:inline-block;background:var(--btn2);color:var(--acc2-ink);padding:4px 14px;border-radius:999px;font-size:15px;font-weight:500}
.res{min-height:0;margin-top:16px;font-size:16px}.res:empty{margin:0}
.fchips{display:flex;flex-wrap:wrap;gap:6px 20px}
.fchip{border:0;background:none;padding:4px 0;min-height:32px;font-size:14px;color:var(--muted)}
.fchip::before{content:"";display:inline-block;width:16px;height:16px;margin-right:8px;vertical-align:-3px;border:2px solid var(--muted);border-radius:6px}
.fchip[aria-pressed=true]{color:var(--ink)}.fchip[aria-pressed=true]::before{background:var(--hi);border-color:var(--hi)}
.fchip:disabled{opacity:.5}
.meter{display:grid;grid-template-columns:minmax(0,9em) minmax(0,1fr) 3.2em;gap:10px;align-items:center;font-size:13px;margin:6px 0}
.meter i,.mrow i{display:block;height:10px;border-radius:999px;background:var(--grad)}.meter s,.mrow s{display:block;height:10px;border-radius:999px;background:var(--track);text-decoration:none;overflow:hidden}
.meter span:last-child{text-align:right;font-variant-numeric:tabular-nums}
.stepper{display:flex;align-items:center;gap:12px}.stepper b{font:700 30px var(--display);min-width:2.2em;text-align:center;color:var(--title)}
.stepper .mini{width:48px;height:48px;font-size:22px;border-radius:50%;background:var(--hover);text-decoration:none;justify-content:center;padding:0}.stepper .mini:hover{color:var(--ink);filter:brightness(1.1)}
ul.mine{list-style:none;padding:0;margin:0;display:flex;flex-direction:column}ul.mine li{display:flex;justify-content:space-between;gap:8px;margin:0;align-items:center;border-bottom:2px dashed var(--line);padding:6px 0}
#addTxt{display:block;margin-top:8px;width:100%}#addTxt+.row{margin-top:16px!important}.cardbox+.row{margin-top:20px!important}
#story{font-size:20px;line-height:2.2;margin-top:16px}#story h3{font-size:24px;line-height:1.8;color:var(--title);margin:0 0 10px}#story h3::before{display:none}
.rl{margin:0 0 6px}.rl .tr{display:block;font-size:14px;line-height:1.5;margin:2px 0 12px}
.w{border:0;background:none;padding:0 1px;margin:0;font:inherit;color:inherit;line-height:inherit;border-radius:6px;cursor:pointer}.w:hover,.w.on{background:var(--mark)}
#gloss{position:sticky;bottom:10px;margin-top:16px;font-size:16px;background:var(--solid);border-style:solid;box-shadow:var(--card-glow)}#gloss .tl{font-size:20px}
.rq{border-bottom:2px dashed var(--line);padding:10px 0}.rq summary{cursor:pointer;font-size:18px;line-height:1.9}.rq summary::marker{color:var(--hi)}
.mrow{display:grid;grid-template-columns:minmax(0,11em) minmax(0,1fr) minmax(0,8em);gap:12px;align-items:center;width:100%;border:0;border-bottom:2px dashed var(--line);background:none;padding:12px 8px;text-align:left;font-size:15px;min-height:48px;color:var(--ink);border-radius:12px}
.mrow:hover{background:var(--hover)}.mrow[aria-pressed=true]{background:var(--soft)}.mrow i{height:12px}.mrow span:last-child{text-align:right;font-variant-numeric:tabular-nums}.mrow small{color:var(--muted)}
#mList{display:flex;flex-direction:column;gap:10px}#mH{margin-bottom:12px}
footer{margin-top:36px;text-align:center}footer .mini{margin-left:14px}
/* the learner's own look (SKILL.md Step 3b) lives in <style id="look">; the footer button switches it off and on, and [data-look] decoration hides with it */
html.classic [data-look]{display:none!important}
.mini{border:0;background:none;border-radius:6px;padding:4px 0;min-height:32px;display:inline-flex;align-items:center;color:var(--ink);font-size:14px;font-weight:500;text-decoration:underline;text-decoration-color:var(--hi);text-decoration-thickness:2px;text-underline-offset:5px}
.mini:hover{color:var(--hi)}.mini:disabled{opacity:.5;text-decoration:none}
label.note{display:inline-flex;align-items:center;gap:10px}
.smL{display:none}
@media(max-width:880px){.grid,.flash,.drill{grid-template-columns:minmax(0,1fr)}aside{position:static;max-height:none}#chatBox{height:70vh}}
@media(max-width:600px){
 .lgL{display:none}.smL{display:inline}
 .wrap{padding:44px 14px 124px}
 header{grid-template-columns:auto minmax(0,1fr);gap:14px;padding-bottom:22px}
 #avatar{width:86px;height:86px}#avatar svg{width:72px;height:78px}
 header .hd:first-child{left:70px}header .hd:nth-child(3){left:76px;top:68px}
 h1{font-size:30px}.sub{font-size:14px;margin-top:6px}.kick{margin-bottom:8px;background:var(--solid)}
 .furi{grid-column:1/-1;justify-content:space-between}
 nav{position:fixed;left:10px;right:10px;bottom:max(10px,env(safe-area-inset-bottom));z-index:40;margin:0;width:auto;display:grid;grid-template-columns:repeat(5,minmax(0,1fr));gap:2px;padding:6px;border-radius:26px;background:var(--navbg);box-shadow:inset 0 0 0 2px var(--line),var(--glow);-webkit-backdrop-filter:blur(14px);backdrop-filter:blur(14px)}
 .tab{flex-direction:column;justify-content:center;gap:4px;padding:8px 2px;min-height:54px;font-size:12px;border-radius:20px}
 .tab::before{content:"";width:10px;height:10px;background:currentColor;opacity:.35;-webkit-mask:var(--spk) center/contain no-repeat;mask:var(--spk) center/contain no-repeat}
 .tab[aria-selected=true]::before{opacity:1}
 #chatBox{height:calc(100dvh - 290px);min-height:440px}
 #log{padding:14px}.bub{font-size:17px}.msg{max-width:94%}
 .pad{padding:18px}form.say{padding:12px;gap:10px}.row{gap:12px}.bar{padding:12px 16px 0}
 #kcard{bottom:calc(84px + env(safe-area-inset-bottom))}#gloss{bottom:84px}
 .mrow{grid-template-columns:minmax(0,1fr) auto}.mrow s{grid-column:1/-1;grid-row:2}.mrow small{display:block}
 .deco span{transform:scale(.8)}
}
@media(prefers-reduced-motion:reduce){.cb,.sky i,.typing,.fl,.tw,.sw,#chatBox::before,#chatBox::after{animation:none!important}}
.grain-top{position:fixed;inset:0;width:100%;height:100%;z-index:70;pointer-events:none;opacity:var(--gt-o);mix-blend-mode:var(--gt-mode)}
.sky .grain{filter:contrast(1.4)}
:root{--grain-o:.32;--gt-o:.16;--gt-mode:overlay;--speck:none}
@media(max-width:600px){.deco span{transform:scale(.75)}}

.sky .ribbons{position:absolute;inset:0;width:100%;height:100%;filter:blur(1.5px)}
.sky .beam{position:absolute;left:50%;top:0;width:min(120vw,1400px);height:100vh;transform:translateX(-50%);clip-path:polygon(38% 0,62% 0,88% 100%,12% 100%);background:linear-gradient(180deg,var(--beam),transparent 85%);opacity:.5}
.panel{outline:1.5px solid var(--frame);outline-offset:9px}
aside.panel,#kcard,#gloss{outline:none}
.start{position:relative}
.start::before{content:"GO!";position:absolute;top:4px;right:8px;transform:rotate(12deg);font:700 34px/1 var(--display);color:var(--d5);text-shadow:-2px 0 0 var(--d3),2px 0 0 var(--d1),3px 4px 0 var(--sticker-sh);letter-spacing:.02em}
@media(max-width:600px){.panel{outline-offset:6px}.start::before{right:4px;font-size:28px}}
:root{--r1:#4A6BFF;--r2:#FF8AB6;--r3:#FFA472;--halo:#FFF1F7;--beam:rgba(134,230,240,.22);--frame:rgba(255,241,247,.16);--sticker-sh:rgba(0,0,0,.45);
 --deco-fx:drop-shadow(3px 4px 0 rgba(10,4,20,.55)) drop-shadow(0 0 8px currentColor)}
</style></head><body>
<div class="sky" aria-hidden="true"><i class="o1"></i><i class="o2"></i><i class="o3"></i><i class="o4"></i><div class="beam"></div><svg class="ribbons" viewBox="0 0 1000 1000" preserveAspectRatio="none"><defs><linearGradient id="rg1" x1="0" x2="1"><stop offset="0" style="stop-color:var(--r1)"/><stop offset=".5" style="stop-color:var(--r2)"/><stop offset="1" style="stop-color:var(--r3)"/></linearGradient><linearGradient id="rg2" x1="0" x2="1"><stop offset="0" style="stop-color:var(--r3)"/><stop offset="1" style="stop-color:var(--r1)"/></linearGradient></defs>
<path d="M-60 820 C180 650 330 960 540 790 S880 620 1060 730" stroke="url(#rg1)" stroke-width="70" fill="none" stroke-linecap="round" vector-effect="non-scaling-stroke" opacity=".5"/>
<path d="M-60 860 C200 720 340 1000 560 840 S900 690 1060 790" style="stroke:var(--d5)" stroke-width="3" fill="none" stroke-linecap="round" vector-effect="non-scaling-stroke" opacity=".5"/>
<path d="M1060 120 C860 260 760 60 560 170 S220 330 -60 230" stroke="url(#rg2)" stroke-width="44" fill="none" stroke-linecap="round" vector-effect="non-scaling-stroke" opacity=".35"/></svg><b class="stars"></b><svg class="grain"><filter id="grn"><feTurbulence type="fractalNoise" baseFrequency=".85" numOctaves="2" stitchTiles="stitch"/><feColorMatrix type="saturate" values="0"/></filter><rect width="100%" height="100%" filter="url(#grn)"/></svg></div>
<div class="deco" aria-hidden="true"><span class="sw" style="--c:var(--d5);left:4%;top:0%;width:26px;animation-delay:-0s"><svg viewBox="0 0 24 84"><line x1="12" y1="0" x2="12" y2="60" stroke="currentColor" stroke-width="1" opacity=".55"/><path transform="translate(0 58)" d="M12 2l2.9 6.6 7.1.6-5.4 4.7 1.7 7-6.3-3.8-6.3 3.8 1.7-7L2 9.2l7.1-.6z" fill="currentColor" stroke="currentColor" stroke-width="2" stroke-linejoin="round"/></svg></span><span class="sw" style="--c:var(--d4);left:10%;top:0%;width:18px;animation-delay:-1.5s"><svg viewBox="0 0 24 70"><line x1="12" y1="0" x2="12" y2="48" stroke="currentColor" stroke-width="1" opacity=".55"/><path transform="translate(0 46)" d="M12 0C13 8 16 11 24 12C16 13 13 16 12 24C11 16 8 13 0 12C8 11 11 8 12 0Z" fill="currentColor"/></svg></span><span class="sw" style="--c:var(--d1);left:16%;top:0%;width:20px;animation-delay:-2.5s"><svg viewBox="0 0 24 84"><line x1="12" y1="0" x2="12" y2="60" stroke="currentColor" stroke-width="1" opacity=".55"/><path transform="translate(0 58)" d="M12 2l2.9 6.6 7.1.6-5.4 4.7 1.7 7-6.3-3.8-6.3 3.8 1.7-7L2 9.2l7.1-.6z" fill="currentColor" stroke="currentColor" stroke-width="2" stroke-linejoin="round"/></svg></span><span class="sw" style="--c:var(--d3);left:24%;top:0%;width:14px;animation-delay:-0.4s"><svg viewBox="0 0 24 70"><line x1="12" y1="0" x2="12" y2="48" stroke="currentColor" stroke-width="1" opacity=".55"/><path transform="translate(0 46)" d="M12 0C13 8 16 11 24 12C16 13 13 16 12 24C11 16 8 13 0 12C8 11 11 8 12 0Z" fill="currentColor"/></svg></span><span class="sw" style="--c:var(--d4);left:58%;top:0%;width:14px;animation-delay:-3s"><svg viewBox="0 0 24 70"><line x1="12" y1="0" x2="12" y2="48" stroke="currentColor" stroke-width="1" opacity=".55"/><path transform="translate(0 46)" d="M12 0C13 8 16 11 24 12C16 13 13 16 12 24C11 16 8 13 0 12C8 11 11 8 12 0Z" fill="currentColor"/></svg></span><span class="sw" style="--c:var(--d2);left:66%;top:0%;width:18px;animation-delay:-1.1s"><svg viewBox="0 0 24 84"><line x1="12" y1="0" x2="12" y2="60" stroke="currentColor" stroke-width="1" opacity=".55"/><path transform="translate(0 58)" d="M12 2l2.9 6.6 7.1.6-5.4 4.7 1.7 7-6.3-3.8-6.3 3.8 1.7-7L2 9.2l7.1-.6z" fill="currentColor" stroke="currentColor" stroke-width="2" stroke-linejoin="round"/></svg></span><span class="sw" style="--c:var(--d3);left:78%;top:0%;width:24px;animation-delay:-0.8s"><svg viewBox="0 0 24 84"><line x1="12" y1="0" x2="12" y2="60" stroke="currentColor" stroke-width="1" opacity=".55"/><path transform="translate(0 58)" d="M12 2l2.9 6.6 7.1.6-5.4 4.7 1.7 7-6.3-3.8-6.3 3.8 1.7-7L2 9.2l7.1-.6z" fill="currentColor" stroke="currentColor" stroke-width="2" stroke-linejoin="round"/></svg></span><span class="sw" style="--c:var(--d5);left:85%;top:0%;width:20px;animation-delay:-2s"><svg viewBox="0 0 24 70"><line x1="12" y1="0" x2="12" y2="48" stroke="currentColor" stroke-width="1" opacity=".55"/><path transform="translate(0 46)" d="M12 0C13 8 16 11 24 12C16 13 13 16 12 24C11 16 8 13 0 12C8 11 11 8 12 0Z" fill="currentColor"/></svg></span><span class="sw" style="--c:var(--d5);left:92%;top:0%;width:30px;animation-delay:-2.2s"><svg viewBox="0 0 24 84"><line x1="12" y1="0" x2="12" y2="60" stroke="currentColor" stroke-width="1" opacity=".55"/><path transform="translate(0 58)" d="M12 2l2.9 6.6 7.1.6-5.4 4.7 1.7 7-6.3-3.8-6.3 3.8 1.7-7L2 9.2l7.1-.6z" fill="currentColor" stroke="currentColor" stroke-width="2" stroke-linejoin="round"/></svg></span><span class="tw" style="--c:var(--d5);left:2.5%;top:26%;width:34px;animation-delay:-0s"><svg viewBox="0 0 24 24"><path d="M12 0C13 8 16 11 24 12C16 13 13 16 12 24C11 16 8 13 0 12C8 11 11 8 12 0Z" fill="currentColor"/></svg></span><span class="tw" style="--c:var(--d4);left:95%;top:36%;width:26px;animation-delay:-1.2s"><svg viewBox="0 0 24 24"><path d="M12 0C13 8 16 11 24 12C16 13 13 16 12 24C11 16 8 13 0 12C8 11 11 8 12 0Z" fill="currentColor"/></svg></span><span class="tw" style="--c:var(--d4);left:44%;top:2.5%;width:18px;animation-delay:-0.6s"><svg viewBox="0 0 24 24"><path d="M12 0C13 8 16 11 24 12C16 13 13 16 12 24C11 16 8 13 0 12C8 11 11 8 12 0Z" fill="currentColor"/></svg></span><span class="tw" style="--c:var(--d5);left:72%;top:13%;width:14px;animation-delay:-2s"><svg viewBox="0 0 24 24"><path d="M12 0C13 8 16 11 24 12C16 13 13 16 12 24C11 16 8 13 0 12C8 11 11 8 12 0Z" fill="currentColor"/></svg></span><span class="tw" style="--c:var(--d4);left:30%;top:95%;width:16px;animation-delay:-1s"><svg viewBox="0 0 24 24"><path d="M12 0C13 8 16 11 24 12C16 13 13 16 12 24C11 16 8 13 0 12C8 11 11 8 12 0Z" fill="currentColor"/></svg></span><span class="tw" style="--c:var(--d4);left:12%;top:70%;width:14px;animation-delay:-2.8s"><svg viewBox="0 0 24 24"><path d="M12 0C13 8 16 11 24 12C16 13 13 16 12 24C11 16 8 13 0 12C8 11 11 8 12 0Z" fill="currentColor"/></svg></span><span class="tw" style="--c:var(--d5);left:84%;top:92%;width:22px;animation-delay:-0.3s"><svg viewBox="0 0 24 24"><path d="M12 0C13 8 16 11 24 12C16 13 13 16 12 24C11 16 8 13 0 12C8 11 11 8 12 0Z" fill="currentColor"/></svg></span><span class="tw" style="--c:var(--d1);left:97%;top:58%;width:14px;animation-delay:-1.7s"><svg viewBox="0 0 24 24"><path d="M12 0C13 8 16 11 24 12C16 13 13 16 12 24C11 16 8 13 0 12C8 11 11 8 12 0Z" fill="currentColor"/></svg></span><span class="fl" style="--c:var(--d1);left:6.5%;top:52%;width:30px;animation-delay:-0s"><svg viewBox="0 0 24 24"><path d="M12 2l2.9 6.6 7.1.6-5.4 4.7 1.7 7-6.3-3.8-6.3 3.8 1.7-7L2 9.2l7.1-.6z" fill="currentColor" stroke="currentColor" stroke-width="2" stroke-linejoin="round"/><ellipse cx="9.5" cy="10" rx="1.8" ry="1" fill="#fff" opacity=".6"/></svg></span><span class="tw" style="--c:var(--d4);left:97%;top:12%;width:16px;animation-delay:-2.6s"><svg viewBox="0 0 24 24"><path d="M12 2l2.9 6.6 7.1.6-5.4 4.7 1.7 7-6.3-3.8-6.3 3.8 1.7-7L2 9.2l7.1-.6z" fill="currentColor" stroke="currentColor" stroke-width="2" stroke-linejoin="round"/><ellipse cx="9.5" cy="10" rx="1.8" ry="1" fill="#fff" opacity=".6"/></svg></span><span class="fl" style="--c:var(--d2);left:52%;top:97%;width:18px;animation-delay:-1.3s"><svg viewBox="0 0 24 24"><path d="M12 2l2.9 6.6 7.1.6-5.4 4.7 1.7 7-6.3-3.8-6.3 3.8 1.7-7L2 9.2l7.1-.6z" fill="currentColor" stroke="currentColor" stroke-width="2" stroke-linejoin="round"/><ellipse cx="9.5" cy="10" rx="1.8" ry="1" fill="#fff" opacity=".6"/></svg></span><span class="fl" style="--c:var(--d1);left:91%;top:64%;width:32px;animation-delay:-1s"><svg viewBox="0 0 24 24"><path d="M12 21s-8-5.2-8-11a4.5 4.5 0 0 1 8-2.8A4.5 4.5 0 0 1 20 10c0 5.8-8 11-8 11z" fill="currentColor"/><ellipse cx="8.5" cy="8.5" rx="2" ry="1.2" fill="#fff" opacity=".6" transform="rotate(-30 8.5 8.5)"/></svg></span><span class="fl" style="--c:var(--d2);left:1.5%;top:40%;width:18px;animation-delay:-2.6s"><svg viewBox="0 0 24 24"><path d="M12 21s-8-5.2-8-11a4.5 4.5 0 0 1 8-2.8A4.5 4.5 0 0 1 20 10c0 5.8-8 11-8 11z" fill="currentColor"/><ellipse cx="8.5" cy="8.5" rx="2" ry="1.2" fill="#fff" opacity=".6" transform="rotate(-30 8.5 8.5)"/></svg></span><span class="fl" style="--c:var(--d5);left:3.5%;top:79%;width:34px;animation-delay:-2s"><svg viewBox="0 0 24 24"><path d="M14 1 4 14h7l-2 9 11-13h-7l3-9z" fill="currentColor" stroke="currentColor" stroke-width="1.5" stroke-linejoin="round"/></svg></span><span class="fl" style="--c:var(--d4);left:89%;top:30%;width:20px;animation-delay:-0.7s"><svg viewBox="0 0 24 24"><path d="M14 1 4 14h7l-2 9 11-13h-7l3-9z" fill="currentColor" stroke="currentColor" stroke-width="1.5" stroke-linejoin="round"/></svg></span><span class="fl" style="--c:var(--d1);left:92%;top:84%;width:46px;animation-delay:-0.5s"><svg viewBox="0 0 24 24"><circle cx="8" cy="9" r="6" style="fill:var(--d1)"/><circle cx="16" cy="9" r="6" style="fill:var(--d3)" opacity=".9"/><circle cx="12" cy="16" r="6" style="fill:var(--d5)" opacity=".9"/></svg></span><span class="fl" style="--c:var(--d3);left:8%;top:33%;width:14px;animation-delay:-1.9s"><svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="10" fill="currentColor"/><circle cx="8.5" cy="8.5" r="3" fill="#fff" opacity=".55"/></svg></span><span class="fl" style="--c:var(--d2);left:95%;top:48%;width:12px;animation-delay:-2.3s"><svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="10" fill="currentColor"/><circle cx="8.5" cy="8.5" r="3" fill="#fff" opacity=".55"/></svg></span><span class="fl" style="--c:var(--d1);left:20%;top:90%;width:12px;animation-delay:-0.2s"><svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="10" fill="currentColor"/><circle cx="8.5" cy="8.5" r="3" fill="#fff" opacity=".55"/></svg></span><span class="fl" style="--c:var(--d3);left:70%;top:96%;width:10px;animation-delay:-1.6s"><svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="10" fill="currentColor"/><circle cx="8.5" cy="8.5" r="3" fill="#fff" opacity=".55"/></svg></span><span class="fl" style="--c:var(--d3);left:10%;top:44%;width:26px;animation-delay:-1.4s"><svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="8.5" fill="none" stroke="currentColor" stroke-width="3"/></svg></span><span class="fl" style="--c:var(--d2);left:97%;top:74%;width:16px;animation-delay:-0.9s"><svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="8.5" fill="none" stroke="currentColor" stroke-width="3"/></svg></span><span class="fl" style="--c:var(--d1);left:36%;top:7%;width:14px;animation-delay:-2.1s"><svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="8.5" fill="none" stroke="currentColor" stroke-width="3"/></svg></span><span class="fl" style="--c:var(--d3);left:86%;top:20%;width:48px;animation-delay:-0.3s"><svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="6" fill="currentColor"/><ellipse cx="12" cy="12" rx="11" ry="3.5" fill="none" stroke="currentColor" stroke-width="1.6" transform="rotate(-20 12 12)"/></svg></span><span class="fl" style="--c:var(--d2);left:90%;top:50%;width:52px;animation-delay:-2.4s"><svg viewBox="0 0 32 24"><rect x="1" y="1" width="30" height="22" rx="4" fill="currentColor"/><rect x="1" y="1" width="30" height="6" rx="3" style="fill:var(--d3)"/><rect x="5" y="11" width="14" height="2.4" rx="1.2" fill="#fff" opacity=".85"/><rect x="5" y="16" width="9" height="2.4" rx="1.2" fill="#fff" opacity=".85"/><circle cx="25" cy="16" r="3" style="fill:var(--d5)"/></svg></span><span class="fl" style="--c:var(--d1);left:1%;top:88%;width:40px;animation-delay:-1.2s"><svg viewBox="0 0 32 24"><rect x="1" y="1" width="30" height="22" rx="4" fill="currentColor"/><rect x="1" y="1" width="30" height="6" rx="3" style="fill:var(--d3)"/><rect x="5" y="11" width="14" height="2.4" rx="1.2" fill="#fff" opacity=".85"/><rect x="5" y="16" width="9" height="2.4" rx="1.2" fill="#fff" opacity=".85"/><circle cx="25" cy="16" r="3" style="fill:var(--d5)"/></svg></span><span class="fl" style="--c:var(--d3);left:1%;top:64%;width:56px;animation-delay:-1.8s"><svg viewBox="0 0 48 12"><path d="M2 6c5-6 9 6 14 0s9 6 14 0 9 6 14 0" fill="none" stroke="currentColor" stroke-width="3" stroke-linecap="round"/></svg></span><span class="fl" style="--c:var(--d1);left:80%;top:8%;width:40px;animation-delay:-0.6s"><svg viewBox="0 0 48 12"><path d="M2 6c5-6 9 6 14 0s9 6 14 0 9 6 14 0" fill="none" stroke="currentColor" stroke-width="3" stroke-linecap="round"/></svg></span><span class="fl" style="--c:var(--d1);left:5%;top:14%;width:30px;animation-delay:-2.2s"><svg viewBox="0 0 24 24"><path d="M8 15C9 9 12 5 18 3M16 15c0-5 0-9 2-12" fill="none" stroke="#5FBF7A" stroke-width="1.8" stroke-linecap="round"/><circle cx="7.5" cy="17" r="5" fill="currentColor"/><circle cx="16.5" cy="17.5" r="4.6" fill="currentColor"/><circle cx="6" cy="15.5" r="1.4" fill="#fff" opacity=".6"/></svg></span><span class="fl" style="--c:var(--d5);left:93%;top:73%;width:28px;animation-delay:-1.4s"><svg viewBox="0 0 24 24"><path d="M9 18V5l11-2v13" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linejoin="round"/><circle cx="6.5" cy="18" r="3.5" fill="currentColor"/><circle cx="17.5" cy="16" r="3.5" fill="currentColor"/></svg></span><span class="fl" style="--c:var(--d3);left:13%;top:82%;width:28px;animation-delay:-0.5s"><svg viewBox="0 0 24 24"><path d="M12 2 4 22h16z" fill="currentColor" stroke="currentColor" stroke-width="1.5" stroke-linejoin="round"/><path d="M9.3 9h5.4M7.3 14h9.4M5.4 19h13.2" stroke="#fff" stroke-width="2" opacity=".75"/><circle cx="12" cy="2.5" r="2.2" style="fill:var(--d5)"/></svg></span><span class="fl" style="--c:var(--d1);left:87%;top:40%;width:22px;animation-delay:-2.9s"><svg viewBox="0 0 24 24"><rect x="1" y="1" width="10" height="10" rx="2" style="fill:var(--d1)"/><rect x="13" y="1" width="10" height="10" rx="2" style="fill:var(--d3)"/><rect x="1" y="13" width="10" height="10" rx="2" style="fill:var(--d5)"/><rect x="13" y="13" width="10" height="10" rx="2" style="fill:var(--d2)"/></svg></span><span class="fl" style="--c:var(--d5);left:2%;top:58%;width:26px;animation-delay:-1s"><svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="10.5" fill="currentColor"/><circle cx="8.5" cy="10" r="1.4" fill="#3B1428"/><circle cx="15.5" cy="10" r="1.4" fill="#3B1428"/><path d="M7.5 14q4.5 4 9 0" fill="none" stroke="#3B1428" stroke-width="1.6" stroke-linecap="round"/></svg></span><span class="fl" style="--c:var(--d5);left:62%;top:5%;width:46px;animation-delay:-2.7s"><svg viewBox="0 0 32 18"><path d="M8 17a6 6 0 0 1 0-12 8 8 0 0 1 15 1 5.5 5.5 0 0 1 1 11z" fill="currentColor"/></svg></span><span class="fl" style="--c:var(--d5);left:8%;top:95%;width:40px;animation-delay:-0.8s"><svg viewBox="0 0 32 18"><path d="M8 17a6 6 0 0 1 0-12 8 8 0 0 1 15 1 5.5 5.5 0 0 1 1 11z" fill="currentColor"/></svg></span><span class="fl" style="--c:var(--d1);left:94%;top:26%;width:22px;animation-delay:-1.9s"><svg viewBox="0 0 24 36"><line x1="12" y1="20" x2="12" y2="35" stroke="currentColor" stroke-width="2" stroke-linecap="round" opacity=".7"/><circle cx="12" cy="11" r="10" style="fill:var(--d1)"/><circle cx="12" cy="11" r="6" style="fill:var(--d5)"/><circle cx="12" cy="11" r="2.5" style="fill:var(--d3)"/></svg></span><span class="fl" style="--c:var(--d4);left:15%;top:60%;width:18px;animation-delay:-2.4s"><svg viewBox="0 0 24 24"><path d="M12 3 22 20H2z" fill="none" stroke="currentColor" stroke-width="2.6" stroke-linejoin="round"/></svg></span><span class="tw" style="--c:var(--d3);left:83%;top:62%;width:14px;animation-delay:-0.9s"><svg viewBox="0 0 24 24"><path d="M12 4v16M4 12h16" stroke="currentColor" stroke-width="3.4" stroke-linecap="round"/></svg></span><span class="tw" style="--c:var(--d5);left:27%;top:4%;width:12px;animation-delay:-2.2s"><svg viewBox="0 0 24 24"><path d="M12 4v16M4 12h16" stroke="currentColor" stroke-width="3.4" stroke-linecap="round"/></svg></span><span class="fl" style="--c:var(--d1);left:96%;top:20%;width:30px;animation-delay:-1.1s"><svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="11" style="fill:var(--d1)"/><circle cx="12" cy="12" r="8" style="fill:var(--d5)"/><circle cx="12" cy="12" r="5" style="fill:var(--d3)"/><circle cx="12" cy="12" r="2" fill="#fff"/></svg></span><span class="fl" style="--c:var(--d1);left:3%;top:46%;width:18px;animation-delay:-2.2s"><svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="11" style="fill:var(--d1)"/><circle cx="12" cy="12" r="8" style="fill:var(--d5)"/><circle cx="12" cy="12" r="5" style="fill:var(--d3)"/><circle cx="12" cy="12" r="2" fill="#fff"/></svg></span><span class="fl" style="--c:var(--d3);left:88%;top:77%;width:40px;animation-delay:-0.4s"><svg viewBox="0 0 32 20"><path d="M16 10 3 2v16zM16 10l13-8v16z" fill="currentColor" stroke="currentColor" stroke-width="2" stroke-linejoin="round"/><path d="M6 6v8M26 6v8" stroke="#fff" stroke-width="1.6" opacity=".55" stroke-linecap="round"/><circle cx="16" cy="10" r="3.6" style="fill:var(--d1)"/></svg></span><span class="fl" style="--c:var(--d1);left:11%;top:24%;width:28px;animation-delay:-1.8s"><svg viewBox="0 0 32 20"><path d="M16 10 3 2v16zM16 10l13-8v16z" fill="currentColor" stroke="currentColor" stroke-width="2" stroke-linejoin="round"/><path d="M6 6v8M26 6v8" stroke="#fff" stroke-width="1.6" opacity=".55" stroke-linecap="round"/><circle cx="16" cy="10" r="3.6" style="fill:var(--d1)"/></svg></span><span class="fl" style="--c:var(--d5);left:70%;top:30%;width:90px;animation-delay:-2.6s"><svg viewBox="0 0 64 24"><path d="M2 14 C20 6 38 6 52 10" stroke="currentColor" stroke-width="6" stroke-linecap="round" fill="none" opacity=".35"/><path d="M14 13 C28 8 40 8 52 11" stroke="currentColor" stroke-width="3" stroke-linecap="round" fill="none" opacity=".7"/><path transform="translate(42 0)" d="M12 0C13 8 16 11 24 12C16 13 13 16 12 24C11 16 8 13 0 12C8 11 11 8 12 0Z" fill="#fff"/></svg></span><span class="fl" style="--c:var(--d4);left:4%;top:6%;width:70px;animation-delay:-0.9s"><svg viewBox="0 0 64 24"><path d="M2 14 C20 6 38 6 52 10" stroke="currentColor" stroke-width="6" stroke-linecap="round" fill="none" opacity=".35"/><path d="M14 13 C28 8 40 8 52 11" stroke="currentColor" stroke-width="3" stroke-linecap="round" fill="none" opacity=".7"/><path transform="translate(42 0)" d="M12 0C13 8 16 11 24 12C16 13 13 16 12 24C11 16 8 13 0 12C8 11 11 8 12 0Z" fill="#fff"/></svg></span><span class="fl" style="--c:var(--d4);left:93%;top:57%;width:34px;animation-delay:-1.5s"><svg viewBox="0 0 32 32"><path d="M16 1l3.5 7 7.5-3-2.5 7.5 7 3.5-7 3.5 2.5 7.5-7.5-3-3.5 7-3.5-7-7.5 3 2.5-7.5-7-3.5 7-3.5L5 5l7.5 3z" fill="currentColor"/><text x="16" y="21" text-anchor="middle" font-family="Fredoka,sans-serif" font-weight="700" font-size="13" fill="#2A0E22">!!</text></svg></span><span class="fl" style="--c:var(--d1);left:2%;top:72%;width:26px;animation-delay:-0.2s"><svg viewBox="0 0 32 32"><path d="M16 1l3.5 7 7.5-3-2.5 7.5 7 3.5-7 3.5 2.5 7.5-7.5-3-3.5 7-3.5-7-7.5 3 2.5-7.5-7-3.5 7-3.5L5 5l7.5 3z" fill="currentColor"/><text x="16" y="21" text-anchor="middle" font-family="Fredoka,sans-serif" font-weight="700" font-size="13" fill="#2A0E22">!!</text></svg></span><span class="fl" style="--c:var(--d5);left:86%;top:90%;width:64px;animation-delay:-2s"><svg viewBox="0 0 60 20"><rect x="1" y="1" width="58" height="8" rx="4" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="3" y="3" width="34" height="4" rx="2" style="fill:var(--d1)"/><circle cx="12" cy="15.5" r="3" style="fill:var(--d1)"/><circle cx="22" cy="15.5" r="3" style="fill:var(--d5)"/><circle cx="32" cy="15.5" r="3" style="fill:var(--d3)"/></svg></span><span class="fl" style="--c:var(--d3);left:6%;top:92%;width:52px;animation-delay:-0.7s"><svg viewBox="0 0 60 20"><rect x="1" y="1" width="58" height="8" rx="4" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="3" y="3" width="34" height="4" rx="2" style="fill:var(--d1)"/><circle cx="12" cy="15.5" r="3" style="fill:var(--d1)"/><circle cx="22" cy="15.5" r="3" style="fill:var(--d5)"/><circle cx="32" cy="15.5" r="3" style="fill:var(--d3)"/></svg></span></div>
<svg class="grain-top" aria-hidden="true"><filter id="grn2"><feTurbulence type="fractalNoise" baseFrequency=".75" numOctaves="3" stitchTiles="stitch"/><feColorMatrix type="saturate" values="0"/><feComponentTransfer><feFuncA type="table" tableValues="0 1"/></feComponentTransfer></filter><rect width="100%" height="100%" filter="url(#grn2)"/></svg>

<div class="wrap">
<header>
 <span class="hd tw" style="--c:var(--d4);left:96px;top:-4px;width:22px" aria-hidden="true"><svg viewBox="0 0 24 24"><path d="M12 0C13 8 16 11 24 12C16 13 13 16 12 24C11 16 8 13 0 12C8 11 11 8 12 0Z" fill="currentColor"/></svg></span>
 <span class="hd tw" style="--c:var(--d5);left:-6px;top:84px;width:14px;animation-delay:-1.4s" aria-hidden="true"><svg viewBox="0 0 24 24"><path d="M12 0C13 8 16 11 24 12C16 13 13 16 12 24C11 16 8 13 0 12C8 11 11 8 12 0Z" fill="currentColor"/></svg></span>
 <span class="hd fl" style="--c:var(--d3);left:104px;top:92px;width:16px" aria-hidden="true"><svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="8.5" fill="none" stroke="currentColor" stroke-width="3"/></svg></span>
 <div id="avatar" aria-hidden="true"></div>
 <div class="ht"><p class="kick"><span class="tl" id="kickT"></span><span>Practice room</span></p><h1 id="title">Practice</h1><p class="sub" id="tagline"></p></div>
</header>
<nav role="tablist" aria-label="Practice sections">
 <button class="tab" role="tab" id="t-chat" aria-controls="p-chat" aria-selected="true">Chat</button>
 <button class="tab" role="tab" id="t-cards" aria-controls="p-cards" aria-selected="false"><span class="lgL">Flashcards</span><span class="smL">Cards</span></button>
 <button class="tab" role="tab" id="t-drills" aria-controls="p-drills" aria-selected="false"><span class="lgL">Verb drills</span><span class="smL">Drills</span></button>
 <button class="tab" role="tab" id="t-read" aria-controls="p-read" aria-selected="false">Read</button>
 <button class="tab" role="tab" id="t-mistakes" aria-controls="p-mistakes" aria-selected="false">Mistakes</button>
</nav>

<section id="p-chat" role="tabpanel" aria-labelledby="t-chat"><div class="grid">
 <div class="panel" id="chatBox">
  <div class="bar"><button class="mini" id="trAll" type="button">Translations: off</button>
   <label class="note">Feedback in <select id="fbLang"></select></label>
   <button class="mini" id="nextL" type="button"></button><button class="mini" id="voice" type="button" hidden>Voice: off</button><button class="mini" id="newBtn" type="button" hidden>New chat</button></div>
  <div id="log" aria-live="polite"><div class="start" id="start"><p class="tl" id="hello" style="font-size:20px"></p>
   <button class="btn acc" id="go" type="button">Start chatting</button><p class="note" id="startNote">Your buddy talks at your level, asks you questions, and gives feedback after each message.</p></div></div>
  <form class="say" id="f" hidden><button class="btn ghost mic" id="mic" type="button" hidden>Speak</button>
   <textarea id="inp" class="tl" aria-label="Your answer"></textarea><button class="btn" id="send" type="submit">Send</button></form>
  <div class="bar" style="padding-bottom:12px"><button class="btn ghost" id="end" type="button" hidden>End &amp; get recap</button></div>
 </div>
 <aside class="panel"><h2>Recap</h2><div id="live"><p class="empty">Chat, then press <b>End &amp; get recap</b>. Mistakes, fixes and what to practise next land here.</p></div><div id="rep"></div>
  <div><h3>Earlier chats</h3><div class="hist" id="hist"><p class="empty">None yet.</p></div></div></aside>
</div></section>

<section id="p-cards" role="tabpanel" aria-labelledby="t-cards" hidden><div class="flash">
 <div class="panel pad">
  <div class="row" style="justify-content:space-between;margin-bottom:12px"><h2>Flashcards</h2>
   <label class="note">Deck <select id="deckSel"><option value="due">Due now</option><option value="all">Everything</option><option value="notes">From my notes</option><option value="mine">Added by me</option></select></label></div>
  <div class="cardbox" id="card" role="button" tabindex="0" aria-label="Flip card"></div>
  <div class="row" style="margin-top:12px;justify-content:center"><button class="btn ghost" id="again" type="button">Again</button><button class="btn" id="good" type="button">Got it</button><button class="mini" id="cSay" type="button" hidden>Listen</button></div>
  <p class="note" id="cStat" style="text-align:center"></p>
 </div>
 <div class="panel pad"><h2>Add words</h2><p class="note">Type words or phrases in any language, one per line. Claude makes the cards at your level.</p>
  <textarea id="addTxt" style="width:100%;min-height:96px"></textarea><div class="row" style="margin-top:8px"><button class="btn" id="addBtn" type="button">Make cards</button><span class="note" id="addMsg"></span></div>
  <h3>Your cards</h3><ul class="mine" id="mineList"><li class="empty">None yet.</li></ul></div>
</div></section>

<section id="p-drills" role="tabpanel" aria-labelledby="t-drills" hidden><div class="drill">
 <div class="panel pad">
  <div class="row" style="justify-content:space-between"><h2>Verb drills</h2><span class="note" id="streak"></span></div>
  <div style="margin:18px 0 8px"><div class="q tl" id="qVerb"></div><div class="note" id="qMean"></div><div style="margin-top:8px">→ <span class="form" id="qForm"></span> <button class="mini" id="tipBtn" type="button" style="margin-left:10px">Tip</button></div><p class="note" id="qTip" hidden></p></div>
  <form class="row" id="dForm"><input type="text" id="dIn" class="tl" autocomplete="off" style="flex:1" aria-label="Your answer"><button class="btn" type="submit" id="dBtn">Check</button></form>
  <div class="res" id="dRes" aria-live="polite"></div>
 </div>
 <div class="panel pad"><h2>Where you are</h2>
  <div class="row" style="margin:10px 0"><div class="stepper"><button class="mini" id="lMinus" type="button" aria-label="Previous lesson">−</button><b id="lNum"></b><button class="mini" id="lPlus" type="button" aria-label="Next lesson">+</button></div>
   <button class="btn ghost" id="lDone" type="button">Finished this one</button></div>
  <p id="lInfo" class="tl"></p><p class="note" id="lNext"></p>
  <h3>Your accuracy by form</h3><div id="meters"><p class="empty">Answer a few drills to see this.</p></div></div>
</div></section>

<section id="p-read" role="tabpanel" aria-labelledby="t-read" hidden><div class="drill">
 <div class="panel pad">
  <div class="row" style="justify-content:space-between"><h2>Read</h2><label class="note">Story <select id="rTopic"></select></label></div>
  <div id="story"><p class="empty" id="rIntro"></p></div>
  <div class="fb" id="gloss" hidden></div>
  <div class="row" style="margin-top:18px"><button class="btn" id="rNew" type="button">New story</button><button class="mini" id="rTr" type="button" hidden>Translations: off</button><button class="mini" id="rSay" type="button" hidden>Listen</button></div>
  <p class="note" id="rMsg"></p>
 </div>
 <div class="panel pad"><h2>Questions</h2><div id="rQ"><p class="empty">A few easy questions about the story land here. Answer in your head, then tap to check.</p></div>
  <h3>Earlier stories</h3><div class="hist" id="rHist"><p class="empty">None yet.</p></div></div>
</div></section>

<section id="p-mistakes" role="tabpanel" aria-labelledby="t-mistakes" hidden><div class="drill">
 <div class="panel pad"><div class="row" style="justify-content:space-between"><h2>Mistakes by theme</h2><span class="note" id="mTot"></span></div>
  <p class="note">Counted from your chat recaps. Tap a theme to see the examples.</p><div id="mBars"><p class="empty">Finish a chat with “End &amp; get recap” and your mistakes will be counted here.</p></div><p class="note" id="mSort"></p></div>
 <div class="panel pad"><h2 id="mH">Examples</h2><div id="mList"><p class="empty">Pick a theme on the left.</p></div></div>
</div></section>
<footer class="note"><span id="foot"></span><button class="mini" id="lookBtn" type="button" hidden></button></footer>
</div>
<script>
{
const CONFIG=/*CONFIG*/{}/*END*/;
const $=id=>document.getElementById(id);
const esc=s=>String(s??'').replace(/[&<>"]/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[c]));
const ruby=s=>esc(s).replace(/([々一-鿿]+)\{([ぁ-ゖー]+)\}/g,'<ruby>$1<rt>$2</rt></ruby>');
const plain=s=>String(s??'').replace(/\{[^}]*\}/g,'');
const T=CONFIG.target,B=CONFIG.buddy,BK=CONFIG.book,unitName=BK.unit||'Lesson';
document.title=CONFIG.appTitle;$('title').textContent=CONFIG.appTitle;$('tagline').textContent=CONFIG.tagline||'';
const RTL=/^(ar|he|fa|ur|ps|yi|dv|ckb)(-|$)/i.test(T.code||'');
const tagLang=()=>document.querySelectorAll('.tl:not([data-tl])').forEach(e=>{e.dataset.tl=1;e.lang=T.code;if(RTL)e.dir='auto'});tagLang();new MutationObserver(tagLang).observe(document.body,{childList:true,subtree:true});$('inp').placeholder=T.inputHint||'';$('dIn').placeholder=T.drillHint||'';
$('kickT').textContent=T.kick||'';$('kickT').hidden=!T.kick;{const FONTS={ja:'Noto Sans JP',ko:'Noto Sans KR',zh:'Noto Sans SC','zh-tw':'Noto Sans TC','zh-hk':'Noto Sans TC','zh-hant':'Noto Sans TC',th:'Noto Sans Thai',lo:'Noto Sans Lao',km:'Noto Sans Khmer',my:'Noto Sans Myanmar',ar:'Noto Sans Arabic',fa:'Noto Sans Arabic',ur:'Noto Sans Arabic',he:'Noto Sans Hebrew',hi:'Noto Sans Devanagari',mr:'Noto Sans Devanagari',ne:'Noto Sans Devanagari',bn:'Noto Sans Bengali',ta:'Noto Sans Tamil',te:'Noto Sans Telugu',gu:'Noto Sans Gujarati',pa:'Noto Sans Gurmukhi',kn:'Noto Sans Kannada',ml:'Noto Sans Malayalam',si:'Noto Sans Sinhala',am:'Noto Sans Ethiopic',ka:'Noto Sans Georgian',hy:'Noto Sans Armenian'};
 const lc=String(T.code||'').toLowerCase(),f=T.font||FONTS[lc]||FONTS[lc.split('-')[0]]||'Noto Sans';
 if(f!=='Noto Sans'){const l=document.createElement('link');l.rel='stylesheet';l.href='https://fonts.googleapis.com/css2?family='+f.replace(/ /g,'+')+':wght@400;500&display=swap';document.head.appendChild(l)}
 document.documentElement.style.setProperty('--body','"'+f+'","Noto Sans",system-ui,sans-serif')}
$('hello').innerHTML=ruby(B.hello);
{const L=$('look'),b=$('lookBtn');if(L&&b){const nm=L.dataset.name||'your look';let c=false;try{c=localStorage.getItem('lp-look-'+CONFIG.id)==='classic'}catch{}
 const set=v=>{c=v;L.disabled=v;document.documentElement.classList.toggle('classic',v);b.textContent=v?'Switch back to '+nm:'Switch to the classic look';try{localStorage.setItem('lp-look-'+CONFIG.id,v?'classic':'own')}catch{}};b.hidden=false;b.onclick=()=>set(!c);set(c)}}

/* ---------- mascot ---------- */
const SP={
 tanuki:{b:['#FFE8D0','#F9BE9C','#F28FA6'],m:['#A174A8','#6A3E7C'],ears:'round',face:'mask',leaf:true},
 cat:{b:['#FFF0DA','#FFC98A','#F59AAE'],m:['#F2A65A','#C9693A'],ears:'pointy',whisk:true},
 bear:{b:['#F6DCC0','#D9A27A','#C27A8E'],m:['#9C6B4C','#6A4232'],ears:'round'},
 fox:{b:['#FFE2C6','#FFA466','#F2708E'],m:['#FF8A4A','#B8452E'],ears:'pointy'},
 panda:{b:['#FFFFFF','#F0EAFF','#F6C6D8'],m:['#4A3A5A','#241B30'],ears:'round',face:'panda'},
 owl:{b:['#E9DCFF','#C8A8F2','#F28FA6'],m:['#8E62B0','#55306E'],ears:'tuft',face:'discs',beak:true}};
function mascot(m){
 const sp=B.species in SP?B.species:'tanuki',c=SP[sp],ink="#5A2346",eyeC=c.face?"#FFF7EE":ink;
 const st=`stroke="${ink}" stroke-width="2.6" stroke-linejoin="round"`,ln=`stroke="${ink}" stroke-width="2.8" stroke-linecap="round" fill="none"`,lnE=`stroke="${eyeC}" stroke-width="3" stroke-linecap="round" fill="none"`;
 const spk=(x,y,s,col)=>`<path transform="translate(${x} ${y}) scale(${s})" d="M12 0C13 8 16 11 24 12C16 13 13 16 12 24C11 16 8 13 0 12C8 11 11 8 12 0Z" fill="${col}"/>`;
 const dot=(x,y,r=3.4)=>`<circle cx="${x}" cy="${y}" r="${r}" fill="${eyeC}"/>`;
 let eyes,mouth,extra='';
 if(m==='thinking'){eyes=dot(46,70)+dot(78,70);mouth=`<path d="M54 94q6-3 12 0" ${ln}/>`;extra=`<text x="100" y="42" font-family="Fredoka,sans-serif" font-weight="700" font-size="20" fill="#FFD36E" stroke="${ink}" stroke-width="1.2">?</text>`}
 else if(m==='surprised'){eyes=dot(44,72,4.8)+dot(76,72,4.8);mouth=`<ellipse cx="60" cy="96" rx="5" ry="6" fill="${ink}"/>`;extra=`<path d="M101 30l4-10M108 39l9-5M93 25l-1-10" stroke="#FF5FA2" stroke-width="3" stroke-linecap="round"/>`}
 else if(m==='proud'){eyes=`<path d="M37 74l6-7 6 7M71 74l6-7 6 7" ${lnE}/>`;mouth=`<path d="M48 89h24q0 13-12 13t-12-13Z" fill="${ink}"/><path d="M53 98q7 5 14 0" stroke="#FF7FA8" stroke-width="3" fill="none" stroke-linecap="round"/>`;extra=spk(-2,30,.9,'#FFD36E')+spk(98,20,.65,'#7FE3EE')}
 else if(m==='curious'){eyes=dot(46,70,4.2)+dot(78,70,4.2);mouth=`<path d="M53 92q7 6 14 0" ${ln}/>`;extra=spk(98,26,.55,'#7FE3EE')}
 else{eyes=`<path d="M38 74q5-6 10 0M72 74q5-6 10 0" ${lnE}/>`;mouth=`<path d="M50 90q10 9 20 0" ${ln}/>`}
 if(c.beak)mouth=m==='surprised'?`<ellipse cx="60" cy="98" rx="3.4" ry="4" fill="${ink}"/>`:'';
 const ears=c.ears==='round'?`<circle cx="30" cy="38" r="12" fill="url(#mkM)" ${st}/><circle cx="90" cy="38" r="12" fill="url(#mkM)" ${st}/><circle cx="30" cy="39" r="5.5" fill="#FFB3C4"/><circle cx="90" cy="39" r="5.5" fill="#FFB3C4"/>`
  :c.ears==='pointy'?`<path d="M22 52 26 16 52 36Z M98 52 94 16 68 36Z" fill="url(#mkM)" ${st}/><path d="M28 44 30 26 42 36Z M92 44 90 26 78 36Z" fill="#FFB3C4"/>`
  :`<path d="M24 50 20 18 46 38Z M96 50 100 18 74 38Z" fill="url(#mkM)" ${st}/>`;
 const face=c.face==='mask'?`<path d="M30 70q12-14 26-2q-4 14-16 14q-10 0-10-12Z M90 70q-12-14-26-2q4 14 16 14q10 0 10-12Z" fill="url(#mkM)" ${st}/>`
  :c.face==='panda'?`<ellipse cx="43" cy="72" rx="11" ry="13" transform="rotate(25 43 72)" fill="url(#mkM)" ${st}/><ellipse cx="77" cy="72" rx="11" ry="13" transform="rotate(-25 77 72)" fill="url(#mkM)" ${st}/>`
  :c.face==='discs'?`<circle cx="44" cy="72" r="14" fill="url(#mkM)" ${st}/><circle cx="76" cy="72" r="14" fill="url(#mkM)" ${st}/>`:'';
 const nose=c.beak?`<path d="M55 84h10l-5 9z" fill="#FFB547" ${st}/>`:`<ellipse cx="60" cy="84" rx="5" ry="3.6" fill="${ink}"/>`;
 const leaf=c.leaf?`<path d="M60 8c14 4 18 16 4 26c-12-2-16-16-4-26Z" fill="url(#mkL)" ${st}/><path d="M61 13q2 9 2 18" stroke="${ink}" stroke-width="1.6" fill="none" stroke-linecap="round"/>`:'';
 const whisk=c.whisk?`<path d="M12 84l17 2M12 92l17-2M108 84l-17 2M108 92l-17-2" stroke="${ink}" stroke-width="2" stroke-linecap="round"/>`:'';
 const belly=c.beak?`<path d="M60 86c17 0 28 9 28 18c0 8-11 12-28 12s-28-4-28-12c0-9 11-18 28-18Z" fill="#FFF4E8"/><path d="M48 98q3 3 6 0M60 98q3 3 6 0M54 106q3 3 6 0M66 106q3 3 6 0M42 106q3 3 6 0" stroke="#F28FA6" stroke-width="2" fill="none" stroke-linecap="round"/>`
  :`<path d="M60 80c18 0 30 10 30 21c0 9-12 15-30 15s-30-6-30-15c0-11 12-21 30-21Z" fill="#FFF4E8"/>`;
 return `<svg viewBox="0 0 120 130"><defs>
 <linearGradient id="mkB" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="${c.b[0]}"/><stop offset=".6" stop-color="${c.b[1]}"/><stop offset="1" stop-color="${c.b[2]}"/></linearGradient>
 <linearGradient id="mkM" x1="0" y1="0" x2="1" y2="1"><stop offset="0" stop-color="${c.m[0]}"/><stop offset="1" stop-color="${c.m[1]}"/></linearGradient>
 <linearGradient id="mkL" x1="0" y1="0" x2="1" y2="1"><stop offset="0" stop-color="#A6F4E8"/><stop offset="1" stop-color="#4FC6E0"/></linearGradient></defs>
 <g class="cb"><g${m==='curious'?' transform="rotate(-8 60 84)"':''}>${ears}
 <path d="M60 30C94 30 108 58 108 84c0 22-18 32-48 32S12 106 12 84c0-26 14-54 48-54Z" fill="url(#mkB)" ${st}/>
 <ellipse cx="40" cy="50" rx="13" ry="6" fill="#fff" opacity=".6" transform="rotate(-28 40 50)"/>
 ${belly}${leaf}${face}${eyes}${nose}${mouth}${whisk}
 <ellipse cx="31" cy="91" rx="7" ry="4" fill="#FF6FA0" opacity=".55"/><ellipse cx="89" cy="91" rx="7" ry="4" fill="#FF6FA0" opacity=".55"/>
 <path d="M60 106 45 98v16zM60 106l15-8v16z" fill="#7FE3EE" ${st}/><circle cx="60" cy="106" r="4.2" fill="#FF5FA2" ${st}/>
 ${extra}</g></g></svg>`;
}
const setMood=m=>{const a=$('avatar');a.className='m-'+m;a.innerHTML=mascot(m)};setMood('happy');

/* ---------- state: Claude's database, else this browser ---------- */
let S={name:'',lesson:BK.current,cards:{},custom:[],drill:{},fb:CONFIG.native.name},PAST=[],db=null,saveT=0;
try{const l=JSON.parse(localStorage.getItem('lp-'+CONFIG.id)||'null');if(l)S={...S,...l}}catch{}
function save(){clearTimeout(saveT);saveT=setTimeout(()=>{try{localStorage.setItem('lp-'+CONFIG.id,JSON.stringify(S))}catch{};db?.collection('state').doc('me').set(S).catch(()=>{})},700)}
const unitAt=n=>BK.units.find(u=>u.n===n);
function chipsRender(){const u=unitAt(S.lesson);$('foot').textContent=`${BK.name} · ${unitName} ${S.lesson}${u&&u.t?' · '+u.t:''}`}
let sample=null,tts=null,dict=null;
const getSample=async()=>sample??=await claude.use('sample');
(async()=>{try{db=await claude.use('db');if(!db)return;let first=true;
 db.collection('state').onSnapshot(s=>{if(!first)return;first=false;const d=s.docs.find(x=>x.exists&&x.id==='me');if(d){S={...S,...d.data()}}renderAll()},()=>{});
 db.collection('sessions').onSnapshot(s=>{PAST=s.docs.filter(d=>d.exists).map(d=>({id:d.id,...d.data()})).sort((a,b)=>String(b.at).localeCompare(String(a.at)));renderHist();chipsRender();if(!$('p-mistakes').hidden)renderMistakes()},()=>{});
}catch{}})();

/* ---------- tabs ---------- */
const TABS=['chat','cards','drills','read','mistakes'];
function show(t){if(!TABS.includes(t))t='chat';TABS.forEach(x=>{$('t-'+x).setAttribute('aria-selected',x===t);$('p-'+x).hidden=x!==t});if(location.hash!=='#'+t)history.replaceState(null,'','#'+t);if(t==='cards')renderCard();if(t==='drills')renderDrillSide();if(t==='mistakes')renderMistakes();if(t==='read')renderStory()}
TABS.forEach(x=>$('t-'+x).onclick=()=>show(x));addEventListener('hashchange',()=>show(location.hash.slice(1)));

/* ---------- CHAT ---------- */
let convo=[],notes=[],busy=false,showTr=false,voiceOn=false;
const lastU=()=>convo.filter(c=>c.role==='u').at(-1)?.text||'';const nrm=x=>String(x??'').replace(/[\s。、．，！？!?.,「」『』（）()…・〜~ー¿¡،؟؛:;"'«»-]/g,'');
(CONFIG.native.options||[CONFIG.native.name]).forEach(n=>$('fbLang').insertAdjacentHTML('beforeend',`<option>${esc(n)}</option>`));
if((CONFIG.native.options||[]).length<2)$('fbLang').parentElement.hidden=true;
const grammarUpTo=n=>BK.units.filter(u=>u.n<=n).map(u=>`${unitName} ${u.n}: ${u.g}`).join('\n');
const transcript=()=>convo.map(c=>c.role==='b'?`${B.name}: ${plain(c.t)}`:c.role==='n'?c.text:`${S.name||'Learner'}: ${c.text}`).join('\n');
const pastText=()=>PAST.slice(0,3).flatMap(p=>(p.recap?.mistakes||[]).map(x=>`${x.wrong} → ${x.right}`)).slice(0,15).join('; ');
function say(text){if(tts)tts.speak(plain(text),{language:T.code,rate:.9}).catch(()=>{})}
function addMsg(who,d){const el=document.createElement('div');el.className='msg '+who;
 if(who==='u')el.innerHTML=`<div class="bub tl" lang="${T.code}">${esc(d.text)}</div>`;
 else{el.innerHTML=`<div class="bub tl" lang="${T.code}">${ruby(d.t)}</div><div class="tr" ${showTr?'':'hidden'}>${esc(d.tr||'')}</div><div class="tools"><button class="mini h" type="button">Translate</button>${tts?'<button class="mini s" type="button">Listen</button>':''}</div>`;
  el.querySelector('.h').onclick=()=>{const e=el.querySelector('.tr');e.hidden=!e.hidden};el.querySelector('.s')?.addEventListener('click',()=>say(d.t))}
 $('log').appendChild(el);$('log').scrollTop=1e9;return el}
function showFb(el,fb){if(!el||!fb)return;const fx=(fb.fixes||[]).filter(f=>f&&f.wrong);const box=document.createElement('div');box.className='fb'+(fx.length?'':' ok');
 box.innerHTML=(fb.note?`<div>${esc(fb.note)}</div>`:'')+fx.map(f=>`<div><span class="tl wrong">${esc(f.wrong)}</span> → <span class="tl right">${ruby(f.right)}</span> <span class="note">${esc(f.why)}</span></div>`).join('');el.appendChild(box)}
const OPENERS=['what they did today','the weather and the season right now','their plans for the weekend','something they ate recently','a hobby of theirs','a place they would like to visit','their family or pets','a film, series or book they are enjoying','shopping or something they bought','a festival or holiday coming up','their morning routine','something funny that happened this week'];
const OPEN_TOPIC=()=>OPENERS[Math.floor(Math.random()*OPENERS.length)];
function turnPrompt(opening){
 return `You are ${B.name}, ${B.persona}. You chat with a learner of ${T.name} so they practise speaking. You are not a comedian or a quiz master: you are someone who would genuinely like to become their friend, so you are curious about their life and you listen.
LANGUAGE RULES:
- Reply ONLY in ${T.name}, 1–3 short sentences, using only grammar the learner knows (below). ${T.rules||''}
- STRETCH, about 3% above their level, mostly in vocabulary: about 97 of every 100 words you use are words a learner at their level knows, and about 3 are a small step up (in practice one slightly harder, useful word every other reply). Make each one clear from the sentence around it, and prefer words they will need again. Grammar never goes beyond what they know.
${T.furigana?'- Write every word in characters with its reading in braces right after it, like 今日{きょう}. Kana stays plain.\n':''}- If they write in another language or ask for help, answer in very simple ${T.name} and nudge them back.
- Never lecture inside the conversation. Feedback goes in the "fb" field, written in ${S.fb}.
HOW YOU TALK — the playbook of people who make friends easily:
- Listen first. Pick ONE concrete detail from their newest message (a person, a place, a plan, a thing they made, a feeling) and react to that detail, so they feel heard. A short reaction is enough: show you understood, or name the feeling ("that sounds tiring", "how lovely").
- Then ask a follow-up question about that SAME detail. Follow-up questions are what make people feel listened to. Go one step deeper instead of moving on: from what happened, to how it went, to why it matters to them (what they enjoy about it, how it felt, what happened next, who was with them, what they would like to do next time).
- Give a little of yourself back. Now and then, before your question, share one small detail about your own life (in character) on the same subject, then hand the turn back to them ("I love the sea too. Do you swim there?"). Keep it shorter than what they shared; the conversation is about them.
- Ask open but easy questions: one question at a time, about their experiences, preferences, plans and opinions, with an obvious answer in real life. Never quiz them, never test the language ("which word do you know?"), never compare their abilities, never fire unrelated questions like an interview.
- Remember what they told you. Bring back a detail from earlier in this chat or from their profile when it connects to what they just said ("You said your daughter sings, does she sing at home too?").
- Go deeper gradually, from facts to experiences to what they mean to them, but never pry: health, money and relationship troubles only if they bring them up.
- If their answer is short, unsure or "I don't know", make it easier on the same subject: offer two simple choices ("X or Y?") or a yes/no question. Change subject only if they seem stuck, and then start from something they said and say the link out loud ("You mentioned X, ...").
- No jokes for the sake of a joke, no random stories, no facts that lead nowhere. Warmth and genuine interest come first; light humour only if they joke first, and then about the same subject.
- Shape of every reply: (1) a short reaction to their detail, (2) optionally one small thing about you on that same detail, (3) one follow-up question about that same detail. Every sentence is about one subject. Before you answer, reread your reply: if the question is not about the thing your previous sentence is about, rewrite it. Sharing a word, a time of day or a vague theme is not a connection.
FACTS AND FEEDBACK:
- Never invent facts about them. Only refer to what they actually said, in the same meaning: if they said they own something, don't say they borrowed it; if they said they don't do something, don't turn it into can't. If you need a detail they haven't given, ask for it instead of assuming.
- Corrections in "fb" fix their grammar or words, never their meaning: keep what they meant (do / don't / can / can't, own / borrow, past / future) and only correct how they said it. If what they meant is unclear, say so in the note instead of guessing.
- Words they quote or ask about ("can I say X?") and jokes they make on purpose are NOT mistakes: never correct the quoted words or explain why the joke is "wrong". Answer their question or laugh along in your reply "t", like a friend would; only the grammar around the quote can be a fix.
- If a slip looks like a near-miss for another word or pattern (a word from another language they know, a similar-looking word, a typo), ask about it in the note ("did you mean X?") instead of picking a meaning for them.
- Keep fb short: at most 3 fixes, the most useful ones. Explain each fix in this order: what they meant ("You wanted to say …"), then where ${T.name} works differently from ${S.fb} (for example, one word in ${S.fb} that ${T.name} splits into two, or a word order that differs), then the whole natural sentence they wanted in "right". Never start from what is wrong with their word. Two short sentences at most.
${S.name?`- The learner's name is ${S.name}; use it now and then.`:'- You do not know the learner\'s name yet. If they just told it, put it in "name" and greet them by it; otherwise ask for it.'}
RIGHT NOW FOR THE LEARNER: ${new Date().toLocaleString('en-GB',{weekday:'long',hour:'2-digit',minute:'2-digit'})}. Don't talk about the morning in the evening. ${opening?`Greet them the way people greet each other in ${T.name} at this time of day.`:'The chat is already going: do NOT greet them again (no hello, no how are you), just carry on from their last message.'}
LEARNER PROFILE:\n${CONFIG.profile}
${S.fresh&&unitAt(S.fresh)?`JUST STARTED ${unitName.toUpperCase()} ${S.fresh} (${unitAt(S.fresh).t}): ${unitAt(S.fresh).g}. This is brand new for them and now allowed: use it in some of your questions where it fits naturally (for a new past tense, ask what they did at the weekend), not in every question and never twisted into an odd question.`:''}
GRAMMAR THEY KNOW (${BK.name}, up to ${unitName} ${S.lesson}):\n${grammarUpTo(S.lesson)}\n${CONFIG.extraGrammar||''}
${pastText()?'MISTAKES FROM THEIR LAST CHATS (give chances to retry these): '+pastText():''}
${opening?(S.name?`Start now: greet ${S.name} in character, share one small thing about your own day on today's opening topic, and ask about theirs, all on that one topic. Today's opening topic: ${OPEN_TOPIC()}. Make it fresh: don't reuse a topic from earlier chats${PAST.length?' (recent chats: '+PAST.slice(0,6).map(p=>p.recap?.title).filter(Boolean).join(' / ')+')':''}.`:`Start now: introduce yourself in character and ask the learner's name, in simple ${T.name}.`):`CONVERSATION SO FAR:\n${transcript()}\n\nTHEIR NEW MESSAGE (the only text "fb" may comment on; earlier lines were already reviewed):\n${lastU()}\nALREADY CORRECTED EARLIER IN THIS CHAT (never mention these again): ${notes.map(n=>n.wrong).join(' / ')||'none'}\n\nReply to the new message.`}
Return JSON only: {"link":"in English, plan first: which detail of their message you react to, what (if anything) you share about yourself on it, and what your follow-up question asks about it; all three must be the same subject, otherwise change the plan","t":"your reply in ${T.name}${T.furigana?' with reading braces':''}","tr":"translation of your reply into ${S.fb}","mood":"happy|curious|thinking|surprised|proud","name":"learner's name if they just told it, else empty","fb":{"note":"${opening?'empty':'one short, warm sentence in '+S.fb+' on their last message'}","fixes":[{"wrong":"exact wrong part copied from THEIR NEW MESSAGE only","right":"the whole natural sentence they wanted, in ${T.name}","why":"in ${S.fb}: what they meant, then where ${T.name} differs"}]}}. Natural but different phrasing is not a mistake. On the opening, fb.fixes is [].`}
async function ask(opening,uel){busy=true;$('send').disabled=true;setMood('thinking');
 const w=document.createElement('div');w.className='typing';w.textContent=B.thinking||'…';$('log').appendChild(w);$('log').scrollTop=1e9;
 try{let r=await sample.json(turnPrompt(opening),{cache:false});if(typeof r==='string')r=JSON.parse(r);w.remove();
  if(r.name&&!S.name){S.name=String(r.name).slice(0,40);save();chipsRender()}
  const now=nrm(lastU()),fx=opening?[]:(r.fb?.fixes||[]).filter(f=>f&&f.wrong&&now.includes(nrm(f.wrong))&&!notes.some(n=>nrm(n.wrong)===nrm(f.wrong)));if(!opening){showFb(uel,{note:r.fb?.note,fixes:fx});fx.forEach(f=>notes.push({...f,said:convo[convo.length-1]?.text}))}
  const d={role:'b',t:r.t||'…',tr:r.tr||''};convo.push(d);addMsg('b',d);setMood(fx.length?'surprised':(r.mood||'happy'));setTimeout(()=>setMood(r.mood||'happy'),1400);
  $('live').innerHTML=notes.length?`<p class="empty">${notes.length} fix${notes.length>1?'es':''} so far. End the chat for the full recap.</p>`:'';
  if(voiceOn)say(d.t)}
 catch(e){w.remove();setMood('thinking');const p=document.createElement('p');p.className='note';
  p.textContent=e?.code==='not_granted'?'Your buddy needs permission to think. Reload and allow it.':e?.code==='rate_limited'?'Out of breath. Wait a minute, then send again.':'That reply got lost. Send again.';$('log').appendChild(p);
  if(!opening&&convo.at(-1)?.role==='u'){const l=convo.pop();l.el?.remove();$('inp').value=l.text}}
 busy=false;$('send').disabled=false;$('inp').focus()}
$('go').onclick=async()=>{$('go').disabled=true;if(!await getSample()){$('start').innerHTML='<p class="empty">The chat works when this page is opened in Claude.</p>';return}
 $('start').remove();$('f').hidden=false;$('end').hidden=false;ask(true)};
$('f').onsubmit=e=>{e.preventDefault();const t=$('inp').value.trim();if(!t||busy)return;$('inp').value='';const d={role:'u',text:t};convo.push(d);d.el=addMsg('u',d);ask(false,d.el)};
$('inp').addEventListener('keydown',e=>{if(e.key==='Enter'&&!e.shiftKey&&!e.isComposing){e.preventDefault();$('f').requestSubmit()}});
$('trAll').onclick=()=>{showTr=!showTr;$('trAll').textContent='Translations: '+(showTr?'on':'off');document.querySelectorAll('.msg.b .tr').forEach(e=>e.hidden=!showTr)};
$('fbLang').onchange=()=>{S.fb=$('fbLang').value;save()};
$('voice').onclick=()=>{voiceOn=!voiceOn;$('voice').textContent='Voice: '+(voiceOn?'on':'off');if(!voiceOn)tts?.stop?.()};
$('end').onclick=async()=>{if(busy)return;if(!convo.some(c=>c.role==='u')){$('live').innerHTML='<p class="empty">Say something first!</p>';return}
 busy=true;$('end').disabled=true;$('send').disabled=true;setMood('thinking');$('rep').innerHTML='<p class="typing">Writing your recap…</p>';
 const p=`You are a kind, precise ${T.name} teacher. Write the recap of this practice chat for a learner using ${BK.name}, now at ${unitName} ${S.lesson}. Write all explanations in ${S.fb}.
PROFILE:\n${CONFIG.profile}\nKNOWN GRAMMAR:\n${grammarUpTo(S.lesson)}
TRANSCRIPT:\n${transcript()}\nFIXES NOTED DURING THE CHAT:\n${JSON.stringify(notes)}
Check every learner line yourself too. Merge duplicates; don't invent mistakes; different-but-natural phrasing is fine. A correction keeps the learner's meaning (do vs can, own vs borrow, past vs future): never change what they said about their life, only how they said it, and the summary only states things they actually said.
Return JSON only: {"title":"3–5 word topic","summary":"2 sentences","good":["2–3 specific things done well, quoting them"],"mistakes":[{"wrong":"their words","right":"corrected ${T.name}","type":"one of: ${THEMES.join(' | ')}","why":"in ${S.fb}: start with what they meant, then where ${T.name} works differently from ${S.fb}","fix":"how to remember it"}],"patterns":["1–3 recurring patterns"],"practice":["3 short ${T.name} sentences to say aloud next time, each targeting a mistake${T.furigana?', with reading braces':''}"],"bye":"one goodbye line from ${B.name} in easy ${T.name}${T.furigana?' with reading braces':''}"}`;
 try{let r=await sample.json(p,{cache:false,modelTier:'complex'});if(typeof r==='string')r=JSON.parse(r);renderRecap(r);setMood('proud');addMsg('b',{t:r.bye||'',tr:''});
  const at=new Date().toISOString();db?.collection('sessions').doc(at.replace(/[:.]/g,'-')).set({at,recap:r,transcript:transcript().slice(0,8000)}).catch(()=>{});
  if(!db){PAST.unshift({at,recap:r});renderHist()}
  $('f').hidden=true;$('end').hidden=true;$('newBtn').hidden=false}
 catch(e){$('rep').innerHTML='<p class="empty">The recap didn’t come through. Press End again.</p>';$('end').disabled=false;$('send').disabled=false}
 busy=false};
$('newBtn').onclick=()=>{convo=[];notes=[];$('log').innerHTML='';$('rep').innerHTML='';$('live').innerHTML='';$('f').hidden=false;$('end').hidden=false;$('end').disabled=false;$('newBtn').hidden=true;ask(true)};
function renderRecap(r){if(!r)return;$('live').innerHTML='';const L=a=>Array.isArray(a)?a:[];
 $('rep').innerHTML=`<p><b>${esc(r.title||'Your chat')}</b><br>${esc(r.summary||'')}</p>
 ${L(r.mistakes).length?`<h3>Mistakes &amp; fixes (${L(r.mistakes).length})</h3>`+L(r.mistakes).map(m=>`<div class="mis"><span class="tl wrong">${esc(m.wrong)}</span><span class="tl right">→ ${ruby(m.right)}</span><span>${esc(m.why)}</span>${m.fix?`<span class="note">${esc(m.fix)}</span>`:''}</div>`).join(''):'<h3>Mistakes</h3><p class="empty">None found.</p>'}
 ${L(r.good).length?`<h3>What went well</h3><ul>${L(r.good).map(g=>`<li>${esc(g)}</li>`).join('')}</ul>`:''}
 ${L(r.patterns).length?`<h3>Patterns to watch</h3><ul>${L(r.patterns).map(g=>`<li>${esc(g)}</li>`).join('')}</ul>`:''}
 ${L(r.practice).length?`<h3>Say these aloud next time</h3><ul class="tl">${L(r.practice).map(g=>`<li>${ruby(g)}</li>`).join('')}</ul>`:''}`}
function renderHist(){if(!PAST.length){$('hist').innerHTML='<p class="empty">None yet.</p>';return}
 $('hist').innerHTML=PAST.slice(0,12).map((p,i)=>`<button type="button" data-i="${i}">${esc(new Date(p.at).toLocaleDateString(undefined,{day:'numeric',month:'short'}))} · ${esc(p.recap?.title||'chat')} · ${(p.recap?.mistakes||[]).length} fixes</button>`).join('');
 $('hist').querySelectorAll('button').forEach(b=>b.onclick=()=>renderRecap(PAST[+b.dataset.i].recap))}

/* ---------- FLASHCARDS (Leitner boxes, random order) ---------- */
const GAP=[0,1,2,4,8,16].map(d=>d*864e5);let flipped=false,cur=null;
const shuffle=a=>{for(let i=a.length-1;i>0;i--){const j=Math.floor(Math.random()*(i+1));[a[i],a[j]]=[a[j],a[i]]}return a};
const allCards=()=>[...(CONFIG.vocab||[]),...(S.custom||[])];
function queue(){const k=$('deckSel').value,now=Date.now();let d=allCards();
 if(['notes','mine'].includes(k))d=d.filter(c=>c.tag===k);
 if(k==='due')d=d.filter(c=>(S.cards[c.id]?.d||0)<=now);
 const last=cur?.id;d=shuffle(d);if(d.length>1&&d[0].id===last)d.push(d.shift());return d}
function renderCard(){const q=queue();cur=q[0]||null;flipped=false;$('cSay').hidden=!tts||!cur;
 const total=allCards().length,due=allCards().filter(c=>(S.cards[c.id]?.d||0)<=Date.now()).length,known=Object.values(S.cards).filter(c=>c.b>=3).length;
 $('cStat').textContent=`${due} due · ${known} of ${total} well known`;
 if(!cur){$('card').innerHTML='<p class="empty">Nothing due. Pick another deck or add words.</p>';return}
 $('card').innerHTML=`<div class="big tl">${esc(cur.w)}</div><p class="note">Tap to flip</p>`}
function flip(){if(!cur)return;flipped=!flipped;$('card').innerHTML=flipped?`<div class="big tl">${esc(cur.w)}</div>${cur.r&&cur.r!==cur.w?`<div class="rd tl">${esc(cur.r)}</div>`:''}<div class="mn">${esc(cur.m)}</div>${cur.ex?`<div class="tl">${ruby(cur.ex)}</div><div class="note">${esc(cur.exm||'')}</div>`:''}`:`<div class="big tl">${esc(cur.w)}</div><p class="note">Tap to flip</p>`}
function grade(ok){if(!cur)return;const c=S.cards[cur.id]||{b:0};c.b=ok?Math.min(5,c.b+1):0;c.d=Date.now()+(ok?GAP[c.b]:60e3);S.cards[cur.id]=c;save();renderCard()}
$('card').onclick=flip;$('card').onkeydown=e=>{if(e.key===' '||e.key==='Enter'){e.preventDefault();flip()}};
$('good').onclick=()=>grade(true);$('again').onclick=()=>grade(false);$('deckSel').onchange=renderCard;$('cSay').onclick=()=>cur&&say(cur.r||cur.w);
function renderMine(){const m=(S.custom||[]).filter(c=>c.tag==='mine');$('mineList').innerHTML=m.length?m.map((c,i)=>`<li><span><span class="tl">${esc(c.w)}</span> · ${esc(c.m)}</span><button class="mini" data-i="${i}" type="button" aria-label="Remove ${esc(c.w)}">Remove</button></li>`).join(''):'<li class="empty">None yet.</li>';
 $('mineList').querySelectorAll('button').forEach(b=>b.onclick=()=>{const c=m[+b.dataset.i];S.custom=S.custom.filter(x=>x!==c);save();renderMine();renderCard()})}
$('addBtn').onclick=async()=>{const txt=$('addTxt').value.trim();if(!txt)return;if(!await getSample()){$('addMsg').textContent='Adding words works when this page is opened in Claude.';return}
 $('addBtn').disabled=true;$('addMsg').textContent='Making cards…';
 try{let r=await sample.json(`Make ${T.name} flashcards for a learner using ${BK.name} at ${unitName} ${S.lesson}. Their language for meanings: ${S.fb}. Input (one item per line, any language):\n${txt}\nFor each item give the ${T.name} word or phrase as used in everyday speech. Return JSON only: {"cards":[{"w":"word in ${T.name} script","r":"${T.readingHint||'reading or pronunciation guide'}","m":"meaning in ${S.fb}","ex":"one short example sentence at their level${T.furigana?' with reading braces after words in characters, like 今日{きょう}':''}","exm":"its meaning in ${S.fb}"}]}`,{cache:false});
  if(typeof r==='string')r=JSON.parse(r);const add=(r.cards||[]).filter(c=>c&&c.w).map((c,i)=>({id:'c'+Date.now()+i,w:c.w,r:c.r||'',m:c.m||'',ex:c.ex||'',exm:c.exm||'',lesson:S.lesson,tag:'mine'}));
  S.custom=[...(S.custom||[]),...add];save();renderMine();$('addTxt').value='';$('addMsg').textContent=`Added ${add.length} card${add.length===1?'':'s'}.`;$('deckSel').value='mine';renderCard()}
 catch(e){$('addMsg').textContent='Couldn’t make cards this time. Try again.'}
 $('addBtn').disabled=false};

/* ---------- DRILLS (random verb × unlocked form) ---------- */
let q=null,answered=false,streak=0,off=new Set();
const norm=s=>String(s).normalize('NFKC').replace(/\s+/g,'').toLowerCase();
const bare=l=>String(l).replace(/\s*[（(][^)）]*[)）]\s*$/,'');
const formsOpen=()=>CONFIG.forms.filter(f=>f.lesson<=S.lesson);
function pick(){const fs=formsOpen().filter(f=>!off.has(f.id));if(!fs.length){q=null;$('qVerb').textContent='Turn on a form below';$('qMean').textContent='';$('qForm').textContent='';return}
 const pairs=fs.flatMap(f=>CONFIG.verbs.filter(v=>v.forms[f.id]).map(v=>({v,f}))).filter(p=>!(q&&p.v===q.v&&p.f===q.f));
 if(!pairs.length)return;const {v,f}=pairs[Math.floor(Math.random()*pairs.length)];
 q={v,f};answered=false;$('qVerb').innerHTML=esc(v.word)+(v.reading&&v.reading!==v.word?` <span class="rd">${esc(v.reading)}</span>`:'');$('qMean').textContent=v.meaning+(v.group?` · group ${v.group}`:'');const end=(f.label.match(/[（(]([^)）]*)[)）]\s*$/)||[])[1];$('qForm').textContent=bare(f.label);$('qTip').hidden=true;$('qTip').textContent=(end?`Ending: ${end}. `:'')+(f.rule||'');$('tipBtn').hidden=!$('qTip').textContent;
 $('dIn').value='';$('dRes').innerHTML='';$('dBtn').textContent='Check';$('dIn').focus({preventScroll:true})}
$('dForm').onsubmit=e=>{e.preventDefault();if(!q)return;if(answered){pick();return}
 const a=$('dIn').value;if(!a.trim())return;const ans=q.v.forms[q.f.id],ok=ans.some(x=>norm(x)===norm(a));
 const s=S.drill[q.f.id]||{ok:0,n:0};s.n++;if(ok)s.ok++;S.drill[q.f.id]=s;save();streak=ok?streak+1:0;answered=true;$('dBtn').textContent='Next';
 $('streak').textContent=streak>1?`${streak} in a row`:'';setMood(ok?(streak>4?'proud':'happy'):'surprised');
 $('dRes').innerHTML=ok?`<p class="right">Correct! <span class="tl">${esc(ans.join(' / '))}</span></p>`:`<p><span class="tl wrong">${esc(a)}</span> → <span class="tl right">${esc(ans.join(' / '))}</span></p><p class="note">${esc(q.f.rule||'')}</p><button class="mini" id="why" type="button">Why? (ask ${esc(B.name)})</button>`;
 $('why')?.addEventListener('click',async ev=>{ev.target.disabled=true;if(!await getSample())return;try{const r=await sample(`In 2–3 short sentences in ${S.fb}, explain to a ${T.name} learner at ${BK.name} ${unitName} ${S.lesson} why the ${q.f.label} of ${q.v.word} is ${ans[ans.length-1]} and what went wrong in their answer "${a}". Plain text only.`,{cache:false});ev.target.outerHTML=`<p>${esc(r.text)}</p>`}catch{ev.target.disabled=false}});
 renderDrillSide()};
function renderChipsF(){if(!$('fchips'))return;$('fchips').innerHTML=CONFIG.forms.map(f=>{const open=f.lesson<=S.lesson;return `<button type="button" class="fchip" data-f="${f.id}" aria-pressed="${open&&!off.has(f.id)}" ${open?'':'disabled'} title="${esc(f.rule)}">${esc(f.label)}${open?'':' · '+unitName[0]+f.lesson}</button>`}).join('');
 $('fchips').querySelectorAll('.fchip:not(:disabled)').forEach(b=>b.onclick=()=>{off.has(b.dataset.f)?off.delete(b.dataset.f):off.add(b.dataset.f);renderChipsF();if(!q||off.has(q.f.id))pick()})}
function renderDrillSide(){$('lNum').textContent=S.lesson;const u=unitAt(S.lesson);$('lInfo').innerHTML=u?`<b>${unitName} ${u.n}${u.t?' · '+esc(u.t):''}</b><br>${esc(u.g)}`:'';
 const nx=CONFIG.forms.filter(f=>f.lesson>S.lesson).sort((a,b)=>a.lesson-b.lesson)[0];$('lNext').textContent=nx?`Next new form: ${bare(nx.label)} at ${unitName} ${nx.lesson}.`:'Every form in your book is open.';
 const rows=formsOpen().filter(f=>S.drill[f.id]?.n).map(f=>{const s=S.drill[f.id],p=Math.round(100*s.ok/s.n);return `<div class="meter"><span>${esc(bare(f.label))}</span><s><i style="width:${p}%"></i></s><span>${p}%</span></div>`});
 $('meters').innerHTML=rows.length?rows.join(''):'<p class="empty">Answer a few drills to see this.</p>';renderChipsF()}
const setLesson=n=>{const was=S.lesson;S.lesson=Math.max(1,Math.min(BK.total||BK.units.length,n));if(S.lesson>was)S.fresh=S.lesson;else if(S.fresh>S.lesson)S.fresh=0;save();chipsRender();renderDrillSide();pick();renderCard();renderNext()};
function renderNext(){const nx=unitAt(S.lesson+1);$('nextL').hidden=!nx;if(nx)$('nextL').textContent=`I'm on ${unitName} ${nx.n} now`}
$('nextL').onclick=()=>{const nx=unitAt(S.lesson+1);if(!nx)return;setLesson(nx.n);const newF=CONFIG.forms.filter(f=>f.lesson===nx.n).map(f=>f.label);
 const p=document.createElement('p');p.className='note';p.style.textAlign='center';p.textContent=`You told ${B.name}: now on ${unitName} ${nx.n} · ${nx.g}${newF.length?` · new drill: ${newF.join(', ')}`:''}`;$('log').appendChild(p);$('log').scrollTop=1e9;
 if(convo.length&&!busy&&!$('f').hidden){convo.push({role:'n',text:`[Note, not a learner line: they just moved on to ${unitName} ${nx.n} (${nx.g}). Switch to practising it now.]`});ask(false)}};
$('tipBtn').onclick=()=>{$('qTip').hidden=!$('qTip').hidden};
$('lMinus').onclick=()=>setLesson(S.lesson-1);$('lPlus').onclick=()=>setLesson(S.lesson+1);$('lDone').onclick=()=>setLesson(S.lesson+1);

/* ---------- MISTAKES by theme ---------- */
const THEMES=CONFIG.themes||['word choice','particle / preposition','conjugation','negative form','politeness / register','spelling / script','word order / structure','other'];
let mOpen=null,sorting=false;
function renderMistakes(){const all=PAST.flatMap(p=>(p.recap?.mistakes||[]).filter(m=>m&&m.wrong).map(m=>({...m,at:p.at})));
 if(!all.length){$('mBars').innerHTML='<p class="empty">Finish a chat with “End &amp; get recap” and your mistakes will be counted here.</p>';$('mTot').textContent='';return}
 const last=PAST[0]?.at,th=m=>THEMES.includes(m.type)?m.type:'not sorted yet',cnt={},lastC={};all.forEach(m=>{const t=th(m);cnt[t]=(cnt[t]||0)+1;if(m.at===last)lastC[t]=(lastC[t]||0)+1});
 const max=Math.max(...Object.values(cnt));$('mTot').textContent=`${all.length} in ${PAST.filter(p=>p.recap?.mistakes?.length).length} chats`;
 $('mBars').innerHTML=Object.entries(cnt).sort((a,b)=>b[1]-a[1]).map(([t,n])=>`<button type="button" class="mrow" data-t="${esc(t)}" aria-pressed="${mOpen===t}"><span>${esc(t)}</span><s><i style="width:${Math.round(100*n/max)}%"></i></s><span>${n}${lastC[t]?` <small>(${lastC[t]} last chat)</small>`:''}</span></button>`).join('');
 $('mBars').querySelectorAll('.mrow').forEach(b=>b.onclick=()=>{mOpen=b.dataset.t;renderMistakes()});
 if(mOpen){const ex=all.filter(m=>th(m)===mOpen);$('mH').textContent=`${mOpen} (${ex.length})`;
  $('mList').innerHTML=ex.length?ex.map(m=>`<div class="mis"><span class="tl wrong">${esc(m.wrong)}</span><span class="tl right">→ ${ruby(m.right)}</span><span>${esc(m.why||'')}</span><span class="note">${esc(new Date(m.at).toLocaleDateString(undefined,{day:'numeric',month:'short'}))}</span></div>`).join(''):'<p class="empty">None.</p>'}
 if(cnt['not sorted yet'])sortOld()}
async function sortOld(){if(sorting||!db||!await getSample())return;const todo=PAST.filter(p=>(p.recap?.mistakes||[]).some(m=>m&&m.wrong&&!THEMES.includes(m.type)));if(!todo.length)return;
 sorting=true;$('mSort').textContent='Sorting older mistakes into themes…';
 for(const p of todo){try{let r=await sample.json(`Classify each ${T.name} learner mistake into exactly one theme from this list: ${THEMES.join(' | ')}.\nMistakes:\n${p.recap.mistakes.map((m,i)=>`${i}. ${m.wrong} → ${m.right} (${m.why||''})`).join('\n')}\nReturn JSON only: {"types":["theme for 0","theme for 1"]} with one entry per mistake, in order.`,{cache:false});if(typeof r==='string')r=JSON.parse(r);
  const recap={...p.recap,mistakes:p.recap.mistakes.map((m,i)=>({...m,type:THEMES.includes(r.types?.[i])?r.types[i]:'other'}))};const {id,...rest}=p;await db.collection('sessions').doc(id).set({...rest,recap})}catch(e){break}}
 sorting=false;$('mSort').textContent=''}

/* ---------- READ (comprehensible input: stories from the culture, at their level) ---------- */
const CU=CONFIG.culture||{},COUNTRY=CU.country||T.name;
const TOPICS=CU.topics||[{id:'history',label:'History',ask:`a real moment or person from ${COUNTRY}'s history, told accurately (no invented facts, dates or quotes)`},{id:'anecdote',label:'Anecdotes',ask:`a true, funny or surprising anecdote, custom or everyday-life story from ${COUNTRY}`},{id:'legend',label:'Urban legends',ask:`a well-known urban legend, ghost story or folk tale from ${COUNTRY}, told as a legend people tell, not as fact (spooky is fine, gore is not)`}];
let story=null,rTr=false,glossSeg=null,reading=false;
$('rTopic').innerHTML='<option value="">Surprise me</option>'+TOPICS.map(t=>`<option value="${esc(t.id)}">${esc(t.label)}</option>`).join('');
$('rIntro').textContent=`Short stories from ${COUNTRY} (${TOPICS.map(t=>t.label.toLowerCase()).join(', ')}) written only with what you know, plus a few new words. Tap any word to see what it means.`;
const gap=(a,j)=>!T.furigana&&j>0&&!/[\s«(\[“\-]$/.test(a[j-1]?.[0]||'')&&!/^[\s.,;:!?…»)\]”\-]/.test(a[j]?.[0]||'');
const segTxt=a=>(a||[]).map((x,j)=>(gap(a,j)?' ':'')+(x?.[0]||'')).join('');
const reading_=s=>String(s??'').replace(/([々一-鿿]+)\{([ぁ-ゖー]+)\}/g,'$2');
function renderStory(){const L=a=>Array.isArray(a)?a:[];
 $('rTr').hidden=$('rSay').hidden=true;$('gloss').hidden=true;renderRHist();if(!story)return;const s=story.story;
 $('story').innerHTML=`<h3 class="tl">${ruby(s.title||'')}</h3>`+L(s.lines).map((l,i)=>`<p class="rl"><span class="tl">${L(l.seg).map((g,j)=>(gap(l.seg,j)?' ':'')+(g&&g[1]?`<button type="button" class="w" data-l="${i}" data-s="${j}">${ruby(g[0])}</button>`:ruby(g?.[0]||''))).join('')}</span><span class="tr" ${rTr?'':'hidden'}>${esc(l.tr||'')}</span></p>`).join('')+(s.note?`<p class="note">${esc(s.note)}</p>`:'');
 $('story').querySelectorAll('.w').forEach(b=>b.onclick=()=>gloss(b));
 $('rTr').hidden=false;$('rSay').hidden=!tts;
 $('rQ').innerHTML=L(s.questions).length?L(s.questions).map(q=>`<details class="rq"><summary class="tl">${ruby(q.q)}</summary><p><span class="tl right">${ruby(q.a)}</span><br><span class="note">${esc(q.a_tr||'')}</span></p></details>`).join(''):'<p class="empty">No questions this time.</p>'}
function gloss(b){$('story').querySelectorAll('.w.on').forEach(x=>x.classList.remove('on'));b.classList.add('on');
 const l=story.story.lines[+b.dataset.l],g=l.seg[+b.dataset.s];glossSeg={g,l};const w=plain(g[0]),had=(S.custom||[]).some(c=>c.w===w);
 $('gloss').innerHTML=`<button id="gX" type="button" aria-label="Close">×</button><span class="tl">${ruby(g[0])}</span>${reading_(g[0])!==w?` <span class="note tl">${esc(reading_(g[0]))}</span>`:''} · ${esc(g[1])} <button class="mini" id="gAdd" type="button" style="margin-left:12px" ${had?'disabled':''}>${had?'In your cards':'Add to flashcards'}</button>`;$('gloss').hidden=false;if(/^[ぁ-ゖ]{1,2}$/.test(w))$('gAdd').hidden=true;
 $('gX').onclick=closeG;
 $('gAdd').onclick=()=>{const w=plain(glossSeg.g[0]);if((S.custom||[]).some(c=>c.w===w))return;
  S.custom=[...(S.custom||[]),{id:'c'+Date.now(),w,r:reading_(glossSeg.g[0]),m:glossSeg.g[1],ex:segTxt(glossSeg.l.seg),exm:glossSeg.l.tr||'',lesson:S.lesson,tag:'mine'}];save();renderMine();$('gAdd').textContent='In your cards';$('gAdd').disabled=true}}
function closeG(){$('gloss').hidden=true;$('story').querySelectorAll('.w.on').forEach(x=>x.classList.remove('on'));glossSeg=null}
document.addEventListener('keydown',e=>{if(e.key==='Escape'&&!$('gloss').hidden)closeG()});
function renderRHist(){const h=(S.stories||[]);$('rHist').innerHTML=h.length?h.map((x,i)=>`<button type="button" data-i="${i}"><span class="tl">${esc(plain(x.story?.title||'story'))}</span> · ${esc(x.topic||'')}</button>`).join(''):'<p class="empty">None yet.</p>';
 $('rHist').querySelectorAll('button').forEach(b=>b.onclick=()=>{story=S.stories[+b.dataset.i];renderStory();$('story').scrollIntoView({block:'nearest'})})}
$('rTr').onclick=()=>{rTr=!rTr;$('rTr').textContent='Translations: '+(rTr?'on':'off');$('story').querySelectorAll('.tr').forEach(e=>e.hidden=!rTr)};
$('rSay').onclick=()=>{if(story&&tts)tts.speak(plain([story.story.title,...story.story.lines.map(l=>segTxt(l.seg))].join(T.furigana?'。':' ')),{language:T.code,rate:.85}).catch(()=>{})};
$('rNew').onclick=async()=>{if(reading)return;if(!await getSample()){$('rMsg').textContent='New stories work when this page is opened in Claude.';return}
 reading=true;$('rNew').disabled=true;$('rMsg').textContent=`${B.name} is writing a story…`;setMood('thinking');
 const tp=TOPICS.find(t=>t.id===$('rTopic').value)||TOPICS[Math.floor(Math.random()*TOPICS.length)];
 const known=shuffle((CONFIG.vocab||[]).filter(v=>!v.lesson||v.lesson<=S.lesson)).slice(0,120).map(v=>v.w).join(T.furigana?'、':', ');
 const p=`Write a short reading text in ${T.name} for a learner using ${BK.name}, now at ${unitName} ${S.lesson}. Their language for meanings: ${S.fb}.
TOPIC: ${tp.ask}.
LEVEL (most important): about 3% above their level, mostly in vocabulary. About 97% of the words must be words they know; the other 3% (about one new word in every 30, so 3–5 in the whole story) are useful words just above their level, each made clear by the story. Use only grammar up to their ${unitName} (below) and short sentences. ${T.rules||''} 8–14 sentences.
GRAMMAR THEY KNOW:\n${grammarUpTo(S.lesson)}\n${CONFIG.extraGrammar||''}
WORDS THEY KNOW (sample): ${known}
${(S.stories||[]).length?'Already told, pick something else: '+S.stories.map(x=>plain(x.story?.title)).join(' / '):''}
Split every sentence into segments: each word or particle is its own segment; a conjugated verb or adjective stays one segment, segments never include spaces, and its meaning names the base form (e.g. "went (to go)"); small grammar words (particles, articles, prepositions) get a short role ("topic marker", "the, feminine"); punctuation gets an empty meaning.${T.furigana?' Write every word in characters with its reading in braces right after it, like 昔{むかし}; kana stays plain.':''}
Return JSON only: {"title":"short title in ${T.name}","lines":[{"seg":[["segment as written","meaning in ${S.fb}"]],"tr":"translation of the sentence into ${S.fb}"}],"questions":[{"q":"easy comprehension question in ${T.name}","a":"short answer in ${T.name}","a_tr":"answer in ${S.fb}"}],"note":"one sentence in ${S.fb}: for history, the real fact behind it; for a legend, that it is a legend and where it comes from"} with 3 questions.`;
 try{let r=await sample.json(p,{cache:false,modelTier:'complex'});if(typeof r==='string')r=JSON.parse(r);if(!r?.lines?.length)throw 0;
  story={at:new Date().toISOString(),topic:tp.label,story:r};S.stories=[story,...(S.stories||[])].slice(0,10);save();$('rMsg').textContent='';renderStory();setMood('curious')}
 catch(e){$('rMsg').textContent=e?.code==='rate_limited'?'Out of breath. Wait a minute, then try again.':'That story got lost. Try again.';setMood('happy')}
 reading=false;$('rNew').disabled=false};

/* ---------- voice + start ---------- */
(async()=>{try{tts=await claude.use('tts');if(tts){$('voice').hidden=false;renderCard();if(story)$('rSay').hidden=false}}catch{}})();
(async()=>{try{dict=await claude.use('dictation');if(!dict)return;const m=$('mic');m.hidden=false;let base='';
 dict.onPartial(({text})=>{$('inp').value=base+text});dict.onFinal(({text})=>{base+=text;$('inp').value=base});
 dict.onState(({state})=>{m.classList.toggle('on',state==='listening');m.textContent=state==='listening'?'Stop':'Speak'});
 m.onclick=()=>{if(m.classList.contains('on'))dict.stop().catch(()=>{});else{base=$('inp').value;dict.start().catch(err=>{if(err?.code==='not_granted')m.hidden=true})}}}catch{}})();
function renderAll(){$('fbLang').value=S.fb;renderNext();chipsRender();renderMine();renderCard();renderDrillSide();pick();story=story||(S.stories||[])[0]||null;renderStory()}
renderAll();show(location.hash.slice(1)||'chat');
}
</script>
</body></html>
````
