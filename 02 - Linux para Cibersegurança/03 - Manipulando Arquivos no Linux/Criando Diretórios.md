# Criando Diretórios

Tags: #linux #fundamentos #diretorios #mkdir #dio

## 1. Objetivo de aprendizagem
Aprender a criar diretórios (pastas) no Linux com o comando `mkdir`, compreender onde o usuário comum possui permissão de escrita e navegar utilizando caminhos absolutos e relativos.

## 2. Resumo organizado por tópicos
- **Permissões antes de criar:** na raiz (`/`), um usuário padrão recebe *permissão negada* ao tentar criar diretórios sem privilégios administrativos.
- **Diretório do usuário (`/home/<usuario>`):** é o local onde o usuário comum tem permissão para criar pastas e arquivos (acessível rapidamente com `cd ~`).
- **Comando `mkdir`:** cria novos diretórios no local atual ou em um caminho especificado.
- **Sensibilidade a maiúsculas e minúsculas:** `cd documentos` não acessa `Documentos`.
- **Caminho absoluto vs. relativo:** é possível criar um diretório em outro local sem entrar nele, informando o caminho completo a partir da raiz (`/`).
- **Integração Terminal x Ambiente Gráfico:** diretórios criados pelo terminal no Ubuntu Desktop aparecem imediatamente no gerenciador de arquivos gráfico, e vice-versa.

## 3. Explicação dos conceitos importantes
- **Raiz (`/`) vs. Home (`/home/usuario`):** A raiz do sistema é protegida contra alterações de usuários comuns. Já dentro de `/home/<usuario>`, o usuário tem controle para organizar seus diretórios (ex.: `Documentos`, `Planilhas`).
- **Caminho relativo vs. Caminho absoluto:**
  - *Relativo:* `mkdir Documentos` cria a pasta dentro do diretório onde você está no momento.
  - *Absoluto:* `mkdir /home/denilson/Planilhas/Escolares` indica o caminho completo desde a raiz `/`, funcionando independentemente do diretório atual.
- **Autocompletar (`Tab`):** Pressionar `Tab` ao digitar nomes de diretórios agiliza a digitação e evita erros de maiúsculas/minúsculas.

## 4. Comandos, exemplos e procedimentos
```bash
# Verificar diretório atual e listar conteúdo
pwd
ls

# Ir para a raiz e voltar diretamente para a pasta pessoal do usuário
cd /
cd ~

# Criar diretórios no diretório atual
mkdir Documentos
mkdir Planilhas

# Acessar um diretório (respeitando maiúsculas/minúsculas) e voltar um nível
cd Documentos
cd ..

# Criar arquivos de teste vazios dentro do diretório
touch texto1.txt
touch texto2.txt

# Criar subdiretório indicando o caminho absoluto a partir da raiz
mkdir /home/denilson/Planilhas/Escolares

# Acessar diretamente pelo caminho absoluto
cd /home/denilson/Planilhas
```

## 5. Termos técnicos e definições
- **Diretório:** Estrutura de organização equivalente a uma "pasta" no sistema de arquivos. Veja [[Glossário Técnico]].
- **Diretório raiz (`/`):** O nível mais alto da hierarquia de diretórios do Linux. Veja [[Glossário Técnico]].
- **Diretório Home (`~` ou `/home/usuario`):** Pasta pessoal do usuário onde ele possui permissão de escrita. Veja [[Glossário Técnico]].
- **`mkdir`:** Comando (*make directory*) utilizado para criar diretórios. Veja [[Glossário Técnico]].

## 6. Pontos importantes para memorizar
- `mkdir` cria diretórios; `touch` cria arquivos vazios.
- Nunca use `/` antes do nome se quiser criar uma pasta no diretório atual (ex.: `mkdir /Documentos` tenta criar na raiz).
- `cd ..` sobe um nível na árvore de diretórios; `cd ~` vai direto para a pasta pessoal do usuário.
- Nomes no Linux diferenciam maiúsculas de minúsculas (`Documentos` ≠ `documentos`).

## 7. Perguntas para revisão
1. Por que um usuário comum não consegue executar `mkdir Documentos` dentro de `/`?
2. Qual a diferença entre `mkdir Planilhas` e `mkdir /Planilhas`?
3. Como criar a pasta `Escolares` dentro de `/home/denilson/Planilhas` estando posicionado na raiz `/`?
4. O que faz o comando `cd ..` e o comando `cd ~`?

## 8. Exercícios práticos
1. Vá para sua pasta pessoal (`cd ~`) e crie os diretórios `Documentos` e `Planilhas`.
2. Sem entrar em `Planilhas`, crie dentro dela os subdiretórios `Financeiras` e `Escolares` usando caminho completo.
3. Entre em `Documentos`, crie dois arquivos vazios com `touch` e verifique sua localização com `pwd`.

## 9. Referências ao arquivo de origem
- Arquivo de origem: `Criando diretórios.txt` (e vídeo `Criando diretórios.mp4`).
- Nota anterior: [[Obtendo Ajuda no Linux]] | Próxima nota: [[Excluindo Arquivos e Diretórios]].
