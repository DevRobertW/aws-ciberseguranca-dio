# Instalando o Linux

Tags: #linux #fundamentos #ubuntu #dio

## 1. Objetivo de aprendizagem
Compreender a escolha da distribuição **Ubuntu** e a diferença entre as edições **Desktop** e **Server**, entendendo por que o curso inicia em linha de comando na versão **Ubuntu Server 22.04 LTS** antes de abordar o ambiente gráfico.

## 2. Resumo organizado por tópicos
- **Distribuição escolhida:** Ubuntu, por ser uma das distribuições Linux mais utilizadas no mundo.
- **Edições principais do Ubuntu:**
  - **Ubuntu Desktop:** voltada ao usuário final (cliente de serviços, desenvolvedores, tarefas de escritório com editor de texto e planilhas), trazendo ambiente gráfico (GNOME).
  - **Ubuntu Server:** voltada a servidores, serviços e infraestrutura, operada em **linha de comando** (sem ambiente gráfico por padrão).
- **Por que começar com o Server:**
  - Motivo pedagógico: aprender de fato os comandos do Linux.
  - Realidade de mercado e nuvem: ao criar uma máquina virtual na nuvem (como **AWS**, Google Cloud ou Oracle), o sistema operacional utilizado é a versão de servidor, onde se publicam aplicações, configuram-se servidores web e criam-se containers.
- **Download da imagem:** acesso ao site oficial do Ubuntu (`Download -> Ubuntu Server -> opção 2 (manual)`), baixando o arquivo **ISO** da versão **22.04 LTS** para instalação no **VirtualBox**.
- **Outras edições mencionadas no site:** opções para **Cloud** (máquinas virtuais pré-criadas) e sistemas embarcados / **IoT** (Internet das Coisas).

## 3. Explicação dos conceitos importantes
- **Ubuntu Desktop vs. Ubuntu Server:** Embora seja possível instalar um ambiente gráfico no Ubuntu Server, isso não é recomendável em servidores, pois o foco é desempenho, serviços e administração via terminal. No final da trilha, a versão Desktop também é apresentada para uso com ambiente gráfico e ferramentas de desenvolvimento.
- **Arquivo ISO:** É a imagem do sistema operacional utilizada para criar e instalar a máquina virtual no VirtualBox.
- **Conexão com Cloud (AWS):** Máquinas virtuais provisionadas em provedores de nuvem utilizam edições Server gerenciadas por linha de comando; dominar o terminal é pré-requisito para atuar com infraestrutura e nuvem.

## 4. Comandos, exemplos e procedimentos
Procedimento de obtenção da imagem de instalação apresentado na aula:
1. Acessar o site oficial do Ubuntu (buscando por `Ubuntu Server` no navegador).
2. Navegar até **Download** e selecionar **Ubuntu Server**.
3. Escolher a **opção 2 (instalação manual)**.
4. Baixar a imagem **ISO** da versão **Ubuntu Server 22.04 LTS** (clicando em *Download now* caso não inicie automaticamente).
5. Utilizar a ISO para criar a máquina virtual no **VirtualBox**.

## 5. Termos técnicos e definições
- **Distribuição Linux (Distro):** Sistema operacional baseado no kernel Linux acompanhado de ferramentas e pacotes; neste curso, o Ubuntu. Veja [[Glossário Técnico]].
- **Ubuntu Server:** Edição do Ubuntu otimizada para servidores e operação em linha de comando. Veja [[Glossário Técnico]].
- **Ubuntu Desktop:** Edição do Ubuntu com interface gráfica (GNOME) para uso em estações de trabalho. Veja [[Glossário Técnico]].
- **ISO:** Arquivo de imagem de disco usado para instalação de sistemas operacionais. Veja [[Glossário Técnico]].
- **VirtualBox:** Software de virtualização usado para executar máquinas virtuais localmente. Veja [[Glossário Técnico]].

## 6. Pontos importantes para memorizar
- A versão utilizada na base do curso é o **Ubuntu Server 22.04 LTS**.
- Servidores na nuvem (AWS, Google Cloud, Oracle) rodam edições **Server**, sem interface gráfica.
- Aprender linha de comando desde o início é fundamental para infraestrutura, desenvolvimento e cibersegurança.

## 7. Perguntas para revisão
1. Qual é a principal diferença entre o Ubuntu Desktop e o Ubuntu Server?
2. Por que o curso começa utilizando o Ubuntu Server em vez do Ubuntu Desktop?
3. Qual versão específica do Ubuntu Server foi escolhida na aula e qual formato de arquivo é baixado para o VirtualBox?

## 8. Exercícios práticos
1. Acesse o site oficial do Ubuntu e localize as opções de download para **Desktop**, **Server**, **Cloud** e **IoT**.
2. Baixe a imagem ISO do **Ubuntu Server LTS** compatível com sua arquitetura e prepare uma máquina virtual no VirtualBox.

## 9. Referências ao arquivo de origem
- Arquivo de origem: `instalando o linux.txt` (e vídeo correspondente `instalando o linux.mp4`).
- Próxima nota recomendada: [[Terminal Linux - Apresentação]].

## 10. Complemento
> [!NOTE] Conteúdo complementar (não veio diretamente da aula)
> **LTS (Long Term Support):** Indica uma versão de suporte de longo prazo do Ubuntu (5 anos de atualizações de segurança padrão), lançada a cada dois anos em abril (ex.: `22.04` significa abril de 2022). Em ambientes de produção e nuvem, versões LTS são preferidas pela estabilidade.
