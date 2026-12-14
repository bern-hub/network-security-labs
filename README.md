# 🛡️ Network Security Labs & Packet Analysis

Repositório dedicado à documentação técnica dos meus estudos em **Redes de Computadores**, **Análise de Tráfego** e **Segurança Ofensiva/Defensiva (Blue & Red Team)**. 

O objetivo deste espaço é registrar experimentos práticos realizados em ambientes controlados (máquinas virtuais isoladas), dissecando o funcionamento real de protocolos por baixo do capô antes de partir para a automação e desenvolvimento de ferramentas de defesa.

---

### 🗂️ Estrutura do Repositório

```text
network-security-labs/
├── 01-protocol-fundamentals/     # Anotações técnicas sobre OSI, TCP/IP, ARP, DNS e HTTP
├── 02-wireshark-captures/        # Análises de arquivos .pcap e dissecação de cabeçalhos
│   ├── captures/                 # Arquivos .pcap sanitizados de laboratório
│   └── screenshots/              # Capturas de tela comentadas
├── 03-offensive-labs/            # Práticas de reconhecimento (Nmap) e MitM (ARP Spoofing)
├── 04-defensive-ids/             # Regras de detecção (Snort), filtros BPF e mitigação
└── README.md
