# < Titre du travail >

- Auteur(s) : _**Diego Ducamp**_
- Date : **26-11-25**

Note : Si vous utilisez une IAG pour autre chose que la correction orthographique ou la formulation (ex : rédaction, aide à la résolution de problème, ...), vous devez insérer à la fin de votre rapport un compte-rendu de cet usage (ex : prompts + réponses).  


## 1. Bug Report

Probleme sur reseau local d'entreprise, lorse qu'on essaye de ping www.google.com on tombe sur un message d'erreur:

<img width="720" height="91" alt="googleee" src="https://github.com/user-attachments/assets/7f853599-0168-45cd-b906-154347696984" />

 
## 2. Collecte des symptômes

Depuis le pc Direction je fais un ping 8.8.8.8 pour verifier une fausse connectivité internet visible sur la trame Wireshark puis je fais un ping google pour voir directement les erreurs dans la trame. Je recois un refus du google et je regarde l'adresse du pc Direction : 192.168.0.12

<img width="991" height="270" alt="wireshark" src="https://github.com/user-attachments/assets/69892334-5530-429d-bcd9-95ef3ef78be7" />

### Liste des outils :

- Wireshark,
- netstat,
- named -g, 
- ping, 
- traceroute


## 3. Identification et description du problème 

Le problème constaté est que le résolveur refuse les requêtes envoyées par les clients. Il semble en effet qu’il n’accepte pas les demandes provenant de la plage d’adresses IP utilisée par la machine.

## 4. Proposition de solution 
Modifier le range pour que le résolveur accepte les requêtes des clients DNS. Il faut donc aller dans /etc/bind/named.conf pour vérifier cela.  
[config avant résolution](/2_TroubleShooting_DNS/config1.png)

Nous pouvons voir :

<img width="747" height="133" alt="nanoe" src="https://github.com/user-attachments/assets/c2f9005b-18e1-4785-b272-c6f96e546162" />

Mais notre client DNS a comme IP 192.168.0.10, il n’est donc effectivement pas dans le bon range d’IP.  
Nous pouvons soit aller dans le serveur DHCP pour vérifier les IP qu’il attribue et modifier le serveur DNS pour que cela corresponde exactement, soit mettre 192.168.0.0/18 pour que tout potentiel sous-réseau soit pris en compte.

Je choisis la solution la plus propre et modifie donc le résolveur comme suit :

```
allow-recursion {
    192.168.0.0/24;  --> tous les 192.168.0.
    127.0.0.1/32;    --> pour lui-même
};
```
Cela est plus propre car cela n’accepte que les 254 adresses du réseau réel, et non des milliers de machines inexistantes qui pourraient potentiellement être utilisées par des personnes malveillantes.
L’IP 192.168.0.10 est donc maintenant prise en compte dans la plage d’IP.

### Validation

Je réessaye après le changement et constate que le serveur envoie une requête vers le routeur, ce qui prouve qu’il a accepté la demande (le routeur répond mal car il n’a pas de connexion internet et ne peut donc pas répondre).  
[trace après résolution](/2_TroubleShooting_DNS/traceFIn.png)

Pour m’en assurer, je ping **www.woodytoys.lab**, et le ping fonctionne bel et bien, ce qui prouve le bon fonctionnement du résolveur et du SOA.  
![capture](/2_TroubleShooting_DNS/ping%20.png)

