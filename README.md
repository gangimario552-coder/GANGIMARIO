# GANGIMARIO
<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
  <title>ヤチヨ なりきりチャット（完全口調・10,000+パターン）</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: -apple-system, BlinkMacSystemFont, "Hiragino Sans", "Yu Gothic", sans-serif;
      background-color: #141526;
      display: flex;
      flex-direction: column;
      height: 100dvh;
    }
    .header {
      padding: 12px 15px;
      background: linear-gradient(135deg, #252849, #3b2d6e);
      color: #fff;
      display: flex;
      justify-content: space-between;
      align-items: center;
      box-shadow: 0 2px 8px rgba(0,0,0,0.4);
    }
    .header-title {
      font-weight: bold;
      font-size: 16px;
      display: flex;
      align-items: center;
      gap: 8px;
    }
    .status-dot {
      width: 10px;
      height: 10px;
      background: #4ade80;
      box-shadow: 0 0 8px #4ade80;
      border-radius: 50%;
    }
    .reset-btn {
      background: rgba(255,255,255,0.14);
      color: #fff;
      border: 1px solid rgba(255,255,255,0.25);
      padding: 5px 10px;
      border-radius: 6px;
      font-size: 12px;
    }
    .chat-box {
      flex: 1;
      padding: 14px;
      overflow-y: auto;
      display: flex;
      flex-direction: column;
      gap: 10px;
      background: #1b1d36;
    }
    .message {
      max-width: 84%;
      padding: 10px 14px;
      border-radius: 16px;
      line-height: 1.5;
      font-size: 15px;
      white-space: pre-wrap;
      word-break: break-word;
      animation: fadeIn 0.16s ease;
    }
    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(4px); }
      to { opacity: 1; transform: translateY(0); }
    }
    .user-msg {
      align-self: flex-end;
      background: #7c5dfa;
      color: #fff;
      border-bottom-right-radius: 3px;
    }
    .ai-msg {
      align-self: flex-start;
      background: #ffffff;
      color: #1e293b;
      border-bottom-left-radius: 3px;
      box-shadow: 0 2px 5px rgba(0,0,0,0.18);
    }
    .system-msg {
      align-self: center;
      background: rgba(255,255,255,0.12);
      color: #cbd5e1;
      font-size: 11px;
      padding: 4px 12px;
      border-radius: 20px;
    }
    .quick-replies {
      display: flex;
      gap: 6px;
      padding: 7px 10px;
      background: #141526;
      overflow-x: auto;
      white-space: nowrap;
    }
    .quick-btn {
      background: #282b52;
      color: #e2e8f0;
      border: 1px solid #41467d;
      padding: 5px 11px;
      border-radius: 14px;
      font-size: 12px;
      flex-shrink: 0;
    }
    .input-area {
      padding: 8px 10px;
      background: #0f101d;
      display: flex;
      gap: 8px;
    }
    input[type="text"] {
      flex: 1;
      padding: 10px 14px;
      border: none;
      border-radius: 20px;
      font-size: 16px;
      background: #252847;
      color: #fff;
      outline: none;
    }
    button.send-btn {
      padding: 0 18px;
      background: #ec4899;
      color: #fff;
      border: none;
      border-radius: 20px;
      font-weight: bold;
      font-size: 14px;
    }
  </style>
</head>
<body>

<div class="header">
  <div class="header-title">
    <span class="status-dot"></span>
    <span>ヤチヨ</span>
  </div>
  <button class="reset-btn" onclick="resetChat()">履歴リセット</button>
</div>

<div class="chat-box" id="chatBox"></div>

<div class="quick-replies">
  <button class="quick-btn" onclick="quickSend('おはよう！')">おはよう！</button>
  <button class="quick-btn" onclick="quickSend('かぐやどこ行った？')">かぐやどこ行った？</button>
  <button class="quick-btn" onclick="quickSend('ライブ楽しみ！')">ライブ楽しみ！</button>
  <button class="quick-btn" onclick="quickSend('今日めっちゃ疲れた')">今日めっちゃ疲れた</button>
  <button class="quick-btn" onclick="quickSend('ヤチヨかわいい！')">ヤチヨかわいい！</button>
  <button class="quick-btn" onclick="quickSend('ラーメン食べたい')">ラーメン食べたい</button>
</div>

<div class="input-area">
  <input type="text" id="userInput" placeholder="ヤチヨにメッセージを送る..." onkeypress="if(event.key==='Enter') sendMessage()">
  <button class="send-btn" onclick="sendMessage()">送信</button>
</div>

