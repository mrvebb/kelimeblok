# Kelimeblok 🔤

Block Blast tarzı bir Türkçe kelime bulmaca oyunu. Harfli taşları 8x8 tahtaya yerleştir, yan yana ya da alt alta kelime kur, taşları patlat.

> Prototip aşamasında. Tarayıcıda, telefonda ve bilgisayarda çalışır; kurulum gerekmez.

## Nasıl oynanır

- Alttaki üç taştan birini sürükleyip tahtaya bırak. Taşa dokunursan 90° döner.
- Satırda soldan sağa ya da sütunda yukarıdan aşağı **en az 3 harfli** geçerli bir kelime oluşunca o taşlar patlar.
- Uzun kelime daha çok puan getirir: `harf sayısı² × 10`.
- Aynı hamlede birden fazla kelime oluşursa **kombo** çarpanı devreye girer.
- İç içe iki kelime (ör. **İKİN** → İKİ + KİN) ikisi de sayılır, üstüne **+100 çift kelime** bonusu gelir.
- Oyun başında tahtada gri, hazır harfler olur.
- ★ joker taşı her harfin yerine geçer.
- Hiçbir taş, hiçbir yönde sığmazsa oyun biter.

## Özellikler

- **Günün oyunu:** Her gün herkese aynı başlangıç tahtası ve aynı görev kelimesi gelir.
- **Günün görevi:** Görev kelimesini kurana +200 bonus verilir.
- **Akıllı taşlar:** Yeni taşların bir kısmı tahtadaki harflere bakılarak, kelime tamamlayacak şekilde üretilir.
- **Hece taşları:** İki kareli taşların çoğu "KA", "LE" gibi Türkçe hecelerle gelir.
- **Paylaşım:** Oyun sonunda sonuç panoya kopyalanır.

## Teknik

- Tek dosya: `index.html` (HTML + CSS + vanilla JavaScript), sunucu ve derleme adımı yok.
- Kelime doğrulama tarayıcıda, gömülü bir kelime listesiyle yapılır.
- Günlük mod tarihten üretilen tohumlu (seeded) bir rastgele sayı üreteci kullanır.

## Yol haritası

- [ ] Sözlüğü büyütmek (açık lisanslı, on binlerce kelimelik Türkçe liste)
- [ ] Ek blokları (göz → gözlük → gözlükçü)
- [ ] Arkadaş ligi ve global istatistik
- [ ] PWA (ana ekrana ekleme, çevrimdışı oynama)
- [ ] Play Store sürümü

## Çalıştırma

`index.html` dosyasını tarayıcıda açman yeterli. Ya da GitHub Pages üzerinden oyna.
