# Jeopolitik Trend Araştırma Otomasyonu

n8n ile BBC, Al Jazeera ve The Guardian haberlerini toplayan, konulara göre kümeleyen, GDELT ve Google Trends verileriyle her konuya bir "Rağbet Skoru" hesaplayan, Gemini ile başlık, tarafsız özet ve izleyici sorusu üreten ve sonucu butonlu bir Telegram raporu olarak gönderen otomasyon projesi.

Bilgisayar Donanımı ve İşletim Sistemleri dersi kapsamında geliştirilmiştir.

## Nasıl çalışır?

### Ana akış (`workflows/ana-akis.json`)
1. Günlük tetik (08:00)
2. RSS kaynaklarından haber çekme
3. Tekrarların temizlenmesi ve konu bazında kümeleme
4. GDELT ve Google Trends ile Rağbet Skoru hesaplama
5. Gemini (Structured Output Parser) ile başlık, özet ve izleyici sorusu üretimi
6. Adayların `adaylar` Data Table'ına kaydı
7. En yüksek skorlu 5 adayın inline butonlarla Telegram'a gönderilmesi

### Karar işleyici (`workflows/karar-isleyici.json`)
1. Telegram Trigger (`callback_query`) buton basışlarını yakalar
2. Switch düğümü butonu ayırır: `detay`, `onay`, `ret`
3. `detay`: aday Data Table'dan getirilir, Onayla / Reddet butonlu detay mesajı gönderilir
4. `onay` / `ret`: adayın `durum` değeri `onaylandi` / `reddedildi` olarak güncellenir ve Telegram'a bildirim gider

## Kurulum

1. n8n'de iki workflow'u içe aktarın (Import from File).
2. @BotFather ile bir bot oluşturup token alın.
3. n8n'de Telegram ve Google Gemini credential'larını tanımlayın.
4. HTTP Request düğümlerindeki `<TELEGRAM_BOT_TOKEN>` ifadesini kendi token'ınızla, `<CHAT_ID>` ifadesini kendi Chat ID'nizle değiştirin.
5. `adaylar` adlı Data Table'ı şu sütunlarla oluşturun: `tarih`, `sira`, `baslik`, `ozet`, `soru`, `ragbetSkoru`, `kaynakPuani`, `gdeltPuani`, `trendPuani`, `kaynaklar`, `link`, `durum`.
6. Karar işleyici workflow'unu yayınlayın (Publish). Buton basışları yalnızca workflow yayındayken işlenir.
7. Ana akışı yayınlayın; günlük tetik 08:00'de çalışmaya başlar.

## Notlar

- Telegram aynı anda bir bot için yalnızca bir webhook tutar. Karar işleyici yayındayken Telegram Trigger'ı test dinlemesine almayın, çakışma olur.
- Test sırasında API limitlerini korumak için Pin Data kullanılabilir. Yayına almadan önce pin'leri kaldırın.
- Yapay zekâ çıktısı sabit bir JSON şemasına zorlanır ve prompt, yalnızca verilen başlıklara dayanmasını ister; bu uydurma riskini azaltır.

## Güvenlik

Token, API anahtarı ve Chat ID bu depoda **yoktur**. Kendi değerlerinizi asla commit etmeyin. Bir token yanlışlıkla paylaşılırsa @BotFather üzerinden `/revoke` ile yenileyin.

## Ekran görüntüleri

![Ana akış](images/ana-akis.png)
![Telegram raporu](images/telegram-rapor.png)
