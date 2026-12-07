

# Laboratório de Redes: Comunicação LAN/WAN com DHCP, DNS e HTTP

Projeto prático desenvolvido no **Cisco Packet Tracer** com o objetivo de simular uma rede local (LAN) conectada a um servidor externo (WAN), implementando serviços essenciais de infraestrutura de redes.


## Arquitetura e Endereçamento IP

| Dispositivo | Interface | Endereço IP | Máscara de Sub-rede | Gateway Padrão | Função |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Router0** | Gig0/0 (LAN) | `192.168.1.1` | `255.255.255.0` | - | Gateway da rede interna |
| **Router0** | Gig0/1 (WAN) | `8.8.8.1` | `255.0.0.0` | - | Interface de saída externa |
| **Servidor-DHCP** | FastEthernet0 | `192.168.1.2` | `255.255.255.0` | `192.168.1.1` | Distribuição dinâmica de IPs |
| **Servidor-Externo** | FastEthernet0 | `8.8.8.8` | `255.0.0.0` | `8.8.8.1` | Hospedagem DNS e HTTP |
| **PC01 / PC02** | FastEthernet0 | Via DHCP (`192.168.1.10+`) | `255.255.255.0` | `192.168.1.1` | Clientes da rede local |

## Protocolos e Serviços Implementados
* **DHCP:** Servidor dedicado configurando automaticamente IP, Máscara, Gateway e Servidor DNS para os hosts da rede local.
* **DNS:** Resolução de nomes traduzindo o domínio configurado para o IP público `8.8.8.8`.
* **HTTP:** Servidor web respondendo às requisições feitas pelo navegador dos clientes.
* **Roteamento (Redes Diretamente Conectadas):** Interligação entre redes distintas (Classe C privada e Classe A pública) através de um único roteador, utilizando cabeamento adequado (Direto e Cruzado).
