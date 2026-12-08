# qpAdm Studio

admixtools2 ile qpAdm, rotasyon, f-istatistikleri (f2/f3/f4), qpGraph ve FST analizleri için R/Shiny arayüzü. Geliştiren: mozy70.

## İndirme ve kurulum (Windows)

1. **Code → Download ZIP** ile dosyaları indirin.
2. Zip'i bir klasöre çıkarın (sağ tık → Tümünü ayıkla).
3. `qpAdm Studio BASLAT.bat` dosyasına çift tıklayın. R, paketler ve admixtools eksikse sırayla kurulur, ardından program tarayıcıda açılır.

RStudio ile elle kurulum ve kullanım ayrıntıları: `qpAdm Studio v6.9 Installation.txt` (Türkçe: bölüm A).

## v6.8 ve v6.9'da yeni

v6.9:
- Ek setli koşularda bellek ve disk denetimi: panel bir kez, akışla taranır (büyük panellerde bütün matris belleğe alınmaz); Panel sekmesinde bellek bütçesi, önbellek disk sınırı ve tarama süre sınırı ayarları.
- Panelde bilinmeyen ("0") allel olan SNP'lerde ek setlerle allel uzlaşması iki hesap yolunda da aynı kuralla, set sırasından bağımsız; ek sette yinelenen SNP kimlikleri kullanılmaz.
- Aynı birey bir analizde birden fazla popta olamaz (koşu başlamaz, ileti bireyi ve etiketleri söyler). "Kapsama göre süz" ve "bireyleri çıkar" etiketleri asıl etiketten birey almayan kopyalardır; etiket penceresinde "Modelde" kutucuklarıyla birey seçimi.
- Kapsam = aktif panelle uyumlu, bireyde çağrılı otozomal SNP sayısı; ek setlerde analizin SNP kabul kuralıyla sayılır. Kapsam hesabı analiz sürerken durur, sonra kaldığı yerden sürer; kapsamı bilinmeyen bireyler uyarıyla gösterilir ve çıktılara yazılır.
- Panel sekmesinde "Örnek bilgisi ve kapsam" anahtarı (varsayılan açık). Kapatılırsa .anno okunmaz ve kapsam hesaplanmaz; çalışmayacak özellikler kapatırken listelenir, analizler etkilenmez. Panelin kapsam önbelleği .bim / .snp dosyasına bağlıdır; v6.9'un ilk açılışında panel kapsamı arka planda bir kez yeniden hesaplanır.
- Düzeltmeler: Windows'ta ek setle genotip kipli analizler (karışım f3, genotip kipli f4/D ve f4-oranı, qpGraph genotip kipi, FST) "Unexpected bed file size!" hatası veriyordu; dört ve daha fazla ek sette set tablosu hatası.
- Sanal birleştirme gerçek veride PLINK ile diskte birleştirilmiş kopyayla karşılaştırıldı: frekanslar, f2 / f3 / f4, qpAdm ve FST aynı.

v6.8:
- Örnek bilgi penceresi: birey ya da etiket adının yanındaki "i" ile .anno / Poseidon .janno bilgileri (tarih, yer, ASSESSMENT, haplogruplar, yayın, SNP sayısı) ve haritada konumlar; tarih Full Date'teki gibi, ortalama BP ile uyuşmadığında nötr not (doğrudan 14C'de IntCal20 kalibrasyonuyla).
- Kapsam (SNP sayısı) seçim listelerinde; Model'de bireyde en az SNP eşiği; "Kapsama göre süz" ile eşik ya da en yüksek N bireyden kalıcı sanal etiket.
- Ek setler f2, f3, f4/D, f4-oranı, qpGraph, FST ve Panel'de de kullanılır; panel ve ek set bireylerinden karışık pop.
- Ek set koşularında birey başına önbellek (PLINK / paketli GENO panel) ve daha hızlı TGENO okuyucusu; program meşgulken üstte o an yapılan iş ve geçen süre.
- Akrabalık denetimi Model'de anahtarla; "Programı kapat" biriken koşuları saklamayı sorar, saklananlar sonraki açılışta geri gelir.

