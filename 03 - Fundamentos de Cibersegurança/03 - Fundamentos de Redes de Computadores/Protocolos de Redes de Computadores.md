# Protocolos de Redes de Computadores

Tags: #redes #protocolos #osi #tcp-ip #portas #nmap #dio

## 1. Objetivo de aprendizagem
Entender o papel dos **protocolos** como idioma universal das redes, comparar os modelos em camadas **OSI (7 camadas)** e **TCP/IP (4 camadas)** e memorizar os principais protocolos e **números de portas**.

## 2. Resumo organizado por tópicos
- **O que são protocolos:** conjunto de regras e padrões que permitem a comunicação entre máquinas de qualquer fabricante ou sistema operacional.
- **Modelo OSI (7 camadas — *Open Systems Interconnection*):**
  1. Aplicação
  2. Apresentação
  3. Sessão
  4. Transporte
  5. Rede
  6. Enlace
  7. Física
  - *Fluxo:* no envio, desce da Aplicação até a Física; no destino, sobe da Física até a Aplicação. Isola responsabilidades por camada.
- **Modelo TCP/IP (4 camadas — mais utilizado na prática):**
  1. **Aplicação** (agrupa Aplicação, Apresentação e Sessão do OSI): HTTP, HTTPS, FTP, Telnet, SSH, e-mail.
  2. **Transporte:** **TCP** e **UDP**.
  3. **Internet** (equivalente à camada de Rede do OSI): **IPv4** e **IPv6**.
  4. **Acesso à Rede:** Ethernet, modens, meio físico/enlace.
- **Portas de rede citadas na aula:**
  - **FTP:** porta **20 / 21** (TCP)
  - **SSH:** acesso remoto seguro (porta padrão 22)
  - **HTTP:** porta **80**
  - **HTTPS:** porta **443**
- **Conexão com Cibersegurança:** conhecer portas e serviços é essencial ao usar ferramentas como **Nmap** para enumeração de rede e identificação de portas abertas.

## 3. Explicação dos conceitos importantes
- **Por que o TCP/IP é mais usado que o OSI:** O modelo OSI serviu como base conceitual e de nomenclatura, mas o modelo TCP/IP simplificou a pilha em 4 camadas, tornando-se o padrão prático da Internet.
- **Protocolo vs. Porta:** O IP leva o pacote até a máquina certa; a **porta** indica qual serviço/aplicação dentro daquela máquina deve receber a comunicação.

## 4. Comandos, exemplos e procedimentos
Tabela resumo dos modelos e portas vistos na aula:

| Camada TCP/IP | Equivalência OSI | Exemplos citados |
|---|---|---|
| Aplicação | Aplicação, Apresentação, Sessão | HTTP (80), HTTPS (443), FTP (20/21), SSH, Telnet |
| Transporte | Transporte | TCP, UDP |
| Internet | Rede | IPv4, IPv6 |
| Acesso à Rede | Enlace, Física | Ethernet, modens |

## 5. Termos técnicos e definições
- **Protocolo de Rede:** Conjunto de normas que padroniza a comunicação entre dispositivos. Veja [[Glossário Técnico]].
- **Modelo OSI / TCP/IP:** Modelos de referência em camadas (7 camadas no OSI; 4 camadas no TCP/IP). Veja [[Glossário Técnico]].
- **Porta Lógica:** Número associado a um protocolo/serviço de rede (ex.: 80 para HTTP, 443 para HTTPS). Veja [[Glossário Técnico]].

## 6. Pontos importantes para memorizar
- **OSI** = **7 camadas**; **TCP/IP** = **4 camadas**.
- **HTTP** = porta **80**; **HTTPS** = porta **443**; **FTP** = portas **20 / 21**.
- Enumeração de portas e serviços é base para o uso do **Nmap** em *pentests*.

## 7. Perguntas para revisão
1. Quais são as 7 camadas do modelo OSI e as 4 camadas do modelo TCP/IP?
2. Quais camadas do modelo OSI foram agrupadas na camada de Aplicação do TCP/IP?
3. Qual a relação entre portas de rede e uma futura varredura com *Nmap*?

## 8. Exercícios práticos
1. Monte uma tabela pessoal com as portas padrão de **HTTP**, **HTTPS**, **SSH** e **FTP** para consulta rápida durante laboratórios.

## 9. Referências ao arquivo de origem
- Arquivo de origem: `Protocolos de redes de computadores.txt` (e vídeo `Protocolos de redes de computadores.mp4`).
- Nota anterior: [[Conceitos de Redes de Computadores]] | Próxima nota: [[Endereços de IP]].
