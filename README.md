# HPHP.github.io
<!DOCTYPE html>
<html lang="zh">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>霍格沃茨人格测验 | Sorting Hat</title>
<link href="https://fonts.googleapis.com/css2?family=Cinzel+Decorative:wght@400;700&family=Cinzel:wght@400;600&family=EB+Garamond:ital,wght@0,400;0,500;1,400&display=swap" rel="stylesheet">
<style>
  :root {
    --gold:#c9a84c; --gold-light:#f0d080; --parchment:#f5ead8; --ink:#1a1209;
    --g-red:#740001; --s-green:#1a472a; --r-blue:#0e1a40; --h-yellow:#ecb939;
  }
  *{margin:0;padding:0;box-sizing:border-box; -webkit-tap-highlight-color: transparent;}
  body{background:#0d0b07;color:var(--parchment);font-family:'EB Garamond',serif;min-height:100vh;overflow-x:hidden}
  
  /* 星空背景装饰 */
  body::before{content:'';position:fixed;inset:0;background-image:
    radial-gradient(1px 1px at 8% 12%,rgba(255,255,200,.6) 0%,transparent 100%),
    radial-gradient(1px 1px at 22% 38%,rgba(255,255,200,.4) 0%,transparent 100%),
    radial-gradient(1.5px 1.5px at 38% 7%,rgba(255,255,200,.7) 0%,transparent 100%),
    radial-gradient(1px 1px at 52% 28%,rgba(255,255,200,.5) 0%,transparent 100%),
    radial-gradient(1.5px 1.5px at 83% 23%,rgba(255,255,200,.6) 0%,transparent 100%),
    radial-gradient(1px 1px at 13% 68%,rgba(255,255,200,.5) 0%,transparent 100%),
    radial-gradient(1px 1px at 33% 83%,rgba(255,255,200,.6) 0%,transparent 100%),
    radial-gradient(1.5px 1.5px at 62% 46%,rgba(255,255,200,.4) 0%,transparent 100%);
    pointer-events:none;z-index:0}

  .wrap{max-width:780px;margin:0 auto;padding:40px 20px 80px;position:relative;z-index:1}
  .screen{display:none}
  .screen.on{display:block;animation:fi .8s ease}
  @keyframes fi{from{opacity:0;transform:translateY(16px)}to{opacity:1;transform:translateY(0)}}

  /* 首页样式 */
  .crest{text-align:center;margin-bottom:22px}
  .crest svg{width:86px;height:86px;filter:drop-shadow(0 0 18px rgba(201,168,76,.5))}
  .ttl{font-family:'Cinzel Decorative',cursive;font-size:clamp(1.45rem,4.5vw,2.25rem);color:var(--gold);text-align:center;line-height:1.3;text-shadow:0 0 30px rgba(201,168,76,.4);margin-bottom:8px}
  .sub{font-family:'Cinzel',serif;font-size:.88rem;color:rgba(245,234,216,.48);text-align:center;letter-spacing:.2em;text-transform:uppercase;margin-bottom:34px}
  .dvd{display:flex;align-items:center;gap:13px;margin:22px 0;opacity:.4}
  .dvd::before,.dvd::after{content:'';flex:1;height:1px;background:linear-gradient(to right,transparent,var(--gold),transparent)}
  .dvd span{color:var(--gold)}
  .itxt{font-size:1.05rem;line-height:1.9;color:rgba(245,234,216,.8);text-align:center;font-style:italic}
  
  .hprev{display:grid;grid-template-columns:1fr 1fr;gap:11px;margin:30px 0}
  .hp{border:1px solid rgba(255,255,255,.1);border-radius:5px;padding:13px 15px;display:flex;align-items:center;gap:11px;transition:all .3s}
  .hp:hover{border-color:rgba(201,168,76,.4);background:rgba(201,168,76,.06)}
  .dot{width:10px;height:10px;border-radius:50%;flex-shrink:0}
  .gd{background:var(--g-red);box-shadow:0 0 7px var(--g-red)}
  .sd{background:#2ecc71;box-shadow:0 0 7px #2ecc71}
  .rd{background:#4a6fa5;box-shadow:0 0 7px #4a6fa5}
  .hd{background:var(--h-yellow);box-shadow:0 0 7px var(--h-yellow)}
  .hn{font-family:'Cinzel',serif;font-size:.82rem;color:var(--gold-light)}
  .ht{font-size:.75rem;color:rgba(245,234,216,.46);margin-top:2px}

  .btn-s{display:block;margin:34px auto 0;padding:14px 48px;background:transparent;border:1.5px solid var(--gold);color:var(--gold);font-family:'Cinzel',serif;font-size:.93rem;letter-spacing:1px;cursor:pointer;text-transform:uppercase;position:relative;overflow:hidden;transition:color .35s}
  .btn-s::before{content:'';position:absolute;inset:0;background:var(--gold);transform:translateX(-101%);transition:transform .35s;z-index:-1}
  .btn-s:hover{color:var(--ink)}
  .btn-s:hover::before{transform:translateX(0)}

  /* 测验界面样式 */
  .pbw{margin-bottom:28px}
  .pi{display:flex;justify-content:space-between;font-family:'Cinzel',serif;font-size:.74rem;color:rgba(245,234,216,.42);margin-bottom:8px}
  .pt{height:2px;background:rgba(255,255,255,.1);border-radius:2px;overflow:hidden}
  .pf{height:100%;background:linear-gradient(to right,var(--gold),var(--gold-light));transition:width .5s ease}
  .qn{font-family:'Cinzel',serif;font-size:.72rem;letter-spacing:.22em;color:var(--gold);text-transform:uppercase;opacity:.66;margin-bottom:12px}
  .qt{font-size:1.19rem;line-height:1.72;color:var(--parchment);margin-bottom:26px;font-style:italic}
  .opts{display:flex;flex-direction:column;gap:10px}
  .opt{border:1px solid rgba(255,255,255,.12);border-radius:4px;padding:14px 19px;cursor:pointer;font-size:.97rem;line-height:1.5;color:rgba(245,234,216,.77);background:rgba(255,255,255,.03);transition:all .24s;text-align:left;position:relative}
  .opt:hover{border-color:rgba(201,168,76,.5);background:rgba(201,168,76,.07);padding-left:25px}
  .opt.sel{border-color:var(--gold);background:rgba(201,168,76,.11);color:var(--gold-light);padding-left:25px}
  .btn-n{margin-top:26px;padding:11px 36px;background:transparent;border:1px solid rgba(201,168,76,0.3);color:rgba(201,168,76,0.5);font-family:'Cinzel',serif;font-size:.81rem;cursor:pointer;opacity:0;pointer-events:none;transition:all 0.3s}
  .btn-n.vis{opacity:1;pointer-events:all;color:var(--gold);border-color:var(--gold)}

  /* 加载界面 */
  #sl{text-align:center;padding:100px 0}
  .hat{font-size:4.7rem;display:block;margin-bottom:28px;animation:fl 2.5s ease-in-out infinite}
  @keyframes fl{0%,100%{transform:translateY(0) rotate(-3deg)}50%{transform:translateY(-15px) rotate(3deg)}}
  .ltxt{font-family:'Cinzel',serif;font-size:.93rem;letter-spacing:.2em;color:var(--gold);animation:pu 1.5s infinite}
  @keyframes pu{0%,100%{opacity:.4}50%{opacity:1}}

  /* 结果界面样式 */
  .rh{text-align:center;padding:20px 0 30px;border-bottom:1px solid rgba(201,168,76,.2);margin-bottom:30px}
  .badge{width:94px;height:94px;border-radius:50%;margin:0 auto 16px;display:flex;align-items:center;justify-content:center;font-size:2.65rem;border:2px solid;animation:gl 3s ease-in-out infinite}
  @keyframes gl{0%,100%{box-shadow:0 0 15px currentColor}50%{box-shadow:0 0 35px currentColor}}
  .rname{font-family:'Cinzel Decorative',cursive;font-size:1.85rem;margin-bottom:4px}
  .rtag{font-family:'Cinzel',serif;font-size:.76rem;letter-spacing:2px;opacity:.5;margin-bottom:15px}
  .rmotto{font-style:italic;font-size:1rem;opacity:.7;line-height:1.6;max-width:80%;margin:0 auto}
  .rs{margin-bottom:30px}
  .rstl{font-family:'Cinzel',serif;font-size:.75rem;letter-spacing:2px;color:var(--gold);margin-bottom:12px;display:flex;align-items:center;gap:10px}
  .rstl::after{content:'';flex:1;height:1px;background:linear-gradient(to right,rgba(201,168,76,.3),transparent)}
  .rs p{font-size:.99rem;line-height:1.9;color:rgba(245,234,216,.8)}
  .tg{display:grid;grid-template-columns:repeat(auto-fit,minmax(100px,1fr));gap:8px}
  .tc{border:1px solid rgba(255,255,255,.1);border-radius:3px;padding:8px;text-align:center;font-size:.75rem;background:rgba(255,255,255,0.02)}
  .cr{display:flex;gap:10px;flex-wrap:wrap}
  .btn-r{display:block;margin:40px auto 0;padding:12px 30px;background:transparent;border:1px solid var(--gold);color:var(--gold);font-family:'Cinzel',serif;cursor:pointer}

  /* 学院配色库 */
  .cG .badge{color:#e05555;border-color:#e05555;background:rgba(116,0,1,0.1)}.cG .rname{color:#f0a0a0}
  .cS .badge{color:#2ecc71;border-color:#2ecc71;background:rgba(26,71,42,0.2)}.cS .rname{color:#90ee90}
  .cR .badge{color:#7bafd4;border-color:#7bafd4;background:rgba(14,26,64,0.3)}.cR .rname{color:#add8e6}
  .cH .badge{color:#ecb939;border-color:#ecb939;background:rgba(236,185,57,0.1)}.cH .rname{color:#f5d078}
  .cD .badge{color:#aa66cc;border-color:#aa66cc;background:rgba(80,0,80,0.2)}.cD .rname{color:#cc99ee}
  .cN .badge{color:#aaa;border-color:#aaa;background:rgba(100,100,100,0.12)}.cN .rname{color:#ddd}

  @media(max-width:520px){.hprev{grid-template-columns:1fr}.tg{grid-template-columns:1fr 1fr}}
</style>
</head>
<body>
<div class="wrap">

<div id="si" class="screen on">
  <div class="crest">
    <svg viewBox="0 0 90 90" fill="none">
      <path d="M45 5L55 30L82 30L60 47L68 72L45 56L22 72L30 47L8 30L35 30Z" stroke="#c9a84c" stroke-width="1.5"/>
      <circle cx="45" cy="45" r="17" stroke="rgba(201,168,76,.3)"/>
      <text x="45" y="52" text-anchor="middle" font-size="17" fill="#c9a84c">⚡</text>
    </svg>
  </div>
  <div class="ttl">霍格沃茨人格测验</div>
  <div class="sub">Sorting Hat Ceremony</div>
  <div class="dvd"><span>✦</span></div>
  <p class="itxt">分院帽已沉默多年，而今它将再次开口。<br>二十道问题，三十种命运——<br>你究竟属于哪里？</p>
  <div class="hprev">
    <div class="hp"><div class="dot gd"></div><div><div class="hn">格兰芬多</div><div class="ht">勇气 · 忠诚</div></div></div>
    <div class="hp"><div class="dot sd"></div><div><div class="hn">斯莱特林</div><div class="ht">野心 · 领导力</div></div></div>
    <div class="hp"><div class="dot rd"></div><div><div class="hn">拉文克劳</div><div class="ht">智慧 · 创意</div></div></div>
    <div class="hp"><div class="dot hd"></div><div><div class="hn">赫奇帕奇</div><div class="ht">勤恳 · 公正</div></div></div>
  </div>
  <button class="btn-s" onclick="start()">开始测验</button>
</div>

<div id="sq" class="screen">
  <div class="pbw">
    <div class="pi"><span id="pl">问题 1 / 20</span><span id="pp">0%</span></div>
    <div class="pt"><div class="pf" id="pf" style="width:0%"></div></div>
  </div>
  <div class="qn" id="qn"></div>
  <div class="qt" id="qt"></div>
  <div class="opts" id="qo"></div>
  <button class="btn-n" id="bn" onclick="nxt()">继续 →</button>
</div>

<div id="sl" class="screen">
  <span class="hat">🎩</span>
  <div class="ltxt">分院帽正在细察你的灵魂…</div>
</div>

<div id="sr" class="screen">
  <div id="rc"></div>
  <button class="btn-r" onclick="restart()">✦ 重新测验</button>
</div>

</div>

<script>
// --- 核心配置数据 (复用你提供的30个角色和20道题) ---
const ROM=['I','II','III','IV','V','VI','VII','VIII','IX','X','XI','XII','XIII','XIV','XV','XVI','XVII','XVIII','XIX','XX'];
const Q=[
  {t:"深夜独行霍格沃茨走廊，你听见前方传来低沉的哭泣。你会……",
   o:[{t:"立刻走向声音，也许有人需要帮助",s:{harry:3,neville:1,hagrid:2,ginny:1}},
      {t:"悄悄靠近，先观察情况再决定",s:{draco:2,snape:2,tomriddle:1,bill:1}},
      {t:"举起魔杖照亮四周，从容前进",s:{hermione:2,mcgonagall:2,sirius:1}},
      {t:"轻声呼唤，同时做好随时离开的准备",s:{ron:1,cedric:2,luna:1,dobby:1}}]},
  {t:"你在图书馆偶然翻到一本禁书，里面写着古老的禁忌咒语。你会……",
   o:[{t:"迅速翻阅——知识本身无罪，禁忌只是偏见",s:{luna:3,hermione:2,grindelwald:1}},
      {t:"悄悄抄下来，这或许有朝一日大有用处",s:{tomriddle:3,draco:1,barty:2,snape:1}},
      {t:"归还图书管理员，规则存在有其道理",s:{neville:2,cedric:2,mcgonagall:2}},
      {t:"带走研究，但发誓绝不用于伤害他人",s:{harry:2,sirius:2,bill:1}}]},
  {t:"好友告诉你他犯了一件违规的事，求你保密。你会……",
   o:[{t:"无论如何保守秘密，友谊高于一切",s:{harry:3,ron:2,sirius:2,ginny:1}},
      {t:"答应保密，但私下劝他主动认错",s:{hermione:2,neville:1,cedric:2,dobby:1}},
      {t:"认真评估影响，再决定是否告发",s:{snape:2,mcgonagall:2,dumbledore:1}},
      {t:"沉默——这不关我的事，但我也不出卖朋友",s:{draco:2,bill:2,lucius:1}}]},
  {t:"如果你能选择一种魔法天赋，你最希望是……",
   o:[{t:"强大的防护魔咒，保护所有人",s:{harry:3,neville:2,hagrid:1}},
      {t:"变形术——随时变成想变的一切",s:{sirius:3,mcgonagall:2,bill:1}},
      {t:"预言能力，预见未来的走向",s:{trelawney:3,luna:2,dumbledore:2}},
      {t:"植物魔法，培育生命与万物",s:{neville:3,hagrid:2,dobby:1,cedric:1}}]},
  {t:"你认为什么是真正的勇气？",
   o:[{t:"即使恐惧，也能迈出那一步",s:{harry:3,neville:2,sirius:1,ginny:1}},
      {t:"承认自己的错误，真诚道歉",s:{ron:2,cedric:2,hagrid:1,dobby:1}},
      {t:"在众人皆错时，坚持自己的判断",s:{hermione:2,luna:3,snape:1}},
      {t:"为了理想，愿意忍受一切代价",s:{snape:3,grindelwald:2,dumbledore:1}}]},
  {t:"你最理想的周末是……",
   o:[{t:"和朋友疯玩魁地奇，哪怕摔得灰头土脸",s:{ron:2,ginny:3,sirius:2,fred:1}},
      {t:"独自钻进图书馆，沉浸在某个迷人课题里",s:{hermione:3,snape:2,tomriddle:1}},
      {t:"帮助同学，或安静地整理自己的事情",s:{neville:2,dobby:3,hagrid:2,cedric:1}},
      {t:"策划一个宏大计划并立刻开始行动",s:{voldemort:2,grindelwald:3,tomriddle:2}}]},
  {t:"朋友遭到不公对待，肇事者权力很大。你会……",
   o:[{t:"当面挑战他，哪怕对自己不利",s:{harry:3,sirius:2,ginny:2,neville:1}},
      {t:"收集证据，用最有效的方式揭露他",s:{hermione:2,snape:2,mcgonagall:1}},
      {t:"寻求公正渠道，耐心等待",s:{cedric:2,dumbledore:2,bill:2}},
      {t:"在暗处布局，让他自食恶果",s:{draco:1,snape:3,barty:2,lucius:1}}]},
  {t:"你的守护神最可能是哪种形态？",
   o:[{t:"雄鹿或狮子——高贵充满力量",s:{harry:3,sirius:2,cedric:1,ginny:1}},
      {t:"水獭或獾——温柔而坚定",s:{hermione:2,neville:2,hagrid:2,dobby:1}},
      {t:"凤凰或猫头鹰——神秘充满智慧",s:{luna:3,dumbledore:2,trelawney:1}},
      {t:"蛇或黑豹——优雅、沉着、不可小觑",s:{snape:3,draco:2,voldemort:1}}]},
  {t:"在一场激烈讨论中，你最容易……",
   o:[{t:"情绪激动地捍卫你认为正确的一方",s:{harry:2,ron:2,bellatrix:1,ginny:1}},
      {t:"冷静分析双方论据，寻求最合理的答案",s:{hermione:3,snape:2,mcgonagall:1}},
      {t:"尝试调解，让所有人都满意",s:{dumbledore:3,cedric:2,hagrid:1}},
      {t:"引导讨论走向对自己最有利的结论",s:{voldemort:2,draco:2,lucius:3,barty:1}}]},
  {t:"你认为自己最大的弱点是什么？",
   o:[{t:"冲动，有时不经思考就行动",s:{harry:3,ron:2,sirius:2,ginny:1}},
      {t:"太过分析，难以做出简单决定",s:{hermione:2,snape:1,trelawney:1}},
      {t:"太想让每个人满意，忘了自己的需要",s:{neville:2,dobby:2,hagrid:2,cedric:2}},
      {t:"对失去控制感到极度不安",s:{voldemort:3,draco:2,tomriddle:3,lucius:2}}]},
  {t:"当你看到一个陌生人正在被欺负，你会……",
   o:[{t:"立刻冲上去，不管三七二十一",s:{harry:3,ron:2,neville:2,ginny:2}},
      {t:"找到最有效的方法帮助他，而非鲁莽出手",s:{hermione:2,mcgonagall:2,bill:1}},
      {t:"走上前，温和地挡在中间",s:{hagrid:3,dobby:2,cedric:2,luna:1}},
      {t:"评估风险，决定是否值得干预",s:{snape:2,draco:2,lucius:3,barty:1}}]},
  {t:"你梦见一扇神秘的门，门后藏着某样东西。你觉得那会是……",
   o:[{t:"一场险境，等待你去解救某人",s:{harry:3,sirius:2,neville:1}},
      {t:"一个充满古老秘密的宝库",s:{hermione:2,snape:2,grindelwald:2,niffler:3}},
      {t:"一个平和而温暖的小家",s:{ron:2,hagrid:2,dobby:3,neville:1}},
      {t:"通向权力的阶梯",s:{voldemort:3,tomriddle:3,lucius:2,barty:2}}]},
  {t:"你学习魔法最主要的动力是……",
   o:[{t:"保护我在乎的人",s:{harry:3,snape:3,neville:2,sirius:1}},
      {t:"理解这个世界的奥秘",s:{hermione:2,luna:3,dumbledore:2,trelawney:1}},
      {t:"成为最优秀的，超越所有人",s:{draco:3,tomriddle:3,lucius:2,barty:2}},
      {t:"踏实做好本职，为身边人贡献",s:{cedric:2,mcgonagall:2,bill:3,hagrid:1}}]},
  {t:"面对一个你明知会失败的任务，你会……",
   o:[{t:"仍然全力以赴，至少不留遗憾",s:{harry:3,neville:2,cedric:2,sirius:1}},
      {t:"重新评估，寻找更聪明的方案",s:{hermione:3,snape:2,dumbledore:1}},
      {t:"专注完成自己能做到的部分",s:{ron:2,hagrid:2,dobby:2,bill:1}},
      {t:"想办法改变规则，让失败变得不可能",s:{voldemort:3,grindelwald:3,tomriddle:2}}]},
  {t:"对你来说，最难以接受的失去是……",
   o:[{t:"失去可以信赖的伙伴",s:{harry:3,ron:2,sirius:3,ginny:1}},
      {t:"失去对知识的渴望和好奇心",s:{hermione:3,luna:2,snape:1,trelawney:1}},
      {t:"失去努力换来的成果",s:{neville:2,mcgonagall:2,bill:2,cedric:1}},
      {t:"失去掌控自己命运的能力",s:{voldemort:3,draco:2,lucius:3,tomriddle:2}}]},
  {t:"你在一群人里最常扮演的角色是……",
   o:[{t:"自然领头，一马当先",s:{harry:2,sirius:2,ginny:2,dumbledore:1}},
      {t:"出谋划策，提供方向",s:{hermione:3,snape:2,mcgonagall:2}},
      {t:"调动气氛，让大家放松下来",s:{ron:3,luna:2,hagrid:2,fred:2,george:2}},
      {t:"默默支持，做好后盾",s:{neville:2,dobby:3,cedric:2,bill:1}}]},
  {t:"你面对镜子时，最希望看到的是……",
   o:[{t:"自己成为了真正的英雄",s:{harry:3,sirius:2,neville:2}},
      {t:"被最爱的人所环绕",s:{ron:3,hagrid:2,dobby:2,cedric:1}},
      {t:"自己站在知识与智慧的顶端",s:{hermione:3,snape:2,dumbledore:2,tomriddle:1}},
      {t:"自己掌握了无与伦比的力量",s:{voldemort:3,grindelwald:3,bellatrix:2,barty:2}}]},
  {t:"你的直觉告诉你，世界本质上是……",
   o:[{t:"一个需要勇敢者站出来守护的地方",s:{harry:3,neville:2,ginny:2,sirius:1}},
      {t:"一本等待解读的谜题之书",s:{hermione:2,luna:3,snape:1,trelawney:2}},
      {t:"一个充满温情与连结的家园",s:{ron:2,hagrid:3,dobby:3,cedric:2}},
      {t:"一场弱肉强食的竞技场",s:{voldemort:3,lucius:3,draco:2,barty:2}}]},
  {t:"一个人独处时，你通常在做什么？",
   o:[{t:"回想今天发生的事，感受各种情绪",s:{harry:3,snape:2,neville:1,tomriddle:1}},
      {t:"研究某个感兴趣的问题，完全忘记时间",s:{hermione:3,luna:2,trelawney:1,barty:1}},
      {t:"随手乱搞，或者发发呆找找闪闪的东西",s:{ron:2,niffler:3,hagrid:1,fred:1,george:1}},
      {t:"规划，制定计划，排演每一步棋",s:{voldemort:3,tomriddle:2,grindelwald:2,draco:1}}]},
  {t:"你最重视霍格沃茨哪门课？",
   o:[{t:"黑魔法防御术——保护他人的能力最重要",s:{harry:3,neville:2,sirius:1,ginny:1}},
      {t:"古代符文学或变形术——智慧藏在细节里",s:{hermione:3,mcgonagall:2,bill:2}},
      {t:"魔法生物课——每一条生命都值得珍视",s:{hagrid:3,luna:2,dobby:1,niffler:2}},
      {t:"魔药学——精确的力量，才能改变世界",s:{snape:3,draco:2,voldemort:1,barty:3}}]}
];

const C={
  hermione:{name:"赫敏·格兰杰",en:"Hermione Granger",house:"格兰芬多",mbti:"ESTJ",emoji:"🦦",cc:"cG",
    motto:"「不是因为天才，而是因为我不允许自己失败。」",
    who:"你是那种用双手握住命运的人。你自律、聪明、原则分明，在那层坚硬的外壳之下，有一块柔软而敏感的内心。",
    deep:"你外表是全场最自信的人，内心却始终渴望被真正理解。你天生具备领导者的气质，能看清系统并解决问题。",
    traits:["自律","逻辑思维","完美主义","正义感"],compat:["纳威","西里斯","卢娜"]},
  harry:{name:"哈利·波特",en:"Harry Potter",house:"格兰芬多",mbti:"ISFJ",emoji:"⚡",cc:"cG",
    motto:"「即使世界把我逼到墙角，我也不会为自己以外的事低头。」",
    who:"你是那种安静地扛着一切、却从不抱怨的人。你有强烈的道德直觉，总是跟着心里的秤走。",
    deep:"你不是听话的类型，而是那种会在所有人都妥协的时候站出来说“不”的人。你的情绪是你对不公正的本能反应。",
    traits:["责任感","深情","直觉正义","不屈"],compat:["罗恩","纳威","赫敏"]},
  ron:{name:"罗恩·韦斯莱",en:"Ron Weasley",house:"格兰芬多",mbti:"ESFP",emoji:"♟️",cc:"cG",
    motto:"「我可能不是最聪明的，但我绝不会在你最需要我的时候消失。」",
    who:"你是那种用生命交朋友的人。虽然有时会有小嫉妒，但在关键时刻，你愿意把安全留给你在乎的人。",
    deep:"你活在当下，感情用事——但这其实是你最珍贵的品质。你不需要和任何人比较才能证明自己的价值。",
    traits:["善良","当下感","忠诚","嫉妒心"],compat:["哈利","金妮","海格"]},
  draco:{name:"德拉科·马尔福",en:"Draco Malfoy",house:"斯莱特林",mbti:"ESTJ",emoji:"🐍",cc:"cS",
    motto:"「我从不解释自己——因为那是弱者才需要做的事。」",
    who:"你学会了用傲慢当盔甲，用毒舌当武器。但在那层华丽的外壳下，住着一个渴望被认可的灵魂。",
    deep:"你的傲慢来自对“被否定”的恐惧。在关键时刻，你终究选择了内心真正相信的东西。",
    traits:["自尊","战略思维","隐藏良知","渴望认可"],compat:["斯内普","西里斯","赫敏"]},
  luna:{name:"卢娜·洛夫古德",en:"Luna Lovegood",house:"拉文克劳",mbti:"INFP",emoji:"🌙",cc:"cR",
    motto:"「别人认为你奇怪，只是因为他们还没学会用你的眼睛看世界。」",
    who:"你生活在自己的频率里。你对世界有一种独特的洞察力，能在荒诞中找到真理。",
    deep:"你不在乎别人的眼光，这让你自由但也让你孤独。你的思维跳跃，常能把看似不相关的事物串联成洞见。",
    traits:["天马行空","纯粹善良","哲学感","洞察力"],compat:["纳威","金妮","赫敏"]},
  snape:{name:"西弗勒斯·斯内普",en:"Severus Snape",house:"斯莱特林",mbti:"INTJ",emoji:"🖤",cc:"cS",
    motto:"「我的一切，都在那一句『永远』里。」",
    who:"你是那种把最深的感情藏得最严实的人。严苛的外表是你给世界建的防火墙。",
    deep:"极度理性的头脑配上无法压制的深情。你宁可把一切握在手里，也不愿再被命运摆布。",
    traits:["克制","深情","理性","奉献"],compat:["德拉科","赫敏","邓布利多"]},
  dumbledore:{name:"阿不思·邓布利多",en:"Albus Dumbledore",house:"格兰芬多",mbti:"INFJ",emoji:"🌟",cc:"cG",
    motto:"「黑暗之中，只需记得开灯。」",
    who:"你是那种能看见别人命运的人。你有极强的同理心，总能在关键时刻给出对方需要的指引。",
    deep:"你是智慧的引导者，深谙人性。你从不强迫，却总能让人自己走向正确的方向。",
    traits:["洞察力","同理心","智慧","深藏秘密"],compat:["斯内普","哈利","格林德沃"]},
  voldemort:{name:"伏地魔",en:"Lord Voldemort",house:"斯莱特林",mbti:"ENTJ",emoji:"💀",cc:"cD",
    motto:"「没有善与恶，只有权力——以及那些太软弱的人。」",
    who:"目标一旦确定便所向披靡。你对权力有天然的渴望，对失去控制有深入骨髓的恐惧。",
    deep:"你追求的永生反而是最深的死亡。你对爱的误解，是你最大的软肋。",
    traits:["野心","执行力","控制欲","恐惧失控"],compat:["贝拉特里克斯","卢修斯","小巴蒂"]},
  sirius:{name:"西里斯·布莱克",en:"Sirius Black",house:"格兰芬多",mbti:"ESTP",emoji:"⭐",cc:"cG",
    motto:"「我可以在阿兹卡班忍受十三年，只因为我知道自己是对的。」",
    who:"爱憎分明，可以把命交出去。你有一种天生的主角感，行动力极其迅猛。",
    deep:"十三年的不公没有磨碎你，因为支撑你的是对错的清醒认知和无法背叛的情谊。",
    traits:["爱憎分明","天才","骑士精神","忠诚"],compat:["哈利","赫敏","德拉科"]},
  bellatrix:{name:"贝拉特里克斯·莱斯特兰奇",en:"Bellatrix Lestrange",house:"斯莱特林",mbti:"ESFP",emoji:"🔥",cc:"cD",
    motto:"「我的主人是我的一切，其余皆尘埃。」",
    who:"你的忠诚燃烧得像一场火——不受控制，也不需要控制。你有一种扭曲的魅力。",
    deep:"把所有的激情全部投注在了一个扭曲的偶像上。你的爱是真实的，只是方式选错了。",
    traits:["偏执","激情","傲慢","扭曲忠诚"],compat:["伏地魔","纳西莎","卢修斯"]},
  neville:{name:"纳威·隆巴顿",en:"Neville Longbottom",house:"格兰芬多",mbti:"ISFJ",emoji:"🌿",cc:"cG",
    motto:"「不是没有恐惧，只是有比恐惧更重要的东西。」",
    who:"第一印象可能害羞、笨拙，但那是你的保护壳。你内心的温柔和勇气远超他人预期。",
    deep:"你的勇气是在等待属于它的时刻。你并不需要外界的定义来证明自己的价值。",
    traits:["成长型","温柔","内藏勇气","草木情怀"],compat:["卢娜","哈利","金妮"]},
  umbridge:{name:"多洛雷斯·乌姆里奇",en:"Dolores Umbridge",house:"斯莱特林",mbti:"ESTJ",emoji:"🐸",cc:"cD",
    motto:"「规则之上是秩序，秩序之上是我。」",
    who:"用粉色的外表包裹最锋利的刀刃。你对秩序有执着的渴望，实则是对控制权的成瘾。",
    deep:"把对规则的尊重变成了滥用。你的严苛是你内心无法愈合的伤口的投影。",
    traits:["控制欲","规则崇拜","虚伪","权力上瘾"],compat:["卢修斯","伏地魔"]},
  lockhart:{name:"吉德罗·洛哈特",en:"Gilderoy Lockhart",house:"拉文克劳",mbti:"ESFP",emoji:"💅",cc:"cR",
    motto:"「我的笑容价值连城，而我知道如何让它物尽其用。」",
    who:"你是魅力的化身。只是那一切背后几乎没什么是真实的，你恐惧失去光环。",
    deep:"所有的社交能量都指向自我展示。真实的你其实也有值得被欣赏的一面。",
    traits:["魅力","自恋","表演型"],compat:["特里劳妮"]},
  grindelwald:{name:"盖勒特·格林德沃",en:"Gellert Grindelwald",house:"斯莱特林",mbti:"INFJ",emoji:"🌑",cc:"cD",
    motto:"「为了更伟大的善，有些人注定要受苦。」",
    who:"理想主义者，只是走向了深渊。你有宏大的愿景和惊人的洞察力。",
    deep:"把直觉变成了控制他人命运的工具。对邓布利多的共鸣是你唯一真实的软肋。",
    traits:["远见","魅力","理想主义","深层创伤"],compat:["邓布利多"]},
  hagrid:{name:"鲁伯·海格",en:"Rubeus Hagrid",house:"格兰芬多",mbti:"ISFP",emoji:"🌲",cc:"cG",
    motto:"「没有什么是真正危险的，只要你懂得欣赏它。」",
    who:"善良直接从巨大的身躯里流淌出来。你对被世界误解的一切都怀有同情心。",
    deep:"不思考是否值得爱，只是爱。你的价值早就存在于那颗赤诚的内心之中。",
    traits:["纯粹善良","热爱生命","守护","无私"],compat:["哈利","罗恩","赫敏"]},
  ginny:{name:"金妮·韦斯莱",en:"Ginny Weasley",house:"格兰芬多",mbti:"ISFJ",emoji:"🐇",cc:"cG",
    motto:"「我用粉身碎骨当普攻，怎么了？」",
    who:"活泼、独立、有自己的节奏。你是哈利的开心果，但绝不是任何人的附属品。",
    deep:"情感细腻但绝不软弱。你不被爱情定义，爱情只是你丰盛生命里的一部分。",
    traits:["独立","战斗天赋","幽默","仗义"],compat:["哈利","卢娜","纳威"]},
  tomriddle:{name:"少年汤姆·里德尔",en:"Tom Riddle",house:"斯莱特林",mbti:"INTJ",emoji:"🕯️",cc:"cD",
    motto:"「我要让世界记住我的名字，即使是用恐惧。」",
    who:"完美的代名词。那层“优等生”的面具下，是极度害怕被遗忘的空洞灵魂。",
    deep:"把天才的思维用在了填补自我空洞上。被爱和被记住，其实是两件事。",
    traits:["天才","恐惧遗忘","控制欲","空洞"],compat:["伏地魔","卢修斯"]},
  mcgonagall:{name:"米勒娃·麦格",en:"Minerva McGonagall",house:"格兰芬多",mbti:"ISTJ",emoji:"🐱",cc:"cG",
    motto:"「做正确的事，不需要掌声。」",
    who:"无论风浪多大都不会动摇。规则的底线是正义，冷静但不冷漠。",
    deep:"用一生守护正确的事，情感压在职责之下。守护者也需要被守护。",
    traits:["公正","坚韧","责任感","深藏柔情"],compat:["邓布利多","赫敏","斯内普"]},
  dobby:{name:"多比",en:"Dobby",house:"赫奇帕奇",mbti:"INFP",emoji:"🧦",cc:"cH",
    motto:"「多比是自由的小精灵，多比愿意选择留在这里。」",
    who:"把全部的爱给出去，却从不要求回报。忠诚源于自由的选择。",
    deep:"服务型人格。你对“被需要”有深层渴求，你的价值不依附于任何人。",
    traits:["无私","敏感","忠诚","自由渴望"],compat:["哈利","纳威","海格"]},
  cedric:{name:"塞德里克·迪戈里",en:"Cedric Diggory",house:"赫奇帕奇",mbti:"ESFJ",emoji:"🌻",cc:"cH",
    motto:"「公正的结果，比胜利本身更重要。」",
    who:"会在比赛激烈时帮助对手。优秀而不张扬，努力本身就让你快乐。",
    deep:"公正感是天然的，你的社交能量流向真实的关怀，而非刻意的表演。",
    traits:["公正","温暖","谦逊","勇敢"],compat:["哈利","纳威","金妮"]},
  lucius:{name:"卢修斯·马尔福",en:"Lucius Malfoy",house:"斯莱特林",mbti:"ESTJ",emoji:"🐍",cc:"cS",
    motto:"「家族的荣耀，高于一切。」",
    who:"精密的权力玩家，擅长在缝隙中运作。但在算计之下，你是一个父亲。",
    deep:"把家族利益与自我价值完全绑定。荣耀不只是家族名声，家是身边的人。",
    traits:["权力感","家族执着","算计","深层父爱"],compat:["伏地魔","乌姆里奇","德拉科"]},
  barty:{name:"小巴蒂·克劳奇",en:"Barty Crouch Jr.",house:"斯莱特林",mbti:"ENTP",emoji:"🎭",cc:"cD",
    motto:"「我愿意做我主人最锋利的刀。」",
    who:"把智慧和偏执完美结合，足够骗过所有人。你选择了极端的献身之路。",
    deep:"渴望被认可的饥渴最终变成了悲剧。认可不应该用生命和灵魂去交换。",
    traits:["天才","偏执","机智","悲剧性"],compat:["伏地魔","卢修斯"]},
  dementor:{name:"摄魂怪（型）",en:"Dementor-type",house:"无归属",mbti:"INTJ",emoji:"🌫️",cc:"cN",
    motto:"「快乐只是短暂的错觉，我帮你看清真相。」",
    who:"让人感到寒意的存在。你代表的是内心最深处不愿面对的创伤记忆。",
    deep:"你对黑暗有极深的感知力。记得快乐的事，那是你最难也最重要的功课。",
    traits:["黑暗感知","孤独","深渊感","真实"],compat:["无"]},
  fred:{name:"弗雷德·韦斯莱",en:"Fred Weasley",house:"格兰芬多",mbti:"ENTP",emoji:"🧨",cc:"cG",
    motto:"「人生苦短，不如炸一个洞看看里面是什么。」",
    who:"房间里最亮的那颗星，把智慧全用在制造快乐上。反叛且勇敢。",
    deep:"你的幽默是你的礼物，也是你的武装。你可以偶尔认真地被爱护。",
    traits:["幽默","创造力","反叛","活力"],compat:["乔治","罗恩","金妮"]},
  george:{name:"乔治·韦斯莱",en:"George Weasley",house:"格兰芬多",mbti:"ENTP",emoji:"🎆",cc:"cG",
    motto:"「失去一只耳朵怎么了？我还有一只——而且更帅了。」",
    who:"会在最痛的时刻说出笑话。你有极强的韧性，懂得如何继续活下去。",
    deep:"悲伤也是一种真实。在失去灵魂伴侣后继续前行，是你最大的勇气。",
    traits:["幽默","韧性","深情","继续向前"],compat:["弗雷德","罗恩","金妮"]},
  trelawney:{name:"西比尔·特里劳妮",en:"Sybill Trelawney",house:"拉文克劳",mbti:"INFP",emoji:"🔮",cc:"cR",
    motto:"「我看见的，是你们无法理解的事物。」",
    who:"敏感脆弱，渴望被认真对待。活在自己专属的感知频率里。",
    deep:"真的有天赋，但表演欲盖住了光。真实的你比幻象更值得被爱。",
    traits:["敏感","神秘","直觉","脆弱"],compat:["卢娜","邓布利多"]},
  sortinghat:{name:"分院帽",en:"The Sorting Hat",house:"超越学院",mbti:"ENTP",emoji:"🎩",cc:"cN",
    motto:"「你的内心已经知道答案，我只是帮你说出来。」",
    who:"一针见血，最了解每个人的灵魂。知道规则，但也懂得质疑规则。",
    deep:"信息量无限。你能看见每个人的价值。你看穿了所有人，但谁来看见你？",
    traits:["洞察力","百科全书式理解","公正","智慧"],compat:["邓布利多","赫敏","卢娜"]},
  bill:{name:"比尔·韦斯莱",en:"Bill Weasley",house:"格兰芬多",mbti:"ISTP",emoji:"🗝️",cc:"cG",
    motto:"「我不必是最显眼的，我只需要在该在的地方。」",
    who:"沉默可靠，不需要聚光灯。危难关头你从不缺席。",
    deep:"技术超群，情感内敛。你从不需要向任何人证明什么。",
    traits:["沉稳","技术型","可靠","内敛"],compat:["芙蓉","哈利","海格"]},
  buckbeak:{name:"巴克比克",en:"Buckbeak",house:"无归属",mbti:"ESTJ",emoji:"🦅",cc:"cN",
    motto:"「你先向我鞠躬，我才考虑是否允许你靠近。」",
    who:"高贵、有原则。你对尊重有极高的要求，忠诚是无条件的。",
    deep:"尊严优先。这不是傲慢，是自知价值。信任建立在平等的尊重之上。",
    traits:["尊严","忠诚","原则","不妥协"],compat:["海格","哈利","西里斯"]},
  niffler:{name:"嗅嗅（型）",en:"Niffler-type",house:"赫奇帕奇",mbti:"ESFP",emoji:"💎",cc:"cH",
    motto:"「闪闪发光的东西，本来就属于我的口袋。」",
    who:"对美好事物有无法抑制的渴望。好奇、活跃，活在闪闪发光的瞬间。",
    deep:"完全跟着感知走，无所顾虑。你的破坏力和你的可爱同等惊人。",
    traits:["贪玩","好奇","感知力强","迷人"],compat:["纽特","海格","卢娜"]}
};

// --- 程序逻辑 ---
let cur=0, scores={}, sel=null;

function init(){ scores={}; Object.keys(C).forEach(k=>scores[k]=0); }

function start(){ 
  cur=0; sel=null; init(); 
  show('sq'); 
  renderQ(); 
}

function renderQ(){
  const q=Q[cur]; 
  sel=null;
  document.getElementById('qn').textContent=`第 ${ROM[cur]} 题`;
  document.getElementById('qt').textContent=q.t;
  
  const pct=Math.round(cur/Q.length*100);
  document.getElementById('pl').textContent=`进度 ${cur+1} / ${Q.length}`;
  document.getElementById('pp').textContent=pct+'%';
  document.getElementById('pf').style.width=pct+'%';
  
  const bn=document.getElementById('bn');
  bn.classList.remove('vis');
  bn.textContent=cur===Q.length-1?'揭晓命运 →':'继续前进 →';
  
  const oe=document.getElementById('qo');
  oe.innerHTML='';
  q.o.forEach((o,i)=>{
    const d=document.createElement('div');
    d.className='opt';
    d.textContent=o.t;
    d.onclick=()=>pick(i);
    oe.appendChild(d);
  });
}

function pick(i){
  sel=i;
  document.querySelectorAll('.opt').forEach((e,j)=>e.classList.toggle('sel',j===i));
  document.getElementById('bn').classList.add('vis');
}

function nxt(){
  if(sel===null) return;
  const o=Q[cur].o[sel];
  for(const[k,v] of Object.entries(o.s)){
    if(scores[k]!==undefined) scores[k]+=v;
  }
  if(cur<Q.length-1){
    cur++;
    renderQ();
    window.scrollTo({top: 0, behavior: 'smooth'});
  } else {
    show('sl');
    setTimeout(showRes, 2500);
  }
}

function showRes(){
  const sorted = Object.entries(scores).sort((a,b)=>b[1]-a[1]);
  const topScore = sorted[0][1];
  // 优化：处理并列得分情况，随机选一个
  const candidates = sorted.filter(item => item[1] === topScore);
  const top = candidates[Math.floor(Math.random() * candidates.length)][0];
  const c = C[top];
  
  document.getElementById('rc').innerHTML=`
    <div class="rh ${c.cc}">
      <div class="badge">${c.emoji}</div>
      <div class="rname">${c.name}</div>
      <div class="rtag">${c.house} · ${c.en}</div>
      <div class="rmotto">${c.motto}</div>
    </div>
    <div class="rs"><div class="rstl">谁是 ${c.name}</div><p>${c.who}</p></div>
    <div class="rs"><div class="rstl">深度灵魂印记</div><p>${c.deep}</p></div>
    <div class="rs"><div class="rstl">核心特质</div><div class="tg">${c.traits.map(t=>`<div class="tc">${t}</div>`).join('')}</div></div>
    <div class="rs"><div class="rstl">灵魂共鸣</div><div class="cr">${c.compat.map(t=>`<span class="cc" style="padding:4px 12px; border:1px solid rgba(201,168,76,0.3); border-radius:20px; font-size:0.8rem; background:rgba(201,168,76,0.05)">${t}</span>`).join('')}</div></div>`;
  
  show('sr');
  window.scrollTo({top: 0, behavior: 'smooth'});
}

function show(id){
  document.querySelectorAll('.screen').forEach(s=>s.classList.remove('on'));
  document.getElementById(id).classList.add('on');
}

function restart(){
  show('si');
  window.scrollTo({top: 0, behavior: 'smooth'});
}
</script>
</body>
</html>
