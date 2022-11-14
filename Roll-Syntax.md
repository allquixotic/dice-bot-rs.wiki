# Roll Bot Commands

## Prefixes

To make the bot read your message, you have to start your message with a "prefix" it recognizes. 

The valid prefixes are **?** and **,**

**Both prefixes do the same thing. It's just a stylistic preference.**

## roll

### Traditional Style

* **?roll 1d10** - this rolls a number between 1 and 10.
* **?roll 1d10 1d10** - this rolls a number between 1 and 10 twice, and prints both numbers.
* **?roll 1d10+1** - this rolls a number between 1 and 10, then adds 1 to the result.
* **?roll 2d10+1** - this rolls a number between 1 and 10, twice, then adds 1 **once** to the total. This is *NOT* the same as **?roll 1d10+1 1d10+1**. The maximum number you can get with this command is **21** (10 + 10 + 1).
* **?roll 1d10+1 1d10+1** - this rolls a number between 1 and 10, adds 1 to *each number rolled*, then sums up the two subtotals. The maximum number you can get with this command is **22** (10 + 1 + 10 + 1).

**Valid** syntactical variations to Traditional Style:
* Using capital letters. **?ROLL 1d10**, **?RoLl 1D10**, **?roll 1d10 2D20** are all valid and work as you expect.
* Putting a space between a dice expression and a + or - number is considered the same as if the space were not there. So **?roll 1d10 +1** is equivalent to **?roll 1d10+1**.
* Omitting the "1" in front of "d". So, **?roll d10** is the same thing as **?roll 1d10**.

### Simplified Style

For simplified style, it is assumed that you want a d20 die. If you don't want a d20, you need to use Traditional Style or the **ten** command for d10.

* **?roll** - this rolls a number between 1 and 20 and prints it.
* **?roll+1** - this rolls a number between 1 and 20, adds 1, then prints the total.
* **?roll2** - this rolls *two* numbers between 1 and 20 and prints them separately. Feel free to substitute "2" with any number: 3, 17, etc.
* **?roll2+1** - this rolls a number between 1 and 20, twice, and adds 1 **to each of the two numbers**. This is equivalent to the traditional **?roll 1d20+1 1d20+1**. There is currently **no way** to roll more than one die and add the modifier to *just one of the die* using the simplified style. If you need this, try, for example, **?roll 1d20 1d20+1** in traditional style.

**Valid** syntactical variations to Simplified Style:

* Adding a space after "roll". So, **?roll +2** is the same thing as **?roll+2**.
* Capital letters -- same as traditional style.

## ten

### Traditional Style

For the Traditional Style, the **ten** command is identical to the **roll** command in every way.

### Simplified Style

For simplified style, it is assumed that you want a d10 die. If you don't want a d10, you need to use Traditional Style or the **roll** command for d20. The syntax is the same as the simplified roll command.

# Spoilerific Rolls

For rolls that have the result hidden with a Discord spoiler tag (you have to click the blacked out text to see the result), use either `?rollsp` or `?tensp`. The `sp` stands for "spoiler". The behavior of these commands is identical to `?roll` and `?ten` other than spoilering the result.

# Test Bot

Sometimes I run a "test bot" for a limited period of time, while a new version of the bot is in beta testing. If I'm running a beta test and you have access to servers where my bot is running, the **prefix** to invoke the beta test bot is usually **(**. So to roll you would need to type **(roll 1d10** or similar.