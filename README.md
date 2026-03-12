<h1>Active Directory</h1>

<h2>Description</h2>
Ce projet présente la mise en place d’un laboratoire Active Directory dans un environnement domestique à l’aide de VMware. Dans un premier temps, j’ai installé et configuré un serveur Microsoft Windows Server afin d’y déployer Active Directory. J’ai ensuite configuré un contrôleur de domaine permettant la gestion d’un domaine.<br><br>
Par la suite, j’ai exécuté un script PowerShell afin de créer automatiquement plus de 1000 comptes utilisateurs dans Active Directory. Ces comptes ont ensuite été utilisés pour se connecter à un poste client Windows 10 intégré au domaine configuré, permettant également l’accès à Internet.<br><br>
Ce laboratoire a pour objectif de reproduire un environnement proche de celui rencontré en entreprise et de mettre en pratique l’administration d’un domaine Active Directory.<br><br>
Pour réaliser ce laboratoire, les éléments suivants sont nécessaires : une image ISO de Microsoft Windows Server 2019, une image ISO de Windows 10 Enterprise, VMware ainsi qu’un script PowerShell.
<br />

<h2>Langues et utilitaires</h2>

- <b>Active Directory</b> 
- <b>CMD</b>
- <b>PowerShell</b>

<h2>Environnements</h2>

- <b>Microsoft Server 2019</b>
- <b>VMWare</b>
- <b>Windows 10</b>

<h2>Liens</h2>

- <b>Microsoft Server 2019:</b> https://www.microsoft.com/en-us/evalcenter/download-windows-server-2019
- <b>VMWare:</b> https://www.vmware.com/products/desktop-hypervisor/workstation-and-fusion
- <b>Windows 10 ISO:</b> https://www.microsoft.com/en-us/software-download/windows10

<h2 align="center">Présentation générale du projet</h2>

<p align="center">
<b>Diagramme du réseau utilisé pour ce projet.</b> <br/>
<br />
<img src="https://i.imgur.com/Ak1zEPw.png" height="80%" width="80%" alt="Diagramme réseau"/>
<br />
<br />
<b>Pour la machine virtuelle qui hébergera le contrôleur de domaine, deux adaptateurs réseau sont nécessaires. Le premier est configuré en NAT afin d’utiliser l’adresse IP du routeur domestique et de permettre l’accès à Internet. Le second est un adaptateur réseau interne, permettant au contrôleur de domaine de communiquer avec les autres machines virtuelles du laboratoire.
Pour ce réseau interne, le réseau VMnet0 sera utilisé. Pour plus de clarté, veuillez vous référer au diagramme présenté au début du document.</b> <br/>
<br />
<img src="https://i.imgur.com/A315OCu.jpeg" height="80%" width="80%" alt="Configurer l'adaptateur réseau pour la machine virtuelle du contrôleur de domaine"/>
<br />
<br />
<img src="https://i.imgur.com/XztDnhh.jpeg" height="80%" width="80%" alt="Configurer l'adaptateur réseau pour la machine virtuelle du contrôleur de domaine"/>
<br />
<br />
<b>Après l'installation de Windows Server 2019 sur la machine virtuelle, la première étape consiste à configurer les deux adaptateurs réseau disponibles : l'un connecté au réseau externe (Internet) et l'autre dédié au réseau interne.</b> <br/>
<br />
<img src="https://i.imgur.com/8lp24GY.jpeg" height="80%" width="80%" alt="Configuration du réseau"/>
<br />
<br />
<b>Pour identifier le NIC connecté au NAT, il suffit d'observer le suffixe DNS : Ethernet0 affiche localdomain, ce qui confirme qu'il s'agit bien de l'adaptateur connecté à Internet.</b> <br/>
<br />
<img src="https://i.imgur.com/7EG5Gee.jpeg" height="80%" width="80%" alt="Configuration du réseau"/>
<br />
<br />
<img src="https://i.imgur.com/wouxVEe.jpeg" height="80%" width="80%" alt="Configuration du réseau"/>
<br />
<br />
<b>Les adaptateurs réseau sont renommés afin de les distinguer facilement, ce qui s'avérera essentiel lors de la configuration ultérieure du contrôleur de domaine et du serveur DHCP.</b> <br/>
<br />
<img src="https://i.imgur.com/hm1R2ry.jpeg" height="80%" width="80%" alt="Configuration du réseau"/>
<br />
<br />
<b>La carte réseau interne est configurée avec l'adresse IP 172.16.0.1, conformément au schéma réseau. Aucune passerelle par défaut n'est nécessaire, le contrôleur de domaine jouant lui-même ce rôle. Pour le DNS, l'adresse de bouclage (loopback) est utilisée, permettant au serveur de s'interroger lui-même — le service DNS étant automatiquement installé lors du déploiement d'Active Directory.</b> <br/>
<br/>
<img src="https://i.imgur.com/hw9wt7m.jpeg" height="80%" width="80%" alt="Configuration du réseau"/>
<br />
<br />
<b>Une fois les adaptateurs réseau identifiés, le nom de la machine est renommé en DC (Domain Controller) pour remplacer le nom généré automatiquement. Cette modification nécessite un redémarrage du système, ce qui est tout à fait normal.</b> <br/>
<br/>
<img src="https://i.imgur.com/dOkdBJv.jpeg" height="80%" width="80%" alt="Renommer le PC"/>
<br />
<br />
<b>Après le redémarrage, l'installation d'Active Directory est lancée. Le processus se déroule sans encombre et se termine avec succès.</b> <br/>
<br/>

