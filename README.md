<div dir="rtl">

# تحلیل احساس نظرات فارسی اسنپ‌فود

*SnappFood Persian Sentiment Analysis*

**دانشجو:** امین نوری (Amin Nouri)  
**استاد:** جناب دکتر مهدی باقری‌زاده (Dr. Mehdi Bagherizadeh)  
**درس:** یادگیری ماشین

## پروژه چیست؟

مدل، متن نظر کاربر را می‌خواند و تشخیص می‌دهد راضی (HAPPY) است یا ناراضی (SAD). سؤال اصلی: **اگر فقط درصد کمی از نظرها برچسب داشته باشند، چقدر می‌توان به مدلِ آموزش‌دیده با همه‌ی برچسب‌ها نزدیک شد؟**

پروژه بر اساس فصل‌های ۱ تا ۱۰ کتاب *Hands-On Machine Learning with Scikit-Learn* انجام شده است.

## داده

۷۰٬۰۰۰ نظر برچسب‌دار و متوازن؛ پس از حذف موارد تکراری و خالی ۶۹٬۷۰۱ نظر (۵۵٬۷۶۰ آموزش و ۱۳٬۹۴۱ آزمون).
منبع فایل: [parvvaresh/snappfood](https://github.com/parvvaresh/snappfood)

## مراحل کار

1. **نرمال‌سازی متن فارسی:** حروف عربی، اعداد، تکرار حروف و علائم.
2. **ویژگی‌سازی:** TF-IDF درون Pipeline.
3. **طبقه‌بندی:** رگرسیون لجستیک، SGD، SVM، درخت تصمیم، روش‌های جمعی و شبکه‌ی عصبی Keras.
4. **بدون نظارت و نیمه‌نظارتی:** K-Means، GMM، Self-Training و Label Spreading.
5. **تحلیل جنبه‌ها:** تشخیص موضوع شکایت (زمان ارسال، دما، طعم و …) با نظارت ضعیف.
6. **فرهنگ لغت احساس:** انتخاب کلمات مهم با L1.

## نتایج (روی مجموعه‌ی آزمون)

| مدل | Accuracy | F1 |
|---|---|---|
| مدل پایه | 0.500 | - |
| Stacking | 0.870 | 0.866 |
| Linear SVM (مدل نهایی ذخیره‌شده) | 0.866 | 0.860 |
| Keras MLP | 0.862 | 0.854 |

**یافته‌های اصلی**

- مدل‌های خطی روی TF-IDF برای این داده قوی و سریع‌اند.
- با ۱٪ برچسب (۵۵۷ نظر) به حدود ۹۵٪ کیفیت (F1) مدل کامل می‌رسیم. بیشتر این مقدار را خود مدل نظارت‌شده به دست می‌آورد (F1 = 0.806) و Self-Training فقط کمی آن را بهتر می‌کند (0.813).
- Label Spreading ضعیف‌تر از مبنا بود، چون شباهت متن‌ها در TF-IDF بیشتر بر اساس موضوع است تا احساس.

## نحوه‌ی اجرا

پیش‌نیاز: Python 3.10 یا بالاتر، Git و (برای دریافت داده) اینترنت. ابتدا ریپو را clone کنید (یا از GitHub با **Code ← Download ZIP** دانلود و از حالت فشرده خارج کنید) و در ترمینال وارد پوشه‌ی آن شوید.

Linux / macOS:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Windows (PowerShell):

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

**در VS Code:** افزونه‌های Python و Jupyter را نصب کنید، نوت‌بوک را باز کنید، از **Select Kernel** محیط `.venv` را انتخاب کنید و **Run All** بزنید.

**در مرورگر:**

```bash
jupyter notebook SnappFood_Sentiment_ML_Project.ipynb
```

سپس از منوی **Run** گزینه‌ی **Run All Cells** را بزنید.

اگر `tensorflow` روی نسخه‌ی Python شما نصب نشد، آن را از `requirements.txt` حذف کنید؛ نوت‌بوک برای MLP فصل ۱۰ از مدل جایگزین scikit-learn استفاده می‌کند (نتایج آن فرق خواهد داشت) و بخش Wide & Deep اجرا نمی‌شود. Python 3.11 یا 3.12 هم گزینه‌ی مناسبی است.

فایل اصلی: `SnappFood_Sentiment_ML_Project.ipynb`. با `FAST = True` اجرای کامل حدود ۱۰ تا ۲۰ دقیقه طول می‌کشد.

**دموی زنده (اختیاری):** در سلول آخرِ دمو مقدار `RUN_DEMO = True` را بگذارید.

</div>
