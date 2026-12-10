# Health System Diagnosis

## Project overview

Health system capacity and performance indicators.

## Research or development question

Where do capacity and service delivery indicators reveal bottlenecks?

## Objectives and proposed methodology

Define comparable resource, access and outcome measures and assess data completeness.

## Data and evidence

Source versions, access conditions, variable definitions and provenance must be recorded before analytical claims are made.

## Repository structure

The local laboratory baseline reserves `data/`, `src/`, `notebooks/`, `scripts/`, `tests/`, `docs/` and `reports/`. Existing project-specific directories may coexist. Empty directories may not appear in Git.

## Reproducibility and limitations

Execution instructions, dependencies, data availability and validation results require confirmation against the selected code revision. No new results or verified execution are claimed by this documentation update.

## Project status

Documented project scope — implementation and reproducibility not independently verified in this editorial pass.

## Licensing

Consult the applicable repository license and third-party data terms; this README grants no additional rights.

---

## Historical project documentation

The following material reproduces the previously published README in its original language. It records historical project descriptions, methods, reported results and execution instructions, not a new validation. Where it conflicts with the current overview, the discrepancy remains open for project-level review. Historical claims, links, commands and dependencies have not been independently verified.


# 🏥 Diagnóstico do Sistema de Saúde

[![Licença: MIT](https://img.shields.io/badge/Licença-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.9+](https://img.shields.io/badge/python-3.9+-blue.svg)](https://www.python.org/downloads/)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.XXXXXX.svg)](https://doi.org/10.5281/zenodo.XXXXXX)
[![Streamlit](https://img.shields.io/badge/Streamlit-Aplicativo_Web-FF4B4B)](https://streamlit.io)

## 📌 Sumário
1. [Visão Geral](#-visão-geral)
2. [Funcionalidades](#-funcionalidades)
3. [Fontes de Dados](#-fontes-de-dados)
4. [Instalação](#-instalação)
5. [Como Usar](#-como-usar)
6. [Metodologia](#-metodologia)
7. [Estrutura do Projeto](#-estrutura-do-projeto)
8. [Contribuição](#-contribuição)
9. [Licença](#-licença)
10. [Contato](#-contato)

---

## 🌐 Visão Geral

Ferramenta de análise para mapeamento da capacidade, demanda e eficiência de unidades de saúde, com foco em:

- 🏥 Identificação de sobrecarga e subutilização
- 📊 Otimização de alocação de recursos
- 🚨 Detecção de gargalos operacionais
- 📈 Projeção de cenários futuros

**Aplicações principais:**
- Planejamento estratégico em saúde pública
- Redesenho de redes de atenção
- Auditoria de eficiência operacional
- Alocação inteligente de insumos

---

## ✨ Funcionalidades

### Principais Métricas
| Indicador | Descrição | Fórmula |
|-----------|-----------|---------|
| Taxa de Ocupação | % de capacidade utilizada | `(Demanda/Capacidade)*100` |
| Tempo Médio de Espera | Minutos por atendimento | `Σtempos/n` |
| Custo por Procedimento | Eficiência financeira | `Custo total/Procedimentos` |

### Análises Especiais
```python
from saude_publica import AnalisadorUnidades

analise = AnalisadorUnidades(
    dados='ubs.csv',
    metrica='sobrecarga',
    limite=85  # % de capacidade
)
resultados = analise.gerar_relatorio()
```

---

## 📊 Fontes de Dados

### Fontes Nacionais
| Fonte | Dados | Período | Acesso |
|-------|-------|---------|--------|
| DATASUS | CNES, SIH, SIAS | 2010-2023 | API |
| IBGE | Demografia regional | Anual | CSV |
| Secretarias Estaduais | Fluxo de atendimento | Mensal | JSON |

**Estrutura Básica:**
```python
import pandas as pd

ubs = pd.DataFrame({
    'id_unidade': [1, 2],
    'municipio': ['São Paulo', 'Rio de Janeiro'],
    'leitos': [20, 15],
    'atendimentos_mes': [4500, 3200],
    'equipamentos': ['Raio-X, Ultrassom', 'Raio-X']
})
```

---

## ⚙️ Instalação

### Requisitos Mínimos
- Python 3.9+
- 8GB RAM (16GB recomendado)
- 10GB de espaço em disco

### Instalação via pip
```bash
pip install diagnostico-saude
```

### Modo Desenvolvimento
```bash
git clone https://github.com/seu-usuario/diagnostico-saude.git
cd diagnostico-saude
pip install -e ".[dev]"
```

---

## 🚀 Como Usar

### 1. Linha de Comando
```bash
diagnostico-saude --input unidades.csv --output resultados/
```

### 2. Biblioteca Python
```python
from diagnostico_saude import MapaCalor

mapa = MapaCalor(
    dados='ubs_sp.geojson',
    metrica='tempo_espera'
)
mapa.visualizar()
```

### 3. Painel Interativo
```bash
streamlit run app/painel_principal.py
```

---

## 🔍 Metodologia

### Fluxo de Análise
```mermaid
graph TD
    A[Coleta de Dados] --> B[Limpeza]
    B --> C[Geocodificação]
    C --> D[Cálculo de Métricas]
    D --> E[Classificação de Unidades]
    E --> F[Geração de Insights]
```

### Indicadores-Chave:
1. **Índice de Sobrecarga**: `(Atendimentos/Capacidade Teórica)`
2. **Eficiência Operacional**: `(Procedimentos/Recursos)`
3. **Acessibilidade Geográfica**: `Distância média da população`

---

## 🗃️ Estrutura do Projeto

```
diagnostico-saude/
├── dados/
│   ├── brutos/            # Dados originais
│   └── processados/       # Dados tratados
├── docs/
│   ├── metodologia.md     # Detalhes técnicos
│   └── casos_uso.md       # Exemplos práticos
├── diagnostico_saude/
│   ├── core/              # Lógica principal
│   ├── geo/               # Análises espaciais
│   └── visualizacao/      # Gráficos e mapas
├── notebooks/             # Análises exploratórias
├── requirements.txt
└── README.md
```

---

## 🤝 Contribuição

1. **Reporte Problemas** via [issues](https://github.com/seu-usuario/diagnostico-saude/issues)
2. **Siga Padrões**:
   ```python
   def nova_funcao(param: pd.DataFrame) -> dict:
       '''Documente claramente os parâmetros e retornos'''
       # Use type hints e docstrings
       return resultado
   ```
3. **Fluxo Recomendado**:
   ```bash
   git checkout -b feature/nova-analise
   git commit -m "Adiciona cálculo de eficiência"
   git push origin feature/nova-analise
   ```

---

## 📜 Licença

MIT License - Veja [LICENÇA](LICENÇA) para detalhes.

```text
Copyright 2023 Diagnóstico do Sistema de Saúde

Permissão é concedida, gratuitamente...
```

---

## 📧 Contato

**Equipe Técnica**  
[tecnico@diagnosticosaude.org.br](mailto:tecnico@diagnosticosaude.org.br)  

**Suporte**  
[suporte@diagnosticosaude.org.br](mailto:suporte@diagnosticosaude.org.br)  

**Redes Sociais**  
[![Twitter](https://img.shields.io/twitter/follow/DiagnosticoSaude?style=social)](https://twitter.com/DiagnosticoSaude)

---

💡 **Dica Profissional:** Para grandes volumes de dados, utilize nossa imagem Docker otimizada:
```bash
docker pull diagnosticosaude/analise-completa:latest
```

> **Nota Importante:** Os dados sensíveis devem ser tratados conforme a LGPD. Consulte nosso [Guia de Segurança](docs/seguranca.md).
```

### Destaques:

1. **Contexto Brasileiro**: Integração com DATASUS e sistemas nacionais
2. **Foco em Gestão Pública**: Métricas alinhadas ao SUS
3. **Praticidade**: Múltiplas formas de uso (CLI, API, Web)
4. **Rigor Técnico**: Metodologia validada
5. **Pronto para Produção**: Pipelines automatizados

### Para Implementação:

1. Configure acesso aos sistemas DATASUS
2. Adapte thresholds para sua região
3. Personalize painéis com indicadores locais
4. Integre com sistemas municipais de saúde
