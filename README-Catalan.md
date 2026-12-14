# 🦓 Pas de zebra: una guia pràctica de seguretat digital

## 🎯 Comença aquí!

### 🤔 Aquesta guia et pot ser útil si…

-   Fas servir Internet cada dia per treballar, participar en xarxes socials o fer operacions bancàries.
-   Vols millorar la teva seguretat i privadesa digitals i no et trobes en perill imminent. Si corres perill ara mateix, demana assessorament personalitzat a algú de confiança de la teva comunitat.
-   Et sents prou còmode amb la tecnologia per canviar la configuració de l'ordinador o del mòbil.

### 🗺 D'on prové aquesta guia

-   Hem elaborat aquesta guia a partir del que hem après ajudant persones i col·lectius a millorar la seva seguretat digital i de la nostra experiència de viure i treballar al Canadà, als Estats Units, a Alemanya i a Hong Kong.
-   Sempre que hem pogut, hem triat eines accessibles i fàcils de fer servir. En situacions d'estrès és més fàcil equivocar-se, per això procurem que els passos siguin tan senzills com sigui possible.

### 🌱 Com utilitzar aquesta guia

-   **Comença pel nivell 1 i avança al teu ritme.** Les recomanacions estan ordenades de menys a més dificultat.
-   **El nivell 1 recull les nocions bàsiques.** L'hauries de poder completar en mitja hora. Probablement ja coneixes moltes de les recomanacions, però mai no està de més comprovar-ho.
-   **Al nivell 2 revisaràs la configuració dels dispositius i les aplicacions.** Calcula entre una i dues hores, segons quants comptes i dispositius facis servir habitualment.
-   **Completa, com a mínim, els nivells 1 i 2.** Així reduiràs el risc de patir els atacs més habituals.
-   **Entre els nivells 2 i 3 et proposem una pausa** per repassar els hàbits de seguretat digital del dia a dia.
-   **El nivell 3 t'ajudarà a millorar la privadesa en línia** i a reduir considerablement la quantitat d'informació personal que comparteixes sense necessitat. Calcula entre una i dues hores més.
-   **Al nivell 4 trobaràs més eines i consells per reforçar la seguretat digital.** Algunes propostes et poden resultar poc familiars i d'altres tenen un cost. En mitja hora hauries de poder completar la major part de l'apartat.
-   **Després del nivell 4 trobaràs escenaris de risc més elevat.** Mira si algun s'ajusta a la teva situació. Les recomanacions d'aquests apartats parteixen de la base que ja has completat els quatre nivells.
-   **Aquesta guia és un document viu.** Pots proposar-hi canvis amb una *pull request* o crear-ne una versió pròpia amb un *fork* [a GitHub](https://github.com/narwhalacademy/zebra-crossing).

### 🗣 Llegeix aquesta guia en altres idiomes
-   [English (anglès)](https://github.com/narwhalacademy/zebra-crossing/blob/main/README.md)
-   [Deutsch (alemany)](https://github.com/narwhalacademy/zebra-crossing/blob/main/README-Deutsch.md)
-   [العربية (àrab)](https://github.com/narwhalacademy/zebra-crossing/blob/main/README-Arabic.md)
-   [繁體中文 (xinès tradicional)](https://github.com/narwhalacademy/zebra-crossing/blob/main/README-繁體中文.md)
-  [日本語](https://github.com/narwhalacademy/zebra-crossing/blob/main/README-日本語.md) (japonès, en procés de revisió)
-  [Türkçe](https://github.com/narwhalacademy/zebra-crossing/blob/main/README-T%C3%BCrk%C3%A7e.md) (turc, en elaboració)
-  [Italiano](https://github.com/narwhalacademy/zebra-crossing/blob/main/README-Italiano.md) (italià, en preparació)
-  Vols contribuir amb una altra llengua? [Envia'ns un missatge](mailto:contact@narwhalacademy.org) per col·laborar.

### ☕️ Dona suport a aquesta guia
-   [Compra'ns un cafè virtual](https://ko-fi.com/narwhalacademy)
-   Comparteix aquesta guia amb els teus amics i la teva comunitat!
-   [Envia els teus comentaris](mailto:contact@narwhalacademy.org) o [col·labora amb la guia a GitHub](https://github.com/narwhalacademy/zebra-crossing).

### 🕒 Darrera actualització
-   27 de gener de 2026

---

## 🧐 Termes útils per aprendre

### 🎯 Modelatge d'amenaces

**El modelatge d'amenaces** ens ajuda a identificar els riscos i a decidir com protegir-nos-en. Per crear el teu model d'amenaces, fes-te les preguntes següents:

-   **Quins perills corro?** Per exemple, el robatori de dades de la targeta de crèdit, l'espionatge empresarial, l'assetjament o la divulgació de dades personals a Internet sense el meu consentiment.
-   **Què vull protegir?** Per exemple, documents confidencials, fotos privades o missatges personals.

Recorda que el teu model d'amenaces pot canviar gradualment o de cop, per exemple, si s'aprova una nova llei.

### 🔗 La baula més feble

**La baula més feble** és el punt més vulnerable de la teva seguretat digital. Per exemple, si la funció "he oblidat la contrasenya" d'un compte t'envia un enllaç al correu electrònic, els atacants només han d'accedir al teu correu electrònic per accedir al compte.

### 🔡 Nivells de xifratge

**El xifratge** consisteix a codificar la informació per fer-la il·legible per a tercers i evitar l'accés no autoritzat. Sovint, la gent classifica **el xifratge** en aquests tres tipus:

1.  **Sense xifratge:** qualsevol tercer pot interceptar les dades i llegir-les tal qual. Sovint s'anomena "text pla".
2.  **Xifratge estàndard:** Les dades es xifren de manera que tercers que les intercepten no les poden llegir, però la plataforma que s'utilitza per enviar les dades (p. ex., Facebook Messenger) les pot desxifrar i llegir. La plataforma pot lliurar les dades desxifrades als tribunals si se li ordena.
3.  **Xifratge d'extrem a extrem:** només l'emissor i el receptor originals poden llegir les dades. La plataforma que s'utilitza per enviar les dades només té la versió xifrada i il·legible. Això protegeix el contingut dels missatges, però la plataforma encara pot conservar metadades.

### 🧩 Metadades

**Les metadades** donen context a les dades. En una trucada telefònica, el número que has marcat i la durada de la trucada són metadades. El contingut de la conversa en queda fora. Si algú aplega prou metadades, pot fer-se una idea força precisa de qui ets, amb qui et relaciones i on vas.

_Malauradament, les proteccions legals al voltant de les metadades solen ser febles o inexistents._

---

## 🚶🏽‍♀️ Nivell 1: Seguretat essencial en deu minuts

### 🔍 Identifica comptes importants

-   Imagina que algú aconsegueix accedir a tots els teus comptes en línia. Si en perdessis l'accés, quins et causarien més problemes? Fes-ne una llista.
-   Normalment, aquesta llista inclou comptes utilitzats per al correu electrònic, la banca en línia, les xarxes socials i potser un o dos relacionats amb la feina.
-   La llista hauria de ser curta i tenir menys de 10 elements.

### 🔒 Protegeix els comptes importants amb un segon factor d'autenticació

El primer factor sol ser la contrasenya del compte. El segon pot ser, per exemple, un codi que genera una aplicació del telèfon o que reps per SMS. Aquest sistema s'anomena _autenticació de dos factors_ (2FA, de l'anglès _two-factor authentication_) o _verificació en dos passos_.

-   **Activa l'autenticació de dos factors als comptes importants que** acabes d'identificar. Per trobar instruccions sobre com fer-ho:
    -   Fes una cerca a Internet de " `autenticació de dos factors` " i el nom del compte
    -   Busca el proveïdor del compte a [2fa.directory](https://2fa.directory)
-   **Utilitza una aplicació d'autenticació si n'hi ha una disponible.** Són més segures que utilitzar missatges SMS per rebre el codi de 2FA.
    -   Aplicacions recomanades:
        -   [2FAS](https://2fas.com) (si només utilitzes un dispositiu per obtenir els codis d'autenticació)
        -   [Ente Auth](https://ente.io/auth/) (si vols que els codis es sincronitzin en diversos dispositius)
    -   La majoria de comptes bancaris t'obligaran a fer servir la seva pròpia aplicació, així que no et preocupis si no pots fer servir una de les aplicacions anteriors per a això.
-   **Activa la còpia de seguretat al núvol per a la teva aplicació d'autenticació** per si mai perds el telèfon.
    -   Instruccions per a:
        -   2FAS: Ves a `Configuració → Còpia de seguretat 2FAS`
        -   Ente Auth: Crea un compte a l'aplicació

### 🔁 Activa les actualitzacions automàtiques del programari

La majoria de dispositius nous avui dia tenen les actualitzacions automàtiques activades per defecte, però val la pena comprovar-ho:

-   **Comprova la configuració d'actualitzacions del sistema operatiu del teu dispositiu:**
    -   En telèfons i tauletes:
        -  **iOS:** `Configuració → General → Actualització de programari → Actualitzacions automàtiques`
        -  **Android:** `Configuració → Sistema → Actualització del sistema`
    -   En ordinadors:
        -  **macOS:** `Configuració del sistema… → General → Actualització de programari → Actualitzacions automàtiques`
        -  **Windows 11:** `Inici → Configuració → Actualització de Windows → Opcions avançades`
        -  **Windows 10:** `Configuració → Actualització i seguretat → Actualització de Windows → Opcions avançades`
        -  **macOS:** Preferències del sistema… → General → Actualització de programari → Actualitza
        -  **GNU/Linux (segons la distribució):**
            - **Ubuntu, Debian i Linux Mint:** Revisa les preferències del gestor d'actualitzacions de la distribució. A Ubuntu, si tens l'aplicació *Programari i actualitzacions*, obre la pestanya *Actualitzacions* i comprova com s'instal·len les actualitzacions de seguretat. Per actualitzar manualment els paquets gestionats amb APT, executa `sudo apt update && sudo apt upgrade`.
            - **Fedora Workstation:** A *Programari del GNOME*, obre les preferències i revisa les opcions d'actualització automàtica. En sistemes que utilitzen DNF, com Fedora Workstation i Red Hat Enterprise Linux, pots actualitzar els paquets manualment amb `sudo dnf upgrade`.
            - **Arch Linux i derivades:** Revisa els avisos de la teva distribució i actualitza tot el sistema amb regularitat. A Arch Linux, l'ordre és `sudo pacman -Syu`. A Manjaro també pots fer servir *Pamac*.
-   **Comprova la configuració d'actualitzacions de la botiga d'aplicacions principal del teu dispositiu:**
    -  **iOS:** `Configuració → App Store → Descàrregues automàtiques: Actualitzacions d'aplicacions`
    -  Android: Obre `la Play Store`, després ves a `Configuració → Actualitzar automàticament les aplicacions`
    -  **macOS:** Obre `l'App Store` i després ves a `Configuració → Actualitzacions automàtiques`
    -  **Windows 10/11:** Obre la `Microsoft Store`, després ves a `Perfil → Configuració → Actualitzacions d'aplicacions`.
    -   **GNU/Linux:** Si fas servir *Programari del GNOME* o *Discover* de KDE, comprova quins formats de paquets gestiona la botiga i revisa les preferències d'actualització. Si utilitzes Flatpak, també pots actualitzar les aplicacions manualment amb `flatpak update`. Els paquets Snap s'actualitzen automàticament per defecte mitjançant `snapd`.
-   **Assegura't que el sistema operatiu del teu dispositiu encara pugui rebre actualitzacions:**
    -   Si han passat més de tres anys des que vas comprar el telèfon o l'ordinador, val la pena comprovar que encara reps actualitzacions.
        -  **Per a telèfons:** busca [el teu dispositiu a endoflife.date](https://endoflife.date/tags/device) i assegura't que encara aparegui com a «compatible».
        -  **Per a macOS:** Esbrina quin sistema operatiu estàs utilitzant. Fes clic al logotip d'Apple a la cantonada superior esquerra i, a continuació, a `Sobre aquest Mac`. Després, assegura't que a [aquesta pàgina d'endoflife.date](https://endoflife.date/macos) encara indiqui «Estat del servei: Sí».
        -  **Per a Windows:** Descobreix quin sistema operatiu estàs utilitzant. `Inici → Configuració → Sistema → Sobre.` A continuació, assegura't que encara rep suport de seguretat a [aquesta pàgina d'endoflife.date](https://endoflife.date/windows).
        -  **Per a GNU/Linux:**
            - Consulta el nom i la versió de la distribució a la informació del sistema o executa `cat /etc/os-release` en un terminal.
            - Busca la teva distribució a [endoflife.date](https://endoflife.date) (per exemple, cerca _Ubuntu_, _Fedora_ o _Debian_).
            - Confirma al web de la distribució fins quan rep actualitzacions de seguretat la teva versió. Comprova quins paquets cobreix el suport i si cal activar algun servei addicional. Si utilitzes una distribució de llançament continu (*rolling release*), com Arch Linux o openSUSE Tumbleweed, segueix les instruccions de la distribució per mantenir-la al dia.
    -   Si ja no rep actualitzacions:
        -   Assegura't que has actualitzat a l'últim sistema operatiu que funciona al teu dispositiu. De vegades, una actualització es paralitza per falta d'espai al disc. (Hauràs rebut avisos sobre això si has seguit els passos anteriors.) O, en el cas de Windows, pot ser que hagis de comprar la nova edició.
        -   **GNU/Linux:** Si la teva versió ja no rep actualitzacions de seguretat, fes una còpia de seguretat de les dades i comprova que puguis recuperar-les. Consulta la guia oficial de la distribució per saber si pots passar directament a una versió amb suport o si cal fer passos intermedis o reinstal·lar el sistema.
        -   **Comença a investigar quin dispositiu vols adquirir.** Si el maquinari ja no és compatible amb sistemes operatius moderns i segurs, de moment, segueix la resta d'aquesta llista de comprovació per actualitzar tot el programari que falti i comença a planificar la substitució del dispositiu per un de més segur.

---

_👍 Molt bé! Ja has reforçat la seguretat dels comptes més importants. És com posar una bona porta a l'entrada de casa. Al nivell següent revisaràs detalls que, si els passes per alt, et poden deixar vulnerable._

---

## 🏃🏻‍♂️ Nivell 2: Cuida tots els petits detalls

### 🧠 Utilitza contrasenyes difícils d'endevinar per als comptes importants

Els atacants solen accedir al teu compte si la teva contrasenya és:

1.  Massa curta.
2.  Massa fàcil d'endevinar.
3.  Ja s'ha filtrat com a part d'una violació de dades/incident pirata i fas servir la mateixa contrasenya en diferents llocs.

Per això és essencial que cada compte tingui una contrasenya llarga, única i difícil d'endevinar. Per crear i desar aquestes contrasenyes, tens tres opcions:

1.  Utilitza aplicacions de gestor de contrasenyes.
2.  Inventa la teva pròpia fórmula que sigui un joc de paraules amb el servei al qual t'hi connectes.
3.  Escriu-les amb bolígraf i paper.

El que funciona millor és diferent per a tothom, i no cal que facis servir una única opció: pots combinar-les com vulguis. Per a una explicació més detallada i completa de les tres opcions, consulta l'article de Michael Horowitz [«The world's BEST password advice](https://michaelhorowitz.com/BestPasswordAdvice.php) ».

De moment, **comprova que cada compte important que has identificat al nivell 1 tingui una contrasenya llarga, única i difícil d'endevinar**. Tot seguit t'expliquem les tres opcions pas a pas.

##### Opció 1: instal·lar un gestor de contrasenyes (recomanat)

Aquesta és una opció popular per a les persones que se senten còmodes amb finestres emergents addicionals. Una aplicació gestor de contrasenyes ajuda a generar contrasenyes llargues, les emmagatzema i les omple gairebé automàticament quan inicies la sessió en un lloc web.

-   **Gestors de contrasenyes recomanats:**
    -   [1Password](https://1password.com/) 💰
    -   [Bitwarden](https://bitwarden.com/)
-   **No recomanem els gestors de contrasenyes que vénen amb el sistema operatiu o el navegador web** perquè no funcionen fora del seu ecosistema (p. ex., Apple Passwords no funcionarà en un telèfon Android).
-   **Instal·la l'aplicació del gestor de contrasenyes** tant al telèfon com a l'ordinador.
-   **Instal·la l'extensió del gestor de contrasenyes** al navegador web del teu ordinador.
-   **Crea només contrasenyes de més de 12 caràcters.** Recomanem utilitzar l'opció del gestor de contrasenyes que combina paraules aleatòries i sense relació entre si (p. ex., `planta-camió-nas-estructura-puntes`) perquè sigui fàcil escriure-les en aquells casos poc habituals en què l'emplenament automàtic no funciona.
-   **La propera vegada que hagis de teclejar la contrasenya d'un altre compte, crea-hi una entrada.** D'aquesta manera, aniràs afegint gradualment qualsevol compte que facis servir sovint al gestor de contrasenyes. Si ho fas a l'ordinador, l'extensió/add-on del navegador del gestor de contrasenyes capturarà les dades automàticament després que les teclegis.
-   **El gestor associa les dades d'inici de sessió amb l'adreça web (URL).** Si en una pàgina que et resulta familiar el gestor no et proposa les credencials habituals, comprova l'adreça abans d'escriure-hi res. Podria ser una pàgina falsa.
-   **Transfereix tots els teus comptes més endavant.** Introduir tots els teus comptes al gestor de contrasenyes trigarà una estona, i és una tasca que és millor deixar per a un altre dia. (Hem col·locat aquesta tasca que porta temps al nostre `Nivell 3`.)
-   **No utilitzis el gestor de contrasenyes com a aplicació d'autenticació de dos factors.** És millor no posar tots els ous en una mateixa cistella.

##### Opció 2: utilitzar una fórmula

Aquesta opció la fan servir habitualment les persones amb una bona memòria i les que prefereixen tenir menys aplicacions per gestionar i menys finestres emergents per tocar als seus dispositius.

Aquí tens un exemple d'una fórmula senzilla de [la llista de comprovació de Computació Defensiva](https://defensivecomputingchecklist.com/indexold.php#passwoyds):

> …un aficionat al beisbol podria començar cada contrasenya amb «BaseballRules!». Aleshores, si «jungle» fos la seva contrasenya per a Amazon.com, la contrasenya real seria «BaseballRules!jungle». I l'únic que hauries de recordar seria que la teva contrasenya d'Amazon és «jungle». Bastant fàcil. Amazon. Jungle. I la feble contrasenya "book" per a Barnes and Noble es converteix en una bona contrasenya ("BaseballRules!book") quan s'aplica la fórmula.

Afegeix alguns signes de puntuació, guions i números per fer la contrasenya una mica més llarga i irregular, i tindràs una fórmula de contrasenya força sòlida.

##### Opció 3: fer servir bolígraf i paper

Aquesta opció sol complementar les altres dues i és útil per a les persones que gairebé mai no perden objectes (físics). Escriure en paper és especialment útil si utilitzes una fórmula i vols apuntar algunes pistes sobre les fórmules que has utilitzat.

De fet, les aplicacions de gestió de contrasenyes animen la gent a imprimir un full de paper amb un codi de recuperació de compte i a escriure-hi la seva contrasenya mestra. Aquí tens les instruccions per a:

-   1Password: [Coneix el teu Kit d'Emergència](https://support.1password.com/emergency-kit/)
-   BitWarden: [Còdigos de recuperació](https://bitwarden.com/help/two-step-recovery-code/#get-your-recovery-code) (afegeix la teva contrasenya mestra després d'imprimir)

Intenta tenir una còpia de seguretat d'aquests documents en un segon lloc.

### 🧑‍🔬 Configura codis de recuperació per als teus comptes importants

Els codis de recuperació et permeten accedir al compte si perds el dispositiu que fas servir com a segon factor. Potser ja en vas obtenir quan vas activar l'autenticació de dos factors. Desa'ls en un lloc segur al qual puguis accedir encara que perdis el dispositiu.

-   Imprimeix-los i guarda'ls en un lloc privat.
-   Copia'ls en un fitxer i desa'l en una carpeta protegida amb contrasenya a l'ordinador. Al nivell 4 t'expliquem com fer-ho.
-   Si fas servir un gestor de contrasenyes, pots desar-hi els codis en una nota segura.

Esbrina si el teu compte admet codis de recuperació fent una cerca a Internet de "codis de recuperació" juntament amb el nom del teu compte. Instruccions per a:

-   [Google (incloent-hi Gmail)](https://support.google.com/accounts/answer/1187538?hl=en)
-   [Instagram](https://www.facebook.com/help/1006568999411025/)
-   [Facebook](https://www.facebook.com/help/148104135383285/)
-   [Apple (inclòs iCloud)](https://support.apple.com/en-us/109345)
-   [Proton Mail](https://proton.me/support/set-account-recovery-methods#how-to-enable-a-recovery-phrase)
-   [Tuta Mail](https://tuta.com/support#recovery)

### 📱 Assegura els teus dispositius

#### Assegura el telèfon

-   **Tria un codi de bloqueig del telèfon d'almenys 10 dígits que sigui difícil d'endevinar.** Una seqüència llarga de xifres és fàcil de teclejar. També pots combinar lletres i xifres. Evita els patrons de desbloqueig perquè algú que t'observi els pot reproduir amb facilitat.
    -   Per canviar-lo:
        -   iOS: `Configuració → Face ID i codi d'accés → Canvia el codi d'accés`
        -   Android: `Configuració → Seguretat → Bloqueig de pantalla`
-   **Configura un codi PIN per a la targeta SIM del telèfon mòbil:**
    -   Instruccions per a:
        -   [iPhone](https://support.apple.com/en-us/118228)
        -   [Android](https://www.androidpolice.com/enable-sim-lock-android-phone-protection/).
    -   Si no recordes haver configurat el PIN de la SIM, consulta la documentació de la targeta o posa't en contacte amb l'operador abans de provar cap codi.
-   **No permetis que accessoris USB controlin un dispositiu bloquejat:**
    -   iOS: Desactiva `Configuració → Face ID i codi d'accés → Permet l'accés quan està bloquejat: Accessoris USB`.
    -   Android: la configuració està desactivada per defecte i només està disponible si `les Opcions de desenvolupador` estan activades.
-   **Activa les funcions antirrobatori del teu telèfon:**
    -   iOS: `Configuració Face ID i codi d'accés → Protecció contra robatori de dispositiu`
    -   Android: `Configuració → Seguretat i privadesa → Altres configuracions: Més seguretat i privadesa → Seguretat: Protecció contra robatori`
-   **Activa el seguiment dels teus dispositius per si els perds,** la qual cosa et permet localitzar-los i esborrar-los de forma remota iniciant sessió en un lloc web si els perds.
    -   Instruccions per a:
        -   [iOS i macOS](https://support.apple.com/en-us/HT210400) (Trobar el meu)
        -   [Android](https://support.google.com/android/answer/6160491?hl=en) (Find Hub)
        -   [Windows](https://support.microsoft.com/en-us/account-billing/find-and-lock-a-lost-windows-device-890bf25e-b8ba-d3fe-8253-e98a12f26316) (Trobar el meu dispositiu)
-   **Desactiva la connectivitat 2G al teu telèfon (només Android)**. La tecnologia de xarxa mòbil 2G està obsoleta i té vulnerabilitats de seguretat que permeten als estafadors enviar missatges de text falsos. Per desactivar-la a Android:
    -   `Configuració → Xarxa i Internet → Targetes SIM → [Nom del teu operador] → Permet 2G: Desactivat`
    -   Si aquesta opció no apareix, obre l'aplicació Telèfon i introdueix `*#*#4636#*#*.` Apareixerà una pantalla `de proves`. Selecciona `Informació del telèfon` i després canvia el `camp Tipus de xarxa preferit` al mateix que la selecció actual, però sense `GSM`. Per veure què significa cada acrònim, consulta [la pàgina](https://en.wikipedia.org/wiki/Comparison_of_mobile_phone_standards#Comparison_of_wireless_Internet_standards) de la Viquipèdia [«Comparació dels estàndards sense fil](https://en.wikipedia.org/wiki/Comparison_of_mobile_phone_standards#Comparison_of_wireless_Internet_standards)».
-   **Per als dispositius Android, assegura't que Google Play Protect estigui activat** si fas servir la Google Play Store:
    -   A l'aplicació Google Play: icona de perfil `→ Play Protect → Configuració → Analitza les aplicacions amb Play Protect`

#### Protegeix l'ordinador
-   **Activa el tallafoc del teu ordinador:**
    -   macOS: `Preferències del sistema → Seguretat i privadesa → Tallafocs`.
    -   Windows 10/11: `Inici → Configuració → Actualització i seguretat → Seguretat de Windows → Tallafocs i protecció de xarxa → Tallafocs de Microsoft Defender: Activat`
    -   **GNU/Linux:** Comprova primer quin tallafoc tens instal·lat. Si administres l'ordinador a distància, assegura't que les regles permetin la teva connexió abans d'activar-lo.
        - **Ubuntu, Debian i Linux Mint:** Si tens instal·lat UFW, comprova'n l'estat amb `sudo ufw status`. Si està inactiu, pots activar-lo amb `sudo ufw enable` i tornar-ne a comprovar l'estat.
        - **Fedora, Red Hat Enterprise Linux i openSUSE:** Si utilitzes *firewalld*, comprova si està actiu amb `sudo firewall-cmd --state`. Si està instal·lat però inactiu i el sistema utilitza *systemd*, pots activar-lo amb `sudo systemctl enable --now firewalld`.
        - **Arch Linux i derivades:** Si encara no tens cap tallafoc configurat, consulta la documentació de la distribució per instal·lar i configurar UFW o *firewalld*. Tria una sola eina per gestionar les regles.
-   **Desactiva l'accés remot del teu ordinador:**
    -   macOS: `Preferències del sistema → Compartició → Inici de sessió remot, Gestió remota`.
    -   Windows 10/11: `Configuració → Sistema → Escriptori remot → Escriptori remot: Desactivat`.
    -   **GNU/Linux:** Revisa per separat l'escriptori remot i l'accés per SSH. A la configuració del GNOME o del KDE, desactiva la compartició de pantalla i l'escriptori remot si no els necessites. Si tens instal·lat un servidor OpenSSH i no el fas servir, consulta com desactivar-lo a la teva distribució. En sistemes amb *systemd*, el servei es pot dir `ssh.service` o `sshd.service`. Comprova també si `ssh.socket` pot activar-lo quan arriba una connexió. **Si hi accedeixes per SSH, assegura't de tenir una altra via d'accés abans de desactivar-lo.**
-   **Configura un programari antivirus bàsic al teu ordinador:**
    -   macOS: No cal res.
    -   Windows 10/11: `Inici → Configuració → Actualització i seguretat → Seguretat de Windows → Protecció contra virus i amenaces`
    -   **GNU/Linux:** Si vols analitzar fitxers puntualment, per exemple abans de compartir-los amb persones que utilitzen Windows, pots instal·lar **ClamAV** des del gestor de paquets de la distribució.
-   **Si utilitzes Microsoft Office: desactiva les macros.** Les macros són fragments petits de codi que automatitzen accions que poden ser explotades per atacants. Tot i això, de vegades poden ser útils, per això recomanem l'opció `Desactiva totes les macros amb notificació`, que et permet executar manualment macros de fonts de confiança.
    -   Instruccions per a:
        -   [macOS](https://support.microsoft.com/en-us/office/enable-or-disable-macros-in-office-for-mac-c2494c99-a637-4ce6-9b82-e02cbb85cb96)
        -   [Windows](https://support.microsoft.com/en-us/office/macros-in-office-files-12b036fd-d140-4e74-b45e-16fed1a7e5c6), que pot requerir [configuracions especials per a l'Excel](https://support.microsoft.com/en-us/office/change-macro-security-settings-in-excel-a97c09d2-c082-46b8-b19f-e8621e8fe373)

#### Protegeix l'encaminador Wi-Fi de casa

-   **Inicia la sessió al tauler d'administració i configuració.** Normalment s'hi pot accedir anant a `http://192.168.0.1` al teu navegador web. Si no, consulta les instruccions que van amb el teu router.
-   **Actualitza la informació d'inici de sessió del panell de control si la contrasenya és senzilla.**
-   **Revisa els dispositius que estan connectats actualment a la teva xarxa.** Potser hauràs d'explorar fins que trobis el `control d'accés`. Assegura't de saber què és cada dispositiu de la llista.
-   **Desactiva les opcions següents si les veus.** (Busca-les a `la configuració avançada` o a `les funcions de passarel·la`):
    -   UPnP (Universal Plug and Play)
    -   WPS (Wi-Fi Protected Setup)
    -   Gestió remota
-   **Comprova si hi ha actualitzacions de programari.** Busca els apartats de manteniment, microprogramari (*firmware*) o actualització del sistema. Si no els trobes, consulta la documentació del fabricant.

### 🔑 Xifra les dades dels teus dispositius

_Recorda, el xifratge només és totalment eficaç quan el dispositiu està apagat!_

-   **Xifra el disc dur del teu ordinador.**
    -   Instruccions per a:
        - [macOS](https://support.apple.com/en-us/HT204837).
        - [Microsoft Windows](https://support.microsoft.com/en-us/windows/device-encryption-in-windows-10-ad5dcf4b-dbe0-2331-228f-7925c2a3012d) (utilitza [BitLocker](https://docs.microsoft.com/en-us/windows/security/information-protection/bitlocker/bitlocker-overview) si està disponible).
        -   **GNU/Linux:** En moltes distribucions pots activar el xifratge amb **LUKS** durant la instal·lació. Comprova quines particions es xifraran i desa la frase de desbloqueig en un lloc segur. Si ja tens el sistema instal·lat, fes una còpia de seguretat abans de modificar les particions i consulta la documentació de la distribució.
-   **Xifra l'emmagatzematge del telèfon.**
    -   iOS: Xifra automàticament.
    -   Android: Gairebé sempre xifra automàticament. Verifica-ho anant a `Configuració → Seguretat → Xifratge`.
-   **Xifra els teus discs durs de còpia de seguretat.**
    -   Instruccions per a:
        - [macOS (si utilitzes Time Machine)](https://support.apple.com/en-ca/guide/mac-help/mh21241/mac)
        - [Microsoft Windows](https://web.archive.org/web/20250123165604/https://techjury.net/blog/how-to-encrypt-your-hard-drive/)
        -   **GNU/Linux:** **Formatar una partició n'esborra totes les dades.** Abans de continuar, copia els fitxers en una altra unitat, comprova que els pots recuperar i verifica que has seleccionat la partició correcta. Amb l'aplicació *Discs* del GNOME, pots formatar la partició de la unitat externa amb ext4 i protegir-la amb una contrasenya mitjançant LUKS. Si necessites compatibilitat amb altres sistemes operatius, també pots valorar [VeraCrypt](https://veracrypt.io/en/Home.html).

### 🗓️ Atura les invitacions malicioses al calendari

Evita que les invitacions de calendari de persones que no coneixes apareguin automàticament al teu calendari; aquestes invitacions es poden utilitzar per enviar enllaços maliciosos.

-   [Configuració de](https://calendar.google.com/calendar/r/settings) Google Calendar `→ Configuració d'esdeveniments → Afegeix les invitacions al meu calendari: Quan responc a la invitació per correu electrònic`
-   Outlook: `Fitxer → Opcions → Calendari → Acceptació o rebuig automàtics → Acceptar/Rebre automàticament i Suprimir les reunions cancel·lades`
-   iCloud: A iOS: Ves a `Configuració → [El teu nom] → iCloud → Dades emmagatzemades a iCloud: Veure-ho tot → Calendari iCloud → Enviar i rebre → Rebre` i selecciona `Correu electrònic` per a cada compte.

---
_👍👍 Enhorabona! Ja has revisat la configuració dels comptes i els dispositius. Ara et mereixes un descans. Quan tornis, repassarem com reaccionar davant de situacions habituals, com ara rebre un missatge sospitós._

---

## 💪🏽 Intermedi: Revisió d'hàbits i reflexos

### 🎣 Vigila amb els intents de suplantació d'identitat (phishing)

En un intent de suplantació d'identitat (*phishing*), algú es fa passar per una persona o una entitat de confiança per aconseguir que li donis la contrasenya o altres dades d'accés. Aquestes precaucions et poden ajudar a detectar l'engany.

-   **Confia en la teva intuïció.** Si sents que alguna cosa no va bé —ja sigui per la manera com està escrit el text, l'aspecte dels gràfics o una sol·licitud inusual per primera vegada d'un proveïdor de serveis—, probablement ho sigui.
-   **Verifica qui ho envia.** Revisa el nom de l'emissor, el número de telèfon o l'adreça de correu electrònic. Si és un correu electrònic, assegura't de llegir atentament la part que ve després del símbol `@`.
-   **Tingues present que les dades del remitent es poden falsificar.** Que reconeguis el nom, l'adreça de correu o el número de telèfon no garanteix que el missatge sigui autèntic.
-   **Pensa-t'ho dues vegades abans de fer clic en un enllaç.** Quan tinguis dubtes, examina atentament el domini de l'enllaç. Per veure'l sense obrir l'enllaç:
    -   En dispositius mòbils:
        -   iOS: Mantén premut l'enllaç fins que aparegui una previsualització. A la part superior dreta, prem `Oculta la previsualització`. A partir d'aleshores, l'iOS mostrarà l'URL complet cada vegada que mantinguis premut un enllaç.
        -   Android: Mantén premut un enllaç.
    -   En ordinador:
        -   Firefox, Chrome, Edge: Quan el cursor del ratolí es posa sobre un enllaç o botó, l'URL complet apareixerà a la part inferior esquerra.
        -   macOS Safari: Per activar aquesta funció, ves a `Visualització → Mostra la barra d'estat`
        -   macOS Mail: Passa el cursor del ratolí per sobre d'un enllaç i espera uns segons que aparegui un missatge emergent.
-   **Després de fer clic en enllaços, escaneja la barra d'adreces URL del teu navegador web.**
    -   Hi ha una icona d'advertiment vermella o una etiqueta de 'No segur'? Això significa que el lloc web s'està executant sense xifrar en `http` (en lloc `d'https`).
    -   L'adreça de domini està mal escrita?
-   **Si tens dubtes, no facis clic a l'enllaç.** Si el missatge fa referència a una operació o a un compte, entra directament a l'aplicació o al web oficial per comprovar-ne els detalls.

### 🗄️ Ves amb compte amb els fitxers adjunts

-   **No descarreguis ni obris adjunts innecessaris.**
    -   En cas de dubte, respon a l'enviament original per preguntar què és.
    -   Al correu electrònic, previsualitza els fitxers adjunts dins de l'aplicació o el lloc web. A Gmail i Proton Mail, simplement fent clic a l'adjunt es mostra la seva previsualització, que s'executa en un entorn segur dins del programa de correu.
    -   Demana al remitent que utilitzi un servei d'intercanvi de fitxers (Dropbox, Google Drive, Tresorit), que també tenen el seu propi sistema de previsualització en línia.
-   **Abans de pujar un fitxer sospitós a [VirusTotal](https://www.virustotal.com/), comprova si pot contenir informació sensible.** Els fitxers que hi envies es poden compartir amb investigadors de seguretat. Si el fitxer és confidencial o no saps què conté, no el pugis.

### 🫡 Digues sí a les actualitzacions

-   **Sistemes operatius dels dispositius:** si reps una notificació als teus dispositius per actualitzar el sistema operatiu, fes-ho com més aviat millor.
-   **Aplicacions:** si veus notificacions sobre actualitzacions disponibles, fes-les i actualitza l'aplicació.
-   **Actualitzacions del microprogramari *(firmware)*:** Comprova ocasionalment si hi ha actualitzacions del microprogramari per al teu *router* i altres dispositius connectats a Internet.

### 🙅🏾 No ho facis a casa (ni enlloc)

-   **No carreguis el telèfon en estacions o ports de càrrega públics.** Suposen un risc perquè els atacants podrien robar-te les dades. En lloc d'això, utilitza una bateria externa o porta el teu propi adaptador per connectar-lo directament a la presa de corrent.
-   **No connectis a l'ordinador memòries USB o unitats d'emmagatzematge que no coneguis.** Poden contenir programari maliciós.
-   **No introdueixis contrasenyes en navegadors integrats a l'aplicació.** Quan una aplicació mòbil et permet navegar per una pàgina web sense obrir el navegador web (és a dir, un navegador integrat a l'aplicació), l'aplicació pot registrar els llocs web que visites i el que hi escrius. Per tant, no hi escriguis res de sensible.
-   **No utilitzis Google/X/Twitter/Facebook per registrar-te o iniciar sessió en altres serveis,** ja que això proporciona a aquestes plataformes dades innecessàries sobre tu. Cada servei hauria de tenir el seu propi compte.

### 🏊🏼‍♀️ Altres hàbits saludables

-   **Reinicia el telèfon i l'ordinador un cop per setmana apagant-los i tornant-los a engegar** per netejar la memòria temporal (RAM) i perquè funcionin més fluidament.
-   **Quan descarregues una nova aplicació mòbil, comprova-ho dues vegades per confirmar que és la correcta.** Moltes aplicacions falses enganyen la gent fent servir un nom o una icona lleugerament modificats d'una aplicació existent i popular.
-   **Revisa regularment les aplicacions instal·lades al teu telèfon.** Elimina les que ja no fas servir.
-   **Esborra adequadament els teus dispositius abans de donar-los o regalar-los.** Si has xifrat els teus telèfons i ordinadors (com s'ha suggerit abans), un restabliment de fàbrica estàndard funcionarà en la majoria de casos.
    -   Si vols una capa de seguretat addicional per a les unitats de disc del teu ordinador, consulta [la guia de Wired sobre aquest tema](https://www.wired.co.uk/article/securely-wipe-android-iphone-hard-disk).
-   **Has d'enviar una contrasenya a algú? Separa-la per la meitat i envia-la per dos canals diferents.** Per exemple, envia la meitat de la contrasenya per correu electrònic i l'altra meitat per telèfon.

### 🆘 Informa't sobre la funció SOS d'emergència del teu telèfon

-   iOS: `Configuració → SOS d'emergència`
-   Android: `Configuració → Seguretat i emergència → SOS d'emergència`

---

_🥳 La seguretat digital també depèn dels hàbits de cada dia. Torna a aquest apartat sempre que et calgui. Al nivell següent veuràs com recuperar part del control sobre les dades que les empreses recullen i comercialitzen._

---

## 🧗🏿‍♀️ Nivell 3: Millora la teva privadesa digital

### ⚙️ Ajusta amb precisió la configuració de la teva privadesa

#### A les xarxes socials i a les aplicacions de missatgeria
-   **Revisa la configuració de privadesa de les xarxes socials i les aplicacions de missatgeria que fas servir sovint.** Comprova qui pot veure el teu contingut, quina informació teva es fa pública i què comparteixes amb aplicacions de tercers o anunciants.
-   **Sempre que puguis, desactiva les confirmacions de lectura a les aplicacions de missatgeria.** Així podràs decidir quan respons sense que els altres sàpiguen si ja has llegit el missatge.
-   Aquí tens enllaços i instruccions per a les plataformes/aplicacions més utilitzades:
    -   **Plataformes/aplicacions amb configuració de privadesa disponible a través d'un navegador d'escriptori:**
        -   Facebook: [Revisió de la privadesa](https://www.facebook.com/privacy/checkup/)
        -   Google: [Revisió de la privadesa](https://myaccount.google.com/intro/privacycheckup)
        -   YouTube: [Confidencialitat de la compte](https://www.youtube.com/account_privacy)
        -   X/Twitter: [Privadesa i seguretat](https://twitter.com/settings/privacy_and_safety)
        -   Reddit: [Seguretat i privadesa](https://www.reddit.com/settings/privacy)
        -   Bluesky: [Privadesa i seguretat](https://bsky.app/settings/privacy-and-security)
    -   **Plataformes/aplicacions amb configuració de privadesa només disponible completament a través de la seva aplicació mòbil:**
        -   Instagram: `Configuració → Privadesa`
        -   WhatsApp: `Configuració → Compte → Privadesa`
        -   Snapchat: `Configuració → Controls de privadesa`
        -   TikTok: `Perfil → Configuració i privadesa → privadesa`
        -   Telegram: `Configuració → Privadesa i seguretat`
        -   Signal: `Configuració → Privadesa`
-   **Limita com Facebook et fa un seguiment en altres llocs web** eliminant i desconnectant [l'activitat fora de Facebook](https://www.facebook.com/off_facebook_activity).

#### En comptes de correu electrònic i de xarxes socials
-   **Revisa `les aplicacions de tercers` o `les aplicacions connectades` vinculades a les principals plataformes de xarxes socials/correu electrònic.** Aquestes aplicacions de tercers/connectades tenen accés a les teves dades i podrien estar-les venent. Instruccions per a:
    -   [Google](https://support.google.com/accounts/answer/3466521?hl=en)
    -   [Facebook](https://www.facebook.com/help/211829542181913)
    -   [Instagram](https://www.facebook.com/help/instagram/1144624522593085)
    -   [X/Twitter](https://help.twitter.com/en/managing-your-account/connect-or-revoke-access-to-third-party-apps)

#### Als comptes de correu electrònic
-   **Evita que les imatges es carreguin automàticament als teus correus electrònics**, perquè les empreses les utilitzen com una manera de fer-te un seguiment.
    -   Gmail: A l'ordinador, ves a `Configuració ⚙️ → Mostra tota la configuració → General → Imatges` i tria l'opció de preguntar abans de mostrar imatges externes. Si confies en un remitent, pots permetre que se'n mostrin sempre les imatges des d'un dels seus missatges. Per canviar aquesta preferència, obre els detalls del remitent amb la fletxa de la capçalera del missatge.
    -   Proton Mail: No cal, ja que tenen una funció que carrega les imatges als seus propis servidors abans d'enviar-t'les. [Més informació aquí](https://proton.me/support/protonmail-images).
    -   Tuta Mail: Per defecte, les imatges externes no es carreguen. Si vols permetre que es carreguin sempre les d'un remitent concret, obre l'avís que hi ha sota les dades del remitent i tria l'opció de confiar-hi sempre. Al mòbil, toca primer `Més`. Per desfer el canvi, obre el menú dels tres punts de la part superior dreta i tria `Bloqueja el contingut extern`.
#### Al teu telèfon
-   **Revisa quines aplicacions del teu telèfon intel·ligent tenen accés a les teves dades de localització.** Desactiva l'accés per a les aplicacions que no el necessiten i minimitza el nombre d'aplicacions que rastregen la teva ubicació.
    -   iOS: `Configuració → Privadesa i seguretat → Serveis de localització`
    -   Android: `Configuració → Ubicació → Permisos de ubicació de les aplicacions`
-   **Desactiva el teu identificador publicitari únic** perquè els anunciants no et puguin localitzar tan fàcilment:
    -   iOS: `Configuració → Privadesa i seguretat → Rastreig → Permetre que les aplicacions sol·licitin fer un seguiment: Desactivat`
    -   iOS: `Configuració → Privadesa i seguretat → Publicitat d'Apple → Anuncis personalitzats: Desactivat`
    -   Android: `Configuració → Seguretat i privadesa → Privadesa → Anuncis → Esborra l'identificador d'anuncis`
-   A iOS, desactiva la configuració que permet a les aplicacions fer un seguiment de la teva activitat en altres aplicacions i llocs web:
    -   `Configuració → Privadesa i seguretat → Rastrejament → Permetre que les aplicacions sol·licitin rastrejar: Desactivat`
-   **A Android, desactiva l'escaneig passiu de Wi-Fi i Bluetooth.**
    -   `Configuració → Ubicació → Serveis de ubicació → Escaneig de Wi-Fi`
    -   `Configuració → Ubicació → Serveis de ubicació → Escaneig de Bluetooth`
-   **Elimina qualsevol aplicació que no reconeguis o que no hagis utilitzat des de fa molt de temps.** Sempre les pots tornar a descarregar si cal, tot i que hi ha algunes aplicacions que vénen amb el sistema operatiu i que no es poden eliminar.
    -   **Assegura't de buscar també aplicacions ocultes.** Instruccions per a:
        -   iOS: A la pantalla d'inici, continua lliscant cap a l'esquerra fins que arribis a la pantalla `de la Biblioteca d'aplicacions`. Desplaça't fins a la part inferior, al grup `Ocultat`. Toca per obrir-lo i desbloqueja'l amb Face ID o codi d'accés.
        -   Android: Consulta totes les aplicacions, incloses les ocultes, a `Configuració → Aplicacions → Veure totes les aplicacions`
-   **Elimina els teclats de tercers del teu telèfon.** Sovint comparteixen el que escrius amb el fabricant del programari.
    -   Aquests teclats s'instal·len com a aplicacions a iOS i Android, així que dedica temps a revisar totes les aplicacions instal·lades per trobar-los i eliminar-los.
    -   Si necessites utilitzar un teclat de tercers, assegura't que sigui un projecte de codi obert que altres hagin verificat i que no comparteixi les teves dades amb tercers.
#### Al teu ordinador
-   **Desactiva el seguiment publicitari als ordinadors amb Windows.** Instruccions per a:
    -   [Windows 10](https://privacyinternational.org/guide-step/4344/opt-out-targeted-ads-windows)
    -   [Windows 11](https://www.pcmag.com/how-to/how-to-remove-annoying-ads-from-windows-11)
#### En altres dispositius connectats a Internet

-   **Si et preocupa la privadesa, no utilitzis Amazon Echo (altaveus) ni Ring (sistema de seguretat domèstic).** Tots dos tenen un historial de violacions de la privadesa. Si ja en tens, aquí tens algunes mesures de mitigació:
    -   Amazon Echo: Desactiva les comandes de veu prement el botó físic que sembla un cercle amb una línia travessada. Altrament, tot el que diguis s'enviarà als seus sistemes en el núvol per a l'anàlisi.
    -   Amazon Echo i Ring: Desactiva la funció "Amazon Sidewalk" que comparteix la teva connexió a Internet amb desconeguts seguint [aquestes instruccions](https://allaboutcookies.org/opt-out-amazon-sidewalk).
-   **Considera desactivar els comandaments per veu als teus altaveus intel·ligents.** Els comandaments per veu poden ser una comoditat, però només funcionen perquè s'envien fragments d'àudio als servidors del fabricant del dispositiu per processar el que has dit.
-   **Si les ordres de veu són importants per a tu, aquí tens algunes maneres de tenir certa privadesa amb elles:**
    -   **Google Nest:** ves a [Controls d'activitat](https://myaccount.google.com/activitycontrols/audio) de Google Home i desmarca `Inclou enregistraments d'àudio`.
    -   **Apple HomePod:** al telèfon vinculat a l'altaveu, ves a: `aplicació Home → [icona de l'HomePod] → Configuració de l'accessori → Anàlisi i millora` i desactiva totes les opcions.
    -   **Sonos:** Consulta [les suggerències de la Fundació Mozilla](https://www.mozillafoundation.org/en/privacynotincluded/sonos-smart-speakers/).
-   **Si tens un televisor intel·ligent, desactiva el reconeixement automàtic de continguts (ACR).** Aquesta funció permet al fabricant fer un seguiment del que mires.
    -   Instruccions de: [Consumer Reports](https://www.consumerreports.org/privacy/how-to-turn-off-smart-tv-snooping-features-a4840102036/)

### 🕸️ Actualitza el navegador web del teu telèfon i del teu ordinador

-   **Canvia el navegador si fas servir Chrome o Edge,** tots dos tenen un historial pèssim pel que fa a la protecció de la teva privadesa.
    -   Per a iOS: utilitza Safari.
    -   Per a macOS: instal·la [el Firefox](https://www.firefox.com) o fes servir el Safari.
    -   Per a Android/Windows: instal·la [el Firefox](https://www.firefox.com).
-   **Revisa la configuració de privadesa del teu navegador web**
    -   Al teu mòbil:
        -   Safari d'iOS: `[iOS] Configuració → Aplicacions → Safari → Privadesa i seguretat`. Assegura't que els opcions `«Evita el seguiment entre llocs` », `«Amaga l'adreça IP»` i `«Advertiment de llocs web fraudulents»` estiguin activades.
        -   Firefox per a Android: `[Firefox] Configuració → Privadesa i seguretat`, activa `el mode només HTTPS` i `la protecció reforçada contra el seguiment`.
    -   Al teu ordinador:
        -   Safari de macOS: `Preferències → Privadesa`, marca les caselles de `Seguiment de llocs web` i `Amaga l'adreça IP`
        -   Firefox per a macOS/Windows: `Preferències → Privadesa i seguretat`, activa `la Protecció de seguiment millorada` (qualsevol opció), `No em segueixis` i `el Mode només HTTPS` (desplaça't fins a la part inferior).
-   **Instal·la aquestes extensions/components addicionals per al navegador web** per bloquejar anuncis intrusius i seguidors si el teu navegador els admet. Assegura't que estiguin actives fins i tot en mode privat/incògnit.
    -   [uBlock Origin](https://ublockorigin.com/)
    -   [uBlock Origin Lite](https://github.com/uBlockOrigin/uBOL-home) (si el teu navegador no és compatible amb uBlock Origin)
    -   [Privacy Badger](https://privacybadger.org/)
-   **Revisa les altres extensions/add-ons del teu navegador web.**
    -   Comprova quins permisos/accés té cadascun d'ells:
        -   Safari d'iOS: `[iOS] Ajustaments → Aplicacions → Safari → General: Extensions`, després toca l'extensió per veure'n els detalls.
        -   Firefox per a Android: `[Firefox] Configuració → Avançat: Extensions`, després toca l'extensió i, a continuació, toca `Permisos`.
        -   Safari de macOS: barra de menú superior: `Safari → Configuració... → Extensions`
        -   macOS Firefox: Barra de menú superior: `Eines → Extensions i temes`, després fes clic a cada extensió per veure'n més detalls i, a continuació, fes clic a la pestanya `Permissions i dades`.
        -   Firefox per a Windows: `→ Extensions i temes`, després fes clic a cada extensió per veure'n més detalls i, a continuació, fes clic a la pestanya `Permisos i dades`.
    -   Els únics que haurien de poder llegir les dades de la teva pàgina web són:
        -   Les nostres recomanacions anteriors (uBlock Origin/uBlock Origin Lite, Privacy Badger)
        -   La teva extensió de gestor de contrasenyes (si fas servir un gestor de contrasenyes al teu ordinador)
        -   Extensions/add-ons fets per la mateixa empresa que el navegador (p. ex. el Facebook Container de Firefox)
    -   Desactiva o elimina qualsevol altra extensió/add-on que tingui accés de lectura.        
-   **En lloc d'obrir una `finestra privada/incògnita nova` al teu navegador habitual, fes servir un navegador separat amb més privadesa** quan vulguis un seguiment mínim. És possible que aquests navegadors no funcionin tan bé per a l'ús diari, però és perquè tenen proteccions addicionals. A més, quan hi ha dues aplicacions separades, és menys probable que barregis les finestres privades i les no privades.
    -   Per a macOS, Windows i GNU/Linux: [Mullvad Browser](https://mullvad.net/en/browser)
    -   Per a iOS i Android: [Firefox Focus](https://www.firefox.com/browsers/mobile/focus/)

### 📊 Revisa quines dades tenen sobre tu aquestes grans plataformes tecnològiques

Suprimeix tot allò que no necessitis, si hi ha opcions per fer-ho:
-   **Google:** [La meva activitat](https://myactivity.google.com)
-   **Facebook:** [La teva informació de Facebook](https://www.facebook.com/settings?tab=your_facebook_information)
-   **Amazon:** [Configuració de privadesa d'Alexa](https://www.amazon.com/b/?node=19149164011)
-   **Microsoft:** [Privadesa del compte](https://account.microsoft.com/privacy)

### 💪🏽 Revisió d'hàbits i reflexos (edició de privadesa digital)

#### La regla d'or
**Publica menys informació personal en línia.** Això inclou informació que es pot utilitzar per identificar-te, rastrejar-te o estafar-te (adreces, números de telèfon, data de naixement, etc.), així com fotos de casa teva i del teu veïnat.

#### Compte amb el que dius als grups en línia
**No diguis res del que et puguis penedir en un grup «privat»** a Slack, Discord, Facebook, xat de grup de WhatsApp, canal de Telegram o qualsevol fòrum en línia «privat». Vet aquí per què:
1.  **Qualsevol persona del grup pot filtrar les dades.**
2.  **Els administradors solen tenir accés a tot el que hi ha dins del grup,** incloses les missatges eliminades i les missatges directes privades entre dues persones.
3.  **El que dius es pot rastrejar fins al número de telèfon o l'adreça de correu electrònic del teu compte.** Fins i tot si no fas servir el teu nom o la teva foto reals.
    -   Per evitar-ho a Telegram, ves a `Configuració → Privadesa i seguretat → Número de telèfon` i, a continuació, configura:
        -   `Qui pot veure el meu número de telèfon` a `Ningú`.
        -   `Qui em pot trobar pel meu número` a `Els meus contactes`.

#### Comprova quan es fa públic el teu nom com a simpatitzant o donant
**Comprova sempre si el teu nom apareix públicament en línia per subscripcions, micromecenatges, peticions i donacions.** Això és especialment rellevant si tens un nom únic.

Algunes plataformes que faciliten aquestes coses sovint tenen configuracions de privadesa, així que el millor és crear-hi un compte per tenir un cert control sobre el que es mostra públicament. Alguns exemples de configuracions de privadesa importants però sovint passades per alt:
-   **Patreon:** `Configuració → Comptes → Privadesa`: Desactiva tant `el Perfil públic complet` com `el Perfil de comunitat`.
-   **Indiegogo:** Al menú, ves a `Les meves campanyes`. Si vols amagar un projecte del teu perfil públic:
    -   A sota `Campanyes que he finançat`, selecciona `Accions: Amaga la contribució`.
    -   Aleshores la pàgina es refresca, però el projecte simplement s'ha desplaçat a `Campanyes que segueixo`. Allà, selecciona `Accions: Deixa de seguir`.Patreon: Configuració → Comptes → Privadesa: Desactiva tant el Perfil públic complet com el Perfil
-   **GoFundMe:** Al menú, ves a `El teu impacte`. A continuació, ves a qualsevol campanya a la qual hagis donat suport. Allà, a sota `Les teves donacions`, pots canviar si el teu nom apareix públicament.

#### Altres recomanacions
-   **Crea un compte separat amb un pseudònim per deixar ressenyes de negocis locals** (a Google Maps, Yelp, etc.) si n'escrius moltes. Altrament, les ressenyes es mostraran amb el teu nom real i podrien revelar la teva ubicació.
-   **Si tens un domini web, assegura't que la privadesa WHOIS/de domini estigui activada.** Molts registradors de dominis i proveïdors d'allotjament web ofereixen aquesta funció gratuïtament i la tenen activada per defecte.

---

_👍👍👍 Ja has completat el nivell 3! Ara tens més control sobre les dades que comparteixes. Fes una pausa abans de passar al nivell 4, on trobaràs més eines i consells per protegir la teva privadesa en línia._

---

## 🤾🏻‍♀️ Nivell 4: Consells i eines per fer més coses

### 🔐 Afegeix una capa de protecció als fitxers sensibles

-   **Identifica els fitxers que vols mantenir en privat.** Poden ser fotos personals, còpies escanejades del passaport o documents financers.
-   **Crea una caixa forta xifrada i protegida amb contrasenya per als fitxers de l'ordinador:**
    -   Eina recomanada: [Cryptomator](https://cryptomator.org/).
    -   Pots desar la caixa forta al núvol o a l'ordinador. Tria l'opció que et convingui més segons com en vulguis fer les còpies de seguretat.
    -   Mou els teus fitxers a aquesta caixa forta segura. Assegura't d'esborrar les còpies originals un cop hagin estat traslladades a la caixa forta.
-   **Per als documents del telèfon, hi ha diverses opcions:**
    -   Crea un caixa forta similar amb una aplicació com [Cryptomator](https://cryptomator.org/)(💰 per a mòbils).
    -   Si tens un pla de pagament per a un gestor de contrasenyes, les aplicacions també et permeten desar fitxers en una secció anomenada `documents` o `adjunts`. 💰
    -   L'aplicació Files d'iOS té una funció `de bloqueig de PDF` per a fitxers individuals.
    -   Android Files de Google et permet crear una `carpeta segura` [seguint aquestes instruccions](https://support.google.com/files/answer/9935264).
-   **Per a les fotos i vídeos del telèfon, utilitza les funcions de les aplicacions de fotos predeterminades:**
    -   Fotos d'iOS: obre la foto i toca el botó `…` a la part superior dreta. Toca `Amaga`. Això posarà la foto en una carpeta `Amagada` a l'aplicació Fotos (a sota `d'Utilitats`) que només es pot desblocar amb FaceID o un codi d'accés.
    -   Android Google Photos: [Segueix aquestes instruccions](https://support.google.com/photos/answer/10694388?co=GENIE.Platform%3DAndroid&oco=1) i llegeix amb atenció la secció sobre còpies de seguretat automàtiques.
    -   Galeria d'Android: L'aplicació de galeria bàsica no admet fotos ocultes, així que descarrega una aplicació de galeria alternativa com [Fossify Gallery](https://github.com/FossifyOrg/Gallery) i activa la protecció amb contrasenya per als elements ocults a la configuració.

### 💰 Millora el teu equipament

-   **Compra una pantalla de privadesa per al teu portàtil i telèfon.** Aquestes làmines adhesives eviten que els curiosos vegin el que hi ha a la pantalla. Exemples per a:
    -   Portàtils: [Filtres de privadesa 3M](https://www.3m.com/3M/en_US/p/c/office-supplies/workstation-accessories/screen-filters-protectors/laptop-filters/)
    -   iPhone: [Spigen EZ FIT GLAS.tR Privacy](https://www.spigen.com/collections/iphone-13-pro/products/iphone-13-pro-screen-protector-ez-fit-glas-tr-privacy)
-   **Col·loca un adhesiu (o una coberta per a la webcam) sobre la càmera frontal del teu portàtil.**
    -   Si compres una tapa per a la càmera web d'un portàtil, assegura't que tingui menys de 0,1 mm de gruix perquè no afecti el tancament del portàtil.
-   **No utilitzis els dispositius que et proporciona la teva empresa per a assumptes personals.** Tingues dispositius separats per a la teva vida laboral i personal o, si és massa complicat tenir-ne diversos, utilitza el teu dispositiu personal per a tot. Els dispositius configurats pels llocs de treball sovint tenen sistemes de monitorització que es poden fer servir malament durant les disputes.
-   **Compra un telèfon mòbil que sempre rebi les últimes actualitzacions de programari** i, en el cas d'Android, que no instal·li aplicacions ni complements de sistema innecessaris.
    -   **Primera opció: Fairphone.** Aquests dispositius destaquen pel seu compromís de suport a molt llarg termini (fins a 8-10 anys d'actualitzacions de seguretat segons el model) i utilitzen un Android net sense aplicacions innecessàries. A més, estan dissenyats perquè **l'usuari els pugui reparar fàcilment** a casa (pots comprar peces de recanvi oficials com pantalles o bateries a la seva [botiga de recanvis](https://www.google.com/search?q=https://shop.fairphone.com/es/spare-parts)) i permeten instal·lar sistemes operatius alternatius centrats en la privadesa.
    -    Segona opció: Apple iPhone. Apple té un historial de donar suport als dispositius durant molt de temps.
    -   Tercera opció: Google Pixel. Els telèfons Pixel reben les actualitzacions d'Android directament de Google i venen amb una instal·lació d'Android més o menys «pura».
    -   Per a altres telèfons Android:
        -   Investiga per trobar un telèfon que a) no afegeixi massa programari innecessari a la seva instal·lació d'Android, b) apliqui ràpidament els pegats de seguretat que publica el projecte Android de Google i c) garanteixi actualitzacions de programari per al seu maquinari durant molt de temps.
        -   Evita els telèfons Android més barats de grans empreses com Samsung, Xiaomi o OPPO: tenen un historial d'afegir aplicacions innecessàries i intrusius. Per exemple, [la plataforma d'aplicacions](https://www.techfinitive.com/explainers/what-is-app-cloud-delete/) de Samsung [que instal·la aplicacions sense permís i recull dades sobre tu sense consentiment](https://www.techfinitive.com/explainers/what-is-app-cloud-delete/).
-   **Utilitza un servei de VPN de pagament** tant quan siguis en una xarxa pública (p. ex., un cafè) com quan siguis a casa (per reduir les dades que comparteixes amb la teva companyia de telefonia/internet).
    -   Evita els serveis de VPN gratuïts perquè sovint recuperen la inversió venent les teves dades.
    -   VPN recomanades: [Mullvad](https://mullvad.net), [IVPN💰](https://www.ivpn.net/)
    -   _Tingues en compte que, tot i que el  iCloud Private Relay és similar a una VPN, només s'aplica al trànsit a través del navegador web Safari._

### 🔡 Utilitza aplicacions amb xifratge d'extrem a extrem

#### Per a missatgeria i trucades segures

-   **Utilitza aplicacions amb protocols de xifratge d'extrem a extrem de codi obert i temporitzadors de missatges efímers fàcils d'utilitzar.**
    -   Aplicacions recomanades:
        -   [Signal](https://signal.org/): Registra't amb un número de telèfon.
        -   [Wire](https://wire.com/): Registra't amb una adreça de correu electrònic.
    -   Configura els missatges perquè desapareguin. Tria un interval que et sigui còmode.
        -   **Signal:** Ves a `Configuració → Privadesa → Missatges que desapareixen → Temporitzador per defecte per a xats nous`.
        -   **Wire:** No hi ha cap configuració a nivell d'aplicació. L'has de configurar per a cada conversa tocant/fent clic a la icona del temporitzador ⏱.
    -   Aquestes aplicacions també xifren les trucades de vídeo i veu d'extrem a extrem, així que continua utilitzant-les sempre que sigui possible.
-   **El xifratge d'extrem a extrem per a trucades de vídeo/veu amb més de 5 persones potser no val la pena.** Hi ha diverses raons:
    -   És difícil mantenir la privadesa en trucades de grup grans, ja que sovint es converteixen en esdeveniments quasi públics a causa del gran nombre de participants.
    -   El suport per a trucades de vídeo/veu xifrades d'extrem a extrem per a grups més grans és limitat, i la majoria de plataformes encara recullen les metadades de la teva trucada fins i tot quan el xifratge d'extrem a extrem està activat.

#### Per a compartir fitxers en línia i fer còpies de seguretat

-   **Desa i comparteix fitxers al núvol utilitzant el xifratge d'extrem a extrem.**
    -   Aplicacions recomanades: [Tresorit](https://tresorit.com/), [Proton Drive](https://proton.me/drive) 💰
    -   Per a iCloud: activa la Protecció de dades avançada. [Consulta les instruccions d'Apple](https://support.apple.com/en-us/HT212520).
    -   _Recorda: els fitxers emmagatzemats a Dropbox i Google Drive no estan xifrats d'extrem a extrem._
-   **Fes còpia de seguretat dels teus fitxers en línia amb una plataforma amb xifratge d'extrem a extrem.**
    -   Aplicació recomanada: [Arq](https://www.arqbackup.com/) 💰

### 😷 Reforça la seguretat de les aplicacions de missatgeria

#### Tingues en compte què poden veure els altres en una conversa de grup

Per afegir-te a una conversa, sovint cal un número de telèfon o un nom d'usuari. **Abans d'entrar en un grup, comprova quines dades teves podran veure els altres membres.** La visibilitat del número de telèfon, el nom i la foto de perfil depèn de l'aplicació i de la configuració de privadesa.

Què poden veure els altres membres del grup a cada aplicació?

-   **Signal:** Per defecte, només veuen el teu número les persones que ja el tenen desat als contactes. Pots compartir un nom d'usuari per iniciar una conversa sense donar el número. Consulta [les opcions de privadesa del número de telèfon](https://support.signal.org/hc/en-us/articles/6712070553754-Phone-Number-Privacy-and-Usernames).
-   **Wire:** nom d'usuari (ningú més pot veure l'adreça de correu electrònic o el número de telèfon que vas fer servir per registrar el teu compte)
-   **Telegram:** número de telèfon per defecte (però pots configurar un nom d'usuari i deixar de compartir el teu número de telèfon)
-   **WhatsApp:** número de telèfon

Si no vols donar el teu número de telèfon personal, considera obtenir un número de telèfon virtual d'un dels proveïdors que esmentem en el nostre article sobre `com ocultar la teva identitat per a cites en línia, esdeveniments o organitzar activitats`.

#### Utilitza les funcions de seguretat i privadesa específiques de l'aplicació

##### Signal

-   **Configura un nom d'usuari** perquè la gent et trobi amb aquest nom en lloc del teu número de telèfon. Per crear un nom d'usuari:
    -   `Configuració →` \[Toca la icona del teu perfil o el teu nom\] `→ @ Nom d'usuari`
-   **Amaga el teu número de telèfon.**
    -   Ves a `Configuració → Privadesa → Número de telèfon` i estableix ambdós a `Ningú`.
-   **Activa la capa addicional de protecció amb codi PIN** i evita que altres iniciïn la sessió amb el teu número de telèfon.
    -   `Configuració → Compte → Bloqueig de registre: Activat`
    -   `Configuració → Compte → Bloqueig de registre: Activat`
-   **Amaga els teus missatges del canviador d'aplicacions del telèfon** (perquè els teus missatges no es mostrin accidentalment a altres aplicacions) activant `la seguretat de la pantalla`:
    
    -   `Configuració → Privadesa → Amaga la pantalla a Canviador d'aplicacions` [ALERT This is not valid]
-   **Amaga els teus missatges de la funció Recall de Microsoft Windows.**
    
    -   L'aplicació de sobretaula de Signal les amaga per defecte, però comprova-ho doblement anant a `Configuració → Privadesa → Seguretat de la pantalla`.
-   **Evita que els missatges apareguin a les finestres de notificació.**
    
    -   `Configuració → Notificacions → Contingut de les notificacions: Mostra → Sense nom ni contingut`

##### Telegram

-   **Activa la verificació de dos passos** per evitar que algú mogui el teu compte sense el teu permís.
    -   `Configuració → Privadesa i seguretat → Verificació en dos passos`
-   **Amaga el teu número de telèfon:**
    -   `Configuració → Privadesa i seguretat → Número de telèfon`, i després estableix `Qui pot veure el meu número de telèfon` a `Ningú`.
-   **Comença les converses amb `Inicia un xat secret` perquè estiguin xifrades d'extrem a extrem.** Totes les altres converses i grups **no** ho estan. _Malauradament, això significa que els teus missatges no apareixeran a l'aplicació d'escriptori o web._ Aquesta opció està disponible fent clic al menú dels tres punt del perfil de la persona amb qui vols mantenir la conversa.

##### WhatsApp

-   **Activa les notificacions de seguretat a WhatsApp** per rebre una notificació quan una persona amb qui parles canvia a un dispositiu nou.
    -   `Configuració → Compte → Seguretat → Mostra notificacions de seguretat en aquest telèfon: Activat`
-   **Activa la verificació en dos passos** per evitar que algú mogui el teu compte sense el teu permís:
    -   `Configuració → Compte → Verificació de dos passos: Activa`
-   **Si fas còpies de seguretat dels xats, assegura't que estiguin xifrats d'extrem a extrem** o desactiva'ls del tot.
    -   `Configuració → Xats → Còpia de seguretat de xats → Còpia de seguretat amb xifratge d'extrem a extrem`
    -   Per als usuaris d'iOS que fan servir `la còpia de seguretat d'iCloud` (que no està xifrada d'extrem a extrem) per a fer una còpia de seguretat de tot el telèfon, assegura't que el WhatsApp no estigui inclòs en el procés. No s'ha de confondre aquesta `còpia de seguretat d'iCloud` amb la funció de còpia de seguretat interna del WhatsApp, que també utilitza iCloud.
        -   `[iOS] Configuració →` El teu nom `→ iCloud → Gestiona l'emmagatzematge → Còpies de seguretat →` Dispositiu `→ WhatsApp: Desactivat`
-   **Atura la descàrrega automàtica de totes les fotos i vídeos que reps:**
    -   `Configuració → Xats → Desa a la carpeta de fotos: Desactivat`

### 🙃 Protegeix la resta dels teus comptes

Al nivell 2 has creat contrasenyes úniques per als comptes més importants. Ara toca revisar la resta. Com que pot portar força feina, pots fer-ho ara o reservar-hi una estona un altre dia.

-   **Fes una llista de tots els comptes actius i dels comptes que continguin la teva informació privada.** No et preocupis per trobar tots els comptes, sempre els podràs gestionar més endavant.
-   **Si ja no utilitzes un compte, considera iniciar-hi la sessió per desactivar-lo o suprimir-lo.** Potser alguns comptes tenen un valor sentimental, però la majoria no.
-   **Per als comptes que vulguis conservar, assegura't que cadascun utilitzi una contrasenya única i difícil d'endevinar.** Revisa les nostres recomanacions `de nivell 2` sobre com crear bones contrasenyes si cal.
    -   Si utilitzes un gestor de contrasenyes, ara és el moment de transferir-hi tot:
        -   La manera més ràpida d'introduir les dades és iniciar la sessió i desconnectar-te de cada compte al teu ordinador, i deixar que l'extensió/add-on del navegador del gestor de contrasenyes capturi les dades automàticament.
        -   En alguns casos, el gestor de contrasenyes pot advertir-te que la contrasenya que tens és feble. Si és així, dedica un minut més al lloc web del compte per canviar-la per una nova contrasenya.
        -   Quan hagis acabat, utilitza la funció de monitoratge del teu gestor de contrasenyes per comprovar les contrasenyes emmagatzemades i veure si són massa curtes, si s'han reutilitzat o si ja s'han filtrat com a part d'una filtració de dades. A 1Password, aquesta funció s'anomena `Watchtower`, i a Bitwarden s'anomena `Vault Health Report`.Considera utilitzar un sobrenom o només el teu nom de pila (si el teu nom de pila és comú on vius).

---

_👍👍👍👍 Enhorabona, has completat els quatre nivells! Has reforçat la seguretat dels comptes i els dispositius i has revisat quines dades comparteixes. És un bon moment per celebrar-ho._

_Tot seguit trobaràs recomanacions per a situacions concretes i, més endavant, eines per a persones amb coneixements tècnics. Si ara mateix cap escenari s'ajusta al teu cas, pots deixar-ho aquí i tornar-hi quan et calgui._

---

## 🤹🏻 Escenaris

---

### 👤 Oculta la teva identitat per a cites en línia, esdeveniments o organització

#### No utilitzis el teu nom complet

-   **Considera utilitzar un sobrenom** o només el teu nom de pila (si el teu nom de pila és comú on vius). Això és especialment important si el teu nom complet és molt singular, la qual cosa fa que sigui molt fàcil cercar-lo en línia.
-   **Considera utilitzar un pseudònim persistent o una identitat col·lectiva,** especialment si ets una figura pública. Per a més informació sobre com i per què, consulta:
    -   Tactical Tech: [Zen i l'art de fer que la tecnologia treballi per a tu](https://gendersec.tacticaltech.org/wiki/index.php/Complete_manual#Creating_and_managing_identities_online)

#### Obtén un número de telèfon secundari

Per a les aplicacions de missatgeria que utilitzen el número de telèfon com a identificador principal (p. ex., Signal, WhatsApp, Telegram), obtén un número secundari a:

-   **Serveis en línia de pagament 💰** (més fiables)
    -   [Hushed::](https://hushed.com) Ofereix números dels EUA, del Canadà i del Regne Unit
    -   [Burner::](https://www.burnerapp.com/) Ofereix números dels EUA i del Canadà
-   **Serveis en línia gratuïts 🆓**
    -   [TextNow::](https://www.textnow.com/) Ofereix números dels EUA i del Canadà amb publicitat
    -   [Google Voice::](https://voice.google.com/about) Ofereix un número gratuït dels EUA, però només està disponible als EUA
-   **Les teves companyies telefòniques locals 💰**
    -   Obtén un pla de targeta SIM prepagament o econòmic

_Nota: Si perds o et dones de baixa el número de telèfon secundari, altres persones el poden comprar i suplantar la teva identitat._

#### Obtén un àlies de correu electrònic

Per a llocs i serveis que utilitzen el correu electrònic com a identificador principal/nom d'usuari, crea un compte de correu electrònic nou 🆓 o un àlies de correu electrònic que reenviï al teu compte principal des de:

-   [SimpleLogin](https://simplelogin.io) Amb seu a Suïssa (com a part del grup Proton Mail/VPN)
-   [addy.io](https://addy.io): Amb seu al Regne Unit i a la UE

#### Compra en línia de manera anònima

-   **Registra't per obtenir una targeta de crèdit virtual centrada en la privadesa 💰** de [Privacy](https://privacy.com/) (només disponible als EUA). Ajuda a) a ocultar la teva identitat al venedor i b) a ocultar al banc què has comprat.
-   **Compra una targeta de crèdit prepagament en una botiga de conveniència local.** Però tingues cura, aquestes targetes no sempre funcionen per a compres en línia, depenent d'on et trobis.
-   **Obtén una targeta de crèdit virtual per a proves gratuïtes** a [Do Not Pay](https://donotpay.com/learn/virtual-credit-cards/) per a aquells casos en què vulguis registrar-te en un període de servei gratuït però no vulguis facilitar la informació real de la teva targeta de crèdit.
-   **Demana que et paguin amb targetes regal**, que es poden utilitzar a les botigues sense rastreig.

#### Crea un àlies en línia no rastrejable

Tot i que facis servir aquests serveis, els tribunals poden obligar les empreses a lliurar informació sobre tu. Si et trobes en una situació d'alt risc, potser hauràs d'aplicar totes aquestes mesures i prendre'n d'altres. En trobaràs un exemple a [Com crear una identitat en línia](https://geminiimatt.medium.com/creating-an-online-persona-deb4cd8c7f46), de Matt Mitchell.

---

### 🗃️ Fes còpies de seguretat de les teves dades

Si perds un dispositiu o algú hi accedeix sense permís, una còpia recent et pot estalviar la pèrdua de fotos, documents i altres dades. **Comprova que pots recuperar els fitxers abans de necessitar-los.**

#### Còpies de seguretat del telèfon o la tauleta

##### iPhone i iPad

Pots combinar dues opcions. Consulta les [instruccions d'Apple](https://support.apple.com/en-ca/guide/iphone/iph3ecf67d29/ios) per configurar-les.

- **A l'iCloud:** activa la còpia automàtica. Si no tens prou espai gratuït, pots ampliar-lo amb iCloud+ 💰. Segueix [aquests passos](https://support.apple.com/en-us/108756) per activar la protecció avançada de dades, que amplia el xifratge d'extrem a extrem a les còpies de seguretat. Abans, configura un mètode de recuperació del compte.
- **A l'ordinador:** connecta-hi el dispositiu amb un cable. Si tens prou espai al disc, pots fer la còpia manualment sense cap cost addicional. Marca `Xifra la còpia de seguretat local` i desa la contrasenya en un lloc segur. La necessitaràs per restaurar la còpia.

##### Android

- **Al compte de Google:** segueix les [instruccions de Google](https://support.google.com/android/answer/2819582) per activar la còpia automàtica amb Google One i consultar quines dades inclou. Si superes l'espai disponible, pot ser que necessitis un pla de pagament 💰. Algunes dades tenen una capa addicional de xifratge vinculada al PIN, al patró o a la contrasenya de bloqueig del dispositiu.
- **A l'ordinador:** connecta-hi el telèfon amb un cable USB i selecciona l'opció de transferir fitxers. Pots copiar-hi fotos i documents, però això no inclou necessàriament les dades de les aplicacions ni la configuració del telèfon.

Revisa per separat les aplicacions que més t'importen. Algunes, com les de missatgeria, tenen un sistema de còpies propi.

#### Còpies de seguretat de l'ordinador en una unitat externa

##### macOS

Amb *Time Machine* pots fer còpies automàtiques en una unitat externa i recuperar versions anteriors dels fitxers. Segueix les [instruccions d'Apple](https://support.apple.com/104984) i activa l'opció de xifrar les còpies.

##### Windows

L'[Historial de fitxers](https://support.microsoft.com/windows/backup-and-restore-with-file-history-7bf065bf-f1ea-0a78-c1cf-7dcf51cc8bfc) desa automàticament còpies de les carpetes incloses a les biblioteques de Windows. Comprova que hi siguin totes les que necessites. Per xifrar la unitat externa, consulta les [instruccions de BitLocker](https://support.microsoft.com/en-us/windows/bitlocker-drive-encryption-76b92ac9-1040-48d6-9f5f-d14b3c5fa178). Si la teva edició de Windows no permet activar BitLocker, combinar VeraCrypt amb l'Historial de fitxers és més complex. Aquí tens [un exemple de configuració](https://usercomp.com/news/1480091/veracrypt-drive-for-win-11-file-history).

##### GNU/Linux

A Debian, Ubuntu, Linux Mint, Fedora, openSUSE, Arch Linux i altres distribucions pots fer servir [Pika Backup](https://apps.gnome.org/app/org.gnome.World.PikaBackup/). El trobaràs al gestor de programari si hi tens configurat Flathub. També el pots utilitzar amb KDE Plasma, Cinnamon o Xfce.

1. Connecta una unitat externa i crea una configuració de còpia nova. Tria una carpeta de la unitat com a destinació.
2. Activa el xifratge i desa la contrasenya en un lloc segur, separat de la unitat.
3. Revisa les carpetes incloses i les exclusions. Comprova especialment si tens fitxers fora de la carpeta personal.
4. Fes la primera còpia i programa les següents. La unitat ha d'estar disponible quan es faci la còpia.
5. Obre l'arxiu de còpia, recupera un document en una altra carpeta i comprova que el pots obrir. Quan acabis, expulsa la unitat de manera segura.

**Pika Backup protegeix els fitxers personals.** Si també utilitzes Timeshift o Snapper per recuperar l'estat del sistema, comprova què inclouen les instantànies. Les que desis al mateix disc es poden perdre si el disc falla.

#### Còpies de seguretat de l'ordinador al núvol

Una unitat externa sol ser més econòmica. Una còpia addicional al núvol 💰 et pot ajudar si perds alhora l'ordinador i la unitat.

- Per fer còpies de molts fitxers de l'ordinador, valora [Arq](https://www.arqbackup.com/), [Backblaze](https://www.backblaze.com/) o [IDrive](https://www.idrive.com). Comprova la compatibilitat amb el teu sistema operatiu i les opcions de xifratge abans de contractar el servei. A Backblaze i IDrive, busca l'opció de clau de xifratge privada (*private encryption key*) i revisa com es fa la restauració.
- Per a carpetes o fitxers concrets, valora [Tresorit](https://tresorit.com/) o [Proton Drive](https://proton.me/drive). Si sincronitzes carpetes, comprova durant quant de temps pots recuperar els fitxers esborrats. Una supressió també es pot sincronitzar.

---

### ✊🏾 Participa en una manifestació

Les precaucions que et convenen depenen de la teva situació i del lloc on siguis. Aquí ens centrem en recomanacions generals de seguretat digital.

#### Abans de sortir

##### Protegeix les comunicacions

- **Fes servir una aplicació de missatgeria amb xifratge d'extrem a extrem i activa els missatges temporals.** Repassa l'apartat de missatgeria del nivell 4.
- **Torna a comprovar les opcions de privadesa** de cada aplicació.
- **Amaga el contingut de les notificacions a la pantalla de bloqueig.** Els noms dels menús poden variar segons la versió i el fabricant.
  - **iOS:** ves a `Configuració → Notificacions → Mostra les previsualitzacions` i tria que només es mostrin quan el telèfon estigui desbloquejat.
  - **Android:** a `Configuració → Notificacions → Notificacions a la pantalla de bloqueig`, amaga el contingut sensible.
- Apaga el telèfon i torna'l a engegar per reiniciar les aplicacions i alliberar memòria temporal.

##### Limita el registre de la ubicació

**Desactivar l'historial i esborrar les dades anteriors són dues accions diferents.** Abans d'esborrar res, comprova si necessitaràs conservar alguna dada.

- **iPhone:** a `Configuració → Privadesa i seguretat → Localització → Serveis del sistema`, busca els llocs significatius. Pots desactivar-ne el registre i esborrar-ne l'historial.
- **Android i Google Maps:** toca la foto de perfil a Google Maps i obre la [cronologia](https://support.google.com/maps/answer/6258979). Revisa si està activada i tria si vols eliminar un període concret o tot l'historial. Revisa també l'activitat al web i en aplicacions del compte de Google, que es gestiona per separat.
- **Si no necessites la ubicació durant una estona**, pots desactivar-la a `Configuració → Privadesa i seguretat → Localització` a l'iPhone o a `Configuració → Ubicació` a Android. Tingues en compte com afectarà la navegació i les aplicacions que facis servir per tornar a casa.

##### Revisa la connexió a les xarxes 2G

La connexió a la xarxa mòbil pot revelar una ubicació aproximada encara que hagis desactivat la localització. Les estacions base falses, també anomenades *IMSI catchers*, poden captar identificadors de la SIM. Desactivar el 2G redueix l'exposició a alguns riscos, però no impedeix tota localització.

- **Android:** a `Configuració → Xarxa i Internet → Targetes SIM → [operador]`, desactiva `Permet 2G` si l'opció està disponible. Si no hi apareix, consulta el fabricant abans de modificar el tipus de xarxa preferit. Pots consultar aquesta [comparació dels estàndards de telefonia mòbil](https://en.wikipedia.org/wiki/Comparison_of_mobile_phone_standards) per interpretar les sigles.
- **iPhone:** el [mode d'aïllament](https://support.apple.com/105120), a `Configuració → Privadesa i seguretat`, restringeix diverses funcions, entre les quals hi ha la connexió 2G en versions compatibles. Està pensat per a situacions d'alt risc. Revisa les limitacions abans d'activar-lo i valora després si encara el necessites.

##### Revisa què portes al telèfon

- Repassa les fotos, les converses i les notes que contenen dades sensibles teves o d'altres persones. Conserva una còpia segura del que necessitis abans d'eliminar res. Consulta també l'escenari *Fes neteja de missatges i dades antics*.
- Limita les dades accessibles des del dispositiu. Pots tancar la sessió dels comptes que no necessitis o desinstal·lar temporalment algunes aplicacions. Comprova abans que podràs tornar-hi a accedir. Si et va bé, apunta en un paper què has canviat, deixa'l a casa i reinicia el telèfon.

##### Altres preparatius

- Deixa escrit un missatge per a una persona de confiança o un servei d'assistència jurídica. Així el podràs enviar de seguida en cas de detenció o d'emergència.
- Porta el número de contacte fora del mòbil. Per exemple, te'l pots escriure al braç amb un retolador permanent.
- Carrega del tot el telèfon i porta una bateria externa.
- Si fas servir l'empremta o el reconeixement facial, valora desactivar-los abans de sortir. Comprova que recordes el codi. Les normes sobre l'accés forçós als dispositius varien segons la jurisdicció.
- Si et preocupa que et reconeguin en imatges, tingues present que la roba, els tatuatges i altres trets visibles et poden identificar. Una mascareta que només cobreix el nas i la boca no garanteix l'anonimat. Abans de cobrir-te la cara, informa't de la normativa local.

##### Per què en general desaconsellem els telèfons d'un sol ús?

Un telèfon d'un sol ús (*burner phone*) és un mòbil amb una SIM que es compra per fer-lo servir durant poc temps. La idea és limitar les dades que et vinculen al dispositiu i les que hi trobaria algú que te'l prengués. A la pràctica, hi ha inconvenients.

- Comprar el telèfon i la SIM i configurar comptes nous requereix temps i diners.
- El lloc on l'actives i les persones amb qui et comuniques poden revelar qui ets.
- Portar un telèfon d'un sol ús pot despertar sospites.

En molts casos és més viable limitar la informació que fas pública. Repassa l'escenari anterior sobre com protegir la teva identitat en cites, esdeveniments i activitats col·lectives.

##### Et convé tenir un segon telèfon?

Un segon telèfon es pot reutilitzar en diferents ocasions. Hi pots tenir només les dades imprescindibles, sense comptes personals de correu o xarxes socials, fotos familiars ni grups d'amistats.

Cal mantenir-lo, actualitzar-lo i assumir-ne el cost. A més, si també portes el mòbil habitual, continues exposant les dades que hi tens. Això en limita la utilitat si decideixes participar en una activitat quan ja ets fora de casa.

Per a la majoria de persones és més pràctic protegir bé el telèfon habitual i revisar què hi guarden. Valora un segon dispositiu si tens temps i recursos per mantenir-lo.

#### Durant la manifestació

Si creus que et poden detenir o prendre el telèfon de manera imminent, valora apagar-lo si ho pots fer amb seguretat. En un dispositiu xifrat, després de reiniciar-lo cal introduir el codi per accedir a les dades protegides.

##### Respecta la privadesa quan facis fotos o enregistris vídeos

- Evita captar cares. Pots fotografiar la gent d'esquena, tot i que la roba o altres detalls també poden identificar-la. Si és imprescindible documentar un incident, diferencia l'original de la còpia que faràs pública.
- **Abans de publicar res, difumina les cares a la còpia** i revisa el resultat, fotograma a fotograma si cal. Al mòbil pots fer servir [l'eina de Signal](https://signal.org/blog/blur-tools). A l'ordinador tens [Image Scrubber](https://everestpipkin.github.io/image-scrubber/), d'Everest Pipkin, per a fotografies i [l'eina de YouTube](https://support.google.com/youtube/answer/9057652?hl=en) per a vídeos.
- **Elimina les metadades d'ubicació de la còpia que comparteixis.** A l'ordinador pots utilitzar [Image Scrubber](https://everestpipkin.github.io/image-scrubber/) per a les fotos. A l'iPhone pots compartir una captura de pantalla després de revisar què hi apareix. A Android tens [Scrambled Exif](https://gitlab.com/juanitobananas/scrambled-exif). Comprova el fitxer final abans d'enviar-lo.

##### Ajuda a localitzar les dades mèdiques d'emergència

Si algú perd el coneixement, demana ajuda immediatament i truca al número local d'emergències (112 a la Unió Europea). Segueix les instruccions que et donin. **No retardis la trucada per buscar dades mèdiques.**

Si pots ajudar els serveis d'emergència, comprova si la persona porta una polsera, una placa, un penjoll o una targeta amb un contacte d'emergència o un codi QR. Si ha configurat la informació mèdica al mòbil, pot estar disponible sense desbloquejar-lo.

- **iPhone:** a la pantalla del codi, toca `Emergència → Dades mèdiques`.
- **Android:** a la pantalla de bloqueig, busca `Emergència` i, si hi apareix, l'opció d'informació mèdica.

---

### 🫶🏾 Organitza un grup de suport mutu

En un grup de suport mutu coincideixen persones amb experiències i coneixements de seguretat digital molt diferents. Si algú comparteix un document per error o perd el telèfon, pots limitar les conseqüències amb algunes decisions prèvies.

- **Limita les dades que et permeten identificar dins del grup.** Pots fer servir un sobrenom o només el nom de pila si és habitual on vius. Com a imatge de perfil, tria un dibuix o una foto d'un animal en lloc d'una foto teva.
- **Decideix qui necessita accés a cada dada privada**, com ara els contactes de les persones ateses o les contrasenyes compartides.
  - Crea grups de permisos segons els projectes i les responsabilitats de cada persona. Revisa els accessos quan algú canviï de tasca o deixi el grup.
  - Separa la informació en documents amb permisos diferents. Per exemple, qui prepara els lots d'aliments pot necessitar saber quants en calen, però no les adreces de les famílies.
  - Encarrega la gestió dels documents a una o dues persones que coneguin bé les pràctiques de seguretat digital. En concentracions de risc, procura que puguin donar suport des de casa.
- **Reserva el correu electrònic per donar d'alta els comptes.** Per a les converses internes, tria un canal més privat. Els correus generen metadades i sovint queden desats durant anys en diverses bústies.
- **Si el grup es reuneix en un espai públic**, repassa les recomanacions de l'escenari *Participa en una manifestació*.
- **Si la teva tasca et dona visibilitat pública**, per exemple en entrevistes o al carrer, valora demanar que retirin la teva foto i el nom complet dels webs de la feina o del centre educatiu. Això pot reduir el risc que algú els assetgi per la teva vinculació amb el grup.

#### Tria una aplicació de missatgeria per a grups privats

De vegades cal trobar un equilibri entre la seguretat de l'aplicació i la facilitat amb què tothom la pot fer servir. **Tria una aplicació que admeti missatges temporals i activa'ls.** Acorda amb el grup quant de temps han de durar. Recorda que qualsevol participant pot copiar-los o fer-ne una captura abans que desapareguin.

**[Signal](https://www.signal.org/)**

- ✅ Les converses de grup tenen xifratge d'extrem a extrem i admeten trucades de veu i de vídeo.
- ✅ Per defecte, només veuen el teu número les persones que ja el tenen desat. A `Configuració → Privadesa → Número de telèfon`, pots triar `Ningú` tant per a qui el pot veure com per a qui et pot trobar pel número. Això no esborra el número de les agendes dels altres.
- ❌ Si esborres el xat del teu dispositiu, no desapareix dels dispositius de la resta del grup.
- Per activar els missatges temporals, toca el nom del grup a la part superior del xat i selecciona `Missatges temporals`.
- Si has creat el grup, revisa els `Permisos` i decideix si tothom pot afegir membres o si només ho poden fer les persones administradores.

**[Wire](https://app.wire.com/auth/#/)**

- ✅ Les converses de grup tenen xifratge d'extrem a extrem. Et pots identificar amb un nom d'usuari i tens opcions per suprimir converses de grup.
- ❌ Les trucades de veu i de vídeo en grup poden requerir un pla de pagament.
- Per enviar missatges temporals, toca la icona del temporitzador ⏱ a la part inferior de la conversa.

**[Telegram](https://telegram.org/)**

No el recomanem per a converses privades de grup, però és molt popular. Si el grup ja el fa servir, revisa aquestes opcions.

- ❌ Els xats de grup no tenen xifratge d'extrem a extrem. Les opcions per amagar el número i activar la supressió automàtica poden ser difícils de trobar.
- A `Configuració → Privadesa i seguretat → Número de telèfon`, tria `Ningú` per a qui pot veure el número i `Els meus contactes` per a qui et pot trobar pel número.
- Per activar la supressió automàtica, toca el nom del grup, obre el menú dels tres punts i busca `Supressió automàtica`. Pot ser que necessitis permisos d'administració.

**WhatsApp**

Tot i que les converses de grup tenen xifratge d'extrem a extrem, desaconsellem WhatsApp per a aquest ús.

- ❌ Si permets l'accés als contactes, l'aplicació pot compartir informació de l'agenda amb Meta. El xifratge del contingut tampoc no protegeix totes les metadades de les converses.
- ❌ Als grups ordinaris, els altres participants poden veure el teu número.
- ❌ Segons la configuració, les fotos i els vídeos es poden descarregar automàticament.
- ❌ El xifratge d'extrem a extrem de les còpies de seguretat s'ha de configurar per separat.

##### Difon avisos i novetats

Molts grups publiquen les novetats a Instagram o X (Twitter). Si prefereixes enviar avisos sense comentaris ni respostes, pots crear un canal de [Telegram](https://telegram.org/), públic i fàcil de trobar o privat i accessible per invitació. Les persones subscrites reben les publicacions directament al canal.

Per a una comunitat de fins a mil persones, també pots configurar un grup de [Signal](https://www.signal.org/) perquè només hi escrigui l'equip administrador.

1. Toca el nom o la imatge del grup i ves a `Permisos → Envia missatges → Només els administradors`.
2. Si vols facilitar les altes, activa l'enllaç del grup. Valora exigir l'aprovació de cada sol·licitud i desactivar l'enllaç quan acabi el període d'inscripció.

##### Acull nous membres en un espai obert

Quan el grup creix, pot ser útil tenir diverses sales de conversa en un mateix espai. [Slack](https://slack.com/), [Mattermost](https://mattermost.com/) i [Discord](https://discord.com/) ho permeten. Reserva aquests espais per a la difusió pública o per a converses que podries compartir amb un públic ampli. Mantén les dades privades dels membres i de les persones ateses en canals amb accés restringit.

##### Organitza videotrucades

No totes les aplicacions ofereixen xifratge d'extrem a extrem per a les videotrucades de grup. Fins i tot les que en tenen poden recollir metadades.

- **Per a grups de fins a deu persones**, recomanem [Signal](https://www.signal.org/). Les trucades estan xifrades d'extrem a extrem, però la qualitat es pot ressentir si la connexió és lenta. Consulta els [requisits i el límit de participants](https://support.signal.org/hc/en-us/articles/360052977792-Group-Video-Calling) abans d'organitzar una reunió més gran.
- **Per a grups més grans**, si tens experiència en administració de sistemes, pots allotjar [BigBlueButton](https://bigbluebutton.org/) o [Jitsi](https://jitsi.org/) en un servidor propi. Acorda amb el grup qui hi tindrà accés i quan s'esborraran els registres i els enregistraments. Gestionar el servidor no substitueix el xifratge.
- Si no disposes d'aquests recursos, pots valorar [Zoom](https://zoom.us/) o [Google Meet](https://meet.google.com/). Tots dos serveis recullen metadades i qui organitza la reunió necessita un compte. A Zoom, revisa com funciona el [xifratge d'extrem a extrem](https://support.zoom.us/hc/en-us/articles/360048660871-End-to-end-E2E-encryption-for-meetings) i tingues presents els [antecedents de problemes de seguretat](https://www.tomsguide.com/news/zoom-security-privacy-woes).

##### Tria eines de treball col·laboratiu

Google Workspace és molt conegut i funciona bé en dispositius mòbils. Algunes alternatives de codi obert permeten treballar amb menys dades personals. Abans de triar, comprova que tothom pugui accedir a les eines des del dispositiu que fa servir habitualment.

###### 1. Utilitza Google Workspace amb més privadesa

Quan treballes amb Documents, Fulls de càlcul o Drive, tingues presents tres limitacions.

1. Les persones que obren un fitxer poden veure el nom, la foto i l'adreça electrònica del compte que l'ha creat.
2. L'historial d'activitat pot identificar qui ha fet cada canvi.
3. En una configuració ordinària, el contingut no té xifratge d'extrem a extrem.

Per reduir l'exposició de dades personals, pots prendre aquestes mesures.

- **Si el document és intern**, comparteix-lo només amb les persones que el necessiten i dona'ls permís de lectura si no l'han d'editar.
- **Només si el contingut és públic**, pots crear una versió de lectura des de l'ordinador amb `Fitxer → Comparteix → Publica al web`. Aquesta vista pot evitar mostrar el perfil de l'autor, però [publicar al web](https://support.google.com/docs/answer/183965) pot fer que qualsevol persona accedeixi al contingut. Revisa també si els canvis posteriors es publicaran automàticament.
- Crea un compte separat per al grup i utilitza un pseudònim quan sigui possible. Si canvies el nom del perfil personal, el canvi també es pot reflectir a Gmail i a altres serveis de Google.
- Si el document permet editar sense iniciar sessió, obre'l en una finestra privada i comprova que no hi tens cap compte connectat. Si hi inicies sessió, les modificacions es poden vincular al compte.

###### 2. Treballa amb alternatives de codi obert

- **[Riseup Pad](https://pad.riseup.net/)** permet editar textos al navegador sense crear cap compte. Qualsevol persona amb l'enllaç pot modificar o esborrar el contingut. Els documents s'eliminen després de 60 dies d'inactivitat i tenen una durada màxima d'un any. Desa'n còpies si els necessitaràs més endavant.
- **[CryptPad](https://cryptpad.fr/)** permet editar textos, fulls de càlcul i presentacions al navegador amb xifratge d'extrem a extrem. En alguns dispositius mòbils els documents poden trigar a carregar-se.
- **[CryptDrive](https://cryptpad.fr/drive/) i [Proton Drive](https://proton.me/drive)** permeten desar fitxers i carpetes al núvol, compartir-los amb un enllaç i actualitzar-los després. Abans de difondre l'enllaç, obre'l sense iniciar sessió i comprova quines dades del perfil mostra. Encara que els destinataris no vegin el teu nom o correu, el servei pot vincular l'activitat al compte. Comprova l'espai disponible al pla gratuït.

---

### 🩸 Accedeix a serveis de salut reproductiva amb privadesa

En alguns llocs, buscar i rebre l'atenció que necessites et pot exposar a pressions o riscos. Tria les mesures que s'adaptin a la teva situació i que et permetin rebre assistència i mantenir el contacte amb el centre sanitari.

#### Busca informació

- **Per consultar informació de salut, pots fer servir el [navegador Tor](https://www.torproject.org/download/).** Evita iniciar sessió si no és necessari. Si t'identifiques, el servei pot relacionar la consulta amb el teu compte. Si tens un iPhone, tingues present que no hi ha una versió oficial del navegador Tor per a iOS. Pots utilitzar-lo en un ordinador de confiança.
- **Si necessites iniciar sessió, pensa quines dades quedaran registrades.**
  - Una xarxa privada virtual (VPN) limita el que el teu proveïdor d'Internet pot saber sobre els webs que visites. Cal que confiïs en el proveïdor de la VPN, i el web on t'identifiques continua sabent quin compte fas servir.
    - Opcions de pagament 💰: [Mullvad](https://mullvad.net) i [IVPN](https://www.ivpn.net/).
    - Opció gratuïta per a un dispositiu: [Proton VPN](https://protonvpn.com/free-vpn).
  - Obre una finestra privada o d'incògnit. Tanca totes les finestres privades quan acabis perquè el navegador no conservi l'historial local de la sessió. Les descàrregues i els marcadors poden quedar al dispositiu. També pots reservar un altre navegador per a aquestes consultes i fer-lo servir sempre en mode privat.
- **Abans de compartir informació, valora qui la necessita.** Si l'has d'enviar, tria una aplicació amb xifratge d'extrem a extrem i missatges temporals.

#### Parla'n amb persones de confiança

Fes servir una de les aplicacions recomanades a *Utilitza aplicacions amb xifratge d'extrem a extrem*, al nivell 4. Activa els missatges temporals i evita el correu ordinari i altres canals que deixin còpies duradores de la conversa.

#### Fes el seguiment del cicle menstrual

**Pots fer servir paper i llapis o una aplicació que desi les dades al dispositiu**, com ara [Euki](https://eukiapp.com/) o [drip](https://dripapp.org/). Pensa qui té accés al lloc on guardes el registre o al dispositiu que fas servir.

Si utilitzes les còpies de seguretat de l'iCloud i prefereixes que les dades de l'aplicació no s'hi incloguin, ves a `Configuració → [el teu nom] → iCloud → Gestiona l'emmagatzematge → Còpies de seguretat → [dispositiu]` i desactiva l'aplicació corresponent. Tingues present que, si perds el telèfon, potser no podràs recuperar aquestes dades.

#### Contacta amb un centre sanitari

- **Pregunta quines dades necessiten.** Per a una consulta informativa, potser pots utilitzar un sobrenom. Per rebre assistència, facilita les dades necessàries perquè et puguin identificar i atendre correctament.
- **Acorda com et poden contactar de manera segura.** Pots donar un número secundari amb una altra SIM o un número virtual. Comprova que hi puguis rebre les trucades del centre i revisa la política de privadesa del proveïdor i la jurisdicció on opera. A l'escenari sobre com protegir la identitat en cites i esdeveniments trobaràs una llista de serveis de números virtuals.
- **Si cal fer servir el correu, valora crear un compte específic** amb [Proton Mail](https://protonmail.com/) o [Tuta Mail](https://tutanota.com/). Comprova si el centre pot rebre i respondre missatges xifrats d'extrem a extrem. Quan escrius a un altre servei, pot caldre protegir el missatge amb una contrasenya acordada per un altre canal.
- **Si et preocupa què apareixerà a l'extracte bancari**, pregunta al centre quines formes de pagament accepta. Segons el lloc, pots pagar en efectiu, amb una targeta de prepagament adquirida en efectiu o, als Estats Units, amb una targeta virtual de [Privacy](https://privacy.com/). El mètode de pagament no elimina els registres del centre.

#### Desplaça't al centre sanitari

Si creus que el trajecte comporta riscos, revisa l'apartat *Participa en una manifestació*, especialment les recomanacions sobre ubicació i notificacions. Si et planteges deixar el telèfon a casa o a l'allotjament durant el darrer tram, assegura't abans que podràs arribar al centre, tornar i demanar ajuda si et cal.

#### Més informació per a les persones que viuen als Estats Units

- Kendra Albert, Maggie Delano i Emma Weil, [*Okay, Fine, Let’s Talk About Period Tracking: The Detailed Explainer*](https://medium.com/@maggied/okay-fine-lets-talk-about-period-tracking-the-detailed-explainer-2f45112eebb4), una anàlisi detallada sobre el seguiment del cicle menstrual (en anglès).

---

### 🛫 Travessa una frontera internacional

- **Abans de sortir, fes una còpia de seguretat i deixa-la a casa.** Així podràs recuperar les dades si perds algun dispositiu durant el viatge.
- **Porta només les dades que necessitis.** Si et retenen un dispositiu, també limites la informació de terceres persones que hi queda exposada.
  - Repassa l'escenari *Fes neteja de missatges i dades antics*.
  - Si utilitzes 1Password, el [mode de viatge](https://support.1password.com/travel-mode/) et permet retirar temporalment del dispositiu les caixes fortes que no et caldran.
  - Pots tancar la sessió d'alguns comptes i desinstal·lar aplicacions. Comprova abans com recuperaràs l'accés, sobretot si necessites un segon factor d'autenticació. Reinicia el telèfon després dels canvis. Si et va bé, anota en un paper què has canviat i deixa'l a casa.
  - Si tens prou pressupost i prefereixes un telèfon de viatge, configura'l des de zero. Afegeix-hi les aplicacions i els comptes a mesura que et facin falta. Comença almenys un mes abans i fes-lo servir com a telèfon principal durant una setmana per comprovar que no et falta res.
- **Revisa els perfils públics de les xarxes socials.** En alguns passos fronterers els poden consultar. Mira què hi veu algú que no et segueix. Valora arxivar publicacions antigues que es puguin malinterpretar i revisa amb un o dos mesos d'antelació les preferències de recomanació de continguts.
- **Endú-te només els dispositius imprescindibles.** Si viatges per feina, potser en tens prou amb els de l'empresa. Si pots fer totes les gestions amb el mòbil o la tauleta, pots deixar el portàtil a casa.
- **Revisa els adhesius dels dispositius.** Un símbol o un lema es pot interpretar de manera diferent en un altre país.
- **Decideix abans de sortir què faràs si et demanen que desbloquegis un dispositiu.** Els controls i les conseqüències de negar-t'hi varien segons el lloc i la teva situació. Si tens dubtes, demana assessorament jurídic abans del viatge.
- **Valora apagar els dispositius durant el pas fronterer.** Si el disc està xifrat, suspendre l'ordinador pot deixar les claus de xifratge a la memòria. En molts mòbils, després de reiniciar cal introduir el codi abans de poder tornar a fer servir la cara o l'empremta.
  - **GNU/Linux:** si utilitzes LUKS, comprova abans de sortir que saps desbloquejar el disc després d'una apagada completa. Tingues en compte la distribució del teclat a la pantalla de desbloqueig.
- **Si necessites tenir el telèfon encès**, pots reiniciar-lo i activar el mode d'avió. Comprova també si la Wi-Fi continua activa. Sense connexió, no es descarregaran missatges ni fitxers nous.
- **Si et preocupa perdre l'equipatge**, pots posar-hi una etiqueta localitzadora.
- **Comunica el número de vol i l'hora prevista d'arribada a algú de confiança.** Acordeu en quins moments us posareu en contacte, per exemple, després del control d'equipatge. Decidiu també quant cal esperar i amb quin professional o entitat cal contactar si no dones senyals de vida.
- **Si la situació et supera**, pregunta si pots retirar la sol·licitud d'entrada i tornar a casa. Informa't de les conseqüències abans de decidir-ho.

#### En situacions de risc molt elevat

*Algunes mesures excepcionals poden despertar sospites o deixar-te sense accés a informació que necessitis.*

- Valora amb una persona de confiança si convé que custodiï una part de la contrasenya. Si la necessites per accedir al dispositiu o al compte, dependràs de poder contactar-hi. Preveu què faràs si no està disponible.
- Tanca la sessió de tots els comptes importants o, si és viable, deixa els dispositius a casa.
- Consulta un professional del dret abans de sortir i porta'n les dades de contacte impreses.

---

### 🤐 Viatja a un lloc amb poca protecció de les dades personals o amb censura a Internet

- **Tingues present que l'operador de telefonia pot comunicar a tercers la teva ubicació i altres dades personals** sense demanar-te permís.
- **Si tens previst utilitzar una VPN, configura-la i prova-la abans del viatge.** Comprova si la normativa local en permet l'ús. Pot ajudar-te a mantenir l'accés a alguns serveis i limitar les dades que veu l'operador, però no et garanteix la connexió ni l'anonimat. Dues opcions de pagament són [Mullvad](https://mullvad.net/) i [IVPN](https://www.ivpn.net/) 💰.
- **Prepara alternatives per si et quedes sense Internet.**
  - Per intercanviar missatges per Bluetooth amb persones properes, pots provar [Bridgefy](https://bridgefy.me/). Obre l'aplicació amb connexió a Internet per configurar el compte i prova-la amb les altres persones abans de sortir. Evita compartir-hi informació sensible.
  - Per orientar-te sense connexió, descarrega amb antelació els mapes de la destinació a [Organic Maps](https://organicmaps.app/). Comprova que els pots consultar en mode d'avió.
- **Torna a valorar quines plataformes et convé utilitzar.** Consulta els informes de transparència per saber quantes sol·licituds d'informació reben de les autoritats i en quins casos faciliten dades.
  - [Google — Sol·licituds d'informació sobre usuaris](https://transparencyreport.google.com/user-data/overview)
  - [Facebook — Sol·licituds governamentals de dades d'usuaris](https://transparency.facebook.com/)
  - [X (Twitter) — Sol·licituds d'informació](https://transparency.twitter.com/en/reports/information-requests.html)
  - [Apple — Informe de transparència](https://www.apple.com/legal/transparency/)
- Esbrina on té la seu l'empresa i si té oficines al país o a la regió. Això pot influir en les obligacions que té davant les autoritats locals. Revisa també la política de privadesa del servei.

---

### 💻 Organitza un esdeveniment públic en línia

- **Parla com si fossis en un espai públic** i demana als assistents que facin el mateix. Algú podria enregistrar la sessió. Segons la plataforma i la configuració, el proveïdor també pot tenir accés a l'àudio, al vídeo i a les metadades de la reunió.
- **Limita els permisos del públic.** En la majoria d'actes a Zoom, per exemple, només cal que puguin compartir la pantalla les persones que hi intervenen.
- **Controla la difusió de l'enllaç.** Pots demanar inscripció prèvia i enviar les dades d'accés només a les persones inscrites. Si la reunió té contrasenya, evita publicar-la al costat de l'enllaç.
- **Prepara un pla de moderació abans de l'acte.**
  - Assigna a cada persona que t'ajudi el rol que necessiti dins de la plataforma, com ara coorganitzador, editor o moderador.
  - Feu una prova per comprovar qui pot filtrar comentaris, silenciar micròfons, bloquejar participants o impedir que tornin a entrar.
  - Acordeu què fareu si algú interromp l'acte de manera deliberada. Per exemple, una persona pot aturar la compartició de pantalla, una altra pot gestionar l'expulsió i una tercera pot informar el públic mentre es reprèn la sessió.

---

### 🥴 Assetjament en línia i divulgació malintencionada de dades personals (*doxxing*)

Quan algú publica sense permís dades personals com l'adreça de casa o el telèfon amb la intenció d'intimidar-te o exposar-te a altres agressions, parlem de *doxxing*. El risc depèn de les dades divulgades, de qui t'assetja, de la teva activitat i de les teves circumstàncies.

Les recomanacions següents són orientatives. Busca també el suport d'algú de la teva comunitat i recursos que s'ajustin al teu cas. **Si hi ha perill immediat, posa't en un lloc segur i demana ajuda als serveis d'emergència.**

#### Crea una xarxa de suport

##### Demana ajuda a una persona de confiança

No cal que ho afrontis en solitari. Pots demanar diferents tipus d'ajuda segons el que necessitis en cada moment.

- **Per començar**, demana a algú que t'escolti i t'ajudi a valorar la gravetat de les amenaces.
- **Si et va bé tenir companyia**, demana-li que sigui amb tu quan revisis els fets, recullis proves, denunciïs els abusos o bloquegis els comptes.
- **Si llegir els missatges et desborda**, demana-li que els revisi amb tu o que te'n faci un resum. Acordeu què et cal saber de seguida i què pot esperar. Evita compartir contrasenyes.
- **Per repartir la feina**, podeu crear un xat privat amb dues o tres persones més. Acordeu qui s'encarrega de cada tasca i quina informació es pot compartir.

Pots llegir la resta de recomanacions amb aquesta persona o passar-les-hi perquè t'ajudi a triar per on començar.

##### Avisa les persones que també en poden patir les conseqüències

Pensa tant en les amistats i els familiars que voldran saber com estàs com en els companys de feina i altres persones del teu entorn que podrien rebre missatges o trucades. Potser et poden ajudar en alguna tasca concreta.

Si la situació empitjora, prepareu una resposta breu per si algú desconegut o algun mitjà de comunicació s'hi posa en contacte. Busca també algú proper amb experiència en situacions de crisi que et pugui donar suport presencial.

##### Demana suport a les teves comunitats

- **Recorre als col·lectius en què participes**, tant dins com fora d'Internet. PEN America explica [com mobilitzar les comunitats que et poden donar suport](https://onlineharassmentfieldmanual.pen.org/deploying-supportive-cyber-communities/).
- Si vols explicar què t'ha passat, a la [plataforma de Right To Be](https://stories.righttobe.org/) pots trobar persones que t'ajudin a documentar o denunciar abusos a les xarxes socials i que et facin arribar missatges de suport. Abans de publicar res, comprova qui ho podrà llegir.

#### Esbrina què ha passat i segueix-ne l'evolució

##### Comprova quina informació teva és pública

- Busca el teu nom, els sobrenoms, els noms d'usuari i l'adreça postal a Google, Bing i altres cercadors. Afegeix `filetype:pdf` a la cerca per localitzar currículums o documents que et podrien haver passat per alt.
- Fes una cerca inversa amb les fotos que utilitzes més sovint als perfils públics.
- Cerca el teu nom i els teus àlies a les xarxes que fas servir i a les més populars de la zona on vius.
- Si vols aprofundir-hi, consulta la [guia d'Access Now per revisar la teva exposició pública](https://guides.accessnow.org/self-doxing.html).

##### Segueix les novetats i conserva les proves

- **Configura alertes** amb el teu nom i els noms d'usuari a [Talkwalker](https://www.talkwalker.com/alerts), [Google Alerts](https://www.google.com/alerts) o [Mention](https://mention.com) 💰.
- **Fes un seguiment de les pàgines que t'esmenten** i conserva còpies dels canvis rellevants. Pots valorar [ChangeTower](https://changetower.com/) o [Visualping](https://visualping.io/). Abans de donar una adreça a un servei extern, comprova que no sigui privada.
- **Registra cada incident** amb la data, l'hora, una descripció, l'URL i una captura de pantalla que mostri el context. Fes servir l'eina que et resulti més còmoda. Si tens moltes captures al mòbil, [Hunchly Mobile](https://hunch.ly/mobile) et pot ajudar a ordenar-les i anotar-les. Conserva els originals sense modificar i limita l'accés a les còpies.
- **Si et planteges emprendre accions legals**, demana assessorament sobre com conservar les proves. [Page Vault](https://www.page-vault.com) ofereix un servei de pagament per capturar pàgines web. Consulta si en el teu cas convé adreçar a la plataforma una [sol·licitud de conservació de proves](https://onlinesos.org/blog/evidence-preservation-i-e-litigation-hold-request).

#### Decideix com vols actuar

##### Opcions davant de qui t'assetja

Pots combinar diverses mesures i canviar d'estratègia a mesura que evolucioni la situació.

- **No respondre.** De vegades, qui busca una reacció perd l'interès si no l'obté. Pots conservar les proves sense establir contacte.
- **Rebaixar la tensió.** Si et sents segur i creus que pot ajudar, una resposta breu i serena pot evitar que el conflicte vagi a més. No tens cap obligació de respondre.
- **Silenciar el compte.** Deixaràs de trobar-te'n les publicacions sense voler. Si necessites saber què diu, pots demanar a algú que ho revisi per tu.
- **Bloquejar el compte.** Pot limitar els missatges i l'accés a les teves publicacions, segons la plataforma. L'altra persona se'n pot adonar i reaccionar-hi.
- **Fer-ho públic.** Pot mobilitzar suport, però també pot donar més difusió a les dades exposades i intensificar l'assetjament. Valora els riscos abans de publicar res.
- **Denunciar els fets.** Pots demanar a la plataforma que revisi el contingut o suspengui el compte. Valora també si convé denunciar-ho a la policia.
- **Buscar assistència jurídica.** Informa't de les opcions que tens al lloc on vius, dels terminis i del cost que poden comportar.

Si decideixes respondre, consulta les [pautes de PEN America per fer-ho amb seguretat](https://onlineharassmentfieldmanual.pen.org/guidelines-for-safely-practicing-counterspeech/).

##### Gestiona les trucades no desitjades

Potser encara no vols bloquejar un número o potser qui et truca canvia de número sovint. Tria l'opció que et convingui i pensa si també et podria fer perdre trucades importants.

- **Silencia un número concret.**
  - **Android:** obre el contacte a *Telèfon* o *Contactes*. Si el dispositiu ho permet, tria un to silenciós o activa l'opció d'enviar les trucades directament a la bústia de veu.
  - **iPhone:** configura un mode de concentració per silenciar aquest contacte. Pots seguir les [instruccions de Tom's Guide](https://www.tomsguide.com/how-to/how-to-silence-a-specific-contact-on-your-iphone).
- **Filtra les trucades desconegudes.**
  - **iPhone:** a `Configuració → Aplicacions → Telèfon`, busca l'opció de silenciar les trucades de números desconeguts.
  - **Android:** a l'[aplicació Telèfon de Google](https://support.google.com/phoneapp/answer/6325463), ves a `Configuració → Números bloquejats` i activa l'opció de números desconeguts. Bloqueja els números privats o sense identificar. Els números visibles que no tens a l'agenda encara et poden trucar.
- **Si et truquen amb el número ocult**, serveis com [TrapCall](https://www.trapcall.com/) ofereixen opcions per identificar algunes trucades. Abans de contractar-los, revisa la compatibilitat amb el país i l'operador, el cost i les dades a què tindran accés.

##### Si decideixes denunciar els fets

- **A les xarxes socials**, conserva les proves i denuncia el contingut pels canals de la plataforma. Si altres persones han presenciat els fets, poden aportar el seu testimoni. Si hi ha una infracció de drets d'autor, qui en tingui els drets o la seva representació pot presentar la reclamació corresponent.
  - [Facebook](https://www.facebook.com/help/www/181495968648557)
  - [Instagram](https://help.instagram.com/192435014247952)
  - [X (Twitter)](https://help.twitter.com/en/forms/safety-and-sensitive-content)
  - [Snapchat](https://support.snapchat.com/en-US/a/report-abuse-in-app)
- **Si el contingut és en un lloc web**, comunica els fets al proveïdor d'allotjament i al registrador del domini. La [consulta de dades de registre de l'ICANN](https://lookup.icann.org/) et pot ajudar a identificar el registrador.
- **Si contactes amb la policia**, explica la cronologia i el context. Potser hauràs d'aclarir com funciona la plataforma. Si tens motius per pensar que algú podria fer un avís d'emergència fals perquè la policia es presenti a casa teva (*swatting*), comunica prèviament aquesta preocupació i aporta les amenaces que hagis rebut.

##### Retira informació personal d'Internet

Revisa les dades que continuen exposades i demana que se'n retirin les que et puguin posar en risc. Consulta l'escenari següent, *Elimina informació personal teva d'Internet*.

#### Eines de les xarxes socials que et poden ajudar

Els noms dels menús poden variar segons la versió de l'aplicació, l'idioma i el dispositiu.

##### Facebook

Revisa qui pot veure el perfil i les publicacions i qui hi pot fer comentaris.

- A Messenger, consulta les [opcions per ignorar o restringir missatges](https://www.facebook.com/help/messenger-app/1245152242249842) si vols apartar una conversa de la safata d'entrada i deixar de rebre'n notificacions.
- A la [comprovació de privadesa](https://www.facebook.com/privacy/checkup), l'apartat sobre qui pot veure el que comparteixes et guia per les opcions de visibilitat del perfil i les publicacions.

##### Instagram

- **[Restringeix un compte](https://help.instagram.com/2638385956221960/)** perquè no pugui veure si estàs en línia ni si has llegit els missatges. També podràs decidir si fas visibles els seus comentaris als altres.
- **[Amaga les històries](https://help.instagram.com/1177797265575168/)** a comptes concrets.
- **[Paraules ocultes](https://help.instagram.com/700284123459336)** permet filtrar comentaris i sol·licituds de missatges amb expressions ofensives. Pots afegir-hi una llista pròpia de paraules.
- **[Limita les interaccions](https://help.instagram.com/4106887762741654)** de qui t'ha començat a seguir fa poc i de qui no et segueix.

##### Bluesky

A Bluesky pots triar qui pot respondre a les publicacions o citar-les. També pots utilitzar llistes de moderació i serveis d'etiquetatge de la comunitat.

- **Insígnies i avisos.** Les insígnies són textos breus que apareixen damunt d'una publicació o al peu d'un perfil. Els avisos tapen el contingut i t'indiquen què hi trobaràs abans que decideixis si el vols veure.
- **Serveis d'etiquetatge.** Si t'hi subscrius, pots decidir què fer amb cada etiqueta, com ara la d'insults. Pots amagar la publicació, mostrar una insígnia, rebre un avís abans de veure-la o desactivar l'etiqueta. Consulta aquesta [selecció de serveis d'etiquetatge](https://www.bluesky-labelers.io/).
- **Llistes de moderació.** A `Configuració → Moderació → Llistes de moderació` pots crear llistes de comptes. Si et subscrius a una llista, pots silenciar o bloquejar tots els comptes que hi figuren. Revisa qui la gestiona.
- **Interaccions.** Quan redactis una publicació, toca l'opció que indica qui hi pot interactuar. Decideix si permets que la citin i si poden respondre-hi les persones que esmentes, les que segueixes o ningú.

**Tingues present que els bloquejos a Bluesky són públics.** A través de l'API es pot consultar quins comptes has bloquejat.

##### Mastodon

Mastodon és una xarxa de servidors federats. Cada servidor té les seves normes i el seu equip de moderació.

- **Visibilitat de les publicacions.** Pots fer una publicació pública, pública però amb difusió limitada (fora de les cerques i dels espais de descoberta) o visible només per als teus seguidors.
- **Privadesa del perfil.** Al web, busca `Preferències → Perfil públic → Privadesa i abast`. Revisa si vols aparèixer en cerques o recomanacions, aprovar les sol·licituds de seguiment i mostrar a qui segueixes i qui et segueix.
- **Bloqueig de servidors.** Pots bloquejar tots els comptes d'un altre servidor. L'equip administrador del teu servidor també pot aplicar restriccions a tot un domini que afectaran la comunitat sencera.

##### X (Twitter)

Si les eines de moderació disponibles no et permeten controlar l'assetjament, valora protegir les publicacions i fer una pausa a la plataforma.

- **Comprova en quines llistes t'han inclòs.** A `Llistes → ···`, busca les llistes de què formes part. Si alguna et sembla sospitosa, obre el menú dels tres punts per denunciar-la. Bloquejar qui l'ha creada et pot servir per sortir-ne.
- **Decideix qui et pot respondre.** En redactar la publicació, toca `Tothom pot respondre` i limita les respostes a les persones que segueixes o només a les que esmentes.

##### TikTok

- **[Filtra els comentaris](https://support.tiktok.com/en/using-tiktok/messaging-and-notifications/comments#3)** amb paraules clau pròpies o amb els filtres de contingut ofensiu i brossa. També pots fer que els comentaris quedin pendents d'aprovació.
- **[Afegeix moderadors a les emissions en directe](https://support.tiktok.com/en/live-gifts-wallet/tiktok-live/moderating-on-tiktok-live)** perquè t'ajudin a gestionar els comentaris i bloquejar espectadors.
- **[Elimina seguidors](https://support.tiktok.com/en/using-tiktok/followers-and-following/removing-followers)** del compte. No rebran cap notificació de l'eliminació.

##### Discord

A Discord pots coincidir en un mateix servidor amb una persona que has bloquejat. Tingues-ho present a l'hora d'escriure en canals compartits.

- **Quan bloqueges algú**, limites els missatges directes, les trucades i les mencions que en reps. Els seus missatges als canals compartits queden ocults per a tu, però aquella persona encara pot veure el que hi escrius. Evita confiar en l'indicador de connexió per saber què pot veure del teu estat.
- A la [configuració de privadesa](https://support.discord.com/hc/en-us/articles/217916488-Blocking-Privacy-Settings-) pots decidir si els membres dels teus servidors et poden enviar missatges directes i qui et pot fer sol·licituds d'amistat.

##### Quan et convé silenciar un compte i quan et convé bloquejar-lo?

Si el que vols és deixar de veure les publicacions d'algú, silenciar-lo pot ser suficient. Si també vols restringir el contacte, revisa què permet el bloqueig. En algunes plataformes l'altra persona se'n pot adonar fàcilment. Consulta la [guia de Consumer Reports](https://www.consumerreports.org/digital-security/can-people-tell-when-blocked-texting-social-messaging-apps-a9942470743/) per saber què veu en cada cas.

#### Cuida't

- Si aquests dies et costa seguir el ritme habitual de feina, dona't marge.
- Demana a algú que comparteixi un àpat amb tu, t'acompanyi a fer una pausa o tingui cura dels teus animals uns dies.
- Intenta mantenir els hàbits bàsics, com menjar i dutxar-te amb regularitat.
- Mou-te una mica, encara que només sigui per passejar o fer estiraments. Tria una activitat que t'agradi i et doni una mica de calma.
- Prepara una capsa amb coses que et reconfortin pel tacte, el gust, la vista o el so.
- Si et resulta dolorós parlar del que ha passat, pots posar un nom en clau a l'incident per referir-t'hi sense haver de reviure'n els detalls.
- **Recorda que no és culpa teva.** Res no justifica l'assetjament.

#### Si difonen imatges íntimes o manipulacions digitals (*deepfakes*) sense consentiment

- **Busca orientació especialitzada al lloc on vius.** Et poden ajudar termes com *difusió no consentida d'imatges íntimes*, *violència sexual digital* o *imatges íntimes manipulades*. A Espanya, si s'han publicat continguts sexuals o violents que posen greument en risc les persones afectades, consulta el [Canal Prioritari de l'Agència Espanyola de Protecció de Dades](https://www.aepd.es/canalprioritario).
- **Si ja tenies 18 anys quan es van fer les imatges**, [StopNCII.org](https://stopncii.org/) permet generar al dispositiu una empremta digital (*hash*) de la foto o del vídeo. El servei rep l'empremta i el fitxer queda al dispositiu. Les plataformes participants poden detectar coincidències i actuar segons les seves normes. Això no garanteix la retirada de totes les còpies d'Internet.
- **Si tenies menys de 18 anys quan es van fer les imatges**, encara que ara siguis major d'edat, consulta [Take It Down](https://takeitdown.ncmec.org/es/). Utilitza només fitxers que ja tinguis al dispositiu. No descarreguis ni demanis que t'enviïn cap imatge per fer servir el servei.
- Si et planteges utilitzar un cercador facial com [Alecto AI](https://alectoai.com) per localitzar usos indeguts de la teva imatge, revisa abans quines dades biomètriques et demana, quant de temps les conserva i com en pots sol·licitar la supressió.
- Si vols compartir la teva experiència, consulta [My Image My Choice Storyplace](https://myimagemychoice.storyplace.com/).
- Per trobar ajuda a prop teu, consulta els [recursos internacionals d'eSafety](https://www.esafety.gov.au/key-topics/image-based-abuse/getting-help-outside-australia), el [directori de Chayn](https://www.chayn.co/global-directory) o els [serveis d'ajuda de la Coalition Against Stalkerware](https://stopstalkerware.org/resources/).
- Bloom ofereix un [curs sobre com afrontar els abusos mitjançant imatges i recuperar-se'n](https://bloom.chayn.co/courses/image-based-abuse-and-rebuilding-ourselves).

#### Recomanacions per a periodistes i personal investigador

- **Prepara't abans d'una publicació que pugui tenir ressò.** Valora fer privats els perfils o desactivar-los temporalment durant les 48 hores al voltant de la publicació.
- **Decideix quan i com vols parlar de la situació.** Explicar cada novetat en directe pot amplificar l'assetjament. Dona't temps abans de prendre decisions laborals importants i tria amb cura a quins mitjans respons.
  - Si cal, prepara una resposta escrita amb l'ajuda de persones amb experiència en relacions amb els mitjans.
- **Si l'assetjament persisteix**, pots demanar a la teva comunitat professional que publiqui articles o missatges que expliquin i contextualitzin la teva feina.
- **No ets responsable de l'assetjament.** Si algú de la feina et considera un problema pel fet de patir-lo, recorda que et mereixes suport.
- Llegeix la [conversa de Lyz Lenz amb Talia Lavin](https://lyz.substack.com/p/when-the-mob-comes) sobre les seves experiències.
- Comparteix aquests recursos amb la redacció:
  - Media Manipulation Casebook — [Consells per donar suport a periodistes que pateixen assetjament en línia](https://mediamanipulation.org/research/tips-newsrooms-support-journalists-targeted-online-harassment/).
  - Ontheline Newsrooms — [Mesures per fer front a l'assetjament en línia a les redaccions](https://newsrooms-ontheline.ipi.media/).

#### Altres recursos

- PEN America — [Manual per fer front a l'assetjament en línia](https://onlineharassmentfieldmanual.pen.org/).
- Games and Online Harassment Hotline — [Guia de seguretat digital](https://gameshotline.org/online-free-safety-guide/).

---

### 👀 Elimina informació personal teva d'Internet

Si aviat tindràs més projecció pública o si pateixes assetjament, revisa què pot descobrir algú que et busqui a Internet. Si necessites documentar un abús, conserva les proves en un lloc segur abans de retirar el contingut.

#### Revisa què mostres a les xarxes socials

Potser n'hi ha prou d'amagar o esborrar publicacions antigues, sobretot si revelen on vius, quins llocs freqüentes o amb qui et relaciones. Els noms i la ubicació dels menús poden variar segons la versió de l'aplicació.

##### Facebook

- **Mira el perfil tal com el veu algú que no és amic teu.** A l'ordinador, obre el perfil i busca la icona de l'ull al costat d'`Edita el perfil`. Al mòbil, toca els tres punts al costat d'`Afegeix a la història` i tria `Visualitza com a`. Retira la informació que no vulguis fer pública o limita qui la pot veure.
- **Limita als amics la visibilitat de les publicacions anteriors.** A l'ordinador, busca `Configuració → Privadesa → Limita les publicacions anteriors`. Al mòbil, obre `Configuració i privadesa → Configuració` i busca aquesta opció entre els controls de privadesa de les publicacions.
- **Per gestionar diverses publicacions alhora**, ves a `Configuració i privadesa → Registre d'activitat → Les teves publicacions`. Selecciona-les i tria si les vols arxivar o enviar a la paperera.

##### Instagram

- **Abans d'esborrar res**, pots descarregar una còpia del contingut. A l'aplicació, ves a `Configuració i activitat → Centre de comptes → La teva informació i els teus permisos` i busca l'opció de descarregar o exportar la informació.
- Obre una foto o un vídeo i toca els tres punts de l'extrem superior dret per eliminar aquella publicació.
- Per gestionar-ne diverses alhora, ves a `Configuració i activitat → La teva activitat → Fotos i vídeos`. Tria publicacions, *reels* o vídeos, toca `Selecciona` i marca els elements que vols arxivar o suprimir.
- Si no vols que es desin automàticament les històries, busca `Arxivament i descàrrega` a la configuració i desactiva l'opció de desar les històries a l'arxiu. Quan passin les 24 hores de publicació, no hi podràs recuperar les històries noves que no hagis desat.

##### X (Twitter)

- Utilitza la [cerca avançada](https://twitter.com/search-advanced) per localitzar publicacions concretes i esborrar-les una per una.
- Per eliminar-ne moltes alhora, pots valorar [Cyd](https://cyd.social/), [TweetDelete](https://tweetdelete.net/) o [TweetDeleter](https://tweetdeleter.com/) 💰. Revisa els permisos que et demanen i revoca'ls quan acabis.

##### Mastodon

Entra al web del teu servidor i ves a `Preferències → Supressió automàtica de publicacions`. Revisa l'antiguitat a partir de la qual s'esborraran les publicacions i les excepcions que pots establir.

##### LinkedIn

Revisa les [opcions de visibilitat](https://www.linkedin.com/psettings/data-visibility). Limita especialment qui pot veure o descarregar la teva adreça electrònica i qui pot consultar la teva xarxa de contactes.

##### Reddit i altres fòrums

Comprova què passarà amb els missatges abans de tancar el compte. A Reddit, suprimir el compte deixa publicats els comentaris i les entrades. Si els vols retirar, fes-ho mentre encara hi tinguis accés. També hi ha [eines de tercers per gestionar moltes publicacions](https://social.techjunkie.com/how-to-delete-all-reddit-posts/). Abans d'utilitzar-les, comprova'n la procedència i els permisos.

#### Desactiva temporalment els comptes de les xarxes socials

Si només vols reduir la teva visibilitat durant una temporada, comprova si la plataforma et permet desactivar el compte sense suprimir-lo. **Abans de confirmar, llegeix què passarà amb les dades i fins quan podràs recuperar el compte.**

- **Facebook:** consulta [com desactivar el compte](https://www.facebook.com/help/224562897555674). La desactivació temporal i la sol·licitud de supressió tenen conseqüències diferents.
- **Instagram:** segueix les [instruccions per desactivar temporalment el compte](https://help.instagram.com/370452623149242/) si vols tornar-hi més endavant.
- **X (Twitter):** consulta [com funciona la desactivació](https://help.twitter.com/en/managing-your-account/how-to-deactivate-twitter-account). Si no reactives el compte dins del termini indicat, habitualment de 30 dies, el pots perdre definitivament.
- **Snapchat:** revisa [els passos i els terminis de supressió](https://support.snapchat.com/en-US/a/delete-my-account1). Si vols conservar el compte, apunta't la data límit per reactivar-lo.

#### Demana que retirin informació teva de comptes o webs d'altres persones

Les sol·licituds poden trigar a resoldre's. Anota quan i a qui les has enviades i conserva les respostes per si cal insistir-hi.

- Si tens disponible l'eina [Resultats sobre tu de Google](https://myactivity.google.com/results-about-you), utilitza-la per trobar pàgines que relacionin el teu nom amb el telèfon, el domicili o l'adreça electrònica i sol·licitar que deixin d'aparèixer als resultats.
- També pots adreçar la petició directament a [Google](https://support.google.com/websearch/troubleshooter/3111061?hl=en) o [Bing](https://www.microsoft.com/en-ca/concern/bing). **Retirar un resultat del cercador no esborra la pàgina original.** Per retirar el contingut, contacta també amb qui el publica, si fer-ho és segur. A Espanya, consulta la informació de l'[AEPD sobre el dret a l'oblit als cercadors](https://www.aepd.es/preguntas-frecuentes/17-internet-y-redes-sociales/FAQ-1706-ejercicio-del-derecho-al-olvido).
- [Demana a Google Maps](https://support.google.com/maps/answer/15439776) que difumini la imatge de casa teva a Street View.
- Revisa les ressenyes que has deixat a Google Maps, Yelp i serveis semblants. Elimina les que permetin deduir on vius o quins llocs freqüentes.
- Consulta la [guia de la Cyber Civil Rights Initiative](https://www.cybercivilrights.org/online-removal) per demanar que les xarxes socials retirin publicacions o continguts que incompleixen les seves normes.
- Si vols gestionar personalment les sol·licituds als intermediaris de dades, consulta la [llista BADBOOL de Yael Grauer](https://github.com/yaelwrites/Big-Ass-Data-Broker-Opt-Out-List). Si ja pagues un servei de retirada, la [taula complementària](https://docs.google.com/spreadsheets/d/115L6LpQg_UX638IyUfdwGhRS7dIU3lKwz6fjAcDtE-0/) et pot ajudar a detectar quins llocs queden per cobrir.
- Si prefereixes delegar la feina 💰, [BADBOOL](https://github.com/yaelwrites/Big-Ass-Data-Broker-Opt-Out-List?tab=readme-ov-file#additional-options-paid-and-free) proposa [EasyOptOuts](https://easyoptouts.com/) per a webs en anglès, tant d'accés públic com de pagament.
- Si vius als Estats Units, [Permission Slip, de Consumer Reports](https://www.permissionslipcr.com/), permet automatitzar sol·licituds a empreses del país.

#### Demana canvis en articles i notícies que parlen de tu

L'objectiu és reduir el risc. Pot ser difícil retirar totes les còpies d'una notícia, especialment si l'ha publicada un mitjà de gran difusió.

- **Contacta amb qui va signar l'article, amb la redacció o amb la persona que et va atendre.** Explica la situació i concreta quina dada et posa en risc i quin canvi demanes.
- Si creus que contactar-hi podria tornar a atreure l'atenció sobre tu, valora abans si et convé fer-ho.
- Si l'article és antic, explica com n'és de fàcil trobar-lo encara avui als cercadors.
- Si el mitjà rebutja la petició, pots demanar assessorament jurídic per valorar les opcions que tens.

#### Limita l'exposició de les dades personals

- Repassa l'escenari sobre com protegir la identitat en cites, esdeveniments i activitats col·lectives.
- Per evitar donar l'adreça de casa quan reps correspondència, valora llogar un apartat de correus. Als Estats Units també hi ha serveis com [Earth Class Mail](https://www.earthclassmail.com/).
  - Si vius als Estats Units i has patit abusos o treballes en l'àmbit sanitari, consulta si et pots acollir a un [programa de confidencialitat de l'adreça](https://en.wikipedia.org/wiki/Address_confidentiality_program). Els requisits varien segons l'estat.
- Tanca els comptes antics que ja no necessitis. El directori [JustDeleteMe](https://justdeleteme.xyz/) t'ajudarà a trobar les pàgines de baixa.

---

### 🧹 Fes neteja de missatges i dades antics

Si algú et roba el dispositiu i aconsegueix desbloquejar-lo o hi accedeix sense permís, les dades que hi conserves poden quedar exposades. Revisa què et cal portar a sobre, sobretot al mòbil. Et proposem fer-ho un cop l'any i abans d'un viatge important.

**Abans d'esborrar res, comprova que pots obrir la còpia dels fitxers que vols conservar.** Si sincronitzes dispositius, esbrina si la supressió es propagarà a la resta de dispositius i al núvol.

#### Correu electrònic

##### Gmail

1. Segueix [aquestes instruccions](https://support.google.com/accounts/answer/3024190) per descarregar les dades, inclosos els correus, amb Google Takeout.
2. Si només vols exportar els missatges d'un període, per exemple del 2015 al 2020, [crea una etiqueta per als missatges d'aquell interval](https://support.cloudhq.net/how-to-create-a-gmail-label-with-email-messages-in-certain-date-range/) i selecciona-la a Google Takeout.
3. Un cop verificada l'exportació, [filtra els correus per dates](https://zapier.com/blog/how-to-mass-delete-emails-gmail/#date) o obre l'etiqueta que has creat. Revisa els resultats abans de seleccionar tots els missatges i enviar-los a la paperera.

#### Aplicacions de missatgeria

##### WhatsApp

- Per esborrar una conversa, llisca el dit sobre el xat o mantén-lo premut, segons el dispositiu, i tria l'opció de suprimir-lo.
- Per buidar les converses i mantenir els xats a la llista, busca `Configuració → Xats → Buida tots els xats`.
- Per treure les converses de la llista, busca `Suprimeix tots els xats`. Per suprimir un grup de la teva llista pot ser que primer n'hagis de sortir.
- Revisa si vols mantenir les còpies automàtiques a `Configuració → Xats → Còpia de seguretat dels xats`. Desactivar les còpies futures no elimina les que ja existeixen. Per gestionar les anteriors, consulta les instruccions per a [iOS](https://faq.whatsapp.com/iphone/chats/how-to-turn-off-icloud-backup/) i [Android](https://faq.whatsapp.com/android/how-to-delete-backups/).

##### Missatges d'Apple i iMessage

- Si vols conservar els missatges abans d'esborrar-los, [imessage-exporter](https://github.com/ReagentX/imessage-exporter/) és una eina gratuïta de tercers que s'utilitza des del terminal. Aquest [tutorial pas a pas](https://www.cultofmac.com/how-to/back-up-messages) explica el procés.
- A iOS, ves a `Configuració → Aplicacions → Missatges → Conserva els missatges`. Pots triar que s'eliminin automàticament al cap de 30 dies o d'un any. Revisa l'avís sobre els missatges antics abans de confirmar.

##### Signal

Si el temporitzador dels missatges no és suficient, pots eliminar converses una per una o buscar l'opció d'esborrar tot l'historial a `Configuració → Xats`. Esborrar la teva còpia no elimina les dels altres participants.

##### Instagram

- [Exporta la informació del compte](https://help.instagram.com/181231772500920) per conservar les publicacions i les històries que t'interessin.
- [Desactiva l'arxivament automàtic](https://www.facebook.com/help/1935507879999791/) si no vols desar les històries noves. Revisa l'arxiu per separat i suprimeix les històries antigues que ja no hi vulguis conservar.
- Per gestionar els missatges directes, obre la safata d'entrada i comprova si el menú dels tres punts ofereix l'opció de seleccionar diversos xats. Aquesta funció pot variar segons el tipus de compte.

#### Fotos i vídeos

Si vols reduir el contingut accessible des del telèfon, copia les fotos i els vídeos a l'ordinador i fes-ne una còpia de seguretat independent. Amb Fotos a l'iCloud o Google Fotos, els fitxers poden continuar accessibles des del mòbil encara que n'hagis tret la còpia local. **Comprova si l'opció que tries allibera espai al dispositiu o esborra el fitxer de la biblioteca sincronitzada.**

##### De l'iPhone o d'un telèfon Android a un Mac

Connecta el telèfon amb un cable USB, desbloqueja'l i autoritza la connexió. Si el Mac el reconeix com a càmera, obre *Captura d'Imatge* i segueix les [instruccions d'importació](https://blinksandbuttons.net/how-to-download-pictures-from-camera-to-mac/). Si el dispositiu ho permet, també hi podràs seleccionar diverses fotos per eliminar-les després de comprovar la còpia.

##### D'Android a un ordinador amb GNU/Linux

A Ubuntu, Debian, Linux Mint, Fedora, openSUSE o Arch Linux, connecta el telèfon amb un cable USB de dades i desbloqueja'l. A la notificació USB, tria la transferència de fitxers (MTP). Obre el dispositiu amb *Fitxers* del GNOME, *Dolphin* de KDE, *Nemo* de Cinnamon o *Thunar* d'Xfce. Copia la carpeta `DCIM` i revisa també `Pictures`, `Movies` i les carpetes de les aplicacions. Si el telèfon no hi apareix, comprova que el gestor de fitxers tingui instal·lat el suport per a MTP.

#### Historial de navegació

Si l'historial revela informació que vols mantenir en privat, revisa quin període i quines dades vols esborrar. L'historial de descàrregues i els fitxers descarregats es gestionen per separat.

- **Firefox a GNU/Linux, macOS i Windows:** obre el menú `Historial → Esborra l'historial recent`. Tria l'interval i marca l'historial de navegació i de baixades. Si també esborres les galetes, pot ser que hagis de tornar a iniciar sessió.
- **Safari a l'iPhone:** ves a `Configuració → Aplicacions → Safari → Esborra l'historial i les dades dels llocs web`.

#### Altres dades

A **Google Drive**, revisa l'apartat `Compartit amb mi`. Hi poden aparèixer documents compartits que només has obert una vegada. Treure'ls de la llista no suprimeix l'original de qui els ha compartit.

---

### 💔 Actua davant del programari d'assetjament i espionatge

Si una persona propera, sovint la parella o l'exparella, utilitza una aplicació oculta per vigilar-te sense consentiment, parlem de *programari d'assetjament* (*stalkerware*). També podria obtenir informació a través de comptes compartits o de la ubicació del telèfon.

**Si et fa por com pot reaccionar aquesta persona, busca ajuda des d'un dispositiu segur abans de fer canvis.** Tancar sessions, retirar permisos o eliminar una aplicació pot alertar qui et vigila i fer desaparèixer proves. Si llegir aquesta guia al teu dispositiu et posa en risc, continua des del telèfon d'algú de confiança.

#### Si en tens sospites i pots fer comprovacions sense posar-te en perill

- **Anota els incidents en un lloc segur.** Pots fer servir una llibreta que només tu puguis consultar. Apunta quan ha passat cada cosa i quina informació semblava conèixer l'altra persona.
- **Revisa els accessos que havies compartit.** Potser encara té accés al calendari, a un compte conjunt, als àlbums de fotos o a un dispositiu vinculat.
- **Consulta les sessions obertes** dels comptes importants des d'un dispositiu de confiança. Tingues present que un inici de sessió nou pot generar una notificació. Consulta les instruccions de [Gmail](https://support.google.com/mail/answer/45938?#zippy=%2Cconcurrent-session-information), [Facebook](https://www.facebook.com/help/211990645501187), [Instagram](https://help.instagram.com/2761108904184084), [X (Twitter)](https://help.twitter.com/en/managing-your-account/connect-or-revoke-access-to-third-party-apps#sessions) i [Microsoft](https://support.microsoft.com/en-us/account-billing/check-the-recent-sign-in-activity-for-your-microsoft-account-5b3cfb8e-70b3-2bd6-9a56-a50177863357).
- **Comprova amb qui comparteixes la ubicació** a [Google Maps](https://support.google.com/maps/answer/7326816) i a [Buscar d'Apple](https://support.apple.com/en-ca/HT210514).
- **A l'iPhone**, ves a `Configuració → Privadesa i seguretat → Comprovació de seguretat` per revisar amb qui comparteixes dades i quines aplicacions hi tenen accés. Abans de revocar cap accés, pensa si algú ho podria detectar.
- **Si sospites que hi ha programari espia avançat**, pots consultar les opcions d'anàlisi d'[iVerify](https://iverify.io/products/basic). Cap resultat negatiu no descarta per si sol la vigilància. Reiniciar el dispositiu pot interrompre temporalment alguns processos, però no garanteix que el problema desaparegui.
- **No eliminis de seguida les aplicacions sospitoses.** Potser et caldrà conservar-les com a prova o preparar un pla de seguretat abans de retirar-les.
- **Repassa els nivells 1 a 4** quan puguis fer-ho amb seguretat. Revisa la privadesa dels comptes, els mètodes de recuperació i les aplicacions que no reconeguis al telèfon i a l'ordinador. Quan sigui segur, canvia les contrasenyes dels comptes importants des d'un altre dispositiu de confiança.
  - **iPhone:** llisca cap a l'esquerra fins a la biblioteca d'aplicacions. Si hi ha una carpeta d'aplicacions ocultes al final, obre-la amb Face ID o el codi del dispositiu.
  - **Android:** consulta `Configuració → Aplicacions → Mostra totes les aplicacions`. Revisa també si el fabricant ofereix un espai privat o perfils addicionals.
- **Observa si hi ha altres indicis.** La bateria es descarrega molt més de pressa? La connexió de l'ordinador s'ha alentit? Reps avisos d'inicis de sessió que no reconeixes? Algú et demana de sobte que li deixis el telèfon? Aquests fets poden tenir altres explicacions.
- **Comprova si hi ha localitzadors desconeguts que es desplacen amb tu.** Consulta les instruccions per detectar AirTags amb [iOS](https://support.apple.com/HT212227) o [Android](https://support.apple.com/HT212227#trackerdetect) i les de [Tile](https://tileteam.zendesk.com/hc/articles/4415488529943). També tens AirGuard per a [iOS](https://apps.apple.com/us/app/airguard-tracking-protection/id1659427454) i [Android](https://github.com/seemoo-lab/AirGuard).

#### Si creus que et vigilen i tens por

No cal que ho afrontis en solitari. Si hi ha perill immediat, posa't fora de perill i truca als serveis d'emergència.

- **Parla amb algú de confiança** des d'un telèfon al qual l'altra persona no tingui accés. Demana-li que t'escolti i t'ajudi a valorar el risc.
- **Contacta amb una entitat especialitzada en violència en l'àmbit de la parella o vigilància digital.** Algunes et poden ajudar a conservar proves i a retirar el programari amb seguretat. Consulta el [directori internacional de la Coalition Against Stalkerware](https://stopstalkerware.org/resources/) i les seves [orientacions per a persones afectades](https://stopstalkerware.org/stalkerware-detection-removal-and-prevention/).
- **Si és segur, conserva còpies digitals o impreses** dels missatges, correus i registres de trucades. Desa-les fora de l'abast de la persona que et vigila. Consulta la [guia de l'NNEDV per documentar i conservar proves](https://www.womenslaw.org/about-abuse/abuse-using-technology/evidence-issues-cases-involving-technology/digital-evidence).
- **Quan hagis valorat els riscos i preservat les proves necessàries**, demana ajuda per decidir si convé restablir el dispositiu de fàbrica o substituir-lo. Si el tornes a configurar, instal·la manualment les aplicacions de confiança i recupera només les dades que necessitis. Restaurar una còpia completa podria recuperar configuracions o aplicacions no desitjades. Canviar de dispositiu tampoc resol els accessos que algú conservi als teus comptes.

#### Altres recursos

- Consumer Reports — [Com impedir que qui t'assetja accedeixi als teus dispositius i comptes](https://www.consumerreports.org/digital-security/shut-stalkers-out-of-your-tech/).
- Wirecutter — [Com protegir els dispositius en situacions de violència domèstica](https://thewirecutter.com/blog/domestic-abusers-can-control-your-devices-heres-how-to-fight-back/).
- Apple — [Guia de seguretat personal per protegir-te i mantenir les dades en privat](https://support.apple.com/en-ca/guide/personal-safety/welcome/web).

---

### 📰 Investiga i escriu sobre temes sensibles

Aquestes recomanacions s'adrecen a periodistes i a persones que fan recerca, especialment si treballen amb testimonis o fonts confidencials. Si la teva organització o els col·lectius professionals t'ofereixen assessorament especialitzat o formació, aprofita'ls.

#### Prepara't abans de començar

- **Comprova si podries bloquejar o esborrar un dispositiu a distància** en cas de pèrdua o robatori. Repassa l'escenari *Què cal fer si perds un dispositiu*.
- **Preveu intents de suplantació d'identitat per correu.** Les adreces professionals dels periodistes solen ser públiques. Acorda amb l'equip com verificareu per un altre canal els missatges inesperats.

#### Protegeix les fonts

- **Redueix l'ús del correu electrònic.** Fins i tot el correu amb xifratge d'extrem a extrem [deixa un rastre de metadades](https://freedom.press/training/blog/how-reporters-emails-get-got-case-studies-legal-request-hacking/).
- **Per intercanviar missatges**, tria una aplicació amb xifratge d'extrem a extrem que conservi tan poques metadades com sigui possible. Evita els missatges directes d'X (Twitter) per a les converses confidencials.
- **Per a les trucades de veu i de vídeo**, comprova també que el xifratge sigui d'extrem a extrem.
- **Configura les opcions de seguretat de Signal i WhatsApp.** Consulta els articles de Martin Shelton sobre [com reforçar la seguretat de Signal](https://medium.com/@mshelton/locking-down-signal-d71678f653d3) i [com millorar la de WhatsApp](https://medium.com/@mshelton/upgrading-whatsapp-security-386c8ce496d3).
- **Per rebre avisos anònims**, proposa a l'organització que habiliti una bústia amb [Hush Line](https://hushline.app/).
- **Per rebre documents confidencials**, demana si l'organització pot desplegar [SecureDrop](https://securedrop.org/). Si no és viable, valora amb la font si [OnionShare](https://onionshare.org/) s'adapta al cas.
- **Difumina les cares a les còpies de les fotos i els vídeos que publiquis.** Repassa les recomanacions de *Participa en una manifestació*.
- Consulta la guia de Ted Han i Quinn Norton sobre [com protegir les fonts quan publiques documents sensibles](https://source.opennews.org/articles/how-protect-your-sources-when-releasing-sensitive-/).
- Llegeix també l'article de Martin Shelton sobre [com obrir canals segurs per rebre informació confidencial](https://source.opennews.org/articles/opening-secure-channels-confidential-tips/).

#### Protegeix-te

- **Fes servir un número secundari** a les aplicacions de missatgeria per parlar amb les fonts.
- Si vols obrir un canal públic per rebre informació, pots utilitzar aquest segon número. Consulta la [guia de Yael Grauer sobre l'ús de Signal amb un Chromebook i un telèfon antic](https://blog.yaelwrites.com/how-to-use-signal-without-giving-out-your-phone-number-using-a-chromebook-and-an-old-phone/). Revisa també les opcions actuals de nom d'usuari i privadesa del número de Signal.
- **Si viatges**, repassa l'escenari *Travessa una frontera internacional*.
- **Si cobreixes una manifestació**, revisa *Participa en una manifestació* i informa't de les proteccions específiques que puguis tenir com a periodista al lloc on treballes.
- **Si investigues a les xarxes socials**, valora crear un compte separat amb un àlies i una adreça electrònica dedicada exclusivament a la recerca. Respecta els criteris ètics i les normes de la teva redacció o institució.
- **Tingues present què revela l'adreça IP.** Si visites un web des de la xarxa de la redacció o de casa, qui l'administra podria deduir des d'on hi accedeixes. Valora una VPN o el [navegador Tor](https://www.torproject.org/). Si inicies sessió amb un compte identificable, el web encara pot relacionar l'activitat amb tu.

#### Protegeix les dades

Tingues present que, segons la jurisdicció, [un tribunal pot obligar un proveïdor com Google a lliurar dades que conserva](https://medium.com/@tinfoilpress/newsrooms-lets-talk-about-g-suite-1672a36eb235).

- **Tria proveïdors de correu i emmagatzematge independents de l'organització que investigues.**
- **Prioritza el xifratge d'extrem a extrem** i comprova quan s'aplica, sobretot si comparteixes informació amb algú que utilitza un altre servei.
  - Correu electrònic: [Proton Mail](https://protonmail.com/) i [Tuta Mail](https://tutanota.com/).
  - Documents i fulls de càlcul: [CryptPad](https://cryptpad.fr/).
  - Emmagatzematge al núvol: [Tresorit](https://tresorit.com/) i [Proton Drive](https://proton.me/drive).
- **Desa les dades sensibles en un espai xifrat** al núvol o en una unitat externa xifrada. Repassa les recomanacions del nivell 4. A GNU/Linux pots utilitzar una unitat protegida amb LUKS.
- **Planifica la retirada dels fitxers sensibles** quan ja no els hagis de conservar. Revisa les còpies, les instantànies i l'historial de versions. Per a macOS, la guia original esmenta [CleanMyMac](https://macpaw.com/cleanmymac) i, per a Windows, [Eraser](https://sourceforge.net/projects/eraser/). En un SSD, sobreescriure un fitxer concret no garanteix que se n'eliminin totes les còpies físiques. Si cal retirar un suport amb informació confidencial, segueix el procediment de la teva organització.

---

### 😭 Què cal fer si perds un dispositiu

Si sospites que te l'han robat, prioritza la teva seguretat. Si el localitzes en un lloc que no coneixes, evita anar-hi a recuperar-lo pel teu compte.

1. **Intenta localitzar-lo i bloqueja'l a distància** des d'un dispositiu de confiança. Les opcions disponibles depenen del sistema, de la configuració prèvia i de la connexió. Si no esperes recuperar-lo, valora l'esborrament remot quan estigui disponible. Abans de confirmar-lo, comprova què passarà amb les dades i la localització.
   - **iPhone, iPad i Mac:** consulta [Buscar d'Apple](https://support.apple.com/HT210515) i marca el dispositiu com a perdut. Si te l'han robat, mantén-lo vinculat a Buscar per conservar el bloqueig d'activació quan sigui compatible.
   - **Android:** consulta [Find Hub de Google](https://support.google.com/accounts/answer/6160491) per localitzar, protegir o esborrar el dispositiu.
   - **Windows:** [Cerca el meu dispositiu](https://support.microsoft.com/account-billing/find-and-lock-a-lost-windows-device-890bf25e-b8ba-d3fe-8253-e98a12f26316) permet localitzar i bloquejar l'equip. Si és un ordinador de feina, contacta de seguida amb el servei informàtic.
   - **GNU/Linux:** comprova si havies configurat algun servei de gestió remota o si l'organització en disposa. Si no tens cap via de bloqueig remot, passa directament a protegir els comptes. El xifratge previ del disc amb LUKS ajuda a protegir les dades si l'equip estava apagat.
2. **Tanca les sessions del dispositiu perdut.** Des d'un altre equip, entra als comptes importants i revisa els dispositius connectats. Si no pots distingir quina sessió correspon al dispositiu perdut, valora tancar les altres sessions. Consulta les instruccions de [Gmail](https://support.google.com/mail/answer/45938?#zippy=%2Cconcurrent-session-information), [Facebook](https://www.facebook.com/help/211990645501187), [Instagram](https://help.instagram.com/2761108904184084), [X (Twitter)](https://help.twitter.com/en/managing-your-account/connect-or-revoke-access-to-third-party-apps#sessions) i [Microsoft](https://support.microsoft.com/en-us/account-billing/check-the-recent-sign-in-activity-for-your-microsoft-account-5b3cfb8e-70b3-2bd6-9a56-a50177863357).
3. **Protegeix el segon factor d'autenticació.** Abans de revocar accessos, comprova que tens codis de recuperació o un altre mètode per entrar als comptes. Si l'aplicació admet diversos dispositius, retira'n el que has perdut.
   - **Ente Auth:** a `Configuració → Seguretat → Sessions actives`, selecciona la sessió corresponent i tanca-la.
   - **Authy:** segueix les [instruccions per gestionar els dispositius](https://help.twilio.com/articles/19753662574363).
   - Si algú pot tenir accés als codis desats localment, torna a configurar el segon factor als comptes afectats. Tancar la sessió de sincronització pot no invalidar els codis que ja es generen al dispositiu.
4. **Revoca l'accés al gestor de contrasenyes.**
   - **1Password:** obre el perfil i busca `Gestiona els comptes → Comptes → [compte] → Dispositius i navegadors de confiança`. Retira l'autorització al dispositiu perdut.
   - **Bitwarden:** a la configuració del compte, busca l'opció de retirar l'autorització a les sessions.
5. **Si algú pot utilitzar els teus comptes, canvia'n les contrasenyes.** Prioritza el correu de recuperació, la banca i les xarxes socials. Avisa l'entitat bancària si detectes operacions que no reconeixes.
6. **Contacta amb l'operador perquè bloquegi la SIM i te'n faciliti una de nova.** Si creus que simplement t'has deixat el mòbil en algun lloc i és segur fer-ho, pots provar de trucar-hi abans. Si sospites d'un robatori, no retardis el bloqueig.
7. **Si recuperes el dispositiu i sospites que l'han manipulat**, valora si has de conservar proves abans de restablir-lo. Si escau, restableix-lo de fàbrica o reinstal·la el sistema i recupera les dades d'una còpia de confiança.
8. **Si les autoritats et retenen el dispositiu en una frontera**, demana un justificant de la retenció. La disponibilitat depèn de la jurisdicció. Consulta, per exemple, aquesta [guia sobre els controls fronterers al Canadà](https://bccla.org/wp-content/uploads/2018/10/Electronic-Devices-Privacy-Handbook-BCCLA_2.0.pdf).

---

### 👾 Esbrina si algú ha accedit al teu dispositiu sense permís

Un compte obert en un altre equip i un dispositiu infectat són problemes diferents. **Un consum elevat de bateria o un procés desconegut, per si sols, no demostren que algú t'espiï.** Si sospites que et vigila algú proper, llegeix primer *Actua davant del programari d'assetjament i espionatge*.

#### Revisa els comptes i els dispositius

- **Des d'un equip de confiança, revisa les sessions obertes** a [Gmail](https://support.google.com/mail/answer/45938?#zippy=%2Cconcurrent-session-information), [Facebook](https://www.facebook.com/help/211990645501187), [Instagram](https://help.instagram.com/2761108904184084), [X (Twitter)](https://help.twitter.com/en/managing-your-account/connect-or-revoke-access-to-third-party-apps#sessions) i [Microsoft](https://support.microsoft.com/en-us/account-billing/check-the-recent-sign-in-activity-for-your-microsoft-account-5b3cfb8e-70b3-2bd6-9a56-a50177863357). Compara els dispositius i els horaris amb la teva activitat. Anota les sessions que no reconeguis.
- **A l'ordinador**, comprova quins processos consumeixen molta CPU o memòria de manera sostinguda. Investiga a quin programa pertanyen abans d'aturar-los o eliminar res.
  - **macOS:** obre el *Monitor d'Activitat*.
  - **Windows:** obre el *Gestor de tasques*. Per veure'n més detalls, pots fer servir *Process Explorer*, de Microsoft.
  - **GNU/Linux:** utilitza el *Monitor del sistema* del GNOME o de KDE Plasma, o el *Gestor de tasques* d'Xfce. En un terminal, pots executar `top` per consultar els processos actius i prémer `q` per sortir-ne. Compara el consum quan l'equip està en repòs i quan tens obertes les aplicacions habituals.
- **Al telèfon**, busca aplicacions amb un consum de bateria o de dades molt superior a l'habitual. Comprova a quin període corresponen les xifres.
  - **iPhone:** consulta `Configuració → Bateria` i `Configuració → Dades mòbils`. Revisa el consum de cada aplicació.
  - **Android:** consulta `Configuració → Bateria → Ús de la bateria`. A `Xarxa i Internet`, revisa l'ús de dades per aplicació tant a la SIM com a les xarxes Wi-Fi. Els menús varien segons el fabricant.
- **A l'iPhone**, ves a `Configuració → General → VPN i gestió de dispositius` i revisa els perfils instal·lats. Si és un dispositiu de feina o d'estudis, consulta l'equip informàtic abans de retirar un perfil que no reconeguis.

#### Valora si necessites eines addicionals

Aquestes eines tenen funcions diferents. Tria'n una segons el que vulguis investigar i comprova quins permisos necessita. Si tractes informació confidencial, consulta un especialista abans de compartir registres o captures de trànsit.

- [Charles Proxy](https://www.charlesproxy.com/), per a Windows, macOS i GNU/Linux, permet analitzar trànsit web.
- [GlassWire](https://www.glasswire.com/), per a Windows i Android, ajuda a revisar l'activitat de xarxa.
- [Little Snitch](https://www.obdev.at/index.html), per a macOS, permet controlar les connexions de les aplicacions.
- Les [eines d'Objective-See](https://objective-see.org/index.html) permeten examinar diferents aspectes de la seguretat de macOS.
- [iVerify](https://iverify.io/products/basic) ofereix comprovacions de seguretat per a iOS i Android.

Si et preocupa que algú entri físicament en un espai privat, la guia original esmenta l'ús d'un mòbil de reserva amb [Alfred](https://alfred.camera/) per a iOS i Android o [Haven](https://guardianproject.info/apps/org.havenapp.main/) per a Android. Abans de reutilitzar un telèfon com a càmera, comprova si encara rep actualitzacions, qui podria accedir als enregistraments i com protegiràs la privadesa de les persones que comparteixen l'espai.

#### Si sospites d'un atac dirigit especialment sofisticat

A l'iPhone o l'iPad, el [mode d'aïllament d'Apple](https://support.apple.com/en-us/HT212650) restringeix determinades connexions, fitxers adjunts i funcions per reduir l'exposició a atacs dirigits. Revisa les limitacions abans d'activar-lo a `Configuració → Privadesa i seguretat → Mode d'aïllament → Activa el mode d'aïllament`. Aquesta mesura no determina si el dispositiu està infectat ni elimina una possible infecció.

Si necessites una anàlisi especialitzada, anota què has observat i quan. Demana ajuda des d'un altre dispositiu abans d'esborrar dades o reinstal·lar el sistema.

---

### 😣 Demana ajuda en cas d'emergència

**Si hi ha perill immediat per a algú, truca als serveis d'emergència. A Catalunya i a la resta de la Unió Europea pots trucar al [112](https://112.gencat.cat/).** Si sospites que algú controla el teu telèfon, utilitza un altre dispositiu segur sempre que això no retardi l'ajuda.

#### Línies d'ajuda i serveis d'assistència

- **Per a consultes de ciberseguretat a Espanya**, pots trucar al [017 d'INCIBE](https://www.incibe.es/linea-de-ayuda-en-ciberseguridad). Si vius en un altre país, busca serveis locals de seguretat digital, associacions d'internautes i entitats que ofereixin assessorament.
- **Si pateixes violència masclista o de gènere**, consulta el [directori internacional de Chayn](https://www.chayn.co/global-directory), els [recursos d'ajuda directa de la Coalition Against Stalkerware](https://stopstalkerware.org/resources/) i la [llista internacional de serveis de suport d'eSafety](https://www.esafety.gov.au/key-topics/image-based-abuse/getting-help-outside-australia).
- **Si formes part d'una entitat de la societat civil**, el Security Lab d'Amnistia Internacional manté un [directori de línies d'ajuda i serveis especialitzats en seguretat digital](https://securitylab.amnesty.org/digital-resources/).

#### Si algú ha pres el control dels teus comptes

Des d'un dispositiu de confiança, entra directament al servei afectat i inicia el procés de recuperació. Si també has perdut l'accés al correu que utilitzes per recuperar altres comptes, comença per aquest. Consulta les [instruccions de Consumer Reports per recuperar el control dels comptes](https://securityplanner.consumerreports.org/tool/regain-control-of-hacked-accounts).

#### Si has patit una estafa, un frau en línia o un atac de programari de segrest (*ransomware*)

Si has fet un pagament o has facilitat dades bancàries, contacta de seguida amb el banc o amb el servei de pagament per un canal oficial. Conserva els missatges i els justificants. Si un programa està xifrant els fitxers de l'equip, desconnecta'l de la xarxa i demana assistència. Si és un dispositiu de feina, avisa immediatament el servei informàtic.

Consulta la [guia de Microsoft sobre el programari de segrest](https://support.microsoft.com/en-us/windows/protect-your-pc-from-ransomware-08ed68a7-939f-726c-7e84-a72ba92c01c3) i els recursos d'ajuda i denúncia del teu país. A Espanya, el 017 et pot orientar sobre els passos següents.

#### Si necessites enviar informació a periodistes de manera segura

[Drop a News Tip](https://docs.google.com/spreadsheets/d/e/2PACX-1vSRFKbJUtFQ55uB5NSaIgxUwQM8qRGMwLyybDWhqmqbCba_zaeDo5L7i3yJv8vb_Q_VqRvIwOcRKDeJ/pubhtml) recull mitjans de comunicació de diferents països que accepten informació mitjançant SecureDrop o aplicacions de missatgeria amb xifratge d'extrem a extrem. Abans d'enviar res, confirma el canal de contacte al web oficial del mitjà i revisa l'escenari *Investiga i escriu sobre temes sensibles*.

---

## 🎁 Eines i consells addicionals per a persones amb coneixements tècnics

Durant la preparació d'aquesta guia hem trobat altres eines i recomanacions que tenen força acceptació entre els professionals de la ciberseguretat. Les hem aplegat aquí perquè algunes requereixen més temps d'aprenentatge i d'altres responen a necessitats molt concretes.

### Eines i consells per reforçar al màxim la seguretat

- **Escriu i pren notes amb aplicacions que ofereixin xifratge d'extrem a extrem.** Com a alternatives a Google Docs o Microsoft Office, tens [CryptPad](https://cryptpad.fr) i [Standard Notes](https://standardnotes.org/). Totes dues són de codi obert i tenen opcions gratuïtes.
- **Comparteix fitxers a través de la xarxa Tor** amb [OnionShare](https://onionshare.org/). Si vols preservar l'anonimat, revisa també el contingut i les metadades dels fitxers abans d'enviar-los.
- **Si només necessites rebre un correu puntual**, pots utilitzar una adreça temporal de [Maildrop](https://maildrop.cc/). La bústia és pública. No hi rebis informació confidencial, codis d'accés ni enllaços per recuperar comptes.
- **Crea una còpia més segura d'un PDF sospitós** amb [Dangerzone](https://dangerzone.rocks). L'eina converteix les pàgines en imatges en un entorn aïllat i en genera un PDF nou. Obre la còpia convertida. A GNU/Linux, consulta les [distribucions i versions compatibles](https://docs.dangerzone.rocks/latest/reference/supported-platforms/), entre les quals hi ha Debian, Fedora i Ubuntu.
- **A Windows, revisa la configuració de la vista protegida** si obres sovint documents amb [Microsoft Office](https://support.microsoft.com/en-us/office/what-is-protected-view-d6f09ac7-e6b9-4495-8e43-2bbcdbcb6653) o [Adobe Acrobat](https://helpx.adobe.com/acrobat/using/protected-view-feature-pdfs-windows.html). Evita desactivar les proteccions de manera general per obrir un sol fitxer.
- **Prova una segona aplicació de missatgeria amb xifratge d'extrem a extrem.** Si el servei habitual falla, et serà útil haver acordat una alternativa amb els teus contactes. Consulta la [comparativa d'aplicacions de missatgeria segura de Mark Williams](https://www.securemessagingapps.com/).
- **Envia correus amb xifratge d'extrem a extrem** amb [Proton Mail](https://protonmail.com/) o [Tuta Mail](https://tutanota.com/). Si el destinatari utilitza un altre servei, comprova quins passos addicionals calen per xifrar el missatge.
- **Tria un servei de videotrucades amb xifratge d'extrem a extrem** amb l'ajuda de la [guia de la Freedom of the Press Foundation](https://freedom.press/training/blog/videoconferencing-tools/).
- **Comparteix un missatge protegit amb contrasenya i accessible una sola vegada** amb [Onetime Secret](https://onetimesecret.com/). Recorda que qui el llegeixi en pot conservar una còpia.
- **Activa els avisos de [Have I Been Pwned](https://haveibeenpwned.com/)** per saber si la teva adreça electrònica apareix en alguna de les filtracions de dades que recull el servei.
- **Consulta quins dispositius Bluetooth de baix consum emeten senyals a prop teu** amb [nRF Connect](https://www.nordicsemi.com/Products/Development-tools/nrf-connect-for-mobile). Hi poden aparèixer localitzadors com els AirTags. Si sospites que algú et segueix, revisa també l'apartat sobre programari d'assetjament i espionatge.
- **Reforça la protecció dels comptes.**
  - El [programa de protecció avançada de Google](https://landing.google.com/advancedprotection/) requereix claus d'accés o claus de seguretat, reforça les comprovacions de les baixades i limita l'accés de les aplicacions de tercers a les dades del compte.
  - La [protecció avançada de dades de l'iCloud](https://support.apple.com/guide/security/sec973254c5f/web) amplia el xifratge d'extrem a extrem a més categories de dades. El correu, els contactes i els calendaris de l'iCloud en queden fora.
  - [Proton Sentinel](https://proton.me/support/proton-sentinel) 💰 ofereix registres més detallats dels esdeveniments de seguretat i assistència especialitzada per als comptes de Proton.
- **Si vius als Estats Units, valora congelar l'accés al teu historial de crèdit** per dificultar que algú sol·liciti crèdit en nom teu. Pots aixecar la restricció quan et calgui. Consulta la [guia d'IntelTechniques](https://inteltechniques.com/freeze.html).

### Eines i serveis de pagament

- **Utilitza una clau de seguretat USB**, com ara una [YubiKey](https://www.yubico.com/products/), com a segon factor d'autenticació. Si treballes en defensa de la llibertat d'expressió, de premsa o d'Internet, consulta si pots obtenir una clau gratuïta a través de [Yubico for Free Speech](https://www.yubico.com/about/about-us/free-speech-program/).
- **Configura el [mode de viatge de 1Password](https://support.1password.com/travel-mode/)** per triar quines caixes fortes vols tenir disponibles als dispositius durant el viatge.
- **Valora una funda de Faraday** per a les targetes intel·ligents, el passaport electrònic o el telèfon. Aquestes fundes estan dissenyades per aïllar el contingut dels senyals de ràdio. Consulta la [guia de Micah Lee](https://micahflee.com/2015/11/some-thoughts-on-faraday-bags-and-operational-security/) sobre com triar-les i quines limitacions tenen.
- **Si vols desactivar el micròfon del telèfon amb un accessori**, consulta les opcions de [Mic-Lock](https://mic-lock.com/). Comprova que l'accessori sigui compatible amb el teu model i verifica quin micròfon utilitza cada aplicació.
- **Si necessites més control sobre la seguretat de la xarxa**, valora els encaminadors de [pcWRT](https://www.pcwrt.com/) o [Peplink](https://www.peplink.com/).
- **Per transportar dades sensibles**, pots utilitzar una memòria USB o una unitat externa amb xifratge per maquinari, com les d'[Apricorn](https://www.apricorn.com/).

### Eines i tècniques que requereixen més aprenentatge

- **Configura un servei DNS especialitzat**, com ara [Quad9](https://www.quad9.net/), per filtrar les consultes a dominis coneguts per distribuir contingut maliciós. A GNU/Linux, si gestiones la xarxa amb *NetworkManager*, revisa els paràmetres DNS d'IPv4 i IPv6 de cada connexió. Comprova també si el navegador utilitza un proveïdor DNS propi.
- **Prova la missatgeria privada descentralitzada a través de Tor** amb [Ricochet Refresh](https://www.ricochetrefresh.net/).
- **Si necessites accedir a Facebook des d'una xarxa amb filtres**, consulta la informació sobre el seu [servei onion](https://en.wikipedia.org/wiki/Facebookcorewwwi.onion) i comprova si encara està disponible. Iniciar sessió amb el compte habitual permet que Facebook t'identifiqui.
- **Tria el sistema operatiu segons el risc que vulguis reduir.**
  - [Tails](https://tails.net/) és una distribució GNU/Linux basada en Debian que pots iniciar des d'una memòria USB. Està pensada per fer servir Tor i deixar tan poques traces com sigui possible a l'ordinador.
  - [Qubes OS](https://www.qubes-os.org/) permet separar les activitats en màquines virtuals. Pots tenir, per exemple, un entorn per a la feina i un altre per obrir documents de procedència desconeguda. Comprova els requisits de maquinari abans d'instal·lar-lo.
- **Reforça la seguretat i la privadesa del telèfon Android.**
  - [F-Droid](https://f-droid.org) és un catàleg d'aplicacions de programari lliure per a Android. Revisa els permisos i la data de l'última actualització de cada aplicació.
  - Si et planteges substituir el sistema operatiu, consulta quins models admeten [GrapheneOS](https://grapheneos.org/) i [CalyxOS](https://calyxos.org/) i fins quan rebran actualitzacions de seguretat. Comprova el model exacte, encara que sigui un Google Pixel.
  - Per a altres telèfons, tampoc no hi ha una versió genèrica d'Android que puguis instal·lar amb garanties en qualsevol model. Utilitza només les instruccions i les imatges oficials del projecte per al teu dispositiu. Abans de començar, fes una còpia de seguretat i comprova com podries restaurar el sistema original.
- **Si busques dispositius que et permetin controlar millor el maquinari i el programari**, explora les propostes de [PINE64](https://www.pine64.org/) i [Purism](https://puri.sm/). Abans de triar un model, comprova l'estat del suport, les actualitzacions i la compatibilitat amb les aplicacions que necessites.

### Eines i consells per allotjar i administrar un lloc web

- **Llegeix la [guia d'EDRi sobre el desenvolupament i el manteniment ètics de llocs web](https://edri.org/ethical-web-dev/).** Fixa't especialment en les recomanacions de privadesa.
- **Protegeix el web dels atacs de denegació de servei distribuïda (DDoS) i d'altres amenaces.** Segons l'activitat de la teva organització, pots optar a serveis gratuïts.
  - [Deflect](https://deflect.ca/) ofereix [protecció gratuïta a entitats sense ànim de lucre que compleixen els requisits](https://deflect.ca/non-profits/).
  - [Cloudflare](https://www.cloudflare.com/) ofereix el [Project Galileo](https://www.cloudflare.com/galileo/) a organitzacions que treballen en àmbits com les arts, els drets humans, la societat civil, el periodisme o la democràcia.
  - El [Project Shield de Google](https://projectshield.withgoogle.com) protegeix, entre d'altres, webs de mitjans de comunicació, entitats de drets humans i organitzacions que fan seguiment electoral. Consulta els criteris d'admissió de cada programa.
- **Si fas servir WordPress**, valora aquestes opcions segons les funcions que ja t'ofereixi el proveïdor d'allotjament.
  - Per reforçar la seguretat del web, consulta [Wordfence](https://wordpress.org/plugins/wordfence/) i [Sucuri Security](https://wordpress.org/plugins/sucuri-scanner/).
  - Si l'allotjament no inclou còpies de seguretat, valora [Jetpack VaultPress Backup](https://jetpack.com/upgrade/backup/). L'enllaç de la guia original a [BackupBuddy](https://ithemes.com/backupbuddy/) ara redirigeix a un paquet de complements de Kadence. Comprova que puguis restaurar tant els fitxers com la base de dades.
  - Si les pàgines públiques no necessiten funcions dinàmiques, [Simply Static](https://simplystatic.com/) et permet generar una versió estàtica del lloc. Prova els formularis, el cercador i altres funcions interactives abans de publicar-la.
- **Tria una eina d'analítica web que et permeti limitar la recollida de dades**, com ara [Matomo](https://matomo.org/) o [Koko Analytics](https://www.kokoanalytics.com/).
- **Revisa les pràctiques de privadesa del proveïdor d'allotjament.** Entre les alternatives hi ha [Greenhost](https://greenhost.net/), [Maadix](https://maadix.net/en/) i [1984](https://1984.hosting/).
- **Publica un fitxer [security.txt](https://securitytxt.org/)** a `/.well-known/security.txt` perquè qui detecti una vulnerabilitat al web sàpiga com comunicar-te-la.
- **Indica als rastrejadors quines parts del web no vols que visitin.** Pots adaptar la [llista ai.robots.txt](https://github.com/ai-robots-txt/ai.robots.txt) al fitxer `robots.txt` per demanar als rastrejadors de serveis d'intel·ligència artificial que no recullin el contingut. Poden ignorar aquestes instruccions. Si una pàgina és privada, restringeix-ne l'accés amb autenticació i permisos.

---

*🏆 Has arribat al final de la guia! Gràcies per llegir-la amb tanta atenció i per dedicar aquest temps a la teva seguretat digital. Enhorabona!*

---

## 📝 Apèndix

### 🧠 Altres recursos

Per elaborar aquesta guia hem consultat moltes fonts i hem partit de la nostra experiència. Si no hi has trobat ben bé el que buscaves, et recomanem aquests recursos:

- Consumer Reports — [*Security Planner*](https://securityplanner.consumerreports.org/), un planificador de seguretat digital.
- Electronic Frontier Foundation — [*Surveillance Self-Defense*](https://ssd.eff.org/), una guia d'autodefensa davant la vigilància.
- Michael Horowitz — [*A Defensive Computing Checklist*](https://defensivecomputingchecklist.com/), una llista de comprovació per protegir els dispositius i les dades.

### 📝 Llicència

Aquesta obra es distribueix sota la llicència [Creative Commons Reconeixement-NoComercial-CompartirIgual 4.0 Internacional (CC BY-NC-SA 4.0)](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.ca).

La versió catalana és una traducció i adaptació de [*Zebra Crossing*, de Narwhal Academy](https://github.com/narwhalacademy/zebra-crossing/blob/main/README.md). Inclou indicacions addicionals per a GNU/Linux, aclariments tècnics i referències a recursos d'ajuda de Catalunya, Espanya i la Unió Europea.

### 👋🏾 Agraïments especials

Agraïm especialment la col·laboració de [les persones que han contribuït al projecte a GitHub](https://github.com/narwhalacademy/zebra-crossing/graphs/contributors) i de tots els membres de la comunitat que ens han fet arribar correccions, suggeriments i traduccions.
