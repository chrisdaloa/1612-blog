---
title: "Qwen4-35B-A3B: il modello aperto che gira su una GPU da 24 GB"
date: 2026-12-04
draft: false
tags: ["ai", "llm", "open-source", "homelab"]
categories: ["Intelligenza Artificiale"]
description: "Qwen4-35B-A3B è uscito con licenza Apache 2.0 e contesto da 1M di token. Quanta memoria serve davvero, cosa finisce sull'SSD e come avviarlo."
cover:
  image: "/images/posts/qwen4-35b-a3b-modello-aperto-gpu-24-gb.png"
  alt: "PC aperto sulla scrivania con scie di luce tra GPU e SSD"
---

Il file della quantizzazione a 4 bit di Qwen4-35B-A3B che Unsloth usa come esempio, UD-Q4_K_XL, pesa 36,2 GB. La stessa Unsloth dice che a 4 bit il modello gira con 21-25 GB tra RAM e VRAM. Non è un errore: una bella fetta di quel file è una tabella che può restare sull'SSD, ed è la parte più interessante di questo rilascio per chi ha una sola scheda in casa.

## Cosa è uscito

Qwen ha pubblicato i pesi il 4 dicembre 2026. La [model card su Hugging Face](https://huggingface.co/Qwen/Qwen4-35B-A3B) indica licenza Apache 2.0, quindi uso commerciale compreso, e un contesto nativo di 1.048.576 token. In ingresso accetta testo, immagini e video.

La sigla va letta così: 35 miliardi di parametri, di cui 3 miliardi attivi. È un MoE (mixture of experts) con 256 esperti. A questi si aggiungono 20 miliardi di parametri di embedding n-gram, la tabella che Unsloth chiama engram, e 2 miliardi per il modulo MTP, che serve ad accelerare la generazione. Chi legge "35B" e fa il conto della memoria a occhio, quindi, sbaglia in partenza.

## Quanta memoria serve

Questi sono i numeri della [guida di Unsloth](https://unsloth.ai/docs/models/qwen4), intesi come RAM più VRAM, oppure memoria unificata:

| Quantizzazione | Memoria richiesta |
|---|---|
| 2 bit | 12-16 GB |
| 3 bit | 17-19 GB |
| 4 bit | 21-25 GB |
| 6 bit | 29-31 GB |
| 8 bit | 41 GB |

Per chi ha 24 GB, che sia una RTX 4090, una RX 7900 XTX o un Mac, il consiglio di Unsloth è partire da UD-IQ4_XS, un download di 32 GB. Non dalla UD-Q4_K_XL citata sopra, che è più grande. Con 16 GB di VRAM si scende a 2 o 3 bit. Con 18 GB di memoria totale c'è la UD-IQ3_XXS, ma con contesto corto.

La differenza tra dimensione del file e memoria occupata sta nell'engram. Secondo Unsloth vale circa il 30% di una quantizzazione a 4 bit. Se hai memoria a sufficienza viene caricato in RAM ed è un po' più veloce, altrimenti resta su disco. Quanto si perde tenendolo sull'SSD la guida non lo quantifica. Un'unità NVMe e qualche decina di GB liberi li metterei comunque in conto.

L'altra cosa da non dare per scontata è il milione di token. È il limite del modello, non di quello che ci sta nella tua scheda. La cache del contesto cresce con la lunghezza, e nella tabella non ho trovato indicato a quale contesto si riferiscano quei numeri. Su 24 GB partirei basso e salirei guardando l'occupazione.

## Come avviarlo con llama.cpp

Serve una versione recente di llama.cpp: il supporto è arrivato con la PR #33626 e Unsloth suggerisce di compilare l'ultimo `master`. Il comando è quello della guida, in cui ho solo cambiato la quantizzazione con quella consigliata per 24 GB:

```bash
./llama.cpp/llama-server \
  -hf unsloth/Qwen4-35B-A3B-GGUF:UD-IQ4_XS \
  --load-mode mmap --lazy-mode on \
  -ot per_layer_token_embd=CPU \
  --temp 1.0 --top-p 0.95 --top-k 20 --min-p 0.0
```

L'opzione `-ot per_layer_token_embd=CPU` tiene la tabella n-gram fuori dalla GPU. Il ragionamento è attivo di default. Per spegnerlo si aggiunge `--reasoning off`, e la guida in quel caso cambia anche il campionamento (temperatura 0,7, top-p 0,8, presence penalty 1,5). Per le immagini va scaricato il file `mmproj-BF16.gguf` e passato con `--mmproj`.

Se hai un Mac, occhio alla versione MLX a 4 bit: pesa 34 GB, è solo testo, e nei test di Unsloth su un M5 Max da 128 GB ha avuto un picco di circa 35-36 GB di memoria. Su una macchina da 24 GB la strada è il GGUF.

## Velocità e benchmark, con le pinze

Per andare più veloce c'è l'MTP, che si attiva aggiungendo `--spec-type draft-mtp --spec-draft-n-max 2`, la profondità consigliata da Unsloth. La tabella di confronto più chiara nella guida riguarda però la profondità 1, con UD-Q4_K_XL e ragionamento spento: sul codice si passa da 174,9 a 224 token al secondo su una RTX 5090, e da 91,2 a 118,5 su un M5 Max. È hardware di fascia alta. Su una 3090 usata o su un mini PC aspettati altri numeri, e non provo a indovinare quali.

Sulla qualità, Unsloth scrive che è il modello più forte sotto i 50 miliardi di parametri. È un'affermazione di chi distribuisce le quantizzazioni, e io la tratto come tale finché non ci sono prove indipendenti. Un primo test esterno è quello di [Sulat](https://news.sulat.com/2026/12/04/qwen4-35b-a3b/), che ha fatto girare una copia a 2 bit su sole 4 vCPU, senza GPU: circa 7,7 token al secondo, tool calling e lettura dei grafici corretti, ma solo 14 test di codice superati su 23. Insomma, gira, però in quelle condizioni non è il modello che vorresti usare per programmare.

## La mia opinione

Non l'ho ancora provato, quindi non ti dico come scrive in italiano o se regge un lavoro da agente. Quello che mi piace sulla carta è la combinazione: Apache 2.0, multimodale e una taglia che sta in una scheda consumer. A ottobre, parlando di [Kimi K3.1 Pro](/posts/kimi-k3-1-pro-prezzi-api-benchmark-pesi/), scrivevo che nei MoE tutti i pesi devono comunque stare da qualche parte. Vale ancora, ma qui un pezzo di quel "da qualche parte" può essere l'SSD, che al GB costa molto meno della VRAM.

Se hai già 24 GB, è un download da fare nel weekend: parti dalla UD-IQ4_XS, contesto contenuto, e provalo sui tuoi task veri prima di sostituire quello che usi oggi. Se invece stai pensando di comprare hardware apposta, aspetta qualche settimana di misure su macchine normali. Intanto le opzioni le ho messe in fila nella guida sui [mini PC per LLM in locale con la RAM alle stelle](/posts/mini-pc-llm-locale-ram-cara-cosa-comprare/).
