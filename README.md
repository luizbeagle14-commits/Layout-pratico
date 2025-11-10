<html lang="pt-BR">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>Atividade - Layout de Armazém (Interativa)</title>
<style>
  :root{--bg:#0f1724;--card:#0b1220;--accent:#10b981;--muted:#94a3b8;--panel:#07101a}
  body{font-family:Inter, system-ui, -apple-system, Segoe UI, Roboto, "Helvetica Neue", Arial;
       margin:0;background:linear-gradient(180deg,#071126 0%, #071428 100%);color:#e6eef8;padding:20px;}
  .container{max-width:1100px;margin:0 auto;}
  header{display:flex;align-items:flex-start;gap:16px;margin-bottom:14px}
  h1{margin:0;font-size:20px}
  .meta{color:var(--muted);font-size:13px}
  .top{display:flex;gap:12px;flex-wrap:wrap;margin-bottom:16px}
  .panel{background:var(--panel);border-radius:10px;padding:12px;box-shadow:0 6px 18px rgba(2,6,23,.6)}
  .left{flex:1;min-width:320px}
  .right{width:320px}
  label{display:block;font-size:13px;color:var(--muted);margin-bottom:6px}
  input[type="text"]{width:100%;padding:8px;border-radius:6px;border:1px solid rgba(255,255,255,.06);background:#02101a;color:#dff3ea}
  .workspace{height:520px;background:#06202b;border-radius:8px;position:relative;overflow:hidden;border:1px dashed rgba(255,255,255,.03)}
  .dock{position:absolute;left:0;right:0;height:72px;top:8px;border-radius:6px;background:rgba(255,255,255,.02);display:flex;align-items:center;justify-content:center;color:#bfead6;font-weight:600}
  .palette{display:flex;gap:8px;flex-wrap:wrap;padding:10px}
  .card-item{background:#082733;padding:8px 10px;border-radius:6px;cursor:grab;border:1px solid rgba(255,255,255,.03);user-select:none}
  .draggable{position:absolute;min-width:110px;padding:8px 10px;border-radius:6px;background:linear-gradient(180deg,#08343a,#062b2f);border:1px solid rgba(255,255,255,.04);box-shadow:0 6px 12px rgba(0,0,0,.5);color:#dff3ea}
  .hint{font-size:13px;color:var(--muted);margin-top:8px}
  .btn{display:inline-block;padding:8px 12px;border-radius:6px;background:var(--accent);color:#02211a;font-weight:700;border:none;cursor:pointer}
  .scorebox{margin-top:10px;padding:10px;border-radius:8px;background:rgba(255,255,255,.02);color:#cffff0}
  .teacher-area textarea{width:100%;height:160px;padding:10px;border-radius:8px;background:#03121a;border:1px solid rgba(255,255,255,.03);color:#dff3ea;resize:vertical}
  .small{font-size:13px;color:var(--muted)}
  /* grid overlay to help students align */
  .grid{position:absolute;inset:0;background-image:linear-gradient(rgba(255,255,255,.02) 1px, transparent 1px), linear-gradient(90deg, rgba(255,255,255,.02) 1px, transparent 1px);background-size:60px 60px,60px 60px;pointer-events:none}
  footer{margin-top:14px;color:var(--muted);font-size:13px}
</style>
</head>
<body>
  <div class="container">
    <header>
      <div>
        <h1>Atividade Interativa — Layout de Armazém</h1>
        <div class="meta">Monte o layout do armazém seguindo os princípios de fluxo, mínima distância e segurança. (Base: material didático fornecido.)</div>
      </div>
    </header>

    <div class="top">
      <div class="left panel">
        <label for="student">Nome do aluno</label>
        <input id="student" type="text" placeholder="Digite seu nome..." />

        <p class="hint small">Objetivo: coloque as áreas (Recebimento, Armazenagem, Picking, Expedição, Escritório e Docas) de forma que o fluxo seja lógico e as distâncias minimizadas. Use a grade para ajudar no alinhamento.</p>

        <div class="workspace" id="workspace" aria-label="Área de montagem do layout">
          <div class="grid"></div>
          <div class="dock">Área das Docas (carga e descarga) — ideal posicionar Recebimento / Expedição próximo aqui</div>
          <!-- initial placed items (hidden until dragged) -->
        </div>

        <div style="margin-top:10px;display:flex;gap:8px;align-items:center">
          <button class="btn" id="checkBtn">Validar meu layout</button>
          <button class="btn" id="resetBtn" style="background:#ef4444;color:white">Reiniciar</button>
          <div id="result" class="scorebox" style="display:none"></div>
        </div>

        <div class="hint" style="margin-top:8px">
          Dica do professor: áreas de alta rotatividade devem ficar próximas à expedição; cargas perigosas precisam de segregação; sinalize corredores e pedestres. (Veja referências no material.) 
        </div>
      </div>

      <aside class="right panel teacher-area">
        <label>Paleta de setores (arraste para a planta)</label>
        <div class="palette" id="palette">
          <div class="card-item" draggable="true" data-type="recebimento">Recebimento</div>
          <div class="card-item" draggable="true" data-type="armazenagem">Armazenagem (estantes)</div>
          <div class="card-item" draggable="true" data-type="picking">Picking / Montagem</div>
          <div class="card-item" draggable="true" data-type="expedicao">Expedição</div>
          <div class="card-item" draggable="true" data-type="escritorio">Escritório / Administração</div>
          <div class="card-item" draggable="true" data-type="seguranca">Área Segregada (perigosos)</div>
          <div class="card-item" draggable="true" data-type="corredor">Corredor / Acessos</div>
        </div>

        <div style="margin-top:10px">
          <label>Feedback / Avaliação do professor</label>
          <textarea id="teacherFeedback" placeholder="Área grande para deixar comentários detalhados..."></textarea>
          <div style="margin-top:8px;display:flex;gap:8px">
            <button class="btn" id="saveFeedback">Salvar feedback</button>
            <button id="downloadBtn" class="btn" style="background:#0ea5e9">Baixar resumo</button>
          </div>
          <div id="savedMsg" class="small" style="margin-top:6px;display:none;color:#9ff0d4">Feedback salvo localmente no navegador.</div>
        </div>
      </aside>
    </div>

    <footer class="panel small">
      Instruções de correção automática: o sistema avalia proximidade relativa entre Recebimento↔Docas e Expedição↔Docas, e se Picking está entre Armazenagem e Expedição. Isso simula princípios do layout: fluxo e mínima distância. Consulte o material de referência para regras completas. :contentReference[oaicite:7]{index=7} :contentReference[oaicite:8]{index=8}
    </footer>
  </div>

<script>
  // util
  const workspace = document.getElementById('workspace');
  const palette = document.getElementById('palette');
  let draggedText = null;
  let counter = 0;
  // make palette items draggable
  palette.querySelectorAll('[draggable="true"]').forEach(it=>{
    it.addEventListener('dragstart', e=>{
      draggedText = it.dataset.type;
      e.dataTransfer.setData('text/plain', draggedText);
    });
  });

  // allow drop
  workspace.addEventListener('dragover', e=> e.preventDefault());
  workspace.addEventListener('drop', e=>{
    e.preventDefault();
    const type = e.dataTransfer.getData('text/plain') || draggedText;
    if(!type) return;
    // create a positioned block
    const rect = workspace.getBoundingClientRect();
    const x = e.clientX - rect.left;
    const y = e.clientY - rect.top;
    createBlock(type, x-60, y-30);
  });

  function createBlock(type,x,y){
    counter++;
    const el = document.createElement('div');
    el.className='draggable';
    el.style.left = Math.max(8,Math.min(x, workspace.clientWidth - 120)) + 'px';
    el.style.top  = Math.max(8,Math.min(y, workspace.clientHeight - 60)) + 'px';
    el.dataset.type = type;
    el.dataset.id = 'b'+counter;
    el.innerHTML = displayName(type) + '<div style="font-size:12px;color:rgba(255,255,255,.6);margin-top:6px">Arraste para reposicionar</div>';
    makeMovable(el);
    workspace.appendChild(el);
  }

  function displayName(type){
    const names = {
      'recebimento':'Recebimento',
      'armazenagem':'Armazenagem',
      'picking':'Picking',
      'expedicao':'Expedição',
      'escritorio':'Escritório',
      'seguranca':'Área Segregada',
      'corredor':'Corredor/Acesso'
    };
    return names[type] || type;
  }

  // make blocks draggable inside workspace
  function makeMovable(node){
    let offsetX, offsetY, dragging=false;
    node.addEventListener('mousedown', e=>{
      dragging=true;
      offsetX = e.offsetX;
      offsetY = e.offsetY;
      node.style.cursor='grabbing';
    });
    document.addEventListener('mousemove', e=>{
      if(!dragging) return;
      const rect = workspace.getBoundingClientRect();
      let nx = e.clientX - rect.left - offsetX;
      let ny = e.clientY - rect.top - offsetY;
      nx = Math.max(6, Math.min(nx, workspace.clientWidth - node.offsetWidth - 6));
      ny = Math.max(6, Math.min(ny, workspace.clientHeight - node.offsetHeight - 6));
      node.style.left = nx + 'px';
      node.style.top  = ny + 'px';
    });
    document.addEventListener('mouseup', e=>{
      if(!dragging) return;
      dragging=false;
      node.style.cursor='grab';
    });
    // right-click to remove
    node.addEventListener('contextmenu', e=>{
      e.preventDefault();
      if(confirm('Remover este item do layout?')) node.remove();
    });
  }

  // simple scoring rules
  function scoreLayout(){
    const blocks = Array.from(workspace.querySelectorAll('.draggable'));
    const getByType = t => blocks.find(b=>b.dataset.type===t);
    const dockRect = workspace.querySelector('.dock').getBoundingClientRect();
    const areaRect = workspace.getBoundingClientRect();

    function centerOf(el){
      const r = el.getBoundingClientRect();
      return {x: r.left + r.width/2 - areaRect.left, y: r.top + r.height/2 - areaRect.top};
    }
    function distToDock(el){
      const c = centerOf(el);
      // dock center y
      const dockC = {x:(dockRect.left + dockRect.width/2 - areaRect.left), y:(dockRect.top + dockRect.height/2 - areaRect.top)};
      const dx = c.x - dockC.x, dy = c.y - dockC.y;
      return Math.hypot(dx,dy);
    }

    let score = 0;
    let messages = [];

    const receb = getByType('recebimento');
    const exped = getByType('expedicao');
    const pick = getByType('picking');
    const almac = getByType('armazenagem');

    if(receb){
      const d = distToDock(receb);
      if(d < 200){ score += 30; messages.push('Recebimento bem posicionado perto das docas (+30).'); }
      else { messages.push('Recebimento distante das docas (ideal ficar mais próximo).'); }
    } else messages.push('Recebimento não colocado.');

    if(exped){
      const d = distToDock(exped);
      if(d < 200){ score += 30; messages.push('Expedição bem posicionado perto das docas (+30).'); }
      else { messages.push('Expedição distante das docas (ideal ficar mais próximo).'); }
    } else messages.push('Expedição não colocado.');

    if(pick && almac && exped){
      // check if picking stands between armazenagem and expedição roughly (x coordinate)
      const cp = centerOf(pick), ca = centerOf(almac), ce = centerOf(exped);
      // if picking x lies between armazenagem and expedição x's -> good flow
      if( (cp.x > Math.min(ca.x, ce.x) && cp.x < Math.max(ca.x, ce.x)) || (cp.y > Math.min(ca.y, ce.y) && cp.y < Math.max(ca.y, ce.y)) ){
        score += 25; messages.push('Picking posicionado entre Armazenagem e Expedição — bom fluxo (+25).');
      } else messages.push('Picking não está entre Armazenagem e Expedição; isso pode aumentar viagens.');
    } else messages.push('Picking, Armazenagem e/ou Expedição não foram todos colocados.');

    // penalize overlaps (simple bounding-box)
    const overlaps = [];
    for(let i=0;i<blocks.length;i++) for(let j=i+1;j<blocks.length;j++){
      const a = blocks[i].getBoundingClientRect(), b = blocks[j].getBoundingClientRect();
      if(!(a.right < b.left || a.left > b.right || a.bottom < b.top || a.top > b.bottom)){
        overlaps.push(displayName(blocks[i].dataset.type)+' ↔ '+displayName(blocks[j].dataset.type));
      }
    }
    if(overlaps.length) { messages.push('Itens sobrepostos: ' + overlaps.join('; ') + ' — evite sobreposição.'); score -= 20; }

    // final caps & message
    score = Math.max(0, Math.min(100, score));
    return {score, messages};
  }

  document.getElementById('checkBtn').addEventListener('click', ()=>{
    const out = scoreLayout();
    const r = document.getElementById('result');
    r.style.display='block';
    r.innerHTML = '<strong>Nota automática:</strong> '+ out.score + ' / 100<br><ul style="margin:6px 0 0 18px;">' + out.messages.map(m=>'<li style="margin:6px 0">'+m+'</li>').join('') + '</ul>';
  });

  document.getElementById('resetBtn').addEventListener('click', ()=>{
    if(!confirm('Reiniciar planta?')) return;
    Array.from(workspace.querySelectorAll('.draggable')).forEach(n=>n.remove());
    document.getElementById('result').style.display='none';
  });

  // feedback save (localStorage) and download summary
  document.getElementById('saveFeedback').addEventListener('click', ()=>{
    const t = document.getElementById('teacherFeedback').value;
    localStorage.setItem('teacherFeedback', t);
    document.getElementById('savedMsg').style.display='block';
    setTimeout(()=>document.getElementById('savedMsg').style.display='none',2200);
  });
  // load saved if present
  window.addEventListener('load', ()=> {
    const t = localStorage.getItem('teacherFeedback');
    if(t) document.getElementById('teacherFeedback').value = t;
  });

  document.getElementById('downloadBtn').addEventListener('click', ()=>{
    const nome = document.getElementById('student').value || 'Aluno';
    const out = scoreLayout();
    const blocks = Array.from(workspace.querySelectorAll('.draggable')).map(b=>{
      const r = b.getBoundingClientRect(), w = workspace.getBoundingClientRect();
      return {tipo: displayName(b.dataset.type), x: Math.round(r.left - w.left), y: Math.round(r.top - w.top)};
    });
    const teacherF = document.getElementById('teacherFeedback').value || '';
    const text = `Relatório: Layout de Armazém\nAluno: ${nome}\nNota automática: ${out.score}/100\nObservações:\n- ${out.messages.join('\n- ')}\n\nPosições dos itens:\n${blocks.map(bb=>`* ${bb.tipo} @ x:${bb.x}, y:${bb.y}`).join('\n')}\n\nFeedback do professor:\n${teacherF}\n\n(Referência: material didático fornecido sobre layout e endereçamento.)`;
    const blob = new Blob([text], {type:'text/plain;charset=utf-8'});
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a'); a.href = url; a.download = `${nome}_relatorio_layout.txt`; document.body.appendChild(a); a.click(); a.remove(); URL.revokeObjectURL(url);
  });

  // accessibility: allow adding blocks via double-click in workspace (for mobile)
  workspace.addEventListener('dblclick', e=>{
    const type = prompt('Qual setor deseja adicionar? (recebimento, armazenagem, picking, expedicao, escritorio, seguranca, corredor)');
    if(!type) return;
    const rect = workspace.getBoundingClientRect();
    const x = e.clientX - rect.left; const y = e.clientY - rect.top;
    createBlock(type.toLowerCase(), x-60, y-30);
  });

  // initial hint blocks to help students (optional)
  // createBlock('docas', 20, 8); // dock already visually present
</script>
</body>
</html>
