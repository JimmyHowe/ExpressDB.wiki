#### Query Builder

```php
DB.query("users") // Returns Query Builder
```

##### Getting Records

```php
DB.query("users").get() // SELECT * FROM table
```

```php
DB.query("users").first() // SELECT * FROM table LIMIT 1
```

##### Where

```php
DB.query("users").where("id", 1).first() // SELECT * FROM table WHERE id = '1'
DB.query("users").where("age", ">", 21).get() // SELECT * FROM table WHERE age > '21'
DB.query("users").whereNot("id", 1).get() // SELECT * FROM table WHERE id != '1'
```

##### Order By

```php
DB.query("users").orderBy("age").first() // SELECT * FROM table ORDER BY age ASC
DB.query("users").orderByDesc("age").first() // SELECT * FROM table ORDER BY age DESC
```