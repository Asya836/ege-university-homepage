# Ege Üniversitesi – Tanıtım Sayfası 

Bu proje, Ege Üniversitesi için hazırlanmış tek sayfalık bir tanıtım arayüzüdür. HTML ve CSS ile geliştirilmiştir; JS desteği gerektiren bazı etkileşimli bölümler için yer tutucu bağlantılar mevcuttur.

## Özellikler

- Üst bar: İletişim/rehber kısayolları, sosyal medya ikonları ve arama alanı
- Başlık alanı: Logo, slogan ve hızlı erişim butonları (Engelsiz Ege, Ege Ders, Online Kitap Satış, Ege SSO)
- Navigasyon menüsü: Ana bölümlere bağlantılar ve iki görsel rozet
- Kahraman bölüm: Slider/karusel için görsel alanı ve ok/dot kontrolleri (JS gerektirir)
- Hızlı erişim mini butonları: Ege 360, Sürdürülebilirlik, Kalite vb.
- İçerik sekmeleri: Haberler, Etkinlikler, Duyurular, Ege Gündem (buton düzeyinde)
- “EGE” bilgi alanı: Tanıtım metni, sayılarla istatistikler ve görsel galeri
- Kurumsal bağlantı grubu: Kütüphane, Kimlik, Acil Eylem Planı vb. hızlı bağlantılar
- Sabit butonlar: “Sayfa başına dön” ve “Engelsiz Ege” ipucu etiketi
- Alt bilgi: Telif, adres ve iletişim

## Proje Yapısı

```
.
├─ index.html      # Sayfanın iskeleti ve içerik
├─ style.css       # Görsel tasarım ve düzen
└─ README.md       
```


## Kurulum ve Çalıştırma

Herhangi bir derleme veya bağımlılık gerektirmez.

- Yöntem 1: Dosya gezgininde `index.html` dosyasına çift tıklayın.
- Yöntem 2 (önerilir): VS Code içinde Live Server eklentisi ile `index.html` dosyasını yerel sunucuda açın.

Bağımlılıklar ve ağ erişimi:
- Google Fonts (Exo) ve ikon/görseller harici CDN’lerden yüklenir. İnternet bağlantısı gereklidir.

## Kullanılan Teknolojiler

- HTML5
- CSS3 (Google Fonts: Exo)
- Harici ikon ve görseller: icons8, ege.edu.tr ve Wikipedia logoları

## Özelleştirme

- Renkler ve tipografi: `style.css` içinde üst bar, butonlar ve arka planlar için kullanılan renk gradyanları ve font ayarlarını güncelleyebilirsiniz.
- Navigasyon: `index.html` içindeki `<nav>` bölümünde bağlantı metinlerini ve URL’leri gerçek sayfalara yönlendirebilirsiniz.
- Görseller: Karusel ve galeri görsellerinin URL’lerini kendi kaynaklarınızla değiştirin.

## Bilinen Eksikler ve Geliştirme Önerileri

- Karusel/Slider davranışı: Oklar ve nokta (dot) kontrolleri tanımlı ancak JavaScript yok. `scripts.js` ekleyerek slayt geçişlerini, otomatik oynatmayı ve aktif dot güncellemelerini uygulayın.
- Duyarlı (responsive) tasarım: Düzen, masaüstü odaklıdır; sabit genişlik ve konumlandırmalar mobilde taşabilir. Medya sorguları (media queries) eklenerek mobil/tablet uyumu iyileştirilmeli.
- Erişilebilirlik: Butonlara `aria-label`, kontrast denetimleri ve klavye odağı için iyileştirmeler yapılabilir. Navigasyon için `:focus` stilleri eklenmesi önerilir.
- İçerik bağlantıları: Birçok bağlantı yer tutucu (`#`) durumundadır; gerçek hedef URL’ler ile güncellenmelidir.

## Güvenlik ve Performans Notları

- Harici içerikler (ikon/görseller) üçüncü taraflardan yüklendiği için sayfa ilk yükleme süresi ağ kalitesine bağlıdır.
- Mümkünse görselleri yerel barındırın ve uygun ölçülerde, optimize (sıkıştırılmış) sürümlerini kullanın.

## Telif ve Kullanım

- Bu çalışma eğitim amaçlı bir ödev/tanıtım sayfasıdır.
- Logolar, ikonlar ve görseller ilgili sahiplerine aittir; yalnızca demo amaçlıdır.
- Kurumsal isimler ve markalar ilgili kuruluşların tescilli varlıklarıdır.

---