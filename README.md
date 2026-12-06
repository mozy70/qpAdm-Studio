# qpAdm Studio

admixtools2 ile qpAdm, rotasyon, f-istatistikleri (f2/f3/f4), qpGraph ve FST analizleri için R/Shiny arayüzü. Geliştiren: mozy70.

## İndirme ve kurulum (Windows)

1. **Code → Download ZIP** ile dosyaları indirin.
2. Zip'i bir klasöre çıkarın (sağ tık → Tümünü ayıkla).
3. `qpAdm Studio BASLAT.bat` dosyasına çift tıklayın. R, paketler ve admixtools eksikse sırayla kurulur, ardından program tarayıcıda açılır.

RStudio ile elle kurulum ve kullanım ayrıntıları: `qpAdm Studio v6.8 Installation.txt` (Türkçe: bölüm A).

## v6.7 ve v6.8'de yeni

v6.8:
- Örnek bilgi penceresi: birey ya da etiket adının yanındaki "i" ile .anno / Poseidon .janno bilgileri (tarih, yer, ASSESSMENT, haplogruplar, yayın, SNP sayısı) ve haritada konumlar; tarih Full Date'teki gibi, ortalama BP ile uyuşmadığında nötr not (doğrudan 14C'de IntCal20 kalibrasyonuyla).
- Kapsam (SNP sayısı) seçim listelerinde; Model'de bireyde en az SNP eşiği; "Kapsama göre süz" ile eşik ya da en yüksek N bireyden kalıcı sanal etiket.
- Ek setler f2, f3, f4/D, f4-oranı, qpGraph, FST ve Panel'de de kullanılır; panel ve ek set bireylerinden karışık pop.
- Ek set koşularında birey başına önbellek (PLINK / paketli GENO panel) ve daha hızlı TGENO okuyucusu; program meşgulken üstte o an yapılan iş ve geçen süre.
- Akrabalık denetimi Model'de anahtarla; "Programı kapat" biriken koşuları saklamayı sorar, saklananlar sonraki açılışta geri gelir.

v6.7:
- İmpute VCF (.vcf / .vcf.gz, zip içinde de) ham kit gibi eklenir ve panele hizalı ek sete dönüşür; bölünmüş kayıtlardaki sahte REF düşer, GP eşiği ayarlanabilir (varsayılan 0,90).
- Aynı kişinin kitleri: yeni eklenen ham kit yüklü kitlerle karşılaştırılır (KING-robust phi); aynı kişiyse birleştirme sorulur.
- Akrabalık denetimi: qpAdm koşusunun başında modelin farklı poplarındaki bireyler karşılaştırılır (aynı kişi, 1. ve 2. derece; pseudo-haploid kopyalar); bulgu konsolda, RAW'da ve Excel'de.
- Koşu sürerken sekme kapanır ya da sayfa yenilenirse iş sürer; sayfa yeniden açılınca kaldığı yerden izlenir.

## Dosyalar

- `qpAdm Studio v6.8.R`: program (tek dosya)
- `qpAdm Studio v6.8 Installation.R`: arayüz paketlerini kuran betik
- `qpAdm Studio v6.8 Installation.txt`: kurulum ve kullanım kılavuzu (TR/EN)
- `qpAdm Studio BASLAT.bat`: Windows için kolay kurulum ve başlatma
- `intcal20.14c`: IntCal20 kalibrasyon eğrisi (Reimer ve ark. 2020); programın yanında durmalı

---

# qpAdm Studio (English)

R/Shiny GUI for qpAdm, rotation, f-statistics (f2/f3/f4), qpGraph and FST analyses with admixtools2. Developed by mozy70.

## Download and install (Windows)

1. Download the files with **Code → Download ZIP**.
2. Extract the zip to a folder (right-click → Extract All).
3. Double-click `qpAdm Studio BASLAT.bat`. It installs R, the packages and admixtools if they are missing, then opens the program in the browser.

Manual installation with RStudio and usage: `qpAdm Studio v6.8 Installation.txt` (English: section B).

## New in v6.7 and v6.8

v6.8:
- Sample information window: an "i" next to individual and label names shows .anno / Poseidon .janno information (date, place, ASSESSMENT, haplogroups, publication, SNP count) and the locations on a map; dates as given in Full Date, with a neutral note when they do not match the mean BP (with the IntCal20 calibration for direct 14C dates).
- Coverage (SNP count) in the selection lists; a minimum-SNPs-per-individual threshold on the Model tab; "Filter by coverage" makes a permanent virtual label by threshold or top N individuals.
- Extra sets also work in f2, f3, f4/D, f4-ratio, qpGraph, FST and Panel; mixed populations of panel and extra-set individuals.
- Per-individual cache for extra-set runs (PLINK / packed GENO panels) and a faster TGENO reader; while the program is busy the top bar shows the current job and the elapsed time.
- Kinship check by a switch on the Model tab; "Close the program" offers to keep queued runs, which come back at the next start.

v6.7:
- Imputed VCF (.vcf / .vcf.gz, also inside a zip) is added like a raw kit and converted into an extra set aligned to the panel; the fake REF of split records is dropped, the GP threshold is adjustable (default 0.90).
- Kits of the same person: a newly added raw kit is compared with the loaded kits (KING-robust phi); if it is the same person, merging is offered.
- Kinship check: at the start of a qpAdm run the individuals of different populations of the model are compared (same individual, first and second degree; pseudo-haploid copies); findings go to the console, RAW and Excel.
- If the tab is closed or the page reloaded during a run, the task continues and is followed from where it was when the page is opened again.

## Files

- `qpAdm Studio v6.8.R`: the program (single file)
- `qpAdm Studio v6.8 Installation.R`: installs the interface packages
- `qpAdm Studio v6.8 Installation.txt`: installation and user guide (TR/EN)
- `qpAdm Studio BASLAT.bat`: easy installation and start on Windows
- `intcal20.14c`: IntCal20 calibration curve (Reimer et al. 2020); keep it next to the program

---

## Lisans / License

Telif Hakkı (C) 2026 mozy70

Bu program özgür yazılımdır: Free Software Foundation tarafından yayımlanan GNU Genel Kamu Lisansı sürüm 3 hükümlerine ve aşağıdaki ek şartlara uygun olarak yeniden dağıtılabilir ve/veya değiştirilebilir. Program HİÇBİR GARANTİ OLMAKSIZIN dağıtılmaktadır; ayrıntılar için GNU Genel Kamu Lisansı'na bakınız (`LICENSE`).

GNU GPL v3 madde 7 uyarınca ek şartlar:
(b) "qpAdm Studio by mozy70" yazar atfı, kaynak dosyalarda ve bu programı ya da değiştirilmiş bir sürümünü içeren her eserin gösterdiği yasal bildirimlerde korunmalıdır.
(c) Değiştirilmiş sürümler orijinalden farklı olduğu makul biçimde belirtilerek işaretlenmeli ve orijinal sürüm olarak sunulmamalıdır.

Copyright (C) 2026 mozy70

This program is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License version 3 as published by the Free Software Foundation, with the additional terms below. This program is distributed WITHOUT ANY WARRANTY; see the GNU General Public License for details (`LICENSE`).

Additional terms under GNU GPL v3 section 7:
(b) The author attribution "qpAdm Studio by mozy70" must be preserved in the source files and in the Appropriate Legal Notices displayed by any work containing this program or a modified version of it.
(c) Modified versions must be marked in reasonable ways as different from the original version and must not be presented as the original.
