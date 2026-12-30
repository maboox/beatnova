# BeatNova · بیت‌نوا

**▶️ Play / بازی کن: https://maboox.github.io/beatnova/**

<p align="center">
  <img src="docs/beatnova-1.jpg" alt="beatnova-1" width="260">
  <img src="docs/beatnova-2.jpg" alt="beatnova-2" width="260">
</p>


A Beatstar-style rhythm game that runs entirely on GitHub Pages: solo, 2 players on one device, and serverless online multiplayer (WebRTC, up to 8 players). Bilingual: فارسی / English.

بازی ریتمیک به سبک Beatstar که کاملاً روی GitHub Pages اجرا می‌شود: تک‌نفره، دونفره روی یک دستگاه، و چندنفره‌ی آنلاین بدون سرور (WebRTC، تا ۸ نفر). دوزبانه: فارسی / انگلیسی.

---

## فارسی

### راه‌اندازی روی GitHub Pages
1. یک مخزن جدید بساز و همه‌ی فایل‌های این پوشه را push کن (شامل `lib/` و `.nojekyll`).
2. در مخزن: **Settings → Pages → Deploy from a branch → main / root**.
3. چند دقیقه بعد بازی روی `https://USERNAME.github.io/REPO/` بالا است.

### تست روی سیستم (با یوتیوب)
- **ویندوز:** روی `start-windows.bat` دوبار کلیک کن. بدون نصب چیزی یک سرور محلی روی `http://localhost:8000` بالا می‌آید و مرورگر باز می‌شود. یوتیوب این‌طوری کار می‌کند.
- **مک/لینوکس:** `start-mac-linux.command` را اجرا کن (پایتون ۳ لازم است).
- `beatnova-standalone.html` را مستقیم هم می‌شود باز کرد (دمو، موسیقی من، چندنفره)، ولی یوتیوب از `file://` پخش نمی‌شود (خطای 153).

### کالیبره کردن
تنظیمات ← «کالیبره کردن تأخیر صدا»: با هدفونی که بازی می‌کنی روی هر کلیک بزن؛ تأخیر اندازه‌گیری و ذخیره می‌شود. بعد با توپ و خط، با چشم هم دقیقش کن.

### حالت‌های آهنگ
- **دمو:** آهنگ سینتی که همان لحظه ساخته می‌شود؛ هر کاشی یک نت واقعی است.
- **یوتیوب + «گوش دادن و همگام‌سازی» (جدید):** روی کامپیوتر (کروم/اج) دکمه‌ی 🎧 را بزن، همین تب را با تیک «Share tab audio» به اشتراک بگذار؛ بازی یک بار آهنگ را می‌شنود و با همان تحلیل «موسیقی من» کاشی‌ها را روی ضرب‌ها و ضربه‌های واقعی می‌گذارد (نتیجه در مرورگر ذخیره می‌شود و در اتاق آنلاین برای همه فرستاده می‌شود).
- **یوتیوب:** آهنگ از پخش‌کننده‌ی رسمی یوتیوب پخش می‌شود و قبل از شروع ۴۵ ثانیه‌ی اول بافر می‌شود. مرورگر اجازه‌ی خواندن صدای یوتیوب را نمی‌دهد، پس نقشه از روی **BPM + آفست اولین ضرب** ساخته می‌شود («گرفتن تمپو» و «صدای مترونوم» برای تنظیم دقیق). آهنگ‌ها در «آهنگ‌های من» ذخیره می‌شوند و با «لینک اشتراک» قابل ارسال‌اند.
- **موسیقی من:** فایل صوتی روی خود دستگاه تحلیل می‌شود: جداسازی ضربه‌ها از ملودی (HPSS)، منحنی ضربه به روش SuperFlux، تمپو با autocorrelation، ردیاب ضرب با برنامه‌ریزی پویا (روش Ellis)، تشخیص ضرب اول میزان از باند بم. کاشی‌ها فقط روی ضرب‌ها و ضربه‌های واقعی می‌نشینند و جهت حرکتشان از ملودی پیروی می‌کند. اگر حس کردی کمی زود/دیر است، «تنظیم دقیق» و «پیش‌نمایش با صدای ضرب» را داری.

### باخت
سه حالت در تنظیمات: نوار جان (پیش‌فرض؛ هر Miss کمش می‌کند و Perfect پرش می‌کند)، کلاسیک ۳ جان، و بدون باخت برای تمرین. با باختن، آهنگ آهسته و خاموش می‌شود و صفحه‌ی «باختی» با درصد پیشرفت می‌آید.