https://github.com/user-attachments/assets/f3c77fc6-bb53-4957-a6da-c56bb748f08f

<p align="center">
<b>Les services de domaine Active Directory sont désormais installés, mais le serveur n'a pas encore été promu en tant que contrôleur de domaine. La prochaine étape consiste à créer et configurer le domaine.</b> <br/>
</p>

https://github.com/user-attachments/assets/0d0a0f0f-02bf-49bd-aae0-822701b2ab1d

<p align="center">
<b>Une fois le serveur promu au rang de contrôleur de domaine, un redémarrage automatique est effectué. À la reconnexion, la création du domaine est confirmée par la présence du préfixe MYDOMAIN devant le compte administrateur.</b> <br/>
<br />
<img src="https://i.imgur.com/hhz0ukA.jpeg" height="80%" width="80%" alt="Renommer le PC"/>
</p>

<p align="center">
<b>Plutôt que d'utiliser le compte administrateur intégré, un compte d'administration dédié est créé spécifiquement pour la gestion du domaine.</b> <br/>
</p>

https://github.com/user-attachments/assets/b5d3f151-31d7-41ea-addc-e88924512998

<p align="center">
<b>Le compte d'administration dédié au domaine est créé, mais il ne dispose pas encore des privilèges nécessaires. Il faut donc le promouvoir en tant qu'administrateur directement dans Active Directory. Une fois cette élévation effectuée, la session du compte administrateur intégré est fermée et la connexion est établie avec le nouveau compte d'administrateur de domaine.</b> <br/>
</p>

https://github.com/user-attachments/assets/8c340bb4-eff4-4bfd-9fde-6fa0ec01f3b3

<p align="center">
<b>L'étape suivante consiste à installer et configurer le RAS/NAT afin de permettre aux clients Windows 10 du réseau interne d'accéder à Internet en transitant par le contrôleur de domaine.</b> <br/>
</p>

https://github.com/user-attachments/assets/22ad7892-7efd-4e5c-94e9-2c418ab4a71d

<p align="center">
<b>Le rôle étant installé, la configuration du Routage et de l'Accès à distance peut maintenant être effectuée./b> <br/>
</p>

https://github.com/user-attachments/assets/291873f5-5141-4c2e-9fd7-fe45cb04f1bd

<p align="center">
<b>L'accès à distance étant installé et configuré, l'étape suivante consiste à déployer un serveur DHCP. Celui-ci se chargera d'attribuer automatiquement des adresses IP aux clients Windows 10, leur permettant ainsi d'accéder à Internet.</b> <br/>
</p>

