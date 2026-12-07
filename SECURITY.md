# Güvenlik Politikası / Security Policy

*[English version follows below / İngilizce metin aşağıda yer almaktadır]*

---

## 🇹🇷 Türkçe

Bu politika, Dikkan Gemi ve Endüstriyel Vana San. Tic. A.Ş. (“Dikkan”) GitHub organizasyonundaki tüm depolar için geçerlidir. Bir depo kendi `SECURITY.md` dosyasını içeriyorsa o depo için kendi dosyası geçerlidir.

### 1. Desteklenen Sürümler
Dikkan uygulamalarında yalnızca güncel sürüm canlıda çalışır. Güvenlik yamaları yalnızca bu sürüme uygulanır.

| Sürüm / Dal | Destek Durumu |
| ----------- | ------------- |
| `main` dalı ve canlıdaki güncel sürüm | :white_check_mark: Destekleniyor (güvenlik yamaları uygulanır) |
| Önceki sürümler ve diğer dallar | :x: Desteklenmiyor (güncel sürüme geçilmelidir) |

### 2. Güvenlik Açığı Bildirimi
Yazılım geliştirme ve zafiyet yönetimi süreçlerimiz **ISO/IEC 27001:2022** Bilgi Güvenliği Yönetim Sistemi ile uyumlu olarak yürütülmektedir (Ek A 5.24–5.26 Olay Yönetimi, 8.8 Teknik Zafiyet Yönetimi, 8.29 Güvenlik Testleri).

**Güvenlik açıklarını herkese açık GitHub Issues, Pull Request veya tartışma alanlarında PAYLAŞMAYINIZ.**

Bildirim kanalları:
* **E-posta:** `security@dikkan.com`
* **Konu başlığı:** `[SECURITY] [Depo Adı] - Kısa Zafiyet Özeti`
* **Dikkan çalışanları:** Yukarıdaki adrese ek olarak Bilgi Teknolojileri birimine iç talep kaydı açabilir.

Bildiriminize ekleyiniz:
1. Zafiyetin türü (ör. Yetkisiz Erişim, SQL Injection, XSS, Kimlik Doğrulama Hatası, Sır Sızıntısı).
2. Etkilenen depo, modül, uç nokta (endpoint), sürüm veya dosya yolu.
3. Tekrarlanabilmesi için adım adım yönergeler (Proof of Concept / PoC).
4. Olası iş ve veri etkisi.

### 3. Yanıt ve Çözüm Süreleri (SLA)
* **İlk geri bildirim:** Bildirim en geç **2 iş günü** içinde kayıt altına alınır ve size dönüş yapılır.
* **Sınıflandırma:** Bulgular **CVSS v3.1 veya v4.0** skoruna göre önceliklendirilir.
* **Hedef giderme süreleri** (sınıflandırmadan itibaren):

| Önem Derecesi | CVSS | Hedef Süre |
| ------------- | ---- | ---------- |
| Kritik | 9.0–10.0 | 7 gün |
| Yüksek | 7.0–8.9 | 30 gün |
| Orta | 4.0–6.9 | 90 gün |
| Düşük | 0.1–3.9 | 180 gün |

* **Doğrulama:** Yamalar yayına alınmadan önce kod incelemesinden ve gerektiğinde sızma testi yeniden doğrulamasından (retest) geçirilir.
* Hedef süre içinde giderilemeyen bulgular için geçici önlem uygulanır ve risk kabulü kayıt altına alınır.

### 4. Sızmış Sır (Parola, Token, Anahtar)
Bir depoda, commit geçmişinde veya dokümanda parola, API anahtarı, token veya bağlantı bilgisi görürseniz bunu **kullanmayınız**. Derhal `security@dikkan.com` adresine bildiriniz. İlgili sır önce iptal edilip yenilenir, ardından geçmiş temizliği değerlendirilir.

