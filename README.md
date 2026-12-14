# 🏫 Mappa 3D Indoor – IIS Amedeo Avogadro (Torino)

Mappa interattiva tridimensionale degli spazi interni dell'**Istituto di Istruzione Superiore "Amedeo Avogadro"** (Corso San Maurizio 8, Torino), realizzata con **MapLibre GL JS** e dati aperti di **OpenStreetMap**.

👉 **[Apri la Mappa 3D dal vivo](https://alfcar62.github.io/AvoIndoor3D/)**

---

## ✨ Funzionalità principali
- **Esplorazione multi-piano (dal `-1` al `4`)** e vista completa **Edificio 3D** con involucro esterno a opacità regolabile.
- **Ricerca istantanea** per nome aula, laboratorio, officina o parola chiave (`foto`).
- **Colorazione per tipologia** (aule didattiche, laboratori/officine, spazi comuni, uffici).
- **Galleria fotografica integrata** collegata direttamente alle immagini libere su **Wikimedia Commons**.

---

## 🛠️ Struttura del progetto
Il progetto è completamente *client-side* e non richiede installazione di server o dipendenze locali:
- `index.html`: contiene l'interfaccia utente, gli stili CSS e la logica di rendering 3D con MapLibre GL JS.
- `export.geojson`: contiene le geometrie e i metadati (piani, nomi, capienze, link foto) estratti da OpenStreetMap.

---

## 🤝 Come contribuire (Guida per gli Studenti)

Questo è un progetto collaborativo aperto a tutta la scuola. Puoi partecipare scegliendo uno (o più) dei seguenti ruoli:

### 1. 🗺️ Mappatori & Fotografi (Dati sul campo)
Se noti un'aula con il nome sbagliato, priva di capienza o senza fotografia:
1. **Rilievo:** Verifica dal vivo il numero dell'aula, il piano corretto (`level`), l'accessibilità (`wheelchair=yes/no`) e il numero di posti (`capacity`).
2. **Foto:** Scatta una foto ben illuminata dell'aula o del laboratorio (senza inquadrare volti di persone per motivi di privacy) e caricala su **[Wikimedia Commons](https://commons.wikimedia.org/)** con licenza libera.
3. **Aggiornamento OSM:** Inserisci o aggiorna i tag su **[OpenStreetMap](https://www.openstreetmap.org/)** (incluso `image=File:NomeFoto.jpg`).
4. **Esportazione:** Scarica il nuovo GeoJSON aggiornato da [Overpass Turbo](https://overpass-turbo.eu/) e sostituisci `export.geojson` tramite Pull Request.

### 2. 💻 Sviluppatori Frontend (Codice e Interfaccia)
Puoi proporre migliorie grafiche o nuove funzioni modificando `index.html`. Alcune idee su cui lavorare:
- Aggiungere filtri rapidi (es. *"Solo laboratori"*, *"Solo aule accessibili"*).
- Aggiungere la possibilità di condividere un link diretto a una specifica aula (es. `?room=Aula+Magna`).
- Migliorare il layout su smartphone e tablet.
- Aggiungere una modalità di navigazione/percorso tra due stanze.

---

## 🚀 Flusso di lavoro su GitHub
1. Controlla la scheda **Issues** in alto per vedere i compiti aperti o proporne uno nuovo.
2. Fai un **Fork** del repository (oppure crea un nuovo **Branch** se sei stato aggiunto come collaboratore).
3. Apporta le tue modifiche e testale in locale (es. con *Live Server* su VS Code o `python -m http.server`).
4. Apri una **Pull Request** descrivendo brevemente cosa hai aggiunto o corretto.

---

## 📄 Licenza e Crediti
- **Dati cartografici:** © Contributori di [OpenStreetMap](https://www.openstreetmap.org/copyright) (ODbL).
- **Fotografie:** [Wikimedia Commons](https://commons.wikimedia.org/) (licenze Creative Commons indicate nelle rispettive pagine file).
- **Motore 3D:** [MapLibre GL JS](https://maplibre.org/).
