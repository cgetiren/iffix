# i-fix - reCAPTCHA Çözücü

**i-fix**, Google reCAPTCHA doğrulamalarını otomatik olarak çözen bir Chrome uzantısıdır. Özellikle TC Kimlik No Doğrulama sayfaları için optimize edilmiştir.

## 🚀 Özellikler

- ✅ **Otomatik CAPTCHA Çözümü**: reCAPTCHA'ları otomatik olarak algılar ve çözer
- 🎯 **Hedefli Çalışma**: Sadece izin verilen domainlerde çalışır (TC Kimlik Doğrulama sayfası)
- 🔊 **Sesli CAPTCHA Desteği**: Görsel CAPTCHA'yı sesli hale getirip çözer
- 🤖 **AI Transkripsiyon**: AssemblyAI kullanarak ses kayıtlarını metne çevirir
- 🔔 **Bildirim Sistemi**: Başarılı/başarısız durumlar için görsel bildirimler
- 🧹 **Konsol Temizleme**: CAPTCHA çözüldükten sonra CSP hatalarını otomatik temizler

## 📋 Gereksinimler

- Google Chrome tarayıcısı
- AssemblyAI API anahtarı ([AssemblyAI](https://www.assemblyai.com/) üzerinden ücretsiz alınabilir)

## 🔧 Kurulum

1. **Projeyi İndirin**
   ```bash
   git clone <repository-url>
   cd recaptcha-solver
   ```

2. **API Anahtarını Yapılandırın**
   
   `script.js` dosyasının 1. satırındaki `_k` değişkenine AssemblyAI API anahtarınızı Base64 formatında ekleyin:
   ```javascript
   const _k = 'BASE64_ENCODED_API_KEY';
   ```
   
   API anahtarınızı Base64'e çevirmek için:
   ```javascript
   btoa('your-api-key-here')
   ```

3. **Chrome'a Yükleyin**
   - Chrome'da `chrome://extensions/` adresine gidin
   - Sağ üst köşeden "Geliştirici modu"nu açın
   - "Paketlenmemiş öğe yükle" butonuna tıklayın
   - Projenin bulunduğu klasörü seçin

## 📖 Kullanım

1. Uzantı yüklendikten sonra otomatik olarak çalışmaya başlar
2. TC Kimlik No Doğrulama sayfasına gidin:
   - [TC Kimlik No Doğrula](https://tckimlik.nvi.gov.tr/Modul/TcKimlikNoDogrula)
   - [Yabancı Kimlik No Doğrula](https://tckimlik.nvi.gov.tr/Modul/YabanciKimlikNoDogrula)
3. reCAPTCHA belirlediğinde uzantı otomatik olarak:
   - Sesli CAPTCHA'ya geçer
   - Sesi indirir ve metin haline getirir
   - CAPTCHA alanını doldurur
   - Doğrulama yapar

### Otomatik Çalışma

Uzantı, reCAPTCHA'nın yüklenmesini otomatik olarak algılar ve çözüm sürecini başlatır. Herhangi bir manuel müdahaleye gerek yoktur.

## 🏗️ Proje Yapısı

```
.
├── manifest.json          # Chrome uzantı yapılandırması
├── script.js              # Ana CAPTCHA çözüm mantığı
├── favicon.png            # 48x48 uzantı ikonu
├── favicon-large.png      # 128x128 uzantı ikonu
└── README.md             # Proje dokümantasyonu
```

## 🔒 Güvenlik

- Uzantı **sadece belirtilen domainlerde** çalışır
- API anahtarı Base64 ile encode edilmiş durumda (hafif obfuscation)
- Hiçbir veri harici sunuculara gönderilmez (AssemblyAI hariç)

### İzin Verilen Domainler

```javascript
"https://tckimlik.nvi.gov.tr/Modul/TcKimlikNoDogrula"
"https://tckimlik.nvi.gov.tr/Modul/YabanciKimlikNoDogrula"
```

## 🛠️ Teknik Detaylar

### Kullanılan API'lar

- **AssemblyAI Transcription API**: Sesli CAPTCHA'ları metne çevirmek için
- **Chrome Extensions API**: Tarayıcı entegrasyonu için

### İzinler

- `activeTab`: Aktif sekmeye erişim
- `scripting`: İçerik scriptlerini enjekte etme
- `webNavigation`: Sayfa geçişlerini izleme
- `storage`: Veri saklama

### Çalışma Prensibi

1. MutationObserver ile DOM değişikliklerini izler
2. reCAPTCHA audio challenge butonunu (.rc-audiochallenge-tdownload) algılar
3. Sesli CAPTCHA'yı tetikler
4. Audio dosyasının URL'sini çıkarır
5. AssemblyAI API'sine gönderir
6. Dönen metni input alanına yazar
7. Verify butonuna tıklar
8. Konsolu temizler

## 🎯 Hedef Sayfalar

Bu uzantı özellikle şu sayfalar için tasarlanmıştır:
- TC Kimlik No Doğrulama
- Yabancı Kimlik No Doğrulama

## ⚠️ Sorumluluk Reddi

Bu uzantı **eğitim amaçlı** geliştirilmiştir. CAPTCHA sistemlerini atlamak bazı hizmet şartlarını ihlal edebilir. Lütfen sorumlu bir şekilde kullanın.

## 📝 Lisans

Bu proje kişisel kullanım içindir. Ticari kullanımdan önce lütfen yetkili kişiler ile görüşün.

## 🤝 Katkıda Bulunma

Katkılarınızı bekliyoruz! Lütfen:
1. Fork yapın
2. Feature branch oluşturun (`git checkout -b feature/amazing-feature`)
3. Değişikliklerinizi commit edin (`git commit -m 'Add some amazing feature'`)
4. Branch'inizi push edin (`git push origin feature/amazing-feature`)
5. Pull Request açın

## 📧 İletişim

Sorularınız veya önerileriniz için lütfen bir issue açın.

---

**⭐ Eğer bu proje işinize yaradıysa, yıldız vermeyi unutmayın!**
