# Step 5: データ永続化 - Roomデータベース

## 目標

Roomデータベースを使ってローカルにデータを保存し、オフライン対応のアプリを作成する。

## 所要時間

3〜4時間

---

## 1. Roomとは

- **Room** は SQLite の上に構築された抽象化層
- タイプセーフなデータベースアクセス
- コンパイル時のSQL検証
- LiveData/Flow とのシームレスな統合

### Roomの3つの主要コンポーネント:

1. **Entity**: データベーステーブル
2. **DAO (Data Access Object)**: データベース操作
3. **Database**: データベース本体

---

## 2. プロジェクトのセットアップ

### 2.1 依存関係の追加

`app/build.gradle.kts`:

```kotlin
plugins {
    id("com.android.application")
    id("org.jetbrains.kotlin.android")
    id("com.google.devtools.ksp") version "1.9.22-1.0.17"  // KSP
}

dependencies {
    // Room
    val room_version = "2.6.1"
    implementation("androidx.room:room-runtime:$room_version")
    implementation("androidx.room:room-ktx:$room_version")
    ksp("androidx.room:room-compiler:$room_version")

    // Kotlin Coroutines
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-android:1.7.3")

    // ViewModel & LiveData
    implementation("androidx.lifecycle:lifecycle-viewmodel-ktx:2.7.0")
    implementation("androidx.lifecycle:lifecycle-livedata-ktx:2.7.0")

    // RecyclerView
    implementation("androidx.recyclerview:recyclerview:1.3.2")
}

android {
    buildFeatures {
        viewBinding = true
    }
}
```

---

## 3. Entity の作成

### 3.1 Note Entity

`data/Note.kt`:

```kotlin
package com.example.noteapp.data

import androidx.room.Entity
import androidx.room.PrimaryKey
import androidx.room.ColumnInfo
import java.text.SimpleDateFormat
import java.util.*

@Entity(tableName = "notes")
data class Note(
    @PrimaryKey(autoGenerate = true)
    val id: Int = 0,

    @ColumnInfo(name = "title")
    var title: String,

    @ColumnInfo(name = "content")
    var content: String,

    @ColumnInfo(name = "created_at")
    val createdAt: Long = System.currentTimeMillis(),

    @ColumnInfo(name = "updated_at")
    var updatedAt: Long = System.currentTimeMillis()
) {
    fun getFormattedDate(): String {
        val sdf = SimpleDateFormat("yyyy/MM/dd HH:mm", Locale.getDefault())
        return sdf.format(Date(updatedAt))
    }
}
```

---

## 4. DAO (Data Access Object) の作成

### 4.1 NoteDao

`data/NoteDao.kt`:

```kotlin
package com.example.noteapp.data

import androidx.lifecycle.LiveData
import androidx.room.*
import kotlinx.coroutines.flow.Flow

@Dao
interface NoteDao {

    // すべてのノートを取得（更新日時降順）
    @Query("SELECT * FROM notes ORDER BY updated_at DESC")
    fun getAllNotes(): Flow<List<Note>>

    // LiveData版
    @Query("SELECT * FROM notes ORDER BY updated_at DESC")
    fun getAllNotesLiveData(): LiveData<List<Note>>

    // IDでノートを取得
    @Query("SELECT * FROM notes WHERE id = :noteId")
    suspend fun getNoteById(noteId: Int): Note?

    // タイトルで検索
    @Query("SELECT * FROM notes WHERE title LIKE '%' || :query || '%' OR content LIKE '%' || :query || '%' ORDER BY updated_at DESC")
    fun searchNotes(query: String): Flow<List<Note>>

    // ノートを挿入
    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun insert(note: Note): Long

    // ノートを更新
    @Update
    suspend fun update(note: Note)

    // ノートを削除
    @Delete
    suspend fun delete(note: Note)

    // IDで削除
    @Query("DELETE FROM notes WHERE id = :noteId")
    suspend fun deleteById(noteId: Int)

    // すべて削除
    @Query("DELETE FROM notes")
    suspend fun deleteAll()

    // ノート数を取得
    @Query("SELECT COUNT(*) FROM notes")
    suspend fun getNotesCount(): Int
}
```

---

## 5. Database の作成

### 5.1 AppDatabase

`data/AppDatabase.kt`:

```kotlin
package com.example.noteapp.data

import android.content.Context
import androidx.room.Database
import androidx.room.Room
import androidx.room.RoomDatabase

@Database(
    entities = [Note::class],
    version = 1,
    exportSchema = false
)
abstract class AppDatabase : RoomDatabase() {

    abstract fun noteDao(): NoteDao

    companion object {
        @Volatile
        private var INSTANCE: AppDatabase? = null

        fun getDatabase(context: Context): AppDatabase {
            return INSTANCE ?: synchronized(this) {
                val instance = Room.databaseBuilder(
                    context.applicationContext,
                    AppDatabase::class.java,
                    "note_database"
                )
                    .fallbackToDestructiveMigration()  // マイグレーション失敗時はデータを削除
                    .build()
                INSTANCE = instance
                instance
            }
        }
    }
}
```

