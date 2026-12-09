# SOs Baseados em Linux

Tags: #sistemas-operacionais #linux #unix #opensource #cve #cvss #dio

## 1. Objetivo de aprendizagem
Compreender a origem do **Unix** e do **Kernel Linux**, o significado de **Open Source**, as principais famílias de distribuições Linux e o mito de que "Linux não pega vírus", conhecendo o sistema de pontuação de vulnerabilidades **CVE / CVSS**.

## 2. Resumo organizado por tópicos
- **Origem (Unix → Linux):**
  - **Unix (1969):** criado por Ken Thompson, Dennis Ritchie, Douglas McIlroy e Joe Ossanna; inicialmente em *Assembly* (1971) e reescrito em **linguagem C** por Dennis Ritchie em **1973** (permitindo portabilidade e interação próxima ao hardware).
  - **Kernel Linux:** criado originalmente por **Linus Torvalds** (Universidade de Helsinki) com colaboração via Usenet.
- **Linux é o Kernel; Distros são os SOs:** usamos "Linux" no dia a dia, mas tecnicamente Linux é o kernel, e os sistemas completos são as **distribuições (distros)**.
- **Open Source:** não significa obrigatoriamente "gratuito" (*free*), mas **código aberto** que pode ser estudado, modificado e redistribuído sem pagamento de *royalties* por cópia (diferente de licenças proprietárias).
- **Famílias de distribuições citadas:** baseadas em **Debian / Ubuntu** (gerenciador `apt`), **Arch Linux**, **Red Hat / Fedora**, **Mandriva**, **Slackware**, entre outras — incluindo distros especializadas como **Kali Linux**.
- **Mito do "Linux inhackeável":** todo software possui falhas. O Linux sofre menos vírus domésticos porque o Windows é mais popular entre usuários não técnicos, mas o Linux **também possui vulnerabilidades**.
- **CVE e CVSS:** as vulnerabilidades conhecidas são catalogadas em bases **CVE** e classificadas pelo **CVSS (*Common Vulnerability Scoring System*)** em uma escala de **0 a 10** (0 = risco muito baixo; 10 = gravidade crítica).

## 3. Explicação dos conceitos importantes
- **Por que a linguagem C foi decisiva:** Permitir reescrever o Unix (antes em Assembly) em C tornou o código mais legível e portável, mantendo controle de baixo nível sobre o hardware.
- **CVSS (0 a 10):** Permite que times de segurança priorizem quais falhas corrigir primeiro conforme a severidade.

## 4. Comandos, exemplos e procedimentos
Aula conceitual (sem comandos práticos).

## 5. Termos técnicos e definições
- **Unix:** Sistema operacional predecessor criado em 1969, base conceitual para sistemas modernos como Linux. Veja [[Glossário Técnico]].
- **Open Source:** Modelo de licenciamento onde o código-fonte é aberto para edição e redistribuição sem pagamento de royalties. Veja [[Glossário Técnico]].
- **CVE / CVSS:** Catálogo público de vulnerabilidades (*Common Vulnerabilities and Exposures*) e sistema numérico de pontuação de severidade de 0 a 10 (*Common Vulnerability Scoring System*). Veja [[Glossário Técnico]].

## 6. Pontos importantes para memorizar
- **Linux** é o **kernel**; Ubuntu, Debian, Fedora e Kali são **distribuições (distros)**.
- **Open Source** ≠ apenas "de graça"; refere-se à liberdade de acessar, editar e redistribuir o código sem royalties.
- Linux **não é imune** a falhas ou vírus — vulnerabilidades são acompanhadas via **CVE** e medidas pelo **CVSS (0 a 10)**.

## 7. Perguntas para revisão
1. Qual a relação histórica entre o Unix, a linguagem C e o Linux?
2. Por que "Linux é inhackeável" é considerado um mito?
3. O que significa **Open Source** na prática?
4. O que representa uma pontuação **CVSS** próxima de 10?

## 8. Exercícios práticos
1. Acesse o site oficial do CVE (ou NVD) e pesquise uma vulnerabilidade recente de Linux para observar sua descrição e pontuação **CVSS**.

## 9. Referências ao arquivo de origem
- Arquivo de origem: `SOs baseados em Linux.txt` (e vídeo `SOs baseados em Linux.mp4`).
- Nota anterior: [[Windows]] | Próxima nota: [[Instalando o VirtualBox]].
