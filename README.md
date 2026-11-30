# Festejo financeiro — Paróquia Santo Antônio

Sistema web para o **festejo** da Paróquia Santo Antônio: caixa, despesas, rifa, leilão, patrocínios, relatórios e infográfico.

Há um roteiro de deploy em [`DEPLOY_RAILWAY.md`](DEPLOY_RAILWAY.md). O volume de dados no Railway deve ser preservado; a pasta `data/` está no `.gitignore` e **não deve ir no Git**.

## Stack

- Python / Flask (templates e `static/`)
- SQLite em volume (`data/`)
- Railway (`Procfile`, `railway.toml`)

## Como executar localmente

```bash
python -m venv .venv
# Windows: .venv\\Scripts\\activate
source .venv/bin/activate
pip install -r requirements.txt
```

No Windows também há `setup.bat` e `run.bat`.

Siga o `Procfile` / `DEPLOY_RAILWAY.md` para o comando de subida. Não rode `atualizar_bootstrap.bat` antes de um deploy de produção se isso gravar dados locais antigos no repositório.

## Módulos (templates)

- Dashboard e caixa (diário)
- Despesas e investimentos
- Rifa, leilão e patrocínios
- Relatório e infográfico

Não commite o banco, uploads ou arquivos de NF-e. Use o volume do ambiente de produção e variáveis de ambiente para qualquer segredo.
