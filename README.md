# Songless
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover, user-scalable=no">
<meta name="theme-color" content="#07090f">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="apple-mobile-web-app-title" content="Songless">
<title>Songless</title>
<style>
:root{
  --bg:#07090f;--panel:#0f1420;--panel2:#151b2b;--border:#1f283c;
  --text:#eaeef7;--mute:#8590a8;--accent:#5b8def;--accent2:#7aa5ff;
  --good:#38d39f;--bad:#ff6b7a;--warn:#ffb454;
  --ease:cubic-bezier(.22,.8,.24,1);
  --sat:env(safe-area-inset-top,0px);--sab:env(safe-area-inset-bottom,0px);
}
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
html,body{margin:0;background:var(--bg)}
body{color:var(--text);font-family:Inter,ui-sans-serif,system-ui,-apple-system,"Segoe UI",Roboto,Helvetica,Arial,sans-serif;font-variant-numeric:tabular-nums;
  -webkit-font-smoothing:antialiased;overscroll-behavior:none}
button,input{font:inherit;color:inherit}
button{cursor:pointer;border:0;background:none;transition:transform .18s var(--ease),background .2s,opacity .2s,border-color .2s}
button:active:not(:disabled){transform:scale(.96)}
button:disabled{opacity:.4;cursor:not-allowed}
svg{display:block}

