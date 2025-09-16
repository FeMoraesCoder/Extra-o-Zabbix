# Projeto de Extração de Incidentes do Zabbix

![Python](https://img.shields.io/badge/python-3.10%2B-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![Status](https://img.shields.io/badge/status-active-brightgreen)

## Visão Geral
Este projeto automatiza a extração de incidentes resolvidos do Zabbix, transformando-os em relatórios CSV detalhados para análise de desempenho e tomada de decisão. A solução conecta-se à API do Zabbix, coleta dados de eventos de incidentes e recuperação, e gera relatórios com informações críticas como tempo de resolução, hosts afetados e severidade dos incidentes.

## :rocket: Funcionalidades Principais
- **Conexão segura com API do Zabbix** usando token de autenticação
- **Filtragem inteligente** de incidentes resolvidos
- **Conversão automática de fuso horário** para America/Sao_Paulo
- **Geração automática de relatórios CSV** com datas formatadas
- **Cálculo preciso de duração** dos incidentes
- **Classificação de severidade** com mapeamento amigável

## :repeat: Fluxo do Processo
```mermaid
graph TD
    A[Início] --> B[Conectar ao Zabbix API]
    B --> C[Definir período e fuso horário]
    C --> D[Coletar eventos problemáticos]
    D --> E[Filtrar incidentes resolvidos]
    E --> F[Coletar eventos de recuperação]
    F --> G[Processar e converter datas]
    G --> H[Coletar dados das triggers]
    H --> I[Gerar DataFrame]
    I --> J[Exportar para CSV]
    J --> K[Relatório Final]
```

## :computer: Tecnologias Utilizadas
- **Python 3.10+**
- Bibliotecas:
  - `pyzabbix`
  - `pandas`
  - `pytz`
- **Git** para controle de versão

## :warning: Pré-requisitos
1. Token de API do Zabbix
2. Python 3.10+ instalado
3. Bibliotecas: `pyzabbix`, `pandas`, `pytz`

## :gear: Configuração
1. Clone o repositório:
```bash
git clone https://github.com/seu-usuario/projeto-zabbix-extracao.git
```

2. Instale as dependências:
```bash
pip install pyzabbix pandas pytz
```

3. Configure seu token de API no script:
```python
zapi.login(api_token="SEU_TOKEN_AQUI")
```

## :play_or_pause_button: Uso
Execute o script principal:
```bash
python extracao.py
```

O relatório será salvo na pasta `Downloads` no formato:  
`incidentes_zabbix_AAAA-MM-DD_HH-MM-SS.csv`

## :bar_chart: Estrutura do Relatório
| Coluna         | Descrição                              | Formato               |
|----------------|----------------------------------------|-----------------------|
| incidente_id   | ID único do incidente no Zabbix       | Numérico             |
| host           | Host(s) afetado(s)                    | Texto                |
| descricao      | Descrição do incidente                | Texto                |
| prioridade     | Nível de prioridade (0-5)             | Numérico             |
| severidade     | Classificação de severidade           | Texto                |
| inicio         | Data/hora de início do incidente      | AAAA-MM-DD HH:MM:SS  |
| fim            | Data/hora de resolução                | AAAA-MM-DD HH:MM:SS  |
| duracao        | Tempo total de resolução              | Xh Ym                |

**Legenda de Severidade**:
| Severidade     | Níveis correspondentes                |
|----------------|---------------------------------------|
| Informativo    | Prioridade 0-1                        |
| Alerta         | Prioridade 2                          |
| Crítico        | Prioridade 3-5                        |

## :construction: Melhorias Futuras
- [ ] Adicionar autenticação por arquivo de configuração

## :page_facing_up: Licença
Distribuído sob a licença MIT. Veja `LICENSE` para mais informações.

## :email: Contato
Felipe de Moraes - Corporativo - [felipe.aparecido@luminiitsolutions.com](mailto:felipe.aparecido@luminiitsolutions.com)  
Felipe de Moraes - Pessoal - [felimoraaparecido@hotmail.com](mailto:felimoraaparecido@hotmail.com)  
Link do Projeto: [https://github.com/seu-usuario/projeto-zabbix-extracao](https://github.com/seu-usuario/projeto-zabbix-extracao)

---
