### Make sure vocabulary is imported 

First, make sure you have imported the phonetic alphabet vocabulary words into Dragon's Vocabulary Editor. The vocabulary files are all located in `~/voicecode/commando/user/*.xml`. Furthermore, all the vocabulary files are auto-generated from your settings - if you change the name of a phonetic alphabet letter, it will be updated in these xml files. After any major changes, you should delete all vocabulary words from dragon, and reimport from these files.

### ROOTS:

```coffeescript
a: arch
b: brov
c: char
d: dell
e: etch
f: fomp
g: goof
h: hark
i: ice
j: jinks
k: koop
l: lug
m: mowsh
n: nerb
o: ork
p: pooch
q: quash
r: rosh
s: souk
t: teek
u: unks
v: verge
w: womp
x: trex
y: yang
z: zooch
```
To insert a single letter you just speak the root, so to get the letter “m” you would just say “mowsh”, or “t” would be “teek”

However, when mixed in with lots of other words recognition accuracy is increased by adding a suffix to each single letter to help it be more easily distinguished.

To make a single letter within the context of other words you add the disambiguation suffix: “ling” to the root. So to get the letter “m” you would say “mowshling”, or “t” would be “teekling”. 

To get two letters in a row you do not need the “ling”. So to get “tx”, you would say “teek trex”. Each of these root prefixes was painstakingly chosen to get reliable and conflict free results that are never ambiguous or mistaken for English words. For these root prefixes, reliability was emphasized over speed and ease of speaking.

To get three or more letters in a row you just speak all letters in a row, so to say: “gif”, you would say “goof ice fomp”. Don’t worry, after a little use these become very easy to memorize and spell with.

To get an uppercase letter you add the prefix "sky", so "A" would be "sky arch".

Check out a video demo of spelling with the phonetic alphabet here: https://youtu.be/Uv4fCSV9H7g

### Customization

All the names of the phonetic alphabet letters, and even the prefix for capitalization, and the suffix for better recognition are all configurable. You can see the defaults in `~/voicecode/commando/config/default/settings.coffee` and they can be overridden in a similar way to any other settings.