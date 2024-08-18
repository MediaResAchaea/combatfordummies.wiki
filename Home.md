**Pre-ramble**  
Learning how to fight in Achaea is a grueling affair. Some of this difficulty is just a product of Achaean combat being a set of overlapping complex systems that require trial and error, however there’s a steep cliff to even getting to a point where you can kill someone who’s just standing still in front of you. 

Modern Achaean combat is by and large a question of building a competent system, and wielding it against other people who have built a competent system. There are a few paragons of manual-ness out there, who cling to this life through an amazing game sense and intuition for the right thing to do. Even these people have automations, though, and generally they would be completely capable of automating an offense \- they just choose not to, for philosophical reasons.

There are several folks in Achaea who are happy to attempt to guide a newbie on the path to being a capable combatant, but no one has infinite time nor attention, and it gets rather exhausting explaining the same overly complicated concepts to a different novice every week, knowing it’s a 50/50 chance they’ll hit either the coding or the artefact wall and vanish into the abyss.

The intent of this guide is to provide a basic framework for building an offense for a single class, in a generic enough way that it could be used and expanded upon for others. I am writing this from the perspective of a dual-cutting (two scimitars) Runewarden, because it is the closest thing to a ‘generic’ class at Achaea that covers most of the core concepts and functions you might need to use to build an offense. 

It also hopes to give you a reasonable enough grounding in ‘okay practices’ for building things in Mudlet. I’m not nearly smart enough to lecture on ‘best practices’, but we’re not writing professional software here, so not shooting ourselves in the foot is the primary goal, and I’m going to do my best to avoid telling you to ‘draw the rest of the owl’.

**Disclaimer:** I’m not great at Runewarden, and have never really wrapped my head around the complexities of using it as a momentum class. I will cover affliction management, but I won’t go into depth on Runeblade management or how to lock as a Runewarden. Maybe someone who is better at that side of things will chime in. 

**Prerequisites:**  
This guide presumes that you are using Mudlet. Maybe someone will provide equivalents for Nexus, but I refuse to write js for free, sorry.

This guide does not require a curing system, though I would recommend Legacy or Orion.

