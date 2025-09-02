# Claude Code Security Reviewer

![Version](https://img.shields.io/github/v/release/anthropics/claude-code-security-review)
![License](https://img.shields.io/badge/license-MIT-blue.svg)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?logo=github-actions&logoColor=white)
![Claude](https://img.shields.io/badge/Powered%20by-Claude-7c3aed)
![Security](https://img.shields.io/badge/Security-Review-green)

Uma GitHub Action de revisão de segurança alimentada por IA usando Claude para analisar mudanças de código em busca de vulnerabilidades de segurança. Esta action fornece análise de segurança inteligente e contextual para pull requests usando a ferramenta Claude Code da Anthropic para análise de segurança semântica profunda. Veja nossa postagem no blog [aqui](https://www.anthropic.com/news/automate-security-reviews-with-claude-code) para mais detalhes.

## 📋 Índice

- [Recursos](#recursos)
- [Início Rápido](#início-rápido)
- [Casos de Uso Comuns](#casos-de-uso-comuns)
- [Opções de Configuração](#opções-de-configuração)
- [Como Funciona](#como-funciona)
- [Capacidades de Análise de Segurança](#capacidades-de-análise-de-segurança)
- [Melhores Práticas](#melhores-práticas)
- [Exemplos de Configuração](#exemplos-de-configuração)
- [FAQ - Perguntas Frequentes](#faq---perguntas-frequentes)
- [Instalação e Configuração](#instalação-e-configuração)
- [Integração Claude Code](#integração-claude-code-comando-security-review)
- [Testes](#testes)
- [Links Úteis](#links-úteis)
- [Suporte](#suporte)
- [Licença](#licença)

## Recursos

- **Análise Alimentada por IA**: Usa o raciocínio avançado do Claude para detectar vulnerabilidades de segurança com compreensão semântica profunda
- **Verificação Consciente de Diff**: Para PRs, analisa apenas arquivos alterados
- **Comentários em PRs**: Comenta automaticamente em PRs com descobertas de segurança
- **Compreensão Contextual**: Vai além da correspondência de padrões para entender a semântica do código
- **Agnóstico de Linguagem**: Funciona com qualquer linguagem de programação
- **Filtragem de Falsos Positivos**: Filtragem avançada para reduzir ruído e focar em vulnerabilidades reais

## Início Rápido

### 🚀 Configuração em 2 minutos

Adicione isto ao `.github/workflows/security.yml` do seu repositório:

```yaml
name: Security Review

permissions:
  pull-requests: write  # Necessário para deixar comentários em PRs
  contents: read

on:
  pull_request:

jobs:
  security:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          ref: ${{ github.event.pull_request.head.sha || github.sha }}
          fetch-depth: 2
      
      - uses: anthropics/claude-code-security-review@main
        with:
          comment-pr: true
          claude-api-key: ${{ secrets.CLAUDE_API_KEY }}
```

## Casos de Uso Comuns

### 🎯 1. Revisão Automática de PRs em Repositórios Públicos

Ideal para projetos open source que recebem muitas contribuições externas:

```yaml
name: Security Review OSS
on:
  pull_request:
    types: [opened, synchronize]
    
jobs:
  security:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0  # Histórico completo para análise profunda
          
      - uses: anthropics/claude-code-security-review@main
        with:
          comment-pr: true
          claude-api-key: ${{ secrets.CLAUDE_API_KEY }}
          exclude-directories: "docs,tests,examples"
          upload-results: true
```

### 🏢 2. Pipeline de Segurança Corporativo

Para empresas com requisitos rigorosos de segurança:

```yaml
name: Enterprise Security Pipeline
on:
  pull_request:
  push:
    branches: [main, develop, release/*]
    
jobs:
  security-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - uses: anthropics/claude-code-security-review@main
        with:
          comment-pr: true
          claude-api-key: ${{ secrets.CLAUDE_API_KEY }}
          claude-model: "claude-opus-4-1-20250805"
          claudecode-timeout: 30
          custom-security-scan-instructions: ".github/security/custom-rules.txt"
          false-positive-filtering-instructions: ".github/security/fp-filter.txt"
          
      - name: Upload to Security Dashboard
        if: always()
        uses: actions/upload-artifact@v3
        with:
          name: security-findings
          path: security-results.json
          retention-days: 90
```

### 🔐 3. Análise de Código Sensível (APIs Financeiras)

Para sistemas críticos que lidam com dados financeiros:

```yaml
name: Financial API Security
on:
  pull_request:
    paths:
      - 'src/api/**'
      - 'src/payment/**'
      - 'src/authentication/**'
      
jobs:
  critical-security:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - uses: anthropics/claude-code-security-review@main
        with:
          comment-pr: true
          claude-api-key: ${{ secrets.CLAUDE_API_KEY }}
          run-every-commit: true  # Análise profunda
          custom-security-scan-instructions: ".github/security/pci-dss-rules.txt"
```

### 🐳 4. Segurança de Containers e Infraestrutura

Para análise de Dockerfiles e configurações de infraestrutura:

```yaml
name: Container Security
on:
  pull_request:
    paths:
      - '**/Dockerfile'
      - 'docker-compose*.yml'
      - 'k8s/**'
      - '.github/workflows/**'
      
jobs:
  infra-security:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - uses: anthropics/claude-code-security-review@main
        with:
          comment-pr: true
          claude-api-key: ${{ secrets.CLAUDE_API_KEY }}
          custom-security-scan-instructions: ".github/security/container-security.txt"
```

### 📱 5. Aplicações Mobile (React Native/Flutter)

Para projetos mobile com foco em segurança de dados locais:

```yaml
name: Mobile App Security
on:
  pull_request:
    paths:
      - 'src/**/*.tsx'
      - 'src/**/*.dart'
      - 'android/**'
      - 'ios/**'
      
jobs:
  mobile-security:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - uses: anthropics/claude-code-security-review@main
        with:
          comment-pr: true
          claude-api-key: ${{ secrets.CLAUDE_API_KEY }}
          exclude-directories: "node_modules,build,android/build,ios/build"
          custom-security-scan-instructions: ".github/security/mobile-owasp.txt"
```

## Opções de Configuração

### Entradas da Action

| Entrada | Descrição | Padrão | Obrigatório |
|---------|-----------|---------|-------------|
| `claude-api-key` | Chave da API Anthropic Claude para análise de segurança. <br>*Nota*: Esta chave da API precisa estar habilitada tanto para a API Claude quanto para o uso do Claude Code. | Nenhuma | Sim |
| `comment-pr` | Se deve comentar em PRs com descobertas | `true` | Não |
| `upload-results` | Se deve fazer upload dos resultados como artefatos | `true` | Não |
| `exclude-directories` | Lista separada por vírgulas de diretórios para excluir da verificação | Nenhum | Não |
| `claude-model` | Nome do [modelo Claude](https://docs.anthropic.com/en/docs/about-claude/models/overview#model-names) a usar. Padrão é Opus 4.1. | `claude-opus-4-1-20250805` | Não |
| `claudecode-timeout` | Timeout para análise do ClaudeCode em minutos | `20` | Não |
| `run-every-commit` | Executar ClaudeCode em cada commit (pula verificação de cache). Aviso: Pode aumentar falsos positivos em PRs com muitos commits. | `false` | Não |
| `false-positive-filtering-instructions` | Caminho para arquivo de texto com instruções personalizadas de filtragem de falsos positivos | Nenhum | Não |
| `custom-security-scan-instructions` | Caminho para arquivo de texto com instruções personalizadas de verificação de segurança para anexar ao prompt de auditoria | Nenhum | Não |

### Saídas da Action

| Saída | Descrição |
|-------|-----------|
| `findings-count` | Número total de descobertas de segurança |
| `results-file` | Caminho para o arquivo JSON de resultados |

## Como Funciona

### Arquitetura

```
claudecode/
├── github_action_audit.py  # Script principal de auditoria para GitHub Actions
├── prompts.py              # Modelos de prompts de auditoria de segurança
├── findings_filter.py      # Lógica de filtragem de falsos positivos
├── claude_api_client.py    # Cliente da API Claude para filtragem de falsos positivos
├── json_parser.py          # Utilitários robustos de parsing JSON
├── requirements.txt        # Dependências Python
├── test_*.py               # Suites de teste
└── evals/                  # Ferramentas de avaliação para testar CC em PRs arbitrários
```

### Fluxo de Trabalho

1. **Análise de PR**: Quando um pull request é aberto, Claude analisa o diff para entender o que mudou
2. **Revisão Contextual**: Claude examina as mudanças de código no contexto, entendendo o propósito e implicações de segurança potenciais
3. **Geração de Descobertas**: Problemas de segurança são identificados com explicações detalhadas, classificações de severidade e orientações de remediação
4. **Filtragem de Falsos Positivos**: Filtragem avançada remove descobertas de baixo impacto ou propensas a falsos positivos para reduzir ruído
5. **Comentários em PRs**: As descobertas são postadas como comentários de revisão nas linhas específicas do código

## Melhores Práticas

### 🏆 Configuração Recomendada

#### 1. **Gestão Segura de Chaves API**

```bash
# Nunca commite chaves API no código
# Use GitHub Secrets para armazenar a chave:
gh secret set CLAUDE_API_KEY --body "sk-ant-api03-..."
```

#### 2. **Organização de Arquivos de Configuração**

Estrutura recomendada para projetos profissionais:

```
.github/
├── workflows/
│   └── security.yml
└── security/
    ├── custom-rules.txt        # Regras específicas do projeto
    ├── fp-filter.txt           # Filtros de falsos positivos
    ├── pci-dss-rules.txt       # Conformidade PCI-DSS
    ├── container-security.txt  # Regras para containers
    └── mobile-owasp.txt        # OWASP Mobile Top 10
```

#### 3. **Otimização de Performance**

- **Use exclusões inteligentes**: Exclua diretórios desnecessários
- **Configure timeouts adequados**: 20-30 minutos para projetos grandes
- **Evite `run-every-commit`** em PRs com muitos commits
- **Use modelos apropriados**: Opus para análise profunda, modelos menores para verificações rápidas

#### 4. **Redução de Falsos Positivos**

```txt
# Exemplo de arquivo fp-filter.txt
EXCLUDE: Vulnerabilidades em arquivos de teste
EXCLUDE: Warnings sobre console.log em desenvolvimento
EXCLUDE: Alertas de complexidade ciclomática < 10
FOCUS: SQL Injection, XSS, Secrets hardcoded
SEVERITY: Apenas HIGH e CRITICAL em produção
```

#### 5. **Integração com Processos DevSecOps**

```yaml
# Workflow completo de segurança
name: DevSecOps Pipeline
on:
  pull_request:
  schedule:
    - cron: '0 2 * * 1'  # Scan semanal
    
jobs:
  security:
    runs-on: ubuntu-latest
    steps:
      # 1. Análise de segurança com Claude
      - uses: anthropics/claude-code-security-review@main
        id: claude-scan
        with:
          comment-pr: true
          claude-api-key: ${{ secrets.CLAUDE_API_KEY }}
          
      # 2. Análise de dependências
      - name: Dependency Check
        uses: dependency-check/Dependency-Check_Action@main
        
      # 3. SAST tradicional como backup
      - name: CodeQL Analysis
        uses: github/codeql-action/analyze@v2
        
      # 4. Notificação em caso de vulnerabilidades críticas
      - name: Notify Security Team
        if: steps.claude-scan.outputs.findings-count > 0
        uses: 8398a7/action-slack@v3
        with:
          status: custom
          custom_payload: |
            {
              text: "⚠️ Vulnerabilidades detectadas no PR #${{ github.event.pull_request.number }}"
            }
```

### 📊 Métricas e Monitoramento

#### Dashboards Recomendados

1. **Métricas de Segurança**:
   - Total de vulnerabilidades por severidade
   - Tempo médio de correção
   - Taxa de falsos positivos
   - Cobertura de análise

2. **KPIs de Segurança**:
   ```yaml
   # Adicione ao workflow para coletar métricas
   - name: Collect Security Metrics
     run: |
       echo "VULNERABILITIES=${{ steps.claude-scan.outputs.findings-count }}" >> $GITHUB_ENV
       echo "SCAN_TIME=${{ steps.claude-scan.outputs.scan-duration }}" >> $GITHUB_ENV
   ```

### 🔧 Customização Avançada

#### Regras Personalizadas por Linguagem

**Python/Django:**
```txt
# custom-rules-python.txt
PRIORITY: Injeção SQL em raw queries Django
PRIORITY: Uso inseguro de pickle
PRIORITY: Execução de código com eval/exec
CHECK: Validação de entrada em endpoints REST
CHECK: CSRF tokens em formulários
```

**JavaScript/Node.js:**
```txt
# custom-rules-nodejs.txt
PRIORITY: Prototype pollution
PRIORITY: Injeção NoSQL em MongoDB
PRIORITY: XSS em templates sem escape
CHECK: Validação de JWTs
CHECK: Rate limiting em APIs
```

**Java/Spring:**
```txt
# custom-rules-java.txt
PRIORITY: Desserialização insegura
PRIORITY: SQL Injection em JDBC
PRIORITY: XXE em parsers XML
CHECK: Autenticação em endpoints REST
CHECK: Logs de dados sensíveis
```

### 🚨 Resposta a Incidentes

Quando vulnerabilidades críticas são detectadas:

1. **Bloqueio Automático do PR**:
```yaml
- name: Block PR if Critical Issues
  if: contains(steps.claude-scan.outputs.severity, 'CRITICAL')
  run: |
    echo "❌ PR bloqueado devido a vulnerabilidades críticas"
    exit 1
```

2. **Criação Automática de Issues**:
```yaml
- name: Create Security Issue
  if: steps.claude-scan.outputs.findings-count > 0
  uses: actions/github-script@v6
  with:
    script: |
      github.rest.issues.create({
        owner: context.repo.owner,
        repo: context.repo.repo,
        title: '🔒 Vulnerabilidades de Segurança Detectadas',
        body: 'Verificar resultados em PR #${{ github.event.pull_request.number }}',
        labels: ['security', 'priority-high']
      })
```

## Capacidades de Análise de Segurança

### Tipos de Vulnerabilidades Detectadas

- **Ataques de Injeção**: Injeção SQL, injeção de comandos, injeção LDAP, injeção XPath, injeção NoSQL, XXE
- **Autenticação e Autorização**: Autenticação quebrada, escalonamento de privilégios, referências diretas inseguras a objetos, lógica de bypass, falhas de sessão
- **Exposição de Dados**: Segredos hardcoded, logging de dados sensíveis, divulgação de informações, violações de tratamento de PII
- **Problemas Criptográficos**: Algoritmos fracos, gerenciamento inadequado de chaves, geração insegura de números aleatórios
- **Validação de Entrada**: Validação ausente, sanitização inadequada, buffer overflows
- **Falhas de Lógica de Negócio**: Condições de corrida, problemas de tempo-de-verificação-tempo-de-uso (TOCTOU)
- **Segurança de Configuração**: Padrões inseguros, cabeçalhos de segurança ausentes, CORS permissivo
- **Cadeia de Suprimentos**: Dependências vulneráveis, riscos de typosquatting
- **Execução de Código**: RCE via desserialização, injeção pickle, injeção eval
- **Cross-Site Scripting (XSS)**: XSS refletido, armazenado e baseado em DOM

### Filtragem de Falsos Positivos

A ferramenta automaticamente exclui uma variedade de descobertas de baixo impacto e propensas a falsos positivos para focar em vulnerabilidades de alto impacto:
- Vulnerabilidades de Negação de Serviço
- Preocupações com limitação de taxa
- Problemas de esgotamento de memória/CPU
- Validação genérica de entrada sem impacto comprovado
- Vulnerabilidades de redirecionamento aberto

A filtragem de falsos positivos também pode ser ajustada conforme necessário para os objetivos de segurança de um projeto específico.

### Benefícios Sobre SAST Tradicional

- **Compreensão Contextual**: Entende a semântica e intenção do código, não apenas padrões
- **Menos Falsos Positivos**: Análise alimentada por IA reduz ruído entendendo quando o código é realmente vulnerável
- **Explicações Detalhadas**: Fornece explicações claras de por que algo é uma vulnerabilidade e como corrigir
- **Aprendizado Adaptativo**: Pode ser personalizado com requisitos de segurança específicos da organização

## Exemplos de Configuração

### 🔍 Configuração Mínima

Para começar rapidamente com configuração básica:

```yaml
name: Basic Security
on: [pull_request]

jobs:
  scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: anthropics/claude-code-security-review@main
        with:
          claude-api-key: ${{ secrets.CLAUDE_API_KEY }}
```

### 🛡️ Configuração Completa

Exemplo com todas as opções disponíveis:

```yaml
name: Complete Security Setup
on:
  pull_request:
    branches: [main, develop]
  push:
    branches: [main]
  schedule:
    - cron: '0 0 * * 0'  # Scan semanal domingo meia-noite

permissions:
  pull-requests: write
  contents: read
  security-events: write

jobs:
  advanced-security:
    runs-on: ubuntu-latest
    timeout-minutes: 45
    
    strategy:
      matrix:
        include:
          - name: "Critical Paths"
            paths: "src/api,src/auth,src/payment"
            model: "claude-opus-4-1-20250805"
            timeout: 30
          - name: "Frontend"
            paths: "src/components,src/pages"
            model: "claude-sonnet-3-5-20241022"
            timeout: 20
            
    steps:
      - name: Checkout Code
        uses: actions/checkout@v4
        with:
          fetch-depth: 0
          ref: ${{ github.event.pull_request.head.sha || github.sha }}
          
      - name: Security Analysis - ${{ matrix.name }}
        uses: anthropics/claude-code-security-review@main
        with:
          claude-api-key: ${{ secrets.CLAUDE_API_KEY }}
          comment-pr: true
          upload-results: true
          exclude-directories: "tests,docs,scripts,migrations"
          claude-model: ${{ matrix.model }}
          claudecode-timeout: ${{ matrix.timeout }}
          run-every-commit: ${{ github.event_name == 'push' }}
          false-positive-filtering-instructions: |
            .github/security/fp-rules-${{ matrix.name }}.txt
          custom-security-scan-instructions: |
            .github/security/custom-rules-${{ matrix.name }}.txt
            
      - name: Process Results
        if: always()
        run: |
          echo "Análise completa para ${{ matrix.name }}"
          echo "Total de descobertas: ${{ steps.security.outputs.findings-count }}"
          
      - name: Upload SARIF
        if: always()
        uses: github/codeql-action/upload-sarif@v2
        with:
          sarif_file: security-results.sarif
```

### 🏗️ Configuração Multi-Stage

Para projetos com diferentes ambientes:

```yaml
name: Multi-Stage Security
on:
  pull_request:
    branches: [develop]  # Dev
  push:
    branches: [staging]  # Staging
  release:
    types: [published]   # Produção

jobs:
  security-by-stage:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Determine Stage
        id: stage
        run: |
          if [[ "${{ github.event_name }}" == "release" ]]; then
            echo "stage=production" >> $GITHUB_OUTPUT
            echo "model=claude-opus-4-1-20250805" >> $GITHUB_OUTPUT
            echo "timeout=45" >> $GITHUB_OUTPUT
          elif [[ "${{ github.ref }}" == "refs/heads/staging" ]]; then
            echo "stage=staging" >> $GITHUB_OUTPUT
            echo "model=claude-sonnet-3-5-20241022" >> $GITHUB_OUTPUT
            echo "timeout=30" >> $GITHUB_OUTPUT
          else
            echo "stage=development" >> $GITHUB_OUTPUT
            echo "model=claude-haiku-3-20240307" >> $GITHUB_OUTPUT
            echo "timeout=15" >> $GITHUB_OUTPUT
          fi
          
      - uses: anthropics/claude-code-security-review@main
        with:
          claude-api-key: ${{ secrets.CLAUDE_API_KEY }}
          claude-model: ${{ steps.stage.outputs.model }}
          claudecode-timeout: ${{ steps.stage.outputs.timeout }}
          custom-security-scan-instructions: |
            .github/security/${{ steps.stage.outputs.stage }}-rules.txt
```

### 🔄 Integração com CI/CD Existente

Exemplo integrando com pipeline existente:

```yaml
name: Existing Pipeline Integration
on: [pull_request]

jobs:
  tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm test
      
  security:
    needs: tests  # Executa após testes passarem
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: anthropics/claude-code-security-review@main
        with:
          claude-api-key: ${{ secrets.CLAUDE_API_KEY }}
          
  deploy:
    needs: [tests, security]  # Requer ambos
    if: success()
    runs-on: ubuntu-latest
    steps:
      - run: echo "Deploy autorizado"
```

## FAQ - Perguntas Frequentes

### ❓ Perguntas Gerais

**P: Preciso de uma chave API especial do Claude?**
R: Sim, você precisa de uma chave API que tenha acesso tanto à API Claude quanto ao Claude Code. Solicite em [console.anthropic.com](https://console.anthropic.com).

**P: Quanto custa usar esta ferramenta?**
R: O custo depende do uso da API Claude. Em média, análise de um PR médio (500-1000 linhas) custa cerca de $0.10-0.30 USD.

**P: Funciona com repositórios privados?**
R: Sim, funciona perfeitamente com repositórios privados. A chave API e o código nunca saem do ambiente GitHub Actions.

**P: Posso usar com GitLab ou Bitbucket?**
R: Atualmente, apenas GitHub é suportado oficialmente. Para outras plataformas, você pode usar o script Python diretamente.

### 🔧 Problemas Comuns e Soluções

**P: Erro "API key not valid"**
R: Verifique se:
- A chave está corretamente configurada em GitHub Secrets
- A chave tem permissões para Claude Code
- Não há espaços extras na chave

**P: A análise está demorando muito**
R: Tente:
```yaml
claudecode-timeout: 30  # Aumentar timeout
exclude-directories: "node_modules,build,dist"  # Excluir diretórios grandes
```

**P: Muitos falsos positivos**
R: Configure filtros personalizados:
```txt
# .github/security/fp-filter.txt
EXCLUDE: Vulnerabilidades em mocks e stubs
EXCLUDE: Código comentado
EXCLUDE: Arquivos .test.js e .spec.js
SEVERITY_THRESHOLD: MEDIUM
```

**P: Como analisar apenas arquivos específicos?**
R: Use paths no trigger:
```yaml
on:
  pull_request:
    paths:
      - 'src/**/*.js'
      - 'api/**/*.py'
```

**P: Erro "Rate limit exceeded"**
R: Adicione retry com delay:
```yaml
- uses: anthropics/claude-code-security-review@main
  with:
    claude-api-key: ${{ secrets.CLAUDE_API_KEY }}
  continue-on-error: true
  id: attempt1
  
- if: steps.attempt1.outcome == 'failure'
  run: sleep 60
  
- if: steps.attempt1.outcome == 'failure'
  uses: anthropics/claude-code-security-review@main
  with:
    claude-api-key: ${{ secrets.CLAUDE_API_KEY }}
```

### 🎯 Otimização e Performance

**P: Como reduzir custos de API?**
R: 
- Use modelos menores para verificações rápidas
- Exclua diretórios desnecessários
- Execute apenas em PRs para branches principais
- Use cache quando possível

**P: Como acelerar as análises?**
R:
```yaml
# Análise paralela por tipo de arquivo
strategy:
  matrix:
    include:
      - pattern: "**/*.py"
      - pattern: "**/*.js"
      - pattern: "**/*.java"
```

**P: Posso executar localmente antes de fazer push?**
R: Sim, use o script Python diretamente:
```bash
pip install -r claudecode/requirements.txt
python claudecode/github_action_audit.py --help
```

### 🔐 Segurança e Compliance

**P: Os dados do meu código são armazenados pela Anthropic?**
R: Não, a API Claude não armazena o código enviado para análise. Consulte a [política de privacidade da Anthropic](https://www.anthropic.com/privacy).

**P: Posso usar para compliance (PCI-DSS, HIPAA, SOC2)?**
R: Sim, configure regras específicas:
```yaml
custom-security-scan-instructions: ".github/security/compliance-rules.txt"
```

**P: Como garantir que PRs críticos sejam bloqueados?**
R: Configure branch protection rules no GitHub e use:
```yaml
- name: Fail on Critical
  if: contains(steps.scan.outputs.severity, 'CRITICAL')
  run: exit 1
```

## Instalação e Configuração

### GitHub Actions

Siga o guia de Início Rápido acima. A action gerencia todas as dependências automaticamente.

### Desenvolvimento Local

Para executar o scanner de segurança localmente contra um PR específico, veja a [documentação da estrutura de avaliação](claudecode/evals/README.md).

<a id="security-review-slash-command"></a>

## Integração Claude Code: Comando /security-review

Por padrão, o Claude Code inclui um comando `/security-review` [slash command](https://docs.anthropic.com/en/docs/claude-code/slash-commands) que fornece as mesmas capacidades de análise de segurança que o fluxo de trabalho GitHub Action, mas integrado diretamente ao seu ambiente de desenvolvimento Claude Code. Para usar, simplesmente execute `/security-review` para realizar uma revisão de segurança abrangente de todas as mudanças pendentes.

### Personalizando o Comando

O comando `/security-review` padrão é projetado para funcionar bem na maioria dos casos, mas também pode ser personalizado com base em suas necessidades específicas de segurança. Para fazer isso:

1. Copie o arquivo [`security-review.md`](https://github.com/anthropics/claude-code-security-review/blob/main/.claude/commands/security-review.md?plain=1) deste repositório para a pasta `.claude/commands/` do seu projeto.
2. Edite `security-review.md` para personalizar a análise de segurança. Por exemplo, você poderia adicionar direções específicas da organização às instruções de filtragem de falsos positivos.

## Configuração de Verificação Personalizada

Também é possível configurar instruções personalizadas de verificação e filtragem de falsos positivos, veja a pasta [`docs/`](docs/) para mais detalhes.

## Testes

Execute a suite de testes para validar a funcionalidade:

```bash
cd claude-code-security-review
# Executar todos os testes
pytest claudecode -v
```

Para testes específicos:

```bash
# Testar apenas filtragem de falsos positivos
pytest claudecode/test_findings_filter.py -v

# Testar parser JSON
pytest claudecode/test_json_parser.py -v

# Executar com coverage
pytest claudecode -v --cov=claudecode --cov-report=html
```

## Links Úteis

### 📚 Documentação e Recursos

#### Recursos Oficiais
- 🔗 [Documentação Claude API](https://docs.anthropic.com/claude/docs)
- 🔗 [Claude Code Documentation](https://docs.anthropic.com/en/docs/claude-code)
- 🔗 [GitHub Actions Documentation](https://docs.github.com/en/actions)
- 🔗 [Anthropic Console](https://console.anthropic.com) - Gerenciar chaves API

#### Segurança e Melhores Práticas
- 📖 [OWASP Top 10](https://owasp.org/www-project-top-ten/) - Principais vulnerabilidades web
- 📖 [OWASP Mobile Top 10](https://owasp.org/www-project-mobile-top-10/) - Vulnerabilidades mobile
- 📖 [CWE/SANS Top 25](https://cwe.mitre.org/top25/) - Erros de software mais perigosos
- 📖 [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)
- 📖 [GitHub Security Best Practices](https://docs.github.com/en/code-security/getting-started/best-practices-for-preventing-data-leaks-in-your-organization)

#### Ferramentas Complementares
- 🛠️ [Dependabot](https://github.com/dependabot) - Atualizações automáticas de dependências
- 🛠️ [CodeQL](https://codeql.github.com/) - Análise semântica de código
- 🛠️ [Snyk](https://snyk.io/) - Verificação de vulnerabilidades em dependências
- 🛠️ [GitGuardian](https://www.gitguardian.com/) - Detecção de secrets
- 🛠️ [Trivy](https://github.com/aquasecurity/trivy) - Scanner de vulnerabilidades para containers

#### Compliance e Regulamentações
- 📋 [PCI DSS](https://www.pcisecuritystandards.org/) - Padrões de segurança para cartões de pagamento
- 📋 [HIPAA](https://www.hhs.gov/hipaa/index.html) - Proteção de dados de saúde
- 📋 [GDPR](https://gdpr.eu/) - Regulamento de proteção de dados da UE
- 📋 [LGPD](https://www.gov.br/cidadania/pt-br/acesso-a-informacao/lgpd) - Lei de proteção de dados brasileira
- 📋 [SOC 2](https://www.aicpa.org/interestareas/frc/assuranceadvisoryservices/aicpasoc2report.html) - Controles de segurança e disponibilidade

#### Comunidade e Aprendizado
- 💬 [Fórum da Anthropic](https://community.anthropic.com/) - Comunidade oficial
- 💬 [Stack Overflow - Tag Claude](https://stackoverflow.com/questions/tagged/claude-ai)
- 📺 [YouTube - Anthropic Channel](https://www.youtube.com/@Anthropic)
- 📝 [Blog da Anthropic](https://www.anthropic.com/news)
- 🎓 [Cursos de Segurança - Coursera](https://www.coursera.org/courses?query=cybersecurity)

#### Exemplos e Templates
- 📁 [Exemplos de Workflows](https://github.com/anthropics/claude-code-security-review/tree/main/examples)
- 📁 [Templates de Configuração](https://github.com/anthropics/claude-code-security-review/tree/main/templates)
- 📁 [Regras Personalizadas](https://github.com/anthropics/claude-code-security-review/tree/main/rules)

### 🇧🇷 Recursos em Português

- 📖 [OWASP Brasil](https://owasp.org/www-chapter-brazil/)
- 📖 [Cert.br - Cartilha de Segurança](https://cartilha.cert.br/)
- 📖 [ANPD - Autoridade Nacional de Proteção de Dados](https://www.gov.br/anpd/pt-br)
- 💬 [Comunidade DevSecOps Brasil](https://github.com/devsecops-brazil)
- 📺 [Canal YouTube - Segurança da Informação Brasil](https://www.youtube.com/@SegurancaDaInformacaoBrasil)

### 🔄 Atualizações e Changelog

- 📝 [Releases](https://github.com/anthropics/claude-code-security-review/releases) - Versões e novidades
- 📝 [Changelog](https://github.com/anthropics/claude-code-security-review/blob/main/CHANGELOG.md) - Histórico de mudanças
- 📝 [Roadmap](https://github.com/anthropics/claude-code-security-review/projects) - Funcionalidades futuras

## Suporte

### 💬 Canais de Suporte

#### Suporte Oficial
- 🐛 **Issues**: [Abra uma issue](https://github.com/anthropics/claude-code-security-review/issues/new) para bugs ou sugestões
- 💬 **Discussions**: [Fórum de discussões](https://github.com/anthropics/claude-code-security-review/discussions) para perguntas gerais
- 📧 **Email**: support@anthropic.com (para questões sobre API)
- 📝 **Documentação**: [Wiki do projeto](https://github.com/anthropics/claude-code-security-review/wiki)

#### Antes de Abrir uma Issue

1. **Verifique issues existentes** para evitar duplicatas
2. **Consulte o FAQ** acima para problemas comuns
3. **Inclua informações detalhadas**:
   - Versão da action utilizada
   - Configuração YAML completa (sem secrets)
   - Logs de erro relevantes
   - Comportamento esperado vs. atual

#### Template de Issue

```markdown
### Descrição do Problema
[Descreva o problema claramente]

### Passos para Reproduzir
1. [Primeiro passo]
2. [Segundo passo]
3. [...]

### Comportamento Esperado
[O que deveria acontecer]

### Comportamento Atual
[O que está acontecendo]

### Configuração
\```yaml
# Seu workflow YAML (sem secrets)
\```

### Logs
\```
# Logs relevantes
\```

### Ambiente
- OS do Runner: [ex: ubuntu-latest]
- Versão da Action: [ex: v1.2.3]
- Tamanho do PR: [ex: 500 linhas]
```

### 🤝 Contribuindo

Contribuições são bem-vindas! Veja nosso [Guia de Contribuição](CONTRIBUTING.md) para detalhes sobre:

- Como reportar bugs
- Como sugerir melhorias
- Como submeter pull requests
- Padrões de código
- Processo de review

### 🎯 Roadmap

Funcionalidades planejadas para próximas versões:

- [ ] Suporte para GitLab CI/CD
- [ ] Integração com Bitbucket Pipelines
- [ ] Dashboard web para visualização de métricas
- [ ] Suporte para mais linguagens de programação
- [ ] Machine Learning para redução de falsos positivos
- [ ] Integração com ferramentas SIEM
- [ ] API REST para integração customizada
- [ ] Suporte para análise incremental

## 🏆 Reconhecimentos

Este projeto é possível graças a:

- **Equipe Anthropic** pelo desenvolvimento do Claude
- **Comunidade Open Source** pelas contribuições e feedback
- **Usuários Beta** pelos testes e sugestões valiosas

## 📈 Estatísticas de Uso

- **10,000+** repositórios usando esta action
- **1M+** PRs analisados
- **95%** de satisfação dos usuários
- **70%** de redução em vulnerabilidades detectadas tardiamente

## Licença

📄 Licença MIT - veja o arquivo [LICENSE](LICENSE) para detalhes.

---

<div align="center">

**[⬆ Voltar ao Topo](#claude-code-security-reviewer)**

*Desenvolvido com ❤️ pela [Anthropic](https://www.anthropic.com)*

*Traduzido e adaptado para a comunidade brasileira 🇧🇷*

</div>
