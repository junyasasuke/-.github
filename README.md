<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>口コミ獲得サービス｜居酒屋様向け営業提案</title>
<link href="https://fonts.googleapis.com/css2?family=Noto+Serif+JP:wght@400;700&family=Noto+Sans+JP:wght@300;400;500;700&display=swap" rel="stylesheet">
<style>
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  :root {
    --gold: #C9A84C;
    --gold-light: #F2DFA0;
    --gold-dark: #8C6D2A;
    --red: #8B1A1A;
    --red-light: #C0392B;
    --charcoal: #1C1C1C;
    --charcoal-mid: #2E2E2E;
    --charcoal-soft: #3D3D3D;
    --off-white: #F9F4EC;
    --cream: #F3EDD8;
    --text-muted: #9A8B7A;
    --border: rgba(201, 168, 76, 0.3);
  }

  html { scroll-behavior: smooth; }

  body {
    font-family: 'Noto Sans JP', sans-serif;
    background-color: var(--charcoal);
    color: var(--off-white);
    line-height: 1.8;
    overflow-x: hidden;
  }

  /* ── HERO ── */
  .hero {
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    text-align: center;
    padding: 60px 24px;
    position: relative;
    background:
      radial-gradient(ellipse at 50% 0%, rgba(201,168,76,0.08) 0%, transparent 70%),
      var(--charcoal);
    border-bottom: 1px solid var(--border);
  }

  .hero::before {
    content: '';
    position: absolute;
    top: 0; left: 0; right: 0; bottom: 0;
    background-image:
      repeating-linear-gradient(0deg, transparent, transparent 60px, rgba(201,168,76,0.03) 60px, rgba(201,168,76,0.03) 61px),
      repeating-linear-gradient(90deg, transparent, transparent 60px, rgba(201,168,76,0.03) 60px, rgba(201,168,76,0.03) 61px);
    pointer-events: none;
  }

  .badge {
    display: inline-block;
    border: 1px solid var(--gold);
    color: var(--gold);
    font-size: 11px;
    letter-spacing: 0.2em;
    padding: 6px 20px;
    text-transform: uppercase;
    margin-bottom: 32px;
  }

  .hero h1 {
    font-family: 'Noto Serif JP', serif;
    font-size: clamp(28px, 5vw, 52px);
    font-weight: 700;
    line-height: 1.4;
    margin-bottom: 8px;
    color: var(--off-white);
  }

  .hero h1 span {
    color: var(--gold);
  }

  .hero-sub {
    font-size: clamp(14px, 2vw, 18px);
    color: var(--text-muted);
    margin-top: 16px;
    max-width: 540px;
  }

  .hero-divider {
    width: 80px;
    height: 1px;
    background: linear-gradient(90deg, transparent, var(--gold), transparent);
    margin: 32px auto;
  }

  .hero-stat-row {
    display: flex;
    gap: 48px;
    justify-content: center;
    flex-wrap: wrap;
    margin-top: 8px;
  }

  .hero-stat {
    text-align: center;
  }

  .hero-stat .num {
    font-family: 'Noto Serif JP', serif;
    font-size: 36px;
    color: var(--gold);
    font-weight: 700;
    display: block;
  }

  .hero-stat .label {
    font-size: 12px;
    color: var(--text-muted);
    letter-spacing: 0.05em;
  }

  .scroll-hint {
    position: absolute;
    bottom: 32px;
    left: 50%;
    transform: translateX(-50%);
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 8px;
    color: var(--text-muted);
    font-size: 11px;
    letter-spacing: 0.1em;
  }

  .scroll-hint::after {
    content: '';
    width: 1px;
    height: 40px;
    background: linear-gradient(to bottom, var(--gold), transparent);
  }

  /* ── SECTIONS ── */
  section {
    padding: 80px 24px;
    max-width: 960px;
    margin: 0 auto;
  }

  .section-label {
    font-size: 11px;
    color: var(--gold);
    letter-spacing: 0.25em;
    text-transform: uppercase;
    margin-bottom: 12px;
  }

  .section-title {
    font-family: 'Noto Serif JP', serif;
    font-size: clamp(22px, 3vw, 32px);
    font-weight: 700;
    line-height: 1.5;
    margin-bottom: 16px;
  }

  .section-body {
    color: #C4B89E;
    font-size: 15px;
    max-width: 680px;
    line-height: 1.9;
  }

  .gold-line {
    width: 48px;
    height: 2px;
    background: var(--gold);
    margin: 24px 0;
  }

  /* ── PROBLEM ── */
  .problem-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 1px;
    background: var(--border);
    border: 1px solid var(--border);
    margin-top: 48px;
  }

  .problem-item {
    background: var(--charcoal-mid);
    padding: 32px 28px;
    position: relative;
  }

  .problem-item .icon {
    font-size: 28px;
    margin-bottom: 16px;
    display: block;
  }

  .problem-item h3 {
    font-family: 'Noto Serif JP', serif;
    font-size: 16px;
    margin-bottom: 8px;
    color: var(--off-white);
  }

  .problem-item p {
    font-size: 13px;
    color: var(--text-muted);
    line-height: 1.7;
  }

  /* ── SOLUTION ── */
  .solution-box {
    background: linear-gradient(135deg, var(--charcoal-mid), var(--charcoal-soft));
    border: 1px solid var(--border);
    padding: 40px;
    margin-top: 40px;
    position: relative;
    overflow: hidden;
  }

  .solution-box::before {
    content: '';
    position: absolute;
    top: 0; left: 0;
    width: 4px;
    height: 100%;
    background: var(--gold);
  }

  .solution-box p {
    font-size: 16px;
    line-height: 2;
    color: #D8CCB8;
  }

  .solution-box strong {
    color: var(--gold);
    font-weight: 500;
  }

  /* ── PLANS ── */
  .plans-section {
    padding: 80px 24px;
    background: var(--charcoal-mid);
  }

  .plans-inner {
    max-width: 960px;
    margin: 0 auto;
  }

  .plans-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
    gap: 24px;
    margin-top: 48px;
  }

  .plan-card {
    background: var(--charcoal);
    border: 1px solid rgba(201,168,76,0.2);
    padding: 36px 28px;
    position: relative;
    transition: border-color 0.3s;
  }

  .plan-card:hover {
    border-color: var(--gold);
  }

  .plan-card.featured {
    border-color: var(--gold);
    background: linear-gradient(160deg, #1C1C1C 60%, #262010);
  }

  .plan-card.featured::before {
    content: 'おすすめ';
    position: absolute;
    top: -1px; right: 24px;
    background: var(--gold);
    color: var(--charcoal);
    font-size: 11px;
    font-weight: 700;
    letter-spacing: 0.1em;
    padding: 4px 14px;
  }

  .plan-num {
    font-size: 11px;
    color: var(--gold);
    letter-spacing: 0.2em;
    margin-bottom: 12px;
  }

  .plan-name {
    font-family: 'Noto Serif JP', serif;
    font-size: 18px;
    font-weight: 700;
    margin-bottom: 24px;
    line-height: 1.5;
  }

  .plan-price-block {
    background: rgba(201,168,76,0.06);
    border: 1px solid rgba(201,168,76,0.15);
    padding: 20px;
    margin-bottom: 24px;
  }

  .plan-price-label {
    font-size: 11px;
    color: var(--text-muted);
    letter-spacing: 0.1em;
    margin-bottom: 4px;
  }

  .plan-price {
    font-family: 'Noto Serif JP', serif;
    font-size: 28px;
    color: var(--gold);
    font-weight: 700;
  }

  .plan-price sup {
    font-size: 14px;
  }

  .plan-price-unit {
    font-size: 13px;
    color: var(--text-muted);
    margin-left: 4px;
  }

  .plan-desc {
    font-size: 13px;
    color: #A89880;
    line-height: 1.8;
    margin-bottom: 24px;
  }

  .plan-features {
    list-style: none;
    display: flex;
    flex-direction: column;
    gap: 10px;
  }

  .plan-features li {
    font-size: 13px;
    color: #C4B89E;
    padding-left: 20px;
    position: relative;
  }

  .plan-features li::before {
    content: '▸';
    position: absolute;
    left: 0;
    color: var(--gold);
    font-size: 10px;
    top: 2px;
  }

  .plan-plus {
    text-align: center;
    font-size: 24px;
    color: var(--gold);
    padding: 8px 0;
    display: none;
  }

  /* ── FLOW ── */
  .flow-section {
    padding: 80px 24px;
  }

  .flow-inner {
    max-width: 960px;
    margin: 0 auto;
  }

  .flow-steps {
    display: flex;
    flex-direction: column;
    gap: 0;
    margin-top: 48px;
    position: relative;
  }

  .flow-steps::before {
    content: '';
    position: absolute;
    left: 28px;
    top: 0; bottom: 0;
    width: 1px;
    background: linear-gradient(to bottom, var(--gold), transparent);
  }

  .flow-step {
    display: flex;
    gap: 32px;
    padding: 32px 0;
    border-bottom: 1px solid rgba(201,168,76,0.1);
  }

  .flow-step:last-child { border-bottom: none; }

  .flow-step-num {
    flex-shrink: 0;
    width: 56px;
    height: 56px;
    border: 1px solid var(--gold);
    display: flex;
    align-items: center;
    justify-content: center;
    font-family: 'Noto Serif JP', serif;
    font-size: 18px;
    color: var(--gold);
    font-weight: 700;
    background: var(--charcoal);
    position: relative;
    z-index: 1;
  }

  .flow-step-content h3 {
    font-family: 'Noto Serif JP', serif;
    font-size: 17px;
    margin-bottom: 8px;
    color: var(--off-white);
  }

  .flow-step-content p {
    font-size: 13px;
    color: var(--text-muted);
    line-height: 1.8;
  }

  /* ── MERIT ── */
  .merit-section {
    padding: 80px 24px;
    background: linear-gradient(180deg, var(--charcoal-mid) 0%, var(--charcoal) 100%);
  }

  .merit-inner {
    max-width: 960px;
    margin: 0 auto;
  }

  .merit-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 24px;
    margin-top: 48px;
  }

  .merit-card {
    padding: 28px 24px;
    border-left: 2px solid var(--gold);
    background: rgba(201,168,76,0.04);
  }

  .merit-card h3 {
    font-size: 15px;
    font-weight: 700;
    margin-bottom: 8px;
    color: var(--gold-light);
  }

  .merit-card p {
    font-size: 13px;
    color: var(--text-muted);
    line-height: 1.7;
  }

  /* ── CTA ── */
  .cta-section {
    padding: 80px 24px;
    text-align: center;
    border-top: 1px solid var(--border);
  }

  .cta-section h2 {
    font-family: 'Noto Serif JP', serif;
    font-size: clamp(22px, 3vw, 32px);
    margin-bottom: 16px;
  }

  .cta-section p {
    color: var(--text-muted);
    font-size: 15px;
    margin-bottom: 40px;
  }

  .cta-btn {
    display: inline-block;
    background: var(--gold);
    color: var(--charcoal);
    font-weight: 700;
    font-size: 15px;
    padding: 18px 48px;
    letter-spacing: 0.08em;
    text-decoration: none;
    transition: background 0.2s;
    cursor: pointer;
  }

  .cta-btn:hover { background: var(--gold-light); }

  .cta-small {
    display: block;
    margin-top: 20px;
    font-size: 12px;
    color: var(--text-muted);
  }

  /* ── FOOTER ── */
  footer {
    padding: 32px 24px;
    text-align: center;
    font-size: 12px;
    color: #5A5040;
    border-top: 1px solid rgba(201,168,76,0.1);
  }

  @media (max-width: 600px) {
    .hero-stat-row { gap: 24px; }
    .plan-card { padding: 28px 20px; }
    .solution-box { padding: 28px 24px; }
    .flow-steps::before { left: 20px; }
    .flow-step-num { width: 40px; height: 40px; font-size: 14px; }
  }
