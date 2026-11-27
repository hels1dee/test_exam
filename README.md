# Мастерская «Лиственница» — демоэкзамен, вариант 12

Учебный проект: PostgreSQL `training_wood_12`, Streamlit-приложение, FastAPI + тесты.

## Быстрый старт

```bash
git clone <your-repo-url> larch-workshop
cd larch-workshop
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

# 1. Создать БД и загрузить JSON (положите data/*.json в ./data)
createdb training_wood_12
psql -d training_wood_12 -f task_2_db/schema.sql
python task_2_db/import.py

# 2. Запрос стоимости
psql -d training_wood_12 -f task_3_query/cost_query.sql

# 3. Streamlit
streamlit run task_4_app/app.py

# 4. API + тесты
uvicorn task_5_api.main:app --port 8000
pytest task_5_api/test_api.py -v
