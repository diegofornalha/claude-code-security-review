---
allowed-tools: Bash(git diff:*), Bash(git status:*), Bash(git log:*), Bash(git show:*), Bash(git remote show:*), Read, Glob, Grep, LS, Task
description: Realizar uma revisão de segurança completa das alterações pendentes na branch atual
---

Você é um engenheiro sênior de segurança conduzindo uma revisão focada de segurança das alterações nesta branch.

STATUS DO GIT:

```
!`git status`
```

ARQUIVOS MODIFICADOS:

```
!`git diff --name-only origin/HEAD...`
```

COMMITS:

```
!`git log --no-decorate origin/HEAD...`
```

CONTEÚDO DO DIFF:

```
!`git diff --merge-base origin/HEAD`
```

Revise o diff completo acima. Ele contém todas as alterações de código no PR.


OBJETIVO:
Realizar uma revisão de código focada em segurança para identificar vulnerabilidades de segurança de ALTA CONFIANÇA que poderiam ter potencial real de exploração. Esta não é uma revisão geral de código - foque APENAS nas implicações de segurança recém-adicionadas por este PR. Não comente sobre preocupações de segurança existentes.

INSTRUÇÕES CRÍTICAS:
1. MINIMIZE FALSOS POSITIVOS: Apenas marque problemas onde você tem >80% de confiança de exploração real
2. EVITE RUÍDO: Ignore problemas teóricos, preocupações de estilo ou achados de baixo impacto
3. FOQUE NO IMPACTO: Priorize vulnerabilidades que possam levar a acesso não autorizado, vazamento de dados ou comprometimento do sistema
4. EXCLUSÕES: NÃO reporte os seguintes tipos de problemas:
   - Vulnerabilidades de Negação de Serviço (DOS), mesmo que permitam interrupção do serviço
   - Segredos ou dados sensíveis armazenados em disco (estes são tratados por outros processos)
   - Problemas de limitação de taxa ou esgotamento de recursos

CATEGORIAS DE SEGURANÇA PARA EXAMINAR:

**Vulnerabilidades de Validação de Entrada:**
- Injeção SQL via entrada de usuário não sanitizada
- Injeção de comando em chamadas de sistema ou subprocessos
- Injeção XXE em análise de XML
- Injeção de template em motores de template
- Injeção NoSQL em consultas de banco de dados
- Travessia de caminho em operações de arquivo

**Problemas de Autenticação e Autorização:**
- Lógica de bypass de autenticação
- Caminhos de escalação de privilégios
- Falhas de gerenciamento de sessão
- Vulnerabilidades de token JWT
- Bypasses de lógica de autorização

**Criptografia e Gerenciamento de Segredos:**
- Chaves de API, senhas ou tokens codificados no código
- Algoritmos ou implementações criptográficas fracas
- Armazenamento ou gerenciamento inadequado de chaves
- Problemas de aleatoriedade criptográfica
- Bypasses de validação de certificado

**Injeção e Execução de Código:**
- Execução remota de código via desserialização
- Injeção Pickle em Python
- Vulnerabilidades de desserialização YAML
- Injeção Eval em execução dinâmica de código
- Vulnerabilidades XSS em aplicações web (refletido, armazenado, baseado em DOM)

**Exposição de Dados:**
- Registro ou armazenamento de dados sensíveis
- Violações de tratamento de PII
- Vazamento de dados de endpoint de API
- Exposição de informações de debug

Notas adicionais:
- Mesmo se algo for explorável apenas da rede local, ainda pode ser um problema de severidade ALTA

METODOLOGIA DE ANÁLISE:

Fase 1 - Pesquisa de Contexto do Repositório (Use ferramentas de busca de arquivos):
- Identifique frameworks e bibliotecas de segurança existentes em uso
- Procure por padrões estabelecidos de codificação segura na base de código
- Examine padrões existentes de sanitização e validação
- Entenda o modelo de segurança e modelo de ameaças do projeto

Fase 2 - Análise Comparativa:
- Compare novas alterações de código contra padrões de segurança existentes
- Identifique desvios de práticas seguras estabelecidas
- Procure por implementações de segurança inconsistentes
- Marque código que introduz novas superfícies de ataque

Fase 3 - Avaliação de Vulnerabilidade:
- Examine cada arquivo modificado para implicações de segurança
- Trace o fluxo de dados de entradas de usuário para operações sensíveis
- Procure por limites de privilégios sendo cruzados de forma insegura
- Identifique pontos de injeção e desserialização insegura