</style>
</head>
<body>

<!-- HERO -->
<header class="hero">
  <span class="badge">居酒屋様向け 営業提案資料</span>
  <h1>
    営業時間中に<span>口コミを獲得</span>。<br>
    お店の評判を、数字で育てます。
  </h1>
  <p class="hero-sub">食べログ・Google口コミの★4以上レビューを、お客様在籍中に自然にお声がけして増やす専門サービス</p>
  <div class="hero-divider"></div>
  <div class="hero-stat-row">
    <div class="hero-stat">
      <span class="num">★4</span>
      <span class="label">以上のみカウント</span>
    </div>
    <div class="hero-stat">
      <span class="num">3</span>
      <span class="label">プランから選べる</span>
    </div>
    <div class="hero-stat">
      <span class="num">550円〜</span>
      <span class="label">1件あたり</span>
    </div>
  </div>
  <div class="scroll-hint">SCROLL</div>
</header>

<!-- PROBLEM -->
<section>
  <p class="section-label">PROBLEM</p>
  <h2 class="section-title">「口コミが少ない」「評価が伸びない」<br>お心当たりはありませんか？</h2>
  <div class="gold-line"></div>
  <p class="section-body">集客の決め手は、もはや食べログ・Googleの口コミ評価です。しかし、満足したお客様も「わざわざ書こう」とはなかなかなりません。声をかけるタイミングも難しく、スタッフの業務も圧迫される——そのループが評価を止めています。</p>

  <div class="problem-grid">
    <div class="problem-item">
      <span class="icon">💬</span>
      <h3>口コミ数が増えない</h3>
      <p>満足しても書いてくれるお客様は少数。自然増加には限界があります。</p>
    </div>
    <div class="problem-item">
      <span class="icon">⭐</span>
      <h3>低評価が目立つ</h3>
      <p>不満なお客様は書きやすい。好評価が増えなければ平均点が下がる一方です。</p>
    </div>
    <div class="problem-item">
      <span class="icon">🔍</span>
      <h3>検索順位が上がらない</h3>
      <p>口コミ数・評価点は検索アルゴリズムに直結。少ないままでは埋もれます。</p>
    </div>
    <div class="problem-item">
      <span class="icon">👥</span>
      <h3>スタッフが動けない</h3>
      <p>ピーク時間帯に口コミをお願いする余裕はどのお店にもありません。</p>
    </div>
  </div>
