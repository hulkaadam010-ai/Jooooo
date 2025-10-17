# Jooooo<!doctype html>
<html lang="cs">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Uzamčená stránka</title>
  <style>
    body{font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",Roboto,Arial;
         background:#f4f6f9;margin:0;display:flex;align-items:center;
         justify-content:center;min-height:100vh;}
    .box{background:white;padding:24px;border-radius:10px;box-shadow:0 10px 30px rgba(0,0,0,0.1);
         width:90%;max-width:400px;text-align:center;}
    input[type="password"]{width:100%;padding:10px;font-size:16px;margin-top:10px;
         border:1px solid #ccc;border-radius:6px;}
    button{margin-top:12px;padding:10px 14px;width:100%;font-size:16px;border-radius:6px;cursor:pointer;}
    #msg{margin-top:12px;color:#b33;}
  </style>
</head>
<body>
  <div class="box">
    <h2>🔒 Uzamčená stránka</h2>
    <p>Zadej heslo pro otevření.</p>
    <input id="pw" type="password" placeholder="Zadej heslo">
    <button id="ok">Odemknout</button>
    <div id="msg"></div>
    <div id="content" style="display:none;margin-top:20px;">
      <p>✅ Správné heslo – stránka je odemčená.</p>
    </div>
  </div>

  <script>
    // SHA-256 hash hesla "Rocky123"
    const TARGET_HASH = "b79fabca9633035d4148522f2e01a480e85cec8674e6d3d571712d55f053757b";

    function buf2hex(buffer){return Array.prototype.map.call(new Uint8Array(buffer),x=>('00'+x.toString(16)).slice(-2)).join('');}
    async function sha256hex(str){const enc=new TextEncoder();const data=enc.encode(str);const hashBuffer=await crypto.subtle.digest('SHA-256',data);return buf2hex(hashBuffer);}
    const pw=document.getElementById('pw'), ok=document.getElementById('ok'), msg=document.getElementById('msg'), content=document.getElementById('content');

    async function check(){
      msg.textContent='';
      const h=await sha256hex(pw.value||'');
      if(h===TARGET_HASH){
        content.style.display='block';
        msg.textContent='';
      } else {
        content.style.display='none';
        msg.textContent='Špatné heslo.';
      }
    }
    ok.addEventListener('click',check);
    pw.addEventListener('keydown',e=>{if(e.key==='Enter')check();});
  </script>
</body>
</html>
