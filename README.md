# macOS pf Viewer

A single HTML file that shows the rules of the macOS packet filter (pf) as a readable table, with an explanation for every rule.

It is deliberately not an app: there is nothing to install and no server to run. Download the file, open it locally in a browser, done. The interface is available in English and German.

*Deutsche Kurzfassung [weiter unten](#deutsch).*

## Usage

1. Download `pf-viewer.html` and open it in a browser.
2. Click "Copy command" and run the command in Terminal. It only reads and copies the result to the clipboard:

   ```bash
   sudo sh -c 'exec 2>&1; pfctl -s info | grep Status; pfctl -v -s rules; pfctl -s nat; pfctl -v -s Anchors | while read -r a; do echo "@anchor $a"; pfctl -a "$a" -v -s rules; pfctl -a "$a" -s nat; done' | pbcopy
   ```

3. Paste the result into the text field.

You can also paste or open a `pf.conf` or an anchor file.

## What it shows

- Filter rules in the order in which pf checks them, including anchors and packet counters
- An explanation in plain words and the original rule for every entry
- All rules, only your own rules or only the rules of macOS
- NAT rules and redirections
- Anchors that are loaded but not attached, so pf does not apply them
- Typical typing errors in files and messages from `pfctl`

## Privacy

The page works offline, loads nothing from the internet and sends no data. A Content Security Policy in the file blocks outgoing connections. Only the chosen language and theme are saved in the browser.

The output of `pfctl` can contain internal addresses. Please remove them before you post it in an issue.

## Limitations

- The page is a viewer. It does not change any rules and does not update itself.
- pf does not store who created a rule. Everything outside of the anchors used by macOS counts as your own, including rules from other software such as VPN clients.
- Only anchors that are attached via `anchor` are detected as active. Rules that never match because an earlier rule covers them are not marked.
- Macros in a `pf.conf` are not resolved.
- The error check does not replace `sudo pfctl -nf <file>`.

This is not the application firewall from the System Settings, which macOS manages separately.

## Created with AI

This tool was written with the help of AI (Claude Code by Anthropic). The idea, the requirements and the tests on a real system come from a human.

## Deutsch

Eine einzelne HTML Datei, die die Regeln des macOS Paketfilters (pf) als Tabelle mit Erklärung anzeigt. Bewusst keine App: Es muss nichts installiert werden, die Datei wird einfach lokal aufgerufen.

`pf-viewer.html` herunterladen, im Browser öffnen, den angezeigten Befehl im Terminal ausführen und das Ergebnis einfügen. Die Oberfläche lässt sich auf Deutsch umschalten. Die Seite liest nur, arbeitet offline und sendet keine Daten.

Das Werkzeug wurde mit Unterstützung von KI (Claude Code von Anthropic) erstellt.

## License

[MIT](LICENSE)