You will also want to install the latest AK (https://www.dropbox.com/scl/fo/04ci9tq4rivks1r4oar37/ABxzEVpvvrBvjv9V4IYc2s0?rlkey=kyu53u5f96w5ra05xkkvujd3d\&dl=0), and Romaen’s Limb Counter ([https://github.com/27theo/limb](https://github.com/27theo/limb)).

**Mudlet Basics**

Mudlet uses Lua as its scripting language of choice, and this provides an extremely powerful and efficient base for doing just about anything you could want to. Its prevalence means that almost anything MUD-related you could want to do, has probably already been done. The fact that this is a full-fledged programming language, however, means that you can quickly spiral into far too much complexity. For the purposes of this guide, you only need to understand a handful of things about navigating Mudlet.

**Regex**

Regular expressions, usually called regex, are a way to define a pattern match in a concise and incredibly specific way. The most basic regex is to match on a single, specific word, for example:

`^kill$` would match on the input `kill`, but not on the input `kill Treyal`.

In this example, `^` represents the start of an input and `$` represents the end. If we changed our regex to simply `kill`, then any input that contains the word kill would match, including `kill Treyal` or `say Don’t kill me!`. It is a good practice to ensure your regex, wherever possible, is guarded against ‘greedy’ matches by using `^` and `$`. 

Another part of regex is a concept called a ‘capture group’. These are discrete parts of the captured regex which can then be manipulated in the future. These are accessed in Mudlet via `matches`, with the entire line being `matches[1]`. You denote a capture group in your regex by surrounding it in parentheses.

The starting points for all offenses is a targeting alias, so let’s start with the regex for one of these. 

`^t (\w+)$`

This regex checks that the first letter on an input is `t`. It then expects a space, and `\w` is the special regex identifier for ‘an alphanumeric character’. The `+` makes this a ‘greedy’ regex, which will match any number of alphanumerics as long as there’s no spaces or special characters between them. The wrapping `()` marks this as a capture group.

We’ll talk about how to actually use this capture group in the script portion of our alias in the next section. But, in this example case, if you did `t Treyal`, ‘Treyal’ would be returned by the capture group.

A common failure mode is to forget `^` and `$`. If we did that here, then the alias would match on *any* string that has a t, a space, and then more letters and/or numbers. For example, this would start matching on `chant Hello`.

An extremely useful resource for testing regex is [regex101.com](http://regex101.com).

**Common Mudlet Functions**

Functions are a way to package a set of actions into an easier syntax, and hide away all of the complex bits for the user. Mudlet (and Lua) has lots and lots of in-built functions, but for the purposes of this guide, we’ll only be using a handful. Functions always come in the form of: functionName(), with the parentheses being used to contain inputs (known formally as arguments).

**send()**

The send() command sends an input to the game, e.g. `send(“kill treyal”)` would send the command `kill treyal` identically to if you’d typed it into the input line and hit enter yourself. Sends will not activate other client-side aliases, but can activate server-side aliases (HELP ALIAS). You can use your server-side command separator to send multiple commands in one send().

**cecho()**

The cecho() command lets you echo text to the game window, and use colors. Colors are inclosed in \<\>, and an example is: `cecho(“<red>You’re gonna die!”)`

**Creating Aliases**

Client-side aliases allow you to input dynamic commands, and trigger an action or series of actions. While Mudlet allows you to define an alias as a simple ‘send this other command’, there’s not much point to use this when there’s so many richer options. 

An alias is composed of two parts: the pattern, and the script.

The pattern is the input that you are matching on, and is composed of regex, as described above.

The script is what the alias will do when it matches an input pattern. You can do all sorts of crazy things here, including change what you do depending on the exact input pattern.

As mentioned before, one of the first things to do as part of building an offense is to ensure that you have a targeting trigger. Using the regex from above `^t (\w+)$`, a typical basic targeting script looks like:

`target = matches[2]`  
`send(“settarget “ ..target)`  
`cecho(“\n<red>Targetting “ ..target..”!”)`

The first line makes the ‘target’ variable equal your (\\w+) capture group. If you used matches\[1\], it would instead match the full string, e.g. `t Treyal`

By default, variables in Mudlet are global, and thus can be called from anywhere else in Mudlet. There are ways to define local variables, but we’ll leave that for later.

The second line sends the settarget command to Achaea, in order to set your serverside target. Serverside targeting can be a bit wonky, but it’s a good fallback, and it’s a good practice to make it and your client-side target match. 

The last line just sends an echo to the game, calling out that we’ve changed targets. The \\n forces a newline, so that your echo is a bit more prominent.

You might notice that in the send and the cecho, we have some weird `..` characters around `target`. These are called concatenation operators, and the easiest way to think about them is that they tell the string to play nice with the variable we’re inserting. You’ll notice on the send, they’re only in front \- this is because we’re only appending this variable to the end of the string. On the cecho, we want to add our `!` at the end, so we have to wrap it on both sides. The other common gotcha with strings and variables is ensuring you leave a space\!

**Creating Triggers**

Triggers are how you track game state and react automatically to certain things. Similar to an alias, a trigger has two primary components. The first is the trigger line, of which there are several types. The most commonly used is ‘perl regex’, which functions identically to the alias input, except targeting lines that come from the game rather than your inputs. A standard perl regex trigger line might look like:

`^You have slain (\w+).$`

This would match on ‘You have slain Treyal.’, with matches\[2\] equating to Treyal.

The second is identical to the alias, and is the script window, which fires anytime the trigger line is matched. Let’s continue on our theme of a targeting alias, and assume you want to see if the person you just killed was actually your target\! In the script window for Triggers, you would put:

`if matches[2] == target then`  
`cecho(“\n<green>I have slain my target!”)`  
`elseif matches[2] == ‘Gaelyn’ then`  
	`cecho(“\n<yellow>Oops, you killed Gaelyn again instead.”)`  
`else`  
	`cecho(“\n<red>I have not slain my target!”)`  
`end`

We’re now getting into a slightly more complicated script, where we’re using an if statement to determine if particular criteria are true, and then performing an action dependent on the answer.   
`if matches[2] == target` checks to see if our second trigger match group `(\w+)` is equivalent to our current target variable. This is an important thing to keep in mind when writing scripts\! A single \= is an assignment, so `target = matches[2]` sets target to a specific thing. `target == matches[2]` is a comparison, and returns true if they match and false otherwise.

If the two variables match, then the first ‘then’ fires. If they don’t, then the next ‘elseif’ is valuated. Once you’ve exhausted elseifs, whatever’s under the else fires. Note: Only the first thing that is true will fire, but you can nest ifs to get significantly more complicated. You can also use and/or as well as ( ) to bucket conditions together. We’ll go into more detail later on.

**Creating Scripts**

Scripts are simultaneously the simplest and hardest part of this whole thing\! Many people get confused by scripts, because on their own, they don’t actually do anything.

There are two core usages for scripts in Mudlet, and this guide is only really going to make use of one of them. The two usages are:

1) Defining functions  
2) Running functions based on events.

“But, Treyal\! Isn’t that second one just what a trigger does\!?” 

No, dear reader, unfortunately not. When we talk about ‘events’ in the context of scripts, we most commonly mean ‘GMCP’ events. GMCP is a protocol that MUDs can use to communicate with MUD clients behind the scenes, sending special information in a way that a machine can parse but that a human can’t. Achaea has a pretty comprehensive set of information that can be received via GMCP \- most of it simply a machine-readable format for things like room contents, the afflictions you receive, etc. We’re not going to talk about event handling in the context of this guide, because by and large handling events is not necessary for a basic offense. 