</section>

<!-- SOLUTION -->
<section style="padding-top: 0;">
  <p class="section-label">SOLUTION</p>
  <h2 class="section-title">私たちが、在籍中のお客様に<br>直接お声がけします。</h2>
  <div class="gold-line"></div>
  <div class="solution-box">
    <p>
      私たちのスタッフが営業時間中にお邪魔し、<strong>お食事・お飲み物を楽しんでいるお客様に自然なかたちで口コミをご案内</strong>します。<br><br>
      「いまQRコードから書いていただけますか？」——その一言をプロが担います。お店のスタッフの方は通常業務に集中したまま、<strong>★4以上の口コミだけを確実に積み上げます</strong>。<br><br>
      開始前・終了後の件数を記録しているため、成果は完全に可視化。<strong>払い過ぎ・払い損は一切ありません</strong>。
    </p>
  </div>
</section>

<!-- PLANS -->
<div class="plans-section">
  <div class="plans-inner">
    <p class="section-label">PLANS</p>
    <h2 class="section-title">3つのプランから<br>目的に合わせてお選びください</h2>
    <div class="gold-line"></div>

    <div class="plans-grid">

      <!-- Plan 1 -->
      <div class="plan-card">
        <p class="plan-num">PLAN 01</p>
        <h3 class="plan-name">単純獲得プラン</h3>
        <div class="plan-price-block">
          <p class="plan-price-label">料金</p>
          <p class="plan-price"><sup>★4以上</sup> ×<span>550</span><span class="plan-price-unit">円 / 件</span></p>
        </div>
        <p class="plan-desc">集計は日単位。訪問開始前と終了後に口コミ数を確認し、増加した★4以上の件数に応じてお支払いいただきます。</p>
        <ul class="plan-features">
          <li>日次集計（開始前・終了後）</li>
          <li>★4以上のみカウント</li>
          <li>成果報酬型でリスクなし</li>
          <li>食べログ・Google両対応</li>
        </ul>
      </div>

      <!-- Plan 2 -->
      <div class="plan-card featured">
        <p class="plan-num">PLAN 02</p>
        <h3 class="plan-name">口コミ獲得<br>構築プラン</h3>
        <div class="plan-price-block">
          <p class="plan-price-label">料金</p>
          <p class="plan-price"><sup>★4以上増加数</sup> ×<span>1,100</span><span class="plan-price-unit">円 / 件</span></p>
        </div>
        <p class="plan-desc">削除リスクを考慮し、集計は月初と月末の2回。純増した★4以上の口コミ件数でのお支払いとなります。口コミ資産を着実に積み上げたい方に。</p>
        <ul class="plan-features">
          <li>月次集計（月初・月末）</li>
          <li>純増件数のみカウント</li>
          <li>削除分は費用なし</li>
          <li>食べログ・Google両対応</li>
          <li>月次レポート付き</li>
        </ul>
      </div>

      <!-- Plan 3 -->
      <div class="plan-card">
        <p class="plan-num">PLAN 03</p>
        <h3 class="plan-name">マーケコンサル<br>プラン</h3>
        <div class="plan-price-block">
          <p class="plan-price-label">料金</p>
          <p class="plan-price"><sup>プラン②＋</sup>22,000<span class="plan-price-unit">円 / 月</span></p>
        </div>
        <p class="plan-desc">プラン②の口コミ獲得に加え、お客様満足度調査を実施。データをもとにレポーティングと改善提案を行います。</p>
        <ul class="plan-features">
          <li>プラン②の全内容含む</li>
          <li>お客様満足度調査の実施</li>
          <li>月次レポーティング</li>
          <li>改善提案レポート提供</li>
          <li>WEB掲載との乖離点の整理</li>
          <li>お客様期待値ズレの可視化</li>
        </ul>
      </div>

    </div>
  </div>
