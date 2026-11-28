# Rede Corporativa com VLANs e Interconexão Matriz–Filial (Cisco Packet Tracer)

Simulação completa de infraestrutura de rede corporativa desenvolvida no **Cisco Packet Tracer 8.2.2** como projeto acadêmico no **1º semestre** da graduação, na disciplina de **Ambientes Computacionais e Conectividade**.

O projeto parte da estruturação completa de uma empresa fictícia — batizada pela equipe de **Órbita Digital** (`orbitadigital.com.br`) — e evolui além do enunciado original com a criação de uma **segunda unidade (Filial)** interligada à Matriz via enlace serial WAN, totalizando **36 dispositivos** em uma arquitetura segmentada por VLANs 802.1Q, Router-on-a-Stick, DHCP Relay, DNS e e-mail corporativo.

---

## Contexto do Projeto e Requisitos

Na proposta original da disciplina, o grupo recebeu o desafio de projetar e fazer funcionar a rede local de uma empresa sem nome definido, partindo apenas da lista obrigatória de setores e equipamentos físicos:

- **Compras:** 3 computadores e 1 switch.
- **Financeiro:** 2 computadores, 1 impressora e 1 switch.
- **Design:** 4 laptops e 1 roteador wireless.
- **Logística:** 6 computadores e 1 switch.
- **Sala de Reunião:** 1 telefone (`Home VoIP` + aparelho analógico) e 1 TV.

Toda a lógica da rede ficou em aberto para decisão do projeto — incluindo topologia, faixa de endereçamento IP, máscaras, atribuição automática vs. estática e serviços de rede. A solução adotada segmentou cada setor em uma **VLAN e sub-rede própria**, configurou atribuição automática de IPs via **DHCP centralizado com relay no roteador** (`ip helper-address`, mantendo IP fixo apenas para servidor e impressora) e implantou serviços internos completos de **DNS, HTTP e e-mail próprio** (`@orbitadigital.com.br`).

### Expansão Própria: Interconexão com Outra Filial
Para ir além dos requisitos mínimos do trabalho, **assumi a iniciativa de expandir o escopo do projeto e simular a comunicação com uma Filial externa**. Planejei uma faixa de endereçamento preparada para crescimento entre unidades (`192.168.10–100.x` na Matriz e `192.168.110–200.x` na Filial), adicionei um segundo roteador (`Router1`), switches dedicados (`Area A` e `Area B`), servidor DHCP local da Filial (`Server1`) e interliguei Matriz e Filial por um link serial WAN (`10.0.0.0/30`) com roteamento estático bidirecional.

---

## Capturas da Topologia

### Modelo Lógico (VLANs, Troncos e Enlace WAN)
![Topologia Lógica](docs/screenshots/01-topologia-logica.jpg)

### Modelo Físico (Planta Baixa Corporativa)
![Topologia Física](docs/screenshots/02-topologia-fisica.jpg)

---

## Arquitetura da Rede

```mermaid
flowchart TD
    R0["Router0 (Matriz - Router-on-a-Stick)"]
    SW2["Switch2 (Core Matriz - 2960-24TT)"]
    SRV0["Server0 (192.168.100.10 - DHCP / DNS / HTTP / Email)"]

    SW1["Switch1 (VLAN 10 - Financeiro: 2 PCs + Impressora)"]
    WR1["Wireless Router1 (VLAN 20 - Reunião: VoIP + TV + Phone)"]
    SW0["Switch0 (VLAN 30 - Compras: 3 PCs)"]
    WR2["Wireless Router2 (VLAN 40 - Design: 4 Laptops Wi-Fi)"]
    SW4["Switch4 (VLAN 50 - Logística: 6 PCs)"]

    R1["Router1 (Filial - Router-on-a-Stick)"]
    SW6["Switch6 (Core Filial - 2960-24TT)"]
    SRV1["Server1 (192.168.200.10 - DHCP Filial)"]
    SW3["Switch3 (VLAN 110 - Área A: 2 PCs)"]
    SW5["Switch5 (VLAN 120 - Área B: 2 PCs)"]

    R0 <-->|"Link Serial WAN (10.0.0.0/30)"| R1
    R0 ---|"Trunk 802.1Q (Fa0/0)"| SW2

    SW2 ---|"VLAN 100"| SRV0
    SW2 ---|"VLAN 10"| SW1
    SW2 ---|"VLAN 20"| WR1
    SW2 ---|"VLAN 30"| SW0
    SW2 ---|"VLAN 40"| WR2
    SW2 ---|"VLAN 50"| SW4

    R1 ---|"Trunk 802.1Q (Fa0/0)"| SW6
    SW6 ---|"VLAN 200"| SRV1
    SW6 ---|"VLAN 110"| SW3
    SW6 ---|"VLAN 120"| SW5
```

