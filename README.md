# Woo Çantası sesli anlatım kayıtları

Woo Çantası yönetim panelindeki açıklamaların hazır ses kayıtları (Google Cloud Text-to-Speech, `tr-TR-Chirp3-HD-Achernar`, MP3).

- `tr/<paneldeki yer>.mp3`: her açıklamanın kaydı. Dosya adı metinden değil, açıklamanın paneldeki yerinden gelir.
- `sesler.csv`: dosya adı, bölüm, araç, panelde nerede, okunan metin ve dosyanın **SHA-256** özeti (Excel ile açılır, `;` ayraçlı, UTF-8 BOM).

## Eklenti bu depoyu nasıl kullanır

1. Eklentinin içinde ses dosyası yoktur; yalnız `assets/ses/tr/liste.json` (ad → metin özeti ve SHA-256) gelir.
2. Yönetici bir hoparlöre ilk kez basınca eklenti, **sabit adresten** (`https://raw.githubusercontent.com/iyi-host/woo-cantasi-sesler/gelistirme/tr/<ad>.mp3`) yalnız o `.mp3` dosyasını indirir.
3. İnen dosyanın SHA-256 özeti `liste.json`'daki ile birebir aynı değilse ya da dosya MP3 değilse **kullanılmaz ve saklanmaz**.
4. Doğrulanan dosya sitede `wp-content/uploads/woo-cantasi/ses/` altına yazılır; sonraki çalmalar oradan olur, dışarıya istek gitmez.
5. Site bu adrese ulaşamıyorsa (internet yok, güvenlik duvarı) panelde hoparlörler gizlenir.

## Kayıtlar nasıl güncellenir

Kayıtlar elle değiştirilmez. Woo Çantası deposundaki "Ses üretimi" iş akışı (`ses-uret` dalı) yeni ya da değişen açıklamaları üretir, bu depoya `gelistirme` dalına gönderir ve eklentinin `liste.json` ile `sesler.csv` dosyalarını aynı anda günceller.
Bir dosya elle değiştirilirse özeti tutmaz; eklenti o kaydı çalmaz.

Bu depoda GitHub Actions iş akışı yoktur (dakika harcamaz).
