# 🛠️ Laboratório de Troubleshooting de Redes (Camadas Física, Enlace e Rede)

Projeto prático desenvolvido no **Cisco Packet Tracer** como parte do meu portfólio de Redes e Segurança da Informação (Blue Team), aplicando os fundamentos da certificação **Networking Basics** da Cisco Networking Academy.

## 🎯 Objetivo
Construir uma infraestrutura corporativa interligando duas redes locais (LAN 1 e LAN 2) através de um enlace ponto a ponto (WAN) e executar uma metodologia estruturada de **Troubleshooting (Antes e Depois)** — injetando, isolando e corrigindo falhas intencionais nas camadas Física, de Enlace e de Rede por meio de ferramentas de diagnóstico via CLI e Prompt de Comando.

## 🏗️ Topologia da Rede
![Topologia Funcional](topologia-funcional.png)

### Equipamentos Utilizados
* **Núcleo de Roteamento:** 2 Roteadores Cisco 2911 (`Router-1` e `Router-2`)
* **LAN 1:** 1 Switch Cisco 2960 (`Switch-1`) e 2 Estações de Trabalho (`PC-1` e `PC-2`)
* **LAN 2:** 1 Switch Cisco 2960 (`Switch-2`), 2 Estações de Trabalho (`PC-3` e `PC-4`) e 1 Servidor (`Server-1`)

## 📋 Tabela de Endereçamento IPv4 (Estado Base)

| Segmento | Rede / Máscara | Dispositivo | Interface | Endereço IPv4 | Máscara | Gateway Padrão |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **LAN 1** | `192.168.10.0/24` | **Router-1** | GigabitEthernet0/0 | `192.168.10.1` | `255.255.255.0` | — |
| **LAN 1** | `192.168.10.0/24` | **PC-1** | FastEthernet0 | `192.168.10.10` | `255.255.255.0` | `192.168.10.1` |
| **LAN 1** | `192.168.10.0/24` | **PC-2** | FastEthernet0 | `192.168.10.11` | `255.255.255.0` | `192.168.10.1` |
| **Enlace WAN** | `200.100.10.0/30` | **Router-1** | Serial0/0/0 | `200.100.10.1` | `255.255.255.252` | — |
| **Enlace WAN** | `200.100.10.0/30` | **Router-2** | Serial0/0/0 | `200.100.10.2` | `255.255.255.252` | — |
| **LAN 2** | `192.168.20.0/24` | **Router-2** | GigabitEthernet0/0 | `192.168.20.1` | `255.255.255.0` | — |
| **LAN 2** | `192.168.20.0/24` | **PC-3** | FastEthernet0 | `192.168.20.10` | `255.255.255.0` | `192.168.20.1` |
| **LAN 2** | `192.168.20.0/24` | **PC-4** | FastEthernet0 | `192.168.20.11` | `255.255.255.0` | `192.168.20.1` |
| **LAN 2** | `192.168.20.0/24` | **Server-1** | FastEthernet0 | `192.168.20.100` | `255.255.255.0` | `192.168.20.1` |

### Rotas Estáticas Configuradas
* **Router-1:** Destino `192.168.20.0` (Máscara `255.255.255.0`) ➡️ Next-Hop `200.100.10.2`
* **Router-2:** Destino `192.168.10.0` (Máscara `255.255.255.0`) ➡️ Next-Hop `200.100.10.1`

---

## 🔍 Cenários de Troubleshooting (Antes e Depois)

### Cenário 1: Falha de Camada Física e Enlace (Interface Desligada)
* **Falha Injetada:** Desativação administrativa (`shutdown`) da interface LAN (`GigabitEthernet0/0`) do `Router-1`.
* **Sintoma:** Comunicação interna entre `PC-1` e `PC-2` preservada, mas perda total de acesso ao gateway (`192.168.10.1`) e à LAN 2.
* **Diagnóstico:** `ping 192.168.10.1` com 100% de perda (*Request timed out*) e `arp -a` no `PC-1` exibindo apenas o MAC do `PC-2`, sem resolução ARP para o roteador.
* **Resolução:** Reativação da interface via CLI (`no shutdown`) e confirmação da entrada ARP do gateway.

![Diagnóstico Cenário 1](cenario1-camada-fisica.png)

---

### Cenário 2: Falha de Máscara de Sub-rede (`255.255.0.0`) e Análise de Proxy ARP
* **Falha Injetada:** Alteração da máscara de sub-rede do `PC-2` (`192.168.10.11`) de `255.255.255.0` (`/24`) para `255.255.0.0` (`/16`), com o recurso **Proxy ARP** desativado (`no ip proxy-arp`) na interface `GigabitEthernet0/0` do `Router-1` para isolar o comportamento real da falha de sub-rede.
* **Sintoma:** O `PC-2` mantém comunicação normal com o `PC-1` (`192.168.10.10`), mas perde completamente o acesso ao `Server-1` (`192.168.20.100`), pois passa a interpretar toda a faixa `192.168.0.0/16` como parte da própria rede local e tenta resolver o MAC do servidor diretamente via ARP na LAN 1 em vez de acionar o Gateway Padrão (`192.168.10.1`).
* **Diagnóstico:** Auditoria com `ipconfig` no `PC-2` evidenciando a máscara superdimensionada (`255.255.0.0`) e testes de `ping` mostrando 0% de perda para o host local (`192.168.10.10`) e 100% de perda (*Request timed out*) para o servidor remoto (`192.168.20.100`).
* **Resolução:** Restauração da máscara de sub-rede do `PC-2` para `255.255.255.0` (e reativação do `ip proxy-arp` no `Router-1`), restabelecendo o encaminhamento via gateway e o alcance ao `Server-1`.

![Diagnóstico Cenário 2](cenario2-enderecamento-ipv4.png)

---

### Cenário 3: Falha de Roteamento no Host (Gateway Padrão Incorreto)
* **Falha Injetada:** Configuração de Gateway Padrão inválido no `PC-3` (`192.168.20.254` em vez de `192.168.20.1`).
* **Sintoma:** O `PC-3` acessava normalmente os dispositivos locais da LAN 2 (`PC-4` e `Server-1`), mas não alcançava nenhum host da LAN 1.
* **Diagnóstico:** `ping 192.168.20.100` com 0% de perda (descartando problemas físicos ou de máscara local), `tracert 192.168.10.10` falhando logo no primeiro salto e `ipconfig` expondo o *Default Gateway* incorreto.
* **Resolução:** Correção do Gateway Padrão do `PC-3` para `192.168.20.1`, restabelecendo o encaminhamento entre sub-redes.

![Diagnóstico Cenário 3](cenario3-gateway-padrao.png)

---

## ✅ Validação Final Pós-Correções

Após a correção sistemática dos três cenários, o teste de `ping` e `tracert` a partir do `PC-1` (`192.168.10.10`) até o `Server-1` (`192.168.20.100`) confirmou **0% de perda** e o trajeto completo em **3 saltos** (`192.168.10.1` ➡️ `200.100.10.2` ➡️ `192.168.20.100`):

![Validação Final Tracert](validacao-final-tracert.png)

## 📂 Como executar o projeto
1. Faça o download do arquivo `projeto4-laboratorio-troubleshooting.pkt` neste repositório.
2. Abra o arquivo utilizando o **Cisco Packet Tracer** (versão 8.0 ou superior).