---

## Tabela de Endereçamento IP, VLANs e Máscaras

### Matriz (Sede — `Router0` + `Server0`)

| VLAN | Setor | Sub-interface (`Router0`) | Rede / CIDR | Máscara | Gateway | Faixa DHCP (`Server0`) | Dispositivos |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **10** | Financeiro | `Fa0/0.10` | `192.168.10.0/24` | `255.255.255.0` | `192.168.10.1` | `.10` – `.59` | 2 PCs (DHCP) + Impressora estática (`192.168.10.20`) + `Switch1` |
| **20** | Sala de Reunião | `Fa0/0.20` | `192.168.20.0/24` | `255.255.255.0` | `192.168.20.1` | `.10` – `.59` | `Home VoIP0` + `Analog Phone0` + `TV0` + `Wireless Router1` (`salaReuniao`) |
| **30** | Compras | `Fa0/0.30` | `192.168.30.0/24` | `255.255.255.0` | `192.168.30.1` | `.10` – `.59` | 3 PCs (DHCP) + `Switch0` |
| **40** | Design | `Fa0/0.40` | `192.168.40.0/24` | `255.255.255.0` | `192.168.40.1` | `.10` – `.59` | 4 Laptops Wi-Fi (DHCP) + `Wireless Router2` (`design`) |
| **50** | Logística | `Fa0/0.50` | `192.168.50.0/24` | `255.255.255.0` | `192.168.50.1` | `.10` – `.59` | 6 PCs (DHCP) + `Switch4` |
| **100** | Servidores (Matriz) | `Fa0/0.100` | `192.168.100.0/24` | `255.255.255.0` | `192.168.100.1` | Estático | `Server0` (`192.168.100.10`) |

### Filial (`Router1` + `Server1`)

| VLAN | Setor | Sub-interface (`Router1`) | Rede / CIDR | Máscara | Gateway | Faixa DHCP (`Server1`) | Dispositivos |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **110** | Área A | `Fa0/0.110` | `192.168.110.0/24` | `255.255.255.0` | `192.168.110.1` | `.10` – `.59` | 2 PCs (DHCP) + `Switch3` |
| **120** | Área B | `Fa0/0.120` | `192.168.120.0/24` | `255.255.255.0` | `192.168.120.1` | `.10` – `.59` | 2 PCs (DHCP) + `Switch5` |
| **200** | Servidores (Filial) | `Fa0/0.200` | `192.168.200.0/24` | `255.255.255.0` | `192.168.200.1` | Estático | `Server1` (`192.168.200.10`) |

### Link WAN (Enlace Serial Matriz ↔ Filial)

| Origem | Destino | Sub-rede / CIDR | Máscara | IP Matriz (`Router0`) | IP Filial (`Router1`) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `Router0 Serial2/0` | `Router1 Serial2/0` | `10.0.0.0/30` | `255.255.255.252` | `10.0.0.1` | `10.0.0.2` |

---

## Serviços e Recursos de Rede Implementados

- **Router-on-a-Stick (802.1Q):** sub-interfaces configuradas em `Router0` (`Fa0/0.10` a `.100`) e `Router1` (`Fa0/0.110` a `.200`) para roteamento inter-VLAN.
- **DHCP Centralizado com Relay (`ip helper-address`):** as sub-interfaces de usuários encaminham requisições DHCP diretamente para o `Server0` (`192.168.100.10`) na Matriz e para o `Server1` (`192.168.200.10`) na Filial.
- **Roteamento Estático Bidirecional (`ip route`):** `Router0` aponta as rotas das VLANs da Filial (`192.168.110.0`, `120.0`, `200.0`) para `10.0.0.2`, e `Router1` aponta as 6 redes da Matriz para `10.0.0.1`.
- **DNS Corporativo (`Server0`):** resolução interna ativa com registros tipo `A` para `www.orbitadigital.com.br` e `mail.orbitadigital.com.br` apontando para `192.168.100.10`.
- **Servidor de E-mail (`SMTP` / `POP3`) e HTTP:** domínio `@orbitadigital.com.br` configurado com **16 contas departamentais** (compras, financeiro, design e logística) e servidor web HTTP ativo em `Server0`.
- **Wi-Fi Integrado sem Duplo NAT:** os roteadores sem fio `Wireless Router1` (Sala de Reunião — SSID `salaReuniao`) e `Wireless Router2` (Design — SSID `design`) operam com DHCP interno desativado, permitindo que os dispositivos recebam IP diretamente do servidor DHCP da sua VLAN.
- **IP Estático para Impressora e VoIP na Sala de Reunião:** `Impressora_AFinanceira` configurada com IP fixo `192.168.10.20` (evitando mudança de IP em impressora de rede) e suporte a `Home VoIP0` + `Analog Phone0` + `TV0` na VLAN 20.

