# 🌡️ TempMonitor Pro v1.0

Sistema profissional de monitoramento e análise de temperaturas desenvolvido em **C**, com estatísticas detalhadas, gráficos ASCII e relatórios completos para análise climática mensal.

## 📋 Descrição

TempMonitor Pro é uma aplicação robusta para registro e análise de temperaturas diárias. O sistema oferece múltiplas formas de visualização dos dados, incluindo relatórios estatísticos, gráficos de barras e linhas em ASCII, e tabelas detalhadas com classificação de status.

## ✨ Funcionalidades

### 📊 Análises Disponíveis

1. **📈 Relatório Estatístico Completo**
   - Temperatura média do período
   - Temperatura máxima e mínima com identificação do dia
   - Amplitude térmica
   - Contagem de dias acima e abaixo da média
   - Cálculos precisos e formatados

2. **📉 Gráfico de Temperaturas**
   - Gráfico de barras horizontais (cada * = ~2°C)
   - Gráfico de linha conectando temperaturas
   - Indicação visual de subidas e descidas
   - Escala automática baseada nos dados inseridos
   - Visualização otimizada para terminal

3. **📋 Tabela Detalhada**
   - Listagem dia a dia com classificação de status
   - Status inteligente: "Muito Alto", "Acima", "Abaixo", "Muito Baixo"
   - Comparação automática com a média do período
   - Formatação clara e organizada

4. **🔄 Inserção de Novas Temperaturas**
   - Substituição completa dos dados
   - Validação rigorosa de entrada
   - Confirmação visual de cada registro

### 🛡️ Validações e Segurança

- ✅ Validação de temperatura entre -50°C e 60°C
- ✅ Validação de dias do mês (1-31)
- ✅ Tratamento de entradas inválidas
- ✅ Limpeza automática de buffer
- ✅ Proteção contra overflow
- ✅ Mensagens de erro claras e instrutivas

## 🚀 Como Usar

### Pré-requisitos
- Compilador GCC (MinGW no Windows ou GCC no Linux/Mac)
- Terminal ou Prompt de Comando

### Compilação

**Windows:**
```bash
gcc "Tempmonitor_Pro_v1_0.c" -o tempmonitor.exe
```

**Linux/Mac:**
```bash
gcc "Tempmonitor_Pro_v1_0.c" -o tempmonitor
```

### Execução

**Windows:**
```bash
tempmonitor.exe
```

**Linux/Mac:**
```bash
./tempmonitor
```

## 📖 Exemplo de Uso

### Tela Inicial
```
===============================================
        TEMPMONITOR PRO v1.0
    Sistema de Monitoramento de Temperaturas
-----------------------------------------------
         Produzido por Rodrigo Correia Diniz
           Análise e Desenvolvimento de Sistemas
===============================================

Digite o nome do mês (ex: Janeiro, Fevereiro): Janeiro
Digite o número de dias do mês (1-31): 31
```

### Entrada de Dados
```
ENTRADA DE DADOS - Janeiro (31 dias)
-------------------------------------------
Por favor, insira a temperatura máxima de cada dia:

Digite a temperatura máxima do dia 01/Janeiro: 28.5
OK - Temperatura do dia 01: 28.50°C registrada!

Digite a temperatura máxima do dia 02/Janeiro: 30.2
OK - Temperatura do dia 02: 30.20°C registrada!

[...]

SUCESSO - Todas as 31 temperaturas foram registradas!
```

### Relatório Estatístico
```
RELATÓRIO ESTATÍSTICO - Janeiro
==========================================
Temperatura Média:      27.45°C
Temperatura Máxima:     32.80°C (Dia 15)
Temperatura Mínima:     22.10°C (Dia 8)
Amplitude Térmica:      10.70°C
Dias acima da média:    14 dias
Dias abaixo da média:   17 dias
==========================================
```

### Gráfico de Barras
```
GRÁFICO DE TEMPERATURAS - Janeiro
================================================
Temperatura máxima: 32.8°C | Temperatura mínima: 22.1°C

Gráfico de Barras (cada '*' representa ~2°C):
Dia | Temp(°C) | Gráfico
----|----------|------------------------------
 1  |   28.5   | ************** (28.5°C)
 2  |   30.2   | *************** (30.2°C)
 3  |   27.8   | ************* (27.8°C)
[...]
```

### Menu Principal
```
MENU DE ANÁLISES
==================
1. Exibir Relatório Estatístico
2. Exibir Gráfico de Temperaturas
3. Exibir Tabela Detalhada
4. Inserir Novas Temperaturas
5. Sair
Escolha uma opção:
```

## 🛠️ Tecnologias e Conceitos

### Linguagem
- **C** (ANSI C / C99)
- Bibliotecas padrão: `stdio.h`, `stdlib.h`, `string.h`

