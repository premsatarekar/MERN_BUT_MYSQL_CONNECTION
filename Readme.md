To start a MySQL server on your MacBook (macOS), you can use Terminal. Assuming you have installed MySQL using Homebrew, follow these commands.

## **1. Check whether MySQL is installed**

```
mysql --version
```

If installed, you'll see something like:

```
mysql  Ver 8.0.xx for macos
```

If you get `command not found`, install it using Homebrew.

## **2. Install MySQL (if not installed)**

```
brew update
brew install mysql
```

Check installation:

```
mysql --version
```

## **3. Start MySQL server**

```
brew services start mysql
```

This starts MySQL in the background and automatically starts it when you log in.

Alternatively, start it only for the current session:

```
mysql.server start
```

## **4. Check MySQL server status**

```
brew services list
```

You should see MySQL with status `started`.

## **5. Connect to MySQL**

```
mysql -u root
```

If your root account has a password:

```
mysql -u root -p
```

Enter your password when prompted.

## **6. Run basic SQL commands**

Once connected, try:

```
SHOW DATABASES;

CREATE DATABASE interview_prep;

USE interview_prep;

CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(100)
);

SHOW TABLES;
```

Exit MySQL:

```
EXIT;
```

## **7. Important MySQL Terminal commands**

| Command                       | Purpose             |
| ----------------------------- | ------------------- |
| `brew services start mysql`   | Start server        |
| `brew services stop mysql`    | Stop server         |
| `brew services restart mysql` | Restart server      |
| `brew services list`          | Check status        |
| `mysql -u root`               | Login               |
| `mysql -u root -p`            | Login with password |
| `mysql --version`             | Check version       |
| `mysql.server status`         | Check server status |

## **8. Complete workflow to remember**

**Step 1 — Start MySQL**

`brew services start mysql`

**Step 2 — Login**

`mysql -u root -p`

**Step 3 — Select database**

`USE database_name;`

**Step 4 — Execute SQL queries**

`CREATE`, `INSERT`, `SELECT`, `UPDATE`, `DELETE`

**Step 5 — Exit**

`EXIT;`

**One question:** How did you install MySQL on your Mac?

- Homebrew (`brew install mysql`)
- MySQL official website (.dmg installer)
- Not installed yet

Tell me this because the start commands can differ depending on the installation method.