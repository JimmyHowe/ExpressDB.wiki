### Configuring DB

To set up the connection to the DB.

```php
DB.connectWith(new MySQLAdapter("table_name", "root", "password"));
```

Using Default Password (Blank)

```php
DB.connectWith(new MySQLAdapter("table_name", "root"));
```

Using Default User ('root') and Password (Blank)

```php
DB.connectWith(new MySQLAdapter("table_name"));
```