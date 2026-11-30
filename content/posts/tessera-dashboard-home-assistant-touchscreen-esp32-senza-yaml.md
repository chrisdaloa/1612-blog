---
title: "Tessera: dashboard Home Assistant su touchscreen ESP32 senza scrivere YAML"
date: 2026-11-30
draft: false
tags: ["arduino", "esp32", "home-assistant", "open-source"]
categories: ["Arduino"]
description: "Tessera porta le dashboard di Home Assistant sui touchscreen ESP32, da 2,8 a 10,1 pollici, con editor drag and drop. Schede supportate, limiti e licenza."
cover:
  image: "/images/posts/tessera-dashboard-home-assistant-touchscreen-esp32-senza-yaml.png"
  alt: "Touchscreen ESP32 con dashboard di Home Assistant composta da riquadri"
---

{{< affiliate-disclosure >}}

Mettere un pannello touch in ogni stanza con ESPHome si poteva già fare, al prezzo di serate passate su YAML e layout LVGL. [Tessera](https://github.com/MaxGramser/homeassistant_espscreen) toglie quella parte: scegli la scheda, la flashi da Home Assistant e componi le pagine trascinando i riquadri. Ne ha scritto [CNX Software il 23 novembre](https://www.cnx-software.com/2026/11/23/tessera-open-source-dashboard-for-home-assistant-runs-on-esp32-touchscreen-devkits/). Quello che segue viene da lì, dal repository e dalla documentazione del progetto, non da una prova sul campo.

## Come funziona

I pezzi sono due. Sullo schermo gira un firmware basato su ESPHome, con l'interfaccia disegnata in LVGL. Dentro Home Assistant c'è Tessera Screen Manager, un'app (quello che chiamavamo add-on) che gestisce schermi, pagine, installazione del firmware e aggiornamenti.

La comunicazione passa dall'integrazione ESPHome nativa, quindi niente MQTT. E quando sposti un riquadro non ricompili nulla: salvi, invii e lo schermo riceve il nuovo layout. Il firmware nuovo arriva via Wi-Fi, a mano o in automatico di notte.

Nei riquadri ci stanno luci, clima, tapparelle, player multimediali, meteo, grafici storici, flussi di energia, allarme, serrature e telecamere. Le serrature chiedono un secondo tocco prima di sbloccare, un dettaglio sensato su un pannello a portata di chiunque passi. Ci sono anche dei plugin, per esempio per voce, raccolta rifiuti e trasporto pubblico. A proposito di bidoni, nel 2019 avevo spiegato come fare un [sensore per la raccolta rifiuti](/posts/home-assistant-sensore-raccolta-rifiuti/) a colpi di template.

L'interfaccia è tradotta anche in italiano e segue la lingua di Home Assistant.

## Quali schede comprare

La gamma va dalla [CYD](https://www.amazon.it/dp/B0CXHPP7DM?tag=16120s-21) da 2,8 pollici (la "Cheap Yellow Display") ai pannelli da 10,1 pollici con ESP32-P4. La [pagina delle schede supportate](https://tessera-maxgramser.on-forge.com/screens) distingue tra stabili, nuove e sperimentali. Queste sono alcune di quelle che al 27 novembre risultavano stabili:

- **CYD ESP32-2432S028**, 2,8 pollici, 320 × 240, touch resistivo da calibrare al primo avvio. Sei riquadri per pagina e niente immagini, perché le manca la memoria: quindi niente telecamere.
- **Guition ESP32-S3-4848S040**, 4 pollici quadrati, 480 × 480, touch capacitivo. È quella che l'autore dice di usare in casa.
- **[Waveshare ESP32-S3-Touch-LCD-4.3](https://www.amazon.it/dp/B0CNCRZWVB?tag=16120s-21)**, 800 × 480. Ha la retroilluminazione sempre accesa, senza standby né modalità notte. In camera da letto la eviterei.
- **Guition JC8012P4A1 V3**, 10,1 pollici, 1280 × 800, ESP32-P4, griglia di partenza da 25 riquadri.

La lista completa è più lunga e comprende altri modelli Guition e Waveshare, il reTerminal D1001 di Seeed e vari pannelli ancora da collaudare. Lo stato cambia in fretta: nella tabella del README la V3 da 10,1 pollici è ancora indicata come sperimentale, sul sito è già stabile.

Occhio alle varianti. Della Guition da 10,1 pollici esistono tre versioni (la prima, la V2 e la V3) che richiedono profili firmware diversi, e anche la CYD ha una variante con un altro controller del display, per ora sperimentale. Prima di ordinare confronta sigla, risoluzione e controller con quelli in tabella: due inserzioni quasi identiche possono nascondere hardware diverso. Prezzi non ne riporto, la fonte non ne dà e cambiano da venditore a venditore.

## Telecamere e voce: dipende dalla scheda

Qui comanda l'hardware. Secondo la documentazione, sulle ESP32-P4 una telecamera aperta a schermo intero va in diretta. Sulle ESP32-S3 con pannello RGB, come la Guition da 4 pollici, il video dal vivo è limitato a uno stream per volta. Altrove ci si accontenta di fermi immagine aggiornati ogni pochi secondi, e alcune schede, CYD compresa, non mostrano proprio immagini.

La voce passa da un plugin e serve una scheda con microfono e altoparlante. Sulla Guition da 10,1 pollici l'audio è dichiarato sperimentale e manca la cancellazione dell'eco: l'assistente sente anche quello che esce dal suo altoparlante. Se cerchi un sostituto dello smart speaker, aspetterei.

## Installazione

Su Home Assistant OS (aarch64 o amd64) il percorso è breve:

1. Aggiungi il repository di Tessera allo store delle app, perché non è in quello standard.
2. Installa Tessera Screen Manager e apri il pannello.
3. Collega lo schermo con un cavo USB dati, scegli la scheda, dai un nome e installa.
4. Quando lo schermo è sul Wi-Fi compare da solo, e scegli i riquadri.

ESPHome Device Builder non serve, la CLI di ESPHome è inclusa. La prima compilazione richiede qualche minuto su un Raspberry Pi. Se il server è lontano dallo schermo, puoi flashare dal tuo computer con Chrome o Edge (con Home Assistant aperto in https) oppure scaricare il file e usare ESPHome Web.

Con Home Assistant Container c'è un'immagine Docker, che la documentazione presenta come una strada nuova. Lì serve un token di lunga durata di un amministratore, e la pagina di gestione non ha un login proprio: ascolta solo su `127.0.0.1:8099` e lì deve restare, a meno di metterci davanti un'autenticazione.

Chi vuole toccare lo YAML può ancora farlo: ogni schermo ha un file di override che sopravvive agli aggiornamenti.

## Cosa valuterei prima

La licenza è AGPL-3.0 (le versioni fino alla 0.4.38 erano MIT e tali restano). Per l'uso in casa cambia poco. Se invece pensi di modificarlo e distribuirlo, o di offrirlo come servizio, gli obblighi sul codice sorgente vanno letti bene.

Il progetto è giovane e corre: repository creato a settembre, app già alla 0.4.108. In cima al README l'autore, Max Gramser, scrive anche che cerca fondi, perché ha un lavoro principale e Tessera sta diventando più grande del tempo che può dedicargli. Lo terrei presente prima di comprare sei pannelli.

C'è poi un punto di sicurezza. Per far funzionare i riquadri, Tessera autorizza ogni schermo a eseguire azioni in Home Assistant. Su un pannello all'ingresso ci penserei due volte prima di mettere allarme e serratura.

La mia idea: partirei da un solo schermo, la Guition da 4 pollici se vuoi qualcosa da tenere in vista, la CYD se ti basta capire se il sistema fa per te. Il 10,1 pollici ha senso quando sai già quali pagine ti servono. Il valore di Tessera sta nell'editor, perché il pannello lo può riorganizzare anche chi in casa non ha mai aperto un file di configurazione. Se poi accanto ci vuoi aggiungere qualche sensore, c'è la mia guida a [sensori e moduli per Arduino ed ESP32](/posts/sensori-moduli-essenziali-per-progetti-arduino-esp32/).

Fonti: [CNX Software](https://www.cnx-software.com/2026/11/23/tessera-open-source-dashboard-for-home-assistant-runs-on-esp32-touchscreen-devkits/), [repository GitHub di Tessera](https://github.com/MaxGramser/homeassistant_espscreen) e [sito del progetto](https://tessera-maxgramser.on-forge.com/).
