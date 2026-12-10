<!doctype html>
<html lang="mn">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#f6f7f2">
  <title>Олдсон — Сургуулийн алдагдсан эд зүйлс</title>
  <style>
    :root {
      color-scheme: light;
      --ink: #17251f;
      --muted: #748078;
      --green: #245c46;
      --green-dark: #194533;
      --mint: #e8f1e9;
      --paper: #f6f7f2;
      --white: #fff;
      --line: #e7eae3;
      --orange: #e8a34c;
      --shadow: 0 16px 45px rgba(30, 55, 42, .08);
    }

    * { box-sizing: border-box; }
    body {
      margin: 0;
      color: var(--ink);
      background: var(--paper);
      font-family: Inter, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      line-height: 1.5;
    }
    button, input, select, textarea { font: inherit; }
    button { cursor: pointer; }
    a { color: inherit; text-decoration: none; }
    .wrap { width: min(1120px, calc(100% - 44px)); margin: 0 auto; }

    header {
      height: 78px;
      display: flex;
      align-items: center;
      border-bottom: 1px solid rgba(30, 55, 42, .06);
      background: rgba(246, 247, 242, .88);
    }
    .nav { display: flex; align-items: center; justify-content: space-between; gap: 20px; }
    .brand { display: inline-flex; align-items: center; gap: 10px; font-size: 21px; font-weight: 800; letter-spacing: -.7px; }
    .brand-mark {
      width: 36px; height: 36px; display: grid; place-items: center;
      color: #fff; background: var(--green); border-radius: 12px; font-size: 19px;
    }
    .nav-links { display: flex; gap: 32px; color: #5d6a61; font-size: 14px; font-weight: 600; }
    .nav-links a:hover { color: var(--green); }
    .button {
      border: 0; border-radius: 12px; padding: 12px 18px; font-weight: 700;
      transition: transform .18s ease, background .18s ease;
    }
    .button:hover { transform: translateY(-1px); }
    .button-primary { background: var(--green); color: #fff; }
    .button-primary:hover { background: var(--green-dark); }
    .button-light { color: var(--green); background: #fff; border: 1px solid var(--line); }
    .button-small { padding: 10px 14px; font-size: 13px; }

    .hero { padding: 62px 0 46px; }
    .hero-grid { display: grid; grid-template-columns: 1.12fr .88fr; align-items: center; gap: 40px; }
    .eyebrow {
      display: inline-flex; align-items: center; gap: 8px; padding: 7px 12px;
      color: var(--green); background: var(--mint); border-radius: 30px;
      font-size: 12px; font-weight: 800; letter-spacing: .3px;
    }
    .eyebrow-dot { width: 7px; height: 7px; background: #58a071; border-radius: 50%; }
    h1 { max-width: 580px; margin: 19px 0 15px; font-size: clamp(40px, 5.2vw, 64px); line-height: 1.04; letter-spacing: -3.2px; }
    h1 span { color: var(--green); }
    .hero-copy { max-width: 510px; margin: 0; color: #66736a; font-size: 16px; }
    .hero-actions { display: flex; flex-wrap: wrap; gap: 11px; margin-top: 26px; }
    .hero-visual {
      min-height: 310px; position: relative; overflow: hidden; display: grid; place-items: center;
      background: #e6efe5; border-radius: 28px;
    }
    .hero-visual::before, .hero-visual::after {
      content: ""; position: absolute; border: 1px solid rgba(36, 92, 70, .11); border-radius: 50%;
    }
    .hero-visual::before { width: 330px; height: 330px; }
    .hero-visual::after { width: 240px; height: 240px; }
    .visual-sun { position: absolute; width: 185px; height: 185px; background: #d3e4d3; border-radius: 50%; }
    .bag { z-index: 1; position: relative; font-size: 112px; filter: drop-shadow(0 15px 12px rgba(25, 69, 51, .12)); transform: rotate(-7deg); }
    .float-card {
      z-index: 2; position: absolute; display: flex; align-items: center; gap: 10px; padding: 11px 14px;
      border-radius: 14px; background: #fff; box-shadow: var(--shadow); font-size: 12px; font-weight: 700;
    }
    .float-card small { display: block; color: var(--muted); font-size: 10px; font-weight: 500; }
    .float-icon { display: grid; place-items: center; width: 34px; height: 34px; border-radius: 10px; background: #fff3df; font-size: 19px; }
    .float-one { top: 48px; left: 22px; transform: rotate(-4deg); }
    .float-two { right: 18px; bottom: 42px; transform: rotate(4deg); }

    .stats {
      display: flex; gap: 32px; margin-top: 29px; padding-top: 22px; border-top: 1px solid var(--line);
    }
    .stat strong { display: block; font-size: 20px; letter-spacing: -.5px; }
    .stat span { color: var(--muted); font-size: 12px; }

    .listing { padding: 24px 0 82px; }
    .section-heading { display: flex; align-items: end; justify-content: space-between; gap: 18px; margin-bottom: 22px; }
    .section-heading h2 { margin: 0; font-size: 28px; letter-spacing: -1px; }
    .section-heading p { margin: 5px 0 0; color: var(--muted); font-size: 14px; }
    .search-row { display: grid; grid-template-columns: minmax(200px, 1fr) 205px auto; gap: 10px; margin-bottom: 20px; }
    .search-box, .select-box {
      min-height: 48px; display: flex; align-items: center; gap: 10px; padding: 0 14px;
      border: 1px solid var(--line); border-radius: 12px; background: #fff;
    }
    .search-box span { color: #829087; font-size: 18px; }
    .search-box input, .select-box select { width: 100%; padding: 0; border: 0; outline: 0; color: var(--ink); background: transparent; }
    .select-box select { cursor: pointer; }
    .filters { display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 22px; }
    .filter-chip {
      border: 1px solid var(--line); border-radius: 30px; padding: 8px 14px;
      color: #68756c; background: transparent; font-size: 12px; font-weight: 700;
    }
    .filter-chip.active { color: #fff; border-color: var(--green); background: var(--green); }
    .item-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 18px; }
    .item-card { overflow: hidden; border: 1px solid #eceee8; border-radius: 18px; background: #fff; transition: transform .2s, box-shadow .2s; }
    .item-card:hover { transform: translateY(-3px); box-shadow: var(--shadow); }
    .item-art {
      height: 175px; position: relative; display: grid; place-items: center;
      background: var(--card-bg, #edf2e8);
    }
    .item-emoji { font-size: 74px; filter: drop-shadow(0 8px 8px rgba(35, 54, 41, .12)); }
    .item-photo { width: 100%; height: 100%; object-fit: cover; }
    .badge { position: absolute; top: 13px; left: 13px; padding: 6px 10px; border-radius: 20px; font-size: 10px; font-weight: 800; }
    .badge-found { color: #245c46; background: #e4f2e7; }
    .badge-lost { color: #955d19; background: #fff0d9; }
    .item-body { padding: 16px; }
    .item-title-row { display: flex; justify-content: space-between; align-items: start; gap: 10px; }
    .item-title { margin: 0; font-size: 16px; font-weight: 800; letter-spacing: -.3px; }
    .item-category { color: var(--muted); font-size: 11px; white-space: nowrap; }
    .item-description { min-height: 39px; margin: 8px 0 13px; color: #748078; font-size: 12px; line-height: 1.6; }
    .item-meta { display: flex; justify-content: space-between; gap: 8px; padding-top: 12px; border-top: 1px solid #f0f1ed; color: #7a867d; font-size: 11px; }
    .item-meta span { overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
    .item-footer { display: flex; justify-content: space-between; align-items: center; margin-top: 14px; }
    .item-footer small { color: #9aa39c; font-size: 10px; }
    .text-button { padding: 0; border: 0; color: var(--green); background: none; font-size: 12px; font-weight: 800; }
    .empty-state { display: none; grid-column: 1/-1; padding: 48px 20px; text-align: center; border: 1px dashed #d9dfd7; border-radius: 16px; color: var(--muted); }
    .empty-state strong { display: block; margin-bottom: 4px; color: var(--ink); }

    .how { padding: 56px 0; background: #edf2eb; }
    .how h2 { margin: 0; text-align: center; font-size: 28px; letter-spacing: -1px; }
    .how-intro { margin: 7px 0 28px; color: var(--muted); text-align: center; font-size: 14px; }
    .steps { display: grid; grid-template-columns: repeat(3, 1fr); gap: 16px; }
    .step { padding: 22px; border: 1px solid rgba(36, 92, 70, .08); border-radius: 17px; background: rgba(255,255,255,.72); }
    .step-number { width: 34px; height: 34px; display: grid; place-items: center; margin-bottom: 16px; color: var(--green); background: #e1eee2; border-radius: 11px; font-size: 13px; font-weight: 800; }
    .step h3 { margin: 0 0 6px; font-size: 15px; }
    .step p { margin: 0; color: var(--muted); font-size: 12px; line-height: 1.7; }
    .privacy-note { max-width: 710px; margin: 22px auto 0; color: #64746a; text-align: center; font-size: 12px; }
    footer { padding: 25px 0; color: #7c887f; font-size: 12px; }
    .footer-row { display: flex; justify-content: space-between; gap: 15px; }

    dialog { width: min(510px, calc(100% - 28px)); max-height: min(90vh, 760px); padding: 0; overflow: auto; border: 0; border-radius: 20px; box-shadow: 0 25px 90px rgba(15, 32, 22, .25); }
    dialog::backdrop { background: rgba(15, 27, 20, .5); backdrop-filter: blur(3px); }
    .dialog-inner { padding: 25px; }
    .dialog-heading { display: flex; justify-content: space-between; align-items: start; gap: 15px; margin-bottom: 19px; }
    .dialog-heading h2 { margin: 0; font-size: 23px; letter-spacing: -.8px; }
    .dialog-heading p { margin: 4px 0 0; color: var(--muted); font-size: 12px; }
    .close-button { width: 34px; height: 34px; flex: 0 0 auto; border: 0; border-radius: 10px; color: #637067; background: #f1f3ef; font-size: 18px; }
    .form-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 13px; }
    .field { display: flex; flex-direction: column; gap: 6px; }
    .field.full { grid-column: 1/-1; }
    .field label { color: #4e5e53; font-size: 11px; font-weight: 800; }
    .field input, .field select, .field textarea {
      width: 100%; min-height: 42px; padding: 10px 11px; border: 1px solid #e3e8e1;
      border-radius: 10px; outline: 0; color: var(--ink); background: #fff; font-size: 12px;
    }
    .field input:focus, .field select:focus, .field textarea:focus { border-color: #82a891; box-shadow: 0 0 0 3px #e8f1e9; }
    .field textarea { min-height: 76px; resize: vertical; }
    .field .help { color: #879289; font-size: 10px; }
    .form-error { display: none; margin: 13px 0 0; color: #a63e30; font-size: 12px; }
    .form-actions { display: flex; justify-content: end; gap: 9px; margin-top: 18px; }
    .detail-art { height: 190px; display: grid; place-items: center; border-radius: 14px; background: #edf2e8; font-size: 80px; }
    .detail-copy { color: #69766d; font-size: 13px; line-height: 1.7; }
    .detail-safe { padding: 12px; border-radius: 11px; color: #4f6858; background: #edf4ed; font-size: 11px; }
    .upload-label { display: block; padding: 12px; border: 1px dashed #ccd7cc; border-radius: 10px; color: #6b796f; background: #fafbf9; cursor: pointer; text-align: center; font-size: 11px; }
    #photo-preview { display: none; width: 100%; max-height: 130px; margin-top: 8px; object-fit: cover; border-radius: 9px; }

    @media (max-width: 800px) {
      .hero-grid { grid-template-columns: 1fr .8fr; gap: 22px; }
      .hero-visual { min-height: 270px; }
      .item-grid { grid-template-columns: repeat(2, 1fr); }
      .nav-links { gap: 18px; }
    }
    @media (max-width: 600px) {
      .wrap { width: min(100% - 30px, 480px); }
      header { height: 66px; }
      .brand { font-size: 19px; }
      .nav-links { display: none; }
      .nav .button { padding: 10px 12px; font-size: 12px; }
      .hero { padding: 39px 0 32px; }
      .hero-grid { grid-template-columns: 1fr; }
      h1 { max-width: 430px; font-size: 46px; letter-spacing: -2.5px; }
      .hero-copy { font-size: 14px; }
      .hero-visual { min-height: 245px; }
      .bag { font-size: 91px; }
      .float-one { top: 28px; left: 12px; }
      .float-two { right: 10px; bottom: 24px; }
      .stats { gap: 20px; }
      .stat strong { font-size: 17px; }
      .listing { padding: 15px 0 58px; }
      .section-heading { align-items: start; }
      .section-heading h2 { font-size: 24px; }
      .search-row { grid-template-columns: 1fr; }
      .search-row .button { width: 100%; }
      .item-grid { grid-template-columns: 1fr; }
      .item-art { height: 185px; }
      .steps { grid-template-columns: 1fr; }
      .how { padding: 42px 0; }
      .footer-row { flex-direction: column; }
    }
    @media (prefers-reduced-motion: reduce) {
      *, *::before, *::after { scroll-behavior: auto !important; transition-duration: .01ms !important; }
    }
  </style>
</head>
<body>
  <header>
    <div class="wrap nav">
      <a class="brand" href="#" aria-label="Олдсон нүүр хуудас"><span class="brand-mark">↗</span> олдсон</a>
      <nav class="nav-links" aria-label="Үндсэн цэс">
        <a href="#items">Эд зүйлс</a>
        <a href="#how">Хэрхэн ажилладаг вэ?</a>
      </nav>
      <button class="button button-primary button-small" type="button" data-open-report>＋ Зар нэмэх</button>
    </div>
  </header>

  <main>
    <section class="hero">
      <div class="wrap hero-grid">
        <div>
          <div class="eyebrow"><span class="eyebrow-dot"></span> СУРГУУЛИЙН ОЛДСОН ЭД ЗҮЙЛС</div>
          <h1>Алдсан зүйлээ <span>хамтдаа олъё.</span></h1>
          <p class="hero-copy">Сургууль дээрээ гээсэн эсвэл олсон зүйлээ энд бүртгүүлээрэй. Зөв зүйл эзэндээ хурдан очиход бид тусална.</p>
          <div class="hero-actions">
            <button class="button button-primary" type="button" data-open-report>Эд зүйл бүртгүүлэх <span aria-hidden="true">↗</span></button>
            <a class="button button-light" href="#items">Эд зүйл хайх ↓</a>
          </div>
          <div class="stats" aria-label="Сайтын мэдээлэл">
            <div class="stat"><strong id="stat-count">6+</strong><span>бүртгэлтэй зүйл</span></div>
            <div class="stat"><strong>1 зорилго</strong><span>эзэнд нь хүргэх</span></div>
            <div class="stat"><strong>100%</strong><span>сургуулийн хүрээнд</span></div>
          </div>
        </div>
        <div class="hero-visual" aria-hidden="true">
          <div class="visual-sun"></div><div class="bag">🎒</div>
          <div class="float-card float-one"><span class="float-icon">🔑</span><span>Түлхүүр олдлоо<small>Номын сан · Өнөөдөр</small></span></div>
          <div class="float-card float-two"><span class="float-icon">📚</span><span>Эзнээ хүлээж байна<small>Сургуулийн эд зүйлс</small></span></div>
        </div>
      </div>
    </section>

    <section class="listing" id="items">
      <div class="wrap">
        <div class="section-heading">
          <div><h2>Сүүлийн зарууд</h2><p>Хайж буй зүйлтэйгээ төстэй зар байгаа эсэхийг шалгаарай.</p></div>
        </div>
        <div class="search-row">
          <label class="search-box"><span aria-hidden="true">⌕</span><input id="search-input" type="search" placeholder="Юу хайж байна? Жишээ нь: хар цүнх" aria-label="Зараас хайх"></label>
          <label class="select-box"><select id="location-filter" aria-label="Байршлаар шүүх"><option value="">Бүх байршил</option><option>Номын сан</option><option>Спорт заал</option><option>2-р давхар</option><option>Сургуулийн үүд</option><option>Цайны газар</option></select></label>
          <button class="button button-primary" type="button" data-open-report>＋ Зар нэмэх</button>
        </div>
        <div class="filters" role="group" aria-label="Зарын төрлөөр шүүх">
          <button class="filter-chip active" type="button" data-filter="all">Бүгд</button>
          <button class="filter-chip" type="button" data-filter="found">Олдсон</button>
          <button class="filter-chip" type="button" data-filter="lost">Алга болсон</button>
        </div>
        <div class="item-grid" id="item-grid" aria-live="polite"></div>
      </div>
    </section>

    <section class="how" id="how">
      <div class="wrap">
        <h2>Энгийнээр, аюулгүйгээр</h2>
        <p class="how-intro">Зөв зүйл эзэндээ очих гурван алхам.</p>
        <div class="steps">
          <article class="step"><div class="step-number">01</div><h3>Зар оруулах</h3><p>Алдсан эсвэл олсон зүйлээ зураг, тайлбар, байршлын хамт бүртгүүлнэ.</p></article>
          <article class="step"><div class="step-number">02</div><h3>Төстэй зар хайх</h3><p>Нэр, төрөл, байршлаар шүүж өөрийн хайж буй зүйлтэй таарах зарыг олно.</p></article>
          <article class="step"><div class="step-number">03</div><h3>Сургуулиас авах</h3><p>Зар таарвал ангийн багш эсвэл сургуулийн жижүүрт хандаж эд зүйлээ авна.</p></article>
        </div>
        <p class="privacy-note">🔒 Аюулгүй байдлын үүднээс утасны дугаар, гэрийн хаяг зэрэг хувийн мэдээллийг зар дээрээ бүү бичээрэй. Эд зүйлээ сургуулийн ажилтнаар дамжуулан аваарай.</p>
      </div>
    </section>
  </main>

  <footer><div class="wrap footer-row"><span class="brand"><span class="brand-mark">↗</span> олдсон</span><span>Сургуулийн хамт олонд зориулсан алдагдсан эд зүйлийн самбар.</span></div></footer>

  <dialog id="report-dialog" aria-labelledby="report-title">
    <div class="dialog-inner">
      <div class="dialog-heading">
        <div><h2 id="report-title">Эд зүйл бүртгүүлэх</h2><p>Таны зар энэ төхөөрөмж дээр хадгалагдана.</p></div>
        <button class="close-button" type="button" data-close-dialog aria-label="Хаах">×</button>
      </div>
      <form id="report-form">
        <div class="form-grid">
          <div class="field"><label for="report-type">Зарын төрөл *</label><select id="report-type" required><option value="lost">Алга болсон</option><option value="found">Олдсон</option></select></div>
          <div class="field"><label for="report-category">Төрөл *</label><select id="report-category" required><option value="Цүнх">Цүнх</option><option value="Хувцас">Хувцас</option><option value="Хичээлийн хэрэгсэл">Хичээлийн хэрэгсэл</option><option value="Түлхүүр">Түлхүүр</option><option value="Электрон хэрэгсэл">Электрон хэрэгсэл</option><option value="Бусад">Бусад</option></select></div>
          <div class="field full"><label for="report-name">Зарын гарчиг *</label><input id="report-name" maxlength="60" placeholder="Жишээ нь: Хар өнгийн усны сав" required></div>
          <div class="field"><label for="report-location">Байршил *</label><select id="report-location" required><option value="">Сонгох</option><option>Номын сан</option><option>Спорт заал</option><option>2-р давхар</option><option>Сургуулийн үүд</option><option>Цайны газар</option><option>Бусад</option></select></div>
          <div class="field"><label for="report-date">Огноо *</label><input id="report-date" type="date" required></div>
          <div class="field full"><label for="report-description">Дэлгэрэнгүй тайлбар *</label><textarea id="report-description" maxlength="220" placeholder="Өнгө, онцлог шинжийг бичнэ үү. Эд зүйл таных гэдгийг батлах нууц шинжийг үлдээгээрэй." required></textarea><span class="help">Утасны дугаар болон хувийн мэдээлэл бүү оруулаарай.</span></div>
          <div class="field full"><label>Зургийг хавсаргах (заавал биш)</label><label class="upload-label" for="report-photo">📷 Зураг сонгох · JPG, PNG, WEBP · 1MB хүртэл</label><input id="report-photo" type="file" accept="image/jpeg,image/png,image/webp" hidden><img id="photo-preview" alt="Сонгосон зургийн урьдчилан харах"></div>
        </div>
        <p class="form-error" id="form-error" role="alert"></p>
        <div class="form-actions"><button class="button button-light" type="button" data-close-dialog>Болих</button><button class="button button-primary" type="submit">Зар нийтлэх</button></div>
      </form>
    </div>
  </dialog>

  <dialog id="detail-dialog" aria-labelledby="detail-title">
    <div class="dialog-inner">
      <div class="dialog-heading"><div><h2 id="detail-title"></h2><p id="detail-subtitle"></p></div><button class="close-button" type="button" data-close-dialog aria-label="Хаах">×</button></div>
      <div class="detail-art" id="detail-art"></div>
      <p class="detail-copy" id="detail-description"></p>
      <div class="detail-safe">🔒 Энэ зарыг сонирхож байвал ангийн багш эсвэл сургуулийн жижүүрт хандана уу. Хувийн холбоо барих мэдээлэл нийтэд харагдахгүй.</div>
      <div class="form-actions"><button class="button button-primary" type="button" data-close-dialog>Ойлголоо</button></div>
    </div>
  </dialog>

  <script>
    const seedItems = [
      { id: "seed-1", type: "found", name: "Цэнхэр усны сав", category: "Бусад", location: "Номын сан", date: "2026-12-02", description: "Номын сангийн уншлагын ширээн дээрээс олдсон. Цэнхэр өнгийн сав.", emoji: "🧴", bg: "#eaf2ef" },
      { id: "seed-2", type: "lost", name: "Хар спорт цамц", category: "Хувцас", location: "Спорт заал", date: "2026-12-01", description: "Бэлтгэлийн дараа алга болсон. Ханцуй дээрээ жижиг цагаан тэмдэгтэй.", emoji: "🧥", bg: "#f2eee8" },
      { id: "seed-3", type: "found", name: "Түлхүүрийн оосор", category: "Түлхүүр", location: "2-р давхар", date: "2026-11-30", description: "2-р давхрын коридороос олсон түлхүүрийн оосор.", emoji: "🔑", bg: "#f5efe2" },
      { id: "seed-4", type: "lost", name: "Ногоон үүргэвч", category: "Цүнх", location: "Сургуулийн үүд", date: "2026-11-29", description: "Ногоон жижиг үүргэвчээ үүдний ойролцоо мартсан байж магадгүй.", emoji: "🎒", bg: "#e8efe7" },
      { id: "seed-5", type: "found", name: "Хичээлийн дэвтэр", category: "Хичээлийн хэрэгсэл", location: "Цайны газар", date: "2026-11-28", description: "Цайны газрын ширээн дээрээс олдсон дэвтэр.", emoji: "📒", bg: "#f3e9e7" },
      { id: "seed-6", type: "found", name: "Утасны гэр", category: "Электрон хэрэгсэл", location: "2-р давхар", date: "2026-11-27", description: "2-р давхрын шатны ойролцоо унасан байсан.", emoji: "📱", bg: "#e9edf4" }
    ];
    const icons = { "Цүнх": "🎒", "Хувцас": "🧥", "Хичээлийн хэрэгсэл": "📒", "Түлхүүр": "🔑", "Электрон хэрэгсэл": "📱", "Бусад": "🧴" };
    const backgrounds = ["#e8efe7", "#f5efe2", "#e9edf4", "#f3e9e7", "#eaf2ef"];
    const grid = document.getElementById("item-grid");
    const form = document.getElementById("report-form");
    const reportDialog = document.getElementById("report-dialog");
    const detailDialog = document.getElementById("detail-dialog");
    const photoInput = document.getElementById("report-photo");
    const photoPreview = document.getElementById("photo-preview");
    let activeFilter = "all";
    let uploadedImage = "";

    function loadItems() {
      try {
        const saved = JSON.parse(localStorage.getItem("olds-on-items") || "[]");
        return [...saved, ...seedItems];
      } catch (error) {
        console.error("Зар хадгалсан мэдээллийг уншиж чадсангүй.", error);
        return seedItems;
      }
    }

    function formatDate(value) {
      if (!value) return "Огноо тодорхойгүй";
      const date = new Date(value + "T00:00:00");
      if (Number.isNaN(date.getTime())) return "Огноо тодорхойгүй";
      return new Intl.DateTimeFormat("mn-MN", { month: "short", day: "numeric" }).format(date);
    }

    function escapeHTML(value) {
      return String(value).replace(/[&<>"']/g, character => ({
        "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;"
      })[character]);
    }

    function renderItems() {
      const search = document.getElementById("search-input").value.trim().toLocaleLowerCase("mn");
      const location = document.getElementById("location-filter").value;
      const items = loadItems().filter(item => {
        const matchesType = activeFilter === "all" || item.type === activeFilter;
        const matchesLocation = !location || item.location === location;
        const haystack = [item.name, item.category, item.description, item.location].join(" ").toLocaleLowerCase("mn");
        return matchesType && matchesLocation && haystack.includes(search);
      });
      grid.innerHTML = "";
      document.getElementById("stat-count").textContent = `${loadItems().length}+`;
      if (!items.length) {
        grid.innerHTML = '<div class="empty-state" style="display:block"><strong>Тохирох зар олдсонгүй</strong>Хайлтын үг эсвэл шүүлтүүрээ өөрчлөөд үзээрэй.</div>';
        return;
      }
      for (const item of items) {
        const card = document.createElement("article");
        card.className = "item-card";
        const typeLabel = item.type === "found" ? "Олдсон" : "Алга болсон";
        const picture = item.image
          ? `<img class="item-photo" src="${item.image}" alt="${escapeHTML(item.name)}">`
          : `<span class="item-emoji" aria-hidden="true">${escapeHTML(item.emoji || icons[item.category] || "📦")}</span>`;
        card.innerHTML = `
          <div class="item-art" style="--card-bg:${escapeHTML(item.bg || "#edf2e8")}">
            ${picture}<span class="badge ${item.type === "found" ? "badge-found" : "badge-lost"}">${typeLabel}</span>
          </div>
          <div class="item-body">
            <div class="item-title-row"><h3 class="item-title">${escapeHTML(item.name)}</h3><span class="item-category">${escapeHTML(item.category)}</span></div>
            <p class="item-description">${escapeHTML(item.description)}</p>
            <div class="item-meta"><span>⌖ ${escapeHTML(item.location)}</span><span>${formatDate(item.date)}</span></div>
            <div class="item-footer"><small>Сургуулийн зар</small><button class="text-button" type="button" data-item-id="${escapeHTML(item.id)}">Дэлгэрэнгүй →</button></div>
          </div>`;
        grid.append(card);
      }
      grid.querySelectorAll("[data-item-id]").forEach(button => button.addEventListener("click", () => openDetails(button.dataset.itemId)));
    }

    function openDetails(id) {
      const item = loadItems().find(candidate => candidate.id === id);
      if (!item) return;
      document.getElementById("detail-title").textContent = item.name;
      document.getElementById("detail-subtitle").textContent = `${item.type === "found" ? "Олдсон" : "Алга болсон"} · ${item.category} · ${item.location} · ${formatDate(item.date)}`;
      const art = document.getElementById("detail-art");
      art.innerHTML = item.image ? `<img class="item-photo" style="border-radius:14px" src="${item.image}" alt="${escapeHTML(item.name)}">` : escapeHTML(item.emoji || icons[item.category] || "📦");
      art.style.background = item.bg || "#edf2e8";
      document.getElementById("detail-description").textContent = item.description;
      detailDialog.showModal();
    }

    document.querySelectorAll("[data-open-report]").forEach(button => button.addEventListener("click", () => {
      document.getElementById("report-date").value = new Date().toISOString().slice(0, 10);
      reportDialog.showModal();
    }));
    document.querySelectorAll("[data-close-dialog]").forEach(button => button.addEventListener("click", () => {
      button.closest("dialog").close();
    }));
    document.querySelectorAll("[data-filter]").forEach(button => button.addEventListener("click", () => {
      activeFilter = button.dataset.filter;
      document.querySelectorAll("[data-filter]").forEach(chip => chip.classList.toggle("active", chip === button));
      renderItems();
    }));
    document.getElementById("search-input").addEventListener("input", renderItems);
    document.getElementById("location-filter").addEventListener("change", renderItems);
    photoInput.addEventListener("change", () => {
      const file = photoInput.files[0];
      uploadedImage = "";
      photoPreview.removeAttribute("src");
      photoPreview.style.display = "none";
      if (!file) return;
      if (!["image/jpeg", "image/png", "image/webp"].includes(file.type) || file.size > 1024 * 1024) {
        document.getElementById("form-error").textContent = "Зөвхөн JPG, PNG, WEBP зураг 1MB хүртэл хэмжээтэйгээр оруулна уу.";
        document.getElementById("form-error").style.display = "block";
        photoInput.value = "";
        return;
      }
      const reader = new FileReader();
      reader.addEventListener("load", () => {
        uploadedImage = String(reader.result);
        photoPreview.src = uploadedImage;
        photoPreview.style.display = "block";
      });
      reader.addEventListener("error", () => {
        document.getElementById("form-error").textContent = "Зургийг уншиж чадсангүй. Өөр зураг сонгоно уу.";
        document.getElementById("form-error").style.display = "block";
      });
      reader.readAsDataURL(file);
    });

    form.addEventListener("submit", event => {
      event.preventDefault();
      const errorBox = document.getElementById("form-error");
      errorBox.style.display = "none";
      const item = {
        id: `item-${Date.now()}`,
        type: document.getElementById("report-type").value,
        category: document.getElementById("report-category").value,
        name: document.getElementById("report-name").value.trim(),
        location: document.getElementById("report-location").value,
        date: document.getElementById("report-date").value,
        description: document.getElementById("report-description").value.trim(),
        emoji: icons[document.getElementById("report-category").value] || "📦",
        bg: backgrounds[Math.floor(Math.random() * backgrounds.length)],
        image: uploadedImage
      };
      if (!form.reportValidity()) return;
      try {
        const current = JSON.parse(localStorage.getItem("olds-on-items") || "[]");
        localStorage.setItem("olds-on-items", JSON.stringify([item, ...current]));
      } catch (error) {
        console.error("Зарыг энэ төхөөрөмжид хадгалж чадсангүй.", error);
        errorBox.textContent = "Зарыг хадгалж чадсангүй. Хадгалах зай хүрэлцэж байгаа эсэхийг шалгаад дахин оролдоно уу.";
        errorBox.style.display = "block";
        return;
      }
      form.reset();
      uploadedImage = "";
      photoPreview.removeAttribute("src");
      photoPreview.style.display = "none";
      reportDialog.close();
      renderItems();
      document.getElementById("items").scrollIntoView({ behavior: "smooth" });
    });

    renderItems();
  </script>
</body>
</html>
