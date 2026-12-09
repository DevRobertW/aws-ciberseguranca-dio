# Filtrando a Exibição de Arquivos

Tags: #linux #fundamentos #filtros #pipe #more #dio

## 1. Objetivo de aprendizagem
Aprender a paginar listagens longas com `|` (*pipe*) e `more`, utilizar o autocompletar (`Tab`) e aplicar filtros avançados de nomes com curingas (`*`, `?`) e intervalos/negações (`[ ]`, `^`).

## 2. Resumo organizado por tópicos
- **Paginação sem barra de rolagem (`| more`):** em terminais sem barra de rolagem (como diretamente no console da VM), usa-se `ls | more` para ler a saída aos poucos com `Enter` e encerrar com `Ctrl + C`.
- **Autocompletar (`Tab`):** pressionar `Tab` uma vez completa o nome único; pressionar duas vezes lista todas as correspondências possíveis.
- **Curingas principais:**
  - `*` (asterisco): substitui **qualquer quantidade** de caracteres (inclusive zero).
  - `?` (interrogação): substitui **exatamente um** caractere naquela posição.
- **Filtros por sequência e lista (`[ ]`):**
  - `[1-3]`: intervalo numérico (ex.: `arquivo[1-3].txt` lista 1, 2 e 3).
  - `[2,5]`: lista específica (ex.: `arquivo[2,5].txt` lista apenas 2 e 5).
  - `[^2,5]` ou `[^3-5]`: negação com circunflexo `^` (lista todos, **exceto** os indicados).
- **Onde criar arquivos de teste:** tentativas de `touch` em `/etc` ou `/` falham por falta de permissão; o usuário comum deve trabalhar em `/home/<usuario>` (`cd ~`).
- **Histórico rápido com setas:** setas `↑` e `↓` recuperam comandos digitados anteriormente para reutilização rápida.

## 3. Explicação dos conceitos importantes
- **Pipe (`|`):** Conhecido historicamente como "conexão", o *pipe* redireciona a saída de um comando (ex.: `ls`) para a entrada de outro comando (ex.: `more`).
- **`*` vs. `?`:** O `*` é aberto (qualquer tamanho de texto), enquanto `?` exige precisão posicional (ex.: `m?g*` exige `m` na 1ª posição, qualquer caractere na 2ª, `g` na 3ª, e qualquer coisa depois).
- **Aplicação prática dos filtros:** Embora testados com `ls`, esses mesmos padrões funcionam em comandos como `cp` (copiar) e `rm` (excluir).

## 4. Comandos, exemplos e procedimentos
```bash
# Paginar saída longa de arquivos em /etc
cd /etc
ls | more
# Pressionar Enter para avançar; Ctrl + C para sair

# Listar arquivo específico ou usar filtros com curingas
ls passwd
ls p*
ls sys*

# Usar '?' para posições exatas de caracteres
ls m?g*          # Ex.: magic, magic.mime
ls g?o*          # Ex.: group, group-, groff
ls ?sh*          # Ex.: ssh

# Criar arquivos sequenciais no diretório home para testar filtros
cd ~
touch arquivo1.txt arquivo2.txt arquivo3.txt arquivo4.txt arquivo5.txt

# Filtrar intervalos, listas específicas e negações
ls arquivo[1-3].txt     # Lista 1, 2 e 3
ls arquivo[2,5].txt     # Lista apenas 2 e 5
ls arquivo[^2,5].txt    # Lista todos, exceto 2 e 5
ls arquivo[^3-5].txt    # Lista todos, exceto de 3 até 5
```

## 5. Termos técnicos e definições
- **Pipe (`|`):** Operador que conecta a saída de um comando à entrada de outro. Veja [[Glossário Técnico]].
- **`more`:** Utilitário de paginação para leitura de saídas longas no terminal. Veja [[Glossário Técnico]].
- **Curinga `?`:** Representa um único caractere qualquer em uma posição específica. Veja [[Glossário Técnico]].
- **Colchetes `[ ]` e `^`:** Definem conjuntos/intervalos de caracteres permitidos ou negados (`^`). Veja [[Glossário Técnico]].

## 6. Pontos importantes para memorizar
- `*` = qualquer quantidade de caracteres; `?` = exatamente 1 caractere.
- `[1-3]` = de 1 a 3; `[2,5]` = apenas 2 e 5; `[^3-5]` = exceto de 3 a 5.
- `ls | more` resolve a falta de barra de rolagem no console direto da VM.
- Use `Tab` duas vezes para descobrir nomes parecidos sem precisar digitar tudo.

## 7. Perguntas para revisão
1. Para que serve o caractere pipe (`|`) no comando `ls | more`?
2. Qual a diferença entre `ls p*` e `ls p?`?
3. Como listar apenas os arquivos `arquivo1.txt`, `arquivo4.txt` e `arquivo5.txt` usando negação (`^`)?
4. O que acontece ao pressionar `Tab` duas vezes após digitar `ls pa` em `/etc`?

## 8. Exercícios práticos
1. Crie 6 arquivos (`doc1.txt` a `doc6.txt`) na sua pasta pessoal.
2. Liste apenas do `doc2.txt` ao `doc4.txt` usando `[ ]`.
3. Liste todos os arquivos `doc*.txt` exceto `doc1.txt` e `doc6.txt` usando negação.
4. Acesse `/etc` e pratique `ls | more` e filtros com `?` (ex.: `ls ?sh*`).

## 9. Referências ao arquivo de origem
- Arquivo de origem: `Filtrando a exibição de arquivos.txt` (e vídeo `Filtrando a exibição de arquivos.mp4`).
- Nota anterior: [[Localizando Arquivos]] | Próxima nota: [[Trabalhando com Arquivos de Texto]].
