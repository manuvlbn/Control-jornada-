#index
index
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Control Jornada</title>
<style>
*{box-sizing:border-box;font-family:system-ui,-apple-system,Segoe UI,Roboto,sans-serif}
body{margin:0;background:#f1f5f9;color:#0f172a;padding:16px}
header{background:#0f172a;color:#fff;border-radius:16px;padding:16px}
header h1{margin:0;font-size:22px}
header p{margin:6px 0 0;opacity:.8;font-size:13px}
.card{background:#fff;border-radius:16px;padding:16px;margin-top:12px;box-shadow:0 2px 10px rgba(0,0,0,.06)}
.row{display:flex;gap:8px;flex-wrap:wrap}
button{border:0;border-radius:999px;padding:12px 16px;font-weight:700;cursor:pointer}
.btn-main{background:#22c55e;color:#fff;font-size:16px;flex:1}
.btn-stop{background:#ef4444;color:#fff;font-size:16px;flex:1}
.btn-sec{background:#e2e8f0}
.btn-dark{background:#0f172a;color:#fff}
input,select{padding:10px;border:1px solid #cbd5e1;border-radius:10px;width:100%}
table{width:100%;border-collapse:collapse;margin-top:10px}
th,td{padding:8px;text-align:left;font-size:13px;border-bottom:1px solid #e2e8f0}
th{background:#f8fafc}
.small{font-size:12px;color:#64748b}
.badge{background:#dcfce7;color:#166534;padding:4px 8px;border-radius:999px;font-size:12px;font-weight:700}
.live{font-size:28px;font-weight:800}
@media print{body{background:#fff} button,.no-print{display:none!important} .card{box-shadow:none;border:1px solid #ddd}}
</style>
</head>
<body>
<header>
<h1>🕒 Control Jornada</h1>
<p id="saveStatus">✓ Guardado automático</p>
<p>Hoy: <b id="todayLabel"></b> <span class="badge" id="todayState">Sin fichar</span></p>
<div class="live" id="liveTimer">00:00:00</div>
<p class="small">Tiempo trabajado hoy en vivo</p>
</header>
<div class="card">
<div class="row">
<button class="btn-main" onclick="fichar('entrada')">▶ Fichar entrada</button>
<button class="btn-stop" onclick="fichar('salida')">■ Fichar salida</button>
<button class="btn-sec" onclick="fichar('comida')">🍽 Comida</button>
</div>
<div class="row" style="margin-top:10px">
<button class="btn-sec" onclick="cambiarSemana(-1)">◀ Semana anterior</button>
<button class="btn-sec" onclick="irHoy()">📅 Hoy</button>
<button class="btn-sec" onclick="cambiarSemana(1)">Semana siguiente ▶</button>
<button class="btn-sec" onclick="copiarSemanaAnterior()">📋 Copiar semana anterior</button>
</div>
</div>
<div class="card">
<h3 style="margin:0">Semana del <span id="weekLabel"></span></h3>
<p class="small">Edita la hora si te equivocas, se guarda solo.</p>
<table>
<thead><tr><th>Día</th><th>Entrada</th><th>Salida</th><th>Comida</th><th>Incidencia</th><th>Total</th></tr></thead>
<tbody id="tbody"></tbody>
</table>
<p><b>Total semana: <span id="totalSemana">0h 00m</span></b></p>
</div>
<div class="card no-print">
<h3 style="margin:0">Configuración</h3>
<div class="row" style="margin-top:10px">
<div style="flex:1"><label class="small">Hora entrada habitual</label><input id="cfgEntrada" value="08:00" onchange="guardarCfg()"></div>
<div style="flex:1"><label class="small">Hora salida habitual</label><input id="cfgSalida" value="16:00" onchange="guardarCfg()"></div>
<div style="flex:1"><label class="small">Minutos comida</label><input id="cfgComida" type="number" value="30" onchange="guardarCfg()"></div>
</div>
<div class="row" style="margin-top:12px">
<button class="btn-dark" onclick="exportCSV()">⬇ Exportar CSV</button>
<button class="btn-sec" onclick="window.print()">🖨 PDF / Imprimir</button>
<button class="btn-sec" onclick="descargarBackup()">⬇ Copia JSON</button>
<button class="btn-sec" onclick="document.getElementById('fileRestore').click()">⬆ Restaurar copia</button>
<input type="file" id="fileRestore" hidden accept=".json" onchange="restaurarBackup(event)">
<button class="btn-sec" onclick="borrarTodo()">🗑 Borrar todo</button>
</div>
<p class="small">La copia JSON es vital: si borras el caché del móvil sin copia, pierdes los datos.</p>
</div>
<script>
let datos = JSON.parse(localStorage.getItem('jornada')||'{}');
let cfg = JSON.parse(localStorage.getItem('jornada_cfg')||'{"entrada":"08:00","salida":"16:00","comida":30}');
let fechaBase = new Date();
function fmtFecha(d){return d.toISOString().slice(0,10)}
function horaAHoy(h){if(!h) return null; let [hh,mm]=h.split(':'); let d=new Date(); d.setHours(hh,mm,0,0); return d}
function minutosEntre(a,b){if(!a||!b) return 0; let da=horaAHoy(a), db=horaAHoy(b); return Math.max(0, Math.round((db-da)/60000));}
function fmtMin(m){let h=Math.floor(m/60), mm=m%60; return h+'h '+String(mm).padStart(2,'0')+'m'}
function lunesDe(d){let x=new Date(d); let dia=(x.getDay()+6)%7; x.setDate(x.getDate()-dia); x.setHours(0,0,0,0); return x}
function guardar(){localStorage.setItem('jornada',JSON.stringify(datos)); localStorage.setItem('jornada_cfg',JSON.stringify(cfg)); let el=document.getElementById('saveStatus'); el.textContent='✓ Guardado automático '+new Date().toLocaleTimeString('es-ES',{hour:'2-digit',minute:'2-digit'}); render();}
function guardarCfg(){cfg.entrada=document.getElementById('cfgEntrada').value; cfg.salida=document.getElementById('cfgSalida').value; cfg.comida=parseInt(document.getElementById('cfgComida').value||30); guardar();}
function fichar(tipo){
let hoy=fmtFecha(new Date()); if(!datos[hoy]) datos[hoy]={entrada:'',salida:'',comida:'',incidencia:'Trabajo'};
let ahora=new Date().toLocaleTimeString('es-ES',{hour:'2-digit',minute:'2-digit'});
if(tipo==='entrada') datos[hoy].entrada=ahora;
if(tipo==='salida') datos[hoy].salida=ahora;
if(tipo==='comida') datos[hoy].comida=ahora;
guardar(); alert('Fichado '+tipo+' a las '+ahora);
}
function cambiarSemana(n){fechaBase.setDate(fechaBase.getDate()+(n*7)); render();}
function irHoy(){fechaBase=new Date(); render();}
function copiarSemanaAnterior(){
let lunes=lunesDe(fechaBase);
for(let i=0;i<5;i++){ let dest=new Date(lunes); dest.setDate(dest.getDate()+i); let orig=new Date(dest); orig.setDate(orig.getDate()-7); let k1=fmtFecha(orig), k2=fmtFecha(dest); if(datos[k1]) datos[k2]={...datos[k1]}; }
guardar(); alert('Semana copiada');
}
function render(){
document.getElementById('cfgEntrada').value=cfg.entrada;
document.getElementById('cfgSalida').value=cfg.salida;
document.getElementById('cfgComida').value=cfg.comida;
let hoy=new Date(); document.getElementById('todayLabel').textContent=hoy.toLocaleDateString('es-ES',{weekday:'long',day:'numeric',month:'long'});
let hoyKey=fmtFecha(hoy); let dHoy=datos[hoyKey];
document.getElementById('todayState').textContent=dHoy&&dHoy.entrada? (dHoy.salida? 'Jornada terminada':'Trabajando') : 'Sin fichar';
let lunes=lunesDe(fechaBase); document.getElementById('weekLabel').textContent=lunes.toLocaleDateString('es-ES',{day:'numeric',month:'long'});
let tbody=document.getElementById('tbody'); tbody.innerHTML=''; let totalSem=0;
let dias=['Lunes','Martes','Miércoles','Jueves','Viernes','Sábado','Domingo'];
for(let i=0;i<7;i++){ let d=new Date(lunes); d.setDate(d.getDate()+i); let k=fmtFecha(d); let r=datos[k]||{entrada:'',salida:'',comida:'',incidencia:'Trabajo'};
let total=0; if(r.incidencia==='Trabajo' && r.entrada && r.salida){ total=minutosEntre(r.entrada,r.salida) - (r.comida? parseInt(cfg.comida||0):0); total=Math.max(0,total); }
if(r.incidencia==='Trabajo') totalSem+=total;
let tr=document.createElement('tr'); tr.innerHTML='<td>'+dias[i]+'<br><span class="small">'+d.toLocaleDateString('es-ES',{day:'numeric',month:'short'})+'</span></td>'
+'<td><input type="time" value="'+r.entrada+'" onchange="editar(\''+k+'\',\'entrada\',this.value)"></td>'
+'<td><input type="time" value="'+r.salida+'" onchange="editar(\''+k+'\',\'salida\',this.value)"></td>'
+'<td><input type="time" value="'+r.comida+'" onchange="editar(\''+k+'\',\'comida\',this.value)"></td>'
+'<td><select onchange="editar(\''+k+'\',\'incidencia\',this.value)"><option '+(r.incidencia==='Trabajo'?'selected':'')+'>Trabajo</option><option '+(r.incidencia==='Festivo'?'selected':'')+'>Festivo</option><option '+(r.incidencia==='Vacaciones'?'selected':'')+'>Vacaciones</option><option '+(r.incidencia==='Baja'?'selected':'')+'>Baja</option><option '+(r.incidencia==='Permiso'?'selected':'')+'>Permiso</option></select></td>'
+'<td>'+(r.incidencia!=='Trabajo'? r.incidencia : fmtMin(total))+'</td>';
tbody.appendChild(tr);
}
document.getElementById('totalSemana').textContent=fmtMin(totalSem);
}
function editar(fecha,campo,valor){ if(!datos[fecha]) datos[fecha]={entrada:'',salida:'',comida:'',incidencia:'Trabajo'}; datos[fecha][campo]=valor; guardar(); }
function exportCSV(){
let filas=[['Fecha','Dia','Entrada','Salida','Comida','Incidencia','Total']];
Object.keys(datos).sort().forEach(k=>{ let r=datos[k]; let t=(r.entrada&&r.salida&&r.incidencia==='Trabajo')? fmtMin(Math.max(0,minutosEntre(r.entrada,r.salida)-(r.comida?cfg.comida:0))) : r.incidencia; filas.push([k,'',r.entrada,r.salida,r.comida,r.incidencia,t]); });
let csv=filas.map(f=>f.join(';')).join('\n'); let blob=new Blob(['\ufeff'+csv],{type:'text/csv'}); let a=document.createElement('a'); a.href=URL.createObjectURL(blob); a.download='control-jornada.csv'; a.click();
}
function descargarBackup(){ let blob=new Blob([JSON.stringify({datos,cfg})],{type:'application/json'}); let a=document.createElement('a'); a.href=URL.createObjectURL(blob); a.download='copia-jornada-'+fmtFecha(new Date())+'.json'; a.click(); }
function restaurarBackup(e){ let f=e.target.files[0]; if(!f) return; let rd=new FileReader(); rd.onload=()=>{ try{ let j=JSON.parse(rd.result); datos=j.datos||j; cfg=j.cfg||cfg; guardar(); alert('Copia restaurada'); }catch(err){ alert('Archivo no válido'); } }; rd.readAsText(f); }
function borrarTodo(){ if(confirm('¿Borrar todos los datos? Haz primero una copia JSON')){ datos={}; guardar(); } }
function tick(){
let hoyKey=fmtFecha(new Date()); let r=datos[hoyKey]; let el=document.getElementById('liveTimer');
if(r && r.entrada && !r.salida){ let diff=Date.now()-horaAHoy(r.entrada).getTime(); if(diff>0){ let s=Math.floor(diff/1000); let hh=String(Math.floor(s/3600)).padStart(2,'0'), mm=String(Math.floor((s%3600)/60)).padStart(2,'0'), ss=String(s%60).padStart(2,'0'); el.textContent=hh+':'+mm+':'+ss; return; } }
if(r && r.entrada && r.salida){ el.textContent=fmtMin(Math.max(0,minutosEntre(r.entrada,r.salida)-(r.comida?cfg.comida:0))); return; }
el.textContent='00:00:00';
}
render(); setInterval(tick,1000); tick();
</script>
</body>
</html>
