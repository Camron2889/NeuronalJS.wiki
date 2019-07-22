An object that calculates solutions to the FitzHugh-Nagumo algorithm on a matrix.


Source: [https://github.com/Camron2889/NeuronalJS/blob/master/fhn-matrix.js fhn-matrix.js]

===Constructor===
{| class="wikitable"
!
!Description
|-
|'''neuronal.Color''' ( &#91;[https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number Number] ''r'', &#91;[https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number Number] ''g'', &#91;[https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number Number] ''b'', &#91[https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number Number] ''a''&#93; &#93; &#93; &#93; )
|Defaults: ''r''=0, ''g''=0, ''b''=0, ''a''=1. ''r'', ''g'', ''b'', and ''a'' must be between 0 and 1. 
|}

===Methods===
{| class="wikitable"
!
!Returns
!Description
|-
|''color''.'''set''' ( [https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number Number] ''r'', [https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number Number] ''g'', [https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number Number] ''b'', &#91; [https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number Number] ''a'' &#93; )
|[https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/undefined <code>undefined</code>]
|Sets ''color''&apos;s RGBA values. ''r'', ''g'', ''b'', and ''a'' are between 0 and 1. ''a'' defaults to 1.
|-
|''color''.'''clone''' ( )
|[[Color class|Color]] ''copy''
|Clones ''color''.
|-
|''color''.'''fromHsl''' ( [https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number Number] ''h'', [https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number Number] ''s'', [https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number Number] ''l'' )
|[https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/undefined <code>undefined</code>]
| Takes [https://en.wikipedia.org/wiki/HSL_and_HSV HSL] color values (between 0 and 1) and applies them to ''color''.
|-
|''color''.'''getHsl''' ( )
|[https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object Object] <br /> <code>{h, s, l}</code>
|Converts ''color''&apos;s RGB values to [https://en.wikipedia.org/wiki/HSL_and_HSV HSL] and returns an object with those values (between 0 and 1).
|-
|''color''.'''toHex''' ( )
|[https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String String] ''hexCode''
|Converts ''color''&apos;s RGB (ignoring A) values to a hex color code string.
|-
|''color''.'''toRgbaString''' ( )
|[https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String String] ''rgba''
|Formats ''color''&apos;s RGBA values into a CSS-compatible string.
|}

===Properties===

{| class="wikitable"
!
!Type
!Description
|-
|''color''.'''r'''
|[https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number Number]
|Red component (between 0 and 1).
|-
|''color''.'''g'''
|[https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number Number]
|Green component (between 0 and 1).
|-
|''color''.'''b'''
|[https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number Number]
|Blue component (between 0 and 1).
|-
|''color''.'''a'''
|[https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number Number]
|Alpha component (between 0 and 1).
|}