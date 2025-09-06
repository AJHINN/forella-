<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1" />
  <title>Book Animation — Will You Come?</title>
  <link href="https://fonts.googleapis.com/css2?family=Nunito:wght@400;700;800&family=Playfair+Display:wght@600&display=swap" rel="stylesheet">
  <style>
    :root{
      --bg:#fffbf3; --card:#fff7e6; --accent:#ff7ab6; --accent-2:#7ee0a8; --ink:#243b4a;
      --joy: #ffd166; --shadow: rgba(16,24,40,0.12);
      --glass: rgba(255,255,255,0.6);
    }
    *{box-sizing:border-box}
    html,body{height:100%; margin:0; font-family:Nunito,system-ui,Segoe UI,Roboto; background:linear-gradient(180deg,var(--bg),#fff); color:var(--ink)}

    .stage{min-height:100vh; display:flex; align-items:center; justify-content:center; padding:20px}
    .scene{
      width:100%; 
      max-width:900px; 
      height:auto; 
      aspect-ratio: 4/3; 
      background:linear-gradient(180deg,#fff,#fff7ef);
      border-radius:20px; 
      box-shadow:0 20px 60px var(--shadow); 
      position:relative; 
      overflow:hidden; 
      padding:16px;
    }

    /* Book */
    .book-wrap{
      width:100%; 
      height:100%; 
      position:relative; 
      transform-style:preserve-3d; 
      perspective:1400px
    }
    .book{width:100%; height:100%; position:absolute; left:50%; top:50%; transform:translate(-50%,-50%); transform-origin:left center}

    .cover, .page{position:absolute; width:100%; height:100%; border-radius:10px; box-shadow: 0 12px 30px rgba(12,34,56,0.12); overflow:hidden}
    .cover{background:linear-gradient(135deg,var(--accent),var(--accent-2)); color:white; display:flex; align-items:center; justify-content:center; font-family:'Playfair Display', serif; font-size:clamp(24px, 6vw, 42px); font-weight:700; letter-spacing:.02em}

    .pages{position:absolute; inset:8px}
    .page{background:linear-gradient(180deg,#fff,#fffefc); border:1px solid rgba(10,10,10,0.03); padding:20px; box-sizing:border-box}

    /* opening animation */
    .cover{transform-origin:left center; transform:rotateY(0deg); transition:transform .9s cubic-bezier(.2,.9,.3,1)}
    .book.open .cover{transform:rotateY(-130deg);}

    /* inner content layout */
    .inner{display:flex; flex-direction:row; height:100%}
    .left, .right{flex:1; padding:12px; display:flex; flex-direction:column; align-items:center; justify-content:center; text-align:center}
    .left{border-right:1px dashed rgba(0,0,0,0.04)}

    .greeting{font-family:'Playfair Display', serif; font-size:clamp(18px, 5vw, 30px); margin-bottom:8px; color:var(--accent)}
    .message{font-size:clamp(14px, 3.5vw, 16px); color:#274150; text-align:center; max-width:90%}

    .choices{display:flex; gap:12px; margin-top:14px; flex-wrap:wrap; justify-content:center}
    .btn{padding:14px 20px; border-radius:12px; border:none; cursor:pointer; font-weight:700; box-shadow:0 8px 18px rgba(0,0,0,0.08); min-width:100px}
    .btn.yes{background:linear-gradient(90deg,#ffd166,#ff7ab6); color:#16303a}
    .btn.no{background:linear-gradient(90deg,#9be7d8,#7ee0a8); color:#07323a}

    /* happy animation (after Yes) */
    .happy-screen{position:absolute; inset:0; display:flex; align-items:center; justify-content:center; flex-direction:column; gap:12px; background:linear-gradient(180deg, rgba(255,255,255,0.6), rgba(255,250,240,0.86)); backdrop-filter: blur(6px); opacity:0; pointer-events:none; transition:opacity .6s ease; text-align:center; padding:20px}
    .happy-screen.show{opacity:1; pointer-events:auto}
    .happy-title{font-family:'Playfair Display', serif; font-size:clamp(22px,6vw,34px); color:var(--accent); text-shadow:0 8px 20px rgba(255,122,182,0.12)}
    .happy-sub{font-size:clamp(14px,4vw,18px); color:#25414b}

    canvas.confetti{position:absolute; left:0; top:0; width:100%; height:100%; pointer-events:none}

    .footer{position:absolute; left:12px; bottom:10px; font-size:12px; color:#6b7a80}
  </style>
</head>
<body>
  <div class="stage">
    <section class="scene" role="region" aria-label="Interactive invitation book">

      <div class="book-wrap" id="bookWrap">
        <div class="book" id="book">
          <div class="cover" id="cover">GALA With Me</div>

          <div class="pages" aria-hidden="true">
            <div class="page inner" id="page1">
              <div class="left">
                <div class="greeting">HELLO ELLA</div>
                <div class="message">I made something special — a little invite. Would you like to join the gala on Oct 7?</div>
              </div>
              <div class="right">
                <div class="message">Good afternoon! 🌞  
I’d be really happy if you could join me on October 7 for the Gala.  
Let’s enjoy the night, eat a spud potato, and spend some time kwentohan together ✨ 😉</div>
                <div class="choices" id="choices">
                  <button class="btn yes" id="btnYes">Yes</button>
                  <button class="btn no" id="btnNo">No</button>
                </div>
              </div>
            </div>
          </div>
        </div>

        <div class="happy-screen" id="happy">
          <div class="happy-title">Yay! 🎉</div>
          <div class="happy-sub">Can't wait to celebrate with you — it's going to be joyful and full of happy vibes.</div>
          <div class="choices">
            <button class="btn yes" id="celebrateAgain">Show Confetti Again</button>
            <button class="btn no" id="closeHappy">Close</button>
          </div>
        </div>

        <canvas class="confetti" id="confettiCanvas" aria-hidden="true"></canvas>
      </div>

      <div class="footer">Made with happy vibes ✨</div>
    </section>
  </div>

  <script>
    const book = document.getElementById('book');
    const cover = document.getElementById('cover');
    const btnYes = document.getElementById('btnYes');
    const btnNo = document.getElementById('btnNo');
    const happy = document.getElementById('happy');
    const confettiCanvas = document.getElementById('confettiCanvas');
    const celebrateAgain = document.getElementById('celebrateAgain');
    const closeHappy = document.getElementById('closeHappy');
    const bookWrap = document.getElementById('bookWrap');

    window.addEventListener('load', ()=> setTimeout(()=> book.classList.add('open'), 500));

    const ctx = confettiCanvas.getContext('2d');
    let W,H; function resizeCanvas(){W=confettiCanvas.width=confettiCanvas.clientWidth;H=confettiCanvas.height=confettiCanvas.clientHeight}
    window.addEventListener('resize', resizeCanvas); resizeCanvas();

    function random(min,max){return Math.random()*(max-min)+min}
    let confetti=[]; 
    function spawnConfetti(count=80){
      confetti=[]; 
      for(let i=0;i<count;i++){
        confetti.push({x:random(0,W),y:random(-H,0),r:random(6,12),vx:random(-2,2),vy:random(2,6),rot:random(0,Math.PI*2),dor:random(0.02,0.06),color:['#ffd166','#ff7ab6','#7ee0a8','#9be7d8'][Math.floor(random(0,4))]});
      }
      if(!animating) animateConfetti();
    }

    let animating=false;
    function animateConfetti(){
      animating=true; ctx.clearRect(0,0,W,H);
      for(let p of confetti){
        p.x+=p.vx; p.y+=p.vy; p.rot+=p.dor; p.vy+=0.06;
        if(p.y>H+20) p.y=random(-40,-10),p.x=random(0,W);
        ctx.save(); ctx.translate(p.x,p.y); ctx.rotate(p.rot);
        ctx.fillStyle=p.color; ctx.fillRect(-p.r/2,-p.r/2,p.r,p.r*0.6); ctx.restore();
      }
      if(confetti.length>0) requestAnimationFrame(animateConfetti); else animating=false;
    }

    function handleYes(){happy.classList.add('show'); spawnConfetti(120);}
    btnYes.addEventListener('click',e=>{e.preventDefault();handleYes();});
    celebrateAgain.addEventListener('click',e=>{e.preventDefault();spawnConfetti(140);});
    closeHappy.addEventListener('click',e=>{e.preventDefault();happy.classList.remove('show');confetti=[];ctx.clearRect(0,0,W,H);animating=false;});

    function moveNoButtonRandom(){
      const pad=12,rect=bookWrap.getBoundingClientRect(),btnRect=btnNo.getBoundingClientRect();
      const maxX=rect.width-btnRect.width-pad, maxY=rect.height-btnRect.height-pad;
      const x=Math.floor(random(pad,Math.max(pad,maxX))), y=Math.floor(random(pad,Math.max(pad,maxY)));
      btnNo.style.position='absolute'; btnNo.style.left=x+'px'; btnNo.style.top=y+'px'; btnNo.style.zIndex=50;
    }

    btnNo.addEventListener('mouseenter',()=>moveNoButtonRandom()); 
    btnNo.addEventListener('click',e=>{e.preventDefault();moveNoButtonRandom();btnNo.animate([{transform:'scale(1)'},{transform:'scale(1.08)'},{transform:'scale(1)'}],{duration:380,easing:'ease-out'});});
    btnNo.addEventListener('touchstart',e=>{e.preventDefault();moveNoButtonRandom();}); // mobile support

    cover.addEventListener('click',()=> book.classList.toggle('open'));
  </script>
</body>
</html>
