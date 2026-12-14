# Smart Street Reports | بلاغات الشارع الذكية

**English** | [العربية](#العربية)

## English

An AI platform for reporting street problems. A citizen takes a **photo** of the problem, the app reads the **location**, and an AI model classifies the problem automatically so it can be sent to the right team.

### Problem types

| Label | Description |
|---|---|
| `pothole` | Holes and cracks in the road |
| `broken_light` | Street lights that are broken or not working |
| `garbage` | Garbage, litter and overflowing bins |
| `road_obstacle` | Objects blocking the road (rocks, fallen trees, debris) |
| `accident` | Traffic accidents |

### Features

- 📷 **Photo upload** – report a problem with a single picture.
- 📍 **Location** – attach GPS coordinates to every report.
- 🤖 **AI classification** – zero-shot classification with [CLIP](https://huggingface.co/openai/clip-vit-base-patch32), no training data needed to start.
- 📊 **Confidence score** – the model shows how sure it is about each type.
- 🗺️ **(Planned)** map of reports, fine-tuned model, and a dashboard for the municipality.

### Project structure

```
smart-street-reports/
├── notebooks/   # Experiments (Jupyter notebooks)
│   └── 01_clip_test.ipynb
├── app/         # The application (web/API) – coming soon
├── models/      # Saved / fine-tuned models
├── data/        # Images and datasets
├── requirements.txt
└── README.md
```

### Getting started

```bash
pip install -r requirements.txt
jupyter notebook notebooks/01_clip_test.ipynb
```

---

<div dir="rtl">

## العربية

منصة ذكاء اصطناعي للإبلاغ عن مشاكل الشوارع. يلتقط المواطن **صورة** للمشكلة، ويأخذ التطبيق **الموقع**، ثم يقوم نموذج ذكاء اصطناعي بتصنيف المشكلة تلقائياً لإرسالها إلى الجهة المختصة.

### أنواع المشاكل

| التصنيف | الوصف |
|---|---|
| `pothole` | حفر وتشققات في الطريق |
| `broken_light` | أعمدة إنارة مكسورة أو لا تعمل |
| `garbage` | نفايات وحاويات ممتلئة |
| `road_obstacle` | عوائق في الطريق (حجارة، أشجار ساقطة، مخلفات) |
| `accident` | حوادث مرورية |

### المميزات

- 📷 **رفع صورة** – الإبلاغ عن المشكلة بصورة واحدة فقط.
- 📍 **الموقع** – إرفاق إحداثيات GPS مع كل بلاغ.
- 🤖 **تصنيف بالذكاء الاصطناعي** – تصنيف بدون تدريب مسبق (Zero-shot) باستخدام نموذج CLIP.
- 📊 **نسبة الثقة** – يعرض النموذج مدى تأكده من كل نوع.
- 🗺️ **(قادم)** خريطة للبلاغات، نموذج مُدرَّب على بياناتنا، ولوحة تحكم للبلدية.

### هيكل المشروع

- `notebooks/` – التجارب (دفاتر Jupyter)
- `app/` – التطبيق (قريباً)
- `models/` – النماذج المحفوظة
- `data/` – الصور والبيانات

### طريقة التشغيل

</div>

```bash
pip install -r requirements.txt
jupyter notebook notebooks/01_clip_test.ipynb
```
