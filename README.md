<!DOCTYPE html>
<html lang="pl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Okresy warunkowe i inwersja – powtórka</title>
<style>
  :root{--bg:#f4f5f9;--card:#fff;--text:#1d2030;--muted:#63687a;--line:#dfe2ec;--accent:#4553c7;--ok:#16794a;--okbg:#e3f5ea;--bad:#b3261e;--badbg:#fdeaea}
  @media (prefers-color-scheme:dark){:root{--bg:#14161d;--card:#1e212b;--text:#e8e9f0;--muted:#a2a7ba;--line:#333846;--accent:#9aa5ff;--ok:#6fd39f;--okbg:#17352a;--bad:#ff9a93;--badbg:#3d1f21}}
  *{box-sizing:border-box}
  html{scroll-behavior:smooth}
  body{margin:0;background:var(--bg);color:var(--text);font:16px/1.6 system-ui,-apple-system,"Segoe UI",Roboto,sans-serif}
  .wrap{max-width:820px;margin:0 auto;padding:0 16px}
  header{padding-top:28px}
  h1{margin:0 0 4px;font-size:1.7rem;line-height:1.25}
  h2{margin:0 0 4px;font-size:1.25rem}
  h3{margin:18px 0 6px;font-size:1rem}
  .muted{color:var(--muted);margin:0 0 12px}
  nav{position:sticky;top:0;z-index:5;background:var(--bg);border-bottom:1px solid var(--line);padding:10px 0;margin-bottom:18px}
  nav .wrap{display:flex;flex-wrap:wrap;gap:6px;align-items:center}
  nav a{text-decoration:none;color:var(--accent);border:1px solid var(--line);background:var(--card);border-radius:99px;padding:2px 11px;font-size:.85rem}
  #total{margin-left:auto;font-weight:700;font-size:.9rem}
  section,details.theory{background:var(--card);border:1px solid var(--line);border-radius:14px;padding:20px;margin-bottom:18px;scroll-margin-top:100px}
  details.theory summary{cursor:pointer;font-weight:700;font-size:1.1rem}
  .scroll{overflow-x:auto}
  table{border-collapse:collapse;width:100%;font-size:.9rem;min-width:520px}
  th,td{border:1px solid var(--line);padding:6px 9px;text-align:left;vertical-align:top}
  ol{padding-left:24px;margin:0}
  li{padding:12px 0;border-top:1px solid var(--line)}
  .src{color:var(--muted);font-style:italic;margin-bottom:2px}
  input{font:inherit;color:var(--text);background:var(--bg);border:1.5px solid var(--line);border-radius:7px;padding:2px 8px;margin:2px 3px;width:11.5em;max-width:100%}
  input:focus{outline:2px solid var(--accent);outline-offset:1px}
  input.ok{border-color:var(--ok);background:var(--okbg)}
  input.bad{border-color:var(--bad);background:var(--badbg)}
  .fb{display:none;margin-top:6px;border-radius:8px;padding:7px 11px;font-size:.92rem;background:var(--bg)}
  .fb.show{display:block}
  .fb.ok{background:var(--okbg)}
  .fb.bad{background:var(--badbg)}
  .btns{display:flex;flex-wrap:wrap;gap:8px;align-items:center;margin-top:14px}
  button{font:inherit;cursor:pointer;border-radius:8px;border:1.5px solid var(--accent);background:transparent;color:var(--accent);padding:6px 14px}
  button.main{background:var(--accent);color:var(--card);font-weight:600}
  .score{font-weight:700}
  footer{text-align:center;color:var(--muted);padding:6px 0 30px;font-size:.9rem}
  @media (max-width:600px){nav .wrap{flex-wrap:nowrap;overflow-x:auto}nav a,#total{flex:none;white-space:nowrap}#total{order:-1;margin:0 4px 0 0}section{padding:16px 12px}}
</style>
</head>
<body>

<header class="wrap">
  <h1>Okresy warunkowe i inwersja</h1>
  <p class="muted">Powtórka przed sprawdzianem · liceum, poziom rozszerzony. Wpisz odpowiedzi i kliknij „Sprawdź” (Enter sprawdza jedno zdanie). Formy skrócone (didn't, 'd) są akceptowane. W zdaniu wynikowym używaj <b>will / would</b>, chyba że z sensu wynika <b>can / could</b>.</p>
</header>

<nav><div class="wrap" id="nav"><span id="total"></span></div></nav>

<main class="wrap">
<details class="theory" open>
  <summary>Ściąga (zwiń przed rozwiązywaniem)</summary>
  <h3>Okresy warunkowe</h3>
  <div class="scroll"><table>
    <tr><th>Typ</th><th>Kiedy</th><th>Zdanie z <i>if</i></th><th>Skutek</th></tr>
    <tr><td>0</td><td>fakty, prawdy ogólne</td><td>Present Simple</td><td>Present Simple</td></tr>
    <tr><td>1</td><td>realna przyszłość</td><td>Present Simple</td><td>will + bezokolicznik</td></tr>
    <tr><td>2</td><td>nierealne teraz / w przyszłości</td><td>Past Simple</td><td>would + bezokolicznik</td></tr>
    <tr><td>3</td><td>nierealna przeszłość</td><td>Past Perfect</td><td>would have + III forma</td></tr>
    <tr><td>Mix 3→2</td><td>przeszłość → skutek teraz</td><td>Past Perfect</td><td>would + bezokolicznik</td></tr>
    <tr><td>Mix 2→3</td><td>stała cecha → skutek w przeszłości</td><td>Past Simple</td><td>would have + III forma</td></tr>
  </table></div>
  <h3>Inwersja w okresach warunkowych (znika <i>if</i>)</h3>
  <div class="scroll"><table>
    <tr><th>Typ</th><th>Z <i>if</i></th><th>Inwersja</th></tr>
    <tr><td>1</td><td>If you (should) need help…</td><td><b>Should</b> you need help…</td></tr>
    <tr><td>2</td><td>If I were rich… / If he lost…</td><td><b>Were</b> I rich… / <b>Were</b> he <b>to</b> lose…</td></tr>
    <tr><td>3</td><td>If I had known…</td><td><b>Had</b> I known…</td></tr>
    <tr><td>przeczenie</td><td>If I hadn't known…</td><td><b>Had</b> I <b>not</b> known… (nie: <s>Hadn't I</s>)</td></tr>
  </table></div>
  <h3>Inwersja po wyrażeniach przeczących i ograniczających</h3>
  <p>Wyrażenie + <b>operator + podmiot + czasownik</b>: Never, Rarely, Seldom, Little, Not only, Under no circumstances, No sooner … than, Hardly / Scarcely … when.<br>
  Po <b>Only when…</b> i <b>Not until…</b> inwersja jest dopiero w zdaniu głównym: <i>Only when he left <b>did I</b> cry.</i></p>
</details>
<div id="sections"></div>
</main>
<footer>Powodzenia na sprawdzianie!</footer>

<script>
// q: zdanie z lukami ___ ; a: odpowiedzi do kolejnych luk (| = inne poprawne warianty); s: zdanie wyjściowe; e: wyjaśnienie
const DATA = [
{id:"c0", nav:"0", title:"Zero Conditional", info:"Wstaw czasownik z nawiasu w odpowiedniej formie.", items:[
 {q:"If you ___ (heat) ice, it ___ (melt).", a:["heat","melts"], e:"Prawo natury: Present Simple w obu częściach."},
 {q:"Plants ___ (die) if they ___ (not / get) enough water.", a:["die","do not get"], e:"Fakt ogólny: Present Simple + Present Simple."},
 {q:"If I ___ (drink) coffee late at night, I ___ (not / sleep) well.", a:["drink","do not sleep"], e:"Coś, co dzieje się zawsze w danej sytuacji."},
 {q:"When water ___ (reach) 100°C, it ___ (boil).", a:["reaches","boils"], e:"W typie 0 „when” może zastąpić „if”."},
 {q:"If you ___ (mix) blue and yellow, you ___ (get) green.", a:["mix","get"], e:"Fakt: Present Simple."},
 {q:"My brother ___ (get) angry if anyone ___ (touch) his laptop.", a:["gets","touches"], e:"Pamiętaj o -s / -es w 3. osobie."}
]},
{id:"c1", nav:"1", title:"First Conditional", info:"Wstaw czasownik w odpowiedniej formie.", items:[
 {q:"If it ___ (rain) tomorrow, we ___ (stay) at home.", a:["rains","will stay"], e:"If + Present Simple, will + bezokolicznik."},
 {q:"She ___ (be) upset if you ___ (not / call) her.", a:["will be","do not call"], e:"Kolejność zdań może być odwrotna."},
 {q:"Unless you ___ (hurry), you ___ (miss) the bus.", a:["hurry","will miss"], e:"unless = if not, więc czasownik po nim jest twierdzący."},
 {q:"I ___ (text) you as soon as I ___ (get) home.", a:["will text","get|have got|have gotten"], e:"Po as soon as, when, before, until nie używamy will."},
 {q:"If he ___ (not / revise), he ___ (not / pass) the test.", a:["does not revise","will not pass"], e:"does not w zdaniu z if, will not w skutku."},
 {q:"___ you ___ (help) me if I ___ (ask) you?", a:["will","help","ask"], e:"Pytanie: Will + podmiot + bezokolicznik."},
 {q:"Take an umbrella in case it ___ (rain).", a:["rains|should rain"], e:"in case + Present Simple (na wypadek gdyby)."},
 {q:"You can borrow my notes provided that you ___ (give) them back tomorrow.", a:["give"], e:"provided (that) = pod warunkiem że; po nim Present Simple."}
]},
{id:"c2", nav:"2", title:"Second Conditional", info:"Sytuacje nierealne lub mało prawdopodobne teraz i w przyszłości.", items:[
 {q:"If I ___ (have) more free time, I ___ (learn) Japanese.", a:["had","would learn"], e:"If + Past Simple, would + bezokolicznik."},
 {q:"If I ___ (be) you, I ___ (talk) to the teacher.", a:["were|was","would talk"], e:"W radach: If I were you (na sprawdzianie pisz were)."},
 {q:"What ___ you ___ (do) if you ___ (win) a million złoty?", a:["would","do","won"], e:"Pytanie: What would you do if…?"},
 {q:"She ___ (travel) more if she ___ (not / be) so afraid of flying.", a:["would travel","were not|was not"], e:"Nierealna sytuacja teraz."},
 {q:"If we ___ (live) closer to school, we ___ (not / have to) get up so early.", a:["lived","would not have to"], e:"have to po would zostaje w bezokoliczniku."},
 {q:"I ___ (buy) that car if it ___ (not / cost) so much.", a:["would buy","did not cost"], e:"Past Simple opisuje tu teraźniejszość."},
 {q:"If people ___ (can) read minds, life ___ (be) very strange.", a:["could","would be"], e:"Past Simple od can to could."},
 {q:"Supposing you ___ (lose) your passport, what would you do?", a:["lost"], e:"supposing / imagine działają jak if."}
]},
{id:"c3", nav:"3", title:"Third Conditional", info:"Nierealna przeszłość: tego już nie da się zmienić.", items:[
 {q:"If I ___ (study) harder, I ___ (pass) the test.", a:["had studied","would have passed"], e:"If + Past Perfect, would have + III forma."},
 {q:"If they ___ (leave) earlier, they ___ (not / miss) the train.", a:["had left","would not have missed"], e:"leave – left – left."},
 {q:"She ___ (come) to the party if you ___ (invite) her.", a:["would have come","had invited"], e:"come – came – come."},
 {q:"If he ___ (not / drive) so fast, he ___ (not / have) an accident.", a:["had not driven","would not have had"], e:"drive – drove – driven; would not have had."},
 {q:"___ you ___ (take) the job if they ___ (offer) it to you?", a:["would","have taken","had offered"], e:"Pytanie: Would you have + III forma?"},
 {q:"I ___ (call) you if my phone ___ (not / die).", a:["would have called","had not died"], e:"Past Perfect w zdaniu z if."},
 {q:"If we ___ (know) about the traffic, we ___ (choose) another route.", a:["had known","would have chosen"], e:"know – knew – known; choose – chose – chosen."},
 {q:"But for your help, I ___ (fail).", a:["would have failed"], e:"but for = gdyby nie."}
]},
{id:"m32", nav:"Mix 3→2", title:"Mixed Conditional 3 → 2", info:"Warunek w przeszłości, skutek teraz. W przekształceniach zachowaj sens zdania.", items:[
 {q:"If I ___ (go) to bed earlier last night, I ___ (not / be) so tired now.", a:["had gone","would not be"], e:"„last night” → Past Perfect, „now” → would + bezokolicznik."},
 {q:"If she ___ (take) that job two years ago, she ___ (live) in London now.", a:["had taken","would be living|would live"], e:"would live lub would be living."},
 {q:"If we ___ (not / miss) the flight this morning, we ___ (lie) on the beach right now.", a:["had not missed","would be lying"], e:"Czynność trwająca w tej chwili: would be + -ing."},
 {q:"He ___ (still / have) his savings if he ___ (not / invest) them in that company.", a:["would still have","had not invested"], e:"still stoi po would."},
 {q:"If you ___ (eat) breakfast, you ___ (not / be) hungry now.", a:["had eaten","would not be"], e:"Przeszła czynność, obecny skutek."},
 {q:"I ___ (speak) fluent Spanish today if I ___ (not / give up) the course.", a:["would speak|would be speaking","had not given up"], e:"„today” wskazuje na skutek teraz."},
 {s:"I didn't save any money, so I can't buy the tickets now.", q:"If I ___ some money, I ___ the tickets now.", a:["had saved","could buy|would be able to buy"], e:"can't → could (would be able to)."},
 {s:"She forgot to charge her phone, so she can't call us.", q:"If she ___ to charge her phone, she ___ us now.", a:["had not forgotten","could call|would be able to call"], e:"Odwracamy sens: forgot → had not forgotten."}
]},
{id:"m23", nav:"Mix 2→3", title:"Mixed Conditional 2 → 3", info:"Stała cecha lub sytuacja (teraz też prawdziwa), skutek w przeszłości.", items:[
 {q:"If I ___ (not / be) so shy, I ___ (talk) to her at the party yesterday.", a:["were not|was not","would have talked"], e:"Nieśmiałość to cecha stała → Past Simple."},
 {q:"If he ___ (speak) German, he ___ (get) that job last month.", a:["spoke","would have got|would have gotten"], e:"Nie mówi po niemiecku w ogóle → spoke."},
 {q:"If she ___ (be) more careful, she ___ (not / break) your vase yesterday.", a:["were|was","would not have broken"], e:"Cecha → were; zdarzenie z wczoraj → would have."},
 {q:"We ___ (not / get) lost if you ___ (have) a better sense of direction.", a:["would not have got|would not have gotten","had"], e:"Tu „had” to Past Simple od have, nie Past Perfect."},
 {q:"If I ___ (not / be) afraid of heights, I ___ (go) bungee jumping with you last summer.", a:["were not|was not","would have gone"], e:"Lęk wysokości trwa nadal."},
 {q:"If Tom ___ (care) about his grades, he ___ (not / skip) so many lessons last term.", a:["cared","would not have skipped"], e:"care → cared (ogólnie mu nie zależy)."},
 {s:"I'm not a doctor, so I couldn't help the injured man.", q:"If I ___ a doctor, I ___ the injured man.", a:["were|was","could have helped|would have been able to help"], e:"couldn't help → could have helped."},
 {s:"She doesn't like horror films, so she didn't watch it with us.", q:"If she ___ horror films, she ___ it with us.", a:["liked","would have watched"], e:"doesn't like (stale) → liked."}
]},
{id:"inv", nav:"Inwersja – if", title:"Inwersja w okresach warunkowych", info:"Zapisz początek zdania z inwersją (bez if).", items:[
 {s:"If you should have any questions, please call me.", q:"___ any questions, please call me.", a:["should you have"], e:"Should + podmiot + bezokolicznik."},
 {s:"If I had known about the test, I would have revised.", q:"___ about the test, I would have revised.", a:["had I known"], e:"Had + podmiot + III forma."},
 {s:"If I were you, I wouldn't do it.", q:"___ you, I wouldn't do it.", a:["were I"], e:"Were + podmiot."},
 {s:"If she hadn't helped me, I would have failed.", q:"___ me, I would have failed.", a:["had she not helped"], e:"not stoi po podmiocie, bez skrótu."},
 {s:"If he lost his job, he would have to move.", q:"___ his job, he would have to move.", a:["were he to lose"], e:"Typ 2 z czasownikiem innym niż be: Were + podmiot + to + bezokolicznik."},
 {s:"If it rains, the match will be cancelled.", q:"___, the match will be cancelled.", a:["should it rain"], e:"Typ 1: Should + podmiot + bezokolicznik (bez -s)."},
 {s:"If it weren't for my friends, I would be lonely.", q:"___ for my friends, I would be lonely.", a:["were it not"], e:"Were it not for = gdyby nie (teraz)."},
 {s:"If it hadn't been for the seat belt, he would have died.", q:"___ for the seat belt, he would have died.", a:["had it not been"], e:"Had it not been for = gdyby nie (w przeszłości)."},
 {s:"If I had taken his advice, I would be rich now.", q:"___ his advice, I would be rich now.", a:["had I taken"], e:"Inwersja działa też w mixed conditionals."},
 {s:"If you happen to see Anna, say hello from me.", q:"___ to see Anna, say hello from me.", a:["should you happen"], e:"Should you happen to… = gdybyś przypadkiem…"}
]},
{id:"neg", nav:"Inwersja – never itd.", title:"Inwersja po wyrażeniach przeczących", info:"Uzupełnij tak, aby drugie zdanie znaczyło to samo.", items:[
 {s:"I have never seen such a mess.", q:"Never ___ such a mess.", a:["have I seen"], e:"Operator have przed podmiotem."},
 {s:"She rarely goes out on weekdays.", q:"Rarely ___ out on weekdays.", a:["does she go"], e:"Present Simple: dodajemy does."},
 {s:"He not only forgot my birthday, but he also lost my present.", q:"Not only ___ my birthday, but he also lost my present.", a:["did he forget"], e:"Past Simple: did + bezokolicznik."},
 {s:"As soon as we left the house, it started to rain.", q:"No sooner ___ the house than it started to rain.", a:["had we left"], e:"No sooner + Past Perfect … than."},
 {s:"I had just sat down when the phone rang.", q:"Hardly ___ down when the phone rang.", a:["had I sat"], e:"Hardly + Past Perfect … when."},
 {s:"You must not open this door, whatever happens.", q:"Under no circumstances ___ this door.", a:["must you open|should you open"], e:"Przeczenie jest już w wyrażeniu, więc bez not."},
 {s:"I only realised my mistake when I got home.", q:"Only when I got home ___ my mistake.", a:["did I realise|did I realize"], e:"Inwersja w zdaniu głównym, nie po when."},
 {s:"We have seldom had such a good time.", q:"Seldom ___ such a good time.", a:["have we had"], e:"Seldom = rzadko."},
 {s:"I didn't hear the news until the next day.", q:"Not until the next day ___ the news.", a:["did I hear"], e:"Not until … + inwersja, czasownik twierdzący."}
]},
{id:"test", nav:"Test mieszany", title:"Test mieszany", info:"Bez podpowiedzi, który to typ. Zwróć uwagę na określenia czasu.", items:[
 {q:"If you ___ (not / water) flowers, they die.", a:["do not water"], e:"Typ 0."},
 {q:"If I ___ (see) him tomorrow, I ___ (give) him your message.", a:["see","will give"], e:"Typ 1."},
 {q:"If I ___ (be) taller, I ___ (join) the basketball team.", a:["were|was","would join"], e:"Typ 2."},
 {q:"If you ___ (tell) me yesterday, I ___ (lend) you the money.", a:["had told","would have lent"], e:"Typ 3."},
 {q:"If she ___ (not / stay) up all night, she ___ (not / feel) so awful now.", a:["had not stayed","would not feel|would not be feeling"], e:"Mix 3→2."},
 {q:"If he ___ (be) more responsible, he ___ (not / leave) the door unlocked last night.", a:["were|was","would not have left"], e:"Mix 2→3."},
 {q:"___ I ___ (have) more money then, I would have bought it.", a:["had","had"], e:"Inwersja, typ 3: Had I had…"},
 {q:"___ you ___ (need) any further information, do not hesitate to contact us.", a:["should","need"], e:"Inwersja, typ 1 (styl formalny)."},
 {q:"I wouldn't be here today if my parents ___ (not / meet).", a:["had not met"], e:"Mix 3→2."},
 {q:"Were I ___ (offer) the job, I would accept it.", a:["to be offered|offered"], e:"Inwersja + strona bierna: Were I (to be) offered."}
]}
];

// Normalizacja: wielkość liter, apostrofy, formy skrócone ('d = would lub had)
function variants(s){
  let t = s.toLowerCase().replace(/[’‘´`]/g,"'").replace(/[.,!?;]/g," ")
    .replace(/\bwon't\b/g,"will not").replace(/\bcan't\b/g,"cannot").replace(/\bcan not\b/g,"cannot")
    .replace(/n't\b/g," not").replace(/'ve\b/g," have").replace(/'ll\b/g," will");
  const list = /'d\b/.test(t) ? [t.replace(/'d\b/g," would"), t.replace(/'d\b/g," had")] : [t];
  return list.map(x => x.replace(/\s+/g," ").trim());
}
function isRight(value, answer){
  const good = answer.split("|").flatMap(variants);
  return variants(value).some(v => good.includes(v));
}
const el = (tag, props={}) => Object.assign(document.createElement(tag), props);
const all = [];

function show(item, mode){            // mode: "check" | "reveal"
  const right = item.inputs.map((inp,i) => isRight(inp.value, item.a[i]));
  const filled = item.inputs.some(i => i.value.trim());
  const good = right.every(Boolean);
  item.inputs.forEach((inp,i) => {
    inp.classList.remove("ok","bad");
    if (inp.value.trim()) inp.classList.add(right[i] ? "ok" : "bad");
  });
  item.good = good;
  item.fb.className = "fb"; item.fb.textContent = "";
  if (mode === "check" && !filled) return;
  item.fb.classList.add("show");
  if (filled) item.fb.classList.add(good ? "ok" : "bad");
  const key = item.a.map(x => x.split("|")[0]).join("  /  ");
  const head = el("b", {textContent: good ? "✓ Dobrze! " : "Poprawnie: " + key + ". "});
  item.fb.append(head, item.e);
}
function reset(item){
  item.inputs.forEach(i => { i.value = ""; i.classList.remove("ok","bad"); });
  item.fb.className = "fb"; item.fb.textContent = ""; item.good = false;
}
function updateScores(){
  document.querySelectorAll("section").forEach(sec => {
    const items = all.filter(x => x.sec === sec.id);
    sec.querySelector(".score").textContent = "Wynik: " + items.filter(x => x.good).length + " / " + items.length;
  });
  document.getElementById("total").textContent = "Razem: " + all.filter(x => x.good).length + " / " + all.length;
}

DATA.forEach(group => {
  const link = el("a", {href:"#"+group.id, textContent:group.nav});
  document.getElementById("nav").insertBefore(link, document.getElementById("total"));
  const sec = el("section", {id:group.id});
  sec.append(el("h2",{textContent:group.title}), el("p",{className:"muted", textContent:group.info}));
  const ol = el("ol");
  const mine = [];
  group.items.forEach(data => {
    const li = el("li"), line = el("div");
    if (data.s) li.append(el("div",{className:"src", textContent:data.s}));
    const item = {...data, sec:group.id, inputs:[], fb:el("div",{className:"fb"}), good:false};
    data.q.split("___").forEach((part,i,parts) => {
      line.append(part);
      if (i < parts.length-1){
        const inp = el("input",{type:"text", autocomplete:"off", spellcheck:false});
        inp.setAttribute("autocapitalize","off");
        inp.setAttribute("autocorrect","off");
        inp.setAttribute("aria-label","luka " + (i+1));
        inp.addEventListener("keydown", ev => { if (ev.key === "Enter"){ show(item,"check"); updateScores(); } });
        inp.addEventListener("input", () => { inp.classList.remove("ok","bad"); item.fb.className="fb"; item.good=false; updateScores(); });
        item.inputs.push(inp);
        line.append(inp);
      }
    });
    li.append(line, item.fb); ol.append(li); mine.push(item); all.push(item);
  });
  const btns = el("div",{className:"btns"});
  const check = el("button",{className:"main", textContent:"Sprawdź"});
  const reveal = el("button",{textContent:"Pokaż odpowiedzi"});
  const clear = el("button",{textContent:"Od nowa"});
  check.onclick = () => { mine.forEach(i => show(i,"check")); updateScores(); };
  reveal.onclick = () => { mine.forEach(i => show(i,"reveal")); updateScores(); };
  clear.onclick = () => { mine.forEach(reset); updateScores(); };
  btns.append(check, reveal, clear, el("span",{className:"score"}));
  sec.append(ol, btns);
  document.getElementById("sections").append(sec);
});
updateScores();
</script>
</body>
</html>
