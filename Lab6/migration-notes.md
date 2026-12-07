# Migration Notes

## Частина category (Category, Unit, Recipe, Taste, RecipeItemQuantity, RecipeTaste)

### Міграція add-category-description

**Що змінилося:** до таблиці `category` додано необов'язковий стовпець `description`.

До:
```prisma
model category {
  categoryid Int    @id @default(autoincrement())
  name       String @db.VarChar(100)
  unitid     Int
  ...
}
```

Після:
```prisma
model category {
  categoryid  Int     @id @default(autoincrement())
  name        String  @db.VarChar(100)
  description String? @db.VarChar(255)
  unitid      Int
  ...
}
```

SQL (`prisma/migrations/20261207191526_add_category_description/migration.sql`):
```sql
ALTER TABLE "category" ADD COLUMN "description" VARCHAR(255);
```

Перевірка: скрипт `test-category.js` створює категорію з описом і читає її разом із `unit`.
```json
[
  {
    "categoryid": 1,
    "name": "Борошно",
    "description": "Пшеничне борошно",
    "unitid": 1,
    "unit": { "unitid": 1, "unitname": "кг" }
  }
]
```

### Міграція drop-category-description

**Що змінилося:** зі таблиці `category` видалено стовпець `description`. Prisma попередила, що дані стовпця буде втрачено.

До: модель `category` зі стовпцем `description` (див. «Після» вище).

Після:
```prisma
model category {
  categoryid Int    @id @default(autoincrement())
  name       String @db.VarChar(100)
  unitid     Int
  ...
}
```

SQL (`prisma/migrations/20261207194528_drop_category_description/migration.sql`):
```sql
ALTER TABLE "category" DROP COLUMN "description";
```

Перевірка: структура таблиці після міграції (`\d category`).
```
<img width="628" height="217" alt="image" src="https://github.com/user-attachments/assets/5ac11953-4f22-43ea-bda1-57ec9962f76e" />

```

`npx prisma migrate status` → `Database schema is up to date!` (4 міграції).
