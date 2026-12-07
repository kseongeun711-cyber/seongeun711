<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>김성은 | Data & AI Modeling Portfolio</title>
  <link rel="stylesheet" as="style" crossorigin href="https://cdn.jsdelivr.net/gh/orioncactus/pretendard@v1.3.9/dist/web/static/pretendard.min.css" />
  <style>
    :root {
      --bg-canvas: #f6f5f2;
      --bg-card: #ffffff;
      --ink-main: #111827;
      --ink-sub: #4b5563;
      --ink-muted: #6b7280;
      --accent-teal: #0f766e;
      --accent-teal-soft: #ccfbf1;
      --accent-amber: #d97706;
      --border-line: #e5e7eb;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }
    html { scroll-behavior: smooth; }
    body {
      font-family: 'Pretendard', -apple-system, BlinkMacSystemFont, sans-serif;
      background-color: var(--bg-canvas);
      color: var(--ink-main);
      line-height: 1.65;
    }
    a { text-decoration: none; color: inherit; }

    /* 플로팅 다크 네비게이션 */
    .nav-container {
      position: sticky;
      top: 16px;
      z-index: 100;
      max-width: 1060px;
      margin: 0 auto;
      padding: 0 20px;
    }
    header {
      background: rgba(17, 24, 39, 0.94);
      backdrop-filter: blur(10px);
      color: #ffffff;
      border-radius: 16px;
      padding: 14px 28px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      box-shadow: 0 10px 25px rgba(17, 24, 39, 0.12);
    }
    .brand {
      display: flex;
      align-items: center;
      gap: 10px;
      font-weight: 800;
      font-size: 16px;
      letter-spacing: -0.3px;
    }
    .brand-dot {
      width: 10px;
      height: 10px;
      border-radius: 50%;
      background-color: #14b8a6;
    }
    nav { display: flex; gap: 26px; font-size: 14px; font-weight: 500; color: #d1d5db; }
    nav a:hover { color: #ffffff; }

    /* 공통 섹션 */
    .wrapper { max-width: 1060px; margin: 0 auto; padding: 36px 20px; }
    .section-head {
      display: flex;
      justify-content: space-between;
      align-items: flex-end;
      margin-bottom: 24px;
      border-bottom: 2px solid var(--ink-main);
      padding-bottom: 12px;
    }
    .section-head h2 { font-size: 24px; font-weight: 800; letter-spacing: -0.5px; }
    .section-head span { font-size: 13.5px; color: var(--ink-muted); font-weight: 600; }

    /* 섹션 1: 벤토 히어로 + 프로필 사진 */
    .bento-hero {
      display: grid;
      grid-template-columns: 1.55fr 1fr;
      gap: 20px;
      margin-top: 8px;
    }
    .hero-main {
      background: var(--bg-card);
      border: 1px solid var(--border-line);
      border-radius: 24px;
      padding: 42px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
    }
    .kicker {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      background: var(--accent-teal-soft);
      color: var(--accent-teal);
      font-size: 13px;
      font-weight: 700;
      padding: 6px 14px;
      border-radius: 999px;
      width: fit-content;
      margin-bottom: 20px;
    }
    .hero-main h1 {
      font-size: 36px;
      font-weight: 800;
      line-height: 1.28;
      letter-spacing: -0.8px;
      margin-bottom: 16px;
    }
    .hero-main h1 em {
      font-style: normal;
      color: var(--accent-teal);
    }
    .hero-desc {
      font-size: 15.5px;
      color: var(--ink-sub);
      margin-bottom: 28px;
    }
    .hero-actions { display: flex; gap: 12px; flex-wrap: wrap; }
    .btn-dark {
      background: var(--ink-main);
      color: #ffffff;
      padding: 12px 22px;
      border-radius: 10px;
      font-size: 14px;
      font-weight: 700;
    }
    .btn-teal {
      background: var(--accent-teal);
      color: #ffffff;
      padding: 12px 22px;
      border-radius: 10px;
      font-size: 14px;
      font-weight: 700;
    }

    /* 프로필 사진 카드 */
    .photo-card {
      background: var(--bg-card);
      border: 1px solid var(--border-line);
      border-radius: 24px;
      padding: 22px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
    }
    .profile-frame {
      width: 100%;
      height: 290px;
      border-radius: 16px;
      overflow: hidden;
      background: #e2e8f0;
      border: 1px solid var(--border-line);
      position: relative;
    }
    .profile-frame img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
    }
    .photo-caption {
      margin-top: 16px;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }
    .photo-caption strong { font-size: 16px; font-weight: 800; }
    .photo-caption span { font-size: 13px; color: var(--ink-muted); }
    .status-pill {
      font-size: 12px;
      font-weight: 700;
      color: var(--accent-teal);
      background: #f0fdfa;
      border: 1px solid #99f6e4;
      padding: 4px 10px;
      border-radius: 999px;
    }

    /* 4단 핵심 역량 스트립 */
    .pillar-grid {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 16px;
      margin-top: 20px;
    }
    .pillar-item {
      background: var(--bg-card);
      border: 1px solid var(--border-line);
      border-radius: 18px;
      padding: 20px;
    }
    .pillar-num {
      font-size: 12px;
      font-weight: 800;
      color: var(--accent-amber);
      margin-bottom: 6px;
    }
    .pillar-item h3 { font-size: 15.5px; font-weight: 800; margin-bottom: 6px; }
    .pillar-item p { font-size: 13px; color: var(--ink-sub); }

    /* 섹션 2: 프로젝트 + 분석 결과 이미지 카드 */
    .projects-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 24px;
    }
    .proj-card {
      background: var(--bg-card);
      border: 1px solid var(--border-line);
      border-radius: 22px;
      overflow: hidden;
      display: flex;
      flex-direction: column;
    }
    .proj-thumb {
      width: 100%;
      height: 220px;
      background: #f1f5f9;
      border-bottom: 1px solid var(--border-line);
      overflow: hidden;
    }
    .proj-thumb img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
    }
    .proj-body { padding: 26px; flex: 1; display: flex; flex-direction: column; justify-content: space-between; }
    .proj-meta {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 10px;
    }
    .proj-badge {
      font-size: 12px;
      font-weight: 700;
      color: var(--accent-teal);
      background: #f0fdfa;
      padding: 4px 10px;
      border-radius: 6px;
    }
    .proj-body h3 { font-size: 19px; font-weight: 800; margin-bottom: 10px; letter-spacing: -0.3px; }
    .proj-body p { font-size: 14px; color: var(--ink-sub); margin-bottom: 14px; }
    .proj-points {
      font-size: 13.5px;
      color: var(--ink-main);
      padding-left: 18px;
      margin-bottom: 18px;
    }
    .proj-points li { margin-bottom: 5px; }
    .proj-footer {
      border-top: 1px solid var(--border-line);
      padding-top: 14px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 13.5px;
      font-weight: 700;
    }
    .proj-footer a { color: var(--accent-teal); }

    /* 섹션 3: About & Tech & Education */
    .bottom-bento {
      display: grid;
      grid-template-columns: 1.1fr 1fr;
      gap: 24px;
    }
    .card-box {
      background: var(--bg-card);
      border: 1px solid var(--border-line);
      border-radius: 22px;
      padding: 30px;
    }
    .card-box h3 { font-size: 19px; font-weight: 800; margin-bottom: 14px; }
    .card-box p { font-size: 14.5px; color: var(--ink-sub); margin-bottom: 14px; }
    .profile-kv {
      margin-top: 18px;
      border-top: 1px solid var(--border-line);
    }
    .kv-row {
      display: flex;
      justify-content: space-between;
      padding: 11px 0;
      border-bottom: 1px solid #f3f4f6;
      font-size: 14px;
    }
    .kv-row span:first-child { color: var(--ink-muted); }
    .kv-row span:last-child { font-weight: 700; }

    .stack-group { margin-bottom: 22px; }
    .stack-label { font-size: 12.5px; font-weight: 700; color: var(--ink-muted); margin-bottom: 8px; }
    .chip-list { display: flex; flex-wrap: wrap; gap: 8px; }
    .chip {
      background: var(--bg-canvas);
      border: 1px solid var(--border-line);
      padding: 7px 14px;
      border-radius: 8px;
      font-size: 13.5px;
      font-weight: 700;
    }
    .edu-box {
      background: #111827;
      color: #ffffff;
      border-radius: 16px;
      padding: 20px 22px;
      margin-top: 18px;
    }
    .edu-box small { color: #5eead4; font-weight: 700; font-size: 12px; }
    .edu-box h4 { font-size: 16.5px; font-weight: 800; margin: 4px 0; }
    .edu-box p { color: #d1d5db; font-size: 13.5px; margin: 0; }

    footer {
      max-width: 1060px;
      margin: 12px auto 40px;
      padding: 20px;
      text-align: center;
      font-size: 13px;
      color: var(--ink-muted);
    }
  </style>
</head>
<body>

  <!-- 상단 플로팅 네비게이션 -->
  <div class="nav-container">
    <header>
      <div class="brand">
        <span class="brand-dot"></span>
        <span>SEONGEUN.DATA</span>
      </div>
      <nav>
        <a href="#overview">Overview</a>
        <a href="#projects">Projects</a>
        <a href="#about">About & Skills</a>
      </nav>
    </header>
  </div>

  <!-- 1단 캡처 영역: 히어로 + 프로필 사진 + 4대 역량 -->
  <section id="overview" class="wrapper">
    <div class="bento-hero">
      <div class="hero-main">
        <div>
          <div class="kicker">서울사이버대학교 · 빅데이터분석및AI모델링학과</div>
          <h1>데이터의 패턴을 읽고<br><em>모델로 검증하는</em> 김성은입니다.</h1>
          <p class="hero-desc">
            원시 데이터의 결측치와 이상치를 정제하는 전처리부터 탐색적 데이터 분석(EDA), 머신러닝 분류·회귀 모델링까지의 전 과정을 Python과 Google Colab으로 구현하고 기록합니다.
          </p>
        </div>
        <div class="hero-actions">
          <a href="https://github.com/kseongeun711-cyber" target="_blank" class="btn-dark">GitHub 프로필 방문 ↗</a>
          <a href="mailto:k.seongeun711@gmail.com" class="btn-teal">k.seongeun711@gmail.com</a>
        </div>
      </div>

      <!-- 본인 사진 파일 표시 영역 (profile.jpg) -->
      <div class="photo-card">
        <div class="profile-frame">
          <img
            src="profile.jpg"
            alt="김성은 프로필 사진"
            onerror="this.src='data:image/svg+xml;utf8,<svg xmlns=%22http://www.w3.org/2000/svg%22 width=%22400%22 height=%22300%22><rect width=%22100%25%22 height=%22100%25%22 fill=%22%23e2e8f0%22/><text x=%2250%25%22 y=%2246%25%22 dominant-baseline=%22middle%22 text-anchor=%22middle%22 font-family=%22sans-serif%22 font-size=%2216%22 font-weight=%22bold%22 fill=%22%23334155%22>profile.jpg 파일 영역</text><text x=%2250%25%22 y=%2256%25%22 dominant-baseline=%22middle%22 text-anchor=%22middle%22 font-family=%22sans-serif%22 font-size=%2212%22 fill=%22%2364748b%22>레포지토리에 profile.jpg 업로드 시 표시됩니다</text></svg>'"
          />
        </div>
        <div class="photo-caption">
          <div>
            <strong>김성은 (Seongeun Kim)</strong><br>
            <span>Big Data & AI Modeling</span>
          </div>
          <span class="status-pill">Portfolio v1</span>
        </div>
      </div>
    </div>

    <div class="pillar-grid">
      <div class="pillar-item">
        <div class="pillar-num">01 · PREPROCESSING</div>
        <h3>데이터 정제 및 구조화</h3>
        <p>결측치·이상치 처리와 피처 엔지니어링으로 분석 신뢰도 확보</p>
      </div>
      <div class="pillar-item">
        <div class="pillar-num">02 · VISUALIZATION</div>
        <h3>탐색적 데이터 분석(EDA)</h3>
        <p>변수 분포와 상관관계를 시각화하여 핵심 영향 인자 도출</p>
      </div>
      <div class="pillar-item">
        <div class="pillar-num">03 · AI MODELING</div>
        <h3>지도학습 예측 모델링</h3>
        <p>분류·회귀 알고리즘 학습 및 평가지표 기반 최적 모델 선정</p>
      </div>
      <div class="pillar-item">
        <div class="pillar-num">04 · ARCHIVING</div>
        <h3>재현 가능한 코드 기록</h3>
        <p>Google Colab 실습 노트북과 분석 과정을 GitHub에 체계화</p>
      </div>
    </div>
  </section>

  <!-- 2단 캡처 영역: 실습 결과 사진이 포함된 프로젝트 카드 -->
  <section id="projects" class="wrapper">
    <div class="section-head">
      <h2>Projects & Colab Practice</h2>
      <span>실습 결과 시각화 및 코드 아카이브</span>
    </div>

    <div class="projects-grid">
      <!-- 프로젝트 1 (project1.png) -->
      <article class="proj-card">
        <div class="proj-thumb">
          <img
            src="project1.png"
            alt="EDA 분석 결과 시각화 화면"
            onerror="this.src='data:image/svg+xml;utf8,<svg xmlns=%22http://www.w3.org/2000/svg%22 width=%22600%22 height=%22260%22><rect width=%22100%25%22 height=%22100%25%22 fill=%22%23f1f5f9%22/><text x=%2250%25%22 y=%2245%25%22 dominant-baseline=%22middle%22 text-anchor=%22middle%22 font-family=%22sans-serif%22 font-size=%2216%22 font-weight=%22bold%22 fill=%22%230f766e%22>project1.png (Colab 그래프/실습 캡처 영역)</text><text x=%2250%25%22 y=%2257%25%22 dominant-baseline=%22middle%22 text-anchor=%22middle%22 font-family=%22sans-serif%22 font-size=%2212%22 fill=%22%2364748b%22>레포지토리에 project1.png 업로드 시 그래프가 표시됩니다</text></svg>'"
          />
        </div>
        <div class="proj-body">
          <div>
            <div class="proj-meta">
              <span class="proj-badge">Data Preprocessing & EDA</span>
              <span style="font-size:12.5px; color:#6b7280;">Python · Google Colab</span>
            </div>
            <h3>공공·실습 데이터 전처리 및 탐색적 데이터 분석</h3>
            <p>원시 데이터의 품질을 개선하고 주요 변수 간 구조적 패턴과 상관관계를 시각화한 분석 실습입니다.</p>
            <ul class="proj-points">
              <li>결측치 대체·제거 및 이상치 탐색을 통한 분석용 데이터셋 구축</li>
              <li>기초 통계량 산출 및 변수 간 상관관계 히트맵·분포 시각화</li>
            </ul>
          </div>
          <div class="proj-footer">
            <span>Google Colab 실습 노트북</span>
            <a href="https://github.com/kseongeun711-cyber/seongeun711" target="_blank">코드 및 결과 보기 →</a>
          </div>
        </div>
      </article>

      <!-- 프로젝트 2 (project2.png) -->
      <article class="proj-card">
        <div class="proj-thumb">
          <img
            src="project2.png"
            alt="머신러닝 모델 성능 비교 결과 화면"
            onerror="this.src='data:image/svg+xml;utf8,<svg xmlns=%22http://www.w3.org/2000/svg%22 width=%22600%22 height=%22260%22><rect width=%22100%25%22 height=%22100%25%22 fill=%22%23f1f5f9%22/><text x=%2250%25%22 y=%2245%25%22 dominant-baseline=%22middle%22 text-anchor=%22middle%22 font-family=%22sans-serif%22 font-size=%2216%22 font-weight=%22bold%22 fill=%22%230f766e%22>project2.png (모델 비교/결과 캡처 영역)</text><text x=%2250%25%22 y=%2257%25%22 dominant-baseline=%22middle%22 text-anchor=%22middle%22 font-family=%22sans-serif%22 font-size=%2212%22 fill=%22%2364748b%22>레포지토리에 project2.png 업로드 시 결과 화면이 표시됩니다</text></svg>'"
          />
        </div>
        <div class="proj-body">
          <div>
            <div class="proj-meta">
              <span class="proj-badge">Machine Learning</span>
              <span style="font-size:12.5px; color:#6b7280;">Python · Google Colab</span>
            </div>
            <h3>머신러닝 분류·회귀 알고리즘 성능 비교 실습</h3>
            <p>지도학습 기반 분류·회귀 모델을 학습시키고 정량적 평가지표로 알고리즘별 성능을 비교 검증했습니다.</p>
            <ul class="proj-points">
              <li>Train/Test 데이터 분할 및 피처 스케일링 전처리 파이프라인 적용</li>
              <li>Accuracy, F1-Score, RMSE 지표를 활용한 모델 성능 비교 및 해석</li>
            </ul>
          </div>
          <div class="proj-footer">
            <span>Google Colab 실습 노트북</span>
            <a href="https://github.com/kseongeun711-cyber/seongeun711" target="_blank">코드 및 결과 보기 →</a>
          </div>
        </div>
      </article>
    </div>
  </section>

  <!-- 3단 캡처 영역: About Me & Tech Stack & 학력 -->
  <section id="about" class="wrapper">
    <div class="section-head">
      <h2>About & Technical Stack</h2>
      <span>전공 역량 및 사용 도구</span>
    </div>

    <div class="bottom-bento">
      <div class="card-box">
        <h3>데이터로 근거를 만드는 학습 과정</h3>
        <p>
          서울사이버대학교 빅데이터분석및AI모델링학과에서 데이터 분석의 기초 이론부터 머신러닝·딥러닝 모델 구현까지 단계적으로 역량을 넓혀가고 있습니다.
        </p>
        <p>
          단순히 코드를 실행하는 데 그치지 않고, 데이터의 특성에 맞는 전처리 방식과 평가지표를 선택해 모델의 한계를 보완하는 과정을 중요하게 생각합니다.
        </p>

        <div class="profile-kv">
          <div class="kv-row"><span>이름</span><span>김성은 (Seongeun Kim)</span></div>
          <div class="kv-row"><span>전공</span><span>빅데이터분석및AI모델링학과</span></div>
          <div class="kv-row"><span>GitHub</span><span>github.com/kseongeun711-cyber</span></div>
          <div class="kv-row"><span>이메일</span><span>k.seongeun711@gmail.com</span></div>
        </div>
      </div>

      <div class="card-box">
        <h3>Core Tech Stack</h3>
        <div class="stack-group">
          <div class="stack-label">MAIN LANGUAGE & ENVIRONMENT</div>
          <div class="chip-list">
            <span class="chip">Python</span>
            <span class="chip">Google Colab</span>
            <span class="chip">Git & GitHub</span>
          </div>
        </div>

        <div class="stack-group">
          <div class="stack-label">DATA ANALYSIS & MODELING</div>
          <div class="chip-list">
            <span class="chip">Pandas</span>
            <span class="chip">NumPy</span>
            <span class="chip">Scikit-Learn</span>
            <span class="chip">Matplotlib / Seaborn</span>
          </div>
        </div>

        <div class="edu-box">
          <small>EDUCATION</small>
          <h4>서울사이버대학교 빅데이터분석및AI모델링학과</h4>
          <p>데이터 전처리 · 통계 분석 · 머신러닝 및 인공지능 모델링 전공 재학</p>
        </div>
      </div>
    </div>
  </section>

  <footer>
    © 2026 Seongeun Kim · Built with HTML/CSS & Hosted on GitHub Pages
  </footer>

</body>
</html>
