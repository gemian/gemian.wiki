# Keyboard Mappings

For full details of all available keyboard maps for different layouts see full config files:
* [gemini](https://github.com/gemian/xkeyboard-config/blob/buster/symbols/planet_vndr/gemini)
* [cosmo](https://github.com/gemian/xkeyboard-config/blob/buster/symbols/planet_vndr/cosmo)

## Non-latin characters

For keyboard that have both Latin and native characters you pick your language variant, eg for Gemini Russia (Cyrillic) or Cosmo Japanese (Kana):
```
setxkbmap -model planetgemini -layout ru
setxkbmap -model planetcosmo -layout jp
```

You then have two groups working with simultaneous pressing of both left and right shift keys being how you swap between which is the active group. 

## Extra keys

Some useful to know extra keys defined above those printed on the keys. UK|GB, US & IE layout have the following:

| Key | Name | Gemini PDA  | Cosmo Communicator |
| --- | ---- | ------------- | ------------- |
| F1-F10 | Function Keys | Fn+Shift+1 - 10 | Fn+Shift+1 - 10 |
| Ω | Greek OMEGA | Fn+Shift+Q | Fn+Shift+Q |
| Ł | L stroke | Fn+Shift+W | Fn+Shift+W |
| ™ | Trademark | Fn+Shift+E | Fn+Shift+E |
| ® | Registered | Fn+Shift+R | Fn+Shift+R |
| ¥ | Yen | Fn+Shift+T | Fn+Shift+T |
| → | Right Arrow | Fn+Shift+Y | Fn+Shift+Y |
| ← | Left Arrow | Fn+y | Fn+y |
| ↑ | Up Arrow | Fn+Shift+U | Fn+Shift+U |
| ↓ | Down Arrow | Fn+u | Fn+u |
| ± | Plus Minus | Fn+Shift+I | Fn+Shift+I |
| Ø | Ooblique | Fn+Shift+O | Fn+Shift+O |
| Þ | Thorn | Fn+Shift+P | Fn+Shift+P |
| Æ | AE | Fn+Shift+A | Fn+Shift+A |
| § | Section | Fn+Shift+S | Fn+Shift+S |
| ß | S Sharp | Fn+s | Fn+s |
| Ð | ETH | Fn+Shift+D | Fn+Shift+D |
| ª | Ord Feminine | Fn+Shift+F | Fn+Shift+F |
| Ŋ | ENG | Fn+Shift+G | Fn+Shift+G |
| ŋ | eng | Fn+g | Fn+g |
| ° | Degree | Fn+Shift+K | Fn+Shift+K |
| ÷ | Division | Fn+h | Fn+h |
| « | Guillemot Left | Fn+z | Fn+z |
| » | Guillemot Right | Fn+x | Fn+x |
| © | Copyright | Fn+Shift+C | Fn+Shift+C |
| ‘ | Left Single Quote | Fn+Shift+V | Fn+Shift+V |
| ’ | Right Single Quote | Fn+Shift+B |  |
| ¡ | Exclaim Down | Fn+Shift+n |  |
| ☺ | U263A | Fn+. | Fn+. |
| × | Multiply | Fn+Shift+, | Fn+Shift+, |

Some keys change the next key pressed:

| Key | Name | Gemini PDA  | Cosmo Communicator |
| --- | ---- | ------------- | ------------- |
| äëïöüÿẅẗḧẍ | Dead Diaeresis | Fn+Shift+H [key] | Fn+Shift+H [key] |
| âêîôûŷŵŝĝĥĵẑĉ | Dead Circumflex | Fn+Shift+J [key] | Fn+Shift+J [key] |
| ǎěǐǒǔřťšďǧȟǰǩľžčň | Dead Caron | Fn+Shift+L [key] | Fn+Shift+L [key] |
| áéíóúýẃéŕṕśǵjḱĺźćńḿ | Dead Acute | Fn+Shift+' [key] | Fn+Shift+' [key] |
| ạẹịọụỵẉṛṭọṣḍḥḳḷẓṿḅṇṃ | Dead Below | Fn+Shift+Z [key] | Fn+Shift+Z [key] |
| ȧėıȯẏẇṙṫṗṡḋḟġḣȷŀżẋċḃṅṁ | Dead Above | Fn+Shift+X [key] | Fn+Shift+X [key] |
| àèìòùỹ | Dead Grave | Fn+Shift+M [key] | Fn+Shift+M [key] |
| ãẽĩõũỹ | Dead Tilde | Fn+Shift+. [key] | Fn+Shift+. [key] |

Dead indicates that nothing is printed until the next character is typed which will then be modified to apply the modification. Some can also be added together eg: Fn+Shift+H Fn+Shift+' u => ǘ