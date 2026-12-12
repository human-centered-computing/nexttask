# NextTask · Kapsamlı görev atama ve tamamlanma kanıtı

[English](WORKFLOW.md) · [Türkçe](WORKFLOW.tr.md) · [Modül sayfası](../README.tr.md)

Önerilen iş akışı. Bu depo belge aşamasındadır; çalışan hizmeti, otomasyonu veya üretim dağıtımını doğrulamaz.

![Kapsamlı görev atama ve tamamlanma kanıtı](../assets/workflow.tr.svg)

## Adımlar

1. Onaylı işi, karşılık gelen proje sürümünü, kapsamı ve beklenen sonucu doğrula.
2. İşi küçük adımlara ayır; sorumlu önerisi, bağımlılıklar, hedef tarih ve gerekli kanıtı yaz. Sorumlu önerisi atama değildir.
3. Fiilî atamayı yalnızca doğrulanmış insan rolü ve kapsamıyla kaydet. Sorumluyu değiştirebilen ve görevi kapatabilen rolleri belirt.
4. İlerlemeyi, engelleri ve kanıtı tam göreve bağla. Değişen kapsamı onaylı işi sessizce düzenlemek yerine yeniden incelemeye gönder.
5. Görevi kapatmadan önce bitirme kanıtını ve kapatma yetkisini doğrula. Önceki durumu ve yeniden açma gerekçesini koru.

## Durma koşulu

Güncel yetki yoksa kişiye görev atama ya da görevi kapatma. Kanıt eksikse açık ya da inceleme bekliyor durumunda tut.

## Önerilen kabul kontrolleri

- Plan üretmek, önerilen kişiye görev atamaz.
- Engellenmiş bağımlılık yalnızca ilgili adımı durdurur.
- Gerekli kanıt ve yetki yoksa görev kapatılamaz.

İncelenen kaynak: [`main` README](https://github.com/human-centered-computing/nexttask/blob/dae7b518195c94454790fe46facc0f358c9cdb9a/README.md) · [NextHumanAI](https://github.com/human-centered-computing/nexthumanai/tree/main/Modules/NextTask).
