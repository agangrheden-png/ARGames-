# ARGames-

package com.gamevault.app

import android.app.Activity
import android.app.AlertDialog
import android.content.Intent
import android.graphics.Color
import android.os.Bundle
import android.view.Gravity
import android.webkit.WebChromeClient
import android.webkit.WebView
import android.webkit.WebViewClient
import android.widget.*
import org.json.JSONArray
import org.json.JSONObject
import java.io.File
import java.util.UUID

data class Game(
    val id: String,
    var name: String,
    val folder: String
)

class MainActivity : Activity() {

    private val bg = Color.rgb(9, 11, 20)
    private val panel = Color.rgb(25, 29, 46)
    private val purple = Color.rgb(139, 92, 246)

    private val games = mutableListOf<Game>()

    private val prefs by lazy {
        getSharedPreferences("GameVault", MODE_PRIVATE)
    }

    private lateinit var root: LinearLayout

    private fun dp(n: Int): Int =
        (n * resources.displayMetrics.density).toInt()

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        window.statusBarColor = bg
        window.navigationBarColor = bg

        loadGames()
        showHome()
    }

    private fun makeText(
        value: String,
        size: Float,
        color: Int = Color.WHITE
    ) = TextView(this).apply {
        text = value
        textSize = size
        setTextColor(color)
    }

    private fun makeButton(
        value: String,
        action: () -> Unit
    ) = Button(this).apply {
        text = value
        setOnClickListener { action() }
    }

    private fun showHome() {

        root = LinearLayout(this).apply {
            orientation = LinearLayout.VERTICAL
            setPadding(dp(18), dp(25), dp(18), dp(15))
            setBackgroundColor(bg)
        }

        root.addView(
            makeText("🎮 GAME VAULT", 27f)
        )

        root.addView(
            makeText("YOUR PERSONAL GAME CENTER", 12f)
        )

        root.addView(
            makeButton("+ ADD GAME") {
                chooseGame()
            }
        )

        root.addView(
            makeText(
                "MY GAMES (${games.size})",
                18f
            )
        )

        val scroll = ScrollView(this)
        val list = LinearLayout(this).apply {
            orientation = LinearLayout.VERTICAL
        }

        if (games.isEmpty()) {
            list.addView(
                makeText(
                    "No games yet. Add your first game!",
                    16f
                )
            )
        }

        games.forEach { game ->

            val card = LinearLayout(this).apply {
                orientation = LinearLayout.VERTICAL
                setPadding(dp(14), dp(14), dp(14), dp(14))
                setBackgroundColor(panel)
            }

            card.addView(
                makeText("🎮 ${game.name}", 19f)
            )

            card.addView(
                makeButton("▶ PLAY") {
                    playGame(game)
                }
            )

            card.addView(
                makeButton("EDIT NAME") {
                    editGame(game)
                }
            )

            card.addView(
                makeButton("DELETE") {
                    deleteGame(game)
                }
            )

            val params = LinearLayout.LayoutParams(
                -1, -2
            )

            params.bottomMargin = dp(12)
            list.addView(card, params)
        }

        scroll.addView(list)

        root.addView(
            scroll,
            LinearLayout.LayoutParams(-1, 0, 1f)
        )

        setContentView(root)
    }

    private fun chooseGame() {

        val intent = Intent(Intent.ACTION_OPEN_DOCUMENT).apply {
            addCategory(Intent.CATEGORY_OPENABLE)
            type = "*/*"
            putExtra(
                Intent.EXTRA_MIME_TYPES,
                arrayOf(
                    "text/html",
                    "application/zip"
                )
            )
        }

        startActivityForResult(intent, 100)
    }

    @Deprecated("Legacy file picker")
    override fun onActivityResult(
        requestCode: Int,
        resultCode: Int,
        data: Intent?
    ) {
        super.onActivityResult(
            requestCode,
            resultCode,
            data
        )

        if (requestCode != 100 ||
            resultCode != RESULT_OK) return

        val uri = data?.data ?: return

        try {
            val name = uri.lastPathSegment
                ?.substringAfterLast('/')
                ?: "My Game.html"

            val id = UUID.randomUUID().toString()
            val folder = File(filesDir, "games/$id")
            folder.mkdirs()

            if (name.endsWith(".zip", true)) {
                contentResolver.openInputStream(uri)!!.use { input ->
                    java.util.zip.ZipInputStream(input).use { zip ->
                        var entry = zip.nextEntry

                        while (entry != null) {
                            val output = File(folder, entry.name)

                            if (!output.canonicalPath.startsWith(
                                    folder.canonicalPath + File.separator
                                )) {
                                throw SecurityException("Invalid ZIP path")
                            }

                            if (entry.isDirectory) {
                                output.mkdirs()
                            } else {
                                output.parentFile?.mkdirs()
                                output.outputStream().use {
                                    zip.copyTo(it)
                                }
                            }

                            zip.closeEntry()
                            entry = zip.nextEntry
                        }
                    }
                }
            } else if (
                name.endsWith(".html", true) ||
                name.endsWith(".htm", true)
            ) {
                contentResolver.openInputStream(uri)!!.use {
                    File(folder, "index.html")
                        .outputStream().use { out ->
                            it.copyTo(out)
                        }
                }
            } else {
                folder.deleteRecursively()
                return
            }

            if (findHtml(folder) == null) {
                folder.deleteRecursively()
                return
            }

            games.add(
                Game(
                    id,
                    name.substringBeforeLast("."),
                    folder.absolutePath
                )
            )

            saveGames()
            showHome()

        } catch (e: Exception) {
            Toast.makeText(
                this,
                "Unable to import game",
                Toast.LENGTH_LONG
            ).show()
        }
    }

    private fun findHtml(folder: File): File? {
        val index = File(folder, "index.html")

        if (index.exists()) return index

        return folder.walkTopDown().firstOrNull {
            it.isFile &&
                (it.extension.equals("html", true) ||
                 it.extension.equals("htm", true))
        }
    }

    private fun playGame(game: Game) {

        val html = findHtml(File(game.folder))

        if (html == null) {
            Toast.makeText(
                this,
                "Game file not found",
                Toast.LENGTH_SHORT
            ).show()
            return
        }

        val web = WebView(this)

        web.settings.javaScriptEnabled = true
        web.settings.domStorageEnabled = true
        web.settings.allowFileAccess = true

        web.webChromeClient = WebChromeClient()
        web.webViewClient = WebViewClient()

        web.loadUrl("file://${html.absolutePath}")

        val layout = LinearLayout(this).apply {
            orientation = LinearLayout.VERTICAL
            setBackgroundColor(bg)
        }

        layout.addView(
            makeButton("← BACK TO LIBRARY") {
                showHome()
            }
        )

        layout.addView(
            web,
            LinearLayout.LayoutParams(-1, 0, 1f)
        )

        setContentView(layout)
    }

    private fun editGame(game: Game) {

        val input = EditText(this)
        input.setText(game.name)

        AlertDialog.Builder(this)
            .setTitle("Edit Game Name")
            .setView(input)
            .setNegativeButton("Cancel", null)
            .setPositiveButton("Save") { _, _ ->

                val newName = input.text.toString().trim()

                if (newName.isNotEmpty()) {
                    game.name = newName
                    saveGames()
                    showHome()
                }
            }
            .show()
    }

    private fun deleteGame(game: Game) {

        AlertDialog.Builder(this)
            .setTitle("Delete Game?")
            .setMessage("Remove ${game.name} from your library?")
            .setNegativeButton("Cancel", null)
            .setPositiveButton("Delete") { _, _ ->

                File(game.folder).deleteRecursively()

                games.removeAll {
                    it.id == game.id
                }

                saveGames()
                showHome()
            }
            .show()
    }

    private fun loadGames() {

        games.clear()

        val array = JSONArray(
            prefs.getString("games", "[]")
        )

        for (i in 0 until array.length()) {

            val item = array.getJSONObject(i)

            val game = Game(
                item.getString("id"),
                item.getString("name"),
                item.getString("folder")
            )

            if (File(game.folder).exists()) {
                games.add(game)
            }
        }
    }

    private fun saveGames() {

        val array = JSONArray()

        games.forEach {
            array.put(
                JSONObject()
                    .put("id", it.id)
                    .put("name", it.name)
                    .put("folder", it.folder)
            )
        }

        prefs.edit()
            .putString("games", array.toString())
            .apply()
    }
}
