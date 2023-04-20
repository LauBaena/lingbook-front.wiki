# Documentació sobre ús del Git

## Pujar última feina feta de la branca de treball local al repository

Ens situem al terminal del SO o al terminal de l'IDE. Si estem al del SO, ens situem al directori del projecte, si no no caldrà, perquè el terminal de l'IDE ja hi està situat.

**Per pujar la feina feta, primer caldrà fer commit de la feina feta a la branca de treball local (si no, els canvis no seran tinguts en compte al fer push).**

1. **Per tant, primer verifiquem que tenim canvis per fer commit.**

git status   
 

2. **Afegim els canvis dels que s'hagi de fer commit (és més fàcil afegir-los tots, però es podria fer per un sol fitxer, també).**

git add .   
 

3. **Fem commit amb un missatge que descrigui quins canvis hem fet**

git commit -m “missatge dels canvis fets”   
 

4. **Ja podem fer push de la branca local a la branca del repository**

git push origin test_xxx


5. **Anem a Github, a la branca de treball del repository (test_xxx)**   
 

6. **Ens demanarà de fer pull request amb la branca master del repository (botó de color verd)**

Apretem el botó de pull request

7. **Ens demanarà de fer merge (botó de color verd)**

Apreteme l botó de merge


**Els canvis ja s'han pujat al repository**   
 

## Behind “x” to master

És molt probable que observem que, un cop fet el push amb els canvis, la branca local del repository queda behind “x” to master. Aquí estan les passes a seguir perquè quedi up to date.

Igual que hem fet per pujat els canvis, ens situem al terminal del SO o al terminal de l'IDE. Si estem al del SO, ens situem al directori del projecte, si no no caldrà, perquè el terminal de l'IDE ja hi està situat.


1. **Ens situem a la branca master local**

git checkout master      

2. **Fem un merge de la branca master local amb la branca de treball local (test_xxx), per assegurar-nos que està up to date**

git merge test_nuria   


3. **Fem un pull del repositori, per assegurar que la branca master local està up to date**

git pull https://github.com/LauBaena/lingbook-front.git    
  
4. **Ens situem a la branca de treball local**

git checkout test_nuria   
  
5. **Fem un merge de la branca de treball local amb la branca master local**

git merge master     

6. **Fem push de la branca de treball local a la branca de treball del repositori**

git push origin test_nuria


**Anem al repository, a la nostra branca i hauria de sortir: This branch is up to date with master**

____________________________________

* ## ERRORS QUE ENS PODEN SORTIR

**No ens deixa fer push per aquest error:**

[! [rejected] master -> master (fetch first)](https://stackoverflow.com/questions/28429819/rejected-master-master-fetch-first)

Fem push origin test_NomIntegrant --force

__________________________________

Podem trobar la mateixa informació a la wiki del projecte, del taiga (https://tree.taiga.io/project/mestre-muten-projecte-cat-coders/wiki/git-documentacio)