# Instalando o Windows XP no VirtualBox

Tags: #virtualbox #windows-xp #laboratorio #sistema-legado #dio

## 1. Objetivo de aprendizagem
Configurar e instalar uma máquina virtual com **Windows XP** no VirtualBox para compor o laboratório de testes com sistemas legados.

## 2. Resumo organizado por tópicos
- **Criação da VM no VirtualBox:** *New*, nome `WinXP` (ou `Windows XP`), **2048 MB (2 GB) de RAM** e disco virtual de **20 GB** no modo **Dynamically Allocated** (alocação dinâmica).
- **Por que usar disco dinâmico (*Dynamically Allocated*):** reserva o limite máximo de 20 GB, mas ocupa no HD físico apenas o espaço realmente utilizado, tornando a criação muito mais rápida do que *Pre-allocated*.
- **Boot pela ISO e instalação clássica:** selecionar a ISO do Windows XP, iniciar, aceitar o contrato (`F8`), selecionar a partição única, formatar e aguardar a cópia de arquivos e reinicializações (sem pressionar tecla para dar boot novamente pelo CD após reiniciar).
- **Configuração final:** região/horário (Brasília), chave de produto (serial fornecido no material do curso) e senha de administrador.
- **Verificação:** após o boot final, testar a conectividade de rede acessando o navegador.

## 3. Explicação dos conceitos importantes
- **Alocação dinâmica vs. Pré-alocada:** No modo dinâmico, o arquivo do disco virtual cresce conforme os dados são gravados; no pré-alocado, o VirtualBox reserva os 20 GB imediatamente, demorando mais.
- **Uso em laboratório:** O Windows XP é um sistema legado sem suporte oficial, útil em laboratório controlado para compreender vulnerabilidades históricas.

## 4. Comandos, exemplos e procedimentos
Resumo dos parâmetros da VM usados na aula:
- **Memória RAM:** `2048 MB` (2 GB)
- **Disco Virtual:** `20 GB` (*Dynamically Allocated*)
- **Fuso horário:** Brasília (`GMT-3`)

## 5. Termos técnicos e definições
- **Alocação Dinâmica (*Dynamically Allocated*):** Modo de disco virtual que expande o arquivo no disco físico apenas conforme a necessidade, até o limite configurado. Veja [[Glossário Técnico]].

## 6. Pontos importantes para memorizar
- Use **alocação dinâmica** para criar discos virtuais rapidamente sem travar espaço imediato do HD.
- Após a primeira reinicialização da instalação, não dê boot novamente pela ISO/CD — deixe seguir pelo disco virtual.

## 7. Perguntas para revisão
1. Qual é a diferença entre disco virtual *Dynamically Allocated* e *Pre-allocated*?
2. Por que o Windows XP é instalado em um laboratório de cibersegurança?

## 8. Exercícios práticos
1. Crie uma VM no VirtualBox com 2 GB de RAM e disco dinâmico de 20 GB para praticar o fluxo de criação de hardware virtual.

## 9. Referências ao arquivo de origem
- Arquivo de origem: `Instalando o Windows XP no VirtualBox.txt` (e vídeo `Instalando o Windows XP no VirtualBox.mp4`).
- Nota anterior: [[Instalando o VirtualBox]] | Próxima nota: [[Instalando o Windows 10 no VirtualBox]].
