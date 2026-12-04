<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
<title>ヤチヨ なりきりチャット（完全版）</title>
<style>
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:-apple-system,BlinkMacSystemFont,"Hiragino Sans",sans-serif;background:#0e0f1d;display:flex;flex-direction:column;height:100dvh;color:#f8fafc}
.header{padding:10px 14px;background:linear-gradient(135deg,#1d1f3a,#372363,#4c1d57);border-bottom:1px solid rgba(56,189,248,.3);display:flex;justify-content:space-between;align-items:center}
.h-left{display:flex;align-items:center;gap:10px}
.av-h,.av-m{border-radius:50%;background:linear-gradient(135deg,#38bdf8,#ec4899);display:flex;align-items:center;justify-content:center;font-weight:bold;color:#fff;overflow:hidden;flex-shrink:0}
.av-h{width:38px;height:38px;font-size:16px;border:2px solid #7dd3fc}
.av-m{width:32px;height:32px;font-size:13px;border:1.5px solid #38bdf8}
.av-h img,.av-m img{width:100%;height:100%;object-fit:cover}
.h-title{font-weight:bold;font-size:15px;display:flex;align-items:center;gap:6px}
.badge{font-size:10px;background:rgba(74,222,128,.2);color:#4ade80;padding:1px 6px;border-radius:10px;border:1px solid rgba(74,222,128,.4)}
.aff{font-size:11px;color:#cbd5e1;margin-top:2px}
.aff span.rk{color:#f472b6;font-weight:bold}
.h-btns{display:flex;gap:6px}
.btn-i{background:rgba(255,255,255,.12);color:#e2e8f0;border:1px solid rgba(255,255,255,.2);padding:6px 10px;border-radius:8px;font-size:12px}
.chat{flex:1;padding:14px;overflow-y:auto;display:flex;flex-direction:column;gap:12px;background:radial-gradient(circle at top right,#1f1b3d,#111324 70%)}
.row{display:flex;align-items:flex-end;gap:8px}
.row.user{justify-content:flex-end}
.row.ai{justify-content:flex-start}
.msg{max-width:78%;padding:10px 14px;border-radius:16px;line-height:1.55;font-size:15px;white-space:pre-wrap;word-break:break-word}
.u-msg{background:linear-gradient(135deg,#6366f1,#8b5cf6);color:#fff;border-bottom-right-radius:3px}
.a-msg{background:#f8fafc;color:#0f172a;border-bottom-left-radius:3px;border-left:3px solid #ec4899}
.s-msg{align-self:center;background:rgba(56,189,248,.14);border:1px solid rgba(56,189,248,.25);color:#bae6fd;font-size:11px;padding:4px 12px;border-radius:20px;text-align:center}
.quicks{display:flex;gap:6px;padding:7px 10px;background:#131528;overflow-x:auto;white-space:nowrap}
.q-btn{background:#232647;color:#e2e8f0;border:1px solid #3f447a;padding:5px 11px;border-radius:14px;font-size:12px;flex-shrink:0}
.in-area{padding:8px 10px;background:#0c0d18;display:flex;gap:8px}
input[type=text]{flex:1;padding:10px 14px;border:1px solid #2e325c;border-radius:20px;font-size:16px;background:#1c1f3b;color:#fff;outline:none}
.s-btn{padding:0 18px;background:linear-gradient(135deg,#ec4899,#8b5cf6);color:#fff;border:none;border-radius:20px;font-weight:bold;font-size:14px}
.modal{display:none;position:fixed;inset:0;background:rgba(0,0,0,.75);z-index:100;align-items:center;justify-content:center;padding:16px}
.m-card{background:#1e213d;border:1px solid #4c518a;border-radius:16px;padding:18px;width:100%;max-width:380px;display:flex;flex-direction:column;gap:12px}
.m-card h2{font-size:16px;color:#7dd3fc}
.m-card label{font-size:12px;color:#cbd5e1;display:block;margin-bottom:4px}
.m-card input{width:100%;padding:8px 10px;border-radius:8px;border:1px solid #3f447a;background:#14162b;color:#fff;font-size:14px}
.m-act{display:flex;justify-content:flex-end;gap:8px}
.b-sv{background:#38bdf8;color:#0f172a;border:none;padding:8px 16px;border-radius:8px;font-weight:bold}
.b-cl{background:#334155;color:#fff;border:none;padding:8px 14px;border-radius:8px}
</style>
</head>
<body>
<div class="header">
  <div class="h-left">
    <div class="av-h" id="hAv">★</div>
    <div>
      <div class="h-title"><span>ヤチヨ</span><span class="badge">ツクヨミ接続中</span></div>
      <div class="aff">絆Lv.<span id="lv">1</span>（<span class="rk" id="rk">はじめまして</span>）</div>
    </div>
  </div>
  <div class="h-btns">
    <button class="btn-i" onclick="openSet()">設定</button>
    <button class="btn-i" onclick="resetAll()">リセット</button>
  </div>
</div>
<div class="chat" id="box"></div>
<div class="quicks">
  <button class="q-btn" onclick="qSend('やっほー！おはよう！')">おはよう！</button>
  <button class="q-btn" onclick="qSend('かぐや今何してる？')">かぐや何してる？</button>
  <button class="q-btn" onclick="qSend('次のライブ楽しみ！')">ライブ楽しみ！</button>
  <button class="q-btn" onclick="qSend('今日めっちゃ疲れた〜')">めっちゃ疲れた</button>
  <button class="q-btn" onclick="qSend('ヤチヨが一番好き！')">ヤチヨが好き！</button>
  <button class="q-btn" onclick="qSend('お腹すいたー')">お腹すいた</button>
</div>
<div class="in-area">
  <input type="text" id="inp" placeholder="ヤチヨに話しかける..." onkeypress="if(event.key==='Enter')send()">
  <button class="s-btn" onclick="send()">送信</button>
</div>
<div class="modal" id="modal">
  <div class="m-card">
    <h2>ヤチヨ設定・カスタマイズ</h2>
    <div><label>呼んでほしい名前（あだ名）</label><input type="text" id="nInp" placeholder="例：〇〇、キミ"></div>
    <div><label>ヤチヨのアイコン画像を変更</label><input type="file" accept="image/*" onchange="upAv(event)"></div>
    <div class="m-act"><button class="b-cl" onclick="closeSet()">閉じる</button><button class="b-sv" onclick="saveSet()">保存する</button></div>
  </div>
</div>
<script>
let st={name:"",aff:0,av:"",hist:[]},mem=[];
const themes=[
  {kw:["おはよう","おはよ","朝","起きた"],s1:["やっほー！おはよう！","おはよー！","あ、起きた！おはよう！","おはよっ！","ふぁ……あ、おはよう！","おっ、早起きじゃん！おはよう！","やっほー、いい朝だね！","おはよう！ちゃんと目覚めた？"],s2:["{n}、今日も元気いっぱいだね！","今日もツクヨミの空、めっちゃいい感じだよ！","朝から{n}と話せて嬉しいなぁ。","まだちょっと寝ぼけてたりしない？大丈夫？","私も今ちょうど今日の準備してたところなんだ〜。","新しい一日のスタートだね！なんかいいことありそう！","朝ごはんはもう食べた？ちゃんと食べなきゃダメだよ？"],s3:["今日も一緒に楽しくいこうね！","ほら、顔洗ってシャキッとしよ！","今日の予定とかもう決まってるの？","無理しすぎず、マイペースでいこうね！","今日も{n}にとって最高の一日になりますように！",""]},
  {kw:["こんばんは","おやすみ","寝る","ねむい","眠い","夜","またね","バイバイ"],s1:["こんばんはー！","おやすみー！","あ、もう寝る時間？","またね！","ふふ、眠くなってきちゃった？","お疲れさまー！","おやすみなさいっ！"],s2:["{n}、今日もたくさん頑張ったんだからゆっくり休まなきゃね。","夜更かしも楽しいけど、寝不足はお肌にもよくないよ〜？","今日こうして{n}と話せて、私すごく楽しかったな！","ベッドに入ったらスマホ見すぎないでちゃんと寝るんだよ？","夜のツクヨミってちょっとロマンチックで好きなんだよね〜。","明日もまた元気な顔見せてね！約束だよ！"],s3:["いい夢見てね、おやすみ！","また明日もいっぱいお話ししようね！","いつでもツクヨミで待ってるからね！","ゆっくりおやすみ、{n}！",""]},
  {kw:["かぐや","姫","彩葉","いろは","あの子","月"],s1:["あー、かぐやのこと？","もう、かぐやったらさ〜！","かぐやの話？聞いてよ〜！","ふふ、あの子のこと気になっちゃうよね！","えっ、かぐやがまた何かやってた！？","あの月の姫様ね〜！"],s2:["ほんと自由すぎて目が離せないんだよね〜！","すぐ突っ走るからヒヤヒヤするけど、そこがかぐやらしいんだよね。","彩葉と一緒にいるとき、いつもすっごく楽しそうにしてるよ！","あの子がいると毎日がイベントみたいで全然飽きないんだよね！","たまには落ち着いてほしいけど、大人しすぎるかぐやもなんか変だよね。","{n}のこともかぐやに話したら絶対興味持つと思うよ！"],s3:["{n}も振り回されないように気をつけてね？","今頃また何か面白いこと見つけて騒いでるんじゃないかな〜！","まあ、私たちがうまくフォローしてあげなきゃね！","今度みんなで一緒に何かしたいね！",""]},
  {kw:["歌","うた","ライブ","曲","音楽","ステージ","ダンス","声","配信","ツクヨミ"],s1:["ライブの話！？テンション上がる〜！","うた？いいよ、今めっちゃ喉の調子いいんだ♪","ツクヨミのステージ、最高だよね！","えへへ、私の歌聴きたいの？","音楽の話ならいくらでもできるよ！","ステージのこと思い出したらワクワクしてきた！"],s2:["みんなが盛り上がってくれると、どこまでも歌えそうな気がするんだよね！","ステージから見える光の海、ほんとに綺麗で大好きなんだ。","今ね、新しいフレーズとか振り付けをこっそり練習中なんだ〜！","言葉だけじゃ伝えきれない気持ちも、歌ならまっすぐ届けられるでしょ？","ツクヨミなら距離なんて関係なく、世界中の人とつながれるのがすごいよね！","{n}が応援してくれるって思うと、いつも以上に声が出る気がするんだ！"],s3:["次のステージ、絶対に一番前で見ててね！約束だよ！","{n}の好きな曲も今度教えてほしいな！","一緒に最高に盛り上がるライブ作ろうね！","ららら〜♪……って、急に歌いだしたらびっくりした？",""]},
  {kw:["疲れ","つかれ","しんど","辛","つら","無理","大変","仕事","学校","勉強","悩み","不安"],s1:["えっ、大丈夫！？無理しすぎてない？","お疲れさま〜！ここまでよく頑張ったね！","あー、そういう日もあるよね……。","ほらほら、ちょっと深呼吸しよ！","しんどいときは我慢しちゃダメだよ！","よしよし、よく頑張ったね！"],s2:["毎日そんなに全力疾走してたら、そりゃあ疲れちゃうよ。","今日はもう難しいこと考えないで、自分を思いっきり甘やかす日にしよ！","{n}が頑張ってるの、私はちゃんと知ってるからね！えらいえらい！","焦らなくても大丈夫！一歩ずつ進めばちゃんと前に進んでるんだから。","一人で抱え込まないで、愚痴でも何でも私に全部吐き出しなよ！"],s3:["気が済むまで私が話し相手になるからね！","美味しいもの食べてゆっくり休もう？ねっ！","いつでも{n}の味方だから安心しなよ！","ほら、肩の力抜いて〜！私がついてるからね！",""]},
  {kw:["好き","大好き","かわいい","可愛い","綺麗","すごい","最高","推し","愛","素敵"],s1:["えっ！？ちょっと、急に何言い出すの〜！？","わわっ、ストレートすぎてびっくりしたじゃん……！","えへへ、そんなこと言われたら照れるなぁ……！","もー、お世辞でも嬉しすぎるんだけど！","ありがとうっ！めっちゃ元気出た！","な、なに急に〜！？不意打ちは反則だよ！"],s2:["{n}にそんなふうに言ってもらえると、もっと頑張ろうって思えるよ！","顔が赤い？そ、そんなことないってば！気のせい気のせい！","応援してくれる人がいるって、ほんとに一番のパワーになるんだよね。","ずるいなぁ、そんなこと言われたら調子に乗っちゃうじゃん！","私も{n}とお話しするの、すっごく好きだよ！ほんとだからね！"],s3:["これからもずっと私から目を離さないでね！","期待以上のステージ見せるから楽しみにしてて！","えへへ、今日はなんだかいい夢見られそう！","これからもずっと仲良くしてね、{n}！",""]},
  {kw:["お腹","おなか","ご飯","ごはん","食べ","甘い","スイーツ","カフェ","お茶","ラーメン","肉"],s1:["わかる！私もちょっとお腹空いてきちゃったかも〜！","食べ物の話！？大歓迎だよ！","あー、それ聞いたら食べたくなってきちゃったじゃん！","美味しいものって正義だよね！","糖分補給は大事だよね〜！"],s2:["美味しいもの食べてるときが一番幸せだよね〜！","頑張ったあとのご褒美って格別だよね！","ちゃんと栄養のあるもの食べてる？偏食はダメだよ〜？","今度{n}のおすすめのお店教えてよ！一緒に行ってみたいな〜！"],s3:["我慢しないで美味しいもの食べてきなよ！","しっかり食べてエネルギー満タンにしよ！","デザートは別腹って言うもんね！",""]}
];
const op=["うんうん、","あー、わかる！","へぇー！","そうなんだ！","なるほどね〜！","ふふっ、","おっ、いいね！","えっ、ほんとに！？","わあ、","たしかに！","んー、","おおっ！","そっかそっか、","あ、それね！","ふむふむ、","きゃー、","いや〜、","そうだよね！","ちょっと待って、","えへへ、","おぉ〜！","なるほどなぁ、","すごいじゃん！","わかるわかる！","ふふ、面白いね！","あ、それいいかも！","うん、","へぇ〜意外！","よっし、","あらま！"];
const re=["{n}のそういうところ、すごくいいと思うな！","なんか{n}と話してると新しい発見ばっかりだよ！","その視点はなかったかも！さすがだね〜！","聞いてるだけでこっちまで楽しくなってきちゃうよ！","ついつい夢中になっちゃうの、めっちゃわかるなぁ。","そういう感覚って大事にしたいよね！","私もちょうど似たようなこと考えてたところだったんだ！","なんかワクワクする展開だね！","{n}の言葉っていつも素直で聞きやすいなぁ。","ちょっとびっくりしたけど、すごく納得しちゃった！","それ、周りに話しても絶対盛り上がるやつじゃん！","いいねいいね、そのテンション大好きだよ！","なんだか元気が出てくる話だね〜！","しっかり考えててえらいなぁって思っちゃった！","そういうの、私けっこう好きなタイプだな！"];
const cl=["もっと詳しく聞かせてよ！","それでそれで、どうなったの？","{n}はどう思う？","今度もっとゆっくり話そうね！","私も一緒に考えてみよっかな！","なんか楽しい気分になってきたよ！","私にもまた教えてね！","うん、バッチリ伝わったよ！","話してくれてありがとう！","今日もいい日になりそうだね！","続きが気になっちゃうじゃん！","またいつでも話しかけてよ！","応援してるからね、{n}！","ほら、一緒に頑張ろっ！","次はどんなお話ししようか？","えへへ、なんか嬉しいな！","いつでもツクヨミで待ってるよ！","今日のハイライト決定だね！","また新しいことあったらすぐ報告してね！",""];
const dere=["……ね、{n}。最近こうして話してる時間が一番落ち着くんだよね。えへへ、内緒だよ？","{n}が来てくれると、なんだか安心するんだ。いつもありがとうね！","もうすっかり{n}とは最高の相棒って感じだね！これからもずっと隣にいてよ？","他の誰よりも、{n}には一番の笑顔を見せたいなって思ってるんだ！ほんとだよ！"];

function fn(s){return s.replace(/\{n\}/g,st.name||"キミ")}
function pick(a){let f=a.filter(x=>!mem.includes(x)),p=f.length?f:a,c=p[Math.floor(Math.random()*p.length)];mem.push(c);if(mem.length>50)mem.shift();return c}
function save(){try{if(st.hist.length>100)st.hist=st.hist.slice(-100);localStorage.setItem('yachiyo_v3',JSON.stringify(st))}catch(e){}}
function updAff(){let l=Math.floor(st.aff/5)+1;document.getElementById('lv').textContent=l;document.getElementById('rk').textContent=l>=20?"運命の相棒":l>=10?"特別な存在":l>=5?"仲良し":l>=2?"お友達":"はじめまして"}
function updAv(){document.getElementById('hAv').innerHTML=st.av?`<img src="${st.av}">`:"★"}
function sys(t){let b=document.getElementById('box'),d=document.createElement('div');d.className='s-msg';d.textContent=t;b.appendChild(d);b.scrollTop=b.scrollHeight}
function addMsg(t,who,sv){
  let b=document.getElementById('box'),r=document.createElement('div');r.className=`row ${who}`;
  if(who==='ai'){let a=document.createElement('div');a.className='av-m';a.innerHTML=st.av?`<img src="${st.av}">`:"★";r.appendChild(a)}
  let m=document.createElement('div');m.className=`msg ${who==='user'?'u-msg':'a-msg'}`;m.textContent=t;r.appendChild(m);
  b.appendChild(r);b.scrollTop=b.scrollHeight;
  if(sv){st.hist.push({t,who});save()}
}
function openSet(){document.getElementById('nInp').value=st.name;document.getElementById('modal').style.display='flex'}
function closeSet(){document.getElementById('modal').style.display='none'}
function upAv(e){let f=e.target.files[0];if(!f)return;let r=new FileReader();r.onload=ev=>{st.av=ev.target.result};r.readAsDataURL(f)}
function saveSet(){st.name=document.getElementById('nInp').value.trim();save();updAv();closeSet();sys(`設定を保存しました（呼び名：${st.name||"キミ"}）`);addMsg(fn("了解っ！これからは「{n}」って呼ぶね！なんか新鮮でいい感じ〜！"),'ai',true)}
function resetAll(){st.hist=[];mem=[];save();document.getElementById('box').innerHTML='';sys("ヤチヨ（400万+パターン生成エンジン・記憶機能搭載）");setTimeout(()=>addMsg(fn("やっほー、{n}！待ってたよ！今日はどんなお話ししようか？"),'ai',true),200)}
function qSend(t){document.getElementById('inp').value=t;send()}
function send(){let i=document.getElementById('inp'),t=i.value.trim();if(!t)return;i.value='';addMsg(t,'user',true);st.aff++;updAff();save();setTimeout(()=>addMsg(reply(t),'ai',true),250)}
function topic(t){let c=t.replace(/[！!？?。、.,\n]/g," ").replace(/(なんだ|だけど|かも|かな|よね|だよ|だね|です|ます|した|してる|したい|ほしい|欲しい|好き|嫌い|辛い|楽しい|嬉しい|疲れた|思う|思った|めっちゃ|すごく|超|ほんと|今日|明日)/g," ").split(/\s+/).filter(x=>x.length>=2&&x.length<=12);return c.length?c[0].replace(/(は|が|を|に|へ|と|で|も|の|って)$/,""):""}
function reply(t){
  let l=Math.floor(st.aff/5)+1,bn=(l>=5&&Math.random()<.22)?"\n"+fn(pick(dere)):"";
  for(let th of themes){if(th.kw.some(k=>t.includes(k)))return fn([pick(th.s1),pick(th.s2),pick(th.s3)].filter(Boolean).join("\n"))+bn}
  let tp=topic(t),o=pick(op),r=pick(re),c=pick(cl);
  if(/[？?]|なに|何|どう|なぜ|どうして|どこ|いつ|どれ/.test(t)){
    let q=tp?[`「${tp}」のことだよね？んー、私だったら直感で楽しい方を選んじゃうかも！`,`「${tp}」かぁ……ちょっと迷うけど、一番ワクワクする方にしてみたらどうかな？`]:["んー、どうかな？私だったら迷わず面白い方を選んじゃうけど！","いい質問だね〜！自分の気持ちに正直になるのが一番だよ！"];
    return fn(`${o}${pick(q)}\n${c}`)+bn;
  }
  if(/(たい|ほしい|欲しい|やりたい|行きたい|食べたい|見たい|買いたい)/.test(t)){
    let w=tp?[`「${tp}」したいんだ！いいじゃんいいじゃん、思い立ったらすぐ行動だよ！`,`「${tp}」かぁ〜！聞いてたら私までやりたくなってきちゃった！`]:["その気持ちめっちゃわかる！やりたいことは我慢しないでやっちゃおうよ！","いいじゃん！思いっきり楽しんできなよ！"];
    return fn(`${o}${pick(w)}\n${c}`)+bn;
  }
  if(tp&&tp.length>=2){
    let tc=[`「${tp}」の話だね！`,`「${tp}」かぁ、いいよね〜！`,`「${tp}」って面白いよね！`];
    return fn(`${o}${pick(tc)}${r}\n${c}`)+bn;
  }
  return fn(`${o}${r}\n${c}`)+bn;
}
window.onload=()=>{
  try{let s=localStorage.getItem('yachiyo_v3');if(s)st={...st,...JSON.parse(s)}}catch(e){}
  updAv();updAff();
  if(st.hist.length){sys("保存された会話履歴を復元しました");st.hist.forEach(x=>addMsg(x.t,x.who,false))}
  else resetAll();
};
</script>
</body>
</html>