### 5. Sızma Testi ve Etik Kurallar
* Dikkan'ın **yazılı izni** ve tanımlı kapsamı (scope) dışında aktif sızma testi, otomatik tarama, servis dışı bırakma (DoS/DDoS), veri sızdırma veya sosyal mühendislik faaliyeti yürütülmesi yasaktır.
* Yetkili sızma testlerinde kapsam, test penceresi ve iletişim kişileri önceden yazılı olarak belirlenir. Bulgular yalnızca güvenli kanaldan teslim edilir, giderilen bulgular yeniden test edilir.
* **Kişisel veriler (KVKK):** Test veya inceleme sırasında kişisel veriye erişirseniz işlemi durdurunuz. Veriyi kopyalamayınız, saklamayınız ve paylaşmayınız. Durumu derhal bildiriniz.
* Bu kurallara uyularak, verilere zarar vermeden ve üçüncü tarafların gizliliğini ihlal etmeden yapılan iyi niyetli bildirimler gizlilik esasıyla değerlendirilir.

---

## 🇬🇧 English

This policy applies to all repositories in the GitHub organization of Dikkan Gemi ve Endüstriyel Vana San. Tic. A.Ş. (“Dikkan”). If a repository contains its own `SECURITY.md`, that file takes precedence for that repository.

### 1. Supported Versions
Only the current version of each Dikkan application runs in production. Security fixes are applied to that version only.

| Version / Branch | Supported |
| ---------------- | --------- |
| `main` branch and current production version | :white_check_mark: Supported (security fixes applied) |
| Previous versions and other branches | :x: Unsupported (upgrade to the current version) |

### 2. Reporting a Vulnerability
Our software development and vulnerability management processes are operated in alignment with **ISO/IEC 27001:2022** (Annex A 5.24–5.26 Incident Management, 8.8 Management of Technical Vulnerabilities, 8.29 Security Testing).

**Please DO NOT report security vulnerabilities through public GitHub Issues, Pull Requests, or discussions.**

Reporting channels:
* **Email:** `security@dikkan.com`
* **Subject line:** `[SECURITY] [Repository Name] - Brief Summary`
* **Dikkan employees:** In addition to the address above, you may open an internal request with the IT department.

Please include:
1. Type of vulnerability (e.g., Broken Access Control, SQL Injection, XSS, Authentication Bypass, Secret Exposure).
2. Affected repository, component, API endpoint, version, or file path.
3. Step-by-step instructions to reproduce (Proof of Concept / PoC).
4. Potential business and data impact.

### 3. Response & Remediation Timeline (SLA)
* **Acknowledgment:** Reports are logged and acknowledged within **2 business days**.
* **Triage:** Findings are prioritized using **CVSS v3.1 or v4.0** scores.
* **Target remediation times** (from triage):

| Severity | CVSS | Target |
| -------- | ---- | ------ |
| Critical | 9.0–10.0 | 7 days |
| High | 7.0–8.9 | 30 days |
| Medium | 4.0–6.9 | 90 days |
| Low | 0.1–3.9 | 180 days |

* **Verification:** Fixes pass code review and, where applicable, penetration test re-validation (retest) before release.
* Where a finding cannot be fixed within the target time, compensating controls are applied and the risk acceptance is recorded.

### 4. Exposed Secrets (Passwords, Tokens, Keys)
If you see a password, API key, token, or connection string in a repository, its commit history, or its documentation, **do not use it**. Report it immediately to `security@dikkan.com`. The secret is revoked and rotated first; history cleanup is evaluated afterwards.

### 5. Penetration Testing & Rules of Engagement
* Active penetration testing, automated scanning, denial-of-service (DoS/DDoS), data exfiltration, or social engineering against Dikkan systems is prohibited without Dikkan's **prior written authorization** and a defined scope.
* For authorized penetration tests, scope, test window, and points of contact are agreed in writing in advance. Findings are delivered only through a secure channel, and remediated findings are retested.
* **Personal data (KVKK / GDPR):** If you access personal data during testing or research, stop immediately. Do not copy, retain, or share the data, and report the incident right away.
* Good-faith reports that follow these rules, cause no damage to data, and respect third-party privacy will be handled confidentially.