---

## 6. Repository の作成

### 6.1 NoteRepository

`repository/NoteRepository.kt`:

```kotlin
package com.example.noteapp.repository

import androidx.lifecycle.LiveData
import com.example.noteapp.data.Note
import com.example.noteapp.data.NoteDao
import kotlinx.coroutines.flow.Flow

class NoteRepository(private val noteDao: NoteDao) {

    // すべてのノートを取得
    val allNotes: Flow<List<Note>> = noteDao.getAllNotes()

    // ノートを検索
    fun searchNotes(query: String): Flow<List<Note>> {
        return noteDao.searchNotes(query)
    }

    // ノートを挿入
    suspend fun insert(note: Note): Long {
        return noteDao.insert(note)
    }

    // ノートを更新
    suspend fun update(note: Note) {
        note.updatedAt = System.currentTimeMillis()
        noteDao.update(note)
    }

    // ノートを削除
    suspend fun delete(note: Note) {
        noteDao.delete(note)
    }

    // IDでノートを取得
    suspend fun getNoteById(noteId: Int): Note? {
        return noteDao.getNoteById(noteId)
    }

    // すべて削除
    suspend fun deleteAll() {
        noteDao.deleteAll()
    }
}
```

---

## 7. ViewModel の作成

### 7.1 NoteViewModel

`viewmodel/NoteViewModel.kt`:

```kotlin
package com.example.noteapp.viewmodel

import android.app.Application
import androidx.lifecycle.AndroidViewModel
import androidx.lifecycle.LiveData
import androidx.lifecycle.asLiveData
import androidx.lifecycle.viewModelScope
import com.example.noteapp.data.AppDatabase
import com.example.noteapp.data.Note
import com.example.noteapp.repository.NoteRepository
import kotlinx.coroutines.launch

class NoteViewModel(application: Application) : AndroidViewModel(application) {

    private val repository: NoteRepository
    val allNotes: LiveData<List<Note>>

    init {
        val noteDao = AppDatabase.getDatabase(application).noteDao()
        repository = NoteRepository(noteDao)
        allNotes = repository.allNotes.asLiveData()
    }

    fun insert(note: Note) = viewModelScope.launch {
        repository.insert(note)
    }

    fun update(note: Note) = viewModelScope.launch {
        repository.update(note)
    }

    fun delete(note: Note) = viewModelScope.launch {
        repository.delete(note)
    }

    fun deleteAll() = viewModelScope.launch {
        repository.deleteAll()
    }

    fun searchNotes(query: String): LiveData<List<Note>> {
        return repository.searchNotes(query).asLiveData()
    }
}
```

---

## 8. UI の実装

### 8.1 item_note.xml

```xml
<?xml version="1.0" encoding="utf-8"?>
<com.google.android.material.card.MaterialCardView
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:layout_margin="8dp"
    app:cardElevation="2dp"
    app:cardCornerRadius="8dp">

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="vertical"
        android:padding="16dp">

        <TextView
            android:id="@+id/titleTextView"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="タイトル"
            android:textSize="18sp"
            android:textStyle="bold"
            android:maxLines="1"
            android:ellipsize="end" />

        <TextView
            android:id="@+id/contentTextView"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="内容..."
            android:textSize="14sp"
            android:maxLines="2"
            android:ellipsize="end"
            android:layout_marginTop="8dp"
            android:textColor="@android:color/darker_gray" />

        <TextView
            android:id="@+id/dateTextView"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="2024/01/01 10:00"
            android:textSize="12sp"
            android:layout_marginTop="8dp"
            android:textColor="@android:color/darker_gray" />
    </LinearLayout>
</com.google.android.material.card.MaterialCardView>
```

### 8.2 NoteAdapter

`adapter/NoteAdapter.kt`:

