# Step 4: ネットワーク通信の実装 - RetrofitでAPI連携

## 目標

Retrofit を使って REST API からデータを取得し、アプリに表示する方法を習得する。

## 所要時間

3〜4時間

---

## 1. ニュース閲覧アプリの構築

無料のニュースAPIを使って、ニュース一覧を表示するアプリを作成します。

### 1.1 使用するAPI

**JSONPlaceholder** (テスト用の無料API):
- URL: `https://jsonplaceholder.typicode.com/`
- エンドポイント: `/posts`
- 認証不要

---

## 2. プロジェクトのセットアップ

### 2.1 依存関係の追加

`app/build.gradle.kts`:

```kotlin
dependencies {
    // 既存の依存関係
    implementation("androidx.core:core-ktx:1.12.0")
    implementation("androidx.appcompat:appcompat:1.6.1")
    implementation("com.google.android.material:material:1.11.0")

    // ネットワーク通信
    implementation("com.squareup.retrofit2:retrofit:2.9.0")
    implementation("com.squareup.retrofit2:converter-gson:2.9.0")
    implementation("com.squareup.okhttp3:logging-interceptor:4.12.0")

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

### 2.2 パーミッションの追加

`AndroidManifest.xml`:

```xml
<manifest ...>
    <!-- インターネット接続の許可 -->
    <uses-permission android:name="android.permission.INTERNET" />

    <application ...>
        ...
    </application>
</manifest>
```

---

## 3. データモデルの作成

### 3.1 Post データクラス

`model/Post.kt`:

```kotlin
package com.example.newsapp.model

import com.google.gson.annotations.SerializedName

data class Post(
    @SerializedName("id")
    val id: Int,

    @SerializedName("userId")
    val userId: Int,

    @SerializedName("title")
    val title: String,

    @SerializedName("body")
    val body: String
)
```

---

## 4. Retrofit API インターフェースの作成

### 4.1 ApiService インターフェース

`network/ApiService.kt`:

```kotlin
package com.example.newsapp.network

import com.example.newsapp.model.Post
import retrofit2.Response
import retrofit2.http.GET
import retrofit2.http.Path

interface ApiService {

    @GET("posts")
    suspend fun getPosts(): Response<List<Post>>

    @GET("posts/{id}")
    suspend fun getPost(@Path("id") postId: Int): Response<Post>
}
```

### 4.2 RetrofitClient の作成

`network/RetrofitClient.kt`:

```kotlin
package com.example.newsapp.network

import okhttp3.OkHttpClient
import okhttp3.logging.HttpLoggingInterceptor
import retrofit2.Retrofit
import retrofit2.converter.gson.GsonConverterFactory
import java.util.concurrent.TimeUnit

object RetrofitClient {

    private const val BASE_URL = "https://jsonplaceholder.typicode.com/"

    // OkHttpClient の設定
    private val okHttpClient: OkHttpClient by lazy {
        val loggingInterceptor = HttpLoggingInterceptor().apply {
            level = HttpLoggingInterceptor.Level.BODY
        }

        OkHttpClient.Builder()
            .addInterceptor(loggingInterceptor)
            .connectTimeout(30, TimeUnit.SECONDS)
            .readTimeout(30, TimeUnit.SECONDS)
            .writeTimeout(30, TimeUnit.SECONDS)
            .build()
    }

    // Retrofit インスタンス
    private val retrofit: Retrofit by lazy {
        Retrofit.Builder()
            .baseUrl(BASE_URL)
            .client(okHttpClient)
            .addConverterFactory(GsonConverterFactory.create())
            .build()
    }

    // API サービス
    val apiService: ApiService by lazy {
        retrofit.create(ApiService::class.java)
    }
}
```

---

## 5. Repository パターンの実装

### 5.1 Resource クラス（状態管理）

`repository/Resource.kt`:

```kotlin
package com.example.newsapp.repository

sealed class Resource<T>(
    val data: T? = null,
    val message: String? = null
) {
    class Success<T>(data: T) : Resource<T>(data)
    class Error<T>(message: String, data: T? = null) : Resource<T>(data, message)
    class Loading<T> : Resource<T>()
}
```

### 5.2 PostRepository

`repository/PostRepository.kt`:

```kotlin
package com.example.newsapp.repository

import com.example.newsapp.model.Post
import com.example.newsapp.network.RetrofitClient
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.withContext

class PostRepository {

    private val apiService = RetrofitClient.apiService