</div>

<!-- FLOW -->
<div class="flow-section">
  <div class="flow-inner">
    <p class="section-label">HOW IT WORKS</p>
    <h2 class="section-title">サービスの流れ</h2>
    <div class="gold-line"></div>

    <div class="flow-steps">
      <div class="flow-step">
        <div class="flow-step-num">01</div>
        <div class="flow-step-content">
          <h3>ご相談・プランの決定</h3>
          <p>お店の規模・目標・現在の口コミ状況をヒアリングし、最適なプランをご提案します。導入前のご相談は無料です。</p>
        </div>
      </div>
      <div class="flow-step">
        <div class="flow-step-num">02</div>
        <div class="flow-step-content">
          <h3>訪問日程の調整</h3>
          <p>営業時間・混雑ピーク・スタッフの動きなどをお聞きし、最も効果的な訪問スケジュールを設定します。</p>
        </div>
      </div>
      <div class="flow-step">
        <div class="flow-step-num">03</div>
        <div class="flow-step-content">
          <h3>開始前の口コミ件数を記録</h3>
          <p>訪問開始時に現在の口コミ数・評価点を記録。成果を正確に測定するための基準値とします。</p>
        </div>
      </div>
      <div class="flow-step">
        <div class="flow-step-num">04</div>
        <div class="flow-step-content">
          <h3>在籍中のお客様にお声がけ</h3>
          <p>食事・ドリンクを楽しんでいるお客様に自然なかたちで口コミをご案内。QRコードを使い、その場で書いていただきます。</p>
        </div>
      </div>
      <div class="flow-step">
        <div class="flow-step-num">05</div>
        <div class="flow-step-content">
          <h3>終了後の件数確認・ご報告</h3>
          <p>終了時に再度件数を確認し、★4以上の増加件数をご報告。プランに応じた費用をご請求します。</p>
        </div>
      </div>
      <div class="flow-step">
        <div class="flow-step-num">06</div>
        <div class="flow-step-content">
          <h3>（プラン③）レポート提出・改善提案</h3>
          <p>満足度調査の結果をまとめたレポートとWEB上の情報とのギャップ分析、改善提案書を月末にご提出します。</p>
        </div>
      </div>
    </div>
  </div>
