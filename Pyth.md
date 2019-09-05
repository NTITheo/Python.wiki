Pythintro



Variabels

 camelCase 

# operator

= tilldelingsoperator   variable = värde

# datatyper 

string "förkortningen för sträng är str" behäver dubbel eller enkel fnuttar ord123x99xyz alla tecken noterat med dubbelfnuttar eller enkelfnuttar
   "firstName"
integer heltal förkortning int
booleah boolesk, sant eller falskt förkortning bool

fel

undantags då man kör

syntaxerror skrivfel

funktion utmärkes med dubbelfnuttar
print(firstName, middleName, lastName)

print(firstName.swapcase())

#print(f"{firstName[0:3].lower()}{lastName[0:3].lower()}19")
#userName = "firstName[0:3].lower()lastName[0:3].lower()19"

userName = firstName[0:3].lower()
userName += lastName[0:3].lower()
userName += "19"

print(userName)






#tecken = """()parenteser 
#[] hakparanteser , 
#{} måsvingar" 
#: kolon 
#; semikolon 
#, komma 
#\" dubbelfnutt, 
#\' enkelfnutt"""

#print(tecken[13:200])
sträng funktioner punkt efter funktion