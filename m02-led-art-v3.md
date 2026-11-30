# Mission 2: LED Art

## Step 1 @showdialog
Welcome back, coder!<br>
<br>
Your Micro:Bit has **25 LED lights** in a 5 × 5 grid. In this mission you'll turn them into a pixel-art canvas. You will:<br>
<br>
⭐ draw your own picture<br>
⭐ make it move like a cartoon<br>
⭐ make the screen sparkle when you shake it<br>
<br>
Keep this panel open and press the arrow to move through the steps.

## Step 2 — your first picture

Everyone starts with a heart. You're going to pick something else!

---

1. From ``||basic:basic||``, drag ``||basic:show icon||`` into ``||basic:on start||``.<br>
2. Click the picture on the block and choose any icon **except** the heart.

```blocks
basic.showIcon(IconNames.Duck)
```

## Step 3 — draw your own pixel art

Icons are fun, but artists draw their own. Each square on ``||basic:show leds||`` is one light.

---

1. From ``||basic:basic||``, drag ``||basic:pause||`` under ``||basic:show icon||`` and set it to **1000** (that's 1 second).<br>
2. From ``||basic:basic||``, drag ``||basic:show leds||`` under ``||basic:pause||``.<br>
3. Click the squares to switch lights on. Click again to switch them off. Draw a face, your initial, a pet, anything you like!

```blocks
basic.showIcon(IconNames.Duck)
// @highlight
basic.pause(1000)
// @highlight
basic.showLeds(`
    . # . # .
    . # . # .
    . . . . .
    # . . . #
    . # # # .
    `)
```

## Step 4 @showdialog
**How cartoons work**<br>
<br>
A cartoon is just pictures shown quickly, one after another. Each picture is called a **frame**.<br>
<br>
Next you'll make a robot do jumping jacks using two frames: arms **down**, then arms **up**.

## Step 5 — frame 1 and frame 2

Let's draw the two frames of the animation.

---

1. From ``||input:input||``, drag out ``||input:on button [A] pressed||``.<br>
2. From ``||basic:basic||``, drop **two** ``||basic:show leds||`` blocks inside it.<br>
3. Draw arms **down** in the first one and arms **up** in the second. (Or invent your own two frames!)

```blocks
input.onButtonPressed(Button.A, function () {
    basic.showLeds(`
        . . # . .
        . # # # .
        # . # . #
        . # . # .
        . # . # .
        `)
    basic.showLeds(`
        # . # . #
        . # # # .
        . . # . .
        . # . # .
        # . . . #
        `)
})
```

## Step 6 — keep it moving with a loop

Press **A** in the simulator. Blink and you'll miss it! A **loop** repeats code for us.

---

1. From ``||loops:loops||``, drag ``||loops:repeat [4] times||`` into ``||input:on button [A] pressed||``.<br>
2. Move both ``||basic:show leds||`` blocks **inside** the repeat block.<br>
3. Change **4** to **6**.

```blocks
input.onButtonPressed(Button.A, function () {
    // @highlight
    for (let index = 0; index < 6; index++) {
        basic.showLeds(`
            . . # . .
            . # # # .
            # . # . #
            . # . # .
            . # . # .
            `)
        basic.showLeds(`
            # . # . #
            . # # # .
            . . # . .
            . # . # .
            # . . . #
            `)
    }
})
```

## Step 7 — slow motion

A ``||basic:pause||`` holds each frame on the screen for longer.

---

1. From ``||basic:basic||``, drag ``||basic:pause||`` under the **first** ``||basic:show leds||`` and set it to **200**.<br>
2. Do the same under the **second** ``||basic:show leds||``.<br>
3. Press **A**. Then try **50** and **800**. Which looks best?

```blocks
input.onButtonPressed(Button.A, function () {
    for (let index = 0; index < 6; index++) {
        basic.showLeds(`
            . . # . .
            . # # # .
            # . # . #
            . # . # .
            . # . # .
            `)
        // @highlight
        basic.pause(200)
        basic.showLeds(`
            # . # . #
            . # # # .
            . . # . .
            . # . # .
            # . . . #
            `)
        // @highlight
        basic.pause(200)
    }
})
```

## Step 8 @showdialog
**Every light has an address**<br>
<br>
**x** counts **across**, from 0 on the left to 4 on the right.<br>
**y** counts **down**, from 0 at the top to 4 at the bottom.<br>
<br>
Top-left is **x 0, y 0**. Bottom-right is **x 4, y 4**.<br>
Can you work out the middle light? It's **x 2, y 2**.

## Step 9 — light one pixel

Now let's switch on one light using its address.

---

1. From ``||input:input||``, drag out ``||input:on shake||``.<br>
2. From ``||basic:basic||``, drop ``||basic:clear screen||`` inside it. (Click **more** under Basic to find it.)<br>
3. From ``||led:led||``, drag ``||led:plot x [0] y [0]||`` under ``||basic:clear screen||``. Set x to **2** and y to **2**.<br>
4. Press the **SHAKE** button on the simulator.

```blocks
input.onGesture(Gesture.Shake, function () {
    basic.clearScreen()
    led.plot(2, 2)
})
```

## Step 10 — sparkles!

One light is boring. Let the Micro:Bit pick **random** addresses instead.

---

1. From ``||math:math||``, drag ``||math:pick random [0] to [10]||`` into the **x** slot. Change **10** to **4**.<br>
2. Do the same for the **y** slot.<br>
3. From ``||loops:loops||``, wrap ``||led:plot x y||`` in ``||loops:repeat [4] times||`` and change **4** to **15**.<br>
4. Add a ``||basic:pause||`` of **100** under ``||led:plot x y||``, inside the loop.<br>
5. Shake the simulator!

```blocks
input.onGesture(Gesture.Shake, function () {
    basic.clearScreen()
    // @highlight
    for (let index = 0; index < 15; index++) {
        // @highlight
        led.plot(randint(0, 4), randint(0, 4))
        // @highlight
        basic.pause(100)
    }
})
```

## Step 11 @showdialog
**Bonus challenges (optional)**<br>
<br>
🎨 Add a **third frame** to your animation.<br>
🎨 Swap ``||led:plot x y||`` for ``||led:toggle x y||``. What changes?<br>
🎨 Put ``||led:set brightness||`` at the top of **on shake** and set it to **40** for a soft twinkle.<br>
🎨 Turn your animation into a tiny story: a rocket launching, a flower growing, a fish swimming.<br>
<br>
When you're ready, press the arrow to unlock your mission code.

## Step 12 — unlock your code (part 1)

Time to get your **mission code**. This time we'll use **both buttons together**.

---

1. From ``||input:input||``, drag out ``||input:on button [A] pressed||``. Click **[A]** and change it to **[A+B]**.<br>
2. From ``||basic:basic||``, drop ``||basic:show number||`` inside it.<br>
3. From ``||math:math||``, drag the ``||math:[0] + [0]||`` block onto the **0** in ``||basic:show number||``.

```blocks
input.onButtonPressed(Button.AB, function () {
    basic.showNumber(0 + 0)
})
```

## Step 13 — unlock your code (part 2)

Mission 1 used adding. Mission 2 adds **multiplying** too!

---

1. From ``||math:math||``, drag the ``||math:[0] × [0]||`` block into the **first** slot of the **+** block.<br>
2. In the first slot of **×**, type your *code* from the **RAD Labs** guide.<br>
3. In the second slot of **×**, type **1**.<br>
4. In the last slot of **+**, type **3**.<br>
<br>
Your blocks should read: **(your code × 1) + 3**

```blocks
input.onButtonPressed(Button.AB, function () {
    basic.showNumber(0 * 1 + 3)
})
```

## Step 14 @showhint
Press **A+B** in the simulator. The number that scrolls is your new code. Type it on **RAD Labs** to finish the mission.<br>
<br>
Then show off your art: press **A** to dance and **shake** to sparkle!