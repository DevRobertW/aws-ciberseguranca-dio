# Conceitos Base sobre Sistemas Operacionais

Tags: #sistemas-operacionais #kernel #shell #cli #gui #dio

## 1. Objetivo de aprendizagem
Entender o que é um **Sistema Operacional (SO)**, suas funções essenciais de gerenciamento de recursos e a relação entre **Usuário → Aplicação → Shell/Interface → Kernel → Hardware**.

## 2. Resumo organizado por tópicos
- **Definição de SO:** software intermediário entre o usuário/aplicações e o hardware; traduz entradas (teclado, mouse) para linguagem de máquina (binário) e devolve as saídas.
- **Funções principais do SO:**
  - Gerenciamento de processos e *threads* (processamento paralelo e *task scheduling* / agendamento na CPU).
  - Alocação de memória RAM (memória volátil).
  - Gerenciamento de dispositivos e *drivers* (teclado, mouse, rede).
  - Gerenciamento de arquivos, segurança (controle de acesso) e monitoramento de erros/logs (ex.: tela azul no Windows).
- **Recursos oferecidos:** plataforma para aplicativos, abstração de sistema de arquivos, suporte a rede/internet e interface de usuário (**CLI** ou **GUI**).
- **Componentes centrais:**
  - **Shell (CLI):** interface de linha de comando (terminal, DOS, PowerShell) que recebe instruções em texto e repassa ao SO.
  - **Kernel:** núcleo ("coração") do SO que conversa diretamente com o hardware, gerenciando I/O (*input/output*), memória e processos em baixo nível.
- **Exemplos de SOs:** Windows, macOS, Linux, Android, iOS.

## 3. Explicação dos conceitos importantes
- **Todo SO tem um Kernel:** Embora se fale muito em "Kernel Linux", Windows, macOS e Unix também possuem seus próprios kernels.
- **Por que preferir CLI em cibersegurança:** Embora menos amigável visualmente no início, a linha de comando é mais rápida e produtiva para administração e segurança do que navegar apenas por cliques gráficos.

## 4. Comandos, exemplos e procedimentos
Fluxo de comunicação apresentado na aula:
`Usuário → Aplicação → Sistema Operacional (Shell / GUI → Kernel) → Hardware` (e retorno no sentido inverso).

## 5. Termos técnicos e definições
- **Kernel:** Núcleo central do sistema operacional responsável pela comunicação direta com o hardware (CPU, memória, I/O). Veja [[Glossário Técnico]].
- **Shell / CLI (*Command Line Interface*):** Interface de linha de comando que interpreta comandos de texto para o sistema operacional. Veja [[Glossário Técnico]].
- **Drivers:** Softwares que permitem ao sistema operacional reconhecer e operar dispositivos de hardware. Veja [[Glossário Técnico]].
- **Task Scheduling:** Agendamento das tarefas e processos que disputam o tempo do processador. Veja [[Glossário Técnico]].

## 6. Pontos importantes para memorizar
- O **SO** traduz comandos humanos para linguagem binária (hardware) e vice-versa.
- **Kernel** = coração do SO (nível hardware); **Shell** = interface texto que conversa com o SO.
- Processos, memória RAM, drivers, arquivos e segurança são gerenciados pelo SO.

## 7. Perguntas para revisão
1. Qual é o papel do sistema operacional entre o usuário e o hardware?
2. Qual é a diferença entre **Shell** e **Kernel**?
3. Cite quatro funções essenciais desempenhadas por um sistema operacional.

## 8. Exercícios práticos
1. Abra o monitor de processos do seu sistema atual (Gerenciador de Tarefas no Windows ou `top`/`htop` no Linux) e observe processos, uso de CPU e alocação de memória RAM.

## 9. Referências ao arquivo de origem
- Arquivo de origem: `Conceitos base sobre sistemas operacionais.txt` (e vídeo `Conceitos base sobre sistemas operacionais.mp4`).
- Nota anterior: [[Introdução - Sistemas Operacionais e VMs]] | Próxima nota: [[Windows]].
