# Conceitos de Redes de Computadores

Tags: #redes #topologias #arquiteturas #lan #wan #p2p #dio

## 1. Objetivo de aprendizagem
Compreender os componentes fundamentais de uma rede de computadores (**nós**, **links**, **IPs** e **portas**), as arquiteturas (**Cliente-Servidor** vs. **P2P**), as **topologias** físicas/lógicas e os principais **tipos de redes** (LAN, MAN, WAN, SAN, VLAN).

## 2. Resumo organizado por tópicos
- **O que é uma rede:** dispositivos interconectados (via cabo Ethernet ou Wi-Fi) que trocam dados e compartilham recursos (incluindo processamento em nuvem como AWS/Azure).
- **Componentes básicos:**
  - **Nós:** qualquer equipamento conectado (computador, servidor, roteador, switch, hub).
  - **Links:** meios de transmissão (cabeado/Ethernet ou sem fio/Wi-Fi).
  - **Arquitetura física e lógica:** composição material (cabos/equipamentos) vs. distribuição de IPs, protocolos, portas e listas de controle de acesso.
  - **Endereços IP e Portas:** o IP identifica o dispositivo na rede (como o endereço da casa); a **porta** identifica o protocolo/serviço (HTTPS, FTP, SSH).
- **Arquiteturas de rede:**
  - **Cliente-Servidor:** servidor robusto em data center concentra recursos e atende múltiplos clientes (modelo mais comum).
  - **Ponto a Ponto (P2P / *Peer-to-Peer*):** descentralizada; cada nó atua ao mesmo tempo como cliente e servidor, garantindo alta redundância sem ponto único de falha (ex.: **Blockchain/Bitcoin**, **Torrent**).
- **Topologias de rede:**
  - **Barramento:** nós ligados a uma espinha dorsal única em uma direção.
  - **Anel:** cada nó conectado a dois vizinhos formando um ciclo (falha em um nó pode interromper a cadeia, como pisca-pisca).
  - **Estrela:** nós ligados a um dispositivo central (switch/roteador/hub) — muito usada hoje pela melhor performance.
  - **Malha (*Mesh*):** nós interconectados entre si; altíssima redundância, porém complexidade cresce exponencialmente com novos nós.
- **Tipos de redes:**
  - **LAN (*Local Area Network*):** rede local (escritório, prédio).
  - **MAN (*Metropolitan Area Network*):** abrange região metropolitana/cidades próximas.
  - **WAN (*Wide Area Network*):** longa distância (países/continentes; ex.: a Internet).
  - **SAN (*Storage Area Network*):** rede dedicada a armazenamento de dados entre servidores.
  - **VLAN (*Virtual LAN*):** rede local virtual que agrupa dispositivos logicamente mesmo em locais físicos distintos.

## 3. Explicação dos conceitos importantes
- **Cliente-Servidor vs. P2P:** Na arquitetura Cliente-Servidor, se o servidor central cair, o serviço para. No P2P (como a rede Bitcoin desde 2009), nós entram e saem sem derrubar a rede inteira.

## 4. Comandos, exemplos e procedimentos
Aula conceitual (sem comandos práticos).

## 5. Termos técnicos e definições
- **Nó / Link:** Equipamento conectado à rede e o meio físico/sem fio de transmissão. Veja [[Glossário Técnico]].
- **Cliente-Servidor / P2P (*Peer-to-Peer*):** Modelos de arquitetura centralizada vs. descentralizada. Veja [[Glossário Técnico]].
- **Topologia de Rede:** Forma de organização e interconexão dos nós (Barramento, Anel, Estrela, Malha). Veja [[Glossário Técnico]].
- **LAN / MAN / WAN / SAN / VLAN:** Classificações de redes por alcance e finalidade. Veja [[Glossário Técnico]].

## 6. Pontos importantes para memorizar
- Em uma mesma rede, **não podem existir dois dispositivos com o mesmo IP** (gera conflito).
- **Estrela** é a topologia mais comum em redes locais modernas; **Malha** oferece maior redundância.
- **LAN** = local; **MAN** = metropolitana; **WAN** = longa distância (Internet); **VLAN** = LAN virtual.

## 7. Perguntas para revisão
1. Qual a diferença entre a arquitetura **Cliente-Servidor** e a **P2P**?
2. Por que uma falha em um nó na topologia **Anel** pode afetar outros nós da rede?
3. Diferencie **LAN**, **WAN** e **VLAN**.

## 8. Exercícios práticos
1. Desenhe (no papel ou no Obsidian Canvas/Excalidraw) as 4 topologias (Barramento, Anel, Estrela e Malha) conectando 5 nós e compare a quantidade de cabos/conexões em cada uma.

## 9. Referências ao arquivo de origem
- Arquivo de origem: `Conceitos de redes de computadores.txt` (e vídeo `Conceitos de redes de computadores.mp4`).
- Nota anterior: [[Introdução - Fundamentos de Redes]] | Próxima nota: [[Protocolos de Redes de Computadores]].
