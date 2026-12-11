<!DOCTYPE html>
<html lang="pt">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Florian POS</title>
<script src="https://unpkg.com/html5-qrcode@2.3.8/html5-qrcode.min.js"></script>
<style>
*{box-sizing:border-box;font-family:Arial,sans-serif}body{margin:0;background:#eef2f7;color:#172033}
button,input,select,textarea{font:inherit}button{cursor:pointer;border:0;border-radius:9px;padding:11px 14px;font-weight:bold}
input,select,textarea{width:100%;padding:11px;margin:5px 0;border:1px solid #d5dde8;border-radius:9px}
.hidden{display:none!important}.login{max-width:430px;margin:45px auto;background:#fff;padding:28px;border-radius:18px;box-shadow:0 10px 30px #0002}
.logo{font-size:28px;font-weight:900;color:#102a56}.logo span{color:#f5b800}
.top{background:#102a56;color:#fff;padding:13px 18px;display:flex;justify-content:space-between;align-items:center;position:sticky;top:0;z-index:10}
.pay{background:#ffc400;color:#111;padding:7px 11px;border-radius:20px;font-weight:bold;font-size:13px}
.layout{display:grid;grid-template-columns:215px 1fr 360px;min-height:calc(100vh - 64px)}
.side{background:#fff;padding:15px;border-right:1px solid #dde5ef}.side button{width:100%;text-align:left;background:transparent;margin:3px 0}
.side button:hover,.side button.active{background:#eaf1ff;color:#0b57d0}.main{padding:18px}
.cart{background:#fff;border-left:1px solid #dde5ef;padding:18px;position:sticky;top:64px;height:calc(100vh - 64px);overflow:auto}
.card{background:#fff;border:1px solid #dde5ef;border-radius:15px;padding:16px;margin-bottom:15px}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(175px,1fr));gap:13px}
.prod{background:#fff;border:1px solid #dde5ef;border-radius:15px;padding:15px}.price{font-size:21px;font-weight:900;color:#078a4b}
.primary{background:#0b57d0;color:#fff}.green{background:#00a859;color:#fff}.orange{background:#ff7a00;color:#fff}
.gray{background:#edf1f6}.yellow{background:#ffc400}.danger{background:#ffe1e1;color:#a40000}.whatsapp{background:#25d366;color:#fff}
.row{display:flex;gap:9px}.row>*{flex:1}.badge{background:#eaf1ff;color:#0b57d0;padding:3px 8px;border-radius:20px;font-size:12px;font-weight:bold}
.small{font-size:13px;color:#68778d}.total{font-size:32px;font-weight:900}
.item{display:flex;justify-content:space-between;padding:10px 0;border-bottom:1px solid #edf1f6}
.stats{display:grid;grid-template-columns:repeat(4,1fr);gap:12px;margin-bottom:15px}
.stat{background:#fff;padding:16px;border-radius:14px;border:1px solid #dde5ef}.stat b{font-size:23px}
table{width:100%;border-collapse:collapse}th,td{padding:9px;border-bottom:1px solid #edf1f6;text-align:left}
@media(max-width:1050px){.layout{grid-template-columns:180px 1fr}.cart{grid-column:1/-1;position:static;height:auto}}
@media(max-width:700px){.layout{display:block}.side{display:flex;overflow:auto}.side button{white-space:nowrap}.pay{display:none}.stats{grid-template-columns:1fr 1fr}}
@media print{body *{visibility:hidden}#printArea,#printArea *{visibility:visible}#printArea{position:absolute;left:0;top:0;font-family:monospace;white-space:pre-wrap}}
</style>
</head>
<body>

<div id="loginScreen" class="login">
<div class="logo">FLORIAN <span>POS</span></div>
<p class="small">Business & Services<br>CellShop • Electroferragem • Reparação</p>
<label>Loja</label><select id="loginStore"></select>
<label>Utilizador</label>
<select id="loginUser">
<option value="1234">Dono - Florian</option>
<option value="1111">Vendedor Castro</option>
<option value="2222">Vendedor Bobole</option>
</select>
<label>PIN</label><input id="pin" type="password" inputmode="numeric" maxlength="4" placeholder="PIN">
<button class="primary" style="width:100%" onclick="login()">Entrar</button>
<p class="small">Dono: 1234 | Castro: 1111 | Bobole: 2222</p>
<p><b>M-Pesa:</b> 851718069<br><b>e-Mola:</b> 864556114</p>
</div>

<div id="app" class="hidden">
<header class="top">
<div class="logo" style="color:#fff">FLORIAN <span>POS</span></div>
<div class="pay">M-Pesa 851718069 | e-Mola 864556114</div>
<div><b id="storeName"></b><br><span id="userName" class="small" style="color:#dbe7ff"></span></div>
</header>

<div class="layout">
<nav class="side">
<button class="active" onclick="showPage('sale',this)">🛒 Vender</button>
<button onclick="showPage('products',this)">📦 Produtos</button>
<button onclick="showPage('stores',this)">🏪 Lojas</button>
<button onclick="showPage('repair',this)">🔧 Reparações</button>
<button onclick="showPage('customers',this)">👥 Clientes / Fiado</button>
<button onclick="showPage('history',this)">🧾 Vendas</button>
<button onclick="showPage('expenses',this)">💸 Despesas</button>
<button onclick="showPage('reports',this)">📊 Relatórios</button>
<button onclick="showPage('settings',this)">⚙️ Definições</button>
<hr><button onclick="location.reload()">🚪 Sair</button>
</nav>

<main class="main">
<section id="page-sale">
<div class="stats">
<div class="stat"><span class="small">Vendas hoje nesta loja</span><br><b id="todaySales">0 MT</b></div>
<div class="stat"><span class="small">Nº de vendas</span><br><b id="todayCount">0</b></div>
<div class="stat"><span class="small">Reparações abertas</span><br><b id="openRepairs">0</b></div>
<div class="stat"><span class="small">Stock baixo</span><br><b id="lowStock">0</b></div>
</div>
<div class="card">
<label><b>Loja atual</b></label><select id="activeStore" onchange="switchStore(this.value)"></select>
<div class="row">
<input id="search" placeholder="Pesquisar ou passar código de barras..." oninput="renderProducts()">
<select id="categoryFilter" onchange="renderProducts()">
<option value="">Todas categorias</option><option>Telemóveis</option><option>Acessórios</option>
<option>Reparação</option><option>Ferramentas</option><option>Material Elétrico</option>
<option>Electrodomésticos</option><option>Outros</option></select></div>
<div class="row">
<button id="retailBtn" class="primary" onclick="setMode('retalho')">Retalho</button>
<button id="wholesaleBtn" class="gray" onclick="setMode('grosso')">Grosso</button>
<button class="yellow" onclick="startScanner()">📷 Câmara / QR</button>
<button class="green" onclick="showPage('products')">＋ Produto</button></div>
<div id="reader" class="hidden"></div>
<p class="small">Pistola: clica na pesquisa, passa o código e prime Enter.</p>
</div>
<div id="productGrid" class="grid"></div>
</section>

<section id="page-products" class="hidden">
<div class="card"><h2>＋ Adicionar produto ou serviço</h2>
<p class="small">Vai entrar na loja: <b class="currentStore"></b></p>
<input id="pName" placeholder="Nome do produto/serviço">
<div class="row"><input id="pRetail" type="number" placeholder="Preço retalho MT">
<input id="pWholesale" type="number" placeholder="Preço grosso MT"></div>
<div class="row"><input id="pCost" type="number" placeholder="Preço de compra MT">
<input id="pStock" type="number" placeholder="Stock">
<input id="pMinStock" type="number" placeholder="Stock mínimo"></div>
<div class="row"><select id="pCategory">
<option>Telemóveis</option><option>Acessórios</option><option>Reparação</option>
<option>Ferramentas</option><option>Material Elétrico</option><option>Electrodomésticos</option><option>Outros</option>
</select><input id="pCode" placeholder="Código de barras"></div>
<button class="green" style="width:100%" onclick="addProduct()">Guardar produto</button></div>

<div class="card"><h3>Transferir stock entre lojas</h3>
<select id="transferProduct"></select>
<div class="row"><select id="transferTo"></select>
<input id="transferQty" type="number" placeholder="Quantidade"></div>
<button class="orange" onclick="transferStock()">Transferir</button></div>

<div class="card"><h3>Produtos desta loja</h3><div id="productTable"></div></div>
</section>

<section id="page-stores" class="hidden">
<div class="card"><h2>🏪 Adicionar nova loja</h2>
<input id="newStoreName" placeholder="Nome da loja, ex: MATOLA - CellShop">
<input id="newStoreAddress" placeholder="Endereço / localização">
<input id="newStorePhone" placeholder="Telefone da loja">
<button class="green" onclick="addStore()">＋ Adicionar loja</button></div>
<div class="card"><h3>Todas as lojas</h3><div id="storeTable"></div></div>
</section>

<section id="page-repair" class="hidden">
<div class="card"><h2>🔧 Nova reparação</h2>
<p class="small">Loja: <b class="currentStore"></b></p>
<div class="row"><input id="rClient" placeholder="Nome do cliente">
<input id="rPhone" placeholder="Telefone / WhatsApp"></div>
<div class="row"><select id="rType"><option>Telemóvel</option><option>TV</option>
<option>Electrodoméstico</option><option>Ferramenta elétrica</option><option>Outro</option></select>
<input id="rModel" placeholder="Marca e modelo"></div>
<textarea id="rProblem" placeholder="Problema"></textarea>
<div class="row"><input id="rPrice" type="number" placeholder="Valor total MT">
<input id="rDeposit" type="number" placeholder="Sinal MT">
<input id="rDeadline" placeholder="Prazo"></div>
<button class="green" style="width:100%" onclick="addRepair()">Registar reparação</button></div>
<div id="repairList"></div>
</section>

<section id="page-customers" class="hidden">
<div class="card"><h2>👥 Novo cliente</h2>
<div class="row"><input id="cName" placeholder="Nome"><input id="cPhone" placeholder="Telefone / WhatsApp"></div>
<button class="green" onclick="addCustomer()">Guardar cliente</button></div>
<div class="card"><h3>Clientes e fiado</h3><div id="customerTable"></div></div>
</section>

<section id="page-history" class="hidden">
<div class="card"><h2>Histórico de vendas</h2>
<select id="historyFilter" onchange="renderSales()">
<option value="current">Somente loja atual</option><option value="all">Todas as lojas</option></select>
<div id="salesTable"></div></div>
</section>

<section id="page-expenses" class="hidden">
<div class="card"><h2>💸 Nova despesa</h2>
<p class="small">Loja: <b class="currentStore"></b></p>
<input id="eName" placeholder="Descrição"><input id="eValue" type="number" placeholder="Valor MT">
<button class="orange" onclick="addExpense()">Guardar despesa</button></div>
<div class="card"><div id="expenseTable"></div></div>
</section>

<section id="page-reports" class="hidden">
<div class="card"><h2>📊 Relatório por loja</h2><div id="reportBox"></div>
<button class="primary" onclick="exportCSV()">Exportar Excel/CSV</button>
<button class="gray" onclick="backup()">Cópia de segurança</button>
<p class="small">Restaurar cópia:</p><input type="file" accept=".json" onchange="restoreBackup(event)">
</div></section>

<section id="page-settings" class="hidden">
<div class="card"><h2>⚙️ Impressora e gaveta</h2>
<label>Largura do recibo</label>
<select id="receiptWidth"><option value="80">80 mm</option><option value="58">58 mm</option></select>
<label><input type="checkbox" id="autoPrint" style="width:auto"> Imprimir após venda</label><br>
<label><input type="checkbox" id="autoDrawer" style="width:auto"> Abrir gaveta após venda em dinheiro</label>
<p class="small">A gaveta deve estar ligada à impressora térmica e ativada no controlador da impressora no Windows.</p>
<button class="primary" onclick="saveSettings()">Guardar</button>
<button class="yellow" onclick="testPrinter()">Testar impressora/gaveta</button></div>
</section>
</main>

<aside class="cart">
<h2>🧾 Nova venda</h2>
<p class="small">Loja: <b class="currentStore"></b><br>Preço: <b id="modeLabel">Retalho</b></p>
<div id="cartItems"></div><hr>
<label class="small">Desconto MT</label><input id="discount" type="number" value="0" oninput="renderCart()">
<div class="small">Total</div><div class="total" id="cartTotal">0 MT</div>
<input id="customer" placeholder="Nome do cliente">
<input id="customerPhone" placeholder="WhatsApp, ex: 84xxxxxxx">
<select id="payment"><option>Cash</option><option>M-Pesa - 851718069</option>
<option>e-Mola - 864556114</option><option>Cartão</option><option>Fiado</option></select>
<input id="paid" type="number" placeholder="Valor recebido" oninput="renderCart()">
<p><b id="change"></b></p>
<button class="green" style="width:100%;font-size:18px" onclick="finishSale()">Finalizar venda</button>
<button class="gray" style="width:100%;margin-top:8px" onclick="cart=[];renderCart()">Limpar carrinho</button>
<div id="lastReceiptBox" class="hidden" style="margin-top:15px">
<h3>Último recibo</h3>
<button class="primary" style="width:100%" onclick="printLastReceipt()">🖨️ Imprimir</button>
<button class="whatsapp" style="width:100%;margin-top:7px" onclick="sendWhatsApp()">Enviar WhatsApp</button>
<button class="gray" style="width:100%;margin-top:7px" onclick="sendSMS()">Enviar SMS</button>
<button class="gray" style="width:100%;margin-top:7px" onclick="sendEmail()">Enviar e-mail</button>
</div></aside>
</div></div>
<pre id="printArea" class="hidden"></pre>

<script>
const MPESA="851718069",EMOLA="864556114";
const USERS={"1234":"Dono - Florian","1111":"Vendedor Castro","2222":"Vendedor Bobole"};
let stores=JSON.parse(localStorage.getItem("florian_stores")||"null")||[
{id:"castro",name:"CASTRO - CellShop",address:"Castro",phone:""},
{id:"bobole",name:"BOBOLE - Electroferragem",address:"Bobole",phone:""}];
let storeId=localStorage.getItem("florian_storeId")||stores[0].id;
let user="",mode="retalho",cart=[],lastSale=null;
let products=JSON.parse(localStorage.getItem("florian_products")||"[]");
let sales=JSON.parse(localStorage.getItem("florian_sales")||"[]");
let repairs=JSON.parse(localStorage.getItem("florian_repairs")||"[]");
let customers=JSON.parse(localStorage.getItem("florian_customers")||"[]");
let expenses=JSON.parse(localStorage.getItem("florian_expenses")||"[]");
let settings=JSON.parse(localStorage.getItem("florian_settings")||'{"width":"80","autoPrint":false,"autoDrawer":false}');
/* Compatibilidade com produtos antigos guardados pelo nome da loja */
products.forEach(p=>{if(!p.storeId){const s=stores.find(x=>x.name===p.store);p.storeId=s?s.id:stores[0].id}});
sales.forEach(s=>{if(!s.storeId){const x=stores.find(y=>y.name===s.store);s.storeId=x?x.id:stores[0].id}});
repairs.forEach(r=>{if(!r.storeId){const x=stores.find(y=>y.name===r.store);r.storeId=x?x.id:stores[0].id}});
expenses.forEach(e=>{if(!e.storeId){const x=stores.find(y=>y.name===e.store);e.storeId=x?x.id:stores[0].id}});

function currentStore(){return stores.find(s=>s.id===storeId)||stores[0]}
function storeNameById(id){const s=stores.find(x=>x.id===id);return s?s.name:"Loja removida"}
function save(){localStorage.setItem("florian_stores",JSON.stringify(stores));
localStorage.setItem("florian_storeId",storeId);
localStorage.setItem("florian_products",JSON.stringify(products));
localStorage.setItem("florian_sales",JSON.stringify(sales));
localStorage.setItem("florian_repairs",JSON.stringify(repairs));
localStorage.setItem("florian_customers",JSON.stringify(customers));
localStorage.setItem("florian_expenses",JSON.stringify(expenses));
localStorage.setItem("florian_settings",JSON.stringify(settings))}
function money(v){return Number(v||0).toLocaleString("pt-MZ")+" MT"}
function esc(t){return String(t??"").replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#039;"}[c]))}
function fillStoreSelects(){
const options=stores.map(s=>`<option value="${s.id}">${esc(s.name)}</option>`).join("");
loginStore.innerHTML=options;activeStore.innerHTML=options;transferTo.innerHTML=options;
loginStore.value=storeId;activeStore.value=storeId;
}
function login(){
if(pin.value!==loginUser.value)return alert("PIN incorreto.");
user=USERS[pin.value];storeId=loginStore.value;
loginScreen.classList.add("hidden");app.classList.remove("hidden");
receiptWidth.value=settings.width;autoPrint.checked=settings.autoPrint;autoDrawer.checked=settings.autoDrawer;
save();renderAll();setTimeout(()=>search.focus(),300);
}
function switchStore(id){storeId=id;cart=[];save();renderAll()}
function addStore(){
const name=newStoreName.value.trim();if(!name)return alert("Escreve o nome da loja.");
if(stores.some(s=>s.name.toLowerCase()===name.toLowerCase()))return alert("Esta loja já existe.");
stores.push({id:"loja"+Date.now(),name,address:newStoreAddress.value.trim(),phone:newStorePhone.value.trim()});
newStoreName.value=newStoreAddress.value=newStorePhone.value="";save();renderAll();alert("Loja adicionada: "+name);
}
function editStore(id){const s=stores.find(x=>x.id===id);
const name=prompt("Nome da loja",s.name);if(name===null||!name.trim())return;
const address=prompt("Endereço",s.address||"");if(address===null)return;
const phone=prompt("Telefone",s.phone||"");if(phone===null)return;
s.name=name.trim();s.address=address;s.phone=phone;save();renderAll();}
function deleteStore(id){
if(stores.length<=1)return alert("Tem de existir pelo menos uma loja.");
if(!confirm("Apagar esta loja? Os registos antigos ficam guardados."))return;
stores=stores.filter(s=>s.id!==id);if(storeId===id)storeId=stores[0].id;cart=[];save();renderAll();}
function showPage(page,btn){
["sale","products","stores","repair","customers","history","expenses","reports","settings"]
.forEach(p=>document.getElementById("page-"+p).classList.toggle("hidden",p!==page));
if(btn){document.querySelectorAll(".side button").forEach(b=>b.classList.remove("active"));btn.classList.add("active")}
renderAll();}
function setMode(m){mode=m;renderAll()}
function storeProducts(){return products.filter(p=>p.storeId===storeId)}
function renderAll(){
fillStoreSelects();storeName.textContent=currentStore().name;userName.textContent=user;
document.querySelectorAll(".currentStore").forEach(e=>e.textContent=currentStore().name);
modeLabel.textContent=mode==="retalho"?"Retalho":"Grosso";
retailBtn.className=mode==="retalho"?"primary":"gray";
wholesaleBtn.className=mode==="grosso"?"orange":"gray";
renderProducts();renderCart();renderProductTable();renderStores();renderRepairs();
renderCustomers();renderSales();renderExpenses();renderStats();}
function renderStores(){
storeTable.innerHTML=`<table><tr><th>Loja</th><th>Endereço</th><th>Telefone</th><th>Vendas</th><th>Ações</th></tr>
${stores.map(s=>`<tr><td><b>${esc(s.name)}</b>${s.id===storeId?' <span class="badge">Atual</span>':""}</td>
<td>${esc(s.address||"-")}</td><td>${esc(s.phone||"-")}</td>
<td>${money(sales.filter(x=>x.storeId===s.id).reduce((a,x)=>a+x.total,0))}</td>
<td><button class="primary" onclick="switchStore('${s.id}')">Usar</button>
<button class="gray" onclick="editStore('${s.id}')">Editar</button>
<button class="danger" onclick="deleteStore('${s.id}')">Apagar</button></td></tr>`).join("")}</table>`;}
function renderProducts(){
const q=(search.value||"").trim().toLowerCase(),cat=categoryFilter.value;
const list=storeProducts().filter(p=>(!q||p.name.toLowerCase().includes(q)||String(p.code).toLowerCase().includes(q))&&(!cat||p.category===cat));
productGrid.innerHTML=list.length?list.map(p=>{const price=mode==="retalho"?p.retail:p.wholesale;
return `<div class="prod"><span class="badge">${esc(p.category)}</span><h3>${esc(p.name)}</h3>
<div class="price">${money(price)}</div><p class="small">${p.category==="Reparação"?"Serviço":"Stock: "+p.stock}<br>Código: ${esc(p.code)}</p>
<button class="primary" style="width:100%" onclick="addCart('${p.id}')">＋ Adicionar</button></div>`}).join("")
:`<div class="card">Sem produtos nesta loja. Vai a <b>Produtos</b> e adiciona.</div>`;}
function addProduct(){
if(!pName.value.trim()||!+pRetail.value)return alert("Preenche nome e preço de retalho.");
products.push({id:Date.now().toString(),storeId,store:currentStore().name,name:pName.value.trim(),
retail:+pRetail.value,wholesale:+pWholesale.value||+pRetail.value,cost:+pCost.value||0,
stock:+pStock.value||0,minStock:+pMinStock.value||3,category:pCategory.value,
code:pCode.value.trim()||"FL"+Math.floor(100000+Math.random()*900000)});
save();pName.value=pRetail.value=pWholesale.value=pCost.value=pStock.value=pMinStock.value=pCode.value="";
renderAll();alert("Produto guardado em "+currentStore().name);}
function renderProductTable(){
const list=storeProducts();
transferProduct.innerHTML=list.filter(p=>p.category!=="Reparação")
.map(p=>`<option value="${p.id}">${esc(p.name)} - stock ${p.stock}</option>`).join("");
productTable.innerHTML=list.length?`<table><tr><th>Produto</th><th>Categoria</th><th>Retalho</th><th>Grosso</th><th>Stock</th><th>Ações</th></tr>
${list.map(p=>`<tr><td><b>${esc(p.name)}</b><br><span class="small">${esc(p.code)}</span></td>
<td>${esc(p.category)}</td><td>${money(p.retail)}</td><td>${money(p.wholesale)}</td>
<td>${p.category==="Reparação"?"Serviço":p.stock}</td>
<td><button class="gray" onclick="editProduct('${p.id}')">Editar</button>
<button class="danger" onclick="deleteProduct('${p.id}')">Apagar</button></td></tr>`).join("")}</table>`
:"<p class='small'>Sem produtos nesta loja.</p>";}
function transferStock(){
const p=products.find(x=>x.id===transferProduct.value),qty=+transferQty.value,to=transferTo.value;
if(!p||!qty)return alert("Escolhe produto e quantidade.");
if(to===storeId)return alert("Escolhe outra loja de destino.");
if(qty>p.stock)return alert("Quantidade maior que o stock.");
p.stock-=qty;
let dest=products.find(x=>x.storeId===to&&x.code===p.code);
if(dest)dest.stock+=qty;
else products.push({...p,id:Date.now().toString(),storeId:to,store:storeNameById(to),stock:qty});
save();transferQty.value="";renderAll();alert("Stock transferido para "+storeNameById(to));}
function editProduct(id){const p=products.find(x=>x.id===id);
const name=prompt("Nome",p.name);if(name===null)return;
const retail=prompt("Preço retalho",p.retail);if(retail===null)return;
const wholesale=prompt("Preço grosso",p.wholesale);if(wholesale===null)return;
const stock=prompt("Stock",p.stock);if(stock===null)return;
p.name=name;p.retail=+retail||p.retail;p.wholesale=+wholesale||p.wholesale;p.stock=+stock||0;save();renderAll();}
function deleteProduct(id){if(confirm("Apagar produto?")){products=products.filter(p=>p.id!==id);save();renderAll()}}
function addCart(id){const p=products.find(x=>x.id===id);if(!p)return;
if(p.category!=="Reparação"&&p.stock<=0)return alert("Produto sem stock.");
const found=cart.find(x=>x.id===id);
if(found){if(p.category!=="Reparação"&&found.qty>=p.stock)return alert("Quantidade maior que o stock.");found.qty++}
else cart.push({...p,qty:1});renderCart();}
function changeQty(id,delta){const item=cart.find(x=>x.id===id);if(!item)return;
item.qty+=delta;if(item.qty<=0)cart=cart.filter(x=>x.id!==id);renderCart();}
function subtotal(){return cart.reduce((s,p)=>s+(mode==="retalho"?p.retail:p.wholesale)*p.qty,0)}
function total(){return Math.max(0,subtotal()-(+discount.value||0))}
function renderCart(){
cartItems.innerHTML=cart.length?cart.map(p=>{const price=mode==="retalho"?p.retail:p.wholesale;
return `<div class="item"><div><b>${esc(p.name)}</b><br><span class="small">${money(price)} × ${p.qty}</span><br>
<button class="gray" onclick="changeQty('${p.id}',-1)">−</button>
<button class="gray" onclick="changeQty('${p.id}',1)">＋</button></div><b>${money(price*p.qty)}</b></div>`}).join("")
:"<p class='small'>Carrinho vazio.</p>";
cartTotal.textContent=money(total());
const paidValue=+paid.value||0;
change.textContent=paidValue?"Troco: "+money(Math.max(0,paidValue-total())):"";}
function receiptText(s){return `FLORIAN BUSINESS & SERVICES
${s.store}
Recibo: ${s.id}
${new Date(s.date).toLocaleString("pt-MZ")}
Vendedor: ${s.user}
Cliente: ${s.client||"Consumidor final"}

${s.items.map(i=>`${i.name} x${i.qty}\n${money(i.price)} = ${money(i.price*i.qty)}`).join("\n")}

Subtotal: ${money(s.subtotal)}
Desconto: ${money(s.discount)}
TOTAL: ${money(s.total)}
Pagamento: ${s.payment}
Recebido: ${money(s.paid)}
Troco: ${money(s.change)}

M-Pesa: ${MPESA}
e-Mola: ${EMOLA}

Obrigado pela preferência!`}
function finishSale(){
if(!cart.length)return alert("Carrinho vazio.");
if(payment.value==="Fiado"&&!customer.value.trim())return alert("Para fiado, escreve o nome do cliente.");
cart.forEach(item=>{const p=products.find(x=>x.id===item.id);
if(p&&p.category!=="Reparação")p.stock=Math.max(0,p.stock-item.qty)});
const sale={id:"FL"+Date.now(),storeId,store:currentStore().name,user,
client:customer.value.trim(),phone:customerPhone.value.trim(),payment:payment.value,mode,
date:new Date().toISOString(),subtotal:subtotal(),discount:+discount.value||0,total:total(),
paid:+paid.value||total(),change:Math.max(0,(+paid.value||total())-total()),
items:cart.map(p=>({name:p.name,qty:p.qty,price:mode==="retalho"?p.retail:p.wholesale,cost:p.cost||0}))};
sales.push(sale);lastSale=sale;save();cart=[];discount.value=0;paid.value="";
lastReceiptBox.classList.remove("hidden");renderAll();alert(receiptText(sale));
if(settings.autoPrint)printLastReceipt();}
function printText(text,openDrawer=false){const area=document.getElementById("printArea");
area.textContent=(openDrawer?"\x1B\x70\x00\x19\xFA":"")+text+"\n\n\n";
area.style.width=settings.width+"mm";area.classList.remove("hidden");window.print();
setTimeout(()=>area.classList.add("hidden"),500);}
function printLastReceipt(){if(!lastSale)return alert("Ainda não existe recibo.");
printText(receiptText(lastSale),settings.autoDrawer&&lastSale.payment==="Cash");}
function cleanPhone(phone){let n=String(phone||"").replace(/\D/g,"");
if(n.startsWith("258"))return n;if(n.length===9)return "258"+n;return n;}
function sendWhatsApp(){if(!lastSale)return;const phone=cleanPhone(lastSale.phone||customerPhone.value);
const text=encodeURIComponent(receiptText(lastSale));
window.open(phone?`https://wa.me/${phone}?text=${text}`:`https://wa.me/?text=${text}`,"_blank");}
function sendSMS(){if(!lastSale)return;
location.href=`sms:${cleanPhone(lastSale.phone||customerPhone.value)}?&body=${encodeURIComponent(receiptText(lastSale))}`;}
function sendEmail(){if(!lastSale)return;
location.href=`mailto:?subject=${encodeURIComponent("Recibo Florian "+lastSale.id)}&body=${encodeURIComponent(receiptText(lastSale))}`;}
function addRepair(){
if(!rClient.value.trim()||!rPhone.value.trim())return alert("Preenche cliente e telefone.");
repairs.push({id:"REP-"+Math.floor(1000+Math.random()*9000),storeId,store:currentStore().name,
client:rClient.value.trim(),phone:rPhone.value.trim(),type:rType.value,model:rModel.value.trim(),
problem:rProblem.value.trim(),price:+rPrice.value||0,deposit:+rDeposit.value||0,
deadline:rDeadline.value.trim(),status:"Recebido",date:new Date().toISOString()});
save();renderAll();alert("Reparação registada.");
rClient.value=rPhone.value=rModel.value=rProblem.value=rPrice.value=rDeposit.value=rDeadline.value="";}
function renderRepairs(){
const list=repairs.filter(r=>r.storeId===storeId).slice().reverse();
repairList.innerHTML=list.length?list.map(r=>`<div class="card">
<b>${r.id} — ${esc(r.client)} (${esc(r.phone)})</b> <span class="badge">${esc(r.status)}</span>
<p>${esc(r.type)} ${esc(r.model)}<br><span class="small">Problema: ${esc(r.problem)}<br>
Total: ${money(r.price)} | Sinal: ${money(r.deposit)} | Falta: ${money(r.price-r.deposit)}<br>
Prazo: ${esc(r.deadline||"-")} | Entrada: ${new Date(r.date).toLocaleString("pt-MZ")}</span></p>
<div class="row"><button class="gray" onclick="repairStatus('${r.id}','Em reparação')">Em reparação</button>
<button class="green" onclick="repairStatus('${r.id}','Pronto')">Pronto</button>
<button class="primary" onclick="repairStatus('${r.id}','Entregue')">Entregue</button></div>
<div class="row" style="margin-top:8px"><button class="yellow" onclick="printRepair('${r.id}')">Imprimir ficha</button>
<button class="whatsapp" onclick="whatsRepair('${r.id}')">WhatsApp cliente</button></div></div>`).join("")
:"<div class='card'>Sem reparações nesta loja.</div>";}
function repairStatus(id,status){const r=repairs.find(x=>x.id===id);r.status=status;save();renderAll();
if(status==="Pronto")alert("Reparação pronta. Liga ao cliente: "+r.phone);}
function repairText(r){return `FLORIAN BUSINESS & SERVICES
${r.store}
FICHA DE REPARAÇÃO ${r.id}
Data: ${new Date(r.date).toLocaleString("pt-MZ")}
Cliente: ${r.client}
Telefone: ${r.phone}
Aparelho: ${r.type} ${r.model}
Problema: ${r.problem}
Valor: ${money(r.price)}
Sinal: ${money(r.deposit)}
Falta: ${money(r.price-r.deposit)}
Prazo: ${r.deadline||"-"}
Estado: ${r.status}

M-Pesa: ${MPESA}
e-Mola: ${EMOLA}`}
function printRepair(id){printText(repairText(repairs.find(r=>r.id===id)))}
function whatsRepair(id){const r=repairs.find(x=>x.id===id);
window.open(`https://wa.me/${cleanPhone(r.phone)}?text=${encodeURIComponent(repairText(r))}`,"_blank");}
function addCustomer(){if(!cName.value.trim())return alert("Escreve o nome.");
customers.push({id:Date.now().toString(),name:cName.value.trim(),phone:cPhone.value.trim()});
save();cName.value=cPhone.value="";renderAll();}
function renderCustomers(){
customerTable.innerHTML=customers.length?`<table><tr><th>Cliente</th><th>Telefone</th><th>Fiado pendente</th></tr>
${customers.map(c=>{const debt=sales.filter(s=>s.payment==="Fiado"&&s.client.toLowerCase()===c.name.toLowerCase())
.reduce((a,s)=>a+s.total,0);
return `<tr><td>${esc(c.name)}</td><td>${esc(c.phone)}</td><td><b>${money(debt)}</b></td></tr>`}).join("")}</table>`
:"<p class='small'>Sem clientes registados.</p>";}
function renderSales(){
const all=historyFilter.value==="all";
const list=sales.filter(s=>all||s.storeId===storeId).slice().reverse();
salesTable.innerHTML=list.length?`<table><tr><th>Data</th><th>Loja</th><th>Produtos</th><th>Cliente</th><th>Pagamento</th><th>Total</th><th>Recibo</th></tr>
${list.map(s=>`<tr><td>${new Date(s.date).toLocaleString("pt-MZ")}</td><td>${esc(s.store)}</td>
<td>${s.items.map(i=>esc(i.name)+" x"+i.qty).join(", ")}</td><td>${esc(s.client||"-")}</td>
<td>${esc(s.payment)}</td><td><b>${money(s.total)}</b></td>
<td><button class="gray" onclick="reprintSale('${s.id}')">Imprimir</button></td></tr>`).join("")}</table>`
:"<p class='small'>Sem vendas.</p>";
let grand=0;
reportBox.innerHTML=`<table><tr><th>Loja</th><th>Vendas</th><th>Custos</th><th>Despesas</th><th>Resultado</th></tr>
${stores.map(st=>{const ss=sales.filter(s=>s.storeId===st.id);
const revenue=ss.reduce((a,s)=>a+s.total,0);
const cost=ss.reduce((a,s)=>a+s.items.reduce((x,i)=>x+(i.cost||0)*i.qty,0),0);
const exp=expenses.filter(e=>e.storeId===st.id).reduce((a,e)=>a+e.value,0);
grand+=revenue;
return `<tr><td><b>${esc(st.name)}</b></td><td>${money(revenue)}</td><td>${money(cost)}</td>
<td>${money(exp)}</td><td><b>${money(revenue-cost-exp)}</b></td></tr>`}).join("")}</table>
<p>Total de todas as lojas: <b>${money(grand)}</b></p>`;}
function reprintSale(id){lastSale=sales.find(s=>s.id===id);
lastReceiptBox.classList.remove("hidden");printLastReceipt();}
function addExpense(){
if(!eName.value.trim()||!+eValue.value)return alert("Preenche despesa e valor.");
expenses.push({id:Date.now().toString(),storeId,store:currentStore().name,
name:eName.value.trim(),value:+eValue.value,date:new Date().toISOString()});
save();eName.value=eValue.value="";renderAll();}
function renderExpenses(){
const list=expenses.filter(e=>e.storeId===storeId).slice().reverse();
expenseTable.innerHTML=list.length?`<table><tr><th>Data</th><th>Despesa</th><th>Valor</th></tr>
${list.map(e=>`<tr><td>${new Date(e.date).toLocaleString("pt-MZ")}</td>
<td>${esc(e.name)}</td><td>${money(e.value)}</td></tr>`).join("")}</table>`
:"<p class='small'>Sem despesas nesta loja.</p>";}
function renderStats(){
const today=new Date().toDateString();
const list=sales.filter(s=>s.storeId===storeId&&new Date(s.date).toDateString()===today);
todaySales.textContent=money(list.reduce((a,s)=>a+s.total,0));todayCount.textContent=list.length;
openRepairs.textContent=repairs.filter(r=>r.storeId===storeId&&r.status!=="Entregue").length;
lowStock.textContent=storeProducts().filter(p=>p.category!=="Reparação"&&p.stock<=(p.minStock||3)).length;}
function exportCSV(){
const rows=[["Loja","Data","Vendedor","Cliente","Telefone","Produtos","Pagamento","Total"]];
sales.forEach(s=>rows.push([s.store,new Date(s.date).toLocaleString("pt-MZ"),s.user,s.client,s.phone,
s.items.map(i=>i.name+" x"+i.qty).join("; "),s.payment,s.total]));
download(rows.map(r=>r.map(x=>`"${String(x??"").replaceAll('"','""')}"`).join(",")).join("\n"),
"florian-vendas.csv","text/csv;charset=utf-8");}
function backup(){download(JSON.stringify({stores,products,sales,repairs,customers,expenses,settings},null,2),
"florian-backup.json","application/json");}
function restoreBackup(event){const file=event.target.files[0];if(!file)return;
const reader=new FileReader();reader.onload=()=>{try{const data=JSON.parse(reader.result);
stores=data.stores||stores;products=data.products||[];sales=data.sales||[];
repairs=data.repairs||[];customers=data.customers||[];expenses=data.expenses||[];
settings=data.settings||settings;storeId=stores[0].id;save();renderAll();alert("Cópia restaurada.");
}catch(e){alert("Ficheiro inválido.")}};reader.readAsText(file);}
function download(content,name,type){const a=document.createElement("a");
a.href=URL.createObjectURL(new Blob([content],{type}));a.download=name;a.click();URL.revokeObjectURL(a.href);}
function saveSettings(){settings={width:receiptWidth.value,autoPrint:autoPrint.checked,autoDrawer:autoDrawer.checked};
save();alert("Definições guardadas.");}
function testPrinter(){saveSettings();
printText(`FLORIAN BUSINESS & SERVICES
TESTE DE IMPRESSORA
${currentStore().name}
M-Pesa: ${MPESA}
e-Mola: ${EMOLA}`,settings.autoDrawer);}
function startScanner(){const box=document.getElementById("reader");box.classList.remove("hidden");
const scanner=new Html5Qrcode("reader");
scanner.start({facingMode:"environment"},{fps:10,qrbox:250},code=>{
scanner.stop();box.classList.add("hidden");
const p=storeProducts().find(x=>String(x.code)===String(code));
if(p)addCart(p.id);else{search.value=code;renderProducts();alert("Código não encontrado nesta loja.")}
}).catch(()=>alert("Não foi possível abrir a câmara."));}
document.addEventListener("keydown",e=>{
if(e.key==="Enter"&&document.activeElement===search){
const p=storeProducts().find(x=>String(x.code)===search.value.trim());
if(p){addCart(p.id);search.value="";renderProducts()}}});
fillStoreSelects();save();
</script>
</body>
</html>