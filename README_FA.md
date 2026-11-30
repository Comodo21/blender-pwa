# BLENDER PWA — GitHub Pages

این بسته برای انتشار نسخه HTML برنامه Blender 2.7.32 روی GitHub Pages آماده شده است.

## انتشار
1. در GitHub یک repository جدید بسازید (مثلاً `blender-pwa`).
2. فایل‌های همین پوشه را مستقیماً در ریشه repository آپلود کنید:
   - `index.html`
   - `manifest.webmanifest`
   - `sw.js`
   - `icon-192.png`
   - `icon-512.png`
3. وارد **Settings → Pages** شوید.
4. در بخش Build and deployment، گزینه **Deploy from a branch** را انتخاب کنید.
5. Branch را `main` و Folder را `/ (root)` انتخاب کنید و Save بزنید.
6. پس از انتشار، لینک GitHub Pages را با Safari در آیفون باز کنید.

## نصب روی iPhone
در Safari لینک منتشرشده را باز کنید → Share → **Add to Home Screen** → Add.

## نکات
- این نسخه از HTML اصلی 2.7.32 استفاده می‌کند و برای مسیر repository در GitHub Pages، مسیرهای PWA نسبی تنظیم شده‌اند.
- Service worker فایل‌های اصلی را cache می‌کند تا پس از اولین بارگذاری، پوسته برنامه در حالت آفلاین در دسترس باشد.
- داده‌های برنامه از طریق سازوکار ذخیره‌سازی خود برنامه نگهداری می‌شوند؛ قبل از نصب/به‌روزرسانی مهم، از داخل برنامه خروجی JSON تهیه کنید.
- GitHub Pages هاست استاتیک است؛ PHP یا بک‌اند سروری اجرا نمی‌کند.
- نصب و تست واقعی روی دستگاه iPhone در این محیط انجام نشده است.
