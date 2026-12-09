# Instalando o Tails Linux no VirtualBox

Tags: #tails #linux #virtualbox #anonimato #tor #edward-snowden #dio

## 1. Objetivo de aprendizagem
Conhecer o sistema operacional **Tails Linux**, seu foco em privacidade sem deixar rastros no computador físico e aprender a executá-lo em uma máquina virtual no VirtualBox conectado à rede Tor.

## 2. Resumo organizado por tópicos
- **O que é o Tails Linux:** distribuição Linux (software livre) voltada à privacidade e ao anonimato na internet, projetada para **não deixar rastros** de navegação na máquina.
- **Uso via pendrive bootável vs. VM:** normalmente roda diretamente de um pendrive USB inicializável sem instalar no HD físico (o que deixa menos vestígios), mas também pode ser testado via **ISO** (~1,3 GB) no VirtualBox.
- **Público e caso histórico:** usado por ativistas, jornalistas, defensores de direitos humanos e citado no caso de **Edward Snowden** (vazamento de dados da NSA).
- **Instalação/Execução no VirtualBox:**
  1. Baixar a imagem **ISO** no site oficial do Tails.
  2. Criar VM no VirtualBox (`Tails`, **2 GB de RAM**, **2 CPUs**) apontando para a ISO.
  3. Iniciar a VM, selecionar idioma/teclado **Portuguese (Brazil)** e carregar o ambiente.
  4. Conectar automaticamente à rede **Tor** (dica prática da aula: caso o botão de conexão fique oculto pela resolução na janela do VirtualBox, usar `Shift + Tab` para focar o botão e pressionar `Enter`).
  5. Abrir o **Tor Browser** integrado e validar o mascaramento de IP (ex.: IP aparecendo nos EUA em vez do Brasil).

## 3. Explicação dos conceitos importantes
- **Sistema amnésico (*Live OS*):** Ao rodar da memória RAM via pendrive ou ISO em modo *live*, tudo o que foi feito na sessão é descartado ao desligar a máquina, evitando rastros locais.

## 4. Comandos, exemplos e procedimentos
Configuração da VM no VirtualBox:
- **Memória RAM:** `2 GB`
- **CPUs:** `2`
- **Mídia:** ISO do Tails (~1,3 GB)
- **Atalho útil na tela do Tor no VirtualBox:** `Shift + Tab` + `Enter` caso o botão de conexão fique fora da área visível.

## 5. Termos técnicos e definições
- **Tails Linux:** Distribuição Linux *live* focada em anonimato, criptografia e roteamento automático pela rede Tor sem gravar rastros no disco local. Veja [[Glossário Técnico]].
- **Pendrive bootável (*Live USB*):** Dispositivo USB preparado para inicializar um sistema operacional completo sem instalá-lo no HD interno. Veja [[Glossário Técnico]].

## 6. Pontos importantes para memorizar
- O Tails foi projetado para **não deixar rastros** na máquina utilizada.
- Todo o tráfego de rede no Tails passa pela rede **Tor**.
- Em VMs no VirtualBox, `Shift + Tab` ajuda a alcançar botões ocultos pela resolução da tela.

## 7. Perguntas para revisão
1. Qual é o principal propósito do **Tails Linux** e por que ele costuma ser usado a partir de um pendrive bootável?
2. Qual caso famoso mencionado na aula utilizou o Tails Linux para manter anonimato?
3. Como verificar, dentro do Tails, se o endereço IP exibido na internet está mascarado?

## 8. Exercícios práticos
1. Baixe a ISO oficial do Tails Linux, crie uma VM com 2 GB de RAM e 2 CPUs no VirtualBox e conecte-se à rede Tor para verificar o IP público atribuído.

## 9. Referências ao arquivo de origem
- Arquivo de origem: `Instalando o T A I L S Linux no Virtual Box.txt` (e vídeo `Instalando o T A I L S Linux no Virtual Box.mp4`).
- Nota anterior: [[Navegando na Deep Web com Tor Browser]] | Próxima nota: [[Navegação Anônima com VPN]].
