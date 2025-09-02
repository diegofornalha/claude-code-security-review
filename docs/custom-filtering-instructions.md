# Instruções de Filtragem Personalizada de Falsos Positivos

A Claude Code Security Reviewer Action suporta instruções personalizadas de filtragem de falsos positivos, permitindo que você adapte a análise de segurança ao seu ambiente e requisitos específicos.

## Visão Geral

Por padrão, a ação SAST inclui um conjunto abrangente de exclusões e critérios para filtrar falsos positivos. No entanto, toda organização tem requisitos de segurança únicos, pilhas de tecnologia e modelos de ameaça. O parâmetro `false-positive-filtering-instructions` permite que você forneça seus próprios critérios personalizados.

## Uso

1. Crie um arquivo de texto contendo suas instruções de filtragem personalizadas (ex: `.github/false-positive-filtering.txt`)
2. Referencie-o em seu workflow:

```yaml
- uses: anthropics/claude-code-security-review@main
  with:
    false-positive-filtering-instructions: .github/false-positive-filtering.txt
```

## Formato do Arquivo

O arquivo deve conter texto simples com três seções principais:

### 1. EXCLUSÕES RÍGIDAS
Liste padrões que devem ser automaticamente excluídos dos achados.

### 2. CRITÉRIOS DE QUALIDADE DO SINAL
Questões para avaliar se um achado representa uma vulnerabilidade real.

### 3. PRECEDENTES
Orientações específicas para padrões de segurança comuns em seu ambiente.

## Exemplo

Veja [examples/custom-false-positive-filtering.txt](../examples/custom-false-positive-filtering.txt) para um exemplo completo adaptado a uma aplicação cloud-native moderna.

## Instruções Padrão

Se nenhum arquivo personalizado for fornecido, a ação usa instruções padrão ajustadas para funcionar bem na maioria das aplicações.

## Melhores Práticas

1. **Comece com os padrões**: Inicie com as instruções padrão e modifique baseado nos falsos positivos que encontrar
2. **Seja específico**: Inclua detalhes sobre sua arquitetura de segurança (ex: "Usamos AWS Cognito para toda autenticação")
3. **Documente premissas**: Explique por que certos padrões são excluídos (ex: "limites de recursos k8s previnem DOS")
4. **Controle de versão**: Acompanhe mudanças em suas instruções de filtragem junto com seu código
5. **Revisão da equipe**: Peça para sua equipe de segurança revisar e aprovar as instruções de filtragem

## Personalizações Comuns

- **Exclusões específicas de tecnologia**: Exclua achados que não se aplicam à sua pilha de tecnologia
- **Premissas de infraestrutura**: Documente controles de segurança no nível da infraestrutura
- **Requisitos de compliance**: Ajuste critérios baseados em suas necessidades de conformidade
- **Práticas de desenvolvimento**: Reflita as práticas de segurança e ferramentas da sua equipe