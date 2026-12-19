# DIO Agent — Mentor de Cibersegurança e AppSec

Customização do **DIO Agent** executada no **Hermes Agent**, projetada para atuar como um mentor especializado em Segurança da Informação, Cibersegurança e AppSec (Segurança de Aplicações).

O agente guia estudantes na identificação de falhas, compreensão de riscos (com base em frameworks como OWASP Top 10 e MITRE ATT&CK) e aplicação de boas práticas de desenvolvimento seguro (*Secure Coding*), sempre com foco defensivo e educacional.

---

## 📂 Estrutura do Projeto

As customizações foram organizadas dentro da estrutura do agente para separar identidade, habilidades práticas, base de conhecimento e evidências de teste:

```text
dio-agent-main/
├── README.md                                  # Documentação geral do projeto
├── images/                                    # Capturas de tela dos testes no terminal
│   ├── teste-hermes-1.png
│   └── teste-hermes-2.png
└── agent/
    ├── persona.md                             # Identidade, tom de voz e especialização em AppSec
    ├── app.py                                 # Código de exemplo usado para testes de análise de vulnerabilidades
    ├── knowledge/
    │   └── security-basics.md                 # Base de conhecimento (Tríade CIA, OWASP Top 10, Secure Coding)
    └── skills/
        └── vulnerability-analysis/
            └── SKILL.MD                       # Fluxo estruturado de análise e correção de falhas
```

---

## 🧠 Componentes Customizados

### 1. Identidade e Especialização (`agent/persona.md`)
Define o comportamento do mentor: honesto, gentil, direto e focado no aprendizado ativo (sem entregar respostas prontas sem explicação). 
* **Especialização em Segurança de TI e AppSec:** Orienta o agente a analisar códigos sob a ótica de defesa (*Blue Team*), relacionar falhas ao OWASP Top 10 e MITRE ATT&CK, e manter estrita ética defensiva (sem gerar *exploits* ou *payloads* maliciosos funcionais).

### 2. Habilidade de Análise (`agent/skills/vulnerability-analysis/SKILL.MD`)
Define a skill **`vulnerability-analysis`**, acionada sempre que o estudante solicita análise de código, revisão de riscos ou boas práticas defensivas. O atendimento segue um fluxo didático em 5 etapas:
1. **Entender o cenário**
2. **Coletar informações**
3. **Explicar o risco**
4. **Apresentar melhorias**
5. **Ensinar prevenção**

### 3. Base de Conhecimento (`agent/knowledge/security-basics.md`)
Fornece os fundamentos teóricos que embasam as respostas técnicas do mentor:
* **Tríade CIA:** Confidencialidade, Integridade e Disponibilidade.
* **Conceitos de Risco:** Ativo, Vulnerabilidade, Ameaça, Exploit e Mitigação.
* **OWASP Top 10:** Injeção (SQLi/Command Injection), Quebra de Controle de Acesso, Falhas Criptográficas e XSS.
* **Secure Coding:** Validação de entradas (*Zero Trust*), Menor Privilégio, Defesa em Profundidade e Gestão Segura de Segredos.

---

## 🧪 Exemplo Prático de Uso (`agent/app.py`)

Para validar o comportamento do agente, foi utilizado um cenário prático de autenticação em Python (`agent/app.py`) originalmente vulnerável a **SQL Injection** (concatenação direta de strings na consulta SQL) e armazenamento inseguro de senhas.

### Exemplo de Prompt Utilizado
```text
Atue como um Especialista em AppSec. Leia o arquivo agent/app.py nesta pasta. Identifique se existe alguma vulnerabilidade crítica, explique como um atacante poderia explorá-la, cite a técnica correspondente no MITRE ATT&CK e reescreva o código corrigindo a falha de forma segura.
```

### Resultado Esperado do Agente
* **Diagnóstico:** Identificação de SQL Injection (OWASP A03:2021) e falha criptográfica (OWASP A02:2021).
* **Mapeamento:** Correlação com a técnica *Exploit Public-Facing Application* (`T1190`) do MITRE ATT&CK.
* **Correção:** Refatoração utilizando **Queries Parametrizadas** (`?`) e **Hash criptográfico** para proteção das credenciais.

### 📸 Evidências de Execução no Terminal

![Análise de vulnerabilidade pelo Hermes](images/teste-hermes-1.png)

![Correção sugerida pelo Hermes](images/teste-hermes-2.png)

---

## 🚀 Como Executar Localmente

1. **Instale o Hermes Agent** no seu ambiente (via terminal):
   ```powershell
   # Windows (PowerShell)
   iex (irm https://nousresearch.com)
   ```
2. **Configure o modelo de IA** e a chave de API:
   ```bash
   hermes model
   ```
3. **Inicie o agente** na pasta do projeto:
   ```bash
   hermes
   ```
<img width="1903" height="999" alt="Hermes Injection" src="https://github.com/user-attachments/assets/89ad0fee-19aa-490c-9aec-db9ccfb83177" />
<img width="1887" height="1010" alt="Hermes Injection I" src="https://github.com/user-attachments/assets/3f07e4da-3cca-40bf-88c9-d46498d5c0e1" />
