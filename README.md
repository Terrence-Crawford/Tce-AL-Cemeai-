# Interface Django do Download de Dados

Portal de Transparência do TCE-AL - 'Download de Dados'

## Bootstrap identificado

A página original usa Bootstrap 3.3.6, com jQuery e atributos como `data-toggle`.

## Como executar

```bash
python -m venv .venv
.venv\\Scripts\\activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

Depois acesse `http://127.0.0.1:8000/`.

## Acesso de leitura ao banco do `scrap_dou`

O `interface_dou` continua usando o SQLite local como banco `default`,
e pode abrir uma segunda conexao somente leitura para a base do `scrap_dou`
com o alias Django `scrap_dou`.

No PowerShell, exporte as variaveis antes de subir o servidor:

```powershell
$env:SCRAP_DOU_DB_ENGINE="django.db.backends.postgresql"
$env:SCRAP_DOU_DB_NAME="DIARIO_AL_DB"
$env:SCRAP_DOU_DB_USER="readonly_user"
$env:SCRAP_DOU_DB_PASSWORD="sua_senha"
$env:SCRAP_DOU_DB_HOST="localhost"
$env:SCRAP_DOU_DB_PORT="5432"
```

Observacoes:
- O alias `scrap_dou` so e criado se `SCRAP_DOU_DB_NAME` estiver definido.
- A conexao usa `default_transaction_read_only=on` para evitar escrita acidental.
- No PostgreSQL, conceda apenas permissoes de leitura ao usuario informado.

Exemplo de consulta SQL usando o alias `scrap_dou`:

```python
from django.db import connections

with connections["scrap_dou"].cursor() as cursor:
	cursor.execute(
		"""
		SELECT id, edition_number, publication_date
		FROM diarios_diariooficial
		WHERE pdf_text ILIKE %s OR pdf_text ~* %s
		ORDER BY publication_date DESC
		LIMIT 100
		""",
		["%Tribunal de Contas do Estado de Alagoas%", r"\\mTCE\\M"],
	)
	rows = cursor.fetchall()
```
