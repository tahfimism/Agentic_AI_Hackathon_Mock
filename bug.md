# Bug Report

## 1. JWT Expiration Bug
- **File:** `app/auth.py`
- **Location:** `create_access_token` function, line 31.
- **Issue:** The expiration time for the JWT is calculated by subtracting `ACCESS_TOKEN_EXPIRE_MINUTES` from the current time instead of adding it. This results in tokens that are already expired the moment they are created.
- **Fix:** Change `- timedelta(...)` to `+ timedelta(...)`.

## 2. Insecure Todo Listing
- **File:** `app/main.py`
- **Location:** `list_todos` function, line 75.
- **Issue:** The endpoint returns all todos in the database using `db.query(models.Todo).all()`, regardless of who the owner is. This violates the requirement that "Users only see their own todos."
- **Fix:** Filter the query by `owner_id`: `db.query(models.Todo).filter(models.Todo.owner_id == current_user.id).all()`.

## 3. Broken Partial Update
- **File:** `app/main.py`
- **Location:** `update_todo` function, line 97.
- **Issue:** `todo_in.model_dump()` is used without `exclude_unset=True`. This causes the update to include all fields defined in the schema, including those not provided in the request (which default to `None`). As a result, any field not explicitly sent in the PUT request is overwritten with `None` in the database.
- **Fix:** Use `todo_in.model_dump(exclude_unset=True)` to only update fields that were actually provided in the request.

## 4. Database Directory Missing
- **File:** `app/database.py`
- **Location:** Line 5.
- **Issue:** The default `DATABASE_URL` is `sqlite:///./data/todo.db`. If the `data/` directory does not exist in the current working directory, SQLAlchemy will fail to create the database file and the application will crash on startup or first request.
- **Fix:** Either ensure the directory exists or change the default path to `sqlite:///./todo.db`.
