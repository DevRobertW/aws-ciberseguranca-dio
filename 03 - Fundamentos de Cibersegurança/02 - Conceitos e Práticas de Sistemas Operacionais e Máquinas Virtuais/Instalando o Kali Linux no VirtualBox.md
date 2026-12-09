# Instalando o Kali Linux no VirtualBox

Tags: #virtualbox #kali-linux #pentest #ferramentas #grub #dio

## 1. Objetivo de aprendizagem
Conhecer o **Kali Linux**, suas principais ferramentas de segurança ofensiva e perícia, e realizar sua instalação passo a passo em uma máquina virtual no VirtualBox.

## 2. Resumo organizado por tópicos
- **O que é o Kali Linux:** distribuição Linux (obtida em `kali.org`) muito popular entre profissionais de *pentest*, testes de invasão e perícia digital (*forensics*).
- **Ferramentas pré-instaladas citadas:** **Metasploit**, **Nmap**, **Wireshark**, **Aircrack-ng**, entre outras para mapeamento/enumeração de serviços, captura de pacotes e quebra de senhas.
- **Interfaces gráficas disponíveis:** GNOME, **XFCE** (padrão leve mantido na instalação) e KDE.
- **Download:** disponível no `kali.org` tanto como imagem **ISO** (*Installer Images*) quanto como VMs pré-prontas.
- **Instalação no VirtualBox (*Graphical Install*):**
  1. Selecionar idioma (`English`), localização (`Other → South America → Brazil`) e teclado (`Portuguese (Brazilian)` / Brasília).
  2. Definir *hostname* (`kali`), usuário e senha, e fuso horário (`GMT-3` / Distrito Federal).
  3. Particionamento: *Guided - use entire disk* → todos os arquivos em uma partição (*All files in one partition*) → confirmar escrita no disco (*Yes*).
  4. Seleção de ambiente gráfico: manter padrão **XFCE**.
  5. Instalar o **GRUB** (*boot loader*) no disco virtual (`/dev/sda` virtual).
  6. Reiniciar e fazer login com o usuário e senha criados.

## 3. Explicação dos conceitos importantes
- **GRUB (*Grand Unified Bootloader*):** Gerenciador de inicialização que permite escolher qual sistema operacional carregar no boot (muito usado também em máquinas com *dual boot*).
- **Kali Linux no bootcamp:** Será a máquina atacante/de análise nos exercícios futuros de varredura (*Nmap*), captura de pacotes (*Wireshark*) e testes de invasão (*Metasploit*).

## 4. Comandos, exemplos e procedimentos
Resumo do fluxo de instalação:
1. Baixar a ISO recomendada em `kali.org`.
2. Criar VM `Kali` no VirtualBox apontando para a ISO.
3. Iniciar e escolher **Graphical Install**.
4. Usar particionamento guiado no disco inteiro, manter **XFCE**, instalar o **GRUB** no disco virtual e logar após reiniciar.

## 5. Termos técnicos e definições
- **Kali Linux:** Distribuição Linux especializada em *pentest*, segurança ofensiva e perícia digital. Veja [[Glossário Técnico]].
- **GRUB:** Gerenciador de boot (*bootloader*) utilizado pelo Linux para inicializar o sistema operacional (ou alternar em *dual boot*). Veja [[Glossário Técnico]].
- **Nmap / Wireshark / Metasploit / Aircrack-ng:** Ferramentas de segurança nativas do Kali Linux para varredura de rede, análise de pacotes, exploração e auditoria Wi-Fi. Veja [[Glossário Técnico]].

## 6. Pontos importantes para memorizar
- O Kali Linux traz ferramentas como **Nmap**, **Wireshark**, **Metasploit** e **Aircrack-ng** prontas para uso.
- O **GRUB** é o inicializador instalado ao final para carregar o sistema operacional no boot.
- O ambiente gráfico padrão selecionado foi o **XFCE**.

## 7. Perguntas para revisão
1. Cite três ferramentas famosas de segurança disponíveis no Kali Linux mencionadas na aula.
2. Qual é a função do **GRUB** durante a inicialização do Linux?
3. Qual opção de particionamento foi escolhida para simplificar a instalação na VM?

## 8. Exercícios práticos
1. Acesse `kali.org`, explore a seção de downloads (diferenciando *Installer Images* de *Virtual Machines*) e prepare sua VM do Kali Linux no VirtualBox.

## 9. Referências ao arquivo de origem
- Arquivo de origem: `Instalando o Kali Linux no VirtualBox.txt` (e vídeo `Instalando o Kali Linux no VirtualBox.mp4`).
- Nota anterior: [[Instalando o Windows 10 no VirtualBox]] | Próxima nota: [[Introdução - Fundamentos de Redes]].
