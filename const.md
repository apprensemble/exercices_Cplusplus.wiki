# les différentes utilisations de const

>##règle d'évaluation du mot clé const
En dehors du cas décrit dans la partie orienté objet const s'applique à tout ce qui se trouve à sa gauche à moins qu'il n'y ai rien a gauche et dans ce cas cela s'applique à ce qui se trouve à sa droite.

>##signification du mot clé const
C'est un accord entre le compilateur et le programmeur indiquant que ce qui est ciblé par const ne changera pas.
Le compilateur est garant de cette promesse.

## déclarer des constantes

### valeur constante
```C
const int valeurConstante = 1;
```
> déclare que valeurConstante est un entier constant. En clair valeurConstante restera à 1 jusqu'au bout du programme.

##### en cas de non respect de la promesse :
```C
essai_const.cpp: In function 'int main()':                                                    
essai_const.cpp:13:12: error: assignment of read-only variable 'valeurConstante' 
valeurConstante = 2;
                ^                    
```
#### valeur d'affectation
```C
const int * pointeurVariableVersValeurConstante;
int const * pointeurVariableVersValeurConstanteAussi;
```
> ces deux déclarations sont équivalentes et indiquent que ces pointeurs sont variable mais que la valeur pointé est constante tel que le décrit la règle au dessus, *const s'applique à int*.

### pointeur constant
```C
int * const pointeurConstant;
```
> dans cette déclaration const s'applique à *; Le pointeur est donc constant mais la valeur vers laquelle il pointe est variable.

#### en cas de non respect de la promesse :
```C
int main() {
  int adresseInt = 1;
  int adresseInt2 = 2;
  int * const pointeurConstant = &adresseInt;
  pointeurConstant = &adresseInt2;
}
```
```$ c++ essai_const.cpp```
```C
essai_const.cpp: In function 'int main()':                                                    
essai_const.cpp:38:14: error: assignment of read-only variable 'pointeurConstant'                   
   pointeurConstant = &adresseInt2;                                                                
                    ^
```
#### valeur de retour d'une fonction

Il arrive parfois que l'on renvoie une constante en retour, comme par exemple une chaine de caractère.
```C
char* renvoieChaine() {
  return "c'est un texte, un long texte";
}
```
> en cas de tentative de changement de cette chaine de retour on doit obtenir un segfault plus ou moins dure à idenfier à l'execution du programme.

En ajoutant simplement const devant char on demande au compilateur de veiller à ce que la valeur ne soit pas changée :
```C
const char* renvoieChaine() {
  return "c'est un texte, un long texte";
}
```
```$ c++ essai_const.cpp```
```C
essai_const.cpp:44:18: error: assignment of read-only location '*(renvoieChaine() + 1u)'          
   renvoieChaine()[1] = 'i';                                                                      
                      ^
```

#### valeur en paramètre d'une fonction
**A présent ça devient plus artistique**

En C il y a trois types de variables :

1. automatiques : c'est à dire celles de la pile. Grosso modo alloué désallouées automatiquement et locales à la fonction.
2. manuelles : celles du tas. Allouées manuellement via malloc.
3. statiques : hmmm...Disons qu'elles sont locales à un fichier ou une fonction et residentes même à la sortie de la fonction.

lorsque l'on appelle une fonction avec un parametre, c'est une variable automatique contenant la copie du parametre qui est créée. Cette copie sera détruite à la sortie de la fonction. 

**To be continue / il est tard**

### utilisation de const en orienté objet

## exemple réunissant toute les formes citées

```C
const int* const maMethode(const int* const&) const;
```

```C
int main() {

}
```

[inspiré de](http://duramecho.com/ComputerInformation/WhyHowCppConst.html)
