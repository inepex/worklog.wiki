====== Worklog munkanapló ======

A Worklog lényege, hogy a munkatársak projekt alapon tudják logolni, hogy hány órát dolgoztak. A fizetések elszámolása is ez alapján történik.

===== Projekt követelményei =====

  * A Projekt Git-ben van, nem SVN-nben és a Docler infrastruktúráján.
  * Gitben három branch van: master (fő fejlesztési irány), webdev (Teszt/Béta) és live (éles)
  * Projekt elérés: git@gitlab.inepex.net:inepex-web/worklog.git
  * PHP-ben készült és MySQL adatbázis szükséges hozzá
  * Fejleszteni és az adatbázishoz hozzáférni csak VPN-en keresztül lehet
  * A projekt gyökerében van egy send\_alert\_mail.php fájl, amire egy cron (időzített futtatás) van beállítva, ez küldi ki az emlékeztető levelet a Worklog töltéséről.
  * A konkrét oldalak fájljai a pages mappában találhatók.
  * Ha mondjuk egy worklog mappába kicsekkoljuk a projektet akkor egyel feljebb szükség van egy worklog-config.php fájlra, az alábbi tartalommal:

<code php>
<?php
$sql = mysql_connect("127.0.0.1", "user", "pass") or die('Cannot connect to server, please try again.');
mysql_select_db("worklog") or die('Cannot connect to database, please try again.');
mysql_query("SET NAMES 'utf8'");
$site_version='local'; // local v live
?>
</code>

==== Éles Worklog ====
  * Az éles verzió a http://worklog.polgarhaz.hu/ címen 
  * Éles adatbázis: http://web2.inepex.net/phpmyadmin/ (VPN) - jelszó: belsőit
  * Fejlesztés után kicsekkolás: http://web2.inepex.net/inepanel/ - pull gombra kell kattintani

==== Teszt/Béta Worklog ====
  * a teszt verzió LDAP-pal a http://worklog.webdev.inepex.net/ címen érhető el.
  * Beta adatbázis: http://web3.inepex.net/phpmyadmin/ (VPN) - jelszó: belsőit
  * Fejlesztés után kicsekkolás: http://web3.inepex.net/inepanel/  - pull gombra kell kattintani

===== Működés =====

A worklog a következőképpen működik: Az arra jogosultak létrehozzák a projekteket, hozzárendelnek kategóriákat és felhasználókat, majd ennek metszetében meghatározzák az óraszámokat (adott ember adott kategóriában mennyi időt kap). Ezt követően a user belépés után a hozzárendt projekt megfelelő kategóriájába tud logolni (leírni, hogy hány órát dolgozott és mit csinált). Menet közben megnézhetők az egyes projektek státuszai, valamint a Summary oldalon a havi munkaórák száma, és excelbe is exportálható.

A működésről teljes help itt található: http://worklog.polgarhaz.hu/help.php

===== Osztályok =====

  * AssociatedCategory.php - projekthez rendelt kategóriák
  * AssociatedUser.php - projekthez rendelt felhasználók
  * Category.php  - milyen kategóriák vannak
  * Company.php  - a különböző cégeket tartalmazza
  * Efficiency.php - hatékonyságot tartalmazó
  * Log.php - az egyes log bejegyzések
  * LogFilter.php - log szürés
  * Notification.php - Felületen látható értesítések
  * ObjectCache.php - gyorsítás érdekében létrehozott cache
  * Project.php  - a projekteket tartalmazza
  * ProjectPlan.php - projekt tervét tartalmazza (user/category)
  * ProjectPlanEntry.php - projekt plan egyes elemeit tartalmazza
  * ProjectStatus.php - projekt státuszokat tartalmazza
  * Scrum.php - SCRUM mit csináltál ebben a hónapban mit fogsz a következőben
  * StatusBar.php - a projekt státuszához generált státuszbár osztálya
  * Tools.php  - segédfüggvények, pl sztringvágók
  * User.php - a Worklog felhasználóit tartalmazza
  * WorkPlace.php - A munkavégzés helyét tartalmazza

===== Új felhasználó / felhasználó törlése =====

  * Lépjünk be a http://web2.inepex.net/phpmyadmin/ címen majd keressük meg a worklog_live adatbázist
  * Itt a worklog_users táblában vannak a felhasználók.
  * Illesszünk be egy új sort az új felhasználó létrehozásához. (jelszó generáláshoz használjátok az [[http://www.adamek.biz/md5-generator.php|MD5 generátort]]
  * A "user-status" mező értéke fontos
    * "user-status" = 0 -> nem tud belépni, **így tudunk felhasználót törölni** \\
    * "user-status" = 1 -> mezei felhasználó \\
    * "user-status" = 2 -> admin, aki tud projekteket aktiválni \\

===== Worklog API =====

  * Van kezdetleges Worklog API, mely a mobil alkalmazás fejlesztése érdekében készült
  * Részletesen: http://worklog.polgarhaz.hu/api_description.php

===== Fejlesztés Getting Started =====
  * Telepítsd a GIT -et : http://git-scm.com/downloads
  * Telepítsd fel az IntelliJ-t :http://www.jetbrains.com/idea/download/ 
    * License: [[dev:intellijlicencse|License for IntelliJ]]
  * Csekkold ki a worklog projektet abba a mappába ahol dolgozni szeretnél
    * git clone git@gitlab.inepex.net:inepex-web/worklog.git  (cmd line)
  * IntelliJ-ben telepístd a php plugint
    * File->Settings->Plugins->Install JetBrains plugin itt php-ra keress rá és **Install Plugin**
    * vagy
      * Letöltöd a legfrissebbet a http://plugins.jetbrains.com/plugin/6610 weboldalról
      * File->Settings->Plugins->Install plugin from disk
      * tallózod a file-t és telepíted
  * Importáld be a projektet
    * IntelliJ **Import Project**, tallózd be a worklog mappát
  * Debugging
    * php.ini-ben engedélyezni kell az [XDebug] kiegészítőt:http://www.jetbrains.com/idea/webhelp/configuring-xdebug.html
    * Run->Edit configuration->**+**->Web application
    * Server hozzáadása
    * **+**/add(insert)
    * Host: 127.0.0.1, port:80, Debugger: Xdebug,aztán Ok
    * Start URL: a localhost-tól kezdődően a project gyökere,aztán Ok