https://github.com/user-attachments/assets/fa17f9cc-4d0a-4e38-8a63-a984aa639323

<p align="center">
<b>La configuration du DHCP commence par la définition d'une étendue d'adresses IP. La plage retenue est 172.16.0.100 – 172.16.0.200, permettant l'attribution automatique de 100 adresses IP aux machines du réseau. La durée de bail est fixée à 20 jours.
Le bail représente la durée pendant laquelle une adresse IP est réservée à un appareil avant d'être libérée et réattribuée. Cette notion est importante car les adresses IP disponibles sont limitées : une adresse utilisée ne peut pas être attribuée à un autre appareil simultanément.
Pour illustrer ce concept, prenons l'exemple d'un café proposant le Wi-Fi : si la durée moyenne de visite est de 2 heures, fixer un bail de 20 jours serait inefficace, car les adresses IP resteraient bloquées inutilement. Dans ce cas, un bail inférieur à 4 heures avec une plage d'adresses plus large serait bien plus adapté. Dans le cadre de cette machine virtuelle, la durée du bail n'a toutefois pas d'incidence particulière.</b> <br/>
</p>

https://github.com/user-attachments/assets/173c4d05-644b-4b21-a1a3-090de1ff9092

<p align="center">
<b>Afin de récupérer le script PowerShell depuis Internet, la configuration de sécurité renforcée du contrôleur de domaine est temporairement désactivée. Dans un environnement de production, cette manipulation ne serait en aucun cas envisageable en raison des risques de sécurité qu'elle implique. Cependant, dans le cadre de ce laboratoire, cela ne pose aucun problème. Sans cette étape, la navigation resterait possible mais générerait des avertissements de sécurité pour chaque page visitée.</b> <br/>
</p>

https://github.com/user-attachments/assets/14156ddb-5f0b-4d57-8a57-fb0e342224b5

<p align="center">
<b>Active Directory et le contrôleur de domaine étant pleinement configurés, un script PowerShell est utilisé pour générer automatiquement plus de 1 000 comptes utilisateurs.</b> <br/>
<br/>
<img src="https://i.imgur.com/ap3KkHX.jpeg" height="80%" width="80%" alt="Utilisation de PowerShell pour créer 1 000 comptes utilisateurs en masse"/>
</p>

<p align="center">
<b>Voici une démonstration de l'exécution du script en action !</b> <br/>
</p>

https://github.com/user-attachments/assets/73b88906-4606-42ed-a291-1e2d588e1e4e

<p align="center">
<b>Le script s'est exécuté avec succès et les comptes utilisateurs ont bien été créés. Quelques doublons n'ont pas pu être générés, mais cela peut être facilement corrigé en ajoutant une logique de gestion des doublons dans le script PowerShell, par exemple : "En cas de doublon, ajouter un suffixe numérique à la fin du nom du compte". Le script complet est disponible dans ce dépôt sous le nom CREATE_USERS.ps1.</b> <br/>
<br/>
<img src="https://i.imgur.com/WvY0UYd.jpeg" height="80%" width="80%" alt="Utilisation de PowerShell pour créer 1 000 comptes utilisateurs en masse"/>
</p>

<p align="center">
<b>La prochaine étape consiste à créer une nouvelle machine virtuelle qui jouera le rôle de poste client au sein du domaine. Cette machine est nommée CLIENT1.</b> <br/>
<br/>
<img src="https://i.imgur.com/hahh2s6.jpeg" height="80%" width="80%" alt="Configuration de la nouvelle machine virtuelle"/>
</p>

<p align="center">
<b>L'adaptateur réseau de la machine cliente est configuré en mode réseau interne (VMnet0), le même que celui du contrôleur de domaine. Ainsi, la machine virtuelle ne dispose d'aucun accès direct à Internet : sa connectivité dépend entièrement de l'adresse IP attribuée par le DHCP du contrôleur de domaine, conformément au schéma réseau présenté en début de document.</b>  <br/>
<br/>
<img src="https://i.imgur.com/5frvEZX.jpeg" height="80%" width="80%" alt="Configuration de l'adaptateur réseau de la VM"/>
</p>

