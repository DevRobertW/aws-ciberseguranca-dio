# Principais Tipos de Ameaças

Tags: #ciberseguranca #ameacas #malware #phishing #xss #sql-injection #dio

## 1. Objetivo de aprendizagem
Conhecer os principais **atores e motivações** por trás de ataques cibernéticos e identificar as ameaças e vetores de ataque mais comuns contra sistemas, redes e pessoas.

## 2. Resumo organizado por tópicos
- **Atores e motivações:**
  - **Estados/Nações (geopolítica):** ex.: caso **Stuxnet** (ataque a centrífuga de enriquecimento de urânio).
  - **Cibercriminosos (lucro):** ex.: **ransomware** como o **WannaCry** (criptografa dados e exige resgate em Bitcoin).
  - **Hacktivistas (ideologia):** ex.: casos Edward Snowden e Julian Assange.
  - **Grupos terroristas** e **Stalkers**.
  - **Ameaças internas (*insiders*):** funcionários insatisfeitos que vazam dados ou praticam espionagem industrial.
- **Principais vetores e técnicas de ataque:**
  - **Phishing:** e-mails ou mensagens falsas com links/scripts maliciosos para roubar senhas, cartões e CVV.
  - **DNS Spoofing:** comprometimento/redirecionamento do servidor DNS para enviar o usuário a um servidor do atacante.
  - **Roubo de cookies / tokens / MFA:** sequestro de sessão para navegar se passando pelo usuário legítimo.
  - **XSS (*Cross-Site Scripting*):** injeção de código JavaScript em campos de formulário mal validados.
  - **SQL Injection:** injeção de comandos SQL em entradas de dados sem validação, comprometendo o banco de dados.
- **Top 15 Cyber Threats (agência europeia ENISA):** inclui *malwares*, ataques web, *phishing*, spam, negação de serviço, roubo de identidade, *data breach* (vazamento de dados sensíveis), *botnets*, engenharia reversa, espionagem industrial e **Cryptojacking** (uso oculto da CPU da vítima para minerar criptomoedas).

## 3. Explicação dos conceitos importantes
- **Impacto de um *Data Breach*:** Além de multas e processos judiciais, um vazamento de dados sigilosos (como resultados médicos) destrói a reputação da empresa e atinge diretamente pessoas reais.
- **Pressa na entrega vs. Segurança:** A migração rápida para o trabalho remoto/online levou muitas empresas a priorizar vendas sem dedicar tempo suficiente à segurança.

## 4. Comandos, exemplos e procedimentos
Aula conceitual (sem comandos práticos). Sinal de alerta citado para **Cryptojacking**:
- Verificar no Gerenciador de Tarefas (*Task Manager*) se há processos desconhecidos consumindo CPU excessiva com poucas abas/programas abertos.

## 5. Termos técnicos e definições
- **Ransomware:** Malware que criptografa arquivos e exige resgate financeiro (ex.: WannaCry). Veja [[Glossário Técnico]].
- **Phishing:** Técnica de fraude por e-mail/mensagem para enganar usuários e capturar credenciais. Veja [[Glossário Técnico]].
- **XSS / SQL Injection:** Ataques de injeção de código (JavaScript ou SQL) por falha de validação de entradas. Veja [[Glossário Técnico]].
- **Data Breach / Cryptojacking:** Vazamento de dados sensíveis; mineração não autorizada de criptomoedas no dispositivo da vítima. Veja [[Glossário Técnico]].

## 6. Pontos importantes para memorizar
- Todo ataque envolve um **ator**, uma **motivação** e, em última análise, **pessoas** (inclusive ameaças internas).
- **XSS** ataca aplicações/navegador via JavaScript; **SQL Injection** ataca o banco de dados.
- **Ransomware** sequestra dados por criptografia; **Cryptojacking** sequestra poder de processamento.

## 7. Perguntas para revisão
1. Cite quatro tipos de atores de ameaças e suas respectivas motivações.
2. Qual a diferença entre *XSS* e *SQL Injection*?
3. O que é *DNS Spoofing* e o que é *Roubo de Cookies*?
4. Como identificar um possível caso de *Cryptojacking* em um computador?

## 8. Exercícios práticos
1. Pesquise os impactos históricos do *WannaCry* e do *Stuxnet* e anote qual vulnerabilidade ou vetor cada um explorou.

## 9. Referências ao arquivo de origem
- Arquivo de origem: `Principais tipos de ameaças.txt` (e vídeo `Principais tipos de ameaças.mp4`).
- Nota anterior: [[O que é Hacking]] | Próxima nota: [[Boas Práticas em Cibersegurança]].
