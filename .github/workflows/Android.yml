package com.example.hopdash

import android.content.Context
import android.graphics.Canvas
import android.graphics.Color
import android.graphics.Paint
import android.view.MotionEvent
import android.view.View
import kotlin.math.floor

class GameView(context: Context) : View(context) {
    private var stage = 0
    private var level = Levels.all[0]
    private val width0 get() = level[0].length
    private val coins = mutableSetOf<Pair<Int, Int>>()
    private val paint = Paint(Paint.ANTI_ALIAS_FLAG)

    private var x = 2f
    private var y = 7f
    private var vy = 0f
    private var facing = 1f
    private var dashTime = 0f
    private var canDash = true
    private var grounded = false
    private var won = false
    private var last = 0L
    private val held = BooleanArray(4) // left, right, dash, jump
    private val labels = listOf("◀", "▶", "DASH", "JUMP")

    init { reset() }

    private fun reset() {
        x = 2f; y = 7f; vy = 0f; dashTime = 0f; won = false
        coins.clear()
        level.forEachIndexed { r, row ->
            row.forEachIndexed { c, t -> if (t == 'o') coins.add(c to r) }
        }
    }

    private fun tile(c: Int, r: Int): Char = when {
        c < 0 || c >= width0 -> '#'
        r < 0 || r >= level.size -> ' '
        else -> level[r][c]
    }

    private fun hits(px: Float, py: Float, type: Char): Boolean {
        for (r in floor(py).toInt()..floor(py + 0.89f).toInt())
            for (c in floor(px).toInt()..floor(px + 0.69f).toInt())
                if (tile(c, r) == type) return true
        return false
    }

    private fun update(dt: Float) {
        if (won) return
        var vx = 0f
        if (held[0]) { vx = -6f; facing = -1f }
        if (held[1]) { vx = 6f; facing = 1f }

        vy = minOf(vy + 35f * dt, 18f)
        if (dashTime > 0f) { dashTime -= dt; vx = 16f * facing; vy = 0f }

        val nx = x + vx * dt
        if (!hits(nx, y, '#')) x = nx

        val ny = y + vy * dt
        grounded = false
        if (!hits(x, ny, '#')) y = ny
        else {
            if (vy > 0f) { grounded = true; canDash = true; y = floor(ny + 0.9f) - 0.9f }
            vy = 0f
        }

        coins.removeAll { (c, r) -> c + 0.5f in x..x + 0.7f && r + 0.5f in y..y + 0.9f }
        if (hits(x, y, 'G')) won = true
        if (y > level.size || hits(x, y, '^')) reset()
    }

    private fun press(i: Int) {
        if (won) return
        if (i == 3 && grounded) vy = -13f
        if (i == 2 && canDash) { dashTime = 0.15f; canDash = false }
    }

    override fun onTouchEvent(e: MotionEvent): Boolean {
        val before = held.copyOf()
        held.fill(false)
        val action = e.actionMasked
        for (i in 0 until e.pointerCount) {
            val lifted = action == MotionEvent.ACTION_UP || action == MotionEvent.ACTION_CANCEL ||
                (action == MotionEvent.ACTION_POINTER_UP && i == e.actionIndex)
            if (lifted || e.getY(i) < height * 0.6f) continue
            held[(e.getX(i) / width * 4).toInt().coerceIn(0, 3)] = true
        }
        for (i in 0..3) if (held[i] && !before[i]) press(i)
        if (won && action == MotionEvent.ACTION_DOWN) {
            stage = (stage + 1) % Levels.all.size
            level = Levels.all[stage]
            reset()
        }
        return true
    }

    override fun onDraw(canvas: Canvas) {
        val now = System.nanoTime()
        if (last != 0L) update(minOf((now - last) / 1e9f, 1f / 30f))
        last = now

        val s = height / level.size.toFloat()
        val cam = (x * s - width / 3f).coerceIn(0f, maxOf(0f, width0 * s - width))
        canvas.drawColor(Color.rgb(135, 206, 235))

        level.forEachIndexed { r, row ->
            row.forEachIndexed { c, t ->
                val l = c * s - cam
                val top = r * s
                when (t) {
                    '#' -> box(canvas, l, top, s, s, Color.rgb(90, 140, 60))
                    '^' -> box(canvas, l + s * .1f, top + s * .5f, s * .8f, s * .5f, Color.RED)
                    'G' -> box(canvas, l + s * .3f, top - s, s * .4f, s * 2, Color.MAGENTA)
                }
            }
        }
        paint.color = Color.YELLOW
        for ((c, r) in coins) canvas.drawCircle((c + .5f) * s - cam, (r + .5f) * s, s * .25f, paint)

        box(canvas, x * s - cam, y * s, s * .7f, s * .9f, Color.rgb(255, 120, 0))
        box(canvas, x * s - cam + s * (if (facing > 0) .45f else .1f), y * s + s * .2f,
            s * .15f, s * .2f, Color.BLACK)

        paint.textAlign = Paint.Align.CENTER
        paint.textSize = s * .6f
        labels.forEachIndexed { i, label ->
            paint.color = Color.argb(if (held[i]) 200 else 110, 255, 255, 255)
            canvas.drawText(label, width * (i + .5f) / 4, height - s * .4f, paint)
        }
        paint.color = Color.BLACK
        canvas.drawText("Coins left: ${coins.size}", width / 2f, s, paint)
        if (won) canvas.drawText("Level ${stage + 1} clear! Tap to continue", width / 2f, height / 2f, paint)

        postInvalidateOnAnimation()
    }

    private fun box(c: Canvas, l: Float, t: Float, w: Float, h: Float, color: Int) {
        paint.color = color
        c.drawRect(l, t, l + w, t + h, paint)
    }
}