<p align="center">
<b>La machine virtuelle client est configurée pour simuler la connexion d'un employé au domaine. En une seule opération, la machine est renommée CLIENT1 et jointe au domaine mydomain.com. Une authentification est requise lors de cette jonction, pour laquelle le compte administrateur de domaine créé précédemment est utilisé.</b>  <br/>
<br/>
<img src="https://i.imgur.com/v0FD9OO.jpeg" height="80%" width="80%" alt="Configuration de la machine virtuelle cliente"/>
</p>

<p align="center">
<b>La machine CLIENT1 a été jointe au domaine avec succès !</b>  <br/>
<br/>
<img src="https://i.imgur.com/CBR2ygk.jpeg" height="80%" width="80%" alt="Configuration de la machine virtuelle cliente"/>
</p>

<p align="center">
<b>Pour valider la configuration, une connexion est effectuée avec l'un des comptes utilisateurs générés par le script PowerShell. Au lieu d'utiliser le compte local de la machine virtuelle, la connexion est établie via un compte du domaine MYDOMAIN.</b>  <br/>
<br/>
<img src="https://i.imgur.com/ufUFgt7.gif" height="80%" width="80%" alt="Test de l'environnement"/>
</p>

<p align="center">
<b>L'invite de commandes est utilisée pour vérifier l'attribution de l'adresse IP sur la machine cliente. Les résultats confirment que le contrôleur de domaine a bien attribué une adresse IP (encadrée en rouge) et que le ping vers le domaine est fonctionnel (encadré en jaune).</b>  <br/>
<br/>
<img src="https://i.imgur.com/9tTnas5.jpeg" height="80%" width="80%" alt="Test de l'environnement"/>
</p>

<p align="center">
<b>Un dernier test est effectué pour confirmer le bon fonctionnement de l'environnement ainsi que des comptes utilisateurs créés en masse.</b>  <br/>
<br/>
<img src="https://i.imgur.com/mNwHNzN.jpeg" height="80%" width="80%" alt="Test de l'environnement"/>
</p>

<p align="center">
<b>De retour sur le serveur, la console DHCP est consultée pour vérifier les adresses IP attribuées. On peut constater qu'une adresse a bien été louée à la machine CLIENT1 (encadrée en rouge). Dans un environnement d'entreprise réel, ce dossier contiendrait des centaines, voire des milliers de baux actifs selon le nombre de machines connectées et la durée de bail configurée. Dans ce laboratoire, la durée de bail est fixée à 20 jours.</b>  <br/>
<br/>
<img src="https://i.imgur.com/oK1aWKw.jpeg" height="80%" width="80%" alt="Vérification des adresses louées"/>
</p>

<p align="center">
<b>Une autre méthode de vérification consiste à consulter Active Directory, qui recense l'ensemble des machines connectées au domaine. On peut y constater que l'ordinateur CLIENT1 est bien reconnu et enregistré. Dans un environnement de production réel, ce dossier contiendrait potentiellement des milliers de machines.</b>  <br/>
<br/>
<img src="https://i.imgur.com/qQ7AL7H.jpeg" height="80%" width="80%" alt="Vérification des ordinateurs dans Active Directory"/>
</p>

<p align="center">
<b>Un aperçu de l'ensemble des comptes utilisateurs générés via le script PowerShell est présenté ici. Plus de 1 000 comptes ont été créés avec succès !</b>  <br/>
<br/>
<img src="https://i.imgur.com/OR0vEIT.gif" height="80%" width="80%" alt="Vérification des utilisateurs créés par PowerShell"/>
</p>

<br />
<br />
</p>

<!--
 ```diff
- text in red
+ text in green
! text in orange
# text in gray
@@ text in purple (and bold)@@
```
--!>

