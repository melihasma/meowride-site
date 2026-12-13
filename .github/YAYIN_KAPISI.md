# Yayın kapısı kuralı (meowride-site)

**Bu repoda `main`'e birleşmek = canlıya çıkmak.** GitHub Pages birleşme anında yayınlar. Bu yüzden birleştirme bir yayın kararıdır.

## Kurallar
1. **Her PR taslak (draft) açılır.** Birleştirmeyi yalnız Melih yapar.
2. **Her PR gövdesinde şu satır olur:** `Şimdi birleşebilir mi: evet` ya da `Şimdi birleşebilir mi: hayır, <koşul>`.
3. **Hayırsa:** PR taslak kalır, başlığa `BEKLE` yazılır, "hazır" yapılmaz, birleştirme kartı çıkmaz. Koşul sağlanınca satır "evet" yapılır.
4. **Gizlilik, KVKK, reklam, satın alma, izin (ATT) metinleri yalnız o davranış oyunun oyunculara çıkan son build'inde gerçekten varken** birleşir. Metin build'den önce yazılabilir (taslak PR), ama canlıya build'le birlikte ya da sonra girer. Tersi de geçerli: build'de olan bir veri kullanımı metinde yoksa metin hemen düzeltilir.
5. **Birleşmeden önce dört soru** (cevaplar PR gövdesinde, kanıtla):
   - Dışarıdan görünür mü? (Evet, bu repo hep görünür.)
   - Son build'de bugün doğru mu? (Hangi build, hangi davranış.)
   - En erken tarih/koşul sağlandı mı? (Studio `is_listesi.json` `en_erken`/`kosul`.)
   - Geri alma yolu ne? (Önceki commit'e dönüş PR'ı; hangi commit.)
6. Çok dilli metinlerde (TR, EN, FR) okunmamış bir dil canlıya girmez.

Kaynak: ai-product-studio `CLAUDE.md` §2d (13 Ara 2026; olay: reklamlı gizlilik metni, oyunda reklam yokken birleşti).
