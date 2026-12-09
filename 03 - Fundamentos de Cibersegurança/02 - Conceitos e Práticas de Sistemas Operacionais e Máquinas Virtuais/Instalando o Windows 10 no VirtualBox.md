# Instalando o Windows 10 no VirtualBox

Tags: #virtualbox #windows-10 #laboratorio #dio

## 1. Objetivo de aprendizagem
Configurar e instalar uma máquina virtual com **Windows 10** no VirtualBox, ajustando CPU, memória RAM, disco dinâmico e configurações iniciais de usuário e privacidade.

## 2. Resumo organizado por tópicos
- **Configuração da VM no VirtualBox:**
  - Nome: `Windows 10` + seleção da imagem ISO (usando *Skip* na instalação desassistida, se aplicável).
  - Recursos alocados na aula: **2 CPUs**, **4 GB de RAM** (para rodar com fluidez) e disco de **50 GB** sem marcar *Pre-allocated* (dinâmico).
- **Assistente de instalação:** escolher idioma/teclado (**Português Brasil / ABNT2**), selecionar *"I don't have a product key"* e edição **Home**.
- **Reinicializações e OOBE (configuração inicial):** selecionar região Brasil, layout ABNT2, pular etapas opcionais, entrar com conta Outlook/Microsoft (ou configurar PIN de 6 dígitos) e recusar (*Decline*) opções de telemetria/localização desnecessárias no laboratório.

## 3. Explicação dos conceitos importantes
- **Dimensionamento de recursos na VM:** O Windows 10 é mais pesado que o XP; alocar 2 vCPUs e 4 GB de RAM evita lentidão durante a instalação e os testes.

## 4. Comandos, exemplos e procedimentos
Parâmetros da VM configurados na aula:
- **CPUs:** `2`
- **Memória RAM:** `4096 MB` (4 GB)
- **Disco Virtual:** `50 GB` (dinâmico, sem *Pre-allocated*)
- **Teclado:** Português (ABNT2)

## 5. Termos técnicos e definições
- **ABNT2:** Padrão brasileiro de layout de teclado (com tecla `Ç`). Veja [[Glossário Técnico]].

## 6. Pontos importantes para memorizar
- Desmarque *Pre-allocated* para criar o disco de 50 GB rapidamente no modo dinâmico.
- Sistemas modernos em VM exigem mais RAM (4 GB) e ao menos 2 CPUs para boa fluidez.

## 7. Perguntas para revisão
1. Quantos GB de RAM, CPUs e disco foram alocados para a VM do Windows 10 na aula?
2. Por que não marcar *Pre-allocated* ao criar o disco de 50 GB?

## 8. Exercícios práticos
1. Revise as configurações de hardware de suas VMs no VirtualBox para garantir que não ultrapassem a capacidade física do seu computador *host*.

## 9. Referências ao arquivo de origem
- Arquivo de origem: `Instalando o Windows 10 no VirtualBox.txt` (e vídeo `Instalando o Windows 10 no VirtualBox.mp4`).
- Nota anterior: [[Instalando o Windows XP no VirtualBox]] | Próxima nota: [[Instalando o Kali Linux no VirtualBox]].
