# Sipariş Hattı — Gerçek Zamanlı Restoran Sipariş Sistemi

🇬🇧 [English](README.md)

Garson siparişi telefonundan alır. Yemekler **mutfak tabletine**, içecekler **bar tabletine** anında düşer. Sipariş hazır olunca garsonun telefonu öter. Kâğıt adisyon yok, mutfakla bar arasında koşturmaca yok.

> **Not:** Bu bir vitrin reposudur. Kaynak kod gizli bir repoda tutulmaktadır.
> Ekran görüntüleri, mimari ve teknik kararlar aşağıda anlatılmıştır.

---

## Demo

| Garson telefonu | Mutfak tableti | Yönetici paneli |
|:---:|:---:|:---:|
| ![Garson](screenshots/garson.png) | ![Mutfak](screenshots/mutfak.png) | ![Yönetici](screenshots/yonetici.png) |

---

## Problem

Yoğun bir restoranda garson siparişi kâğıda yazar, önce mutfağa, sonra bara yürür ve yemeğin hazır olup olmadığını sürekli kontrol eder. Siparişler kaybolur, el yazısı yanlış okunur, iptal edilen ürünler yine de hazırlanır.

## Çözüm

| Rol | Gördüğü ekran |
|---|---|
| **Garson** | Masa planı, menü, notlu sepet ("şekersiz", "buzsuz"), kendi siparişleri üç sekmede: *Aktif / Teslim edilenler / İptal edilenler* |
| **Mutfak** | Sadece yemek fişleri, üç sütunda: *Yeni / Hazırlanıyor / Hazır*; geçen süre ve iptaller için sesli uyarı |
| **Bar** | Aynı ekran, sadece içecek fişleri |
| **Yönetici** | Günlük özet, menü ve fiyat düzenleme, "tükendi" işareti, masa bölümleri, personel hesapları |

Herkes sadece kendi rolünün ekranını görür. Garson mutfak, bar veya yönetici ekranını açamaz. Bu kural sadece arayüzde gizlenmekle kalmaz, backend tarafından da engellenir.

---

## Özellikler

- **Otomatik yönlendirme:** garsonun tek siparişi mutfak ve bar için ayrı fişlere bölünür
- **WebSocket ile anlık güncelleme:** yeni fiş mutfak ekranına yaklaşık 25 ms'de düşer (yerel ağda ölçüldü)
- **Sipariş akışı:** `yeni → hazırlanıyor → hazır → teslim`; teslimden önce iptal edilebilir
- **Sipariş kaybolmaz:** bağlantı koparsa istemci kendiliğinden yeniden bağlanır ve kaçırdıklarını çeker
- **Çift sipariş oluşmaz:** her sipariş istemcinin ürettiği benzersiz bir id taşır, tekrar gönderilen istek ikinci fiş açmaz
- **Rol tabanlı erişim:** garson, mutfak, bar ve yönetici için ayrı hesaplar; şifreler hash'lenerek (scrypt) saklanır
- **Ayarlanabilir masa planı:** dört bölümde 100 masa (Ön Kısım, Bölüm 2, Bölüm 3, Oyun Alanı); isim ve aralıklar yöneticiden değiştirilebilir
- **Mutfak geçmişi:** son iki saatte teslim edilen ve iptal edilen fişler, masa numarasıyla aranabilir
- **Türkçe arayüz**, PWA olarak: telefonun ana ekranına eklenir, uygulama mağazası gerekmez

---

## Mimari

```mermaid
flowchart LR
    W[Garson telefonu<br/>PWA] -- REST: sipariş gönder --> API
    API[FastAPI backend] --> DB[(PostgreSQL)]
    API -- WebSocket: yemek fişleri --> K[Mutfak tableti]
    API -- WebSocket: içecek fişleri --> B[Bar tableti]
    K -- durum: hazır --> API
    B -- durum: hazır --> API
    API -- WebSocket: hazır bildirimi --> W
    A[Yönetici paneli] -- REST --> API
```

| Katman | Teknoloji | Neden |
|---|---|---|
| Backend | Python, FastAPI, SQLAlchemy | Hızlı geliştirme, yerleşik WebSocket desteği, otomatik API dokümanı |
| Veritabanı | PostgreSQL 16 | Birden çok garsondan aynı anda gelen siparişlerde güvenilir |
| Gerçek zamanlı | WebSocket | Sipariş mutfağa sürekli sorgulama yapmadan anında ulaşmalı |
| Frontend | Sade HTML, CSS, JavaScript (PWA) | Build adımı yok, her telefon ve tablet tarayıcısında çalışır |
| Kurulum | Docker Compose | Bilgisayarda ve Linux sunucuda aynı ortam |
| Test | pytest | Her uç nokta ve WebSocket akışı test edilir |

---

## Teknik kararlar

**Siparişi istasyona göre bölmek.** Her menü kategorisi bir istasyona (mutfak veya bar) bağlıdır. Garson karışık bir sipariş gönderdiğinde backend her istasyon için ayrı fiş oluşturur. Böylece her ekran sadece o ekibin hazırlaması gerekeni gösterir.

**Fiyatın sipariş anında kaydedilmesi.** Her sipariş kalemi, ürünün o anki adını ve fiyatını saklar. Yönetici fiyatı sonradan değiştirse bile eski hesaplar doğru kalır.

**Güvenilir iletim.** Her ekran bağlanınca önce aktif fişlerinin tam listesini, ardından canlı güncellemeleri alır. Bağlantısı kopup geri gelen ekran her zaman güncel olur; geç gelen eski bir mesaj fişin yeni durumunu bozamaz.

**Güvenlik.** Erişim kuralları backend'dedir: her REST ve WebSocket isteği giriş yapan hesabın rolüne göre kontrol edilir. Silinen veya şifresi sıfırlanan hesapların açık oturumları anında kapatılır.

**Bilinçli olarak kapsam dışı.** Ödeme, fiş ve yazar kasa entegrasyonu yapılmaz. Hesap restoranın mevcut kasasında kapanır; böylece sistem vergi mevzuatı yüküne girmez.

---

## Test

- Sipariş, durum değişikliği, yetkiler, WebSocket iletimi, yeniden bağlanma ve çift sipariş korumasını kapsayan **78 otomatik test**
- Telefon, mutfak ve bar ekranları yan yana açılarak uçtan uca elle test

---

## Yol haritası

- [x] Backend: veri modeli, REST API, sipariş yönlendirme
- [x] Yeniden bağlanmalı WebSocket iletimi
- [x] Hesaplar, roller ve yetkiler
- [ ] Son halleriyle garson, mutfak/bar ve yönetici ekranları
- [ ] HTTPS ile Linux sunucuya kurulum
- [ ] Gerçek bir restoranda pilot test
- [ ] Arka plan bildirimleri için native Android uygulaması

---

## İletişim

**Enes Çelik** · Bilgisayar Mühendisliği öğrencisi, Vistula Üniversitesi (Varşova)

- GitHub: [@steelxan](https://github.com/steelxan)
- LinkedIn: *profil linkini ekle*

Kaynak kod talep üzerine paylaşılabilir.
