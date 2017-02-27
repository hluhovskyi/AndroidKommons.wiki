### inline fun <R> Cursor.use(block: (Cursor) -> R): R

Executes the given block function on this Cursor and then closes it down correctly whether an exception is thrown or not.

```kotlin
fun runQuery(helper: SQLiteOpenHelper) = helper.writableDatabase.use { db ->
    val result = db.query( ... ).use { cursor ->
         ...
         Result.SUCCESS
    }
}
```