### Estruturas de Dados
- Arrays de floats para armazenamento de temperaturas
- Strings para nomes e status
- Ponteiros para passagem de parâmetros

### Conceitos Aplicados

**Programação Estruturada:**
- ✅ Modularização com 11 funções especializadas
- ✅ Separação de responsabilidades
- ✅ Código limpo e documentado

**Manipulação de Dados:**
- ✅ Arrays unidimensionais
- ✅ Passagem por referência (ponteiros)
- ✅ Cálculos estatísticos (média, máximo, mínimo)

**Entrada e Saída:**
- ✅ Validação robusta de entrada
- ✅ Formatação profissional de saída
- ✅ Limpeza de buffer
- ✅ Mensagens de feedback ao usuário

**Estruturas de Controle:**
- ✅ Loops `for` para iterações
- ✅ Loops `while` para validação
- ✅ `switch-case` para menu
- ✅ Condicionais complexas

**Algoritmos:**
- ✅ Busca de máximo e mínimo
- ✅ Cálculo de média
- ✅ Contadores e acumuladores
- ✅ Normalização de dados para gráficos

## 🎨 Arquitetura do Sistema

```
main()
├── exibirBoasVindas()
├── Coleta de dados iniciais
├── lerTemperaturas()
│   ├── Loop de validação
│   └── Confirmação de registro
└── Menu Principal (loop)
    ├── exibirRelatorio()
    │   ├── calcularEstatisticas()
    │   └── contarDiasAcimaMedia()
    ├── exibirGrafico()
    ├── exibirTabela()
    ├── lerTemperaturas()
    └── Sair
```

## 📚 Funções Principais

| Função | Descrição |
|--------|-----------|
| `exibirBoasVindas()` | Tela inicial do sistema |
| `lerTemperaturas()` | Entrada validada de dados |
| `calcularEstatisticas()` | Cálculos de média, max, min |
| `contarDiasAcimaMedia()` | Contador de dias especiais |
| `exibirRelatorio()` | Relatório estatístico completo |
| `exibirGrafico()` | Visualização gráfica em ASCII |
| `exibirTabela()` | Tabela detalhada com status |
| `limparBuffer()` | Limpeza segura de entrada |
| `pausar()` | Controle de fluxo do programa |

## 🎯 Diferenciais do Projeto

- 🎨 **Interface amigável** com feedback visual constante
- 🔒 **Validação robusta** de todas as entradas
- 📊 **Múltiplas visualizações** dos mesmos dados
- 🧮 **Cálculos precisos** com duas casas decimais
- 🎯 **Menu intuitivo** com opções numeradas
- 💡 **Mensagens claras** de erro e sucesso
- 🔄 **Reutilização de código** através de funções modulares
- 📈 **Gráficos ASCII criativos** para visualização em terminal

## 📚 Aprendizados do Projeto

Este projeto demonstra:
- Programação modular avançada em C
- Manipulação eficiente de arrays
- Validação robusta de entrada do usuário
- Cálculos estatísticos aplicados
- Criação de interfaces de terminal profissionais
- Uso de ponteiros para múltiplos retornos
- Gestão de memória e buffer
- Design de menu interativo
- Formatação de dados para apresentação

## 🔧 Possíveis Melhorias

- [ ] Exportar dados para arquivo CSV
- [ ] Gráficos com cores ANSI
- [ ] Comparação entre múltiplos meses
- [ ] Previsão de tendências
- [ ] Alertas de temperaturas extremas
- [ ] Histórico de registros
- [ ] Interface gráfica (GTK/Qt)
- [ ] Integração com APIs de clima
- [ ] Geração de relatórios em PDF

## 💼 Casos de Uso

- 📍 Estações meteorológicas
- 🏭 Monitoramento industrial
- 🌾 Agricultura de precisão
- 🏢 Gestão de climatização predial
- 📊 Análises acadêmicas
- 🔬 Pesquisas científicas

## 👨‍💻 Autor

**Rodrigo Correia Diniz**
- Curso: Análise e Desenvolvimento de Sistemas
- GitHub: [@nexquanta](https://github.com/nexquanta)

## 📝 Informações Técnicas

- **Versão**: 1.0
- **Linguagem**: C (ANSI C)
- **Plataforma**: Multiplataforma (Windows, Linux, macOS)
- **Tamanho máximo de dados**: 31 dias
- **Precisão**: 2 casas decimais

## 📝 Licença

Este projeto é de código aberto e está disponível para fins educacionais.

---

⭐ Se este projeto foi útil para você, considere dar uma estrela!

💡 **Dica**: Excelente projeto para demonstrar domínio de C em entrevistas técnicas e processos seletivos!

🌡️ **Slogan**: *"Monitorando temperaturas com precisão e estilo!"*