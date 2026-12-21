فال حافظ شب یلدا

فایل‌ها:
- index.html
- hafez_fortunes.csv
- pomegranate.png
- pomegranate_broken.png (realistic broken-open pomegranate artwork)

اجرا:
1) هر سه فایل را در یک پوشه نگه دارید.
2) در همان پوشه ترمینال باز کنید.
3) اجرا کنید: python -m http.server 8000
4) مرورگر: http://localhost:8000

برای افزودن فال، یک ردیف جدید با ستون‌های id,title,poem,tabir به CSV اضافه کنید.
این پروژه از CSV به صورت تصادفی فال می‌خواند. برای fetch فایل CSV باید از وب‌سرور محلی استفاده شود؛ باز کردن مستقیم index.html با file:// کافی نیست.
