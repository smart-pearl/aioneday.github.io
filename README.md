<!DOCTYPE html>
<html lang="ko" data-theme="light">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>KIM HYEON JU | AI Specialist Portfolio</title>
    
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,700;1,700&family=Inter:wght@300;400;600;700&family=Noto+Sans+KR:wght@100;300;400;700&family=Space+Mono&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://unpkg.com/aos@next/dist/aos.css" />
    
    <style>
        :root {
            --p-navy: #0F172A;
            --p-blue: #2563EB;
            --p-teal: #00E5C8;
            --p-warm: #FDFCF9;
            --p-border: rgba(15, 23, 42, 0.08);
            --p-shadow: 0 30px 60px rgba(0, 0, 0, 0.06);
            --transition: all 0.5s cubic-bezier(0.2, 1, 0.3, 1);
        }

        [data-theme="dark"] {
            --p-warm: #020617;
            --text-main: #F8FAFC;
            --p-navy: #38BDF8;
            --p-border: rgba(255, 255, 255, 0.06);
        }

        * { margin: 0; padding: 0; box-sizing: border-box; }
        html { scroll-behavior: smooth; }
        body {
            font-family: 'Inter', 'Noto Sans KR', sans-serif;
            background-color: var(--p-warm);
            color: var(--p-navy);
            overflow-x: hidden;
            line-height: 1.6;
        }

        /* ─── NAVIGATION & LOGO ─── */
        nav {
            position: fixed; top: 0; width: 100%; height: 90px;
            display: flex; align-items: center; justify-content: space-between;
            padding: 0 6%; z-index: 1000;
            background: rgba(253, 252, 249, 0.8);
            backdrop-filter: blur(20px);
            border-bottom: 1px solid var(--p-border);
        }
        .logo-container { display: flex; align-items: center; gap: 15px; text-decoration: none; }
        .logo-mark {
            width: 48px; height: 48px; background: var(--p-navy);
            border-radius: 14px; display: flex; align-items: center; justify-content: center;
            font-family: 'Playfair Display', serif; font-weight: 700; color: var(--p-teal);
            font-size: 1.4rem; position: relative;
        }
        .logo-mark::after {
            content: ''; position: absolute; width: 6px; height: 6px;
            background: var(--p-teal); border-radius: 50%; bottom: 8px; right: 8px;
        }
        .logo-text {
            font-family: 'Playfair Display', serif; font-size: 1.2rem;
            font-weight: 700; color: var(--p-navy); letter-spacing: -0.5px;
        }

        .nav-links { display: flex; gap: 45px; list-style: none; }
        .nav-links a {
            text-decoration: none; color: var(--p-navy);
            font-size: 0.7rem; font-weight: 700; letter-spacing: 2px;
            opacity: 0.5; transition: var(--transition);
        }
        .nav-links a:hover { opacity: 1; color: var(--p-blue); }

        .upload-trigger {
            padding: 16px 32px; border-radius: 100px; background: var(--p-teal);
            color: var(--p-navy); font-weight: 700; font-size: 0.8rem;
            border: none; cursor: pointer; transition: var(--transition);
        }

        /* ─── HERO SECTION ─── */
        .hero {
            height: 100vh; display: flex; align-items: center;
            padding: 0 10%; gap: 60px;
        }
        .hero-content { flex: 1.3; }
        .hero-label {
            font-family: 'Space Mono'; font-size: 0.7rem; color: var(--p-blue);
            letter-spacing: 5px; font-weight: 700; margin-bottom: 25px; display: block;
        }
        .hero-name {
            font-family: 'Playfair Display', serif; font-size: clamp(3rem, 7vw, 6rem);
            line-height: 1; margin-bottom: 35px; font-weight: 700;
        }
        .hero-desc {
            font-size: 1.1rem; max-width: 550px; color: #64748B;
            margin-bottom: 50px; font-weight: 300;
        }

        .profile-container {
            flex: 0.7; position: relative;
            cursor: pointer; border-radius: 50px; overflow: hidden;
            box-shadow: var(--p-shadow); border: 1px solid var(--p-border);
            aspect-ratio: 0.85 / 1;
        }
        .profile-container img { width: 100%; height: 100%; object-fit: cover; transition: 0.8s ease; }
        .profile-container:hover img { transform: scale(1.05); }
        .profile-overlay {
            position: absolute; inset: 0; background: rgba(15, 23, 42, 0.4);
            display: flex; flex-direction: column; align-items: center; justify-content: center;
            opacity: 0; transition: var(--transition); color: #fff;
        }

        /* ─── CAREER SECTION (NEW) ─── */
        .career-section { background: rgba(15, 23, 42, 0.02); padding: 140px 10%; }
        .career-timeline {
            position: relative; max-width: 1000px; margin: 60px auto 0;
            padding-left: 50px; border-left: 1px solid var(--p-border);
        }
        .career-item { position: relative; margin-bottom: 60px; }
        .career-item:last-child { margin-bottom: 0; }
        .career-dot {
            position: absolute; left: -56px; top: 0;
            width: 12px; height: 12px; border-radius: 50%;
            background: var(--p-blue); box-shadow: 0 0 0 10px var(--p-warm);
        }
        .career-date {
            font-family: 'Space Mono'; font-size: 0.8rem; color: var(--p-blue);
            font-weight: 700; margin-bottom: 10px; display: block;
        }
        .career-title { font-size: 1.5rem; font-weight: 700; margin-bottom: 5px; }
        .career-company { font-size: 0.95rem; color: #64748B; font-weight: 400; }

        /* ─── SHOWCASE ─── */
        section { padding: 140px 10%; }
        .section-header { 
            display: flex; justify-content: space-between; align-items: flex-end;
            margin-bottom: 70px;
        }
        .section-header h2 { font-family: 'Playfair Display'; font-size: 3rem; }

        .works-grid {
            display: grid; grid-template-columns: repeat(auto-fill, minmax(420px, 1fr));
            gap: 40px; min-height: 200px;
        }
        .work-card {
            background: #fff; border-radius: 40px; overflow: hidden;
            border: 1px solid var(--p-border); transition: var(--transition);
        }
        .work-card img { width: 100%; height: 320px; object-fit: cover; }
        .work-info { padding: 35px; }
        .work-tag { color: var(--p-blue); font-family: 'Space Mono'; font-size: 0.6rem; font-weight: 700; margin-bottom: 15px; display: block; }
        .work-title { font-size: 1.4rem; font-weight: 700; margin-bottom: 12px; }
        .work-desc { font-size: 0.95rem; color: #64748B; font-weight: 300; }

        /* ─── UPLOAD MODAL ─── */
        #uploadModal {
            position: fixed; inset: 0; background: rgba(15, 23, 42, 0.9);
            backdrop-filter: blur(10px); z-index: 2000;
            display: none; align-items: center; justify-content: center;
        }
        .modal-content {
            background: var(--p-warm); width: 90%; max-width: 500px;
            padding: 50px; border-radius: 40px; position: relative;
        }
        .modal-content h3 { font-family: 'Playfair Display'; font-size: 2rem; margin-bottom: 30px; }
        .input-group { margin-bottom: 20px; }
        .input-group label { display: block; font-size: 0.7rem; font-weight: 700; margin-bottom: 8px; opacity: 0.6; }
        .input-group input, .input-group textarea {
            width: 100%; padding: 15px; border-radius: 12px; border: 1px solid var(--p-border);
            background: #fff; font-family: inherit; font-size: 0.9rem;
        }
        .modal-btns { display: flex; gap: 15px; margin-top: 30px; }
        .btn-submit { flex: 1; padding: 15px; border-radius: 12px; border: none; background: var(--p-blue); color: #fff; font-weight: 700; cursor: pointer; }
        .btn-cancel { padding: 15px 25px; border-radius: 12px; border: 1px solid var(--p-border); background: none; cursor: pointer; }

        footer { text-align: center; padding: 120px 10%; border-top: 1px solid var(--p-border); }
        .footer-logo-mark { margin: 0 auto 30px; }

        @media (max-width: 1024px) {
            .hero { flex-direction: column; text-align: center; height: auto; padding-top: 150px; }
            .career-timeline { padding-left: 30px; }
            .works-grid { grid-template-columns: 1fr; }
            nav { padding: 0 4%; }
            .nav-links { display: none; }
        }
    </style>
</head>
<body>

    <nav>
        <a href="#home" class="logo-container">
            <div class="logo-mark">JU</div>
            <div class="logo-text">KIM HYEON JU</div>
        </a>
        <ul class="nav-links">
            <li><a href="#career">CAREER</a></li>
            <li><a href="#showcase">SHOWCASE</a></li>
            <li><a href="#home">ABOUT</a></li>
        </ul>
        <button class="upload-trigger" onclick="openModal()">+ UPLOAD CASE</button>
    </nav>

    <header class="hero" id="home">
        <div class="hero-content" data-aos="fade-up">
            <span class="hero-label">여성인력개발센터 재능기부 강사 지원</span>
            <h1 class="hero-name">AI Specialist Portfolio</h1>
            <p class="hero-desc">지란지교 10년의 테크 인사이트와 따뜻한 공감을 결합하여, <br>시니어분들의 삶 속에 스마트한 인공지능의 가치를 전달합니다.</p>
            <div style="display: flex; gap: 20px; justify-content: inherit;">
                <label for="profile-input" class="upload-trigger" style="background: var(--p-navy); color: #fff;">Change Profile</label>
                <input type="file" id="profile-input" hidden accept="image/*">
            </div>
        </div>
        
        <div class="profile-container" data-aos="zoom-in" data-aos-delay="200" onclick="document.getElementById('profile-input').click()">
            <img src="https://images.unsplash.com/photo-1573496359142-b8d87734a5a2?auto=format&fit=crop&q=80&w=800" id="main-img" alt="KIM HYEON JU">
            <div class="profile-overlay">
                <svg width="30" height="30" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M23 19a2 2 0 0 1-2 2H3a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h4l2-3h6l2 3h4a2 2 0 0 1 2 2z"/><circle cx="12" cy="13" r="4"/></svg>
                <span style="margin-top: 10px; font-weight: 700;">Update Photo</span>
            </div>
        </div>
    </header>

    <!-- CAREER SECTION (ADDED) -->
    <section id="career" class="career-section">
        <div class="container" data-aos="fade-up">
            <div style="text-align: center; margin-bottom: 80px;">
                <span style="font-family: 'Space Mono'; font-size: 0.7rem; color: var(--p-blue); letter-spacing: 5px; font-weight: 700;">MY HISTORY</span>
                <h2 style="font-family: 'Playfair Display'; font-size: 3.5rem; margin-top: 15px;">Experience</h2>
            </div>
            
            <div class="career-timeline">
                <div class="career-item" data-aos="fade-up">
                    <div class="career-dot"></div>
                    <span class="career-date">2020.04 ~ 현재</span>
                    <h3 class="career-title">지란지교데이터 융합사업부</h3>
                    <p class="career-company">기업탐방 다수 진행 및 융합 사업 기획</p>
                </div>
                <div class="career-item" data-aos="fade-up" data-aos-delay="100">
                    <div class="career-dot"></div>
                    <span class="career-date">2016.04 ~ 2020.03</span>
                    <h3 class="career-title">지란지교소프트 기획마케팅팀</h3>
                    <p class="career-company">솔루션 마케팅 기획 및 팀 운영 소속 강점 발휘</p>
                </div>
                <div class="career-item" data-aos="fade-up" data-aos-delay="200">
                    <div class="career-dot"></div>
                    <span class="career-date">2015.01 ~ 2016.04</span>
                    <h3 class="career-title">어반디지털마케팅 공공기관팀</h3>
                    <p class="career-company">공공기관 프로젝트 디지털 마케팅 수행</p>
                </div>
                <div class="career-item" data-aos="fade-up" data-aos-delay="300">
                    <div class="career-dot"></div>
                    <span class="career-date">2012.09 ~ 2013.10</span>
                    <h3 class="career-title">더문에이앤디 SNS 마케팅</h3>
                    <p class="career-company">SNS 플랫폼 마케팅 실무 및 콘텐츠 운영</p>
                </div>
            </div>
        </div>
    </section>

    <!-- SHOWCASE SECTION -->
    <section id="showcase">
        <div class="section-header" data-aos="fade-up">
            <div>
                <h2 style="margin-bottom: 10px;">Portfolio Showcase</h2>
                <p style="color: #64748B; font-weight: 300;">인공지능 교육 실습을 통해 탄생한 결과물들을 업로드하세요.</p>
            </div>
        </div>
        <div class="works-grid" id="gallery"></div>
    </section>

    <!-- MODAL FOR UPLOAD -->
    <div id="uploadModal">
        <div class="modal-content">
            <h3>Update Showcase</h3>
            <div class="input-group">
                <label>CASE TITLE</label>
                <input type="text" id="caseTitle" placeholder="작업물 제목을 입력하세요">
            </div>
            <div class="input-group">
                <label>DESCRIPTION</label>
                <textarea id="caseDesc" rows="4" placeholder="작업물에 대한 설명을 입력하세요"></textarea>
            </div>
            <div class="input-group">
                <label>WORK IMAGE</label>
                <input type="file" id="caseImage" accept="image/*">
            </div>
            <div class="modal-btns">
                <button class="btn-cancel" onclick="closeModal()">Cancel</button>
                <button class="btn-submit" onclick="submitCase()">Publish Now</button>
            </div>
        </div>
    </div>

    <footer>
        <div class="logo-mark footer-logo-mark">JU</div>
        <div style="font-family: 'Playfair Display'; font-size: 1.5rem; margin-bottom: 20px;">KIM HYEON JU</div>
        <p style="color: #64748B; font-weight: 300; margin-bottom: 40px;">010-4222-9899 | hangjoo_ya@naver.com</p>
        <p style="font-size: 0.7rem; opacity: 0.3; letter-spacing: 2px;">&copy; 2026 JU BRANDING. ALL RIGHTS RESERVED.</p>
    </footer>

    <script src="https://unpkg.com/aos@next/dist/aos.js"></script>
    <script>
        AOS.init({ duration: 1200 });

        const profileInput = document.getElementById('profile-input');
        profileInput.addEventListener('change', function(e) {
            const file = e.target.files[0];
            if (file) {
                const reader = new FileReader();
                reader.onload = function(event) {
                    document.getElementById('main-img').src = event.target.result;
                };
                reader.readAsDataURL(file);
            }
        });

        const modal = document.getElementById('uploadModal');
        function openModal() { modal.style.display = 'flex'; }
        function closeModal() { modal.style.display = 'none'; }

        function submitCase() {
            const title = document.getElementById('caseTitle').value;
            const desc = document.getElementById('caseDesc').value;
            const fileInput = document.getElementById('caseImage');
            const gallery = document.getElementById('gallery');

            if (!title || !desc || !fileInput.files[0]) {
                alert('모든 필드를 채워주세요.');
                return;
            }

            const reader = new FileReader();
            reader.onload = function(e) {
                const newCard = document.createElement('div');
                newCard.className = 'work-card';
                newCard.setAttribute('data-aos', 'fade-up');
                newCard.innerHTML = `
                    <img src="${e.target.result}" alt="Work">
                    <div class="work-info">
                        <span class="work-tag">NEW CASE STUDY</span>
                        <h4 class="work-title">${title}</h4>
                        <p class="work-desc">${desc}</p>
                    </div>
                `;
                gallery.prepend(newCard);
                closeModal();
                document.getElementById('caseTitle').value = '';
                document.getElementById('caseDesc').value = '';
                document.getElementById('caseImage').value = '';
                AOS.refresh();
            };
            reader.readAsDataURL(fileInput.files[0]);
        }
    </script>
</body>
</html>