Instead, we’re solely going to use scripts to define functions, which will serve as the heart of our offense. As mentioned before, functions are simply ways to call a series of commands, and to modify that series of commands through predefined ‘arguments’. You can always identify a function through the syntax of:

`function()`

Any relevant ‘arguments’ go within the parentheses, and are comma separated, e.g.

`function(foo, bar)`

Let’s convert our earlier targeting alias into a function\! To do so, we’ll first create a new script in Mudlet. Then, we’ll declare our function:

`function manualTarget()`  
`end`

Declaring a function is as simple as `function <nameOfFunction>`, and then closing the function with `end`. You’ll notice that the first word is lower-case and we capitalise the first letter of the second word. This is a stylistic choice called camelCase, and makes your code a bit easier to read, but it’s not mandatory. However, everything in lua *is* case sensitive, so keeping things consistent will make your life easier.

Now that we have our function declared, let’s fill out the body:

`function manualTarget()`  
 `target = matches[2]`  
 `send(“settarget “ ..target)`  
 `cecho(“\n<red>Targetting “ ..target..”!”)`  
`end`

Now, how do you use this function? You go back to your original alias, and remove the script body. In its place you simply put:

`manualTarget()`

This will run the commands in your defined function whenever the alias is activated. This is the simplest form of a function, without any arguments. Let’s go ahead and add an argument\! Back to your script window, we’re going to change two things:

`function manualTarget(badperson)`  
 `target = badperson`  
 `send(“settarget “ ..target)`  
 `cecho(“\n<red>Targetting “ ..target..”!”)`  
`end`

Now, we’ve given our function an argument of ‘badguy’, and we’re using that argument to populate our target variable. However, now our Alias is broken \- because we haven’t provided an argument when we call the function\! So, we return to the Alias definition and update it to:

`manualTarget(matches[2])`

Now, it will pass the `matches[2]` into the function as `badguy`. You’ve now created your first function with an argument\! Now, this argument is relatively redundant, but we’ll expand on how arguments can make functions far more powerful in a bit.

**Setting up AK**

AK comes with a Readme. Follow its instructions\! 

**Using AK**

AK tracks afflictions on a percentage chance basis on your target, using a table called affstrack.score. A score of 100, such as afftstrack.score.paralysis \== 100, means the opponent certainly has this affliction. A score of 50 means there’s a 50% chance of them having the affliction, based on what you’ve seen. Because cures cure a random affliction, if an opponent has multiple afflictions with the same cure, any cure will adjust the percentage basis appropriately across all afflictions. For example, asthma, clumsiness, and weariness are all cured by eating kelp. If an opponent has all three and eats kelp, the probability of all three becomes 66, as there is a ⅔ chance of them having any specific affliction.

In a partially automated offense, there are a few things you will end up relying on AK for:

1) Deciding what venom to give on an arbitrary attack  
2) Knowing when an enemy has shield or rebounding up  
3) Knowing when an enemy is in a vulnerable place for one of your kill conditions

We’ll go through all of these when we actually start building our offensive function.

**Using Romaen’s Limb Tracker**

Romaen’s limb tracker stores hits in a table lb\[target\].hits. Officially, out of the box, Romaen only supports damaged limbs, which the community calls ‘L2’ breaks. 

Quick note that in the distant past, affliction’s system names weren’t known, and so the community oftentimes came up with their own names. This is most confusing when it comes to svo, which called the three stages of limb damage: damaged, mangled, and mutilated. The actual system names are: broken, damaged, mangled for legs and arms, mildtrauma and serioustrama for torso, and damagedhead, mangledhead, and concussion for head.

The first level of limb breaks (e.g. brokenleftleg) are only given by abilities and venoms, and take a mending to cure. All other breaks require restoration salve applications. Restoration salves are a special class of cure, because there is a delay from the application to the actual cure, and during that delay \- no other salves can be applied. The cure evaluates at the *end* of that sequence, so if you apply a restoration salve to your legs, and then before the \~3.9s curing time, your opponent puts it into the damaged status \- the cure will still resolve, and the damaged limb will be downgraded to broken and a quick mending will fix it entirely. 

The appropriate usage of restoration salves, both in terms of pre-applying and withholding applies, is one of the most advanced defensive curing techniques in the game and I will not be covering it any further in this guide, since we’re focused on offensive scripting. One other important caveat with limb damage is that a broken torso is the only affliction that is not immediately noticeable when it occurs \- and thus must be predicted, or identified via DIAGNOSE.

**Types of offense**

