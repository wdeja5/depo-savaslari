# Depo Savaşları

Unity ile geliştirilen, Türkçe bir depo açık artırma oyunu. Oyuncu kapısı aralanan bir deponun içine kısa süre bakar, değerini tahmin eder ve blöf yapan rakiplere karşı teklif verir.

> 🚧 **Geliştirme sürüyor.** Bu depo oyunun tanıtım sayfasıdır ve oyun ilerledikçe güncellenecek. Kaynak kodu gizlidir.

| Ana sayfa | Depoya bakış | Mezat |
|---|---|---|
| <img src="images/ana-sayfa.png" width="250" alt="Ana sayfa"> | <img src="images/depoya-bakis.png" width="250" alt="El feneriyle depoya bakış"> | <img src="images/mezat.png" width="250" alt="Açık artırma"> |

## Oynanış

1. **Bak:** El feneriyle deponun içini kısa süre incele.
2. **Teklif ver:** Mezatçı Rıza'nın yönettiği açık artırmada yüksel, blöf yap ya da her şeyini ortaya koy.
3. **Aç:** Kazandığın depodaki eşyaları tek tek ortaya çıkar.
4. **Değerlendir:** Eşyaları temizle, kasaları aç, uzmana göster.
5. **Sat:** Alıcılarla pazarlık yap, ligde yüksel.

## Depolar

| Garaj | Elektronikçi |
|---|---|
| ![Garaj](images/ArenaGarage.png) | ![Elektronikçi](images/ArenaElectronics.png) |
| **Antika Mahzeni** | **Lüks** |
| ![Antika Mahzeni](images/ArenaAntique.png) | ![Lüks](images/ArenaLuxury.png) |

*Şu anki sahne çizimleri. Son çizimler sırada.*

## Rakipler

Botlar eşyaların gerçek değerini görmez, oyuncu gibi tahmin yapar. Her birinin ayrı bir oyun tarzı var:

| Rakip | Tarzı |
|---|---|
| Koleksiyoncu Nadir | Nadir eşyaların peşinde |
| Taktikçi Sabri | Doğru anı bekler |
| Blöfçü Bora | Blöfle fiyat yükseltir |
| Şişirici Şükrü | Rakibine pahalıya aldırır |
| Temkinli Tülin | Risk almaz |

## Hazır olanlar

- 4 depo teması ve 40'tan fazla eşya
- Teklif, blöf, "hepsini koy" ve teklif kilidi
- "Depom" envanteri, temizlik, kasa açma ve ekspertiz
- Alıcılarla pazarlık
- Ligler, günlük görevler, günlük hediyeler ve hızlı mezatlar

## Sırada

- Gerçek çok oyunculu mod ve sunucu
- Son çizimler, eşya ikonları ve karakter portreleri
- Gerçek ses ve müzik
- Diğer diller ve mağaza yayını

## Teknik yapı

- **Unity 6, C#**, yaklaşık 13.000 satır, dikey mobil ekran
- **Veri `ScriptableObject`'lerde:** Eşya, depo ve bot tanımları koddan ayrı
- **Çok oyunculuya hazırlık:** Oda ve yetki işlemleri `IRoomNetworkService` ve `IRoomAuthority` arayüzlerinin arkasında. Şimdilik yerel bir oda servisi kullanılıyor.
- **Denge simülatörü:** Botlar kendi aralarında yüzlerce maç oynar. 300 maçlık denemede 900 tur hatasız tamamlandı.

---

**English summary:** A Turkish storage auction game for mobile, built with Unity 6 and C#. Peek inside a storage unit, estimate its value and outbid five AI rivals with different personalities. In active development. Source code is private.

© 2026 Ziya Bilgin. Tüm hakları saklıdır.
