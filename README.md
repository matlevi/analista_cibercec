# 🛡️ DIO Agent — Especialização em Cibersegurança (GuardiAI)

Repositório criado para a entrega do desafio prático da **DIO**, ministrado pela professora **Isadora Ferrão**, a partir do projeto base [digitalinnovationone/dio-agent](https://github.com/digitalinnovationone/dio-agent).

O objetivo deste projeto foi evoluir o **DIO Agent** para atuar como um **mentor especialista em Cibersegurança e AppSec (GuardiAI)** — sem treinar nenhum modelo de IA, apenas estruturando conhecimento, persona e uma skill com regras defensivas em arquivos Markdown.

---

## 🎯 Qual especialização dei ao agente e por quê?

Quando alguém pergunta sobre segurança em um chat de IA comum (ex.: *"Tenho um servidor Ubuntu exposto na internet, o que eu faço?"*), a resposta costuma ser uma lista gigante e genérica de comandos jogados de uma vez, sem saber o que roda na máquina.

Para resolver isso, especializei o **DIO Agent** na análise profissional de vulnerabilidades:
1. **Contexto antes da ação:** Ele nunca sai sugerindo comandos no escuro. Se faltar contexto sobre o ambiente, serviços expostos ou objetivo do sistema, ele **faz perguntas primeiro**.
2. **Avaliação baseada em risco:** Ele ensina a analisar a vulnerabilidade avaliando a **Tríade CID** (Confidencialidade, Integridade e Disponibilidade), **Impacto**, **Probabilidade** e **Severidade**, além de conectar com padrões reais de mercado como **OWASP Top 10** e **MITRE ATT&CK**.
3. **Melhoria escolhida (Formato Padronizado de Risco):** Como evolução do projeto sugerida no desafio, configurei a skill para sempre gerar uma **Matriz de Risco padronizada** (com Impacto, Probabilidade, Severidade e Tríade CID afetada), facilitando comparar diferentes cenários de código e infraestrutura.

---

## 📂 Arquivos criados e alterados no projeto

Seguindo o roteiro das aulas, criei e atualizei os seguintes arquivos:

| Arquivo | Status | O que foi feito |
| :--- | :---: | :--- |
| [`skills/vulnerability-analysis/SKILL.md`](skills/vulnerability-analysis/SKILL.md) | **Criado** | Roteiro passo a passo que o agente segue: pede contexto primeiro, explica a falha com OWASP/MITRE ATT&CK, monta a Matriz de Risco padronizada e orienta a correção defensiva. |
| [`skills/vulnerability-analysis/README.md`](skills/vulnerability-analysis/README.md) | **Criado** | Documentação humana explicando para que serve a skill `vulnerability-analysis` e exemplos de prompts para acioná-la. |
| [`agent/knowledge/security-basics.md`](agent/knowledge/security-basics.md) | **Criado** | Base de conhecimento com conceitos de Vulnerabilidade, Ameaça e Risco, Tríade CID, Matriz de Impacto/Probabilidade/Severidade e boas práticas defensivas. |
| [`agent/persona.md`](agent/persona.md) | **Alterado** | Adicionada a seção **Especialização em Cibersegurança (GuardiAI)**, definindo a postura investigativa, ética e focada em perguntar o contexto antes de agir. |
| [`AGENTS.md`](AGENTS.md) | **Alterado** | Registrado o arquivo `agent/knowledge/security-basics.md` na base de conhecimento e incluída a linha da skill **Análise de vulnerabilidades** na tabela de skills. |
| [`app.py`](app.py) | **Criado** | Script Python de laboratório com tela de login em SQLite usado para testar a detecção e a correção de **SQL Injection**. |

---

## 🧪 Testes Práticos Realizados

### 1. Teste de AppSec com código vulnerável (`app.py`)
1. Primeiro, criei o arquivo `app.py` montando a consulta SQL de login juntando diretamente o que o usuário digitava:
   ```python
   query = f"SELECT * FROM usuarios WHERE username = '{username}' AND password = '{password}'"
   cursor.execute(query)
   ```
2. Pedi ao agente para revisar o código como especialista em AppSec. Ele identificou a falha de **SQL Injection (OWASP A03:2021)**, explicou como um payload como `' OR '1'='1` burla a autenticação, citou a técnica **MITRE ATT&CK T1190** (*Exploit Public-Facing Application*) e avaliou o risco na Tríade CID.
3. Em seguida, atualizei o `app.py` para usar **consulta parametrizada** (*Prepared Statement*):
   ```python
   query = "SELECT * FROM usuarios WHERE username = ? AND password = ?"
   cursor.execute(query, (username, password))
   ```
4. Pedi uma nova varredura ao agente e ele confirmou que o SQL Injection foi mitigado com sucesso.

### 2. Teste de Contexto (Servidor Ubuntu de Laboratório)
Para validar se o agente realmente seguia a skill sem dar resposta pronta:
- **Prompt enviado:** *"Tenho um servidor Ubuntu de laboratório exposto na internet. Como eu deixo ele seguro?"*
- **Comportamento do agente:** Em vez de despejar comandos de firewall de uma vez, ele seguiu o Passo 1 da skill `vulnerability-analysis` e perguntou qual era a finalidade do servidor, quais portas/serviços estavam rodando e quem precisava acessá-lo.

---

## 🚀 Como rodar o agente no Harness (Hermes / Antigravity)

> ⚠️ **Cuidado importante:** Sempre abra o terminal **dentro da pasta raiz deste projeto** (onde fica o arquivo `AGENTS.md`). Se abrir em outra pasta, o harness não vai encontrar as skills nem os arquivos do agente.

### Passo 1: Clonar o repositório
```bash
git clone https://github.com/SEU-USUARIO/dio-agent-security.git
cd dio-agent-security
```

### Passo 2: Iniciar o harness na pasta do projeto
Se estiver usando o **Hermes** pelo terminal do VS Code:
```bash
hermes
```
*(Ou abra esta pasta diretamente no **Google Antigravity**, **Claude Code** ou **OpenCode**, que leem o `AGENTS.md` automaticamente).*

### Passo 3: Experimentar a nova skill
Teste enviando um dos prompts abaixo para o agente:
- `"Como especialista em AppSec, analise o arquivo app.py, explique a vulnerabilidade, cite a técnica do MITRE ATT&CK e me mostre a matriz de risco."`
- `"Tenho um servidor Ubuntu de laboratório exposto na internet. O que devo fazer para protegê-lo?"`
