# Лабораторна робота №7
## Створення бази даних блогу в MongoDB

**Виконав:** Чаркін Дмитро Олександрович  
**Група:** ІПЗ-33  
**База даних:** `blog_system`

## Мета роботи

Навчитися створювати колекції MongoDB, налаштовувати валідацію та індекси, виконувати запити й агрегацію даних.

## Хід роботи

### 1. Створення бази даних

Перейшов до бази даних blog_system.

```javascript
use blog_system
db.getName()
```

![Створення бази даних](screenshots/182014.png)

### 2. Створення колекцій та валідація

Створив колекції users, posts і categories з правилами $jsonSchema.

```javascript
show collections
```

![Створення колекцій та валідація](screenshots/182106.png)

### 3. Створення індексів

Створив унікальні, складені та текстовий індекси.

```javascript
db.users.createIndex({username: 1}, {unique: true})
db.users.createIndex({email: 1}, {unique: true})
db.posts.createIndex({slug: 1}, {unique: true})
db.posts.createIndex({title: "text", content: "text", excerpt: "text"}, {default_language: "none"})
db.categories.createIndex({slug: 1}, {unique: true})
db.categories.createIndex({name: 1}, {unique: true})
```

![Створення індексів](screenshots/182141.png)

### 4. Заповнення колекцій

Додав по 5 категорій, користувачів та публікацій. Перевірив правила валідації.

```javascript
db.categories.countDocuments()
db.users.countDocuments()
db.posts.countDocuments()
printjson(db.getCollectionInfos({name: "users"})[0].options.validator)
printjson(db.getCollectionInfos({name: "posts"})[0].options.validator)
```

![Заповнення колекцій](screenshots/182212.png)

![Заповнення колекцій](screenshots/182236.png)

![Заповнення колекцій](screenshots/182311.png)

![Заповнення колекцій](screenshots/182328.png)

![Заповнення колекцій](screenshots/182432.png)

### 5. Пошук та сортування

Виконав пошук за тегом IT, сортування за переглядами та текстовий пошук JavaScript.

```javascript
db.posts.find({tags: "IT"}, {_id: 0, title: 1, tags: 1}).toArray()
db.posts.find({}, {_id: 0, title: 1, views: 1}).sort({views: -1}).toArray()
db.posts.find({$text: {$search: "JavaScript"}}, {_id: 0, title: 1, excerpt: 1}).toArray()
```

![Пошук та сортування](screenshots/182553.png)

### 6. Оновлення документів

Змінив статус публікації та додав тег web.

```javascript
db.posts.updateOne({slug: "javascript-basics"}, {$addToSet: {tags: "web"}})
db.posts.find({slug: "computer-games"}, {_id: 0, title: 1, status: 1}).toArray()
```

![Оновлення документів](screenshots/182634.png)

### 7. Агрегація даних

Автор dmytro має 3 публікації та 390 переглядів, olena — 2 публікації та 175 переглядів. Тег IT зустрічається 3 рази.

```javascript
db.posts.aggregate([{$group: {_id: "$author.username", posts_count: {$sum: 1}, total_views: {$sum: "$views"}}}]).toArray()
db.posts.aggregate([{$unwind: "$tags"}, {$group: {_id: "$tags", count: {$sum: 1}}}, {$sort: {count: -1}}]).toArray()
```

![Агрегація даних](screenshots/182704.png)

### 8. Перевірка валідації

Усі три некоректні операції відхилено з помилкою Document failed validation.

```javascript
db.users.insertOne({username: "a", email: "wrong-email", role: "admin"})
db.categories.insertOne({name: "A", slug: "Wrong Slug", created_at: new Date()})
db.posts.updateOne({slug: "javascript-basics"}, {$set: {status: "unknown"}})
```

![Перевірка валідації](screenshots/182805.png)

### 9. Перевірка індексів та кількості документів

У базі залишилось 15 документів.

```javascript
db.categories.getIndexes()
printjson({users: db.users.countDocuments(), posts: db.posts.countDocuments(), categories: db.categories.countDocuments()})
```

![Перевірка індексів та кількості документів](screenshots/182932.png)

### 10. Перевірка унікальності

Повторний slug programming відхилено з помилкою E11000 duplicate key error.

```javascript
db.categories.insertOne({name: "Тестова категорія", slug: "programming", created_at: new Date()})
```

![Перевірка унікальності](screenshots/183015.png)

## Результати

| Колекція | Документів |
|---|---:|
| users | 5 |
| posts | 5 |
| categories | 5 |
| Усього | 15 |

## Висновок

Під час лабораторної роботи я створив базу даних блогу в MongoDB, налаштував валідацію та індекси, виконав пошук, оновлення й агрегацію документів. Перевірив, що база не дозволяє додавати некоректні дані та дублікати.
