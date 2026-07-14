# Room Database Basics

## 1. Goal

Persist structured data locally with **Room**—SQLite ORM for Android—equivalent to using SQLite, WatermelonDB, or Realm in React Native for offline lists.

## 2. Why This Matters for React Native Developers

When API data must work offline, RN apps use databases or persisted stores. Room gives typed DAOs, compile-time SQL checks, and `Flow` queries—similar goals to ORMs in RN, with more boilerplate upfront.

## 3. React Native Mental Model

```javascript
// SQLite / WatermelonDB / Realm
const posts = await database.get('posts').query().fetch();
await database.write(async () => {
  await post.update(p => { p.title = 'New'; });
});
```

## 4. Jetpack Compose Mental Model

```kotlin
@Entity(tableName = "posts")
data class PostEntity(val id: Int, val title: String, val body: String)

@Dao
interface PostDao {
    @Query("SELECT * FROM posts")
    fun observeAll(): Flow<List<PostEntity>>

    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun insertAll(posts: List<PostEntity>)
}

@Database(entities = [PostEntity::class], version = 1)
abstract class AppDatabase : RoomDatabase() {
    abstract fun postDao(): PostDao
}
```

## 5. React Native vs Jetpack Compose Comparison

| RN | Room |
|----|------|
| Schema migrations | manual | `Migration` objects / auto export |
| Reactive queries | library-specific | `Flow` from `@Query` |
| Threading | JS single thread | suspend DAO functions |
| Setup | npm package + config | Gradle + multiple Kotlin files |

## 6. Code Practice Setup

**Gradle:**

```kotlin
plugins {
    id("kotlin-kapt")
}

dependencies {
    implementation("androidx.room:room-runtime:2.6.1")
    implementation("androidx.room:room-ktx:2.6.1")
    kapt("androidx.room:room-compiler:2.6.1")
}
```

Files needed: `PostEntity.kt`, `PostDao.kt`, `AppDatabase.kt`, `MainActivity` demo.

## 7. Copy-Paste Working Code

**`app/src/main/java/com/example/rncomposeworkbook/data/local/PostEntity.kt`**

```kotlin
package com.example.rncomposeworkbook.data.local

import androidx.room.Entity
import androidx.room.PrimaryKey

@Entity(tableName = "posts")
data class PostEntity(
    @PrimaryKey val id: Int,
    val title: String,
    val body: String
)
```

**`PostDao.kt`:**

```kotlin
package com.example.rncomposeworkbook.data.local

import androidx.room.Dao
import androidx.room.Insert
import androidx.room.OnConflictStrategy
import androidx.room.Query
import kotlinx.coroutines.flow.Flow

@Dao
interface PostDao {
    @Query("SELECT * FROM posts ORDER BY id")
    fun observeAll(): Flow<List<PostEntity>>

    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun insertAll(posts: List<PostEntity>)

    @Query("DELETE FROM posts")
    suspend fun clearAll()
}
```

**`AppDatabase.kt`:**

```kotlin
package com.example.rncomposeworkbook.data.local

import android.content.Context
import androidx.room.Database
import androidx.room.Room
import androidx.room.RoomDatabase

@Database(entities = [PostEntity::class], version = 1, exportSchema = false)
abstract class AppDatabase : RoomDatabase() {
    abstract fun postDao(): PostDao

    companion object {
        @Volatile private var INSTANCE: AppDatabase? = null

        fun get(context: Context): AppDatabase =
            INSTANCE ?: synchronized(this) {
                Room.databaseBuilder(
                    context.applicationContext,
                    AppDatabase::class.java,
                    "workbook.db"
                ).build().also { INSTANCE = it }
            }
    }
}
```

**`MainActivity.kt`:**

```kotlin
@Composable
fun RoomDemo() {
    val context = LocalContext.current
    val db = remember { AppDatabase.get(context) }
    val dao = remember { db.postDao() }
    val posts by dao.observeAll().collectAsState(initial = emptyList())
    val scope = rememberCoroutineScope()

    Column(Modifier.padding(16.dp)) {
        Text("Room Database — ${posts.size} rows")
        Button(onClick = {
            scope.launch {
                dao.insertAll(
                    listOf(
                        PostEntity(1, "Local post A", "Stored in SQLite"),
                        PostEntity(2, "Local post B", "Survives restarts")
                    )
                )
            }
        }) { Text("Seed Data") }
        Button(onClick = { scope.launch { dao.clearAll() } }) { Text("Clear") }
        LazyColumn {
            items(posts, key = { it.id }) { post ->
                Text("${post.id}: ${post.title}")
            }
        }
    }
}
```

## 8. How to Run

Tap **Seed Data**—list shows two posts. Restart app—data persists. Tap **Clear**.

## 9. Expected Output

SQLite-backed list with 2 items after seed; empty after clear; persists across relaunch until cleared.

## 10. Practice Task

1. Fetch JSONPlaceholder posts in coroutine and `insertAll` into Room.
2. Show Room data when offline, API when online (conceptual branch).
3. Bump `version` to 2 with a migration adding `userId` column.

## 11. Practice Area

### My Practiced Code

_Paste your modified code here after completing the practice task._

### What I Changed

- _Describe what you changed and why._

## 12. Screenshot Proof

Screenshot list after seed + Android Studio Database Inspector showing `posts` table.

Save as: `screenshots/11-storage/03-room-database.png`

## 13. Common Mistakes

- **Main thread queries** — use suspend DAO or `allowMainThreadQueries()` only for demos.
- **Forgetting `@PrimaryKey`** — Room compile error.
- **No migration on schema change** — crash on upgrade.
- **Storing huge API responses without indexes** — plan schema early.

## 14. Summary

Room = structured local storage with SQLite + Kotlin. Multiple files (Entity, DAO, Database) plus kapt—but you get typed queries and `Flow` for Compose. Use for offline caches; pair with repository layer that merges API + Room.
