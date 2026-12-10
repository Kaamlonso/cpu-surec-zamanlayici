# CPU Süreç Zamanlayıcı Simülasyonu

Algoritma ve Programlama dersi grup ödevi. Aynı süreç listesini **FCFS**, **SJF (kesintisiz)** ve **Round Robin** algoritmalarıyla çalıştıran, her biri için Gantt şeması, sonuç tablosu ve ortalamaları yazdıran, sonunda üç algoritmayı karşılaştıran bir C programıdır.

**Üyeler:** Çağdaş Yalın, Yunus Kaan Uçarkaya, Kaan Nafi Demir

## Özellikler

- Süreç sayısı, quantum, geliş zamanı ve CPU süreleri çalışma sırasında ekrandan sorulur (`printf` / `scanf`); girişler aralık kontrolünden geçer.
- Her algoritma için Gantt şeması: `[P1 0-8]` biçiminde, boşta blokları `[BOS 18-20]`, satırda en fazla 6 blok.
- Sonuç tablosu: numara, geliş, CPU süresi, bitiş, dönüş ve bekleme süreleri.
- Ortalama bekleme ve dönüş süresi (virgülden sonra 2 basamak) ile bağlam değişimi sayısı.
- Karşılaştırma: üç algoritmanın ortalama bekleme süreleri yan yana yazılır, en düşük belirtilir.

## Kısıtlar

- Yalnızca `stdio.h` kullanılır.
- `struct`, `malloc` ve `free` kullanılmaz; veriler sabit boyutlu **paralel dizilerde** tutulur (`gelis[]`, `cpu[]`, `kalan[]`, `bitis[]`).
- Sayaçlar ve ortak diziler global değişkendir.

## Derleme ve çalıştırma

```bash
gcc -o cpu_zamanlayici cpu_zamanlayici.c
./cpu_zamanlayici
```

Windows PowerShell'de çalıştırmak için: `.\cpu_zamanlayici`

Girdiyi elle yazmak yerine dosyadan vermek için (biçim: `n quantum`, sonra her süreç için `gelis cpu`):

```bash
./cpu_zamanlayici < girdi.txt
```

### Girdi sınırları

| Değer | Aralık |
|---|---|
| Süreç sayısı | 1 - 3 |
| Quantum | 1 - 100 |
| Geliş zamanı | 0 - 1000 |
| CPU süresi | 1 - 20 |

## Örnek

`girdi.txt` (3 süreç, quantum 3):

```
3 3
0 8
1 9
2 4
```

Çıktıdan bir bölüm (FCFS):

```
==== 1) FCFS ====
Gantt:
[P1 0-8] [P2 8-17] [P3 17-21]

No  Gelis  CPU  Bitis  Donus  Bekleme
P1      0    8      8      8        0
P2      1    9     17     16        7
P3      2    4     21     19       15

Ortalama bekleme : 7.33
Ortalama donus   : 14.33
Baglam degisimi  : 2
```

Üç algoritmanın karşılaştırması:

| Algoritma | Ortalama bekleme | Ortalama dönüş | Bağlam değişimi |
|---|---|---|---|
| FCFS | 7.33 | 14.33 | 2 |
| SJF | 5.67 | 12.67 | 2 |
| Round Robin (q=3) | 10.33 | 17.33 | 7 |

En düşük ortalama bekleme: **SJF**.

## Algoritmalar ve kurallar

- **FCFS:** Süreçler geliş zamanına göre sıralanır (eşitlikte küçük numara önce) ve kesintisiz çalışır.
- **SJF (kesintisiz):** CPU boşaldığında gelmiş ve bitmemiş süreçlerden CPU süresi en kısa olan seçilir. Eşitlikte geliş zamanı erken olan, o da eşitse numarası küçük olan seçilir.
- **Round Robin:** Süreçler P1..Pn sırasıyla dolaşılır; sırası gelen süreç gelmiş ve bitmemişse en fazla quantum kadar çalışır. Bir turda hiçbir süreç çalışmadıysa boşta kuralı uygulanır ve yeni tur P1'den başlar. Gerçek işletim sistemlerindeki bekleme kuyruğu yerine bu basitleştirilmiş kural kullanılır.
- **Boşta kuralı:** Gelmiş süreç yoksa saat, bitmemiş süreçlerin en erken geliş zamanına ilerler ve `BOS` bloğu eklenir.
- **Bağlam değişimi:** Bir süreç bloğu, önceki süreç bloğundan farklı bir sürece aitse sayaç artar. İlk süreç ve `BOS` blokları sayılmaz.
- **Karşılaştırmada eşitlik:** Sıradaki ilk algoritma (FCFS, SJF, Round Robin) seçilir.

## Kodun yapısı

| Fonksiyon | Görevi |
|---|---|
| `sayiOku`, `girdiOku` | Ekrana soru yazıp girdileri okur ve denetler |
| `sistemSifirla` | Her algoritmadan önce `kalan`, `bitis` ve sayaçları sıfırlar |
| `fcfsSiraOlustur`, `fcfs` | FCFS sıralaması ve çalıştırma |
| `sjf` | Kesintisiz SJF |
| `roundRobin` | Round Robin |
| `enErkenGelis` | Boşta kaldığında saatin ilerleyeceği anı bulur |
| `gantEkle`, `gantYazdir` | Gantt bloklarını ekler, bağlam değişimini sayar ve yazdırır |
| `tabloYazdir`, `ortalamalar` | Sonuç tablosu ve ortalamalar (pointer parametrelerle iki sonuç) |
| `calistirmaNo` | `static` yerel değişken örneği |
| `raporYaz`, `karsilastir` | Çıktı ve karşılaştırma |

## Ödevin C kavramları

- **Global / lokal değişken:** Sayaçlar ve Gantt dizileri global, `ortDon` gibi geçici değişkenler yereldir.
- **Değerle / adresle aktarım:** `gantEkle(i, t, ...)` değerle, `ortalamalar(ortBek, &ortDon)` adresle çalışır.
- **Pointer ile çoklu sonuç:** `ortalamalar()` ortalama bekleme ve dönüş süresini pointer parametrelerle verir.
- **Dizilerin adresle geçmesi:** `fcfsSiraOlustur(sira)` çağıranın dizisini doldurur.
- **`static` değişken:** `calistirmaNo()` içindeki `sayac`, kapsamı fonksiyonla sınırlı ama ömrü program boyunca süren bir değişkendir.
- **Paralel diziler:** Aynı indeks aynı süreci gösterir; `gelis[]` ve `cpu[]` hiç değişmez.
