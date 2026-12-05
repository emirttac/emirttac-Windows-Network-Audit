# Windows Network Audit

VirtualBox içinde çalışan bir Windows 11 sanal makinesinin 24 saatlik ağ trafiğinin (pcap) analizi: ne indirdi, nereye bağlandı, boştayken ne yaptı.
Analysis of 24 hours of network traffic (pcap) from a Windows 11 VM running in VirtualBox: what it downloaded, where it connected, what it did while idle.

- [Türkçe web sitesi](https://emirttac.github.io/emirttac-Windows-Network-Audit/)
- [English website](https://emirttac.github.io/emirttac-Windows-Network-Audit/en/index.html)
- `csv/`: analizde kullanılan tablolar / the tables used in the analysis (`P4` imzaları ve `cup2key` değerleri kaldırıldı / signatures and keys redacted)

Tek makine, tek 24 saatlik kayıt. TLS içeriği okunamadığı için telemetri tarafında sadece hedef, zamanlama ve bayt hacmi biliniyor. / One machine, one 24-hour capture. TLS content can't be read, so for telemetry only destination, timing and byte volume are known.

Windows, Microsoft Corporation'ın ticari markasıdır; bu çalışma Microsoft ile bağlantılı değildir. / Windows is a trademark of Microsoft Corporation; this work is not affiliated with Microsoft.
