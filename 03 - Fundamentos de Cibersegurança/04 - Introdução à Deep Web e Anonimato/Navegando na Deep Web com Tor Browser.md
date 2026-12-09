# Navegando na Deep Web com Tor Browser

Tags: #deep-web #tor #tor-browser #onion #privacidade #dio

## 1. Objetivo de aprendizagem
Entender como funciona o roteamento em camadas da rede **Tor**, instalar o **Tor Browser** (projeto *open source*) e compreender boas práticas de navegação segura dentro da rede.

## 2. Resumo organizado por tópicos
- **Como funciona a rede Tor:** rede descentralizada com múltiplos nós intermediários (nó de entrada, nós intermediários e nó de saída). O tráfego salta de nó em nó; se um nó tentar espionar, não conhece simultaneamente a origem e o destino final.
- **Troca entre segurança e velocidade:** o roteamento por vários nós aumenta a latência e torna a navegação mais lenta em troca de privacidade.
- **Instalação do Tor Browser:** navegador *open source* derivado do Mozilla Firefox; no Windows, o instalador apenas descompacta os arquivos para uma pasta escolhida.
- **Diretórios de links:** como não há Google tradicional, usam-se diretórios/listas de links (ex.: *Deep Web Links* / buscadores como **DuckDuckGo** versão Onion) e serviços como **ProtonMail** e fóruns. Nem todos os links estão ativos ao mesmo tempo.
- **Detalhe de segurança (*fingerprinting*):** **não maximizar a janela do Tor Browser em tela cheia (*full screen*)**, pois a resolução da janela revela informações comportamentais/de tela que ajudam no rastreamento.

## 3. Explicação dos conceitos importantes
- **Por que não usar tela cheia no Tor:** A dimensão exata da janela do navegador pode servir como assinatura (*browser fingerprinting*) para identificar o usuário entre sessões; manter o tamanho padrão reduz essa exposição.

## 4. Comandos, exemplos e procedimentos
Boas práticas de uso do Tor Browser mostradas na aula:
1. Baixar exclusivamente do site oficial do **Tor Project**.
2. Manter a janela no tamanho padrão (evitar *full screen*).
3. Navegar com cautela — estar na rede Tor não isenta de golpes ou problemas legais ao acessar conteúdo ilícito.

## 5. Termos técnicos e definições
- **Tor Browser:** Navegador *open source* baseado no Firefox configurado para trafegar pela rede Tor. Veja [[Glossário Técnico]].
- **Nó de entrada / Nó de saída (*Tor Nodes*):** Pontos da rede Tor que encaminham o tráfego em camadas criptografadas para preservar o anonimato. Veja [[Glossário Técnico]].

## 6. Pontos importantes para memorizar
- A rede Tor sacrifica **velocidade** (maior latência) em prol de **privacidade**.
- Nunca maximize o Tor Browser em *full screen* para evitar vazamento de dimensões de tela.
- Nem todos os links `.onion` ficam online permanentemente.

## 7. Perguntas para revisão
1. Por que a navegação no Tor Browser é visivelmente mais lenta do que em navegadores convencionais?
2. Como a arquitetura de múltiplos nós protege o usuário caso um dos nós esteja comprometido?
3. Por que não se deve usar o Tor Browser em tela cheia (*full screen*)?

## 8. Exercícios práticos
1. Em uma Máquina Virtual de laboratório, baixe o **Tor Browser** no site oficial, abra-o sem maximizar a janela e teste acessar um mecanismo de busca como o DuckDuckGo.

## 9. Referências ao arquivo de origem
- Arquivo de origem: `Navegando na Deep Web com Tor Browser.txt` (e vídeo `Navegando na Deep Web com Tor Browser.mp4`).
- Nota anterior: [[Dark Web ou Deep Web - O que é]] | Próxima nota: [[Instalando o Tails Linux no VirtualBox]].
