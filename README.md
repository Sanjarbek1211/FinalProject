## Samolyot Kechikishini Bashorat Qilish (Flight Delay Prediction)
📌 Loyiha haqida

Ushbu loyiha samolyotning kechikishini mashina o‘rganish yordamida oldindan bashorat qilish uchun yaratilgan.
Maqsad — aviakompaniyalar va aeroportlarga kechikishlarni oldindan aniqlashga yordam berish.

Datasetda parvozga oid ma’lumotlar mavjud: aviakompaniya, yo‘nalish, uchish vaqti, parvoz uzunligi va boshqalar.

Loyihada quyidagilar amalga oshirilgan:

Feature Engineering (targetsiz + targetga asoslangan)

Skew (taqsimot buzilishi) ni tuzatish

Feature Selection

Custom preprocessing pipeline

Random Forest modeli

Recallga yo‘naltirilgan optimizatsiya

## Dataset

Foydalanilgan ustunlar:

FlightID – parvoz ID

Time – uchish vaqti

Length – parvoz davomiyligi

Airline – aviakompaniya

AirportFrom – qaysi aeroportdan uchdi

AirportTo – qaysi aeroportga uchdi

DayOfWeek – hafta kuni

Class – target (1 = kechikdi, 0 = kechikmadi)


# Model quyidagi toza pipeline asosida qurilgan:

Targetsiz Feature Engineering
→ Train/Test Split
→ Target-based Feature Engineering
→ Skew tuzatish
→ Feature Selection
→ Encoding + Scaling
→ Random Forest Model
→ Threshold tuning


Asosiy xulosalar

Airline va route tarixiy ma’lumotlari kuchli signal beradi

Uchish vaqti muhim faktor

Feature engineering modeldan ham muhimroq bo‘lishi mumkin

Threshold tuning recall uchun juda muhim