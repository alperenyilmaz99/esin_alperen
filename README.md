# Yıkık Ev: Birleştir ve Onar

Tarayıcıda çalışan birleştir‑onar (merge‑2) oyunu. Yıkık odayı, eşyaları birleştirerek parça parça yenilersin.

## Dosyalar

```
index.html            Oyunun tamamı (HTML + CSS + JavaScript)
img/oda-yikik.jpg     Yıkık oda
img/oda-yeni.jpg      Yenilenmiş oda
img/aile-usuyor.webp  Çift (üşüyor)
img/aile-mutlu.webp   Çift (mutlu)
img/tahta.jpg         Tahta dokusu
img/ico/              Eşya ikonları (20 adet)
```

Kurulum gerekmez, dış bağımlılık yoktur (yalnızca Google Fonts).

## GitHub Pages ile yayınlama

1. GitHub'da yeni bir depo aç (örnek: `yikik-ev`), **Public** seç.
2. **Add file → Upload files** ile bu klasördeki her şeyi yükle (`img` klasörü dahil, yapıyı bozmadan).
3. **Settings → Pages** bölümüne gir.
4. **Source**: *Deploy from a branch*, **Branch**: `main`, klasör: `/ (root)` → **Save**.
5. 1–2 dakika sonra oyun şu adreste açılır:
   `https://KULLANICI-ADIN.github.io/yikik-ev/`

## Bilgisayarda deneme

`index.html` dosyasına çift tıklamak yeterli. Ya da klasörde:

```
python3 -m http.server 8000
```

ve tarayıcıda `http://localhost:8000`.

## Ayarlar (index.html içinde)

- `EMAX`, `EREG`: en fazla enerji ve enerji dolma süresi (ms)
- `CH`: eşya zincirleri (isimler, ikonlar)
- `FIX`: onarımlar — sıra, istenen eşya/seviye, odadaki bölge `r:[x%, y%, genişlik%, yükseklik%]`, baloncuk konumu `b`, karakter sözü
- `SHOW`: aynı anda görünen onarım baloncuğu sayısı

İlerleme tarayıcının `localStorage` alanında (`yikikoda1` anahtarı) saklanır.
