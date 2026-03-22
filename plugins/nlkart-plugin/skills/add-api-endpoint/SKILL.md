---
name: add-api-endpoint
description: Scaffold a new Flask-RESTX API endpoint with model, route, auth, and Swagger docs
argument-hint: <endpoint-name>
user-invocable: true
allowed-tools: Read, Write, Edit, Bash, Glob, Grep
---

# Add API Endpoint (from nlkart-plugin)

Create a new API endpoint called `$ARGUMENTS` following nlkart-api conventions.

## Steps

1. **Ask** for endpoint name (if not provided), which roles can access it, and what CRUD operations are needed.

2. **Create Model** — `app/models/$0.py`
   - SQLAlchemy declarative model with INT IDENTITY(1,1) primary key
   - `to_dict()` method returning camelCase keys

3. **Create Route** — `app/routes/$0.py`
   - Flask-RESTX Namespace with Swagger models
   - `@role_required('RoleName')` decorator on protected routes
   - Return plain dicts — NEVER use `jsonify()`

4. **Register Namespace** in `app/__init__.py`

5. **Create Tests** — `tests/test_$0.py` using MockSession pattern

6. **Verify** — Run `python -m pytest tests/test_$0.py -v`
