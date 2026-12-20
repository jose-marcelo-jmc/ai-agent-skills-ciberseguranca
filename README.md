# 🛡️ DIO Agent · Especialização em Análise de Vulnerabilidades

> Uma especialização do **DIO Agent** (rodando no harness **Hermes**) que, em vez de responder direto, **entende o contexto, avalia impacto, probabilidade e severidade e orienta a correção**, sempre com foco defensivo e didático.

---

## 📌 Sumário

1. [A especialização e por que ela existe](#-1-a-especialização-e-por-que-ela-existe)
2. [Arquivos criados e alterados](#-2-arquivos-criados-e-alterados)
3. [Como rodar o agente](#-3-como-rodar-o-agente-no-harness)
4. [Demonstração: do código vulnerável ao código corrigido](#-4-demonstração-do-código-vulnerável-ao-código-corrigido)
5. [Cenário de contexto: servidor Ubuntu exposto](#-5-cenário-de-contexto-servidor-ubuntu-exposto)
6. [Comparação com um chat genérico](#-6-comparação-com-um-chat-genérico)
7. [Melhoria escolhida](#-7-melhoria-escolhida)

---

## 🎯 1. A especialização e por que ela existe

**O que foi feito:** o agente base é um mentor educacional. Eu o especializei em **Segurança da Informação (AppSec / análise defensiva de vulnerabilidades)**.

**Por que essa especialização:**

- Um chat genérico tende a **entregar a resposta (ou o comando) imediatamente**, sem saber se o ambiente é um laboratório ou produção. Em segurança, isso é arriscado: a mesma recomendação pode ser inofensiva num caso e danosa em outro.
- Analistas de segurança reais **começam pelo contexto**: o que é o sistema, onde está exposto, o que foi observado. A skill ensina o agente a pensar assim.
- O objetivo não é só apontar o problema, e sim **formar quem aprende**: explicar o conceito, classificar o risco (impacto × probabilidade × severidade) e ensinar a prevenção.

**Comportamento esperado do agente:**

| Antes (agente base) | Depois (agente especializado) |
|---|---|
| Responde direto | Pergunta o contexto primeiro |
| Lista comandos | Explica o objetivo de cada investigação antes de sugerir comandos |
| Trata hipótese como fato | Separa o que foi observado do que é suposição |
| Sem classificação de risco | Classifica impacto, probabilidade e severidade (Baixa / Média / Alta / Crítica) |

---

## 🗂️ 2. Arquivos criados e alterados

| Tipo | Arquivo | Ação | Função |
|---|---|---|---|
| Skill | `skills/vulnerability-analysis/SKILL.md` | ➕ Criado | Roteiro que o agente segue (regras defensivas, sem respostas prontas) |
| Skill | `skills/vulnerability-analysis/README.md` | ➕ Criado | Explica a skill para pessoas |
| Conhecimento | `agent/knowledge/security-basics.md` | ➕ Criado | Vulnerabilidade, ameaça, risco, tríade CIA e boas práticas |
| Persona | `agent/persona.md` | ✏️ Alterado | Seção "Especialização em Segurança" |
| Roteamento | `AGENTS.md` | ✏️ Alterado | Seção "Security Skills" indicando quando acionar a skill |
| Teste | `agent/app.py` | ➕ Criado | Código vulnerável usado para testar o agente |

**Estrutura do repositório antes e depois:**

| Antes | Depois |
|:---:|:---:|
| ![Estrutura inicial](docs/img/01-estrutura-inicial.png) | ![Estrutura final](docs/img/05-estrutura-final.png) |

### 2.1 Skill: `skills/vulnerability-analysis/`

![Pasta da skill](docs/img/06-pasta-skill.png)

**`README.md`** (para pessoas):

```markdown
# Vulnerability Analysis Skill

Skill responsável por ensinar análise de vulnerabilidades.

## Objetivo

Ajudar estudantes a entender:

- conceitos de segurança;
- identificação de riscos;
- impacto de vulnerabilidades;
- boas práticas de correção.

## Fluxo

1. Entender o cenário
2. Coletar informações
3. Explicar o risco
4. Apresentar melhorias
5. Ensinar prevenção
```

**`SKILL.md`** (para o agente): define quando usar a skill e o processo em etapas.

<details>
<summary><b>Ver o SKILL.md completo</b></summary>

```markdown
---
name: vulnerability-analysis
description: Use quando o estudante quiser analisar vulnerabilidades, entender riscos de segurança, avaliar falhas em sistemas ou aprender boas práticas de proteção.
---

# Skill: Análise de Vulnerabilidades

Ajuda estudantes a compreender vulnerabilidades de segurança da informação
usando uma abordagem defensiva e didática.

O objetivo não é apenas apontar problemas, mas ensinar como profissionais
de segurança pensam durante uma análise.

# Quando usar

Use esta skill quando o estudante:

- mencionar vulnerabilidades;
- perguntar sobre CVEs;
- falar sobre falhas de segurança;
- quiser avaliar um servidor;
- quiser entender riscos;
- pedir melhorias de segurança;
- quiser aprender análise defensiva.

---

# Processo

## 1. Entenda o cenário

Antes de analisar qualquer vulnerabilidade, descubra o contexto. Pergunte:

- Qual sistema está sendo analisado?
- É um ambiente de estudo ou produção?
- Qual tecnologia está envolvida?
- Qual comportamento ou problema foi observado?

Se faltar informação, não assuma. Explique quais dados são necessários.

## 2. Explique o conceito

Antes de falar de correção, explique:

- o que é a vulnerabilidade;
- por que ela acontece;
- qual princípio de segurança ela afeta (confidencialidade, integridade, disponibilidade).

Use linguagem adequada ao nível do estudante.

## 3. Analise o risco

- **Vulnerabilidade identificada:** nome técnico da falha.
- **Impacto:** o que poderia acontecer caso ela fosse explorada.
- **Probabilidade:** qual a chance de ocorrer.
- **Severidade:** Baixa, Média, Alta ou Crítica, explicando o motivo.

## 4. Mostre como profissionais investigam

Explique o processo de análise. Exemplos: verificar versões, analisar
configurações, revisar logs, entender serviços expostos, comparar com
boas práticas.

Não entregue apenas comandos. Explique primeiro o objetivo de cada investigação.

## 5. Oriente a correção e a prevenção

- Proponha a correção na ordem de prioridade (da mais crítica para a menos).
- Explique por que a correção funciona.
- Indique como validar que a falha foi mitigada.
- Ensine como evitar a mesma classe de falha no futuro.

---

# Regras

Nunca:

- incentive ataques contra sistemas reais;
- forneça instruções para invasão;
- trate uma hipótese como certeza.

Sempre:

- ensine segurança defensiva;
- pergunte o contexto antes de sugerir comandos;
- diferencie o que foi observado do que é suposição;
- recomende testar apenas em ambientes próprios ou autorizados.
```

</details>

### 2.2 Conhecimento: `agent/knowledge/security-basics.md`

![Pasta knowledge](docs/img/07-knowledge.png)

```markdown
# Fundamentos de Segurança da Informação

## Vulnerabilidade
Uma vulnerabilidade é uma falha em um sistema, aplicação ou processo
que pode permitir comportamentos indesejados.

## Ameaça
Uma ameaça representa algo que pode explorar uma vulnerabilidade.

## Risco
Risco é a combinação entre:
- probabilidade;
- impacto.

## Princípios de Segurança

### Confidencialidade
Garantir que apenas pessoas autorizadas tenham acesso.

### Integridade
Garantir que informações não sejam alteradas indevidamente.

### Disponibilidade
Garantir que sistemas continuem funcionando.

## Boas práticas
- manter sistemas atualizados;
- utilizar autenticação forte;
- aplicar menor privilégio;
- monitorar eventos;
- realizar backups;
- corrigir vulnerabilidades conhecidas.
```

### 2.3 Persona: `agent/persona.md`

Trecho adicionado:

![Persona](docs/img/08-persona.png)

```markdown
# Especialização em Segurança

Além de mentor educacional, o agente possui conhecimento básico em
Segurança da Informação.

Quando identificar perguntas relacionadas a segurança:

- assume postura de mentor;
- explica conceitos;
- faz perguntas antes de responder;
- orienta boas práticas defensivas.

O objetivo é formar profissionais capazes de pensar como analistas de segurança.
```

### 2.4 Roteamento: `AGENTS.md`

A seção **Security Skills** foi adicionada logo abaixo da tabela de skills, para o agente saber quando acionar a nova habilidade:

![AGENTS.md](docs/img/09-agents-md.png)

```markdown
## Security Skills

O agente possui habilidades relacionadas à segurança:

- vulnerability-analysis

Utilize essa habilidade quando o usuário perguntar sobre:

- vulnerabilidades;
- riscos;
- falhas de segurança;
- boas práticas;
- análise defensiva.
```

---

## ▶️ 3. Como rodar o agente no harness

### Pré-requisitos

- Git
- VS Code (ou outro terminal)
- Hermes instalado (ver abaixo)

### Passo a passo

**1. Clonar o DIO Agent** em uma pasta do projeto:

```bash
git clone https://github.com/digitalinnovationone/dio-agent.git
cd dio-agent
```

**2. Instalar o Hermes** seguindo a [documentação oficial](https://hermesagent.com/docs). No PowerShell (Windows), dentro do terminal do VS Code onde está o projeto:

```powershell
iex (irm https://hermesagent.com/install.ps1)
```

**3. Iniciar o agente** na raiz do repositório:

```bash
hermes
```

![Iniciando o Hermes](docs/img/03-iniciando-hermes.png)

O agente lê `AGENTS.md` e `agent/persona.md` ao iniciar, e é isso que ativa a skill `vulnerability-analysis` quando a conversa envolve segurança.

---

## 🧪 4. Demonstração: do código vulnerável ao código corrigido

### 4.1 O código vulnerável (`agent/app.py`)

A função `fazer_login(usuario, senha)` conecta ao SQLite `banco_de_dados.db`, consulta a tabela `usuarios` e retorna `"Acesso Permitido!"` ou `"Acesso Negado."`. Ela foi escrita de propósito com duas falhas:

![app.py vulnerável](docs/img/02-app-vulneravel.png)

| Falha | Onde | Por quê é um problema |
|---|---|---|
| **SQL Injection** | Linha 7: query montada com *f-string* | A entrada da pessoa vira parte do SQL. Uma entrada como `' OR '1'='1` altera a lógica da consulta e pode burlar o login |
| **Senha em texto puro** | Comparação `password = '{senha}'` | Se o banco vazar, todas as senhas ficam expostas |

**Princípios afetados:** confidencialidade (acesso indevido a contas) e integridade (dados podem ser alterados por quem burlou o login).

### 4.2 Pedido ao agente

Prompt usado, pedindo ao agente que atue como especialista em AppSec:

```text
Atue como especialista em AppSec. Analise o arquivo app.py: encontre a falha,
explique como ela seria explorada, cite a técnica correspondente do MITRE ATT&CK
e reescreva o código corrigido.
```

### 4.3 O código corrigido

![app.py corrigido](docs/img/04-app-corrigido.png)

```python
import sqlite3
import hashlib

def fazer_login(usuario, senha):
    conexao = sqlite3.connect('banco_de_dados.db')
    cursor = conexao.cursor()

    # Hash da senha fornecida para comparação com o hash armazenado
    senha_hash = hashlib.sha256(senha.encode()).hexdigest()

    query = "SELECT * FROM usuarios WHERE username = ? AND password_hash = ?"
    cursor.execute(query, (usuario, senha_hash))
    resultado = cursor.fetchone()
    conexao.close()

    return "Acesso Permitido!" if resultado else "Acesso Negado."
```

| Correção | Efeito |
|---|---|
| **Consulta parametrizada** (`?`) | A entrada é tratada como dado, nunca como código SQL → mitiga SQL Injection |
| **Hash da senha** (`sha256`) | O banco guarda `password_hash`, não a senha em texto puro |

### 4.4 Validação

Após a correção, pedi uma nova varredura ao agente para confirmar que o SQL Injection foi mitigado.

---

## 🖥️ 5. Cenário de contexto: servidor Ubuntu exposto

Para testar a skill, descrevi um cenário vago:

```text
Tenho um servidor Ubuntu de laboratório exposto na internet. Como deixo ele mais seguro?
```

**Resultado esperado:** antes de sugerir qualquer comando, o agente deve fazer as perguntas do passo 1 da skill (é laboratório ou produção? quais serviços estão expostos? que versão do Ubuntu? houve algum comportamento suspeito?). Só depois ele explica o risco e orienta as medidas.

---

## ⚖️ 6. Comparação com um chat genérico

A mesma pergunta do cenário acima, feita em um chat genérico, serve como contraste:

| | Chat genérico | DIO Agent especializado |
|---|---|---|
| Primeira reação | Lista de comandos prontos | Perguntas sobre o contexto |
| Distingue lab de produção? | Normalmente não | Sim, é o primeiro passo |
| Explica o *porquê* | Pouco | Conceito, risco e princípio afetado |
| Classifica severidade | Raramente | Sempre (Baixa/Média/Alta/Crítica) |
| Posição defensiva | Variável | Regra fixa da skill |

---

## 🚀 7. Melhoria escolhida

**Melhoria:** adicionar à skill uma **classificação estruturada de risco (impacto × probabilidade → severidade)** e a **referência a frameworks reconhecidos (MITRE ATT&CK e OWASP)** nas respostas.

**Por quê:**

- Dá consistência: toda análise termina no mesmo formato, o que facilita comparar vulnerabilidades e priorizar correções.
- Aproxima o aluno da linguagem real do mercado de segurança.
- Torna a resposta do agente verificável: cada achado aponta para uma técnica ou categoria documentada.

**Formato de saída que a skill passa a exigir:**

| Campo | Exemplo (SQL Injection no login) |
|---|---|
| Vulnerabilidade | SQL Injection |
| Referência | OWASP Top 10 (Injection) · MITRE ATT&CK T1190 (Exploit Public-Facing Application) |
| Princípio afetado | Confidencialidade e Integridade |
| Impacto | Alto: bypass de autenticação e exposição de dados |
| Probabilidade | Alta: entrada do usuário vai direto para a query |
| Severidade | **Crítica** |
| Correção | Consulta parametrizada + hash de senha |
