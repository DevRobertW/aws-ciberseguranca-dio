# Privacidade com Proxy e VPN

Tags: #redes #privacidade #vpn #proxy #criptografia #dio

## 1. Objetivo de aprendizagem
Compreender por que a internet não é anônima por padrão e diferenciar o funcionamento técnico de **VPN** (túnel criptografado) e **Proxy** (intermediário/"procuração" de requisições).

## 2. Resumo organizado por tópicos
- **Mito do anonimato padrão:** sem proteção, é relativamente fácil rastrear usuários na internet por meio de IP e provedor (ISP).
- **VPN (*Virtual Private Network* — Rede Privada Virtual):**
  - Cria um **túnel criptografado** ("via paralela") entre o cliente (aplicativo VPN local) e o servidor VPN.
  - **Criptografa todo o tráfego**, impedindo que provedores, empregadores ou atacantes na mesma rede espionem os pacotes.
- **Servidor Proxy:**
  - Significa "procuração": o servidor proxy faz requisições na internet **em seu nome**, ocultando seu IP original atrás do IP do proxy.
  - Geralmente atua em nível web/HTTP para navegação.
  - Adiciona leve latência (*delay*) por ter uma etapa intermediária.
  - **Risco crítico:** se o servidor proxy for malicioso ou comprometido, o administrador do proxy pode interceptar seus dados (já que o proxy sabe quem você é).

## 3. Explicação dos conceitos importantes
- **VPN vs. Proxy:** Embora ambos ocultem seu IP público perante o site de destino, a **VPN criptografa o canal ponta a ponta até o servidor VPN**, protegendo os dados no trajeto contra interceptação no roteador/ISP; já um **Proxy HTTP comum** apenas repassa a requisição em seu nome sem necessariamente criar um túnel criptografado para todo o sistema.

## 4. Comandos, exemplos e procedimentos
Fluxo comparativo apresentado na aula:
- **Conexão direta:** `Cliente → ISP → Internet`
- **Com VPN:** `Cliente ══[Túnel Criptografado]══▶ Servidor VPN → Internet`
- **Com Proxy:** `Cliente → Servidor Proxy (assume o IP do Proxy) → Internet`

## 5. Termos técnicos e definições
- **VPN (*Virtual Private Network*):** Rede privada virtual que cria um túnel criptografado para proteger o tráfego de dados e a privacidade. Veja [[Glossário Técnico]].
- **Proxy:** Servidor intermediário que recebe requisições do cliente e as executa na internet em nome dele, ocultando o IP de origem. Veja [[Glossário Técnico]].

## 6. Pontos importantes para memorizar
- **VPN** = cria um **túnel criptografado** (protege contra espionagem no tráfego).
- **Proxy** = funciona como **procuração** (mascara o IP, mas exige alta confiança no servidor proxy).
- Ambos adicionam uma etapa intermediária que pode gerar pequena latência em troca de privacidade.

## 7. Perguntas para revisão
1. Qual é a diferença fundamental de funcionamento entre uma **VPN** e um **Proxy**?
2. Por que usar um servidor **Proxy** gratuito desconhecido pode ser arriscado?
3. O que significa dizer que a VPN cria um "túnel" na internet?

## 8. Exercícios práticos
1. Liste cenários em que uma **VPN** é mais indicada do que um **Proxy** web (por exemplo, uso de Wi-Fi público em aeroportos ou cafés).

## 9. Referências ao arquivo de origem
- Arquivo de origem: `Privacidade com Proxy e VPN.txt` (e vídeo `Privacidade com Proxy e VPN.mp4`).
- Nota anterior: [[Endereços de IP]] | Próxima nota: [[Introdução - Deep Web e Anonimato]].
