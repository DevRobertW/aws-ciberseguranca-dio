# Navegação Anônima com VPN

Tags: #vpn #privacidade #anonimato #windscribe #redes #dio

## 1. Objetivo de aprendizagem
Praticar a configuração e o uso de um cliente **VPN** (**Windscribe**) para mascarar a localização/IP real e criar um túnel criptografado de navegação, validando a mudança de IP em ferramentas de teste DNS/IP.

## 2. Resumo organizado por tópicos
- **Ferramenta utilizada:** **Windscribe** (possui plano gratuito com limite de tráfego/servidores — 2 GB sem confirmar e-mail — e plano pago com mais localizações).
- **Fluxo prático apresentado:**
  1. Baixar o instalador no site oficial do Windscribe e instalar no sistema.
  2. Criar conta (o sistema pode gerar usuário aleatório e senha forte automaticamente) e fazer login no aplicativo.
  3. Verificar o IP e cidade reais antes de conectar (usando o site **DNS Leak Test**).
  4. Selecionar uma localização gratuita (ex.: Miami ou França) e conectar.
  5. Atualizar o **DNS Leak Test** e confirmar que o IP público e o país exibidos passaram a ser os do servidor VPN.

## 3. Explicação dos conceitos importantes
- **Túnel VPN na prática:** Além de alterar a geolocalização visível aos sites (ex.: de Foz do Iguaçu para França/Miami), a VPN encapsula e criptografa o tráfego entre seu dispositivo e o servidor VPN.
- **DNS Leak Test:** Ferramenta web usada para conferir qual endereço IP e servidores DNS estão visíveis externamente, validando se a VPN está realmente protegendo a conexão.

## 4. Comandos, exemplos e procedimentos
Procedimento prático de verificação:
1. Acessar o **DNS Leak Test** com a VPN desligada → anotar IP/cidade real.
2. Conectar ao servidor VPN escolhido no Windscribe.
3. Recarregar o **DNS Leak Test** → confirmar novo IP e país de saída.

## 5. Termos técnicos e definições
- **DNS Leak Test:** Ferramenta online usada para verificar qual IP público e servidor DNS estão expostos na navegação. Veja [[Glossário Técnico]].
- **Windscribe:** Serviço/cliente de VPN utilizado na aula prática em versões gratuita e paga. Veja [[Glossário Técnico]].

## 6. Pontos importantes para memorizar
- Sempre teste se o IP/DNS realmente mudou após conectar a VPN.
- Contas gratuitas costumam ter limite de dados (GB) e menos países disponíveis.

## 7. Perguntas para revisão
1. Como validar na prática se uma VPN está mascarando seu endereço IP corretamente?
2. Além de mudar a localização exibida do IP, o que mais a VPN faz pelo tráfego de rede?

## 8. Exercícios práticos
1. Teste uma conexão VPN em laboratório e compare o resultado exibido no *DNS Leak Test* antes e depois de conectar.

## 9. Referências ao arquivo de origem
- Arquivo de origem: `Navegação anônima com VPN.txt` (e vídeo `Navegação anônima com VPN.mp4`).
- Nota anterior: [[Instalando o Tails Linux no VirtualBox]] | Próxima nota: [[Navegação Anônima com Proxy]].
