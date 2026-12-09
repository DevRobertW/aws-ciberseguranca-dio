# Trabalhando com Arquivos de Texto

Tags: #linux #fundamentos #editores #vi #nano #cat #dio

## 1. Objetivo de aprendizagem
Compreender que as configurações do Linux são baseadas em arquivos de texto e aprender a visualizar conteúdos (`cat`) e editar arquivos no terminal utilizando os editores **vi** e **nano**.

## 2. Resumo organizado por tópicos
- **Configuração via texto no Linux:** serviços como servidor web ou servidor de arquivos são configurados editando arquivos de texto (equivalente conceitual ao Bloco de Notas no Windows).
- **Visualização rápida (`cat`):** exibe o conteúdo completo de um arquivo de texto no terminal sem abri-lo para edição.
- **Editor `vi`:**
  - Editor tradicional ("raiz") presente praticamente em qualquer Linux.
  - Possui modos separados: ao abrir, inicia no modo de navegação/comandos; para digitar, é preciso entrar no **modo de inserção** (`i`).
  - Para salvar e sair: pressionar `Esc` (sair do modo de inserção), digitar `:wq` (*write* + *quit*) e pressionar `Enter`.
- **Editor `nano`:**
  - Interface mais amigável e intuitiva, adotada como padrão no curso.
  - Já abre pronto para digitar e exibe os atalhos no rodapé (`^` representa `Ctrl`).
  - Salvar: `Ctrl + O` (confirmar nome com `Enter`); Sair: `Ctrl + X`.
- **Cuidado com permissões e caminhos:** ao editar arquivos do sistema (como `/etc/ssh/sshd_config`), é necessário usar privilégios administrativos (`root` ou `sudo`) e informar o caminho correto; caso contrário, o editor cria um arquivo novo no diretório atual.

## 3. Explicação dos conceitos importantes
- **`vi` vs. `nano`:** O `vi` é mais complexo para iniciantes porque exige alternar entre modo de navegação (`Esc`) e modo de inserção (`i`), além de comandos com dois pontos (`:wq`). O `nano` é mais direto e recomendado no início, mas conhecer o básico do `vi` é essencial porque ele pode ser o único editor disponível em alguns sistemas.
- **Abrir existente vs. Criar novo:** Tanto `vi arquivo.txt` quanto `nano arquivo.txt` abrem o arquivo se ele existir no diretório informado, ou preparam um novo arquivo (*new file*) se ele não existir.

## 4. Comandos, exemplos e procedimentos
```bash
# Visualizar o conteúdo de um arquivo de texto
cat leiame.txt

# Abrir ou criar arquivo com o vi
vi leiame.txt
# Fluxo no vi:
# 1. Pressionar 'i' para entrar no modo INSERT (edição)
# 2. Digitar o texto usando as setas do teclado para mover
# 3. Pressionar 'Esc' para sair do modo de inserção
# 4. Digitar ':wq' e pressionar Enter para salvar (w) e sair (q)

# Abrir ou criar arquivo com o nano
nano leiame.txt
# Fluxo no nano:
# 1. Digitar normalmente
# 2. Pressionar Ctrl + O e depois Enter para salvar
# 3. Pressionar Ctrl + X para sair

# Exemplo de edição de arquivo de configuração do SSH informando caminho completo
nano /etc/ssh/sshd_config
```

## 5. Termos técnicos e definições
- **`cat`:** Comando que concatena e exibe o conteúdo de arquivos de texto no terminal. Veja [[Glossário Técnico]].
- **`vi`:** Editor de texto clássico em linha de comando baseado em modos (navegação e inserção). Veja [[Glossário Técnico]].
- **`nano`:** Editor de texto simples em terminal com atalhos visíveis no rodapé. Veja [[Glossário Técnico]].
- **Modo de inserção (`INSERT`):** Estado do editor `vi` ativado pela tecla `i` que permite digitar texto. Veja [[Glossário Técnico]].

## 6. Pontos importantes para memorizar
- Toda configuração no Linux é feita em arquivos de texto.
- No `vi`: `i` para editar, `Esc` para voltar ao modo comando, `:wq` para salvar e sair.
- No `nano`: `Ctrl + O` + `Enter` para salvar, `Ctrl + X` para sair.
- `cat` apenas **exibe** o conteúdo; para modificar, use `nano` ou `vi`.

## 7. Perguntas para revisão
1. Por que os editores de texto no terminal são tão importantes na administração de servidores Linux?
2. Qual a sequência de teclas para digitar, salvar e sair de um arquivo no editor `vi`?
3. O que significa o símbolo `^` exibido nos atalhos do rodapé do `nano` (ex.: `^O`, `^X`)?
4. O que acontece se você digitar `nano sshd_config` dentro da sua pasta pessoal em vez de `nano /etc/ssh/sshd_config`?

## 8. Exercícios práticos
1. Crie uma pasta `textos` no seu diretório pessoal e crie o arquivo `teste_vi.txt` usando o `vi` (entre com `i`, escreva uma frase, saia com `Esc` e salve com `:wq`).
2. Visualize o conteúdo do arquivo criado usando `cat teste_vi.txt`.
3. Edite o mesmo arquivo usando `nano teste_vi.txt`, adicione uma segunda linha, salve com `Ctrl + O` e saia com `Ctrl + X`.

## 9. Referências ao arquivo de origem
- Arquivo de origem: `k Trabalhando com arquivos de texto.txt` (e vídeo `k Trabalhando com arquivos de texto.mp4`).
- Nota anterior: [[Filtrando a Exibição de Arquivos]] | Próxima nota: [[Histórico de Comandos]].