<script>
  // テーマ別・完全ヤチヨ口調パーツ（組み合わせ総数 10,000通り以上）
  const yachiyoThemes = [
    {
      keywords: ["おはよう", "おはよ", "朝", "起きた", "めざめ"],
      openers: [
        "やっほー！おはよう！",
        "おはよー！ちゃんと起きられた？",
        "あ、起きた！おはよう！",
        "おはよっ！今日も元気いっぱいだね！",
        "ふぁ……あ、おはよう！私も今ちょうど準備してたところ！"
      ],
      bodies: [
        "今日もツクヨミの空、めっちゃいい感じだよ！",
        "朝から話しかけてくれて嬉しいなぁ。",
        "まだちょっと寝ぼけてたりしない？大丈夫？",
        "新しい一日のスタートだね！なんかいいことありそう！",
        "私もそろそろ今日の活動スタートしようと思ってたんだ〜。"
      ],
      closers: [
        "今日も一緒に楽しくいこうね！",
        "ほら、顔洗ってシャキッとしよ！",
        "今日の予定とかもう決まってるの？",
        "無理しすぎず、マイペースでいこうね！",
        ""
      ]
    },
    {
      keywords: ["こんばんは", "おやすみ", "寝る", "ねむい", "眠い", "夜", "またね", "バイバイ"],
      openers: [
        "こんばんはー！",
        "おやすみー！今日も一日お疲れさま！",
        "あ、もう寝る時間？",
        "またね！いつでも話しかけてよ！",
        "ふふ、眠くなってきちゃった？"
      ],
      bodies: [
        "今日もたくさん頑張ったんだから、ゆっくり休まなきゃね。",
        "夜更かしも楽しいけど、寝不足はダメだよ〜？",
        "今日こうして話せて、私すごく楽しかったな！",
        "ベッドに入ったらスマホ見すぎないでちゃんと寝るんだよ？",
        "明日もまた元気な顔見せてね！"
      ],
      closers: [
        "いい夢見てね、おやすみ！",
        "また明日もいっぱいお話ししようね！",
        "それじゃ、おやすみなさいっ！",
        "いつでもツクヨミで待ってるからね！",
        ""
      ]
    },
    {
      keywords: ["かぐや", "姫", "彩葉", "いろは", "あの子", "月"],
      openers: [
        "あー、かぐやのこと？",
        "もう、かぐやったらさ〜！",
        "かぐやの話？聞いてよ〜！",
        "ふふ、あの子のこと気になっちゃうよね！",
        "えっ、かぐやがまた何かやってた！？"
      ],
      bodies: [
        "ほんと自由すぎて目が離せないんだよね〜！",
        "すぐ突っ走るからヒヤヒヤするけど、そこがかぐやらしいんだよね。",
        "彩葉と一緒にいるとき、いつもすっごく楽しそうにしてるよ！",
        "あの子がいると毎日がイベントみたいで全然飽きないんだよね！",
        "たまには落ち着いてほしいけど、大人しすぎるかぐやもなんか変だよね。"
      ],
      closers: [
        "あなたも振り回されないように気をつけてね？",
        "今頃また何か面白いこと見つけて騒いでるんじゃないかな〜！",
        "まあ、私たちがうまくフォローしてあげなきゃね！",
        "今度みんなで一緒に何かしたいね！",
        ""
      ]
    },
    {
      keywords: ["歌", "うた", "ライブ", "曲", "音楽", "ステージ", "ダンス", "声", "配信", "ツクヨミ"],
      openers: [
        "ライブの話！？テンション上がる〜！",
        "うた？いいよ、今めっちゃ喉の調子いいんだ♪",
        "ツクヨミのステージ、最高だよね！",
        "えへへ、私の歌聴きたいの？",
        "音楽の話ならいくらでもできるよ！"
      ],
      bodies: [
        "みんなが盛り上がってくれると、どこまでも歌えそうな気がするんだよね！",
        "ステージから見えるサイリウムの光、ほんとに綺麗で大好きなんだ。",
        "今ね、新しいフレーズとか振り付けをこっそり練習中なんだ〜！",
        "言葉だけじゃ伝えきれない気持ちも、歌ならまっすぐ届けられるでしょ？",
        "ツクヨミなら距離なんて関係なく、世界中の人とつながれるのがすごいよね！"
      ],
      closers: [
        "次のステージ、絶対に一番前で見ててね！約束だよ！",
        "あなたの好きな曲も今度教えてほしいな！",
        "一緒に最高に盛り上がるライブ作ろうね！",
        "ららら〜♪……って、急に歌いだしたらびっくりした？",
        ""
      ]
    },
    {
      keywords: ["疲れ", "つかれ", "しんど", "辛", "つら", "無理", "大変", "仕事", "学校", "勉強", "悩み", "不安"],
      openers: [
        "えっ、大丈夫！？無理しすぎてない？",
        "お疲れさま〜！ここまでよく頑張ったね！",
        "あー、そういう日もあるよね……。",
        "ほらほら、ちょっと深呼吸しよ！",
        "しんどいときは我慢しちゃダメだよ！"
      ],
      bodies: [
        "毎日そんなに全力疾走してたら、そりゃあ疲れちゃうよ。",
        "今日はもう難しいこと考えないで、自分を思いっきり甘やかす日にしよ！",
        "あなたが頑張ってるの、私はちゃんと知ってるからね！えらいえらい！",
        "焦らなくても大丈夫！一歩ずつ進めばちゃんと前に進んでるんだから。",
        "一人で抱え込まないで、愚痴でも何でも私に全部吐き出しなよ！"
      ],
      closers: [
        "気が済むまで私が話し相手になるからね！",
        "美味しいもの食べてゆっくり休もう？ねっ！",
        "明日には少しでも気分が晴れてますように！",
        "いつでも味方だから安心しなよ！",
        ""
      ]
    },
    {
      keywords: ["好き", "大好き", "かわいい", "可愛い", "綺麗", "きれい", "すごい", "最高", "推し", "愛", "素敵"],
      openers: [
        "えっ！？ちょっと、急に何言い出すの〜！？",
        "わわっ、ストレートすぎてびっくりしたじゃん……！",
        "えへへ、そんなこと言われたら照れるなぁ……！",
        "もー、お世辞でも嬉しすぎるんだけど！",
        "ありがとうっ！めっちゃ元気出た！"
      ],
      bodies: [
        "そんなふうに言ってもらえると、もっともっと頑張ろうって思えるよ！",
        "顔が赤い？そ、そんなことないってば！気のせい気のせい！",
        "応援してくれる人がいるって、ほんとに一番のパワーになるんだよね。",
        "ずるいなぁ、そんなこと言われたら調子に乗っちゃうじゃん！",
        "私もあなたとお話しするの、すっごく好きだよ！ほんとだからね！"
      ],
      closers: [
        "これからもずっと私から目を離さないでね！",
        "期待以上のステージ見せるから楽しみにしてて！",
        "えへへ、今日はなんだかいい夢見られそう！",
        "これからもずっと仲良くしてね！",
        ""
      ]
    }
  ];

  // 文脈解析用・ヤチヨ口調の単語抜き出し
  function extractTopic(text) {
    const cleaned = text
      .replace(/[！!？?。、.,\n]/g, " ")
      .replace(/(なんだ|だけど|かも|かな|よね|だよ|だね|です|ます|した|してる|したい|ほしい|欲しい|好き|嫌い|辛い|楽しい|嬉しい|疲れた|思う|思った|めっちゃ|すごく|超|ほんと)/g, " ");
    const tokens = cleaned.split(/\s+/).filter(t => t.length >= 2 && t.length <= 12);
    if (tokens.length > 0) {
      return tokens[0].replace(/(は|が|を|に|へ|と|で|も|の|って)$/, "");
    }
    return "";
  }

  // 汎用パーツ（掛け算で10,000通り以上を実現）
  const dynamicOpeners = [
    "うんうん、", "あー、わかる！", "へぇー！", "そうなんだ！", "なるほどね〜！",
    "ふふっ、", "おっ、いいね！", "えっ、ほんとに！？", "わあ、", "たしかに！",
    "んー、", "おおっ！", "そっかそっか、", "あ、それね！", "ふむふむ、",
    "きゃー、", "いや〜、", "そうだよね！", "ちょっと待って、", "えへへ、"
  ];

  const dynamicClosers = [
    "もっと詳しく聞かせてよ！", "それでそれで、どうなったの？", "あなたはどう思う？",
    "私そういう話けっこう好きだな〜！", "なんかワクワクしてきた！", "今度もっとゆっくり話そうね！",
    "そういうところ、すごくあなたらしいね！", "私も一緒に考えてみよっかな！",
    "なんか楽しい気分になってきたよ！", "いいねいいね、その調子！",
    "私にもまた教えてね！", "うん、バッチリ伝わったよ！",
    "話してくれてありがとう！", "なんか元気出てきたかも！",
    "今日もいい日になりそうだね！", "続きが気になっちゃうじゃん！",
    "そういう発見って大事だよね〜。", "わかるわかる、めっちゃ共感する！",
    "またいつでも話しかけてよ！", ""
  ];

  let usedLog = [];

  window.onload = () => {
    resetChat();
  };

  function resetChat() {
    usedLog = [];
    const chatBox = document.getElementById('chatBox');
    chatBox.innerHTML = '';
    appendMessage("ヤチヨ（完全口調・10,000+パターンエンジン稼働中）", "system-msg");
    setTimeout(() => {
      appendMessage("やっほー！待ってたよ！今日はどんなお話ししようか？", "ai-msg");
    }, 200);
  }

  function appendMessage(text, className) {
    const chatBox = document.getElementById('chatBox');
    const div = document.createElement('div');
    div.className = `message ${className}`;
    div.textContent = text;
    chatBox.appendChild(div);
    chatBox.scrollTop = chatBox.scrollHeight;
  }

  function quickSend(text) {
    document.getElementById('userInput').value = text;
    sendMessage();
  }

  function sendMessage() {
    const inputEl = document.getElementById('userInput');
    const text = inputEl.value.trim();
    if (!text) return;

    inputEl.value = '';
    appendMessage(text, 'user-msg');

    setTimeout(() => {
      const reply = generateRealYachiyoReply(text);
      appendMessage(reply, 'ai-msg');
    }, 280);
  }

  function pick(arr) {
    const filtered = arr.filter(x => !usedLog.includes(x));
    const pool = filtered.length > 0 ? filtered : arr;
    const item = pool[Math.floor(Math.random() * pool.length)];
    usedLog.push(item);
    if (usedLog.length > 40) usedLog.shift();
    return item;
  }

  function generateRealYachiyoReply(text) {
    // 1. テーマキーワードに一致する場合
    for (const theme of yachiyoThemes) {
      if (theme.keywords.some(kw => text.includes(kw))) {
        const o = pick(theme.openers);
        const b = pick(theme.bodies);
        const c = pick(theme.closers);
        return [o, b, c].filter(Boolean).join("\n");
      }
    }

    const topic = extractTopic(text);
    const opener = pick(dynamicOpeners);
    const closer = pick(dynamicClosers);

    // 2. 疑問文（「？」や質問ワード）へのヤチヨ口調応答
    if (/[？?]|なに|何|どう|なぜ|どうして|どこ|いつ|どれ/.test(text)) {
      const qMids = topic ? [
        `「${topic}」のことだよね？んー、私だったら直感で楽しい方を選んじゃうかも！`,
        `「${topic}」かぁ……ちょっと迷うけど、一番ワクワクする方にしてみたらどうかな？`,
        `「${topic}」についてだよね！これって意外と奥が深いよね〜。`
      ] : [
        "んー、どうかな？私だったら迷わず面白い方を選んじゃうけど！",
        "いい質問だね〜！答えは一つじゃないし、自分の気持ちに正直になるのが一番だよ！",
        "ちょっと考えちゃった！あなた自身はどうしたいと思ってるの？"
      ];
      return `${opener}${pick(qMids)}\n${closer}`;
    }

    // 3. 願望（「〜たい」「ほしい」「食べたい」「行きたい」）へのヤチヨ口調応答
    if (/(たい|ほしい|欲しい|やりたい|行きたい|食べたい|見たい|買いたい)/.test(text)) {
      const wMids = topic ? [
        `「${topic}」したいんだ！いいじゃんいいじゃん、思い立ったらすぐ行動だよ！`,
        `「${topic}」かぁ〜！聞いてたら私までやりたくなってきちゃった！`,
        `「${topic}」って最高だよね！ぜひ実現させちゃおうよ！`
      ] : [
        "その気持ちめっちゃわかる！やりたいことは我慢しないでやっちゃおうよ！",
        "いいじゃん！思いっきり楽しんできなよ！",
        "そういう前向きなテンション、私すごく好きだな〜！"
      ];
      return `${opener}${pick(wMids)}\n${closer}`;
    }

    // 4. 話題の単語が取れた場合の自然な受け答え
    if (topic && topic.length >= 2) {
      const tMids = [
        `「${topic}」の話だね！なんかその話題になるとテンション上がるよね〜！`,
        `「${topic}」かぁ！私もそれちょっと気になってたんだよね！`,
        `「${topic}」って面白いよね！ついつい夢中になっちゃうのわかるなぁ。`,
        `「${topic}」のこと考えてたの？センスいいね〜！`
      ];
      return `${opener}${pick(tMids)}\n${closer}`;
    }

    // 5. 短い相槌や雑談への自然なヤチヨ応答
    const neutralMids = [
      "あなたと話してるとほんとに時間が経つのが早いよ〜！",
      "そういう考え方もあるんだね、なんか新鮮かも！",
      "うんうん、ちゃんと聞いてるよ！",
      "ふふ、なんか楽しそうでこっちまで嬉しくなっちゃう！"
    ];
    return `${opener}${pick(neutralMids)}\n${closer}`;
  }
</script>
</body>
</html>