## Dosyalar

- `qpAdm Studio v6.9.R`: program (tek dosya)
- `qpAdm Studio v6.9 Installation.R`: arayüz paketlerini kuran betik
- `qpAdm Studio v6.9 Installation.txt`: kurulum ve kullanım kılavuzu (TR/EN)
- `qpAdm Studio BASLAT.bat`: Windows için kolay kurulum ve başlatma
- `intcal20.14c`: IntCal20 kalibrasyon eğrisi (Reimer ve ark. 2020); programın yanında durmalı

---

# qpAdm Studio (English)

R/Shiny GUI for qpAdm, rotation, f-statistics (f2/f3/f4), qpGraph and FST analyses with admixtools2. Developed by mozy70.

## Download and install (Windows)

1. Download the files with **Code → Download ZIP**.
2. Extract the zip to a folder (right-click → Extract All).
3. Double-click `qpAdm Studio BASLAT.bat`. It installs R, the packages and admixtools if they are missing, then opens the program in the browser.

Manual installation with RStudio and usage: `qpAdm Studio v6.9 Installation.txt` (English: section B).

## New in v6.8 and v6.9

v6.9:
- Memory and disk control in extra-set runs: the panel is scanned once, as a stream (the whole matrix is not held in memory on large panels); memory budget, cache disk limit and scan time limit settings on the Panel tab.
- On SNPs with an unknown ("0") panel allele, alleles are reconciled with the extra sets by the same rule in both computation paths, independent of the set order; duplicate SNP IDs in an extra set are not used.
- The same individual cannot be in more than one population of an analysis (the run does not start; the message names the individual and the labels). "Filter by coverage" and "remove individuals" labels are copies that do not take individuals away from the original label; individuals can be picked with the "In model" boxes of the label window.
- Coverage = the number of autosomal SNPs called in the individual and compatible with the active panel; for extra sets it is counted by the SNP acceptance rule of the analysis. The coverage calculation pauses while an analysis runs and resumes afterwards; individuals with unknown coverage are shown with a warning and written to the outputs.
- "Sample info and coverage" switch on the Panel tab (on by default). When it is off, .anno is not read and coverage is not computed; the features that stop working are listed when turning it off, and analyses are not affected. The panel's coverage cache is tied to its .bim / .snp file; on the first start of v6.9 the panel's coverage is recomputed once in the background.
- Fixes: on Windows, genotype-mode analyses with extra sets (admixture f3, genotype-mode f4/D and f4-ratio, qpGraph genotype mode, FST) stopped with "Unexpected bed file size!"; the set table error with four or more extra sets.
- The virtual merge was checked on real data against a copy merged on disk with PLINK: frequencies, f2 / f3 / f4, qpAdm and FST are identical.

v6.8:
- Sample information window: an "i" next to individual and label names shows .anno / Poseidon .janno information (date, place, ASSESSMENT, haplogroups, publication, SNP count) and the locations on a map; dates as given in Full Date, with a neutral note when they do not match the mean BP (with the IntCal20 calibration for direct 14C dates).
- Coverage (SNP count) in the selection lists; a minimum-SNPs-per-individual threshold on the Model tab; "Filter by coverage" makes a permanent virtual label by threshold or top N individuals.
- Extra sets also work in f2, f3, f4/D, f4-ratio, qpGraph, FST and Panel; mixed populations of panel and extra-set individuals.
- Per-individual cache for extra-set runs (PLINK / packed GENO panels) and a faster TGENO reader; while the program is busy the top bar shows the current job and the elapsed time.
- Kinship check by a switch on the Model tab; "Close the program" offers to keep queued runs, which come back at the next start.

## Files

- `qpAdm Studio v6.9.R`: the program (single file)
- `qpAdm Studio v6.9 Installation.R`: installs the interface packages
- `qpAdm Studio v6.9 Installation.txt`: installation and user guide (TR/EN)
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
