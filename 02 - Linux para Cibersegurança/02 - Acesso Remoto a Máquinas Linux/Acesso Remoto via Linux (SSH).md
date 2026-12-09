# Acesso Remoto via Linux (SSH)

Tags: #linux #ciberseguranca #ssh #acesso-remoto #rede #dio

## 1. Objetivo de aprendizagem
Aprender a realizar acesso remoto a servidores ou máquinas virtuais Linux diretamente a partir de outro terminal Linux usando o comando `ssh`, sem necessidade de softwares de terceiros como o PuTTY.

## 2. Resumo organizado por tópicos
- **Acesso remoto de Linux para Linux:** ao contrário do Windows (onde se usou o PuTTY), no Linux o cliente SSH já está disponível diretamente no terminal.
- **Sintaxe do comando `ssh`:** `ssh <usuario>@<ip_destino>` (ex.: `ssh denilson@10.0.0.123`).
- **Primeira conexão:** o sistema solicita confirmação da autenticidade do host digitando a palavra `yes` por extenso, seguida da senha do usuário remoto.
- **Verificação pós-conexão:** após autenticar, o prompt muda para o host remoto (ex.: `servidor1`) e comandos como `ip a` passam a exibir os dados da máquina de destino.
- **Abrangência:** funciona tanto para VMs locais (VirtualBox) quanto para servidores físicos ou máquinas remotas em outra cidade/país.

## 3. Explicação dos conceitos importantes
- **PuTTY no Linux:** Embora exista versão do PuTTY para Linux, ela não é necessária porque o terminal nativo já possui o comando `ssh`.
- **Confirmação `yes` na primeira conexão:** Quando você conecta pela primeira vez a um servidor SSH, o cliente pede para digitar `yes` (não basta apenas `y`) para confirmar que confia naquele destino.

## 4. Comandos, exemplos e procedimentos
```bash
# Conectar remotamente a um servidor Linux informando usuário e IP
ssh denilson@10.0.0.123

# Na primeira conexão, confirmar digitando:
# yes
# Em seguida, informar a senha do usuário remoto

# Já dentro do servidor remoto, conferir o IP da máquina de destino
ip a
```

## 5. Termos técnicos e definições
- **SSH (Secure Shell):** Protocolo e utilitário de linha de comando para acesso remoto seguro a servidores Linux. Veja [[Glossário Técnico]].
- **PuTTY:** Cliente SSH gráfico muito usado no Windows para conectar a servidores Linux. Veja [[Glossário Técnico]].

## 6. Pontos importantes para memorizar
- Sintaxe padrão: `ssh usuario@ip`.
- Na primeira conexão, digite `yes` por extenso quando solicitado.
- De Linux para Linux, o terminal nativo já resolve o acesso via `ssh` sem instalar programas extras.

## 7. Perguntas para revisão
1. É necessário instalar o PuTTY em uma máquina Ubuntu Desktop para acessar um Ubuntu Server remotamente?
2. Qual é a sintaxe básica do comando `ssh` para conectar com o usuário `denilson` no IP `10.0.0.123`?
3. O que deve ser digitado quando o SSH pede confirmação na primeira conexão com um novo servidor?

## 8. Exercícios práticos
1. Descubra o IP da sua VM Ubuntu Server usando `ip a`.
2. A partir de outro terminal Linux (ou WSL/host), conecte à VM usando `ssh <usuario>@<ip>`.
3. Confirme que está na máquina remota executando `hostname` ou `ip a`.

## 9. Referências ao arquivo de origem
- Arquivo de origem: `Acesso remoto via Linux.txt` (e vídeo `Acesso remoto via Linux.mp4`).
- Nota anterior: [[Adicionando Usuários a Grupos]] | Próxima nota: [[Liberando Acesso Remoto do Usuário Root]].