### چندنفره بدون سرور
از Trystero استفاده می‌کند: بازیکن‌ها از طریق رله‌های عمومی Nostr همدیگر را پیدا می‌کنند و بعد مستقیم با WebRTC وصل می‌شوند. میزبان آهنگ را انتخاب می‌کند، همه بافر می‌کنند، ساعت‌ها همگام می‌شوند و بازی هم‌زمان شروع می‌شود. امتیاز زنده و رتبه‌بندی پایانی دارد. برای تست روی یک سیستم، دومی را در پنجره‌ی Incognito باز کن.
نکته: در شبکه‌هایی که WebSocket یا WebRTC را فیلتر می‌کنند (یا NAT سخت‌گیر دارند) اتصال ممکن است برقرار نشود؛ این محدودیت هر راه‌حل بدون سرور است.

### کنترل‌ها
- لمس/ماوس: ضربه، نگه داشتن کاشی بلند، کشیدن در جهت فلش.
- کیبورد: `D F J` (و `K` در ۴ خط) یا جهت‌نماها. دونفره: `A S D (F)` و `J K L (;)`. `Esc` توقف.
- تنظیمات: سرعت نت، تأخیر صدا، بلندی، صدای ضربه، افکت کم.

### قوانین یوتیوب
قوانین YouTube API می‌گوید پخش‌کننده باید دیده شود (حداقل ۲۰۰×۲۰۰) و چیزی رویش نباشد. پیش‌فرض بازی پخش‌کننده را کنار زمین بازی نشان می‌دهد؛ گزینه‌ی پنهان کردن در تنظیمات هست ولی با آن از این قوانین خارج می‌شوی.

---

## English

### Deploy to GitHub Pages
1. Push everything in this folder (including `lib/` and `.nojekyll`) to a new repo.
2. **Settings → Pages → Deploy from a branch → main / root**.
3. Play at `https://USERNAME.github.io/REPO/`.

### Local test (YouTube included)
- **Windows:** double-click `start-windows.bat` — a zero-install PowerShell server opens `http://localhost:8000`.
- **macOS/Linux:** run `start-mac-linux.command` (needs Python 3).
- `beatnova-standalone.html` also opens directly (Demo, My music, multiplayer), but YouTube refuses `file://` pages (error 153).

### Calibration
Settings → Calibrate audio delay: tap on 24 clicks with your usual headphones; the median delay is saved and applied to every song, then fine-tune by eye with the bouncing ball.

### Song sources
- **Demo** — procedurally composed synth track; every tile is a real note.
- **YouTube + Listen & sync (new)** — on desktop Chrome/Edge press 🎧, share this tab with “Share tab audio”; BeatNova hears the song once and charts it with the same on-device analysis as My music (real beats, kicks and melody). Saved in the browser and sent to everyone in an online room.
- **YouTube** — official IFrame player, first 45 s buffered before start. Browsers can't read YouTube audio, so charts come from **BPM + first-beat offset** (Tap tempo + Click track help you dial it in). Saved to *My songs*; *Share link* sends the exact chart.
- **My music** — on-device analysis: mel-spectral onset envelope, autocorrelation tempo, harmonic/percussive separation (median-filter HPSS), SuperFlux-style onsets, Ellis dynamic-programming beat tracker, low-band downbeat detection, off-grid strong hits for syncopation, holds that follow sustained harmonic notes. Tiles land only on tracked beats and real hits, lanes follow the melody contour. Fine-sync nudge and a beat-click preview included.

### Failing
Settings → Fail mode: Health bar (default), Classic 3 lives, or No fail. When you fail, the music winds down and a Song Failed screen shows how far you got.

### Serverless multiplayer
Trystero (bundled in `lib/`): peers meet via public Nostr relays, then connect directly over WebRTC. Host picks the song, everyone buffers, clocks sync with ping/pong, synchronized start, live scoreboard and final ranking. Test on one machine with a second Incognito window. Restrictive networks/NATs can block P2P — a limit of any serverless design.

### Gameplay
Beatstar-style look: frosted-glass 3D highway, dark glossy tiles, PERFECT plate, score disc with health ring and streak arc, song-themed colours and light beams, shards, rings, confetti on streak level-ups, audio-reactive edge equalisers. 3 or 4 lanes · tap / hold / directional swipe · Perfect+ (±35 ms), Perfect (±70 ms, 80%), Great (±120 ms, 40%, drops multiplier) · streak multiplier capped x2/x3/x4/x5 by difficulty · 5 stars · best scores saved locally.

### YouTube policy
YouTube's API rules require a visible player (≥200×200, nothing over it). BeatNova shows it beside the playfield by default; *Hide the YouTube player* exists in Settings but takes you outside those rules.

MIT License.