    suspend fun getPosts(): Resource<List<Post>> {
        return withContext(Dispatchers.IO) {
            try {
                val response = apiService.getPosts()

                if (response.isSuccessful) {
                    val posts = response.body()
                    if (posts != null) {
                        Resource.Success(posts)
                    } else {
                        Resource.Error("データが空です")
                    }
                } else {
                    Resource.Error("エラー: ${response.code()}")
                }
            } catch (e: Exception) {
                Resource.Error("ネットワークエラー: ${e.localizedMessage}")
            }
        }
    }

    suspend fun getPost(postId: Int): Resource<Post> {
        return withContext(Dispatchers.IO) {
            try {
                val response = apiService.getPost(postId)

                if (response.isSuccessful) {
                    val post = response.body()
                    if (post != null) {
                        Resource.Success(post)
                    } else {
                        Resource.Error("データが見つかりません")
                    }
                } else {
                    Resource.Error("エラー: ${response.code()}")
                }
            } catch (e: Exception) {
                Resource.Error("ネットワークエラー: ${e.localizedMessage}")
            }
        }
    }
}
```

---

## 6. ViewModel の作成

### 6.1 PostViewModel

`viewmodel/PostViewModel.kt`:

```kotlin
package com.example.newsapp.viewmodel

import androidx.lifecycle.LiveData
import androidx.lifecycle.MutableLiveData
import androidx.lifecycle.ViewModel
import androidx.lifecycle.viewModelScope
import com.example.newsapp.model.Post
import com.example.newsapp.repository.PostRepository
import com.example.newsapp.repository.Resource
import kotlinx.coroutines.launch

class PostViewModel : ViewModel() {

    private val repository = PostRepository()

    private val _posts = MutableLiveData<Resource<List<Post>>>()
    val posts: LiveData<Resource<List<Post>>> = _posts

    init {
        fetchPosts()
    }

    fun fetchPosts() {
        _posts.value = Resource.Loading()

        viewModelScope.launch {
            val result = repository.getPosts()
            _posts.value = result
        }
    }

    fun retry() {
        fetchPosts()
    }
}
```

---

## 7. RecyclerView Adapter の作成

### 7.1 item_post.xml

`res/layout/item_post.xml`:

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
            android:maxLines="2"
            android:ellipsize="end" />

        <TextView
            android:id="@+id/bodyTextView"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="本文..."
            android:textSize="14sp"
            android:maxLines="3"
            android:ellipsize="end"
            android:layout_marginTop="8dp"
            android:textColor="@android:color/darker_gray" />

        <TextView
            android:id="@+id/userIdTextView"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="User ID: 1"
            android:textSize="12sp"
            android:layout_marginTop="8dp"
            android:textColor="@android:color/darker_gray" />
    </LinearLayout>
</com.google.android.material.card.MaterialCardView>
```

### 7.2 PostAdapter

`adapter/PostAdapter.kt`:

```kotlin
package com.example.newsapp.adapter

import android.view.LayoutInflater
import android.view.ViewGroup
import androidx.recyclerview.widget.DiffUtil
import androidx.recyclerview.widget.ListAdapter
import androidx.recyclerview.widget.RecyclerView
import com.example.newsapp.databinding.ItemPostBinding
import com.example.newsapp.model.Post

class PostAdapter(
    private val onItemClick: (Post) -> Unit
) : ListAdapter<Post, PostAdapter.PostViewHolder>(PostDiffCallback()) {

    override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): PostViewHolder {
        val binding = ItemPostBinding.inflate(
            LayoutInflater.from(parent.context),
            parent,
            false
        )
        return PostViewHolder(binding)
    }

    override fun onBindViewHolder(holder: PostViewHolder, position: Int) {
        holder.bind(getItem(position))
    }

    inner class PostViewHolder(
        private val binding: ItemPostBinding
    ) : RecyclerView.ViewHolder(binding.root) {

        fun bind(post: Post) {
            binding.apply {
                titleTextView.text = post.title
                bodyTextView.text = post.body
                userIdTextView.text = "User ID: ${post.userId}"

                root.setOnClickListener {
                    onItemClick(post)
                }
            }
        }
    }

    class PostDiffCallback : DiffUtil.ItemCallback<Post>() {
        override fun areItemsTheSame(oldItem: Post, newItem: Post): Boolean {
            return oldItem.id == newItem.id
        }

        override fun areContentsTheSame(oldItem: Post, newItem: Post): Boolean {
            return oldItem == newItem
        }
    }
}
```

---

## 8. MainActivity の実装

### 8.1 activity_main.xml

