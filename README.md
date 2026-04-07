 Exercice 1 —Chimie
 Un chimiste souhaite que vous l’aidiez à modéliser les flacons de produits chi
miques qu’il manipule.
 1.1 Description
 Télécharger le programme chimie.cc fourni et le compléter suivant les instruc
tions données ci-dessous.
 ATTENTION : vous ne devez en aucun cas modifier ni le début ni la fin du
 programme fourni, juste ajouter vos propres lignes à l’endroit indiqué. Il est donc
 impératif de respecter la procédure suivante :
 1. sauvegarder le fichier téléchargé sous le nom chimie.ccouchimie.cpp;
 2. écrire le code à fournir (voir ci-dessous) entre ces deux commentaires :
 /*******************************************
 * Complétez le programme à partir d’ici.
 *******************************************/
 /*******************************************
 * Ne rien modifier après cette ligne.
 *******************************************/
 3. sauvegarder et tester son programme pour être sûr(e) qu’il fonctionne cor
rectement, par exemple avec les valeurs utilisées dans l’exemple de dérou
lement donné plus bas;
 1
4. soumettre le fichier modifié (toujours chimie.cc ou chimie.cpp)
 dans « My submission » puis « Create submission ».
 Le code fourni :
 — commencela déclaration de la classe Flacon, décrite plus bas;
 — puisdéfinit une fonction utilitaire afficher_melange et ensuite, dans
 le main(), déclare plusieurs « flacons » et affiche leurs mélanges.
 Le corps de la classe Flacon manque et c’est ce qu’il vous est demandé d’écrire.
 Un «flacon » est caractérisé par :
 — le nom du produit qu’il contient, comme par exemple « acide chlorhy
drique »;
 — levolume (en ml) qu’il peut contenir, de type double;
 — etsonpH (detype double).
 La classe Flacon comportera de plus :
 — un constructeur initialisant les attributs au moyen de valeurs passées en
 paramètre dans l’ordre illustré par le main() fourni; il n’y aura pas de
 constructeur par défaut;
 — uneméthode etiquette, de prototype
 ostream& etiquette(ostream& sortie) const ;
 affichant, dans le flot (ostream) passé en argument, l’étiquette à col
ler sur le « flacon ». Cette étiquette spécifiera le nom, le volume et le
 pH du contenu du « flacon » selon le format d’affichage suivant (d’autres
 exemples sont également présents dans l’exemple de déroulement fourni
 plus bas) :
 Acide chlroydrique : 250 ml, pH 2
 — une surcharge de l’opérateur d’affichage << pour cette classe; cette sur
charge devra utiliser la méthode etiquette précédente.
 Il devra enfin être également possible de mélanger deux « flacons » au moyen de
 l’opérateur + :
 soient deux Flaconsdenom,volumeetpHrespectifs:nom1,volume1,ph1et
 nom2,volume2,ph2;lemélangedecesdeuxflaconsaumoyendel’opérateur+
 donne un nouveau « flacon » dont :
 1. lenomest«nom1+nom2»,parexemple:«Eau+Acidechlorhydrique»;
 2. le volume est la somme de volume1 et volume2;
 3. et le pH est (que les chimistes nous pardonnent cette grossière approxima
tion!) :
 pH = log10
 volume1 10 ph1+volume2 10 ph2
 volume1 +volume2
 2
Lafonction log10 s’écrit log10 en C++ et pour faire le calcul 10 x utiliser
 l’expression pow(10.0,-x).
 Un exemple de déroulement est fourni plus bas. Sur cet exercice, nous donnerons
 un bonus de 5 points à tous ceux qui munissent également la classe Flacon de
 l’opérateur interne operator+= permettant de faire le mélange dans le flacon
 lui-même : même si cela n’est pas très réaliste du point de vue physique, un tel
 « flacon » (d’où les guillemets) verra son volume augmenter comme décrit ci
dessus; en clair : après a += b; le volume a est effectivement modifié (ainsi
 que son nom et son pH).
 Si vous le faites et voulez prétendre au bonus (noté sur 35 points), ajoutez simple
ment la ligne suivante dans votre fichier :
 #define BONUS
 (sinon vous serez simplement notés sur 30 points).
 1.2 Exemples de déroulement
 Si je mélange
 "Eau : 600 ml, pH 7"
 avec
 "Acide chlorhydrique : 500 ml, pH 2"
 j’obtiens :
 "Eau + Acide chlorhydrique : 1100 ml, pH 2.34242"
 Si je mélange
 "Acide chlorhydrique : 500 ml, pH 2"
 avec
 "Acide perchlorique : 800 ml, pH 1.5"
 j’obtiens :
 "Acide chlorhydrique + Acide perchlorique : 1300 ml, pH 1.63253"
