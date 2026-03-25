# 📡 Telemetry Simulation Analyzer

Um sistema de análise de telemetria baseado em um dataset CSV, projetado para simular a leitura, inspeção e diagnóstico de parâmetros críticos de missões aeroespaciais.  
O algoritmo avalia automaticamente segurança de decolagem, autonomia energética, anomalias e riscos operacionais.

---

## 📌 Sumário
- #sobre-o-projeto
- #funcionalidades
- #estrutura-do-dataset
- #tecnologias-utilizadas
- #como-executar


---

## 🚀 Sobre o Projeto

Este script lê uma linha aleatória do arquivo `telemetry_simulation.csv` e realiza:

- Impressão dos principais parâmetros técnicos  
- Avaliação automática da condição de lançamento  
- Cálculo detalhado de autonomia energética  
- Identificação de anomalias  
- Sugestões de risco baseadas nos dados coletados  

Ideal para:
- Simulações  
- Treinamento de IA  
- Estudos de sistemas embarcados  
- Projetos acadêmicos  

---

## ✨ Funcionalidades

- 🔎 Leitura de telemetria simulada

    <img width="680" height="652" alt="image" src="https://github.com/user-attachments/assets/90de5908-beda-4b2d-bcbf-d4cbd79bc67d" />



- 🚦 Avaliação automática da condição de lançamento

    <img width="1742" height="222" alt="image" src="https://github.com/user-attachments/assets/d16787e7-7c2c-456a-988e-a4317c97463f" />


- ⚡ Cálculo de autonomia energética

    <img width="989" height="473" alt="image" src="https://github.com/user-attachments/assets/62459c4e-8e56-43e1-8d0f-9e3f520f595e" />

  
- ❗ Detecção de anomalias  
- 🔥 Geração de riscos operacionais  
- 📊 Classificação das categorias de dados
    <img width="770" height="861" alt="image" src="https://github.com/user-attachments/assets/8c7a060f-a05d-474c-b75d-835b24410e34" />


---

## 📁 Estrutura do Dataset

O arquivo `telemetry_simulation.csv` deve conter:

| Coluna | Descrição |
|-------|-----------|
| `internal_temp_c` | Temperatura interna |
| `external_temp_c` | Temperatura externa |
| `battery_voltage_v` | Voltagem da bateria |
| `battery_current_a` | Corrente da bateria |
| `battery_soc_percent` | Estado de carga (%) |
| `battery_capacity_ah` | Capacidade (Ah) |
| `energy_available_kwh` | Energia disponível |
| `power_load_kw` | Carga de energia |
| `energy_loss_percent` | Perdas (%) |
| `tank_pressure_bar` | Pressão do tanque |
| `structural_integrity` | Integridade estrutural (0/1) |
| `critical_modules_status` | Módulos críticos (0/1) |
| `telemetry_link_status` | Link de telemetria (0/1) |
| `estimated_autonomy_min` | Autonomia prevista |
| `launch_decision` | Decisão inicial |

---

## 🔧 Tecnologias Utilizadas
- **Python 3.8+**
- **Pandas**

---

## ▶ Como Executar

1. Clone o repositório:

```bash
git clone https://github.com/seuusuario/seu-repositorio.git
pip install pandas
