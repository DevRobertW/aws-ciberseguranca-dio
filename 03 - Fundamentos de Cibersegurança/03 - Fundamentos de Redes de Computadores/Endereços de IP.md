# Endereços de IP

Tags: #redes #ip #ipv4 #ipv6 #cidr #subrede #ciberseguranca #dio

## 1. Objetivo de aprendizagem
Compreender a estrutura dos **endereços IPv4** (octetos, binário e 32 bits), o papel da **máscara de rede** e do **CIDR**, as **classes de IP (A, B, C)**, a comparação com **IPv6 (128 bits)** e os principais ataques associados à exposição de IP.

## 2. Resumo organizado por tópicos
- **O que é IP (*Internet Protocol*):** identificador único atribuído a cada dispositivo dentro de uma rede para evitar colisões (redes locais distintas podem repetir IPs privados, mas na Internet pública cada endereço é único).
- **Estrutura do IPv4:**
  - **32 bits** divididos em **4 octetos** (4 bytes) separados por pontos (ex.: `192.168.1.138`).
  - Cada octeto representa 8 bits em binário, variando em decimal de **0 a 255** (256 possibilidades).
- **Máscara de rede e CIDR:** define qual parte do IP identifica a **rede** e qual parte identifica o **host**. Quanto mais bits dedicados à rede (ex.: `/32`), menos hosts cabem naquela sub-rede; descontam-se sempre **2 endereços** por rede (o primeiro = **endereço de rede**; o último = **broadcast**).
- **Classes de IPv4 citadas:**
  - **Classe A:** máscara `255.0.0.0` (1º octeto = rede, `1–127`; 3 octetos = hosts → ~16,7 milhões de hosts/rede).
  - **Classe B:** 2 octetos para rede, 2 para hosts (~65 mil hosts/rede).
  - **Classe C:** 3 octetos para rede, 1 para hosts (`256 - 2 = 254` hosts por rede).
  - **Classes D e E:** usos especiais.
- **IPv4 vs. IPv6:**
  - **IPv4:** 32 bits (~4,3 bilhões de endereços, já esgotados); notação decimal pontuada; atribuição via **DHCP** ou manual.
  - **IPv6:** **128 bits** ($7{,}9 \times 10^{28}$ endereços); notação hexadecimal com dois pontos (`:`); atribuição automática.
- **Ataques e riscos ligados ao IP:** engenharia social para descobrir IP, *cyberstalking*, uso indevido de IP para downloads ilegais, geolocalização via **ISP** (*Internet Service Provider*) e ataques direcionados ao dispositivo/rede.

## 3. Explicação dos conceitos importantes
- **Por que subtrair 2 ao calcular hosts (`2^n - 2`):** O primeiro IP da faixa identifica a própria rede e o último é reservado para *broadcast* (envio simultâneo a todos os hosts da sub-rede), não podendo ser atribuídos a computadores individuais.
- **Esgotamento do IPv4:** O limite de ~4,3 bilhões de endereços tornou-se insuficiente com a explosão de dispositivos conectados, motivando a criação do **IPv6**.

## 4. Comandos, exemplos e procedimentos
Comparativo técnico apresentado na aula:

| Característica | IPv4 | IPv6 |
|---|---|---|
| Tamanho | 32 bits (4 octetos) | 128 bits |
| Notação | Decimal com pontos (`192.168.1.138`) | Hexadecimal com dois pontos (`:`) |
| Capacidade | ~4,3 bilhões de IPs | $7{,}9 \times 10^{28}$ IPs |
| Atribuição | DHCP ou manual | Automática |

## 5. Termos técnicos e definições
- **Octeto:** Conjunto de 8 bits (1 byte) que forma cada um dos 4 blocos de um endereço IPv4 (`0` a `255`). Veja [[Glossário Técnico]].
- **Máscara de Rede / CIDR:** Valor de 32 bits que separa a porção de rede da porção de host em um IP. Veja [[Glossário Técnico]].
- **Broadcast:** Último endereço de uma sub-rede IPv4, usado para enviar pacotes a todos os hosts da rede simultaneamente. Veja [[Glossário Técnico]].
- **DHCP (*Dynamic Host Configuration Protocol*):** Protocolo responsável pela atribuição automática de endereços IPv4 na rede. Veja [[Glossário Técnico]].
- **ISP (*Internet Service Provider*):** Provedor de acesso à internet. Veja [[Glossário Técnico]].

## 6. Pontos importantes para memorizar
- IPv4 = **32 bits** (4 octetos de 0 a 255); IPv6 = **128 bits** (hexadecimal).
- Sempre subtraia **2** do total de IPs de uma sub-rede IPv4 para obter os hosts utilizáveis (rede + broadcast).
- Classe C padrão oferece **254 hosts** utilizáveis (`256 - 2`).

## 7. Perguntas para revisão
1. Quantos bits e quantos octetos possui um endereço IPv4?
2. Por que uma sub-rede Classe C com 256 endereços permite apenas 254 hosts utilizáveis?
3. Quais são as principais diferenças entre **IPv4** e **IPv6**?
4. Como um atacante pode explorar a descoberta do endereço IP de uma vítima?

## 8. Exercícios práticos
1. Converta seu endereço IPv4 local (obtido via `ip a` no Linux ou `ipconfig` no Windows) e identifique seus 4 octetos e a máscara de rede.

## 9. Referências ao arquivo de origem
- Arquivo de origem: `Endereços de IP.txt` (e vídeo `Endereços de IP.mp4`).
- Nota anterior: [[Protocolos de Redes de Computadores]] | Próxima nota: [[Privacidade com Proxy e VPN]].
