Das alte CVS-Repository ist hier zu finden: http://sourceforge.net/p/tinyheb/code/ (zum Anschauen im Web: http://tinyheb.cvs.sourceforge.net/viewvc/tinyheb/).

Für das Archiv wird hier knapp der Import-Prozess beschrieben. Folgende Programme müssen installiert sein: `git`, `cvs`, `git-cvsimport`.

*  Auschecken des alten CVS-Repositories:

` $ cvs -z3 -d:pserver:anonymous@tinyheb.cvs.sourceforge.net:/cvsroot/tinyheb co -P tinyheb`

* Importieren des alten CVS-Repositories in das git-Repository `tinyheb-cvs.git`.

` $ git cvsimport -C tinyheb-cvs.git -k -v -i -A authors-file.txt -d :pserver:anonymous@tinyheb.cvs.sourceforge.net:/cvsroot/tinyheb tinyheb`

Die Datei `authors-file.txt` besitzt eine Zuordnung zwischen den Autoren aus dem CVS-Repository (Benutzername) und den git-Autoren (Name und E-Mail):

    username=Max Mustermann <xxx@xxx.com>

* Pushen des lokalen git-Repositories

` $ git remote add origin git@github.com:buzz/tinyheb.git`

` $ git push -u origin master`
