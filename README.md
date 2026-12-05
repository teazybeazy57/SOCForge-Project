# SOCForge-Project: Red Team ve Purple Team Siber Güvenlik Laboratuvarı

SOCForge, Oğuz Kaan Duran, Arda ve Çağrı tarafından kurgulanan ve hayata geçirilen uygulamalı bir Mor Takım (Purple Team) siber güvenlik simülasyon projesidir. Projenin temel amacı, izole bir sanal ağ üzerinde gerçek dünyadaki saldırı tekniklerini adım adım uygulamak ve bu saldırıların savunma sistemleri (Wazuh SIEM) tarafından ne ölçüde yakalandığını ölçmektir.

Geleneksel sızma testlerinden farklı olarak bu çalışmada saldırı ve savunma ekipleri birbirinden kopuk ilerlememiştir. Red Team tarafında gerçekleştirilen her ağ taraması, parola saldırısı ve sistem keşfi sonrasında hedef sunucudaki log kayıtları incelenmiş, alarm üretmeyen kör noktalar tespit edilerek savunma mimarisi güçlendirilmiştir.

## Ekip ve Görev Dağılımı

Projede saldırı simülasyonları ve ağ trafiği analizleri Oğuz Kaan Duran tarafından Kali Linux ortamında yürütülmüş, hedef sunucu yönetimi, Wazuh SIEM kurulumu ve log korelasyonu ise ekip arkadaşları Arda ve Çağrı ile koordineli şekilde gerçekleştirilmiştir.

## Laboratuvar Mimarisi

Test ortamı, dış internete kapalı ve uçtan uca şifreli Tailscale sanal özel ağı (VPN) üzerine kurulmuştur. Saldırgan makine olarak Kali Linux Rolling (100.89.183.64) kullanılırken, hedef ve izleme sunucusu olarak üzerinde OpenSSH (22/tcp) ve Wazuh Manager / OpenSearch Dashboard (443/tcp) servisleri çalışan Ubuntu Server 24.04 LTS (100.87.175.60) konumlandırılmıştır.

## Projenin Kanıtladığı Temel Bulgular

Çalışma sonucunda uçtan uca bir saldırı zincirinin dış ağ keşfinden sistem içi bilgi toplamaya kadar nasıl ilerlediği canlı ortamda gösterilmiştir. Başarısız SSH oturum açma ve kaba kuvvet denemelerinin hedef sunucudaki kimlik doğrulama kayıtlarına (auth.log) yansıyarak Wazuh üzerinde Rule ID 5710 ve Rule ID 5716 alarmlarını gerçek zamanlı tetiklediği doğrulanmıştır.

Bununla birlikte projenin en kritik teknik bulgusu olarak, geçerli bir oturum açıldıktan sonra çalıştırılan sistem keşif komutlarının standart kimlik doğrulama günlüklerine düşmediği görülmüştür. Bu durum, oturum sonrası saldırı hareketlerinin (post-exploitation) yakalanabilmesi için Linux sistemlerde auditd tabanlı süreç izleme kurallarının aktif edilmesinin zorunlu olduğunu kanıtlamıştır.

## Uygulanan Saldırı Aşamaları ve Teknik İnceleme

### 1. Ağ Keşfi ve Paket Analizi (Nmap ve Wireshark)
Hedef sunucunun dış dünyaya açık servis yüzeyini çıkarmak için Nmap ile SYN ve servis sürüm taramaları yapılmıştır. Tarama sırasında oluşan ağ trafiği Wireshark üzerinden paket seviyesinde incelenmiş, açık olan 22 ve 443 numaralı portların SYN-ACK bayrağıyla yanıt verdiği, kapalı portların ise RST-ACK paketi döndürdüğü doğrulanmıştır. Bu aşama MITRE ATT&CK çerçevesinde T1595 ve T1046 tekniklerine karşılık gelmektedir.

    nmap -sS -sV -p 22,443 100.87.175.60

### 2. Manuel Servis ve Banner Doğrulaması (Netcat)
Otomatik tarama araçlarının çıktısını teyit etmek amacıyla Netcat kullanılarak hedef portlara doğrudan soket bağlantısı kurulmuştur. OpenSSH servisinin sunduğu protokol sürüm bilgisi (banner) manuel olarak okunmuş, kimlik doğrulama tamamlanmadan kapatılan bağlantıların hedef sistem loglarında pre-auth kapanış izi bıraktığı gözlemlenmiştir.

    nc -nv 100.87.175.60 22

### 3. Kimlik Bilgisi Kaba Kuvvet Testi (Hydra)
SSH servisinin parola saldırılarına karşı dayanıklılığını ölçmek ve SIEM tarafındaki alarm mekanizmasını tetiklemek için Hydra ile sözlük tabanlı kaba kuvvet denemeleri yapılmıştır. Ardışık hatalı giriş denemeleri hedef sunucuda T1110.001 (Brute Force) tekniği kapsamında yakalanarak Wazuh paneline uyarı düşürmüştür.

    hydra -l testuser -P /usr/share/wordlists/rockyou.txt ssh://100.87.175.60 -t 4

