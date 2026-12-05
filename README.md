# Sistema de Gestão e Geração de Grade Horária Acadêmica

Aplicação web para alocação e otimização de horários e salas de cursos universitários, baseada no currículo de Engenharia da Computação da Universidade de Pernambuco (UPE).

## Sumário

- [Visão geral](#visão-geral)
- [Funcionalidades](#funcionalidades)
- [Tecnologias](#tecnologias)
- [Estrutura do projeto](#estrutura-do-projeto)
- [Pré-requisitos](#pré-requisitos)
- [Instalação e execução](#instalação-e-execução)
- [Configuração](#configuração)
- [Testes e validação](#testes-e-validação)
- [Licença](#licença)

## Visão geral

O agendamento manual de turmas costuma gerar:

- conflitos de horário entre professores;
- alocação simultânea da mesma sala;
- estouro da carga diária;
- choque entre disciplinas do mesmo período.

O sistema resolve esses problemas com **Teoria dos Grafos**: as turmas são modeladas como vértices e as restrições operacionais como arestas. Um algoritmo de coloração de grafos com **busca em largura (BFS)** distribui os horários automaticamente.

## Funcionalidades

- Geração automática da grade horária
- Cadastro de turmas, disciplinas, professores, salas e horários
- Perfis curriculares aplicáveis às turmas
- Restrições e preferências de professores e bloqueio de horários
- Edição manual da grade com arrastar e soltar
- Exportação da grade em PDF e CSV

## Tecnologias

| Camada | Tecnologia |
|---|---|
| Linguagem | Python 3.11+ |
| Framework web | Flask (templates Jinja2) |
| Banco de dados | SQLite3 |
| Front-end | HTML5, CSS3 (variáveis e Grid responsivo) e JavaScript puro |
| Relatórios | ReportLab (exportação em PDF) |

## Estrutura do projeto

```text
.
├── src/
│   ├── app.py                # Aplicação Flask e rotas
│   ├── repositorio.py        # Acesso aos dados
│   ├── setup_db.py           # Criação e carga inicial do banco
│   ├── verificar_regras.py   # Verificação das restrições da grade
│   ├── database/             # Conexão e carga de dados (SQL)
│   ├── models/               # Modelos de grafo e turma
│   ├── services/             # Construção do grafo, algoritmo e geração
│   ├── static/               # CSS e JavaScript
│   └── templates/            # Páginas HTML
├── tests/                    # Testes automatizados
└── requirements.txt
```

## Pré-requisitos

- [Git](https://git-scm.com/) 2.30 ou superior
- [Python](https://www.python.org/) 3.11 ou superior
- pip (incluso no Python)
- venv (recomendado)

## Instalação e execução

### 1. Clonar o repositório

```bash
git clone https://github.com/Marllon-Kauan/Projeto-Teoria-dos-Grafos.git
cd Projeto-Teoria-dos-Grafos
```

### 2. Criar e ativar o ambiente virtual

Linux ou macOS:

```bash
python3 -m venv venv
source venv/bin/activate
```

Windows (PowerShell):

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

### 3. Instalar as dependências

```bash
pip install -r requirements.txt
```

### 4. Criar e popular o banco de dados

O script cria o banco SQLite (`banco_projeto.db`) e carrega os dados iniciais de salas, professores, períodos e disciplinas.

```bash
cd src
python setup_db.py
```

### 5. Iniciar o servidor

Ainda dentro da pasta `src`:

```bash
python app.py
```

Acesse <http://127.0.0.1:5000> no navegador.

## Configuração

A aplicação não lê arquivo `.env`. As configurações ficam no código:

| Configuração | Onde fica | Observação |
|---|---|---|
| `SECRET_KEY` | `src/app.py` | Trocar antes de colocar em produção |
| `DB_PATH` | `src/repositorio.py` | Caminho do banco (`src/banco_projeto.db`) |
| `SEMESTRE_ID` | `src/repositorio.py` | Semestre ativo, usado também por `verificar_regras.py` |

## Testes e validação

### Testes automatizados (pytest)

Na raiz do projeto, com o ambiente virtual ativo e o banco já criado (passo 4):

```bash
pip install pytest
python -m pytest -q
```

Os testes de `tests/test_qa_grade.py` usam um banco temporário e não alteram o `banco_projeto.db`.

### Verificação das regras da grade

Depois de gerar a grade, execute dentro da pasta `src`:

```bash
# Limite padrão de 2 aulas seguidas
python verificar_regras.py

# Limite personalizado (exemplo: 3 aulas seguidas)
python verificar_regras.py 3
```

O script verifica:

- conflitos de professores no mesmo horário;
- conflitos de turmas do mesmo período no mesmo horário;
- alocação dupla da mesma sala;
- restrições dos professores e horários bloqueados de cada período (eletivas não sofrem bloqueio);
- limites de aulas seguidas e de aulas por dia de cada professor;
- cumprimento exato da carga horária semanal.

## Licença

Distribuído sob a licença MIT.

```text
MIT License

Copyright (c) 2026 Sistema de Grade Horária

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