.app{position:relative;max-width:520px;min-height:100dvh;margin:0 auto;background:radial-gradient(900px 420px at 50% -80px,#15203a 0%,transparent 70%),var(--bg);
  border-left:1px solid #10152200;border-right:1px solid #10152200;display:flex;flex-direction:column}
@media(min-width:560px){.app{border-left-color:var(--border);border-right-color:var(--border);box-shadow:0 0 80px -30px #000}}

/* top bar */
.bar{position:sticky;top:0;z-index:30;display:flex;align-items:center;justify-content:space-between;gap:10px;padding:calc(var(--sat) + 12px) 16px 12px;
  background:rgba(7,9,15,.78);backdrop-filter:saturate(1.4) blur(16px);-webkit-backdrop-filter:saturate(1.4) blur(16px);border-bottom:1px solid rgba(31,40,60,.7)}
.logo{display:flex;align-items:center;gap:10px;font-weight:750;font-size:19px;letter-spacing:-.02em}
.logo svg{width:28px;height:28px}
.right{display:flex;align-items:center;gap:8px}
.chip{display:flex;flex-direction:column;align-items:flex-end;line-height:1.1;background:var(--panel);border:1px solid var(--border);border-radius:10px;padding:5px 10px;min-width:62px}
.chip small{font-size:9.5px;letter-spacing:.09em;text-transform:uppercase;color:var(--mute)}
.chip b{font-size:14px;font-weight:650}
.iconbtn{width:38px;height:38px;border-radius:10px;background:var(--panel);border:1px solid var(--border);display:grid;place-items:center}
.iconbtn:hover{background:var(--panel2)}
.iconbtn svg{width:18px;height:18px;stroke:var(--text);fill:none;stroke-width:2;stroke-linecap:round;stroke-linejoin:round}

.banner{display:flex;align-items:center;justify-content:space-between;gap:10px;margin:12px 16px 0;padding:10px 12px;border-radius:12px;background:#231b0f;border:1px solid #4a3a22;color:#f1d3a3;font-size:12.5px;line-height:1.4;animation:rise .5s var(--ease) both}
.banner[hidden]{display:none}
.banner button{flex:none;padding:6px 12px;border-radius:8px;background:#3a2c15;color:#ffd596;font-weight:600;font-size:12.5px}

.content{flex:1;padding:18px 16px calc(150px + var(--sab))}
@keyframes rise{from{opacity:0;transform:translateY(12px)}to{opacity:1;transform:none}}
.content>*{animation:rise .6s var(--ease) both}
.content>*:nth-child(2){animation-delay:.05s}.content>*:nth-child(3){animation-delay:.1s}

/* hero */
.hero{text-align:center;padding:6px 0 18px}
.round{display:inline-block;font-size:11px;letter-spacing:.12em;text-transform:uppercase;color:var(--accent2);background:rgba(91,141,239,.12);border:1px solid rgba(91,141,239,.25);padding:4px 10px;border-radius:99px}
.num{font-size:64px;font-weight:780;letter-spacing:-.035em;line-height:1.05;margin-top:10px;transition:color .3s}
.num.hit{color:var(--bad)}
.lbl{font-size:11px;letter-spacing:.14em;text-transform:uppercase;color:var(--mute);margin-top:2px}
.meter{height:6px;border-radius:99px;background:#141a2a;margin:16px auto 0;max-width:320px;overflow:hidden}
.meter i{display:block;height:100%;width:100%;border-radius:inherit;background:linear-gradient(90deg,var(--accent),#8ab4ff);transition:width .7s var(--ease)}

/* panels */
.panel{background:linear-gradient(180deg,var(--panel),#0c111b);border:1px solid var(--border);border-radius:20px;padding:18px;box-shadow:0 14px 34px -22px #000}
.wave{position:relative;height:140px;margin-top:34px;touch-action:none;outline:none;border-radius:12px;cursor:ew-resize;user-select:none;-webkit-user-select:none}
.wave:focus-visible{box-shadow:0 0 0 2px var(--accent)}
.wave canvas{position:absolute;inset:0;width:100%;height:100%}
.tip{position:absolute;top:-34px;left:0;transform:translateX(-50%);padding:5px 10px;border-radius:8px;font-size:12.5px;font-weight:650;white-space:nowrap;background:var(--panel2);border:1px solid var(--border);pointer-events:none;will-change:left;transition:color .25s,border-color .25s}
.tip::after{content:"";position:absolute;left:50%;bottom:-5px;width:8px;height:8px;background:inherit;border-right:1px solid var(--border);border-bottom:1px solid var(--border);transform:translateX(-50%) rotate(45deg)}
.tip.cost{color:var(--warn);border-color:#4a3a22}.tip.free{color:var(--good);border-color:#1f4a3b}
.axis{position:relative;height:18px;margin-top:6px;font-size:11px;color:var(--mute)}
.axis span{position:absolute;transform:translateX(-50%)}.axis span:first-child{transform:none}.axis span:last-child{transform:translateX(-100%)}
.readout{display:grid;grid-template-columns:repeat(3,1fr);gap:8px;margin-top:12px}
.ro{background:#0a0f19;border:1px solid var(--border);border-radius:12px;padding:10px 12px}
.ro span{display:block;font-size:10px;letter-spacing:.09em;text-transform:uppercase;color:var(--mute);margin-bottom:2px}
.ro b{font-size:17px;font-weight:650}.ro b.neg{color:var(--warn)}.ro b.pos{color:var(--good)}

.fine{display:grid;grid-template-columns:repeat(4,1fr);gap:8px;margin-top:10px}
.fine button{height:38px;border-radius:10px;background:var(--panel2);border:1px solid var(--border);font-size:13px;font-weight:600;touch-action:manipulation;user-select:none;-webkit-user-select:none}
.fine button:hover{background:#1c2438}
.statusrow{display:flex;align-items:center;justify-content:space-between;gap:10px;margin:14px 2px 0;font-size:13px;color:var(--mute);min-height:32px}
.link{color:var(--text);background:var(--panel);border:1px solid var(--border);border-radius:9px;padding:6px 12px;font-size:12.5px;font-weight:600;flex:none}
.link:hover{background:var(--panel2)}
.link.primary{background:var(--accent);border-color:var(--accent);color:#fff}

.guesses{display:grid;gap:8px;margin-top:14px}
.g{display:flex;justify-content:space-between;gap:10px;align-items:center;background:#170f18;border:1px solid #35202c;border-radius:12px;padding:11px 14px;font-size:14px;animation:slide .45s var(--ease) both}
.g span:first-child{overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.g span:last-child{color:var(--bad);font-weight:650;white-space:nowrap}
@keyframes slide{from{opacity:0;transform:translateX(-14px)}to{opacity:1;transform:none}}

/* dock */
.dock{position:fixed;bottom:0;left:50%;transform:translateX(-50%);width:100%;max-width:520px;z-index:40;padding:12px 14px calc(12px + var(--sab));
  background:rgba(7,9,15,.84);backdrop-filter:saturate(1.4) blur(18px);-webkit-backdrop-filter:saturate(1.4) blur(18px);border-top:1px solid rgba(31,40,60,.8)}
.dockrow{display:flex;gap:12px;align-items:center}
.play{position:relative;width:56px;height:56px;border-radius:50%;background:var(--accent);display:grid;place-items:center;flex:none;box-shadow:0 10px 24px -8px rgba(91,141,239,.85)}
.play:hover:not(:disabled){background:var(--accent2);transform:scale(1.05)}
.play svg{width:22px;height:22px;fill:#fff}
.play .pause,.play .spin{display:none}
.play.on .pause{display:block}.play.on .playi{display:none}
.play.on::after{content:"";position:absolute;inset:-6px;border-radius:50%;border:2px solid var(--accent);animation:ring 1.4s ease-out infinite}
.play.load .playi{display:none}.play.load .spin{display:block;animation:spin .8s linear infinite}
.play.load{opacity:.8}
@keyframes ring{from{opacity:.7;transform:scale(.92)}to{opacity:0;transform:scale(1.25)}}
@keyframes spin{to{transform:rotate(360deg)}}
.field{position:relative;flex:1}
.field svg{position:absolute;left:14px;top:50%;width:17px;height:17px;transform:translateY(-50%);stroke:var(--mute);fill:none;stroke-width:2;stroke-linecap:round}
.field input{width:100%;height:46px;background:var(--panel);border:1px solid var(--border);border-radius:99px;padding:0 16px 0 40px;font-size:15px;outline:none;transition:border-color .2s,box-shadow .2s}
.field input:focus{border-color:var(--accent);box-shadow:0 0 0 3px rgba(91,141,239,.2)}
.field input:disabled{opacity:.5}
.list{position:absolute;left:14px;right:14px;bottom:calc(100% + 8px);background:var(--panel2);border:1px solid var(--border);border-radius:16px;max-height:300px;overflow:auto;
  opacity:0;visibility:hidden;transform:translateY(8px);transition:opacity .2s,transform .25s var(--ease),visibility .2s;box-shadow:0 -18px 40px -16px #000}
.list.show{opacity:1;visibility:visible;transform:none}
.list div{padding:12px 16px;cursor:pointer;font-size:14px;border-bottom:1px solid var(--border);transition:background .15s}
.list div:last-child{border:0}.list div:hover,.list div:active{background:#1d2540}
.list small{color:var(--mute)}

/* sheets */
.backdrop{position:fixed;inset:0;background:rgba(2,4,8,.6);backdrop-filter:blur(4px);-webkit-backdrop-filter:blur(4px);opacity:0;visibility:hidden;transition:opacity .3s,visibility .3s;z-index:60}
.backdrop.show{opacity:1;visibility:visible}
.sheet{position:fixed;bottom:0;left:50%;width:100%;max-width:520px;max-height:88dvh;transform:translate(-50%,105%);transition:transform .5s var(--ease);z-index:70;
  background:var(--panel);border:1px solid var(--border);border-bottom:0;border-radius:26px 26px 0 0;display:flex;flex-direction:column;padding-bottom:var(--sab)}
.sheet.show{transform:translate(-50%,0)}
.grab{width:42px;height:4px;border-radius:9px;background:#2a3550;margin:10px auto 6px;flex:none}
.sheethead{display:flex;align-items:center;justify-content:space-between;padding:8px 20px 12px;flex:none}
.sheethead h2{margin:0;font-size:18px;font-weight:700;letter-spacing:-.01em}
.sheethead small{color:var(--mute);font-weight:500;font-size:13px;margin-left:6px}
.sheetbody{padding:0 20px 20px;overflow:auto}
.tools{display:flex;gap:8px;margin-bottom:10px}
.tools input{flex:1;height:40px;background:#0a0f19;border:1px solid var(--border);border-radius:11px;padding:0 12px;outline:none;font-size:14px}
.tools input:focus{border-color:var(--accent)}
.item{display:flex;justify-content:space-between;align-items:center;gap:12px;padding:11px 2px;border-bottom:1px solid #182034;font-size:14.5px;cursor:pointer}
.sw{appearance:none;-webkit-appearance:none;width:42px;height:25px;border-radius:99px;background:#243049;position:relative;transition:background .25s;flex:none;cursor:pointer;margin:0}
.sw::after{content:"";position:absolute;top:3px;left:3px;width:19px;height:19px;border-radius:50%;background:#fff;transition:transform .3s var(--ease)}
.sw:checked{background:var(--accent)}.sw:checked::after{transform:translateX(17px)}
.note{font-size:12px;color:var(--mute);line-height:1.5;margin-top:12px}
.artlist{max-height:46dvh;overflow:auto}

.reveal{display:flex;gap:16px;align-items:center;margin-bottom:16px}
.cover{width:96px;height:96px;border-radius:14px;flex:none;background:linear-gradient(135deg,#243a6b,#14203a);display:grid;place-items:center;overflow:hidden;box-shadow:0 14px 28px -14px #000}
.cover img{width:100%;height:100%;object-fit:cover}
.cover svg{width:40px;height:40px;opacity:.7}
.reveal h3{margin:0 0 4px;font-size:13px;font-weight:700;letter-spacing:.08em;text-transform:uppercase}
.reveal h3.win{color:var(--good)}.reveal h3.lose{color:var(--bad)}
.reveal .t{font-size:20px;font-weight:720;letter-spacing:-.015em;line-height:1.2}
.reveal .m{font-size:13px;color:var(--mute);margin-top:3px}
.tri{display:grid;grid-template-columns:repeat(3,1fr);gap:8px;margin-bottom:16px}
.btns{display:flex;gap:10px}
.btns button{flex:1;height:48px;border-radius:14px;font-weight:650;font-size:15px;background:var(--panel2);border:1px solid var(--border)}
.btns button.primary{background:var(--accent);border-color:var(--accent);color:#fff}

/* splash */
.splash{position:fixed;inset:0;z-index:100;background:var(--bg);display:grid;place-items:center;transition:opacity .5s,visibility .5s;animation:splashout .4s ease 1.6s forwards}
@keyframes splashout{to{opacity:0;visibility:hidden}}
.nojs{position:relative;z-index:50;margin:16px;padding:14px;border-radius:12px;background:#231b0f;border:1px solid #4a3a22;color:#f1d3a3;font-size:14px;line-height:1.5}
.splash.hide{opacity:0;visibility:hidden}
.splash svg{width:72px;height:72px;animation:pulse 1.2s ease-in-out infinite}
@keyframes pulse{50%{transform:scale(1.12);opacity:.7}}
@media(max-width:400px){.num{font-size:52px}.chip{min-width:54px;padding:5px 8px}}
@media (prefers-reduced-motion:reduce){*{animation-duration:.01ms!important;transition-duration:.01ms!important}}
</style>
</head>
<body>
<div class="splash" id="splash"><svg viewBox="0 0 32 32"><use href="#mark"/></svg></div>

<svg width="0" height="0" style="position:absolute"><defs>
  <linearGradient id="lg" x1="0" y1="0" x2="1" y2="1"><stop offset="0" stop-color="#8ab4ff"/><stop offset="1" stop-color="#4a7be0"/></linearGradient>
  <g id="mark"><rect x="3" y="12" width="4" height="8" rx="2" fill="url(#lg)"/><rect x="9" y="7" width="4" height="18" rx="2" fill="url(#lg)"/><rect x="15" y="3" width="4" height="26" rx="2" fill="url(#lg)"/><rect x="21" y="9" width="4" height="14" rx="2" fill="url(#lg)"/><rect x="27" y="13" width="3" height="6" rx="1.5" fill="url(#lg)"/></g>
</defs></svg>

<noscript><div class="nojs">Songless needs JavaScript to run. This preview (such as the Files app) can't run it. Open the app's web link in Safari instead.</div></noscript>
<div class="app">
  <header class="bar">
    <div class="logo"><svg viewBox="0 0 32 32"><use href="#mark"/></svg>Songless</div>
    <div class="right">
      <div class="chip"><small>Total</small><b id="total">0</b></div>
      <div class="chip"><small>Streak</small><b id="streak">0</b></div>
      <button class="iconbtn" id="artistBtn" aria-label="Choose artists"><svg viewBox="0 0 24 24"><path d="M4 6h10M18 6h2M4 12h4M12 12h8M4 18h12M20 18h0"/><circle cx="16" cy="6" r="2"/><circle cx="10" cy="12" r="2"/><circle cx="18" cy="18" r="2"/></svg></button>
    </div>
  </header>

  <div class="banner" id="banner" hidden>
    <span>Apple's music service isn't reachable from here, so you're playing built-in demo tracks.</span>
    <button id="retryOnline">Retry</button>
  </div>

  <main class="content">
    <section class="hero">
      <span class="round" id="round">Round 1</span>
      <div class="num" id="pts">10,000</div>
      <div class="lbl">Points available</div>
      <div class="meter"><i id="meter"></i></div>
    </section>

    <section class="panel">
      <div class="wave" id="wave" tabindex="0" role="slider" aria-label="Listen length" aria-valuemin="0.01" aria-valuemax="15" aria-valuenow="3">
        <canvas id="cv"></canvas><div class="tip cost" id="tip">0s</div>
      </div>
      <div class="axis" id="axis"></div>
      <div class="readout">
        <div class="ro"><span>Length</span><b id="roLen">3.00s</b></div>
        <div class="ro"><span>Play cost</span><b id="roCost" class="neg">0</b></div>
        <div class="ro"><span>Points after</span><b id="roAfter">10,000</b></div>
      </div>
      <div class="fine" id="fine">
        <button data-d="-0.1">&minus;0.1</button><button data-d="-0.01">&minus;0.01</button><button data-d="0.01">+0.01</button><button data-d="0.1">+0.1</button>
      </div>
    </section>

    <div class="statusrow"><span id="status">Loading</span><button class="link" id="giveup" disabled>Give up</button><button class="link primary" id="nextBtn" style="display:none">Next song</button></div>
    <div class="guesses" id="guesses"></div>
  </main>

  <footer class="dock">
    <div class="list" id="list"></div>
    <div class="dockrow">
      <button class="play load" id="play" aria-label="Play" disabled>
        <svg class="playi" viewBox="0 0 24 24"><path d="M8 5.5v13a1 1 0 0 0 1.5.86l10.5-6.5a1 1 0 0 0 0-1.72L9.5 4.64A1 1 0 0 0 8 5.5z"/></svg>
        <svg class="pause" viewBox="0 0 24 24"><rect x="6" y="5" width="4.5" height="14" rx="1.2"/><rect x="13.5" y="5" width="4.5" height="14" rx="1.2"/></svg>
        <svg class="spin" viewBox="0 0 24 24" fill="none" stroke="#fff" stroke-width="3" stroke-linecap="round"><path d="M12 3a9 9 0 1 0 9 9" /></svg>
      </button>
      <div class="field">
        <svg viewBox="0 0 24 24"><circle cx="11" cy="11" r="7"/><path d="M20 20l-3.5-3.5"/></svg>
        <input id="search" placeholder="Guess the song" autocomplete="off" autocapitalize="off" spellcheck="false" disabled>
      </div>
    </div>
  </footer>
</div>

<div class="backdrop" id="bd"></div>

<aside class="sheet" id="artSheet" aria-label="Artists">
  <div class="grab"></div>
  <div class="sheethead"><h2>Artists<small id="count"></small></h2><button class="link" id="artClose">Done</button></div>
  <div class="sheetbody">
    <div class="tools"><input id="afilter" placeholder="Filter artists"><button class="link" id="selAll">All</button><button class="link" id="selNone">None</button></div>
    <div class="artlist" id="artists"></div>
    <div class="note">Songs come from each artist's studio albums. Live albums, compilations, remixes and singles are filtered out. Changes apply to the next song.</div>
  </div>
</aside>

<aside class="sheet" id="resSheet" aria-label="Result">
  <div class="grab"></div>
  <div class="sheetbody" id="resBody" style="padding-top:14px"></div>
</aside>

<script>
/* ============ CONFIG ============ */
const START=10000, COST_PER_SEC=500, WRONG_PENALTY=500, LEN=15, FULL=30, N=120, MIN_SEL=0.01;
const ARTISTS=["Iron Maiden","Phish","Grateful Dead","Pearl Jam","Descendents","Nirvana","Ween","Primus","Queensrÿche","Jane's Addiction","Alice In Chains","The Police","Pantera","Soundgarden","Animals as Leaders","Ghost","Queen","Mastodon","Carcass","System of a Down","Cynic","Incubus","Mr. Bungle","Tool","Led Zeppelin","Kendrick Lamar","Michael Jackson","Ludwig van Beethoven","The Sword","Green Day","AC/DC","Dream Theater","Megadeth","NOFX","The Blues Brothers","311","2Pac","Beethoven's Wig","Elton John","Run-D.M.C.","Slipknot","Widespread Panic","Bob Marley","Faith No More","George Winston","King Crimson","The Lumineers","Billy Joel","Blues Traveler","Buck 65","The Kills","Korn","Linkin Park","Los Lobos","Ozzy Osbourne","They Might Be Giants","Radiohead","Van Halen","Aerosmith","Black Sabbath","blink-182","Electric Light Orchestra","Gov't Mule","Obituary","Pixies","Prince","Rolling Stones","Scott Joplin","Van Cliburn","XTC","Arctic Monkeys","Audioslave","Coldplay","Dave Matthews Band","The Doors","Guns N' Roses","Ice Cube","Maroon 5","Metallica","Mötley Crüe","Rammstein","Red Hot Chili Peppers","Silverchair","Slayer","Spin Doctors","U2","Vince Guaraldi Trio","Vivaldi","Weezer","Andrew Lloyd Webber","The Beach Boys","Bon Jovi","Bruno Mars","Creedence Clearwater Revival","Deep Purple","Disturbed","Dropkick Murphys","Fishbone","Hall & Oates","Infectious Grooves","Jimi Hendrix","Lady Gaga","Little Blue Crunchy Things","Madonna","Michael Bublé","NoMeansNo","Norah Jones","Peter Gabriel","Pink Floyd","Public Enemy","Rage Against The Machine","Rush","Sam & Dave","Survivor","Umphrey's McGee","Whitney Houston","The Who","Yes","a-ha","Alanis Morissette","Anthrax","Asia","B.B. King","Beastie Boys","The Beatles","The Bee Gees","Blind Melon","Chicago","The Clash","Cowboy Mouth","The Cult","D.R.I.","David Bowie","Def Leppard","Dio","Dr. Dre","Eminem","The Flaming Lips","Johann Sebastian Bach","Katy Perry","Kenny Garrett","Live","moe.","Of Monsters and Men","N.E.R.D","Poison","The Presidents of the United States of America","The Rat Pack","Stone Temple Pilots","The Strokes","Temple Of The Dog","Tom Petty","UFO","!!!","2 Chainz","ALL","The Allman Brothers Band","Arcade Fire","Arrested Development","Bad Brains","Ben Harper","The Black Keys","Bobby Weir","Boston","Butthole Surfers","Celine Dion","Celtic Frost","Circus of Power","Collective Soul","Coolio","Cradle of Filth","The Cranberries","Cream","Cro-Mags","The Cure","Danzig","The Dave Brubeck Quartet","Depeche Mode","Dimmu Borgir","Dorothy Dandridge","Earth, Wind & Fire","The English Beat","Evanescence","Fear Factory","Foo Fighters","Frank Black","George Frideric Handel","Goo Goo Dolls","Gorillaz","Huey Lewis & The News","Jack Johnson","James Booker","Jay-Z","Jerry Cantrell","John Coltrane","Judas Priest","Junior Senior","The Killers","Mariah Carey","Men at Work","Merle Haggard","Miles Davis","Nickelback","No Doubt","Oasis","The Offspring","Olivia Dean","Panjabi MC","Paul Simon","Robert Randolph & The Family Band","Santana","Sidney Foster","Sonny Rollins","Stan Getz","Stevie Ray Vaughan & Double Trouble","Sublime","Tame Impala","Tears for Fears","Teddybears","The Temptations","Tricky","The Urge","Valery Lloyd-Watts","Warrant","The White Stripes","White Zombie","Whitesnake","Winger","Wolfgang Amadeus Mozart","Wu-Tang Clan","Zydeco Force","ZZ Top"].sort((a,b)=>a.localeCompare(b));

const BAD_ALBUM=/\b(live|greatest hits|best of|the best|collection|anthology|compilation|essentials?|unplugged|remix(es|ed)?|karaoke|tribute|demos?|sessions?|box set|bootleg|in concert|singles|hits|rarities|b-sides|soundtrack|covers|reissue|archive|vault)\b|- single$/i;
const BAD_TRACK=/\b(live|demo|remix|karaoke|instrumental|skit|interlude|commentary|radio edit)\b/i;
const DEMO_TITLES=["Neon Skyline","Paper Moons","Static Bloom","Glass Harbor","Velvet Circuit","Copper Rain"];
const DEMO_DECOYS=["Midnight Static","Harbor Lights","Silver Tide","Faded Signal","Northern Wire","Quiet Engine"];

/* ============ HELPERS ============ */
const $=id=>document.getElementById(id);
const esc=s=>String(s).replace(/[&<>"]/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;"}[c]));
const sleep=ms=>new Promise(r=>setTimeout(r,ms));
const strip=s=>s.normalize("NFD").replace(/[\u0300-\u036f]/g,"").toLowerCase();
const nrm=s=>strip(s).replace(/\(.*?\)|\[.*?\]/g,"").replace(/\s[-–].*$/,"").replace(/&/g,"and").replace(/[^a-z0-9]+/g," ").trim();
const nrmA=s=>strip(s).replace(/&/g,"and").replace(/[^a-z0-9]+/g,"");
const ls={get(k,d){try{const v=localStorage.getItem(k);return v==null?d:JSON.parse(v)}catch(e){return d}},set(k,v){try{localStorage.setItem(k,JSON.stringify(v))}catch(e){}}};
const rand=a=>a[Math.floor(Math.random()*a.length)];
const fmt=n=>Math.round(n).toLocaleString("en-US");
const clamp=(v,a,b)=>Math.max(a,Math.min(b,v));
function animateNum(el,to,ms=600){
  const from=+(el.dataset.v??to);el.dataset.v=to;const t0=performance.now();
  (function step(now){const p=clamp((now-t0)/ms,0,1),e=1-Math.pow(1-p,3);el.textContent=fmt(from+(to-from)*e);if(p<1)requestAnimationFrame(step)})(t0);
}
function mulberry(seed){let s=(seed>>>0)||1;return()=>{s|=0;s=s+0x6D2B79F5|0;let t=Math.imul(s^s>>>15,1|s);t=t+Math.imul(t^t>>>7,61|t)^t;return((t^t>>>14)>>>0)/4294967296}}

/* ============ API (throttled; Apple allows ~20 req/min) ============ */
class NetError extends Error{constructor(){super("offline")}}
let chain=Promise.resolve(),lastCall=0;
async function doFetch(url){
  for(let i=0;i<3;i++){
    const w=Math.max(0,lastCall+900-Date.now());if(w)await sleep(w);lastCall=Date.now();
    const ac=new AbortController(),to=setTimeout(()=>ac.abort(),9000);let r;
    try{r=await fetch(url,{signal:ac.signal})}catch(e){clearTimeout(to);throw new NetError()}
    clearTimeout(to);
    if(r.ok)return r.json();
    if(r.status===403||r.status===429||r.status>=500){await sleep(2500*(i+1));continue}
    throw new Error("Request failed ("+r.status+")");
  }
  throw new Error("Apple's music service is busy. Wait a minute and try again.");
}
const api=url=>{const p=chain.then(()=>doFetch(url));chain=p.catch(()=>{});return p};

/* ============ CATALOG ============ */
const cache=ls.get("sl3_cache",{artists:{},albums:{}});
const songsMem={};const saveCache=()=>ls.set("sl3_cache",cache);
async function resolveArtist(name){
  if(cache.artists[name]!==undefined)return cache.artists[name];
  const term=name.replace(/’/g,"'");
  const j=await api(`https://itunes.apple.com/search?media=music&entity=musicArtist&limit=8&term=${encodeURIComponent(term)}`);
  const want=nrmA(term),hit=j.results.find(r=>nrmA(r.artistName)===want);
  cache.artists[name]=hit?hit.artistId:null;saveCache();return cache.artists[name];
}
async function getAlbums(id){
  if(cache.albums[id])return cache.albums[id];
  const j=await api(`https://itunes.apple.com/lookup?id=${id}&entity=album&limit=200`);
  const seen=new Set(),out=[];
  j.results.filter(r=>r.wrapperType==="collection"&&r.collectionType==="Album"&&!BAD_ALBUM.test(r.collectionName)).forEach(r=>{
    const k=nrm(r.collectionName);if(seen.has(k))return;seen.add(k);out.push({id:r.collectionId,name:r.collectionName});
  });
  cache.albums[id]=out;saveCache();return out;
}
async function getSongs(al){
  if(songsMem[al.id])return songsMem[al.id];
  const j=await api(`https://itunes.apple.com/lookup?id=${al.id}&entity=song&limit=200`);
  const seen=new Set(),out=[];
  j.results.filter(r=>r.wrapperType==="track"&&r.kind==="song"&&r.previewUrl&&!BAD_TRACK.test(r.trackName)).forEach(r=>{
    const k=nrm(r.trackName);if(seen.has(k))return;seen.add(k);
    out.push({id:r.trackId,title:r.trackName,artist:r.artistName,album:al.name,art:(r.artworkUrl100||"").replace("100x100","300x300"),preview:r.previewUrl});
  });
  songsMem[al.id]=out;return out;
}
const played=new Set();
async function pickSong(){
  const names=selected();
  if(!names.length)throw new Error("Select at least one artist.");
  const bad=new Set();
  for(let i=0;i<25;i++){
    const pool=names.filter(n=>!bad.has(n));if(!pool.length)break;
    const name=rand(pool);setStatus("Finding a song");
    const id=await resolveArtist(name);if(!id){bad.add(name);continue}
    const albums=(await getAlbums(id)).slice();
    while(albums.length){
      const al=albums.splice(Math.floor(Math.random()*albums.length),1)[0];
      const songs=(await getSongs(al)).filter(s=>!played.has(s.id));
      if(songs.length)return rand(songs);
    }
    bad.add(name);
  }
  throw new Error("Couldn't find a playable song. Try selecting more artists.");
}

/* ============ AUDIO / WAVEFORM DATA ============ */
function normalizePeaks(raw){
  const mx=Math.max(...raw)||1;let n=raw.map(v=>Math.pow(v/mx,.75));
  n=n.map((v,i)=>(v*2+(n[i-1]??v)+(n[i+1]??v))/4);return n.map(v=>clamp(v,.05,1));
}
function synthPeaks(seed){
  const r=mulberry(seed),p1=r()*6,p2=r()*6,out=[];
  for(let i=0;i<N;i++){const x=i/N;out.push(clamp(.45+.22*Math.sin(x*18+p1)+.15*Math.sin(x*47+p2)+(r()-.5)*.3,.12,1))}
  return out;
}
async function loadAudio(song){
  try{
    const r=await fetch(song.preview);if(!r.ok)throw 0;
    const buf=await r.arrayBuffer();
    const url=URL.createObjectURL(new Blob([buf.slice(0)],{type:"audio/mp4"}));
    const Ctx=window.AudioContext||window.webkitAudioContext,ctx=new Ctx();
    const ab=await ctx.decodeAudioData(buf);ctx.close&&ctx.close();
    const d=ab.getChannelData(0),per=Math.floor(ab.sampleRate*LEN/N),raw=[];
    for(let i=0;i<N;i++){let sum=0,c=0;const a=i*per,b=Math.min(d.length,a+per);for(let j=a;j<b;j+=4){sum+=d[j]*d[j];c++}raw.push(c?Math.sqrt(sum/c):0)}
    return{url,peaks:normalizePeaks(raw)};
  }catch(e){return{url:song.preview,peaks:synthPeaks(song.id)}}
}
function demoAudio(i){
  const sr=22050,n=sr*FULL,mix=new Float32Array(n),rnd=mulberry(i*7919+13);
  const step=[.25,.3,.2,.35,.28,.22][i%6],root=[220,196,247,262,175,233][i%6],scale=[0,2,4,7,9,12];
  for(let t0=0;t0<FULL;t0+=step){
    const dyn=(.3+.7*Math.abs(Math.sin(t0/FULL*Math.PI*(1.5+i%3))))*(rnd()>.15?1:.35);
    const f=root*Math.pow(2,scale[Math.floor(rnd()*scale.length)]/12);
    const a=Math.floor(t0*sr),b=Math.min(n,Math.floor((t0+step*1.7)*sr));
    for(let s=a;s<b;s++){const t=(s-a)/sr,env=Math.exp(-t*5)*Math.min(1,t*200);
      mix[s]+=(Math.sin(6.2832*f*t)+.4*Math.sin(12.566*f*t)+.2*Math.sin(18.85*f*t))*env*dyn*.3}
  }
  const per=Math.floor(sr*LEN/N),raw=[];
  for(let k=0;k<N;k++){let sum=0;for(let j=k*per;j<(k+1)*per;j++)sum+=mix[j]*mix[j];raw.push(Math.sqrt(sum/per))}
  const wav=new DataView(new ArrayBuffer(44+n*2));
  const w=(o,s)=>{for(let q=0;q<s.length;q++)wav.setUint8(o+q,s.charCodeAt(q))};
  w(0,"RIFF");wav.setUint32(4,36+n*2,true);w(8,"WAVEfmt ");wav.setUint32(16,16,true);wav.setUint16(20,1,true);wav.setUint16(22,1,true);
  wav.setUint32(24,sr,true);wav.setUint32(28,sr*2,true);wav.setUint16(32,2,true);wav.setUint16(34,16,true);w(36,"data");wav.setUint32(40,n*2,true);
  for(let s=0;s<n;s++)wav.setInt16(44+s*2,clamp(mix[s],-1,1)*32767,true);
  return{url:URL.createObjectURL(new Blob([wav],{type:"audio/wav"})),peaks:normalizePeaks(raw)};
}

/* ============ STATE ============ */
const audio=new Audio();audio.preload="auto";
let target=null,points=START,heard=0,over=false,ready=false,peaks=null,skel=synthPeaks(7),blobUrl=null,demo=false,demoIdx=0,round=0;
let sel=3,dispSel=3,playing=false,playLimit=0,t0=performance.now();
let total=ls.get("sl3_total",0),streak=ls.get("sl3_streak",0),best=ls.get("sl3_best",0);
const setStatus=t=>$("status").textContent=t;
function renderStats(){$("total").textContent=fmt(total);$("streak").textContent=streak;ls.set("sl3_total",total);ls.set("sl3_streak",streak);ls.set("sl3_best",best)}
const maxSel=()=>Math.floor(Math.min(LEN,heard+(points-1)/COST_PER_SEC)*100)/100;
const costOf=s=>Math.round(Math.max(0,s-heard)*COST_PER_SEC);
function setSel(v){sel=clamp(Math.round(v*100)/100,MIN_SEL,Math.max(MIN_SEL,maxSel()));readout()}
function readout(){
  const c=costOf(sel);
  $("wave").setAttribute("aria-valuenow",sel.toFixed(2));
  $("roLen").textContent=sel.toFixed(2)+"s";
  const rc=$("roCost");rc.textContent=c?"\u2212"+fmt(c):"Free";rc.className=c?"neg":"pos";
  $("roAfter").textContent=fmt(Math.max(0,points-c));
  const tip=$("tip");tip.textContent=c?"\u2212"+fmt(c)+" pts":"Free replay";tip.className="tip "+(c?"cost":"free");
  $("play").disabled=!ready||(!over&&c>=points);
  $("play").classList.toggle("load",!ready&&!over);
  $("meter").style.width=(points/START*100)+"%";
}
function setPoints(p,hit){
  const el=$("pts");if(hit){el.classList.add("hit");setTimeout(()=>el.classList.remove("hit"),500)}
  points=p;animateNum(el,points);sel=clamp(sel,MIN_SEL,Math.max(MIN_SEL,maxSel()));readout();
}

/* ============ ARTIST SHEET ============ */
let sel0=new Set(ls.get("sl3_sel",ARTISTS));
const selected=()=>ARTISTS.filter(a=>sel0.has(a));
const persistSel=()=>{ls.set("sl3_sel",[...sel0]);$("count").textContent=`${sel0.size} of ${ARTISTS.length}`};
function renderArtists(){
  const f=strip($("afilter").value.trim()),box=$("artists");box.innerHTML="";
  ARTISTS.filter(a=>!f||strip(a).includes(f)).forEach(a=>{
    const l=document.createElement("label");l.className="item";
    const s=document.createElement("span");s.textContent=a;
    const c=document.createElement("input");c.type="checkbox";c.className="sw";c.checked=sel0.has(a);
    c.onchange=()=>{c.checked?sel0.add(a):sel0.delete(a);persistSel()};
    l.append(s,c);box.appendChild(l);
  });
  persistSel();
}
$("afilter").oninput=renderArtists;
$("selAll").onclick=()=>{ARTISTS.forEach(a=>sel0.add(a));renderArtists()};
$("selNone").onclick=()=>{sel0.clear();renderArtists()};

let openEl=null;
function openSheet(id){closeSheet();openEl=$(id);$("bd").classList.add("show");openEl.classList.add("show")}
function closeSheet(){if(openEl)openEl.classList.remove("show");$("bd").classList.remove("show");openEl=null}
$("artistBtn").onclick=()=>openSheet("artSheet");
$("artClose").onclick=closeSheet;$("bd").onclick=closeSheet;
document.addEventListener("keydown",e=>{if(e.key==="Escape")closeSheet()});

/* ============ AXIS ============ */
[0,3,6,9,12,15].forEach(s=>{const e=document.createElement("span");e.textContent=s+"s";e.style.left=(s/LEN*100)+"%";$("axis").appendChild(e)});

/* ============ CANVAS ============ */
const cv=$("cv"),cx=cv.getContext("2d");let W=0,H=0;
function resize(){const r=cv.getBoundingClientRect(),d=window.devicePixelRatio||1;W=r.width;H=r.height;cv.width=W*d;cv.height=H*d;cx.setTransform(d,0,0,d,0,0)}
new ResizeObserver(resize).observe(cv);resize();
function rr(x,y,w,h,r){cx.beginPath();if(cx.roundRect)cx.roundRect(x,y,w,h,r);else cx.rect(x,y,w,h)}
function frame(now){
  requestAnimationFrame(frame);
  if(!W)return;
  dispSel+=(sel-dispSel)*.28;if(Math.abs(sel-dispSel)<.002)dispSel=sel;
  let ph=0;
  if(playing){ph=audio.currentTime;if(ph>=playLimit||audio.ended)stopAudio()}
  cx.clearRect(0,0,W,H);
  const bw=W/N,mid=H/2,ms=maxSel();
  for(let i=0;i<N;i++){
    const t=(i+.5)/N*LEN;let amp,alpha=1;
    if(ready&&peaks){const p=clamp((now-t0-i*7)/520,0,1);amp=peaks[i]*(1-Math.pow(1-p,3))}
    else{amp=skel[i]*(.55+.25*Math.sin(now/420+i*.3));alpha=.55}
    const h=Math.max(4,amp*(H-24));
    let col;
    if(t<dispSel)col=(playing&&t<=ph)?"#eaf1ff":"#5b8def";
    else if(t<=ms+.15)col="#2a3552";else col="#2a1c2c";
    cx.globalAlpha=alpha;cx.fillStyle=col;rr(i*bw+bw*.2,mid-h/2,bw*.6,h,bw*.3);cx.fill();
  }
  cx.globalAlpha=1;
  const ry=H-5;cx.fillStyle="#1a2238";rr(0,ry,W,3,2);cx.fill();
  if(heard>0){cx.fillStyle="#38d39f";rr(0,ry,W*heard/LEN,3,2);cx.fill()}
  const hx=dispSel/LEN*W;
  cx.fillStyle="rgba(255,255,255,.92)";rr(hx-1,6,2,H-18,1);cx.fill();
  cx.fillStyle="#fff";cx.beginPath();cx.arc(hx,H-14,6.5,0,7);cx.fill();cx.strokeStyle="#5b8def";cx.lineWidth=2;cx.stroke();
  const tip=$("tip"),tw=tip.offsetWidth/2+4;tip.style.left=clamp(hx,tw,W-tw)+"px";
}
requestAnimationFrame(frame);

/* ============ DRAG ============ */
const wave=$("wave");let dragging=false;
const posToSel=e=>{const r=cv.getBoundingClientRect();return(e.clientX-r.left)/r.width*LEN};
wave.addEventListener("pointerdown",e=>{if(over)return;dragging=true;wave.setPointerCapture(e.pointerId);setSel(posToSel(e))});
wave.addEventListener("pointermove",e=>{if(dragging)setSel(posToSel(e))});
["pointerup","pointercancel"].forEach(ev=>wave.addEventListener(ev,()=>dragging=false));
wave.addEventListener("keydown",e=>{
  if(over)return;const st=e.shiftKey?.1:.01;
  if(e.key==="ArrowRight"||e.key==="ArrowUp"){setSel(sel+st);e.preventDefault()}
  else if(e.key==="ArrowLeft"||e.key==="ArrowDown"){setSel(sel-st);e.preventDefault()}
  else if(e.key==="PageUp"){setSel(sel+1);e.preventDefault()}
  else if(e.key==="PageDown"){setSel(sel-1);e.preventDefault()}
  else if(e.key==="Home"){setSel(MIN_SEL);e.preventDefault()}
  else if(e.key==="End"){setSel(LEN);e.preventDefault()}
  else if(e.key===" "||e.key==="Enter"){playClip();e.preventDefault()}
});

/* fine-tune buttons (tap or hold) */
document.querySelectorAll("#fine button").forEach(b=>{
  const d=parseFloat(b.dataset.d);let t,iv;
  const stop=()=>{clearTimeout(t);clearInterval(iv)};
  b.addEventListener("pointerdown",e=>{if(over)return;e.preventDefault();setSel(sel+d);t=setTimeout(()=>{iv=setInterval(()=>setSel(sel+d),70)},380)});
  ["pointerup","pointerleave","pointercancel"].forEach(ev=>b.addEventListener(ev,stop));
});

/* ============ PLAYBACK ============ */
function stopAudio(){audio.pause();playing=false;$("play").classList.remove("on");const f=$("full");if(f)f.textContent="Play 30s preview";readout()}
function startAudio(limit){audio.currentTime=0;return audio.play().then(()=>{playing=true;playLimit=limit;$("play").classList.add("on")})}
function playClip(){
  if(!ready)return;
  if(playing){stopAudio();return}
  if(over){startAudio(FULL).catch(()=>{});return}
  const L=sel,c=costOf(L);if(c>=points)return;
  startAudio(L).then(()=>{heard=Math.max(heard,L);if(c)setPoints(points-c,true);setStatus(`Playing ${L.toFixed(2)}s`)})
   .catch(()=>setStatus("Audio couldn't start. Tap play again."));
}
$("play").onclick=playClip;

/* ============ ROUND FLOW ============ */
function showBanner(on){$("banner").hidden=!on}
function beginRound(song,a){
  if(blobUrl)URL.revokeObjectURL(blobUrl);
  blobUrl=a.url.startsWith("blob:")?a.url:null;
  audio.src=a.url;audio.load();
  target=song;peaks=a.peaks;t0=performance.now();ready=true;
  $("search").disabled=false;$("giveup").disabled=false;
  setSel(3);setStatus("Drag the waveform, then press play.");
}
async function newGame(forceOnline){
  stopAudio();closeSheet();
  $("guesses").innerHTML="";$("search").value="";$("list").classList.remove("show");
  $("giveup").style.display="";$("nextBtn").style.display="none";
  over=false;ready=false;peaks=null;heard=0;target=null;round++;
  $("round").textContent="Round "+round;
  points=START;animateNum($("pts"),START);sel=3;setSel(3);
  $("search").disabled=true;$("giveup").disabled=true;
  const goDemo=()=>{
    demo=true;showBanner(true);const i=demoIdx++%DEMO_TITLES.length;
    beginRound({id:"demo"+i+"_"+round,title:DEMO_TITLES[i],artist:"Songless Demo",album:"Offline Set",art:"",demo:true},demoAudio(i));
  };
  try{
    if(demo&&!forceOnline){goDemo();return}
    demo=false;showBanner(false);
    const song=await pickSong();played.add(song.id);
    setStatus("Loading audio");
    beginRound(song,await loadAudio(song));
  }catch(e){
    if(e instanceof NetError){goDemo()}
    else{setStatus(e.message);$("nextBtn").style.display="";$("nextBtn").textContent="Try again";$("giveup").style.display="none"}
  }
}
$("retryOnline").onclick=()=>newGame(true);
$("nextBtn").onclick=()=>newGame();

const sameSong=t=>nrm(t.title)===nrm(target.title)&&nrmA(t.artist).slice(0,6)===nrmA(target.artist).slice(0,6);
function finish(won){
  over=true;ready=true;stopAudio();
  $("search").disabled=true;$("list").classList.remove("show");
  $("giveup").style.display="none";$("nextBtn").style.display="";$("nextBtn").textContent="Next song";
  const earned=points;
  if(won){total+=earned;streak++;best=Math.max(best,earned)}else streak=0;
  renderStats();readout();
  const cover=target.art?`<img src="${esc(target.art)}" alt="">`:`<svg viewBox="0 0 32 32"><use href="#mark"/></svg>`;
  $("resBody").innerHTML=`<div class="reveal"><div class="cover">${cover}</div><div>
      <h3 class="${won?"win":"lose"}">${won?"Correct":"Out of points"}</h3>
      <div class="t">${esc(target.title)}</div><div class="m">${esc(target.artist)} &middot; ${esc(target.album)}</div></div></div>
    <div class="readout tri" style="margin-top:0">
      <div class="ro"><span>Earned</span><b class="${won?"pos":""}">${won?"+"+fmt(earned):"0"}</b></div>
      <div class="ro"><span>Streak</span><b>${streak}</b></div>
      <div class="ro"><span>Best round</span><b>${fmt(best)}</b></div></div>
    <div class="btns"><button id="full">Play 30s preview</button><button class="primary" id="again">Next song</button></div>`;
  $("full").onclick=()=>{if(playing){stopAudio();return}startAudio(FULL).then(()=>{$("full").textContent="Stop"})};
  $("again").onclick=()=>newGame();
  setStatus(won?"Nice work.":"Better luck on the next one.");
  setTimeout(()=>openSheet("resSheet"),350);
}
function wrong(t){
  const el=document.createElement("div");el.className="g";
  el.innerHTML=`<span>${esc(t.title)} &mdash; ${esc(t.artist)}</span><span>\u2212${fmt(WRONG_PENALTY)}</span>`;
  $("guesses").prepend(el);
  if(navigator.vibrate)navigator.vibrate(40);
  const np=Math.max(0,points-WRONG_PENALTY);setPoints(np,true);if(np<=0)finish(false);
}
function submitGuess(t){
  if(over||!ready)return;
  $("search").value="";$("list").classList.remove("show");$("search").blur();
  sameSong(t)?finish(true):wrong(t);
}
$("giveup").onclick=()=>{if(ready&&!over)finish(false)};

/* ============ GUESS SEARCH ============ */
async function searchSongs(q){
  if(demo){const f=strip(q);return[...DEMO_TITLES.map(t=>({title:t,artist:"Songless Demo"})),...DEMO_DECOYS.map(t=>({title:t,artist:"Songless Demo"}))].filter(t=>strip(t.title).includes(f)).slice(0,8)}
  const j=await api(`https://itunes.apple.com/search?media=music&entity=song&limit=15&term=${encodeURIComponent(q)}`);
  const seen=new Set();
  return j.results.filter(r=>r.kind==="song").map(r=>({title:r.trackName,artist:r.artistName})).filter(t=>{const k=nrm(t.title)+"|"+nrmA(t.artist);if(seen.has(k))return false;seen.add(k);return true}).slice(0,8);
}
let deb;
$("search").addEventListener("input",e=>{
  clearTimeout(deb);const q=e.target.value.trim();
  if(q.length<2){$("list").classList.remove("show");return}
  deb=setTimeout(async()=>{
    try{
      const items=await searchSongs(q),l=$("list");l.innerHTML="";
      items.forEach(t=>{const d=document.createElement("div");d.innerHTML=`${esc(t.title)} <small>&mdash; ${esc(t.artist)}</small>`;d.onclick=()=>submitGuess(t);l.appendChild(d)});
      l.classList.toggle("show",items.length>0);
    }catch(err){}
  },demo?120:400);
});
document.addEventListener("pointerdown",e=>{if(!e.target.closest(".dock"))$("list").classList.remove("show")});

/* ============ INIT ============ */
renderArtists();renderStats();readout();
setTimeout(()=>$("splash").classList.add("hide"),700);
newGame();
</script>
</body>
</html>
