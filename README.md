<picture>
  <source media="(max-width: 600px)" srcset="docs/images/abertura-celular.svg">
  <img src="docs/images/abertura.svg" width="100%" alt="Uma fênix de asas abertas formada por 21 penas, uma por tabela do banco, com 173 pontos, um por coluna.">
</picture>

# Projeto Phoenix 3.0

**[Ver a página do projeto](https://thiago-code-lab.github.io/projeto-phoenix/)**

Aplicacao desktop local-first para gestao pessoal completa, baseada em PyQt6 + SQLAlchemy + SQLite.

Status atual: baseline Phoenix 3.0 inicializada (Bloco 0), com foco em estabilidade e compatibilidade retroativa.

## Features principais

- Dashboard consolidado com indicadores dos modulos
- Metas com milestones, progresso e filtros
- Habitos com check diario, streak e heatmap
- Financas com resumo, transacoes, categorias e exportacao
- Biblioteca com cards, progresso de leitura e estatisticas
- Saude com registro diario, treinos e series historicas
- Diario com edicao rica, tags e autosave
- Projetos com modo Kanban e modo lista
- Foco (Pomodoro) com historico e som de conclusao
- Notes, Reviews e Settings integrados ao mesmo banco local

## Estrutura

Estrutura principal atual do projeto Phoenix 3.0.

```text
projeto-phoenix/
├── main.py
├── README.md
├── requirements.txt
└── phoenix/
	├── main.py
	├── core/
	├── modules/
	├── ui/
	├── utils/
	├── tests/
	└── assets/
```

## Como usar

### 1. Preparar ambiente (Windows PowerShell)

```powershell
cd d:\Códigos\projeto-phoenix
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

### 2. Executar o Phoenix 3.0

Opcao A:

```powershell
python -m phoenix.main
```

Opcao B:

```powershell
python main.py
```

### 3. Testar o projeto

```powershell
$env:QT_QPA_PLATFORM='offscreen'
python -m pytest phoenix\tests -q
```

### 4. Atalhos uteis

- `Ctrl+1..9`: navegacao rapida entre modulos
- `Ctrl+/`: painel de atalhos
- `Ctrl+Z` / `Ctrl+Shift+Z`: undo/redo em telas com suporte

## Stack tecnica

- PyQt6
- SQLAlchemy + SQLite
- PyQtGraph + Matplotlib
- ReportLab
- Dynaconf
- pytest + pytest-qt

## Roadmap 3.0 (resumo)

- Bloco 0: baseline 3.0, versionamento e documentacao de direcao.
- Proximos blocos: arquitetura modular avancada, assistente local e sync opcional.

Detalhes em `docs/ROADMAP_3_0.md`.