```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.coordinatorlayout.widget.CoordinatorLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <com.google.android.material.appbar.AppBarLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content">

        <com.google.android.material.appbar.MaterialToolbar
            android:id="@+id/toolbar"
            android:layout_width="match_parent"
            android:layout_height="?attr/actionBarSize"
            app:title="ニュースアプリ" />
    </com.google.android.material.appbar.AppBarLayout>

    <androidx.swiperefreshlayout.widget.SwipeRefreshLayout
        android:id="@+id/swipeRefresh"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        app:layout_behavior="@string/appbar_scrolling_view_behavior">

        <androidx.recyclerview.widget.RecyclerView
            android:id="@+id/recyclerView"
            android:layout_width="match_parent"
            android:layout_height="match_parent" />
    </androidx.swiperefreshlayout.widget.SwipeRefreshLayout>

    <!-- ローディング表示 -->
    <ProgressBar
        android:id="@+id/progressBar"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_gravity="center"
        android:visibility="gone" />

    <!-- エラー表示 -->
    <LinearLayout
        android:id="@+id/errorLayout"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_gravity="center"
        android:orientation="vertical"
        android:gravity="center"
        android:visibility="gone">

        <TextView
            android:id="@+id/errorTextView"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="エラーが発生しました"
            android:textSize="16sp" />

        <Button
            android:id="@+id/retryButton"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="再試行"
            android:layout_marginTop="16dp" />
    </LinearLayout>

</androidx.coordinatorlayout.widget.CoordinatorLayout>
```

### 8.2 MainActivity.kt

```kotlin
package com.example.newsapp

import android.os.Bundle
import android.view.View
import android.widget.Toast
import androidx.activity.viewModels
import androidx.appcompat.app.AppCompatActivity
import androidx.recyclerview.widget.LinearLayoutManager
import com.example.newsapp.adapter.PostAdapter
import com.example.newsapp.databinding.ActivityMainBinding
import com.example.newsapp.repository.Resource
import com.example.newsapp.viewmodel.PostViewModel

class MainActivity : AppCompatActivity() {

    private lateinit var binding: ActivityMainBinding
    private val viewModel: PostViewModel by viewModels()
    private lateinit var adapter: PostAdapter

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        binding = ActivityMainBinding.inflate(layoutInflater)
        setContentView(binding.root)

        setupRecyclerView()
        setupSwipeRefresh()
        observePosts()
        setupRetryButton()
    }

    private fun setupRecyclerView() {
        adapter = PostAdapter { post ->
            // アイテムクリック時の処理
            Toast.makeText(this, "Clicked: ${post.title}", Toast.LENGTH_SHORT).show()
        }

        binding.recyclerView.apply {
            layoutManager = LinearLayoutManager(this@MainActivity)
            adapter = this@MainActivity.adapter
        }
    }

    private fun setupSwipeRefresh() {
        binding.swipeRefresh.setOnRefreshListener {
            viewModel.fetchPosts()
        }
    }

    private fun setupRetryButton() {
        binding.retryButton.setOnClickListener {
            viewModel.retry()
        }
    }

    private fun observePosts() {
        viewModel.posts.observe(this) { resource ->
            when (resource) {
                is Resource.Loading -> {
                    showLoading()
                }

                is Resource.Success -> {
                    hideLoading()
                    resource.data?.let { posts ->
                        adapter.submitList(posts)
                    }
                }

                is Resource.Error -> {
                    hideLoading()
                    showError(resource.message ?: "不明なエラー")
                }
            }
        }
    }

    private fun showLoading() {
        binding.progressBar.visibility = View.VISIBLE
        binding.recyclerView.visibility = View.GONE
        binding.errorLayout.visibility = View.GONE
        binding.swipeRefresh.isRefreshing = false
    }

    private fun hideLoading() {
        binding.progressBar.visibility = View.GONE
        binding.recyclerView.visibility = View.VISIBLE
        binding.swipeRefresh.isRefreshing = false
    }

    private fun showError(message: String) {
        binding.recyclerView.visibility = View.GONE
        binding.errorLayout.visibility = View.VISIBLE
        binding.errorTextView.text = message
    }
}
```

---

## 9. アプリの実行

1. アプリを起動
2. ニュース一覧が表示される
3. スワイプして更新
4. エラー時は「再試行」ボタンをタップ

---

## まとめ

このステップで学んだこと:

✅ Retrofitのセットアップ
✅ APIインターフェースの定義
✅ Kotlin Coroutinesでの非同期処理
✅ Repositoryパターン
✅ ViewModelとLiveData
✅ エラーハンドリング
✅ SwipeRefreshLayout

---

## 次のステップ

次は、[Step 5: データ永続化（Room）](./05-data-persistence-room.md)に進んで、ローカルデータベースの使い方を学びましょう。
