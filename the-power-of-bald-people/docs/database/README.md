# Database

Every implemented database gets three text files here:

- `name+sql.txt` - the SQL that creates it: tables, columns,
  indexes.
- `name+regras.txt` - the rules of that database: what may
  never happen to its data.
- `name+funcoes.txt` - the functions that read and write it,
  and who calls them.

Example for a database called `services`:

```text
services+sql.txt
services+regras.txt
services+funcoes.txt
```

Status today: no database is implemented yet, so this folder
holds only the `_template` files showing the shape of each one.
The first trio appears together with the first real database.
