# Fragen & Antworten
Hier beantworten wir dir die Fragen, die möglicherweise auftreten könnten.

## Wie setze ich mein Passwort zurück?
Du hast dein MySpeed-Passwort vergessen? Das passiert, kein Problem. Zum zurücksetzen navigiere in den Installationsort (`cd /opt/myspeed`) und führe den folgenden Befehl aus:  
  `node -e "const db = require('better-sqlite3')('data/storage.db'); db.prepare('UPDATE config SET value = ? WHERE key = ?').run('none', 'password');"`
Dann kannst du die Seite erneut aufrufen und dein Passwort manuell festlegen :)