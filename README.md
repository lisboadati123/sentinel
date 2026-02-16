# 🛡️ SENTINEL

> **Sistema de monitoramento de rede e alertas de saúde do sistema para ambientes corporativos e domésticos.**



![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white)




![Status](https://img.shields.io/badge/Status-Em%20Desenvolvimento%20Ativo-brightgreen?style=flat-square)




![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)




![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux-lightgrey?style=flat-square)



---

## 📌 Sobre o Projeto

O **SENTINEL** nasceu de uma necessidade real: durante atendimentos técnicos, percebi que muitos problemas em computadores e redes corporativas só eram descobertos **depois** que causavam prejuízo — lentidão severa, queda de conexão, falha de hardware iminente.

O SENTINEL resolve isso com **monitoramento contínuo e alertas proativos**, permitindo que o técnico ou o próprio cliente saiba de um problema antes que ele se torne crítico.

Já está em uso em **clientes corporativos atendidos de forma autônoma** em Porto Alegre, RS.

---

## 🚨 Problema que Resolve

| Situação sem SENTINEL | Situação com SENTINEL |
|---|---|
| Disco cheio → sistema trava → perda de dados | Alerta em tempo real ao atingir 80% de uso |
| Dispositivo desconectado da rede → usuário não consegue trabalhar | Detecção imediata de dispositivos offline |
| CPU superaquecendo → dano permanente ao hardware | Monitoramento de temperatura com alerta de threshold |
| RAM esgotada → lentidão extrema | Alerta de uso crítico de memória |

---

## ⚙️ Funcionalidades

### 🖥️ Monitoramento do Sistema
- **CPU** — uso em tempo real, por núcleo e temperatura
- **Memória RAM** — uso total, disponível e percentual
- **Disco** — espaço usado, disponível e velocidade de leitura/escrita
- **Processos** — lista dos processos com maior consumo de recursos

### 🌐 Monitoramento de Rede
- **Dispositivos conectados** — mapeamento automático de IPs e MACs na rede local
- **Detecção de novos dispositivos** — alerta quando um device desconhecido entra na rede
- **Detecção de dispositivos offline** — alerta quando um device cadastrado sai da rede
- **Uso de banda** — upload e download em tempo real

### 🔔 Sistema de Alertas
- Alertas configuráveis por threshold (ex: CPU > 90% por mais de 30s)
- Notificações no sistema operacional (Windows/Linux)
- Log estruturado de todos os eventos com timestamp
- Histórico de alertas para análise posterior

---

## 🏗️ Arquitetura
sentinel/
├── core/
│   ├── monitor.py
│   ├── network_scanner.py
│   ├── system_health.py
│   └── alert_engine.py
├── config/
│   └── settings.py
├── utils/
│   └── formatter.py
├── main.py
└── requirements.txt
---

## 🛠️ Tecnologias Utilizadas

| Biblioteca | Uso |
|---|---|
| `psutil` | Coleta de métricas de CPU, RAM, disco e rede |
| `asyncio` | Monitoramento assíncrono de múltiplos componentes |
| `rich` | Interface de terminal com tabelas e cores |
| `plyer` | Notificações desktop multiplataforma |
| `loguru` | Sistema de log estruturado |

---

## 🚀 Instalação

```bash
git clone https://github.com/lisboadati123/sentinel.git
cd sentinel
python -m venv .venv
source .venv/bin/activate  # Linux
.venv\Scripts\activate     # Windows
pip install -r requirements.txt
▶️ Uso
python main.py              # Monitoramento completo
python main.py --mode network   # Apenas rede
python main.py --mode system    # Apenas sistema
