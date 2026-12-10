# Malayalam Tools

Set of tools I found/created for doing works in wiki projects, etc.

## [sanitize.py](sanitize.py)
Reorders the characters that gets jumpled in Sayahna's PDFs which are produced by Ithal

Eg:

**Input:**

	“ഏകദശശതസഹസ്രായുതലക്ഷപ്രയുതേകാടയഃ ക്രമശഃ |
	അബുൎ ദമബ്ജം ഖവൎ നിഖവൎ മഹാപത്മശംകവസ്തസ്മാൽ ||
	ജലധിശ്ചാന്ത്യം മദ്ധ്യം പരാദ്ധൎമിതി ദശഗുേണാത്തരാസ്സംജ്ഞാഃ |
	സംഖ്യായാ സ്ഥാനാനാം വ്യവഹാരാത്ഥൎ ം കൃരാഃ പൂർൈവഃ

**Output:**

	"ഏകദശശതസഹസ്രായുതലക്ഷപ്രയുതേകാടയഃ ക്രമശഃ |
	അൎബു ദമബ്ജം ഖൎവ നിഖൎവ മഹാപത്മശംകവസ്തസ്മാൽ ||
	ജലധിശ്ചാന്ത്യം മദ്ധ്യം പരാദ്ധൎമിതി ദശഗുണോത്തരാസ്സംജ്ഞാഃ |
	സംഖ്യായാ സ്ഥാനാനാം വ്യവഹാരാൎത്ഥം കൃരാഃ പൂർവൈഃ

It uses regex to find unusual combinations of vowels and consonents and reorders them.
It also substitutes some special characters like stylyzed quotes with regular ones.
Removes all ZWNJ and ZWJ.
It doesn't use actual dictionary, hence there maybe false positives or spelling mistakes.