# Boas Práticas em Cibersegurança

Tags: #ciberseguranca #boas-praticas #mfa #privilegio-minimo #backup #dio

## 1. Objetivo de aprendizagem
Identificar as principais categorias de boas práticas para prevenir ataques e mitigar danos, com destaque para conscientização do usuário, **princípio do privilégio mínimo**, **backups**, **MFA** e proteção de redes.

## 2. Resumo organizado por tópicos
- **Software legítimo vs. pirata/crackeado:** softwares crackeados são uma porta de entrada crítica para injeção de código malicioso.
- **Conscientização das pessoas (fator humano):**
  - Estatística citada (2022): **62% dos vazamentos de dados** decorrem de negligência ou erros dos usuários (clicar em links suspeitos, salvar senhas sem cuidado, deixar tela desbloqueada, login automático).
  - Uso de filtros de spam e treinamento contínuo.
- **Controle de acesso a ativos críticos:**
  - Cuidado na integração com dispositivos remotos (cada integração é como abrir uma porta).
  - Senhas fortes e **Princípio do Privilégio Mínimo** (*Least Privilege*): cada usuário deve ter acesso apenas ao estritamente necessário para sua função.
- **Proteção de dados confidenciais:** atenção especial a usuários privilegiados, acesso temporário/monitorado de terceiros e **backups** replicados (que podem definir a sobrevivência da empresa após um ataque).
- **Proteção de redes:** políticas hierárquicas herdadas, cuidado com pontos físicos de rede (tomadas de rede abertas na parede) e auditorias periódicas para encontrar brechas.
- **Gerenciamento de identidades:** biometria e **autenticação multifator (MFA)** — mesmo que uma credencial vaze, a segunda camada impede o acesso. Equilíbrio entre segurança e agilidade.

## 3. Explicação dos conceitos importantes
- **Privilégio Mínimo:** Evitar dar perfil de administrador a um usuário comum ou testador apenas por comodidade. Se aquela conta for comprometida, o dano fica contido.
- **Responsabilidade perante o cliente:** Se uma empresa sofre vazamento por falta de proteção, os clientes prejudicados responsabilizam a empresa, gerando danos financeiros e de reputação.

## 4. Comandos, exemplos e procedimentos
Checklist prático de boas práticas apresentado na aula:
- Nunca usar software ou antivírus crackeado.
- Aplicar **Privilégio Mínimo** e **MFA** em contas críticas.
- Manter **backups** atualizados e testados.
- Controlar acesso físico a pontos de rede e tempo de acesso de terceiros.

## 5. Termos técnicos e definições
- **Princípio do Privilégio Mínimo:** Conceder ao usuário apenas as permissões estritamente necessárias para suas tarefas. Veja [[Glossário Técnico]].
- **MFA (*Multi-Factor Authentication*):** Autenticação em múltiplas camadas (ex.: senha + código no celular/app). Veja [[Glossário Técnico]].
- **Backup:** Cópia redundante de dados para recuperação em caso de perda ou ataque (como *ransomware*). Veja [[Glossário Técnico]].

## 6. Pontos importantes para memorizar
- **62%** dos vazamentos citados na aula envolvem erro ou negligência humana.
- Software pirata/crackeado é um risco grave de segurança.
- **Privilégio mínimo + MFA + Backup** formam o tripé prático básico de proteção.

## 7. Perguntas para revisão
1. Por que softwares crackeados representam um risco severo de cibersegurança?
2. O que significa o princípio do *privilégio mínimo*?
3. Como o *MFA* protege uma conta mesmo quando a senha é descoberta?
4. Por que pontos físicos de rede na parede também exigem proteção?

## 8. Exercícios práticos
1. Ative a autenticação em dois fatores (MFA) em suas contas principais (e-mail, GitHub, AWS) e revise quais dispositivos têm sessão ativa.

## 9. Referências ao arquivo de origem
- Arquivo de origem: `Boas práticas em cibersegurança.txt` (e vídeo `Boas práticas em cibersegurança.mp4`).
- Nota anterior: [[Principais Tipos de Ameaças]] | Próxima nota: [[Blue Team vs Red Team]].
