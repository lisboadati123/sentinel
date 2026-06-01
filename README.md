# 🛡️ SENTINEL

> **Sistema de monitoramento de rede e alertas de saúde do sistema para ambientes corporativos e domésticos com suporte a diagnósticos automatizados por IA.**

![Python](https://shields.io)
![Status](https://shields.io)
![License](https://shields.io)
![Platform](https://shields.io)

---

## 📌 Sobre o Projeto

O **SENTINEL** nasceu de uma necessidade real: durante atendimentos técnicos, percebi que muitos problemas em computadores e redes corporativas só eram descobertos **depois** que causavam prejuízo — lentidão severa, queda de conexão, falha de hardware iminente.

O SENTINEL resolve isso com **monitoramento contínuo e alertas proativos**, permitindo que o técnico ou o próprio cliente saiba de um problema antes que ele se torne crítico.

Já está em uso em **clientes corporativos atendidos de forma autônoma** em Porto Alegre, RS.

---

## 🤖 Diferencial Tecnológico: Desenvolvimento Assistido por IA

O ecossistema implementa conceitos avançados de **Engenharia de Prompt estruturada** para simplificar a atuação e o diagnóstico do suporte técnico de infraestrutura:

- **Engenharia de Prompt Ativa:** Gerador automatizado de prompts de sistema com tags XML limpas, consolidando logs críticos de hardware, falhas físicas e telemetria de rede.
- **Integração com LLMs (Claude/ChatGPT):** Envio dos pacotes de erros estruturados via API para análise imediata dos modelos de linguagem. O sistema retorna um diagnóstico detalhado e as tratativas de correção para o operador humano.
- **Predição de Falhas:** Algoritmo integrado baseado em regressão linear simples para previsão e mapeamento de anomalias com base na curva histórica de uso.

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
- **CPU** — uso em tempo real, por núcleo e temperatura.
- **Memória RAM** — uso total, disponível e percentual.
- **Disco** — espaço usado, disponível e velocidade de leitura/escrita.
- **Processos** — lista dos processos com maior consumo de recursos.

### 🌐 Monitoramento de Rede
- **Dispositivos conectados** — mapeamento automático de IPs e MACs na rede local.
- **Detecção de novos dispositivos** — alerta quando um device desconhecido entra na rede.
- **Detecção de dispositivos offline** — alerta quando um device cadastrado sai da rede.
- **Uso de banda** — upload e download em tempo real.

### 🔔 Sistema de Alertas
- Alertas configuráveis por threshold (ex: CPU > 90% por mais de 30s).
- Notificações visuais integradas ao sistema operacional (Windows/Linux).
- Log estruturado de todos os eventos com timestamp para auditoria.
- Histórico local de alertas para análise preditiva posterior.

---

## 🏗️ Arquitetura do Projeto

```text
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
```

---

## 🛠️ Tecnologias Utilizadas


| Biblioteca / SDK | Finalidade no Projeto |
|---|---|
| `psutil` | Coleta profunda de métricas de CPU, RAM, disco e adaptadores de rede. |
| `asyncio` | Orquestração e monitoramento assíncrono de múltiplos componentes em paralelo. |
| `rich` | Renderização de tabelas dinâmicas, logs estruturados e cores no terminal. |
| `plyer` | Disparos de notificações desktop multiplataforma de forma nativa. |
| `loguru` | Geração de logs estruturados e persistência de dados. |
| `Anthropic API / OpenAI` | Consumo de modelos de linguagem para diagnósticos inteligentes de incidentes. |

---

## 🚀 Instalação

```bash
git clone https://github.com
cd sentinel
python -m venv .venv
source .venv/bin/activate  # Linux
.venv\Scripts\activate     # Windows
pip install -r requirements.txt
```

## ▶️ Uso

```bash
python main.py              # Monitoramento completo de sistema e ativos
python main.py --mode network   # Inicialização focada apenas em redes
python main.py --mode system    # Inicialização focada apenas em telemetria do sistema
```

---
*Projeto desenvolvido por [Victor Lisbôa de Siqueira](https://github.com).*

