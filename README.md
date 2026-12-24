<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Seller app</title>
<style>
:root{--bg:#f6f8fa;--card:#fff;--ink:#1f2328;--mut:#59636e;--line:#d1d9e0;--pri:#1f883d;color-scheme:light}
@media(prefers-color-scheme:dark){:root{--bg:#0d1117;--card:#151b23;--ink:#f0f6fc;--mut:#9198a1;--line:#3d444d;color-scheme:dark}}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font:15px/1.5 system-ui,sans-serif}
main{max-width:520px;margin:auto;padding:16px}
input,select,button{font:inherit;color:inherit;width:100%;padding:11px;margin-bottom:10px;border:1px solid var(--line);border-radius:6px;background:var(--card)}
button{font-weight:600;cursor:pointer}.go{background:var(--pri);color:#fff}
.card{display:flex;gap:12px;align-items:center;background:var(--card);border:1px solid var(--line);border-radius:8px;padding:12px;margin-bottom:10px}
.card div{flex:1}.card button{width:auto;margin:0;padding:6px 10px}
img{width:64px;height:64px;border-radius:8px;object-fit:cover}small{display:block;color:var(--mut)}
</style>
</head>
<body>
<main><div id="view">Loading…</div><p id="msg" role="status"></p></main>
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2.45.4/dist/umd/supabase.js"></script>
<script>
const db=supabase.createClient("https://pkxtgfbvxjodpvgafram.supabase.co","sb_publishable_eqboYQtooylhbIanjLR8Bw_5dsgMAc7");
let user=null,shop=null,menu=[];
const $=i=>document.getElementById(i),v=i=>$(i).value.trim();
const esc=s=>String(s??"").replace(/[&<>"]/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;"}[c]));
const say=t=>$("msg").textContent=t;
const field=(id,label,val="",x="")=>`<input id="${id}" placeholder="${label}" aria-label="${label}" value="${esc(val)}" ${x}>`;
const photoField=label=>`<small>${label}</small><input id="photo" type="file" accept="image/*">`;
const check=r=>{if(r.error)throw r.error;return r.data};
async function load(){
 shop=null;menu=[];
 if(user){
  shop=check(await db.from("shops").select("*").eq("owner",user.id).maybeSingle());
 }
 render();
}
async function upload(){
 const f=$("photo").files[0];if(!f)return null;
 if(f.size>5e6)throw new Error("Choose a photo under 5 MB.");
 const path=user.id+"/"+Date.now()+"."+f.name.split(".").pop().toLowerCase();
 check(await db.storage.from("photos").upload(path,f));
 return db.storage.from("photos").getPublicUrl(path).data.publicUrl;
}
function render(){
 if(!user){
  $("view").innerHTML=`<h1>Sell your food</h1>${field("email","Email","",'type="email" autocomplete="email"')}${field("pass","Password (8 or more characters)","",'type="password"')}<button class="go" data-a="login">Log in</button><button data-a="signup">Create seller account</button>`;
  return;
 }
 const s=shop||{};
 let h=`<h1>${shop?"Your shop":"Set up your shop"}</h1>`+(s.photo_url?`<img src="${esc(s.photo_url)}" alt="Shop photo">`:"")+
 field("name","Business name",s.name)+field("food","Type of food",s.food_type)+field("about","About your business",s.about)+field("address","Shop address",s.address)+field("phone","Business phone",s.phone,'type="tel"')+field("hours","Opening hours",s.hours)+field("seats","Seats for reservations",s.seats??0,'type="number" min="0"')+photoField("Profile photo")+`<button class="go" data-a="shop">Save shop</button>`;
 if(shop)h+=`<h2>Menu</h2>`+menu.map((d,i)=>`<div class="card">${d.photo_url?`<img src="${esc(d.photo_url)}" alt="">`:""}<div><b>${esc(d.name)}</b><small>₦${Number(d.price).toLocaleString()} ${d.sold_out?"(sold out)":""}</small></div><button data-a="stock" data-i="${i}">${d.sold_out?"Restock":"Sold out"}</button><button data-a="del" data-i="${i}">Remove</button></div>`).join("")+
 `<h3>Add a dish</h3>`+field("dish","Dish name")+field("price","Price in naira","",'type="number" min="0"')+field("desc","Description")+`<input id="dphoto" type="file" accept="image/*" aria-label="Dish photo"><button class="go" data-a="add">Add to menu</button>`;
 $("view").innerHTML=h+`<button data-a="out">Log out</button>`;
}
document.body.onclick=async e=>{
 const b=e.target.closest("button");if(!b)return;
 const a=b.dataset.a,d=menu[b.dataset.i];
 say("");b.disabled=true;
 try{
  if(a=="signup"){
   if(v("pass").length<8)throw new Error("Use at least 8 characters.");
   const r=check(await db.auth.signUp({email:v("email"),password:$("pass").value,options:{emailRedirectTo:location.href.split("#")[0]}}));
  if(a=="shop"){
   if(!v("name")||!v("address"))throw new Error("Business name and address are required.");
   const row={name:v("name"),food_type:v("food"),about:v("about"),address:v("address"),phone:v("phone"),hours:v("hours"),seats:parseInt(v("seats"))||0};
   const url=await upload();if(url)row.photo_url=url;
   check(shop?await db.from("shops").update(row).eq("id",shop.id):await db.from("shops").insert(row));
   await load();say("Shop saved.");
  }
  if(a=="add"){
   const price=parseFloat(v("price"));
   if(!v("dish")||!(price>=0))throw new Error("Enter a dish name and price.");
   $("photo").id="shopphoto";$("dphoto").id="photo";
   let url;try{url=await upload()}finally{$("photo").id="dphoto";$("shopphoto").id="photo"}
   check(await db.from("menu_items").insert({shop_id:shop.id,name:v("dish"),price,description:v("desc"),photo_url:url}));
   await load();say("Dish added.");
  }
  if(a=="stock"){check(await db.from("menu_items").update({sold_out:!d.sold_out}).eq("id",d.id));await load()}
  if(a=="del"){check(await db.from("menu_items").delete().eq("id",d.id));await load()}
 }catch(err){say(err.message)}
 b.disabled=false;
};
db.auth.onAuthStateChange((event,session)=>{
 const next=session?.user??null;
 if(event!="INITIAL_SESSION"&&next?.id===user?.id)return;
 user=next;setTimeout(()=>load().catch(err=>say(err.message)));
});
</script>
</body>
</html>
