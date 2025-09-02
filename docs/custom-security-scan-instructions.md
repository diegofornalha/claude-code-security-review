# Instruções para Verificação de Segurança Personalizada

O Claude Code Security Reviewer Action oferece suporte a instruções personalizadas de verificação de segurança, permitindo adicionar categorias de vulnerabilidades específicas da organização à auditoria de segurança.

## Visão Geral

A verificação de segurança padrão cobre categorias comuns de vulnerabilidades como injeção SQL, XSS, problemas de autenticação, etc. No entanto, organizações frequentemente têm preocupações específicas de segurança baseadas em:
- Stack tecnológico (GraphQL, gRPC, provedores de nuvem específicos)
- Requisitos de conformidade (GDPR, HIPAA, PCI DSS)
- Vulnerabilidades específicas do setor (serviços financeiros, saúde)
- Frameworks e bibliotecas personalizadas

O parâmetro `custom-security-scan-instructions` permite estender as categorias de segurança que o Claude verifica.

## Uso

1. Crie um arquivo de texto contendo suas categorias de segurança personalizadas (ex.: `.github/custom-security-categories.txt`)
2. Referencie-o no seu workflow:

```yaml
- uses: anthropics/claude-code-security-review@main
  with:
    custom-security-scan-instructions: .github/custom-security-categories.txt
```

## Formato do Arquivo

O arquivo deve conter categorias de segurança adicionais no mesmo formato das categorias padrão. Cada categoria deve:
- Começar com um cabeçalho descritivo em negrito (usando `**Nome da Categoria:**`)
- Listar vulnerabilidades ou padrões específicos para verificar
- Usar descrições claras e acionáveis

### Estrutura de Exemplo:
```
**Nome da Categoria:**
- Vulnerabilidade ou padrão específico para verificar
- Outro problema específico para procurar
- Descrição detalhada do que constitui essa vulnerabilidade

**Outra Categoria:**
- Mais verificações específicas
- Padrões adicionais para identificar
```

## Exemplos

### Exemplo Específico do Setor
Veja [examples/organization-specific-scan-instructions.txt](../examples/custom-security-scan-instructions.txt) para um exemplo de conjunto de instruções que personalizam o Claude Code para procurar fraquezas de segurança específicas do setor, incluindo:
- Verificações de conformidade (GDPR, HIPAA, PCI DSS)
- Segurança de serviços financeiros
- Problemas específicos de e-commerce

## Como Funciona

Suas instruções personalizadas são adicionadas ao prompt de auditoria de segurança após a categoria padrão "Data Exposure" (Exposição de Dados). Isso significa:
1. Todas as categorias padrão ainda são verificadas
2. Suas categorias personalizadas estendem (não substituem) a verificação padrão
3. As mesmas diretrizes de severidade ALTA/MÉDIA/BAIXA se aplicam

## Melhores Práticas

1. **Seja Específico**: Forneça descrições claras do que constitui cada vulnerabilidade
2. **Inclua Contexto**: Explique por que algo é uma vulnerabilidade no seu ambiente
3. **Forneça Exemplos**: Quando possível, descreva cenários específicos de ataques
4. **Evite Duplicatas**: Verifique as categorias padrão para evitar redundância
5. **Mantenha o Foco**: Adicione apenas categorias relevantes para sua base de código

## Referência de Categorias Padrão

A verificação padrão já inclui:
- Validação de Entrada (injeção SQL, injeção de comandos, XXE, etc.)
- Autenticação e Autorização
- Gerenciamento de Criptografia e Secrets
- Injeção e Execução de Código
- Exposição de Dados

Suas categorias personalizadas devem complementar estas, não duplicá-las.

## Dicas para Escrever Categorias Eficazes

1. **Específicas da Tecnologia**: Adicione verificações para seu stack tecnológico específico
   ```
   **Segurança GraphQL:**
   - Ataques de profundidade de consulta permitindo recursão ilimitada
   - Bypass de autorização no nível de campo
   - Vazamento de dados de introspecção em produção
   ```

2. **Focadas em Conformidade**: Adicione requisitos regulamentares
   ```
   **Conformidade GDPR:**
   - Processamento de dados pessoais sem mecanismos de consentimento
   - Limites de retenção de dados ausentes
   - Falta de APIs de portabilidade de dados
   ```

3. **Lógica de Negócio**: Adicione vulnerabilidades específicas do domínio
   ```
   **Processamento de Pagamentos:**
   - Vulnerabilidades de replay de transações
   - Manipulação de conversão de moeda
   - Bypass no processo de reembolso
   ```