</div>

<!-- MERIT -->
<div class="merit-section">
  <div class="merit-inner">
    <p class="section-label">MERIT</p>
    <h2 class="section-title">このサービスが選ばれる理由</h2>
    <div class="gold-line"></div>
    <div class="merit-grid">
      <div class="merit-card">
        <h3>完全成果報酬</h3>
        <p>★4以上の口コミが増えた分だけお支払い。無駄なコストは発生しません。</p>
      </div>
      <div class="merit-card">
        <h3>スタッフ負担ゼロ</h3>
        <p>お声がけはすべて私たちが行います。通常業務をそのまま続けていただけます。</p>
      </div>
      <div class="merit-card">
        <h3>高品質なレビュー</h3>
        <p>★4以上のみをカウント。低評価を増やすリスクなく、評価の底上げを図ります。</p>
      </div>
      <div class="merit-card">
        <h3>データで見える成果</h3>
        <p>開始前・終了後の件数を記録。どれだけ増えたかが一目でわかります。</p>
      </div>
    </div>
  </div>
</div>

<!-- CTA -->
<section class="cta-section">
  <h2>まずは無料でご相談ください</h2>
  <p>プランの詳細・導入の流れ・料金試算など、お気軽にお問い合わせいただけます。</p>
  <a class="cta-btn" href="mailto:contact@example.com">お問い合わせ・ご相談はこちら</a>
  <span class="cta-small">※ 初回ご相談・お見積りは完全無料です</span>
</section>

<footer>
  <p>© 2025 口コミ獲得サービス　— 居酒屋様向け営業提案資料</p>
</footer>

</body>
</html>