---

## Configurações Cisco IOS Extraídas

As configurações completas de roteadores, switches e serviços foram extraídas da simulação e versionadas em texto puro para leitura direta no GitHub:

| Arquivo | Conteúdo |
| :--- | :--- |
| [configs/matriz-router0.txt](configs/matriz-router0.txt) | `running-config` completo do `Router0` (Matriz — sub-interfaces `dot1Q`, `ip helper-address`, Serial `10.0.0.1` e rotas estáticas) |
| [configs/matriz-switch-core-sw2.txt](configs/matriz-switch-core-sw2.txt) | `running-config` completo do `Switch2` (Core da Matriz) |
| [configs/matriz-switches-acesso.txt](configs/matriz-switches-acesso.txt) | `running-config` dos switches `Switch0` (Compras), `Switch1` (Financeiro) e `Switch4` (Logística) |
| [configs/filial-router1.txt](configs/filial-router1.txt) | `running-config` completo do `Router1` (Filial — sub-interfaces `dot1Q`, `ip helper-address`, Serial `10.0.0.2` e rotas para a Matriz) |
| [configs/filial-switches.txt](configs/filial-switches.txt) | `running-config` dos switches `Switch6` (Core Filial), `Switch3` (Área A) e `Switch5` (Área B) |
| [configs/servidores-e-servicos.md](configs/servidores-e-servicos.md) | Pools DHCP, registros DNS, contas de e-mail, Wi-Fi e impressora |

---

## Como Abrir e Testar no Packet Tracer

### Pré-requisitos
- **Cisco Packet Tracer 8.2.2** (ou superior).

### Passo a passo
1. Clone o repositório:
   ```bash
   git clone https://github.com/Lucas-Mendes-Leal/rede-corporativa-vlans-packet-tracer.git
   ```
2. Abra o arquivo [topologia/orbita-digital-rede.pkt](topologia/orbita-digital-rede.pkt) no Cisco Packet Tracer.
3. Aguarde cerca de 30 segundos (ou clique em **Fast Forward Time** `Alt+D`) para convergência do Spanning Tree nas portas dos switches.

### Roteiros rápidos de teste
1. **Conectividade Inter-VLAN e Matriz ↔ Filial (`ping`):**
   - Abra o *Desktop > Command Prompt* de qualquer estação da Matriz (ex.: `PC8` em Compras) e execute `ping 192.168.100.10` (Server0) ou `ping 192.168.110.10` (estação da Filial).
2. **Resolução DNS e Portal Web (`HTTP`):**
   - Em uma estação da Matriz, abra *Desktop > Web Browser* e acesse `http://www.orbitadigital.com.br` (ou `http://192.168.100.10`).
3. **Troca de E-mails entre Setores (`SMTP/POP3`):**
   - Em uma estação configurada (ex.: `Pc_AFinaceira_1` ou `PC8`), abra *Desktop > Email* e envie uma mensagem para outro setor (ex.: `logistica3@orbitadigital.com.br`, senha padrão `123`).
4. **Inspeção via CLI Cisco IOS:**
   - Acesse a aba *CLI* do `Router0` ou `Router1` e execute `show ip route` e `show ip interface brief`; nos switches, execute `show vlan brief` e `show interfaces trunk`.

---

## Pontos de Melhoria Futura (Roadmap Técnico)

Durante a revisão técnica deste projeto para o portfólio, foram mapeadas oportunidades claras de evolução para um próximo ciclo de laboratório:

- **DNS inter-filial nos pools DHCP da Filial:** ajustar o campo *DNS Server* nos pools `areaA` e `areaB` de `Server1` de `192.168.200.10` para `192.168.100.10` (ou ativar DNS secundário no `Server1`) para que as estações da Filial resolvam `www.orbitadigital.com.br` e `mail.orbitadigital.com.br` pelo link WAN.
- **Correção de cadastro de e-mail em `PC16` (`logistica6`):** ajustar o campo `MAIL_ID` configurado na estação para `logistica6@orbitadigital.com.br`.
- **Roteamento dinâmico (OSPF):** substituir as rotas estáticas em `Router0` e `Router1` por OSPF área `0` para facilitar a adição de novas filiais sem manutenção manual de rotas.
- **Segurança com ACLs e Port Security:** restringir acesso entre setores sensíveis (como isolar a VLAN 10 — Financeiro — de acessos externos desnecessários) e habilitar *Port Security* nos switches de acesso.

---

## Licença

Distribuído sob a licença MIT. Consulte [LICENSE](LICENSE) para mais detalhes.

---

## Autor

**Lucas Mendes Leal**  
[GitHub](https://github.com/Lucas-Mendes-Leal)
