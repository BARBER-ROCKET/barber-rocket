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
[index3.html](https://github.com/user-attachments/files/36384507/index3.html)
[style.css](https://github.com/user-attachments/files/36384508/style.css)
<img width="544" height="677" alt="staff6" src="https://github.com/user-attachments/assets/216aa79c-b53c-419c-849f-13c2915713ba" />
<img width="750" height="920" alt="staff5" src="https://github.com/user-attachments/assets/aaf30289-a817-4df6-b5f1-d8d8810321c9" />
<img width="1086" height="1448" alt="staff4" src="https://github.com/user-attachments/assets/eb89b9e7-fb2f-40f7-a743-ad11fefe1387" />
<img width="1675" height="2201" alt="staff3" src="https://github.com/user-attachments/assets/d531aae8-624d-41cb-b728-b7924b5afd81" />
<img width="791" height="1175" alt="staff2" src="https://github.com/user-attachments/assets/2f5f2b84-bf6b-49ee-8b15-fb382446a51b" />
<img width="768" height="1094" alt="staff1" src="https://github.com/user-attachments/assets/2bd73746-5cb7-42b8-be75-f174d0f65f7c" />
<img width="664" height="533" alt="map" src="https://github.com/user-attachments/assets/103ea2cb-1eab-4c63-b966-d685519a2982" />
<img width="706" height="399" alt="main" src="https://github.com/user-attachments/assets/0038042f-2497-4d22-b9c7-b9c9163cc50e" />
<img width="828" height="441" alt="logo" src="https://github.com/user-attachments/assets/f995ef11-8d95-4e17-bdfc-771af8c3f983" />
<img width="804" height="603" alt="interior" src="https://github.com/user-attachments/assets/38191494-75d0-4784-846a-99d97159ade9" />
<img width="750" height="750" alt="IMG_7011" src="https://github.com/user-attachments/assets/0c46b1d3-c128-4f83-9bcc-9d5bc1b9a5d6" />
<img width="706" height="700" alt="sticker" src="https://github.com/user-attachments/assets/9327abb5-d32c-4695-9047-6d623034d25d" />
<img width="750" height="750" alt="IMG_7010" src="https://github.com/user-attachments/assets/06bdac5b-11f0-48fd-9b1e-4df38c41fbda" />
<img width="469" height="641" alt="hair6" src="https://github.com/user-attachments/assets/c516bc80-8a57-468a-b29b-33872e66947c" />
<img width="804" height="803" alt="hair4" src="https://github.com/user-attachments/assets/8047abd9-924d-4fc4-85d4-203f4730db7c" />
<img width="1206" height="1197" alt="hair3" src="https://github.com/user-attachments/assets/057c51a6-b587-486e-8ec1-f56469d2c167" />
<img width="1206" height="1181" alt="hair2" src="https://github.com/user-attachments/assets/b1e315b2-03ee-4ed1-85ba-dfe495433f26" />
<img width="1108" height="1477" alt="hair1" src="https://github.com/user-attachments/assets/1c9af45b-383f-43c4-ab29-2db838c3ab67" />
<img width="1773" height="1960" alt="coachjacket" src="https://github.com/user-attachments/assets/2689d8ad-c184-42df-bba9-5d5426f5fc7f" />
<img width="748" height="747" alt="hair5" src="https://github.com/user-attachments/assets/42c5f83e-4ba1-4820-9929-839d9726a129" />
<img width="706" height="706" alt="cap" src="https://github.com/user-attachments/assets/e571a365-eab1-4aef-aad7-8cea869a221d" />
<img width="706" height="1055" alt="candy" src="https://github.com/user-attachments/assets/e4e7655b-6386-44c3-9760-a2075dbb0dbd" />
<img width="706" height="529" alt="about" src="https://github.com/user-attachments/assets/792debb2-9c3f-4898-b0db-4266cb995992" />

