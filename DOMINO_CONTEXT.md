# Domino - proje bağlamı (yeni sohbetler için)

Son güncelleme: 2026-12-05. Kullanıcı: goyaluxx666, Berlin, Türkçe konuşur.

## Çalışma kuralı: "137.666" modu
Kullanıcı 137.666 yazarsa üst seviye mod: resmi kaynaklar, 3-4 kaynakla çapraz kontrol,
önce en basit/ucuz çözüm (parfüm), dolaylı yol (Truva), 5 yaş sadeliğinde Türkçe anlatım,
kaynak linkleri, yabancı kelimelerde dili kendin anla ve kelimesi kelimesine çevir.
Kredi tasarrufu için: basit işlerde 137.666 gerekmez, düşük efor yeter.

## Proje
- Amaç: Mola (Android Auto'da çalışan, Fermata tabanlı uygulama) alınıp daha teknik ve
  profesyonel bir uygulamaya dönüştürülecek. Yeni ad: **Domino**.
- Kullanım: kullanıcının kendi aracı (Mercedes EQS), park halinde, karavan/arka ekranlar.
  Almanya'da kullanıcı bunu bilerek ve kendi sorumluluğunda yapıyor; sürüş sırasında video
  kapalı kalsın (ilke olarak park kilidini koru).
- Kaynak: moris545454/araba- (Mola, GPL-3.0, Fermata'dan türemiş), commit d27cfec, sürüm 2.2.2.
  Ekrandaki Mola 4.x sürümünün kodu herkese açık değil. Fermata: AndreyPavlenko/Fermata (GPL-3.0).
- Bu depo (goyaluxx666/Domino) = Mola 2.2.2'nin birebir kopyası + bu dosya. Herkese açık depo.
- Lisans: GPL-3.0. Telif/lisans notları (Pavlenko ve diğerleri) korunmalı.

## Teknik tespitler
- Mola kodu ~188k satır, Fermata ~83k. 356 test dosyası var. CI: .github/workflows/ci.yml.
- Android Auto'ya girişi resmi olmayan yolla; KingInstaller + Shizuku gerekiyor, kırılgan.
  Fermata 2.0.2 bile Android Auto 17.3 çakışması yüzünden ayna özelliğini kapattı.
- Paket adı me.app.fermataX.auto.debug (başka projenin adı + debug) -> temizlenecek.
- APK ~152 MB (3 işlemci tipi tek dosyada) -> ABI bazlı ayrılırsa ~1/3.
- Ölü/kullanılmayan modüller: audiobook, chat, cast, drive, smb, sftp (doğrulanacak).
- Varsayılan TV listesi onureroz.com'a bağlı (tek hata noktası).
- 1000-2500 satırlık dev dosyalar var.
- Sürüm tutarsızlığı: sitede 4.8.1, kodda 2.2.2.
- Google 2026'da Android Auto'ya resmi "park halinde video" desteği getiriyor (Android 17+
  telefon + uyumlu araç gerekli, bu yıl kademeli yayılım). Uzun vadede resmi yola geç.
- Backend ortamında Android SDK yok: APK'yı burada derleyemeyiz, GitHub Actions derler
  (açık depoda ücretsiz).
- EQS arka ekranlar Android Auto almaz; mini-HDMI girişi var (TV çubuğu ile). Önce Android
  tarafını bitir, sonra test.

## Plan (sıra)
1. [YAPILDI] GitHub hesabı, Domino deposu, Mola 2.2.2 kopyası, Claude GitHub App izni.
2. [KODDA YAPILDI, CI doğrulaması bekliyor] Kimlik: ad Domino, paket io.github.goyaluxx666.domino.auto,
   güncelleyici bu depoya bakıyor, yeni imza anahtarı (depoda DEĞİL; GitHub secret
   FERMATAX_DEBUG_KEYSTORE_BASE64). Kalan: simge/görseller hâlâ eski.
3. Temizlik/boyut: ölü modüller, ABI bölme, TV listesi bağımlılığı, testler.
4. Yeni özellikler: borsa ekranı (piyasalar kullanıcıya sorulacak: BIST, DAX/Xetra, NASDAQ,
   kripto?), bilgisayara uzak masaüstü (kullanıcıya sorulacak: PC'ye bağlanma mı, telefon
   yansıtma mı?).
5. Google'ın resmi park-video yoluna geçiş hazırlığı.
6. İsteğe bağlı: iPhone/CarPlay için web oynatıcı.

## Açık sorular
- Depo gizliye çevrilsin mi? (şu an public)
- Borsa ve uzak masaüstü detayları (yukarıda).
- Mola 4.x kodu için GPL gereği geliştiriciden kaynak istemek (isteğe bağlı).

## Çalışma notları
- Commit mesajlarının sonuna Co-Authored-By ve Claude-Session satırları eklenir.
- Her değişiklikten sonra mümkün olan testler çalıştırılır; Mola'nın kendi notuna göre
  telefonda/araçta fiziksel test yapılmamış, bunu biz yapacağız.
