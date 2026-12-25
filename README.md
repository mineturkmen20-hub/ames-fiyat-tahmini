# Ames Konut Fiyatı Analizi

**R ile Veri Bilimi** dersi dönem projesi (2026–2027 Güz) · Mine Türkmen

Ames (Iowa) konut satış verisinde (De Cock, 2011) satış fiyatını belirleyen faktörleri inceleyen bir veri analizi projesi.

## Araştırma sorusu

Bir evin satış fiyatını en çok hangi özellikler (yaşam alanı, genel kalite, yapım yılı, mahalle) belirliyor ve bu ilişkiler mahalleye göre değişiyor mu?

## Klasör yapısı

| Klasör / dosya | İçerik |
|---|---|
| `Ames_Proje.Rmd` | Ana analiz dosyası (her adım burada) |
| `data/raw/` | Ham veri: `AmesHousing.csv` (2930 satış, 82 değişken) |
| `data/clean/` | Temizlenmiş veri (ön işleme sonrası) |
| `output/figures/` | Rapora ve videoya girecek grafikler |
| `R/` | Yardımcı R betikleri |

## Nasıl çalıştırılır

1. `ames-fiyat-tahmini.Rproj` dosyasını RStudio ile aç.
2. `Ames_Proje.Rmd` dosyasını aç ve **Knit → HTML** de.

## İlerleme

- [x] Adım 1 — Veriyi tanıma ve hipotezler
- [x] Adım 2 — Eksik veri analizi
- [x] Adım 3 — Aykırı değerler
- [x] Adım 4 — Keşifsel veri analizi
- [x] Adım 5 — Model
- [x] Adım 6 — Değerlendirme
- [ ] Adım 7 — Rapor ve video

## Sonuç

En başarılı model, log fiyatı hedef alan genişletilmiş doğrusal regresyon oldu: test kümesinde MAE ≈ 18.400 USD, MAPE ≈ %10,8, R² ≈ 0,90. Fiyatın en güçlü belirleyicisi genel kalite; yaşam alanı, yapım yılı ve mahalle de anlamlı etkiye sahip.

## Veri kaynağı

De Cock, D. (2011). Ames, Iowa: Alternative to the Boston Housing Data as an End of Semester Regression Project. *Journal of Statistics Education*, 19(3).
