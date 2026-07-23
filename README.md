# ⚡ SoundKey — Profesyonel Soundboard & Ses Paneli

Oyunlarda, Discord'da ve sesli sohbetlerde mikser çakışması olmadan ses dosyalarını ve müzikleri oynatın. Otomatik cihaz algılama ve canlı mikrofon ses aktarımı (passthrough) desteği ile tamamen oyuncular için tasarlandı.

🖥️ **Resmi Web Sitesi ve Ücretsiz İndirme:**  
👉 **[https://furkankalayy.github.io/soundkey/](https://furkankalayy.github.io/soundkey/)**

---

## 📥 Kurulum ve İlk Çalıştırma (3 Adımda)

### 1. VB-Cable Sürücüsünü Kurun (Zorunlu)
Seslerin oyunlara ve Discord'a iletilebilmesi için sanal ses kablosu gereklidir:
1. İndirdiğiniz zip klasörünün içindeki **`VBCable_Setup`** klasörüne girin.
2. Bilgisayarınız 64-bit ise **`VBCABLE_Setup_x64.exe`** dosyasına **sağ tıklayıp "Yönetici Olarak Çalıştır"** deyin.
3. **"Install Driver"** butonuna basarak kurulumu tamamlayın.
4. Kurulum bittikten sonra **bilgisayarınızı yeniden başlatın**.

### 2. Windows Ses Ayarlarını Yapın
1. Bilgisayarınızın sağ alt köşesindeki hoparlör simgesine sağ tıklayıp **"Ses Ayarları"** (Sound Settings) penceresini açın.
2. Varsayılan Çıkış (Output) cihazınızı **kendi fiziksel kulaklığınız** olarak bırakın. (Varsayılan çıkışı asla CABLE yapmayın, yoksa bilgisayarın tüm sesleri gider!)

### 3. SoundKey Uygulamasını Çalıştırın
1. **`SoundKey.exe`** dosyasını çalıştırın.
2. Uygulama, sisteminizdeki `CABLE Input` sanal kablosunu, kulaklığınızı ve mikrofonunuzu **otomatik olarak algılayıp eşleştirecektir**.

---

## 🎧 Discord & Oyun İçi Ses Ayarları

Seslerinizin karşı tarafa gitmesi için Discord veya oynadığınız oyunda (Valorant, CS2 vb.) şu ayarları yapmalısınız:

1. **Giriş Cihazı (Input Device):** Varsayılan mikrofonunuz yerine **`CABLE Output (VB-Audio Virtual Cable)`** seçeneğini seçin.
2. **Çıkış Cihazı (Output Device):** Kendi fiziksel kulaklığınızı seçin.
3. **🚨 DISCORD İÇİN KRİTİK AYAR (Krisp Kapatma):**
   * Discord Ayarları -> **Ses ve Görüntü (Voice & Video)** sekmesine gelin.
   * Aşağı kaydırarak **Gelişmiş** altındaki **Gürültü Azaltma (Noise Suppression / Krisp)** özelliğini **"Devre Dışı" (None)** yapın.
   * *Neden?* Krisp, insan sesi dışındaki tüm müzik ve efektleri arka plan gürültüsü sanıp engeller. Kapatıldığında sesleriniz karşıya stüdyo kalitesinde gider.

---

## ⚙️ Uygulama Kullanımı ve Kısayollar
* **Ses Ekleme:** Butonlara çift tıklayarak istediğiniz `.mp3` veya `.wav` ses dosyasını ekleyebilirsiniz.
* **Kısayol Atama:** Butona sağ tıklayıp **"Kısayol Ata"** diyerek klavyenizden dilediğiniz tuşu (örneğin F1, NumPad tuşları) atayabilirsiniz.
* **Ses Seviyeleri:** 
  * Üstteki slider: Buton seslerinin genel ses seviyesini ayarlar.
  * *Kendim de Duyayım:* Açık olursa çaldığınız sesleri kendi kulaklığınızdan da duyarsınız.
  * *Sesim de Gitsin:* Açık olursa mikrofondan konuşurken sesiniz kesilmeden arka planda soundboard sesleri de karşıya gider.

---

## 🔄 Önbellek ve Ayarları Sıfırlama
Uygulamada cihaz veya ayar çakışması yaşarsanız:
1. Sağ üstteki **Profil** butonuna tıklayın.
2. En alttaki **`⚙️ Ayarları ve Önbelleği Sıfırla`** butonuna basarak uygulamayı fabrika ayarlarına döndürün.

---
⚡ **Kalay Software tarafından geliştirilmiştir.**  
🛒 **PRO Sürüm Lisansı Almak İçin:** [Shopier Satış Sayfası](https://www.shopier.com/kalaysoftware/49097254)
