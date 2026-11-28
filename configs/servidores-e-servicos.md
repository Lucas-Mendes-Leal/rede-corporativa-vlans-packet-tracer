# Servidores e Serviços de Rede — Órbita Digital

Documentação extraída diretamente do arquivo exportado da simulação no Cisco Packet Tracer 8.2.2.

---

## 1. Servidor Principal da Matriz (`Server0`)
- **IP / Máscara:** `192.168.100.10` / `255.255.255.0`
- **Gateway Padrão:** `192.168.100.1` (VLAN 100 — Servidores Matriz)
- **HTTP Server:** Habilitado (`http://www.orbitadigital.com.br` / `http://192.168.100.10`)

### Pools DHCP (`Server0`)
| Pool | Rede | Máscara | Gateway | DNS Informado | Faixa Inicial – Final | Máx. Usuários |
| :--- | :--- | :--- | :--- | :--- | :--- | :---: |
| `serverPool` | `192.168.100.0` | `255.255.255.0` | `0.0.0.0` | `0.0.0.0` | `192.168.100.0` – `192.168.101.255` | 512 |
| `logistica` | `192.168.50.0` | `255.255.255.0` | `192.168.50.1` | `192.168.100.10` | `192.168.50.10` – `192.168.50.59` | 50 |
| `financeiro` | `192.168.10.0` | `255.255.255.0` | `192.168.10.1` | `192.168.100.10` | `192.168.10.10` – `192.168.10.59` | 50 |
| `design` | `192.168.40.0` | `255.255.255.0` | `192.168.40.1` | `192.168.100.10` | `192.168.40.10` – `192.168.40.59` | 50 |
| `compras` | `192.168.30.0` | `255.255.255.0` | `192.168.30.1` | `192.168.100.10` | `192.168.30.10` – `192.168.30.59` | 50 |
| `reuniao` | `192.168.20.0` | `255.255.255.0` | `192.168.20.1` | `192.168.100.10` | `192.168.20.10` – `192.168.20.59` | 50 |

### Servidor DNS (`Server0` — Ativo: Sim)
| Tipo | Nome (FQDN) | IP Resolvido | TTL |
| :--- | :--- | :--- | :---: |
| `A-REC` | `mail.orbitadigital.com.br` | `192.168.100.10` | 86400 |
| `A-REC` | `www.orbitadigital.com.br` | `192.168.100.10` | 86400 |

### Servidor de E-mail (`Server0`)
- **Domínio SMTP:** `orbitadigital.com.br`
- **SMTP Ativo:** Sim | **POP3 Ativo:** Sim
- **Total de Contas Cadastradas:** 16

| Usuário | Endereço Completo |
| :--- | :--- |
| `design` | `design@orbitadigital.com.br` |
| `financeiro1` | `financeiro1@orbitadigital.com.br` |
| `financeiro2` | `financeiro2@orbitadigital.com.br` |
| `logistica1` | `logistica1@orbitadigital.com.br` |
| `logistica2` | `logistica2@orbitadigital.com.br` |
| `logistica3` | `logistica3@orbitadigital.com.br` |
| `logistica4` | `logistica4@orbitadigital.com.br` |
| `logistica5` | `logistica5@orbitadigital.com.br` |
| `logistica6` | `logistica6@orbitadigital.com.br` |
| `compras1` | `compras1@orbitadigital.com.br` |
| `compras2` | `compras2@orbitadigital.com.br` |
| `compras3` | `compras3@orbitadigital.com.br` |
| `design1` | `design1@orbitadigital.com.br` |
| `design2` | `design2@orbitadigital.com.br` |
| `design3` | `design3@orbitadigital.com.br` |
| `design4` | `design4@orbitadigital.com.br` |

---

## 2. Servidor da Filial (`Server1`)
- **IP / Máscara:** `192.168.200.10` / `255.255.255.0`
- **Gateway Padrão:** `192.168.200.1` (VLAN 200 — Servidores Filial)
- **DNS Server:** Desativado (`ENABLED=0`)
- **E-mail Server:** SMTP=Ativo, POP3=Ativo, Domínio=`(não configurado)` (0 contas)

### Pools DHCP (`Server1`)
| Pool | Rede | Máscara | Gateway | DNS Informado | Faixa Inicial – Final | Máx. Usuários |
| :--- | :--- | :--- | :--- | :--- | :--- | :---: |
| `serverPool` | `192.168.200.0` | `255.255.255.0` | `0.0.0.0` | `0.0.0.0` | `192.168.200.0` – `192.168.201.255` | 512 |
| `areaA` | `192.168.110.0` | `255.255.255.0` | `192.168.110.1` | `192.168.200.10` | `192.168.110.10` – `192.168.110.59` | 50 |
| `areaB` | `192.168.120.0` | `255.255.255.0` | `192.168.120.1` | `192.168.200.10` | `192.168.120.10` – `192.168.120.59` | 50 |

---

## 3. Roteadores Wireless e Dispositivos com IP Estático

### Roteadores Wireless (Modo Ponto de Acesso / Bridge)
| Dispositivo | Setor / VLAN | SSID | DHCP Interno | Rede Associada |
| :--- | :--- | :--- | :--- | :--- |
| `Wireless Router1` (`HomeRouter-PT-AC`) | Sala de Reunião (VLAN 20) | `salaReuniao` | Desativado (`ENABLED=0`) | `192.168.50.0` (`192.168.50.2` config.) |
| `Wireless Router2` (`HomeRouter-PT-AC`) | Design (VLAN 40) | `design` | Desativado (`ENABLED=0`) | `192.168.40.0` (`192.168.40.2` config.) |

### Impressora Departamental
- **`Impressora_AFinanceira` (`Printer-PT`):** IP Estático `192.168.10.20` | Máscara `255.255.255.0` | Gateway `192.168.10.1` (VLAN 10 — Financeiro)
