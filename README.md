[index.html](https://github.com/user-attachments/files/36384488/index.html)
<!DOCTYPE html>
<html lang="ja">
    <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>HOME｜BARBER ROCKET</title>
        <link rel="stylesheet" href="style.css">
    </head>
    <body class="home-page">
        <div class="site">
            <header>
                <h1>
                    <a href="index.html">
                        <img src="images/logo.jpg" class="site-logo" alt="BARBER ROCKET">
                    </a>
                </h1>
                <nav>
                    <a href="index.html" aria-current="page">HOME</a>
                    <a href="index2.html">SHOP GUIDE</a>
                    <a href="index3.html">GOODS</a>
                </nav>
            </header>
            <main>
                <section class="hero">
                    <img class="hero-image" 
                    src="images/main.jpg" alt="外観">
                    <p>横浜・十日市場の理容室</p>
                </section>
                <section class="dark">
                    <h2>1. ABOUT US</h2>
                    <p class="subtitle">理容ロケットについて</p>
                    <div class="slideshow" role="group" aria-label="店舗写真スライド">
                        <input class="slide-choice" type="radio" 
                        name="photo" id="photo1" aria-label="写真1" checked>
                        <input class="slide-choice" type="radio" name="photo" id="photo2" aria-label="写真2">
                        <input class="slide-choice" type="radio" name="photo" id="photo3" aria-label="写真3">
                        <input class="slide-choice" type="radio" name="photo" id="photo4" aria-label="写真4">
                        <input class="slide-choice" type="radio" name="photo" id="photoAuto" aria-label="自動再生">
                        <div class="slide-window">
                            <div class="slide-track">
                                <img class="hero-image" src="images/IMG_7008.png" alt="カウンター">
                                <img class="hero-image" src="images/about.jpg" alt="漫画やグッズが並ぶ店内">
                                <img class="hero-image" src="images/interior.jpeg" alt="店内のバイク">
                                <img class="hero-image" src="images/candy.jpg" alt="駄菓子のコーナー">
                            </div>
                        </div>
                        <div class="slide-controls controls1">
                            <label class="slide-arrow prev" for="photo4" aria-label="前の写真">‹</label>
                            <label class="slide-arrow next" for="photo2" aria-label="次の写真">›</label>
                        </div>
                        <div class="slide-controls controls2">
                            <label class="slide-arrow prev" for="photo1" aria-label="前の写真">‹</label>
                            <label class="slide-arrow next" for="photo3" aria-label="次の写真">›</label>
                        </div>
                        <div class="slide-controls controls3">
                            <label class="slide-arrow prev" for="photo2" aria-label="前の写真">‹</label>
                            <label class="slide-arrow next" for="photo4" aria-label="次の写真">›</label>
                        </div>
                        <div class="slide-controls controls4">
                            <label class="slide-arrow prev" for="photo3" aria-label="前の写真">‹</label>
                            <label class="slide-arrow next" for="photo1" aria-label="次の写真">›</label>
                        </div>
                        <div class="slide-dots">
                            <label for="photo1" title="写真1">
                                <span class="visually-hidden">写真1</span>
                            </label>
                            <label for="photo2" title="写真2">
                                <span class="visually-hidden">写真2</span>
                            </label>
                            <label for="photo3" title="写真3">
                                <span class="visually-hidden">写真3</span>
                            </label>
                            <label for="photo4" title="写真4">
                                <span class="visually-hidden">写真4</span>
                            </label>
                        </div>
                        <div class="slide-playback">
                            <label class="slide-play" for="photoAuto">▶</label>
                            <label class="slide-stop" for="photo1">■</label>
                        </div>
                    </div>
                    <h3>好きが詰まった、街の床屋。</h3>
                    <p>2008年4月、横浜・十日市場にオープン。バイクや漫画、オリジナルグッズなど、遊び心の詰まった空間が魅力。</p>
                </section>
                <section class="light">
                    <h2>2. STAFF</h2>
                    <p class="subtitle">スタッフ紹介</p>
                    <div class="staff-gallery">
                        <div class="staff-card">
                            <img src="images/staff1.jpeg" alt="廣瀬">
                            <p class="staff-role">OWNER</p>
                            <h3>廣瀬</h3>
                        </div>
                        <div class="staff-card">
                            <img src="images/staff2.jpeg" alt="町田">
                            <p class="staff-role">OWNER</p>
                            <h3>町田</h3>
                        </div>
                        <div class="staff-card">
                            <img src="images/staff3.jpeg" alt="柏田">
                            <p class="staff-role">STAFF</p>
                            <h3>柏田</h3>
                        </div>
                        <div class="staff-card">
                            <img src="images/staff4.png" alt="早乙女">
                            <p class="staff-role">OWNER</p>
                            <h3>早乙女</h3>
                        </div>
                        <div class="staff-card">
                            <img src="images/staff5.jpeg" alt="小谷野">
                            <p class="staff-role">OWNER</p>
                            <h3>小谷野</h3>
                        </div>
                        <div class="staff-card">
                            <img src="images/staff6.jpeg" alt="ねむ">
                            <p class="staff-role">OWNER</p>
                            <h3>ねむ</h3>
                        </div>
                        <div class="staff-card">
                            <img src="images/staff7.jpeg" alt="健太郎">
                            <p class="staff-role">OWNER</p>
                            <h3>けんたろう</h3>
                        </div>
                    </div>
                </section>
                <section class="dark">
                    <h2>3. ORIGINAL GOODS</h2>
                    <p class="subtitle">ロケットオリジナルグッズ</p>
                    <h3 class="center">ロケットの遊び心を、日常にも。</h3>
                    <p class="center">キャップやTシャツなど、オリジナルロゴをあしらったアイテムをご紹介。</p>
                    <div class="gallery">
                        <a href="index3.html">
                            <img src="images/cap.jpg" alt="キャップを見る">
                            <span>CAP</span>
                        </a>
                        <a href="index3.html">
                            <img src="images/IMG_7010.png" alt="Tシャツを見る">
                            <span>T-SHIRT</span>
                        </a>
                        <a href="index3.html">
                            <img src="images/sticker.jpg" alt="ステッカーを見る">
                            <span>STICKER</span>
                        </a>
                    </div>
                    <p class="center">
                        <a class="btn" href="index3.html">グッズ一覧を見る →</a>
                    </p>
                </section>
            </main>
            <footer class="site-footer">
                <p>BARBER ROCKET ｜ 理容ロケット</p>
                <p>横浜・十日市場　｜　完全予約制</p>
                <p>© BARBER ROCKET</p>
            </footer>
        </div>
    </body>
</html>
[index2.html](https://github.com/user-attachments/files/36384506/index2.html)
[index3.html](https://github.com/user-attachments/files/36384507/index3.html)[style.css](https://github.com/user-attachments/files/36384508/style.css)
