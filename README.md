# qpAdm Studio

admixtools2 ile qpAdm, rotasyon, f-istatistikleri (f2/f3/f4), qpGraph ve FST analizleri için R/Shiny arayüzü. Geliştiren: mozy70.

## İndirme ve kurulum (Windows)

1. **Code → Download ZIP** ile dosyaları indirin.
2. Zip'i bir klasöre çıkarın (sağ tık → Tümünü ayıkla).
3. `qpAdm Studio BASLAT.bat` dosyasına çift tıklayın. R, paketler ve admixtools eksikse sırayla kurulur, ardından program tarayıcıda açılır.

RStudio ile elle kurulum ve kullanım ayrıntıları: `qpAdm Studio v6.7 Installation.txt` (Türkçe: bölüm A).

## v6.6 ve v6.7'de yeni

v6.7:
- İmpute VCF (.vcf / .vcf.gz, zip içinde de) ham kit gibi eklenir ve panele hizalı ek sete dönüşür; bölünmüş kayıtlardaki sahte REF düşer, GP eşiği ayarlanabilir (varsayılan 0,90).
- Aynı kişinin kitleri: yeni eklenen ham kit yüklü kitlerle karşılaştırılır (KING-robust phi); aynı kişiyse birleştirme sorulur.
- Akrabalık denetimi: qpAdm koşusunun başında modelin farklı poplarındaki bireyler karşılaştırılır (aynı kişi, 1. ve 2. derece; pseudo-haploid kopyalar); bulgu konsolda, RAW'da ve Excel'de.
- Koşu sürerken sekme kapanır ya da sayfa yenilenirse iş sürer; sayfa yeniden açılınca kaldığı yerden izlenir.

v6.6:
- AADR v66 TGENO (EIGENSTRAT) setleri dönüştürmeden kullanılır; sonuçlar aynı verinin PLINK setiyle birebir aynı. PLINK'e çevirmek artık gerekmez.
- EIGENSTRAT ve TGENO setleri ek set olabilir; ham kitler EIGENSTRAT / TGENO panele de dönüştürülür.
- AncestryDNA kitlerinde palindromik SNP (A/T, C/G) çağrıları atılır.
- f2 havuzlarına panel imzası ve admixtools sürümü yazılır; panel değişirse havuz yeniden hesaplanır.

## Dosyalar

- `qpAdm Studio v6.7.R`: program (tek dosya)
- `qpAdm Studio v6.7 Installation.R`: arayüz paketlerini kuran betik
- `qpAdm Studio v6.7 Installation.txt`: kurulum ve kullanım kılavuzu (TR/EN)
- `qpAdm Studio BASLAT.bat`: Windows için kolay kurulum ve başlatma

---

# qpAdm Studio (English)

R/Shiny GUI for qpAdm, rotation, f-statistics (f2/f3/f4), qpGraph and FST analyses with admixtools2. Developed by mozy70.

## Download and install (Windows)

1. Download the files with **Code → Download ZIP**.
2. Extract the zip to a folder (right-click → Extract All).
3. Double-click `qpAdm Studio BASLAT.bat`. It installs R, the packages and admixtools if they are missing, then opens the program in the browser.

Manual installation with RStudio and usage: `qpAdm Studio v6.7 Installation.txt` (English: section B).

## New in v6.6 and v6.7

v6.7:
- Imputed VCF (.vcf / .vcf.gz, also inside a zip) is added like a raw kit and converted into an extra set aligned to the panel; the fake REF of split records is dropped, the GP threshold is adjustable (default 0.90).
- Kits of the same person: a newly added raw kit is compared with the loaded kits (KING-robust phi); if it is the same person, merging is offered.
- Kinship check: at the start of a qpAdm run the individuals of different populations of the model are compared (same individual, first and second degree; pseudo-haploid copies); findings go to the console, RAW and Excel.
- If the tab is closed or the page reloaded during a run, the task continues and is followed from where it was when the page is opened again.

v6.6:
- AADR v66 TGENO (EIGENSTRAT) sets are used without conversion; results are identical to the PLINK set of the same data. Converting to PLINK is no longer needed.
- EIGENSTRAT and TGENO sets can be extra sets; raw kits are also converted to an EIGENSTRAT / TGENO panel.
- AncestryDNA kits: calls at palindromic SNPs (A/T, C/G) are dropped.
- f2 pools record the panel signature and the admixtools version; if the panel changes the pool is recomputed.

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