### 4. Zafiyet ve Servis Numaralandırma (Metasploit Framework)
Metasploit çatısı altındaki yardımcı tarama modülleri (auxiliary/scanner/ssh/ssh_version) kullanılarak hedef servisin yapılandırması ve bilinen zafiyetlere açıklığı kontrollü biçimde denetlenmiştir. Yapılan kontrollerde SSH servisinin güncel olduğu ve doğrudan uzaktan kod çalıştırmaya yol açan bir zafiyet barındırmadığı saptanmıştır.

    msfconsole -q -x "use auxiliary/scanner/ssh/ssh_version; set RHOSTS 100.87.175.60; run; exit"

### 5. Web Dizin ve Uç Nokta Keşfi (Gobuster)
443 numaralı port üzerinde çalışan Wazuh web arayüzünün dizin yapısını analiz etmek için Gobuster ile kelime listesi tabanlı dizin taraması gerçekleştirilmiştir. Kısa süre içinde gönderilen ardışık HTTP GET isteklerinin web sunucusu erişim loglarında belirgin bir tarama izi oluşturduğu (T1083) görülmüştür.

    gobuster dir -u [https://100.87.175.60](https://100.87.175.60) -w /usr/share/wordlists/dirb/common.txt -k

### 6. Atomik Saldırı Simülasyonu ve Telemetri Testi (Atomic Red Team)
Saldırı tekniklerini standartlaştırılmış ve tekrarlanabilir şekilde test etmek amacıyla PowerShell tabanlı Atomic Red Team çerçevesi kullanılmıştır. Çalıştırma öncesinde ShowDetails parametresi ile komut güvenliği denetlenmiş, ardından T1082 (System Information Discovery) tekniği kapsamında işletim sistemi sürümü ve makine adı keşfi hem yerel ortamda hem de SSH üzerinden hedef Ubuntu sunucusunda uygulanmıştır.

    pwsh -Command "Import-Module ~/AtomicRedTeam/invoke-atomicredteam/Invoke-AtomicRedTeam.psd1; Invoke-AtomicTest T1082 -TestNumbers 3,8 -ShowDetails; Invoke-AtomicTest T1082 -TestNumbers 3,8"
    ssh socadmin@100.87.175.60 "uname -a && hostname && cat /etc/os-release | head -n 5"

### 7. Yanal Hareket Analizi ve MITRE ATT&CK Eşleştirmesi (Impacket)
Kurumsal ağlarda ele geçirilen kimlik bilgileriyle diğer sistemlere sıçrama (Lateral Movement) senaryolarını incelemek için Kali Linux üzerindeki Impacket araç seti analiz edilmiştir. Özellikle parola yerine NTLM hash değerleriyle uzak sistemlerde servis oluşturup komut çalıştıran impacket-psexec aracının çalışma mantığı, Windows Event ID 7045 ve Sysmon süreç izleme kuralları ile eşleştirilmiştir.

    ls /usr/bin/impacket-* | head -n 12 && impacket-psexec -h | head -n 15

## MITRE ATT&CK ve Wazuh Tespit Özeti

| Aşama | Araç | Uygulanan İşlem | MITRE ID | Hedef Sistem / Wazuh Karşılığı |
| :--- | :--- | :--- | :--- | :--- |
| Ağ Keşfi | Nmap | Port ve servis taraması | T1595, T1046 | Ağ tarama kayıtları ve sshd pre-auth izleri |
| Paket Analizi | Wireshark | SYN-ACK ve RST bayrak analizi | T1046 | TCP üçlü el sıkışma trafiği |
| Servis Keşfi | Netcat | Manuel banner okuma | T1046 | SSH protokol sürüm pazarlığı logu |
| Kimlik Erişimi | Hydra | SSH kaba kuvvet saldırısı | T1110.001 | Wazuh Rule ID 5710 ve Rule ID 5716 alarmları |
| Zafiyet Tarama | Metasploit | Auxiliary SSH sürüm kontrolü | T1595.002 | sshd bağlantı ve sürüm kayıtları |
| Web Keşfi | Gobuster | HTTPS gizli dizin taraması | T1083 | Web erişim loglarında yoğun GET istekleri |
| Sistem Keşfi | Atomic Red Team | OS ve hostname bilgisi toplama | T1082, T1078 | Wazuh Rule ID 5715 ve auditd süreç izleri |
| Yanal Hareket | Impacket | SMB/RPC uzak komut yürütme analizi | T1021.002, T1550.002 | Windows Event ID 7045 ve Sysmon ID 1 |

## Savunma Tarafı İçin Öneriler

Laboratuvar bulguları doğrultusunda hedef sunucu güvenliğini artırmak için öncelikle Linux auditd servisi aktif edilerek execve sistem çağrılarını izleyen kurallar tanımlanmalıdır. SSH erişimlerinde parola tabanlı kimlik doğrulama kapatılarak yalnızca SSH anahtar çifti kullanımına geçilmeli ve kaba kuvvet saldırılarına karşı otomatik IP engelleme mekanizmaları devreye alınmalıdır.
