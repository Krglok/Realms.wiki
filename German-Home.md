## Phase 1
Der Spieler baut Gebäude, die einem Stronghold Region entsprechen. Wenn die Mindestanforderung erfüllt ist, kann er eine Superregion Gründen.<br>
Nun kann er die Superregion zu einem Settlement machen.<br>
Hinweis: Bestehende Superegionen können direkt zu Settlements gemacht werden, wenn man der Owner ist.
<br>
Das Settlement produziert und verbraucht  automatisch Rohstoffe, Materialien und Gegenstände entsprechend den Gebäude im Settlement und den vorhandenen Workern. Wenn Resourcen fehlen dann werden diese in einer Liste gesammelt.<br>
Die Siedler verbrauchen Nahrung (Korn, Brot) und drücken ihre Zufriedenheit gegenüber dem Verwalter (Spieler) durch die Happiness aus.<br>
Wenn die Siedler Happy sind, dann vermehren sie sich und so wird das Setttlement immer größer.<br>
Wenn die Siedler etwas produzieren, dann landet die Waren im Warehouse. Zusätzlich zahlen sie Steuern an den Verwalter. So verdient der Verwalter Geld um neue Gebäude zu bauen.<br>
Die Waren aus dem Warehouse können über den zentralen Markt verkauft werden.<br>
Es können auch fehlende Waren oder Resourcen über den Markt eingekauft werden.<br>
<br>
Hinweis : Es gibt jede Menge NPC Siedlungen in Draskoria, die ihre Waren auf dem Markt anbieten und die auch Waren kaufen die angeboten werden.<br>
<br>
Hinweis : Die Biome haben Einfluß auf die Produktion und den Bau von Gebäuden . <br>
<br>
Das Settlement kann mit detaillierten Befehlen gesteuert werden oder mit pauschalen Befehlen verwaltet werden.<br>
z.B Detailbefehle:<br>
/settle SETITEM <ID> LOG 10  , legt 10 Baumstämme ins Lager von settlement <ID><br>
<br>
/settle GETITEM <ID> LOG -10  , nimmt 10 Baumstämme aus dem Lager von settlement <ID><br>
<br>
Auf diese Art kann der Spieler sein Settlement mit fehlenden Waren versorgen. Dies ist aber nur bedingt sinnvoll, denn sobald man mehrere Settlemnets hat wird es unübersichtlich, zumal man für diese detaillierten Befehle im Settlemntgebiet sein muß.<br>

Die zweite Variante beruht auf der Vorgabe von Zielen:<br>
/settle BUILD <ID> WOODCUTTER  <X> <Z> , veranlaßt der Manager einen Holzfaller zu bauen. <br>
<br>
Oder eine Handelsauftrag:<br>
/settle SELL LOG 1.0  1000 veranlasst den Trader eine SellOrder mit 1000 Stück zum Preis von 1 Thaler zu erstellen. Hierbei wird der Mindestbestand nicht berücksichtigt. Im Extremfall verkauft er alle Baumstämme aus dem Warehouse.<br>
<br>
Der Spieler kann sein Settlement selbstständig erweitern und neue Gebäude bauen und in das Settlement übernehmen. Er muß natürlich die Baubedingungen von HeroStronghold dabei beachten. Da diese ziemlich locker sind ist es möglich unterschiedlichste Häuser und damit unterschiedlich gestaltete Siedlungen zu bauen.<br>

Es gibt zwei Modi um die Settlements zu erstellen und zu verwalten:<br>
* •	Player Mode
* •	NPC Mode

Im NPC Mode verwaltet sich das Settlement selbstständig und verfolgt einfache Ziele.<br>
Zur Verwaltung sind Manager vorhanden, die jeweils einen Aspekt abdecken.<br>
* •	Settle Manager, überwacht die Ziele und gibt den anderen Managern Komanndos
* •	Craft Manager, steuert und überwacht die Produktion
* •	Build Manager, steuert und überwacht den Neubau von Gebäuden
* •	Trade Manager, steuert und überwacht den Handel
* •	Map Manager, erstellt eine Karte des Settlement und sucht nach Landmarken


### Optionen:
Es ist geplant Schritt für Schritt eine KI aufzubauen, die es den NPC Settlements ermöglicht sich weiterzuentwickeln. Die Spieler stehen dann in Konkurrenz zu diesen NPC Settlements.<br>
<br>

/settle FIND <Range> , veranlaßt den Geologen nach Resorcen zu suchen und einen Bericht zu erstellen. Hierbei wird eine qualitative Bewertung der Standorte gemacht [wenig, normal, gut, exzellent] ohne die genauen Resourcen und deren Menge anzugeben. Er sucht nie innerhalb des Settlement!

/settle CLAIM <Range> , veranlaßt den Geologen einen guten Resourcenstandort zu suchen und dort einen Claim einzurichten, der dann automatisch vom Settlement ausgebeutet wird.<br>
Die Range gibt den Radius an, in dem der Geologe suchen soll.  Er sucht nie innerhalb des Settlement!<br>
 <br>

## Phase 2 
Die Settlements und die millitärischen Gebäude produzieren und sammeln Macht (Power). <br>
Diese Macht wird gebraucht um Units herzustellen.<br>
Im Settlement können millitärische Gebäude gebaut werden. <br>
Diese Gebäude produzieren Soldaten (Units), die unterschiedliche Aufgaben übernehmen können.
* •	Verteidigung des Settlement, dies geht automatisch, wenn ein Angriff erfolgt
* •	Regimenter erstellen und mit Soldaten auffüllen
* •	Regimenter in Stellung bringen (Move/Camp)
* •	Angriff auf ein Settlement

Hinweis: Wenn die Power eines Settlement auf 0 geht, dann ist das Settlement erobert ! Der alte Owner wird gelöscht und der Eroberer kann sich zum Owner machen. Dies ist eine der wenige Gelegenheiten der Owner eines bestehenden Settlements zu werden.<br>

Die Verteidigung bezieht sich nicht nur auf Angriffe durch andere Spieler, auch NPC Settlements und Plündererbanden (Marauder)  ziehen durch das Land und rauben ungeschützte Settlements aus.<br>
Sie stehlen die Waren und insbesondere die wertvollen Waren aus dem Lager.<br>
Diese sind dann verloren und können nicht zurückgeholt werden !<br>
Der Spieler selbst kann kaum etwas gegen diese Plünderer tun, sie kommen immer dann , wenn er nicht anwesend ist !  <br>

Powerliste:<br>
* Siedlung	max-power:   100 
* Dorf		max-power:  1500 
* Stadt 	max-power: 10000 
* Metropole 	max-power: 30000 
* Burg 		max-power:  5000 
<br>
In Phase 2 kommen auch die Reiche (Kingdom)  ins Spiel und erhalten eine Bedeutung. Die Mitglieder eines Reiches können Resourcen und Units austauschen. Dies wird insbesonderen bei Kriegen wichtig.<br>
Ein  Settlement ist solange Freiwild, wie sie nicht zu einem Reich gehören. Sobald man zu einem Reich gehört kommen die Plünderer nur noch sehr selten zum Settlement des Spielers. <br>
<br>
## Phase 3
In Phase 3 sind Erweiterungen angedacht, die jetzt noch gar nicht enthalten sind.<br>

* •	Erweiterte Gebäude
* •	Neue Einflüsse (Religion, Bildung etc.)
* •	



