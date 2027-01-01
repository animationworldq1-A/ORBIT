package com.example.tracker

import android.content.Context
import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.animation.core.*
import androidx.compose.foundation.Canvas
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.foundation.text.KeyboardOptions
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.geometry.Offset
import androidx.compose.ui.graphics.*
import androidx.compose.ui.graphics.drawscope.Stroke
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.text.input.KeyboardType
import androidx.compose.ui.unit.dp
import org.json.JSONArray
import org.json.JSONObject
import java.util.UUID
import kotlin.math.*
import kotlin.random.Random

data class Goal(val id: String, val name: String, val target: Int, val done: Int = 0)

private val palette = listOf(Color(0xFF7C4DFF), Color(0xFF00E5FF), Color(0xFFFF4081))

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent { MaterialTheme(colorScheme = darkColorScheme()) { Surface { TrackerScreen() } } }
    }
}

private fun load(c: Context): List<Goal> {
    val a = JSONArray(c.getSharedPreferences("t", 0).getString("goals", "[]"))
    return List(a.length()) {
        val o = a.getJSONObject(it)
        Goal(o.getString("id"), o.getString("name"), o.getInt("target"), o.getInt("done"))
    }
}

private fun save(c: Context, goals: List<Goal>) {
    val a = JSONArray()
    goals.forEach {
        a.put(JSONObject().put("id", it.id).put("name", it.name)
            .put("target", it.target).put("done", it.done))
    }
    c.getSharedPreferences("t", 0).edit().putString("goals", a.toString()).apply()
}

@Composable
fun TrackerScreen() {
    val context = LocalContext.current
    val goals = remember { mutableStateListOf<Goal>().apply { addAll(load(context)) } }
    var name by remember { mutableStateOf("") }
    var target by remember { mutableStateOf("") }
    var burst by remember { mutableIntStateOf(0) }

    Box(Modifier.fillMaxSize().safeDrawingPadding()) {
        Column(Modifier.padding(16.dp)) {
            Text("My Progress", style = MaterialTheme.typography.headlineMedium)
            OutlinedTextField(name, { name = it }, Modifier.fillMaxWidth(),
                label = { Text("Goal name") })
            OutlinedTextField(target, { target = it.filter(Char::isDigit) }, Modifier.fillMaxWidth(),
                label = { Text("Target") },
                keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Number))
            Button(onClick = {
                val t = target.toIntOrNull() ?: 0
                if (name.isNotBlank() && t > 0) {
                    goals.add(Goal(UUID.randomUUID().toString(), name.trim(), t))
                    save(context, goals)
                    name = ""; target = ""
                }
            }) { Text("Add goal") }

            LazyColumn(verticalArrangement = Arrangement.spacedBy(12.dp)) {
                items(goals, key = { it.id }) { g ->
                    fun change(delta: Int) {
                        val i = goals.indexOfFirst { it.id == g.id }
                        if (i < 0) return
                        val old = goals[i]
                        val new = old.copy(done = (old.done + delta).coerceIn(0, old.target))
                        goals[i] = new
                        if (new.done == new.target && old.done < old.target) burst++
                        save(context, goals)
                    }
                    Card(Modifier.fillMaxWidth().animateItem()) {
                        Row(Modifier.padding(16.dp), verticalAlignment = Alignment.CenterVertically) {
                            OrbitRing(g.done.toFloat() / g.target)
                            Spacer(Modifier.width(16.dp))
                            Column {
                                Text(g.name, style = MaterialTheme.typography.titleLarge)
                                Text("${g.done} / ${g.target}")
                                Row {
                                    TextButton({ change(-1) }) { Text("−1") }
                                    TextButton({ change(1) }) { Text("+1") }
                                    TextButton({ goals.removeAll { it.id == g.id }; save(context, goals) }) {
                                        Text("Delete")
                                    }
                                }
                            }
                        }
                    }
                }
            }
        }
        if (burst > 0) Confetti(burst)
    }
}

@Composable
fun OrbitRing(progress: Float) {
    val p by animateFloatAsState(
        progress, spring(Spring.DampingRatioMediumBouncy, Spring.StiffnessLow), label = "p")
    val pulse by rememberInfiniteTransition(label = "i").animateFloat(
        0.7f, 1.4f, infiniteRepeatable(tween(900), RepeatMode.Reverse), label = "pulse")

    Box(Modifier.size(90.dp), contentAlignment = Alignment.Center) {
        Canvas(Modifier.fillMaxSize().padding(8.dp)) {
            val w = 9.dp.toPx()
            drawCircle(Color.White.copy(alpha = 0.1f), style = Stroke(w))
            drawArc(Brush.sweepGradient(palette + palette.first()), -90f, 360f * p, false,
                style = Stroke(w, cap = StrokeCap.Round))
            val angle = Math.toRadians(360.0 * p - 90)
            val r = size.minDimension / 2
            val tip = center + Offset((cos(angle) * r).toFloat(), (sin(angle) * r).toFloat())
            drawCircle(palette[1].copy(alpha = 0.35f), w * pulse, tip)
            drawCircle(Color.White, w / 2, tip)
        }
        Text("${(p * 100).roundToInt().coerceIn(0, 100)}%")
    }
}

@Composable
fun Confetti(trigger: Int) {
    val time = remember { Animatable(1f) }
    LaunchedEffect(trigger) {
        time.snapTo(0f)
        time.animateTo(1f, tween(1600, easing = LinearEasing))
    }
    val bits = remember(trigger) {
        List(120) { Random.nextFloat() * 2 * PI.toFloat() to Random.nextFloat() }
    }
    Canvas(Modifier.fillMaxSize()) {
        val t = time.value
        if (t >= 1f) return@Canvas
        bits.forEachIndexed { i, (angle, speed) ->
            val d = (0.3f + speed) * size.width * 0.6f * t
            val pos = center + Offset(cos(angle) * d, sin(angle) * d + size.height * 0.4f * t * t)
            drawCircle(palette[i % 3].copy(alpha = 1f - t), 4.dp.toPx(), pos)
        }
    }
}
