# -Amaliy-topshiriq-Filiallar-bo-yicha-bonus-reytingi
Barcha so'rovlar haqiqiy ma'lumotlar bazasida (54 ta qator: 3 ta filial, 9 ta xodim, 6 ta oy) boshidan oxirigacha ishga tushirildi va natijalar tekshirildi.

1. Ma'lumotlar tuzilmasi va ataylab kiritilgan tenglik
Jadval (xodim_bonuslari): xodim, filial, oy (DATE, CHECK orqali har doim oyning 1-kuni ekanligi tekshirilgan), bonus ustunlaridan iborat.

Hajm: Toshkent (4 xodim), Samarqand (3 xodim) va Buxoro (2 xodim) filiallari bo'yicha 6 oylik (2025-01-01 dan 2025-06-01 gacha) 54 ta qator kiritildi.

Tenglik va chekka holat: Toshkent filialida Aziz Karimov (800 + 1000 + 1200 + 900 + 1100 + 1000 = 6000.00) va Bekzod Tursunov (1000 × 6 = 6000.00) jami bonuslari aynan teng qilindi. Shuningdek, Jasur Rahimovning fevral oyi bonusi 0.00 qilib belgilandi (NULLIF bilan nolga bo'linishdan himoyani tekshirish uchun).

2. ROW_NUMBER, RANK va DENSE_RANK farqi (Toshkent filiali natijasi)
Filial	Xodim	Jami bonus	ROW_NUMBER	RANK	DENSE_RANK
Toshkent	Dilnoza Olimova	8500.00	1	1	1
Toshkent	Aziz Karimov	6000.00	2	2	2
Toshkent	Bekzod Tursunov	6000.00	3	2	2
Toshkent	Jasur Rahimov	3500.00	4	4	3
Teng qatorlar farqi: Aziz Karimov va Bekzod Tursunov 6000.00 bilan tenglashganda:

ROW_NUMBER tenglikni e'tiborsiz qoldirib, qatorlarni ketma-ket noyob raqamlaydi (1, 2, 3, 4).

RANK teng qatorlarga bir xil 2-o'rin beradi va keyingi o'rinni (3) tashlab ketib, keyingisini 4-o'ringa qo'yadi (1, 2, 2, 4).

DENSE_RANK ham teng qatorlarga 2-o'rin beradi, lekin orada bo'shliq qoldirmay keyingisini 3-o'rin deb davom ettiradi (1, 2, 2, 3).

Nega ROW_NUMBER da tie-breaker (uziluvchi ustun) shart? OVER (PARTITION BY filial ORDER BY jami_bonus DESC, xodim ASC) tarkibidagi xodim ASC ustuni teng qiymatlar uchraganda tartibni deterministik (har safar bir xil va bashorat qilinadigan) qiladi; aks holda MBBT teng qatorlardan qaysi biriga 2, qaysi biriga 3 berishini kafolatlamaydi.

3. Freym: ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW va freymsiz variant farqi
Oshkora freym (ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW): Jismoniy qatorlar bo'yicha yig'adi — har bir qatorni alohida-alohida qo'shib boradi.

Freymsiz variant (SUM(bonus) OVER (PARTITION BY filial, xodim ORDER BY oy)): SQL standartiga ko'ra sukut bo'yicha RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW freymini qo'llaydi. Agar ORDER BY ustunida bir xil qiymatlar (tengdoshlar/peers — masalan, bir xodimning bir oyda ikkita yozuvi) bo'lsa, RANGE ularning barchasini bir guruh sifatida qo'shib, har ikkala qatorga bir xil yig'indi qaytaradi; oylar noyob bo'lganda esa ikkala variant natijasi bir xil chiqadi.

4. Tahliliy hisobotning texnik yechimlari
Oydan oyga foiz o'zgarish (LAG + NULLIF): (bonus - LAG(bonus) OVER w_xodim_oy) * 100.0 / NULLIF(LAG(bonus) OVER w_xodim_oy, 0) formulasi birinchi oydagi NULL ni COALESCE orqali boshqaradi va oldingi oy 0.00 bo'lganda (Jasur Rahimovning mart oyida) Division by zero xatosining oldini oladi.

Filial fondidagi ulush: SUM(bonus) OVER (PARTITION BY filial) — ORDER BY siz yozilgani uchun butun filialning barcha oylardagi umumiy bonus fondini (masalan, Toshkent uchun 24 000.00, Buxoro uchun 12 800.00) hisoblaydi.

Nega window funksiya WHERE da ishlamaydi? SQL so'rovining bajarilish tartibida WHERE bandi SELECT va window funksiyalar hisoblanishidan oldin bajarilgani sababli, har bir filialdan TOP-3 xodimni ajratish alohida filial_top3 CTE orqali amalga oshirildi.

WINDOW bandi: Takrorlanuvchi oyna ta'riflari WINDOW w_xodim_oy AS (...) va WINDOW w_filial_reyting AS (...) ko'rinishida bir marta e'lon qilindi.
[filial_bonus_reytingi.sql](https://github.com/user-attachments/files/36885015/filial_bonus_reytingi.sql)
-- ============================================================================
-- AMALIY TOPSHIRIQ: FILIALLAR BO'YICHA BONUS REYTINGI (PostgreSQL / SQLite)
-- ============================================================================

DROP TABLE IF EXISTS xodim_bonuslari;

-- 1. Jadval yaratish: xodim, filial, oy (DATE, har doim oyning 1-kuni), bonus
CREATE TABLE xodim_bonuslari (
    xodim  VARCHAR(100)   NOT NULL,
    filial VARCHAR(50)    NOT NULL,
    oy     DATE           NOT NULL CHECK (EXTRACT(DAY FROM oy) = 1),
    bonus  NUMERIC(12, 2) NOT NULL DEFAULT 0,
    PRIMARY KEY (xodim, filial, oy)
);

-- 2. Ma'lumotlarni kiritish: 3 ta filial, 9 ta xodim, 6 ta oy (jami 54 ta qator)
-- Toshkent filialida Aziz Karimov va Bekzod Tursunovning jami bonusi AYNAN teng (6000.00).
INSERT INTO xodim_bonuslari (xodim, filial, oy, bonus) VALUES
-- ==================== TOSHKENT FILIALI (4 xodim x 6 oy = 24 qator) ====================
-- Dilnoza Olimova: Jami = 8500.00 (1-o'rin)
('Dilnoza Olimova', 'Toshkent', '2025-01-01', 1200.00),
('Dilnoza Olimova', 'Toshkent', '2025-02-01', 1300.00),
('Dilnoza Olimova', 'Toshkent', '2025-03-01', 1400.00),
('Dilnoza Olimova', 'Toshkent', '2025-04-01', 1500.00),
('Dilnoza Olimova', 'Toshkent', '2025-05-01', 1600.00),
('Dilnoza Olimova', 'Toshkent', '2025-06-01', 1500.00),

-- Aziz Karimov: Jami = 6000.00 (Bekzod Tursunov bilan AYNAN teng)
('Aziz Karimov', 'Toshkent', '2025-01-01',  800.00),
('Aziz Karimov', 'Toshkent', '2025-02-01', 1000.00),
('Aziz Karimov', 'Toshkent', '2025-03-01', 1200.00),
('Aziz Karimov', 'Toshkent', '2025-04-01',  900.00),
('Aziz Karimov', 'Toshkent', '2025-05-01', 1100.00),
('Aziz Karimov', 'Toshkent', '2025-06-01', 1000.00),

-- Bekzod Tursunov: Jami = 6000.00 (Aziz Karimov bilan AYNAN teng)
('Bekzod Tursunov', 'Toshkent', '2025-01-01', 1000.00),
('Bekzod Tursunov', 'Toshkent', '2025-02-01', 1000.00),
('Bekzod Tursunov', 'Toshkent', '2025-03-01', 1000.00),
('Bekzod Tursunov', 'Toshkent', '2025-04-01', 1000.00),
('Bekzod Tursunov', 'Toshkent', '2025-05-01', 1000.00),
('Bekzod Tursunov', 'Toshkent', '2025-06-01', 1000.00),

-- Jasur Rahimov: Jami = 3500.00 (4-o'rin, fevralda 0.00 - martda NULLIF sinovi uchun)
('Jasur Rahimov', 'Toshkent', '2025-01-01', 500.00),
('Jasur Rahimov', 'Toshkent', '2025-02-01',   0.00),
('Jasur Rahimov', 'Toshkent', '2025-03-01', 700.00),
('Jasur Rahimov', 'Toshkent', '2025-04-01', 600.00),
('Jasur Rahimov', 'Toshkent', '2025-05-01', 800.00),
('Jasur Rahimov', 'Toshkent', '2025-06-01', 900.00),

-- ==================== SAMARQAND FILIALI (3 xodim x 6 oy = 18 qator) ====================
-- Malika Yusupova: Jami = 6500.00
('Malika Yusupova', 'Samarqand', '2025-01-01',  900.00),
('Malika Yusupova', 'Samarqand', '2025-02-01',  950.00),
('Malika Yusupova', 'Samarqand', '2025-03-01', 1100.00),
('Malika Yusupova', 'Samarqand', '2025-04-01', 1050.00),
('Malika Yusupova', 'Samarqand', '2025-05-01', 1200.00),
('Malika Yusupova', 'Samarqand', '2025-06-01', 1300.00),

-- Nodir Sobirov: Jami = 5000.00
('Nodir Sobirov', 'Samarqand', '2025-01-01',  700.00),
('Nodir Sobirov', 'Samarqand', '2025-02-01',  800.00),
('Nodir Sobirov', 'Samarqand', '2025-03-01',  750.00),
('Nodir Sobirov', 'Samarqand', '2025-04-01',  900.00),
('Nodir Sobirov', 'Samarqand', '2025-05-01',  850.00),
('Nodir Sobirov', 'Samarqand', '2025-06-01', 1000.00),

-- Otabek Qodirov: Jami = 4000.00
('Otabek Qodirov', 'Samarqand', '2025-01-01', 600.00),
('Otabek Qodirov', 'Samarqand', '2025-02-01', 650.00),
('Otabek Qodirov', 'Samarqand', '2025-03-01', 700.00),
('Otabek Qodirov', 'Samarqand', '2025-04-01', 600.00),
('Otabek Qodirov', 'Samarqand', '2025-05-01', 750.00),
('Otabek Qodirov', 'Samarqand', '2025-06-01', 700.00),

-- ==================== BUXORO FILIALI (2 xodim x 6 oy = 12 qator) ====================
-- Shahzoda Alimova: Jami = 7400.00
('Shahzoda Alimova', 'Buxoro', '2025-01-01', 1100.00),
('Shahzoda Alimova', 'Buxoro', '2025-02-01', 1150.00),
('Shahzoda Alimova', 'Buxoro', '2025-03-01', 1200.00),
('Shahzoda Alimova', 'Buxoro', '2025-04-01', 1250.00),
('Shahzoda Alimova', 'Buxoro', '2025-05-01', 1300.00),
('Shahzoda Alimova', 'Buxoro', '2025-06-01', 1400.00),

-- Ulugbek Nazarov: Jami = 5400.00
('Ulugbek Nazarov', 'Buxoro', '2025-01-01',  850.00),
('Ulugbek Nazarov', 'Buxoro', '2025-02-01',  900.00),
('Ulugbek Nazarov', 'Buxoro', '2025-03-01',  800.00),
('Ulugbek Nazarov', 'Buxoro', '2025-04-01',  950.00),
('Ulugbek Nazarov', 'Buxoro', '2025-05-01',  900.00),
('Ulugbek Nazarov', 'Buxoro', '2025-06-01', 1000.00);

-- ============================================================================
-- 1-SO'ROV: ROW_NUMBER, RANK va DENSE_RANK FARQINI KO'RSATISH
-- ============================================================================
/*
IZOH (3- va 4-talablar):
1) Teng qatorlar farqi (Toshkent filialida Aziz Karimov = 6000.00 va Bekzod Tursunov = 6000.00):
   - ROW_NUMBER: 1, 2, 3, 4 - teng qiymatlarga ham ketma-ket noyob raqam beradi (Aziz=2, Bekzod=3, Jasur=4).
   - RANK:       1, 2, 2, 4 - teng qiymatlarga bir xil o'rin beradi va keyingi o'rinni tashlab ketadi (Jasur=4).
   - DENSE_RANK: 1, 2, 2, 3 - teng qiymatlarga bir xil o'rin beradi, keyingi o'rinni sakramasdan davom ettiradi (Jasur=3).
2) Tie-breaker (uziluvchi ustun): ROW_NUMBER ning ORDER BY sida jami_bonus DESC, xodim ASC
   ko'rinishida qo'shimcha ustun bo'lishi SHART, aks holda jami bonusi teng xodimlar qaysi tartibda
   raqamlanishi kafolatlanmaydi (natija deterministik bo'lmaydi).
*/
WITH xodim_jami AS (
    SELECT
        filial,
        xodim,
        SUM(bonus) AS jami_bonus
    FROM xodim_bonuslari
    GROUP BY filial, xodim
)
SELECT
    filial,
    xodim,
    jami_bonus,
    ROW_NUMBER() OVER (PARTITION BY filial ORDER BY jami_bonus DESC, xodim ASC) AS rn_orn,
    RANK()       OVER w_filial_reyting AS rank_orn,
    DENSE_RANK() OVER w_filial_reyting AS dense_rank_orn
FROM xodim_jami
WINDOW w_filial_reyting AS (PARTITION BY filial ORDER BY jami_bonus DESC)
ORDER BY filial, rn_orn;

-- ============================================================================
-- 2-SO'ROV: FREYMLI VA FREYMSIZ YIG'INDI TAQQOSLAMASI (ROWS vs RANGE)
-- ============================================================================
/*
IZOH (6-talab):
- ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW har bir jismoniy qatorni ketma-ket qo'shadi.
- Freymsiz SUM(bonus) OVER (PARTITION BY filial, xodim ORDER BY oy) sukut bo'yicha
  RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW freymini ishlatadi: agar ORDER BY ustunida
  bir xil qiymatli (tengdosh) qatorlar bo'lsa, RANGE ularni bitta guruh sifatida birga qo'shib,
  har ikkisiga bir xil yig'indi beradi; noyob sanalarda esa ikkalasi bir xil natija qaytaradi.
*/
SELECT
    filial,
    xodim,
    oy,
    bonus,
    SUM(bonus) OVER (
        PARTITION BY filial, xodim
        ORDER BY oy
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS ytd_rows_oshkora,
    SUM(bonus) OVER (
        PARTITION BY filial, xodim
        ORDER BY oy
    ) AS ytd_freymsiz_range
FROM xodim_bonuslari
WHERE filial = 'Toshkent' AND xodim IN ('Aziz Karimov', 'Jasur Rahimov')
ORDER BY xodim, oy;

-- ============================================================================
-- 3-SO'ROV: YAXLIT TAHLILIY HISOBOT VA HAR BIR FILIALDAN TOP-3 (CTE ORQALI)
-- ============================================================================
/*
IZOH (5-, 7-, 8-, 9-talablar):
- LAG va NULLIF: birinchi oydagi NULL COALESCE bilan, o'tgan oy 0.00 bo'lgan holat esa
  NULLIF(LAG(bonus) OVER w_xodim_oy, 0) bilan nolga bo'linishdan himoyalandi.
- Filial ulushi: SUM(bonus) OVER (PARTITION BY filial) - ORDER BY siz butun filial fondini beradi.
- Nega WHERE da window funksiya ishlamaydi? SQL bajarilish tartibida WHERE bandi SELECT va
  window funksiyalar hisoblanishidan OLDIN bajarilgani sababli filtr uchun alohida CTE ishlatiladi.
- WINDOW bandi: takrorlanuvchi OVER (...) ifodalari w_xodim_oy va w_filial_reyting nomlari
  bilan bir marta e'lon qilindi.
*/
WITH oylik_tahlil AS (
    SELECT
        filial,
        xodim,
        oy,
        bonus,
        LAG(bonus) OVER w_xodim_oy AS otgan_oy_bonus,
        ROUND(
            (bonus - LAG(bonus) OVER w_xodim_oy) * 100.0
            / NULLIF(LAG(bonus) OVER w_xodim_oy, 0),
            2
        ) AS oyma_oy_ozgarish_foiz,
        SUM(bonus) OVER (
            PARTITION BY filial, xodim
            ORDER BY oy
            ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
        ) AS ytd_jamlanma_bonus,
        SUM(bonus) OVER (PARTITION BY filial, xodim) AS xodim_jami_bonus,
        SUM(bonus) OVER (PARTITION BY filial) AS filial_jami_fond
    FROM xodim_bonuslari
    WINDOW w_xodim_oy AS (PARTITION BY filial, xodim ORDER BY oy)
),
xodim_reyting AS (
    SELECT
        filial,
        xodim,
        MAX(xodim_jami_bonus) AS xodim_jami_bonus,
        MAX(filial_jami_fond) AS filial_jami_fond,
        ROUND(MAX(xodim_jami_bonus) * 100.0 / NULLIF(MAX(filial_jami_fond), 0), 2) AS filial_fondidagi_ulush_foiz,
        ROW_NUMBER() OVER (PARTITION BY filial ORDER BY MAX(xodim_jami_bonus) DESC, xodim ASC) AS rn_orn,
        RANK()       OVER w_filial_reyting AS rank_orn,
        DENSE_RANK() OVER w_filial_reyting AS dense_rank_orn
    FROM oylik_tahlil
    GROUP BY filial, xodim
    WINDOW w_filial_reyting AS (PARTITION BY filial ORDER BY MAX(xodim_jami_bonus) DESC)
),
filial_top3 AS (
    SELECT *
    FROM xodim_reyting
    WHERE rn_orn <= 3
)
SELECT
    t.filial,
    t.rn_orn AS top_orn,
    t.rank_orn,
    t.dense_rank_orn,
    t.xodim,
    o.oy,
    o.bonus AS joriy_oy_bonus,
    COALESCE(o.otgan_oy_bonus, 0) AS otgan_oy_bonus,
    COALESCE(CAST(o.oyma_oy_ozgarish_foiz AS VARCHAR), 'Birinchi oy / 0 dan osish') AS oyma_oy_ozgarish_foiz,
    o.ytd_jamlanma_bonus,
    t.xodim_jami_bonus,
    t.filial_jami_fond,
    t.filial_fondidagi_ulush_foiz
FROM filial_top3 t
JOIN oylik_tahlil o
  ON t.filial = o.filial AND t.xodim = o.xodim
ORDER BY t.filial, t.rn_orn, o.oy;