```kotlin
package com.example.noteapp.adapter

import android.view.LayoutInflater
import android.view.ViewGroup
import androidx.recyclerview.widget.DiffUtil
import androidx.recyclerview.widget.ListAdapter
import androidx.recyclerview.widget.RecyclerView
import com.example.noteapp.data.Note
import com.example.noteapp.databinding.ItemNoteBinding

class NoteAdapter(
    private val onItemClick: (Note) -> Unit,
    private val onItemLongClick: (Note) -> Boolean
) : ListAdapter<Note, NoteAdapter.NoteViewHolder>(NoteDiffCallback()) {

    override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): NoteViewHolder {
        val binding = ItemNoteBinding.inflate(
            LayoutInflater.from(parent.context),
            parent,
            false
        )
        return NoteViewHolder(binding)
    }

    override fun onBindViewHolder(holder: NoteViewHolder, position: Int) {
        holder.bind(getItem(position))
    }

    inner class NoteViewHolder(
        private val binding: ItemNoteBinding
    ) : RecyclerView.ViewHolder(binding.root) {

        fun bind(note: Note) {
            binding.apply {
                titleTextView.text = note.title
                contentTextView.text = note.content
                dateTextView.text = note.getFormattedDate()

                root.setOnClickListener { onItemClick(note) }
                root.setOnLongClickListener { onItemLongClick(note) }
            }
        }
    }

    class NoteDiffCallback : DiffUtil.ItemCallback<Note>() {
        override fun areItemsTheSame(oldItem: Note, newItem: Note): Boolean {
            return oldItem.id == newItem.id
        }

        override fun areContentsTheSame(oldItem: Note, newItem: Note): Boolean {
            return oldItem == newItem
        }
    }
}
```

### 8.3 MainActivity

```kotlin
package com.example.noteapp

import android.content.Intent
import android.os.Bundle
import android.view.Menu
import android.view.MenuItem
import androidx.activity.viewModels
import androidx.appcompat.app.AlertDialog
import androidx.appcompat.app.AppCompatActivity
import androidx.recyclerview.widget.LinearLayoutManager
import com.example.noteapp.databinding.ActivityMainBinding
import com.example.noteapp.viewmodel.NoteViewModel
import com.example.noteapp.adapter.NoteAdapter

class MainActivity : AppCompatActivity() {

    private lateinit var binding: ActivityMainBinding
    private val viewModel: NoteViewModel by viewModels()
    private lateinit var adapter: NoteAdapter

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        binding = ActivityMainBinding.inflate(layoutInflater)
        setContentView(binding.root)

        setupToolbar()
        setupRecyclerView()
        setupFab()
        observeNotes()
    }

    private fun setupToolbar() {
        setSupportActionBar(binding.toolbar)
    }

    private fun setupRecyclerView() {
        adapter = NoteAdapter(
            onItemClick = { note ->
                // ノート詳細画面へ遷移（実装は次のステップ）
            },
            onItemLongClick = { note ->
                showDeleteDialog(note)
                true
            }
        )

        binding.recyclerView.apply {
            layoutManager = LinearLayoutManager(this@MainActivity)
            adapter = this@MainActivity.adapter
        }
    }

    private fun setupFab() {
        binding.fab.setOnClickListener {
            // ノート作成画面へ遷移（実装は次のステップ）
        }
    }

    private fun observeNotes() {
        viewModel.allNotes.observe(this) { notes ->
            adapter.submitList(notes)
        }
    }

    private fun showDeleteDialog(note: Note) {
        AlertDialog.Builder(this)
            .setTitle("削除確認")
            .setMessage("「${note.title}」を削除しますか?")
            .setPositiveButton("削除") { _, _ ->
                viewModel.delete(note)
            }
            .setNegativeButton("キャンセル", null)
            .show()
    }

    override fun onCreateOptionsMenu(menu: Menu?): Boolean {
        menuInflater.inflate(R.menu.main_menu, menu)
        return true
    }

    override fun onOptionsItemSelected(item: MenuItem): Boolean {
        return when (item.itemId) {
            R.id.action_delete_all -> {
                showDeleteAllDialog()
                true
            }
            else -> super.onOptionsItemSelected(item)
        }
    }

    private fun showDeleteAllDialog() {
        AlertDialog.Builder(this)
            .setTitle("すべて削除")
            .setMessage("すべてのノートを削除しますか?")
            .setPositiveButton("削除") { _, _ ->
                viewModel.deleteAll()
            }
            .setNegativeButton("キャンセル", null)
            .show()
    }
}
```

---

## 9. データベースのマイグレーション

### 9.1 マイグレーションの追加

スキーマ変更時のマイグレーション:

```kotlin
val MIGRATION_1_2 = object : Migration(1, 2) {
    override fun migrate(database: SupportSQLiteDatabase) {
        database.execSQL("ALTER TABLE notes ADD COLUMN is_favorite INTEGER NOT NULL DEFAULT 0")
    }
}

// Databaseに追加
Room.databaseBuilder(context, AppDatabase::class.java, "note_database")
    .addMigrations(MIGRATION_1_2)
    .build()
```

---

## まとめ

このステップで学んだこと:

✅ Roomデータベースのセットアップ
✅ Entity、DAO、Databaseの作成
✅ Repository パターン
✅ Flow と LiveData の使用
✅ CRUD操作の実装
✅ データベースマイグレーション

---

## 次のステップ

次は、[Step 11: リリース準備とデプロイ](./11-release-and-deploy.md)に進んで、アプリを Google Play Store に公開する方法を学びましょう。
