# LAST SUMMER — Sipariş API

LAST SUMMER kafe sipariş uygulamasının REST API servisidir. Node.js ve Express kullanır; ürün ve sipariş verilerini JSON dosyalarında saklar.

## Yerel kurulum
1. Node.js 20 veya üzeri kurulu olmalıdır.
2. Depoyu indirin.
3. Terminalde `npm install` çalıştırın.
4. `npm start` komutuyla sunucuyu başlatın.
5. API varsayılan olarak `http://localhost:3000` adresinde çalışır.

## Ortam değişkenleri
- `PORT`: Sunucu portu (varsayılan 3000).
- `PAGES_ORIGIN`: Yayınlanan web arayüzünün tam origin adresi. Örnek: `https://kullanici.github.io` (proje yolu değil, origin).

## Uç noktalar
| Metot | Adres | Açıklama |
|---|---|---|
| GET | `/` | API durum bilgisi |
| GET | `/api/urunler` | Ürünleri listeler |
| GET | `/api/urunler/:id` | Tek ürün |
| GET | `/api/istatistik` | Ürün, sipariş ve ciro istatistikleri |
| GET | `/api/siparisler` | Siparişleri listeler |
| POST | `/api/siparisler` | Yeni sipariş oluşturur |
| PATCH | `/api/siparisler/:id/durum` | Sipariş durumunu günceller |

Ürün listeleme sorguları: `kategori`, `ara`, `sirala=artan` veya `sirala=azalan`.

Yeni sipariş gövdesi JSON biçimindedir:
```json
{
  "musteri": "Ad Soyad",
  "telefon": "05XXXXXXXXX",
  "adres": "Teslimat adresi",
  "urunler": [{"id": 1, "adet": 2}]
}
```

Sipariş durumları: `Hazırlanıyor`, `Yolda`, `Teslim edildi`, `İptal`.

## Veri ve dağıtım notu
Ürünler `urunler.json`, siparişler `siparisler.json` dosyasında tutulur. Bu yöntem yerel geliştirme içindir. Bulut barındırmada dosya sistemi kalıcı olmayabilir; siparişlerin yeniden başlatmalarda korunması için sağlayıcının kalıcı disk özelliği yapılandırılmalıdır. Canlı web arayüzünün çalışması için API ayrıca bir Node.js sunucusuna dağıtılmalı ve frontend'de `VITE_API_URL` tanımlanmalıdır.
