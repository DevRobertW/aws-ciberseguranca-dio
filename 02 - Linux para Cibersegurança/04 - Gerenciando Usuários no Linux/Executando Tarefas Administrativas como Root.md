# Executando Tarefas Administrativas como Root

Tags: #linux #ciberseguranca #sudo #root #privilegios #dio

## 1. Objetivo de aprendizagem
Entender por que determinados usuários conseguem executar tarefas administrativas com `sudo`, como os grupos `adm` e `sudo` e o arquivo `/etc/sudoers` controlam esses privilégios, e como a propriedade de arquivos criados com `sudo` é atribuída.

## 2. Resumo organizado por tópicos
- **Por que o usuário padrão da instalação tem privilégios:** durante a instalação do Ubuntu, o usuário criado inicialmente é adicionado automaticamente aos grupos `adm` e `sudo`.
- **Verificando grupos no sistema (`/etc/group`):** `cat /etc/group` exibe todos os grupos e os usuários pertencentes a cada um.
- **Comando `sudo`:** permite que um usuário autorizado execute uma tarefa específica invocando privilégios de administrador.
- **Qual senha o `sudo` solicita:** pede a **senha do próprio usuário** que está executando o comando (e não a senha do `root`). Após digitar uma vez, o sistema mantém uma janela temporária sem pedir novamente em comandos seguidos.
- **Dono dos arquivos criados com `sudo`:** ao executar `sudo mkdir aula` ou `sudo touch texto1.txt`, o dono passa a ser `root`, exigindo `sudo` também para excluí-los depois.
- **Arquivo `/etc/sudoers`:** define quais usuários e grupos têm permissão para usar `sudo` (ex.: grupos `admin` e `sudo`). Só pode ser lido com privilégios (`sudo cat /etc/sudoers`).

## 3. Explicação dos conceitos importantes
- **Princípio de privilégio delegado (`sudo`):** Um usuário recém-criado posteriormente não nasce com direito de usar `sudo`; ele só adquire esse poder se for incluído nos grupos autorizados (`adm` / `sudo`) ou configurado em `/etc/sudoers`.
- **Propriedade (`root`):** Mesmo dentro de uma pasta criada com `sudo`, um usuário comum não consegue criar ou apagar arquivos diretamente sem `sudo`, pois o diretório pertence ao `root`.

## 4. Comandos, exemplos e procedimentos
```bash
# Visualizar grupos do sistema e confirmar participação em adm e sudo
cat /etc/group

# Tentar criar diretório na raiz sem privilégios (falha: Permission denied)
cd /
mkdir aula

# Criar diretório na raiz usando sudo (pede a senha do próprio usuário)
sudo mkdir aula
ls -l

# Criar e remover arquivo dentro do diretório pertencente ao root
cd aula
sudo touch texto1.txt
sudo rm texto1.txt

# Remover diretório pertencente ao root
cd /
sudo rmdir aula

# Visualizar as regras de autorização do sudo
sudo cat /etc/sudoers
```

## 5. Termos técnicos e definições
- **`sudo`:** Comando (*superuser do*) que executa uma instrução com privilégios elevados mediante autorização. Veja [[Glossário Técnico]].
- **`/etc/group`:** Arquivo de texto que armazena os grupos do sistema e seus membros. Veja [[Glossário Técnico]].
- **`/etc/sudoers`:** Arquivo de configuração que define quem pode usar o comando `sudo` e com quais privilégios. Veja [[Glossário Técnico]].

## 6. Pontos importantes para memorizar
- O `sudo` solicita a **senha do usuário atual**, não a senha do `root`.
- Apenas usuários autorizados (como membros do grupo `sudo` / `adm`) podem usar `sudo`.
- Arquivos e diretórios criados com `sudo` ficam com o dono `root`.
- Nunca confunda o usuário administrativo da instalação com o próprio usuário `root`.

## 7. Perguntas para revisão
1. Por que o usuário criado durante a instalação do Ubuntu consegue usar `sudo`, enquanto um novo usuário comum não consegue?
2. De quem é a senha solicitada quando você executa `sudo mkdir /aula`?
3. Qual arquivo armazena a lista de grupos do sistema e qual arquivo configura as permissões do `sudo`?
4. Se você criar `/aula` com `sudo mkdir /aula`, quem será o dono desse diretório?

## 8. Exercícios práticos
1. Execute `cat /etc/group` e localize os grupos `adm` e `sudo` para ver quais usuários fazem parte deles.
2. Na raiz `/`, crie um diretório `teste_sudo` com `sudo mkdir /teste_sudo`, verifique o dono com `ls -ld /teste_sudo` e depois remova-o com `sudo rmdir /teste_sudo`.
3. Inspecione o arquivo `/etc/sudoers` usando `sudo cat /etc/sudoers`.

## 9. Referências ao arquivo de origem
- Arquivo de origem: `Executando tarefas administrativas como root.txt` (e vídeo `Executando tarefas administrativas como root.mp4`).
- Nota anterior: [[Histórico de Comandos]] | Próxima nota: [[Logando como Usuário Root]].