* **Prep**  
  * Prep offenses focus on bringing an opponent to specific breakpoints, usually through bringing limbs right before the threshold of damage, and then triggering a series of damaged limbs into a kill condition.  
  * For a Runewarden, this is generally prepping both legs and an opponent’s torso. Once all three are prepped, you break both legs, the torso, and then impale into a disembowel. Oftentimes you will want to break an additional limb in order to extend salve timings and give you more space to pull off your kill condition.  
  * This works because restoration salves, which cure a damaged limb, take four seconds to actually cure. However, opponents can preemptively apply as the cure is evaluated at the end of that four second period, not the start.  
  * For example, if an opponent applies restoration to their legs, and then 3 seconds later, you bring that leg to the ‘damaged’ level (\>100 damage total), 1 second later it will be cured. However, if you bring the limb to damaged and then they apply restoration, it will take the full four seconds.  
* **Momentum**  
  * Momentum relies on maintaining a high rate of afflictions, either unique to your class or generic ‘locking’ afflictions.   
  * The classic example of a momentum class is the Serpent, who will use a combination of doublestabbing venoms and hypnosis to achieve a ‘full lock’. A basic ‘true lock’ consists of: Asthma, Paralysis, Slickness, Anorexia, and Impatience. These afflictions together prevent any normal curing. However, most classes have an active or passive cure which can break a lock. The most widespread of these is ‘fitness’, which cures asthma. All actives have a counter, in the case of fitness it’s weariness. Most passive cures heal a random affliction on a set cadence. All passive cures will heal voyria first if it is present.  
* **Hybrid**  
  * Many classes, especially modern ones, use a combination of prep and momentum and have multiple killpaths to leverage.

**Building an offense**

Let’s get started on building our first offense. I use a rough boilerplate template for all of my offenses, which I’m going to walk through. Then we’ll talk through the supporting functions that you’ll use in your offensive script. The full script is available [here](https://gist.github.com/MediaResAchaea/7f3044340d957058d476154721e81846).

```lua
function runeDwcAttack(lmb, strat)

preparePrepend()

local queue = 'queue addclearfull free '  
local sep = '/'  
local prepend = string.gsub(treyal.prepend, '%^', sep)  
local affs = affstrack.score  
local route = strat or 'preset'

local attackType = attackType or 'dsl '  
local venomType = venomType or ''

local tert = ''  
local engage = sep..'engage ' ..target..sep

local venomOne, venomTwo = '', ''

if lmb == 'none' then  
lmb = ''  
end

venomOne, venomTwo = nextTwoAffs(affstrack.score, venomStack)

venomOne = affConversion[venomOne]  
venomTwo = affConversion[venomTwo]

if route == 'preset' then  
   attackType = 'dsl '  
   venomType = venomOne.. ' ' ..venomTwo  
end

-- Undercut if limbs are fucked  
if (lmb == 'left leg' or lmb == 'right leg') then

  if (isPrepped(lmb, underDam) or lb[target].hits[lmb] >= 90) -- Undercut always breaks over 90 per classlead  
  and lb[target].hits[lmb] <= 100 and affs.prone == 0 then  
  
   attackType = 'undercut '  
   venomType = ''  
   prepend = string.gsub(prepend, "scimitar570168", "battleaxe43463")  
   Legacy.bigEcho("UNDERCUTTING!", "blue")  
   timeframe('undercut',0,4)

  elseif affs.prone == 100  
  and isPrepped(lmb, dslDam) and not isPrepped(lmb, jabDam) then  
   attackType = 'dsl '  
   if enClass == 'Monk' or enClass == 'Tekura' or enClass == 'Shikudo' then  
   venomType = 'epteth epteth'  
   end  
   undercut = false  
   
  elseif affs.prone == 0 and isPrepped(lmb, dslDam) and not isPrepped(lmb, jabDam) then  
   attackType = 'jab '  
   venomType = venomOne

end  
end

-- Don't worry about routes if they're prone  
if affstrack.impale == 'Me' then  
   attackType = 'disembowel '  
   lmb = ''  
   venomType = ''  
elseif route == 'impale' then  
   attackType = 'impale '  
   lmb = ''  
   venomType = ''  
   tert = sep..'intimidate ' ..target  
   Legacy.bigEcho("F FOR FURY", "green", "red")  
end

if route == 'bisect' then  
  attackType = 'bisect '  
  lmb = ''  
  venomType = ''  
  prepend = string.gsub(prepend, "scimitar570168", "battleaxe43463")  
end

if ak.defs.shield or ak.defs.rebounding then  
   attackType = 'razeslash '  
   venomType = venomOne
end

-- Create attack!  
send("alias set pk " ..prepend..attackType..target.." "..lmb.." "..venomType..engage..tert, false)

return queue..'pk'  
end
```

**Queueing**

**Killpaths**

**Venom and attack selection**

**Defensive affs (Clumsiness, Lethargy, Weariness)**

**Defensive prep (pocket leg)**
