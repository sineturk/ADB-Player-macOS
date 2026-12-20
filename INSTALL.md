# Kurulum · Installation

[Türkçe](#türkçe) · [English](#english)

## Türkçe

1. Apple menüsü → Bu Mac Hakkında bölümünde Apple Silicon ve macOS sürümünü kontrol edin.
2. [Sürümler](https://github.com/sineturk/ADB-Player-macOS/releases) sayfasında aynı sürüme ait arm64 DMG ve SHA256SUMS dosyalarını yeni, boş bir klasöre indirin. Terminal’i o klasörde açıp aşağıdaki komutu çalıştırın.

   ```bash
   shasum -a 256 -c SHA256SUMS
   ```

3. DMG adının yanında OK görünmezse durun. Özet eşleşmesi dosyanın beklenen kopya olduğunu gösterir. Yayıncının kimliğini doğrulamaz.
4. DMG’yi açın, ADB Player’ı Uygulamalar’a sürükleyin, disk görüntüsünü çıkarın ve uygulamayı Uygulamalar’dan başlatın.
5. Test paketi ad hoc imzalıdır. Developer ID imzası ve Apple noter onayı bulunmaz. macOS açılışı engelleyebilir. Uyarıyı [Apple’ın açıklamalarıyla](https://support.apple.com/tr-tr/102445) karşılaştırın. Zararlı yazılım veya hasarlı uygulama uyarısında durun. Sistem güvenliğini kapatmayın.

## English

1. In Apple menu → About This Mac, check the chip and macOS version.
2. Download the arm64 DMG and SHA256SUMS from the same [release](https://github.com/sineturk/ADB-Player-macOS/releases) into an empty folder. Open Terminal there and run the following command.

   ```bash
   shasum -a 256 -c SHA256SUMS
   ```

3. Stop unless the DMG is listed with OK. A matching checksum confirms the expected file contents. It does not authenticate the publisher.
4. Open the DMG, drag ADB Player to Applications, eject the disk image and launch the app from Applications.
5. The test build is ad hoc signed and lacks Developer ID signing and Apple notarization. macOS may block it. Consult [Apple’s guidance](https://support.apple.com/en-us/102445). Stop on malware or damage warnings. Keep system protections enabled.
