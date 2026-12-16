# Database

Every implemented database gets three text files here:

- `name+sql.txt` - the SQL that creates it: tables, columns, indexes.
- `name+regras.txt` - the rules of that database: what may never happen to its data.
- `name+funcoes.txt` - the functions that read and write it, and who calls them.

Example for a database called `services`:

```text
services+sql.txt
services+regras.txt
services+funcoes.txt
```

Templates with the `_template` name show the shape of each file.
