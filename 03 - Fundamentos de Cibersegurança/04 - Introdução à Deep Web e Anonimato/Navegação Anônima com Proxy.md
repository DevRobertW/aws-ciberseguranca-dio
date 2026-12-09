# Navegação Anônima com Proxy

Tags: #proxy #privacidade #anonimato #redes #navegacao #dio

## 1. Objetivo de aprendizagem
Aprender a configurar a navegação via **Proxy** de duas formas — por **extensão de navegador** e por **configuração manual do sistema operacional (IP + porta)** — e compreender os riscos de servidores proxy públicos gratuitos e erros de opsec.

## 2. Resumo organizado por tópicos
- **Relembrando o conceito:** Proxy atua como uma "procuração" — envia requisições em seu nome usando o IP do servidor proxy.
- **Servidores Proxy gratuitos:** listas públicas (como *Free Proxy* / *Spys.one*) são instáveis: um IP pode funcionar em um minuto e cair (*down*) no minuto seguinte.
- **Método 1 — Extensão no navegador:** instalar extensão de Proxy (ex.: no Chrome), escolher o país (ex.: Holanda), conectar e validar a troca de IP no *DNS Leak Test*.
- **Método 2 — Configuração manual no sistema operacional:**
  - Acessar *Network & Internet → Proxy → Manual Proxy Setup* no Windows.
  - Informar o **endereço IP** (sem espaços extras) e a **porta** do servidor proxy (ex.: `149.202.83.204` e porta correspondente), salvar e validar no *DNS Leak Test*.
- **Erro grave de anonimato (OpSec) alertado na aula:** nunca acesse um site com seu IP real ("de cara limpa") e depois troque para o Proxy continuando na mesma sessão/navegador — o comportamento entrega a correlação! Use VM, outro navegador e aba anônima desde o início.
- **Risco de segurança:** um servidor proxy gratuito comprometido/malicioso pode capturar seu tráfego; só confie em proxies confiáveis em cenários reais.

## 3. Explicação dos conceitos importantes
- **Instabilidade de proxies gratuitos vs. pagos:** Proxies abertos gratuitos sofrem sobrecarga e bloqueios constantes; servem para estudo/teste, mas não para estabilidade ou sigilo crítico.
- **Higiene de sessão:** Misturar navegação direta com navegação via proxy no mesmo navegador/perfil quebra a estratégia de anonimato.

## 4. Comandos, exemplos e procedimentos
Configuração manual de Proxy no Windows:
1. Abrir **Configurações → Rede e Internet → Proxy** (*Change Proxy Settings*).
2. Em **Configuração manual de proxy** (*Manual Proxy Setup*), ativar **Usar servidor proxy**.
3. Preencher **Endereço (IP)** e **Porta**, salvar e validar o novo IP no *DNS Leak Test*.

## 5. Termos técnicos e definições
- **Manual Proxy Setup:** Configuração nativa do sistema operacional para rotear requisições HTTP/web através de um IP e porta de proxy específicos. Veja [[Glossário Técnico]].

## 6. Pontos importantes para memorizar
- Proxies gratuitos caem com frequência e podem ser maliciosos — use apenas para testes pontuais e nunca trafegue dados sensíveis neles.
- Nunca alterne entre IP real e Proxy dentro da mesma sessão de navegador em um site onde busca anonimato.

## 7. Perguntas para revisão
1. Quais são as duas formas de configurar um Proxy mostradas na aula?
2. Por que servidores proxy gratuitos costumam falhar ou ficar lentos?
3. Qual erro comportamental invalida o anonimato ao alternar para um proxy no meio da navegação?

## 8. Exercícios práticos
1. Localize a tela de configuração de Proxy manual no seu sistema operacional (sem precisar ativar um proxy público desconhecido) para saber onde inserir IP e porta.

## 9. Referências ao arquivo de origem
- Arquivo de origem: `Navegação anônima com Proxy.txt` (e vídeo `Navegação anônima com Proxy.mp4`).
- Nota anterior: [[Navegação Anônima com VPN]] | Próxima nota: [[Módulo 04 - Segurança na AWS (Aguardando Aulas)]].
