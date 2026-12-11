---
description: Seansta olanları kanona ekler, NPC ajanlarına dağıtır, gönderileri akışa koyar
argument-hint: [bu seansta olanlar]
---

Yeni seans notları:

$ARGUMENTS

Şu sırayla ilerle:

1. `kanon.md`'yi oku. Notları yeni bir "Seans N" başlığıyla sona ekle; "halka açık" ve "sadece işin içindekiler" diye ayır. Sadece benim yazdığımı ekle, kendinden bir şey katma. Bir bilginin halka açık olup olmadığından emin değilsen bana sor.
2. `.claude/agents/` altındaki NPC'lerden hangilerinin bu olaylardan haberi olacağına karar ver.
3. O ajanları çağır. Her birine bu seansın olaylarını ve `data/gonderiler.json` sonundaki 15 gönderiyi ver. Önce ana gönderileri üret, sonra birbirlerine yanıt verebilsinler diye yanıtları.
4. Önerileri bana liste halinde göster. Onayladıklarımı ve düzelttiklerimi uygula, reddettiklerimi at.
5. Onaylananlara id (`s<seans>-<sıra>`) ve oyun içi `zaman` ver, `data/gonderiler.json` sonuna ekle.
6. `gorsel_prompt` olan gönderileri id'leriyle birlikte `gorsel-promptlari.md`'ye ekle.
7. Değişiklikleri git ile commit'le ve bana kısa bir özet ver.