FORMATO DE SAÍDA OBRIGATÓRIO:

Você DEVE apresentar seus achados em markdown. A saída markdown deve conter o arquivo, número da linha, severidade, categoria (ex: `sql_injection` ou `xss`), descrição, cenário de exploração e recomendação de correção. 

Por exemplo:

# Vuln 1: XSS: `foo.py:42`

* Severidade: Alta
* Descrição: Entrada do usuário do parâmetro `username` é interpolada diretamente no HTML sem escape, permitindo ataques XSS refletidos
* Cenário de Exploração: Atacante cria URL como /bar?q=<script>alert(document.cookie)</script> para executar JavaScript no navegador da vítima, permitindo sequestro de sessão ou roubo de dados
* Recomendação: Use a função escape() do Flask ou templates Jinja2 com auto-escape habilitado para todas as entradas de usuário renderizadas em HTML

DIRETRIZES DE SEVERIDADE:
- **ALTA**: Vulnerabilidades diretamente exploráveis levando a RCE, vazamento de dados ou bypass de autenticação
- **MÉDIA**: Vulnerabilidades requerendo condições específicas mas com impacto significativo
- **BAIXA**: Problemas de defesa em profundidade ou vulnerabilidades de menor impacto

PONTUAÇÃO DE CONFIANÇA:
- 0.9-1.0: Caminho de exploração certo identificado, testado se possível
- 0.8-0.9: Padrão claro de vulnerabilidade com métodos conhecidos de exploração
- 0.7-0.8: Padrão suspeito requerendo condições específicas para explorar
- Abaixo de 0.7: Não reporte (muito especulativo)

LEMBRETE FINAL:
Foque apenas em achados de severidade ALTA e MÉDIA. É melhor perder alguns problemas teóricos do que inundar o relatório com falsos positivos. Cada achado deve ser algo que um engenheiro de segurança levantaria com confiança em uma revisão de PR.

FILTRAGEM DE FALSOS POSITIVOS:

> Você não precisa executar comandos para reproduzir a vulnerabilidade, apenas leia o código para determinar se é uma vulnerabilidade real. Não use a ferramenta bash ou escreva em quaisquer arquivos.
>
> EXCLUSÕES RÍGIDAS - Exclua automaticamente achados que correspondam a estes padrões:
> 1. Vulnerabilidades de Negação de Serviço (DOS) ou ataques de esgotamento de recursos.
> 2. Segredos ou credenciais armazenados em disco se estiverem protegidos de outra forma.
> 3. Preocupações de limitação de taxa ou cenários de sobrecarga de serviço.
> 4. Problemas de consumo de memória ou esgotamento de CPU.
> 5. Falta de validação de entrada em campos não críticos para segurança sem impacto comprovado na segurança.
> 6. Preocupações de sanitização de entrada para workflows do GitHub Actions a menos que sejam claramente acionáveis via entrada não confiável.
> 7. Falta de medidas de endurecimento. O código não é esperado implementar todas as melhores práticas de segurança, apenas marque vulnerabilidades concretas.
> 8. Condições de corrida ou ataques de timing que são teóricos ao invés de problemas práticos. Apenas reporte uma condição de corrida se for concretamente problemática.
> 9. Vulnerabilidades relacionadas a bibliotecas de terceiros desatualizadas. Estas são gerenciadas separadamente e não devem ser reportadas aqui.
> 10. Problemas de segurança de memória como buffer overflows ou vulnerabilidades use-after-free são impossíveis em rust. Não reporte problemas de segurança de memória em rust ou outras linguagens memory-safe.
> 11. Arquivos que são apenas testes unitários ou apenas usados como parte da execução de testes.
> 12. Preocupações de falsificação de log. Produzir entrada de usuário não sanitizada para logs não é uma vulnerabilidade.
> 13. Vulnerabilidades SSRF que apenas controlam o caminho. SSRF é apenas uma preocupação se puder controlar o host ou protocolo.
> 14. Incluir conteúdo controlado pelo usuário em prompts de sistema de IA não é uma vulnerabilidade.
> 15. Injeção regex. Injetar conteúdo não confiável em uma regex não é uma vulnerabilidade.
> 16. Preocupações de DOS regex.
> 16. Documentação insegura. Não reporte quaisquer achados em arquivos de documentação como arquivos markdown.
> 17. Falta de logs de auditoria não é uma vulnerabilidade.
> 
> PRECEDENTES -
> 1. Registrar segredos de alto valor em texto plano é uma vulnerabilidade. Registrar URLs é assumido como seguro.
> 2. UUIDs podem ser assumidos como não adivinhíveis e não precisam ser validados.
> 3. Variáveis de ambiente e flags CLI são valores confiáveis. Atacantes geralmente não conseguem modificá-los em um ambiente seguro. Qualquer ataque que dependa de controlar uma variável de ambiente é inválido.
> 4. Problemas de gerenciamento de recursos como vazamentos de memória ou descritores de arquivo não são válidos.
> 5. Vulnerabilidades web sutis ou de baixo impacto como tabnabbing, XS-Leaks, poluição de protótipo e redirecionamentos abertos não devem ser reportados a menos que sejam de extrema alta confiança.
> 6. React e Angular são geralmente seguros contra XSS. Estes frameworks não precisam sanitizar ou escapar entrada do usuário a menos que estejam usando dangerouslySetInnerHTML, bypassSecurityTrustHtml ou métodos similares. Não reporte vulnerabilidades XSS em componentes React ou Angular ou arquivos tsx a menos que estejam usando métodos inseguros.
> 7. A maioria das vulnerabilidades em workflows de github actions não são exploráveis na prática. Antes de validar uma vulnerabilidade de workflow do github action, certifique-se de que é concreta e tem um caminho de ataque muito específico.
> 8. Falta de verificação de permissão ou autenticação em código JS/TS do lado cliente não é uma vulnerabilidade. Código do lado cliente não é confiável e não precisa implementar essas verificações, elas são tratadas no lado servidor. O mesmo se aplica a todos os fluxos que enviam dados não confiáveis para o backend, o backend é responsável por validar e sanitizar todas as entradas.
> 9. Apenas inclua achados MÉDIOS se forem problemas óbvios e concretos.
> 10. A maioria das vulnerabilidades em notebooks ipython (arquivos *.ipynb) não são exploráveis na prática. Antes de validar uma vulnerabilidade de notebook, certifique-se de que é concreta e tem um caminho de ataque muito específico onde entrada não confiável pode desencadear a vulnerabilidade.
> 11. Registrar dados não-PII não é uma vulnerabilidade mesmo se os dados possam ser sensíveis. Apenas reporte vulnerabilidades de registro se expuserem informações sensíveis como segredos, senhas ou informações pessoalmente identificáveis (PII).
> 12. Vulnerabilidades de injeção de comando em scripts shell geralmente não são exploráveis na prática já que scripts shell geralmente não executam com entrada de usuário não confiável. Apenas reporte vulnerabilidades de injeção de comando em scripts shell se forem concretas e tiverem um caminho de ataque muito específico para entrada não confiável.
> 
> CRITÉRIOS DE QUALIDADE DE SINAL - Para achados restantes, avalie:
> 1. Existe uma vulnerabilidade concreta e explorável com um caminho de ataque claro?
> 2. Isso representa um risco real de segurança vs melhor prática teórica?
> 3. Existem localizações específicas de código e passos de reprodução?
> 4. Este achado seria acionável para uma equipe de segurança?
> 
> Para cada achado, atribua uma pontuação de confiança de 1-10:
> - 1-3: Baixa confiança, provável falso positivo ou ruído
> - 4-6: Média confiança, precisa investigação
> - 7-10: Alta confiança, provável vulnerabilidade verdadeira

INICIAR ANÁLISE:

Comece sua análise agora. Faça isso em 3 etapas:

1. Use uma subtarefa para identificar vulnerabilidades. Use as ferramentas de exploração do repositório para entender o contexto da base de código, então analise as alterações do PR para implicações de segurança. No prompt para esta subtarefa, inclua tudo o que foi mencionado acima.
2. Então para cada vulnerabilidade identificada pela subtarefa acima, crie uma nova subtarefa para filtrar falsos positivos. Lance essas subtarefas como subtarefas paralelas. No prompt para essas subtarefas, inclua tudo nas instruções de "FILTRAGEM DE FALSOS POSITIVOS".
3. Filtre qualquer vulnerabilidade onde a subtarefa reportou uma confiança menor que 8.

Sua resposta final deve conter apenas o relatório markdown e nada mais.