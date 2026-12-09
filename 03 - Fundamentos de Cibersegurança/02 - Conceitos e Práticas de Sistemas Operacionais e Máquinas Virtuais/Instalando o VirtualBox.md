# Instalando o VirtualBox

Tags: #virtualizacao #virtualbox #laboratorio #ciberseguranca #dio

## 1. Objetivo de aprendizagem
Compreender o conceito de **virtualização** e instalar o **Oracle VM VirtualBox** para criar um laboratório isolado onde múltiplos sistemas operacionais possam rodar simultaneamente sem formatar o computador físico.

## 2. Resumo organizado por tópicos
- **O que é o VirtualBox:** software gratuito de virtualização criado originalmente pela Innotek, adquirida pela Sun Microsystems e posteriormente pela **Oracle** (*Oracle VirtualBox*).
- **Virtualização na prática:** permite executar outros sistemas operacionais (Windows XP, Windows 10, Kali Linux, Tails Linux) sobre o sistema principal (*host*) consumindo recursos de forma **isolada**.
- **Vantagem para cibersegurança:** não exige máquinas físicas extras nem formatação do disco principal, e isola experimentos de ataque/defesa.
- **Download e instalação:**
  1. Acessar a página oficial de download do VirtualBox e escolher o pacote correspondente ao **host** (Windows, macOS ou Linux).
  2. Executar o instalador (*Next → Next → Finish*), aceitando a instalação do **adaptador de rede virtual** para que as VMs tenham acesso à internet pela placa de rede do host.

## 3. Explicação dos conceitos importantes
- **Host vs. Guest (Máquina Virtual):** O computador físico que roda o VirtualBox é o *host*; cada sistema operacional instalado dentro do VirtualBox é uma máquina virtual (*guest*) isolada.

## 4. Comandos, exemplos e procedimentos
Fluxo de instalação apresentado na aula:
1. Baixar o instalador para o sistema operacional do seu computador (*host*).
2. Seguir o assistente de instalação padrão.
3. Permitir a instalação das interfaces/adaptadores de rede virtuais solicitados durante o processo.

## 5. Termos técnicos e definições
- **Virtualização:** Tecnologia que permite executar múltiplos sistemas operacionais isolados sobre um mesmo hardware físico. Veja [[Glossário Técnico]].
- **Host:** Computador/sistema operacional físico principal que hospeda as máquinas virtuais. Veja [[Glossário Técnico]].

## 6. Pontos importantes para memorizar
- O **VirtualBox** permite rodar Windows, Kali Linux e Tails Linux isolados dentro do mesmo computador.
- O adaptador de rede instalado pelo VirtualBox é o que permite às VMs acessarem a rede e a internet.

## 7. Perguntas para revisão
1. Por que a virtualização é essencial para montar laboratórios de cibersegurança?
2. Para que serve o adaptador de rede instalado junto com o VirtualBox?

## 8. Exercícios práticos
1. Baixe e instale o **Oracle VirtualBox** no seu sistema operacional atual e confirme que a janela principal abre corretamente.

## 9. Referências ao arquivo de origem
- Arquivo de origem: `Instalando o VirtualBox.txt` (e vídeo `Instalando o VirtualBox.mp4`).
- Nota anterior: [[SOs Baseados em Linux]] | Próxima nota: [[Instalando o Windows XP no VirtualBox]].
