# Terminal Linux - Apresentação

Tags: #linux #fundamentos #terminal #shell #dio

## 1. Objetivo de aprendizagem
Conhecer a estrutura do **terminal Linux**, interpretar as informações do **prompt de comando**, entender a sensibilidade a maiúsculas e minúsculas (*case-sensitive*) e executar os primeiros comandos básicos.

## 2. Resumo organizado por tópicos
- **Acesso à VM via PuTTY:** o instrutor consulta o IP da máquina virtual (`ip a`) e acessa remotamente via **PuTTY** (ajustando fonte e desabilitando o *bell* sonoro).
- **Papel do Terminal e do Shell:** o terminal é o meio de comunicação com o sistema operacional; o **Shell** é o programa intermediário entre o terminal e o **kernel** do sistema.
- **Anatomia do Prompt de Comando (`usuario@maquina:~$`):**
  - `usuario`: usuário logado no momento (ex.: `denilson`).
  - `@` (*at*): indica onde o usuário está conectado.
  - `maquina`: nome do computador/servidor (ex.: `servidor1`, também referenciado localmente como `localhost`).
  - `~` (til): indica que o usuário está em sua pasta pessoal (*home*).
  - `$` (cifrão) vs. `#` (cerquilha/hashtag): `$` indica usuário convencional (com restrições); `#` indica superusuário (`root`), com acesso total ao sistema.
- **Case Sensitivity:** comandos no Linux diferenciam maiúsculas de minúsculas (geralmente são todos em minúsculas).
- **Comandos iniciais:** `ip a`, `date`, `clear` e o atalho `Ctrl + L`.
- **Terminal no Desktop:** também é possível abrir o terminal no Ubuntu Desktop pelo menu de aplicativos, mantendo o mesmo comportamento.

## 3. Explicação dos conceitos importantes
- **Prompt de comando:** Exibe em tempo real quem está logado, em qual host e em qual diretório, além do nível de privilégio (`$` para usuário comum e `#` para `root`).
- **Diferenciação entre maiúsculas e minúsculas:** Diferente de certos contextos do Windows, digitar `Date` ou `datE` no Linux resulta em erro (`command not found`). Os comandos só são executados após pressionar `Enter`.
- **Shell:** Interpretador que recebe os comandos digitados no terminal e os traduz para o kernel do sistema operacional.

## 4. Comandos, exemplos e procedimentos
```bash
# Exibir os endereços IP e interfaces de rede da máquina
ip a

# Exibir a data e a hora atuais do sistema
date

# Erro proposital por usar letra maiúscula
Date
# Saída esperada: Date: command not found

# Limpar a tela do terminal (não apaga arquivos, apenas limpa a visualização)
clear
```
- **Atalho para limpar a tela:** `Ctrl + L` (Ctrl da esquerda + L).

## 5. Termos técnicos e definições
- **Terminal:** Interface de texto usada para enviar comandos ao sistema. Veja [[Glossário Técnico]].
- **Shell:** Programa que faz a intermediação entre o terminal e o kernel. Veja [[Glossário Técnico]].
- **Kernel:** Núcleo do sistema operacional. Veja [[Glossário Técnico]].
- **Prompt:** Linha de entrada de comandos que exibe usuário, hostname, diretório atual e símbolo de privilégio (`$` ou `#`). Veja [[Glossário Técnico]].
- **Root:** Superusuário com acesso administrativo total ao sistema (identificado por `#`). Veja [[Glossário Técnico]].

## 6. Pontos importantes para memorizar
- `$` = usuário comum com restrições; `#` = superusuário (`root`).
- `~` no prompt representa o diretório pessoal do usuário logado.
- Comandos no Linux são **case-sensitive** (sensíveis a maiúsculas e minúsculas).
- `clear` ou `Ctrl + L` apenas limpam a tela; não excluem arquivos.

## 7. Perguntas para revisão
1. O que significam cada uma das partes do prompt `denilson@servidor1:~$`?
2. Qual símbolo no prompt indica que você está logado como superusuário (`root`)?
3. Por que o comando `Date` falha enquanto `date` funciona?
4. Qual comando e qual atalho de teclado servem para limpar a tela do terminal?

## 8. Exercícios práticos
1. Abra o terminal (na VM ou via SSH/PuTTY) e identifique seu usuário, hostname e diretório atual no prompt.
2. Execute `ip a` e anote o endereço IP da máquina.
3. Execute `date`, depois teste `Date` para observar a mensagem de erro e limpe a tela com `Ctrl + L`.

## 9. Referências ao arquivo de origem
- Arquivo de origem: `Terminal Linux Apresentação.txt` (e vídeo `Terminal Linux Apresentação.mp4`).
- Nota anterior: [[Instalando o Linux]] | Próxima nota: [[Obtendo Ajuda no Linux]].
