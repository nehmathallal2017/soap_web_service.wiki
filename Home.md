###Tutorial SOAP web service j2EE sur Eclipse jEE : création projet web dynamique.
####Créer pas à pas un projet web dynamique avec l’environnement de développement Eclipse.
tout d'abord: il faut 'installer Apache tomcat : Apache Tomcat® - Apache Tomcat 8 Software Downloads 

https://tomcat.apache.org/download-80.cgi

Apache Axis2 : Apache Axis2 – Releases

 https://axis.apache.org/axis2/java/core/download.html

choisir

http://www.apache.org/dyn/closer.lua/axis/axis2/java/core/1.7.4/axis2-1.7.4-bin.zip

Installer eclipse jEE :Download , Eclipse IDE for Java EE Developers.
##     A_Service
1_A partir d’Eclipse, faire menu File → New → Dynamic Web Project
![](http://www.objis.com/formation-java/IMG/png/tuto5-img-1.png)

2_Remarque:Notez que le projet est associé à un serveur d’application, ici Tomcat v7.0. Cela est nécessaire. C’est une bonne pratique d’intégrer un serveur d’application Java dans Eclipse avant de créer un projet web dynamique.
Donnez un nom au projet, ici **travail2** ,régler la version de module web dynamique à **2.5**

![](https://cloud.githubusercontent.com/assets/25416334/23625856/5624249a-02b3-11e7-9bac-b46e417606e5.png)

3_Cliquer à droite sur le projet et créer un nouveau package , ici nommé **travailpkg2**.

![](https://cloud.githubusercontent.com/assets/25416334/23625681/b36715be-02b2-11e7-9994-7a23d3d2cfda.png)

4_Cliquez encore sur le bouton Next , l’écran suivant apparaît:


![](https://cloud.githubusercontent.com/assets/25416334/23625940/ac9a9728-02b3-11e7-874d-ebdf5bab2a1a.png)

5_ **Aprés avoir créer le package , il faut y créer deux classes :**

* Classe 1:Nommée MMM qui correspond au premier **service** de serveur et qui affiche un message "Présentation soap web service j2EE".
* Classe 2:Nommée produitws qui correspond au deuxième **service** de serveur  ,responsable de sauvegarder un registre des produits avec leurs prix dans une structre de données ARRAYLIST.
on obtient la configuration suivante:

![](https://cloud.githubusercontent.com/assets/25416334/23627095/00b89c3e-02b8-11e7-8ed9-dc144204d658.png)

6_**créer le service web:**

![](https://cloud.githubusercontent.com/assets/25416334/23627034/ba63806e-02b7-11e7-9cb8-b09161124fb6.png)

7_ Configurer le serveur tomcat avec axis2.

![](https://cloud.githubusercontent.com/assets/25416334/23627199/7c5408ba-02b8-11e7-9c89-ace25312ee4e.png)

8_Executer le service sur le serveur comme indique le shéma suivant:

![](http://www.objis.com/formation-java/IMG/png/tuto5-img-13.png)

9_la page d'acceuil de TOMCAT s'affiche comme suit:
![](https://cloud.githubusercontent.com/assets/25416334/23627325/0331da74-02b9-11e7-8f1d-3c0369fe2c8b.png)

10_ En cliquant sur services et en choisissant un service demandé , le fichier wsdl "**WEB SERVICE DESCRIPTION LANGAGE**" s'affiche.

![](https://cloud.githubusercontent.com/assets/25416334/23627454/86db5f3a-02b9-11e7-84ed-dc77e68e3c76.png)  

11_ Prénons l'exemple de service produit: la liste des produits apparait comme suit:

![](https://cloud.githubusercontent.com/assets/25416334/23627609/142618b2-02ba-11e7-804a-3843c972e7de.png)

## B-Client

1_De même créer un autre projet nommée **"DemowebserviceClient" **
2_Créer un package et parsuite dans ce package créer un servlet nommée ici "demcontroller"

![](https://cloud.githubusercontent.com/assets/25416334/23627949/5c4aec52-02bb-11e7-95c2-fe72f1abc98e.png)

3_L'execution finale de projet aboutit à la consommation de deux services MMM et Produit suite à l'appel "call" de la part de client envers le serveur  et parsuite à l'affichage de la page suivante:

![](https://cloud.githubusercontent.com/assets/25416334/23628402/dd537494-02bc-11e7-9147-97372ef704e0.png)
