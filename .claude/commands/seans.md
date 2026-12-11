---
description: Seansta olanları kanona ekler, ajanlara dağıtır, gönderileri akışa koyar
argument-hint: [bu seansta olanlar]
---

Yeni seans notları:

$ARGUMENTS

Şu sırayla ilerle:

1. `kanon.md`'yi oku. Notları yeni bir "Seans N" başlığıyla seansların sonuna ekle; "halka açık" ve "ilk elden bilenler" diye ayır. Sadece benim yazdığımı ekle, kendinden bir şey katma.
2. Hangi hesapların gönderi atacağına karar ver:
   - Olaylardan ilk elden ya da dedikodudan haberi olanlar.
   - Kendi hayatından bir şey paylaşacak birkaç karakter.
   - Oyuncu karakterleri (Aldacı, Mehmet, Akbaba): seansta yaşadıklarına kendi ajanlarıyla tepki verebilirler.
   - Smash ve ReBoot birer reklam atabilir. ReBoot, Smash'in reklamının altına laf sokan bir yorum atabilir.
3. O ajanları çağır. Her birine bu seansın olaylarını ve `data/gonderiler.json` sonundaki 15 gönderiyi ver. Önce ana gönderileri üret, sonra birbirlerine yanıt verebilsinler diye yanıtları.
4. Önerileri bana liste halinde göster. Onayladıklarımı ve düzelttiklerimi uygula, reddettiklerimi at.
5. Onaylananlara id (`s<seans>-<sıra>`) ve oyun içi `zaman` ver, `data/gonderiler.json` sonuna ekle.
6. Görsel isteyen gönderiler için önce `gorseller/sahne/` içine bak. Uyan kare yoksa `gorsel_prompt`'ları id'leriyle birlikte `gorsel-promptlari.md`'ye ekle.
7. Değişiklikleri git ile commit'le ve bana kısa bir özet ver.
