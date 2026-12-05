# lnsta-tunnel — رجیستری رسمی سرورهای تونل InstaDown

اپ اندروید **InstaDown** (ربات @lnstaDownbot) برای دانلود اینستاگرام/پینترست **بدون فیلترشکن**،
دانلود را به «سرور تونل» می‌سپارد: سرور با اینترنت داده‌مرکزی رسانه را می‌گیرد و بایت‌ها را
مستقیم به اپ استریم می‌کند. کاربر هیچ‌وقت اینستاگرام یا تلگرام را باز نمی‌کند و سرعت دانلود
به اینترنتِ فیلترشده‌ی کاربر گره نخورده است.

## رجیستری

`registry/endpoints.json` = لیست رسمی سرورهای فعال. اپ اندروید این فایل را از ۴ آینه می‌خواند:

1. `https://h095157497.github.io/lnsta-tunnel/registry/endpoints.json` (GitHub Pages)
2. `https://cdn.jsdelivr.net/gh/h095157497/h095157497.github.io@main/lnsta-tunnel/registry/endpoints.json`
3. `https://cdn.statically.io/gh/h095157497/h095157497.github.io/main/lnsta-tunnel/registry/endpoints.json`
4. `https://raw.githubusercontent.com/h095157497/h095157497.github.io/main/lnsta-tunnel/registry/endpoints.json`

و هر ۶ ساعت تازه می‌کند. یعنی اگر روزی یک دامنه فیلتر یا قطع شود، با ثبت سرور جدید در همین
فایل، **همه‌ی نسخه‌های نصب‌شده‌ی اپ بدون آپدیت** به‌صورت خودکار وصل می‌شوند.
اپ همه‌ی سرورها را موازی پروب می‌کند (TLS + `/health`) و سریع‌ترین سالم را برمی‌دارد؛
اگر resolve روی سرور فعال خطا بخورد تا دو سرور دیگر هم امتحان می‌شوند (failover).

## افزودن سرور دوم (برای مقیاس — با ورود کاربران زیاد توصیه‌ می‌شود)

هر سرور Cloudflare Worker رایگان سقف ~۱۰۰هزار درخواست/روز مستقل دارد؛ چند سرور = چند سقف:

1. `dash.cloudflare.com` → Workers & Pages → Create Worker
2. محتوای `worker/worker.js` (بستهٔ تحویلی/ایمیل‌شده) را کامل paste کن → Deploy
3. آدرس `https://<worker-name>.<account>.workers.dev` را به `registry/endpoints.json` اضافه کن
   (PR بزن، یا آدرس را به دستیار بگو تا رجیستری را به‌روز کند)

## اجرا با Node (روی هر هاست)

```
node server/tunnel-server.mjs    # پورت 3000 روی 0.0.0.0
```

همان منطقِ تست‌شده‌ی worker.js با آداپتور Node استاندارد — بدون هیچ وابستگی npm.

## تست انتها-به-انتها

```
TUNNEL_BASE=https://<server> bash scripts/tunnel_test.sh
```

۱۳ تست: لندینگ، health، resolve ریل/پست/پین/لینک‌کوتاه، استریم Range (206 + mp4 + magic)،
کلید اشتباه (401)، SSRF (403).

## امنیت

- همه‌ی مسیرها با کلید مشترک `X-Relay-Key` محافظت می‌شوند (همان کلید داخل اپ)؛
- `/file` فقط هاست‌های CDN رسمی (cdninstagram/fbcdn/pinimg/pinterest) را می‌پذیرد — ضد SSRF؛
- فقط HTTPS؛ هیچ داده یا لاگ کاربر ذخیره نمی‌شود؛ resolve فقط ۹۰ ثانیه کش می‌شود.
