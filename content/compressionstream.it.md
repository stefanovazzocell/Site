+++
title = "L'API JS CompressionStream"
slug = "compression_stream_api"
date = 2023-08-04
description = "Alla scoperta dell'API JavaScript CompressionStream"
+++

Di recente mi sono imbattuto nell'API JavaScript `CompressionStream`, che permette di comprimere dati direttamente nel browser in modo trasparente.

<!-- more -->

## La scoperta

Stavo lavorando a un progetto personale in cui dovevo caricare, tramite un'interfaccia web, un file CSV piuttosto pesante su un server in Go per elaborarlo. Il problema era che il CSV poteva superare i 100MB e, usando il piano gratuito di Cloudflare, un upload del genere non sarebbe passato.

All'inizio avevo valutato di chiedere all'utente di comprimere il CSV prima di caricarlo, ma a livello di UX era una pessima idea.
Poi però ho scoperto la [CompressionStream API](https://developer.mozilla.org/en-US/docs/Web/API/CompressionStream) e la [Stream API](https://developer.mozilla.org/en-US/docs/Web/API/Streams_API): secondo [caniuse.com](https://caniuse.com/mdn-api_compressionstream), la prima ha già superato l'80% di diffusione globale ed è supportata da tutti i principali browser.

Grazie a CompressionStream posso comprimere il file nativamente nel browser dell'utente e inviarlo al backend in Go, dove lo decomprimo e leggo le righe del CSV on demand man mano che le elaboro. A quel punto rimando indietro una risposta compressa, che il browser decomprime a sua volta e propone all'utente come file da scaricare.

## Esempio di codice

Il codice JavaScript qui sotto mostra come usare CompressionStream per comprimere un file nel browser, caricarlo sul backend e gestire la risposta per poi farla scaricare all'utente.

```javascript
// Read a file picked by the user, compress it, and turn it into a Blob.
const file = document.getElementById("fileInput").files[0];
const compressStream = file.stream().pipeThrough(new CompressionStream("gzip"));
const blob = await new Response(compressStream).blob();
// Upload data
const response = await fetch("/api/upload", {
    method: "POST",
    body: blob,
})
if (response.status != 200) {
    // TODO: Handle error
    return
}
// Write the response to a Blob while decompressing it.
const decompressStream = response.body.pipeThrough(new DecompressionStream("gzip"))
const resultBlob = await new Response(decompressStream).blob();
// Provide a download link
document.getElementById("downloadLink").download = "file.csv"
document.getElementById("downloadLink").href = window.URL.createObjectURL(resultBlob);
```

Purtroppo non è ancora possibile passare un ReadableStream come body della richiesta a fetch (il che sarebbe più efficiente in termini di risorse rispetto a creare un Blob), dato che è ancora una funzionalità sperimentale. Se ti interessa vedere come potrebbe funzionare in futuro, trovi un esempio sul [blog di Chrome](https://developer.chrome.com/articles/fetch-streaming-requests/).

Lato server uso invece questo scheletro in Go, che gestisce l'endpoint API leggendo in streaming i dati CSV compressi e scrivendo la risposta.

```go
func handler(w http.ResponseWriter, r *http.Request) {
	// GZIP Reader
	gzipReader, err := gzip.NewReader(r.Body)
	if err != nil {
		log.Printf("failed to create gzipReader, err: %v", err)
		w.WriteHeader(http.StatusInternalServerError)
		return
	}
	defer gzipReader.Close()
	// Limit decompressed size to guard against gzip bombs (e.g., 256 MiB)
	const maxDecompressedBytes = 256 << 20
	limitedReader := io.LimitReader(gzipReader, maxDecompressedBytes)
	// CSV Reader
	csvReader := csv.NewReader(limitedReader)
	// Prepare to write response
	responseBuffer := bytes.Buffer{}
	gzipWriter, err := gzip.NewWriterLevel(&responseBuffer, gzip.BestCompression)
	if err != nil {
		log.Printf("failed to create gzip writer: %v", err)
		w.WriteHeader(http.StatusInternalServerError)
		return
	}
	csvWriter := csv.NewWriter(gzipWriter)
	// Process entries
	for {
		// Read row
		record, err := csvReader.Read()
		if err == io.EOF {
			break
		} else if err != nil {
			log.Print(err)
			w.WriteHeader(http.StatusInternalServerError)
			return
		}
		// TODO: Process entry, optionally write to csvWriter
		_ = record
	}
	// Close writers and submit response
	if err := gzipReader.Close(); err != nil {
		log.Printf("error while closing gzipReader: %v", err)
		w.WriteHeader(http.StatusInternalServerError)
		return
	}
	csvWriter.Flush()
	if err := csvWriter.Error(); err != nil {
		log.Printf("error while flushing csvWriter: %v", err)
		w.WriteHeader(http.StatusInternalServerError)
		return
	}
	if err := gzipWriter.Close(); err != nil {
		log.Printf("error while closing gzipWriter: %v", err)
		w.WriteHeader(http.StatusInternalServerError)
		return
	}
	if _, err := w.Write(responseBuffer.Bytes()); err != nil {
		log.Printf("error while writing response: %v", err)
	}
}
```

## Conclusioni

Questo approccio torna molto utile quando gli utenti devono caricare file potenzialmente grandi da una pagina web, soprattutto se la banda o il limite massimo di upload sono un vincolo.

Spero che il supporto per [ReadableStream nel body delle richieste fetch](https://caniuse.com/mdn-api_request_request_request_body_readablestream) migliori presto, soprattutto su Safari e Firefox.

Forse è arrivato il momento di rimettere mano al mio progetto personale [Rocket](https://rkt.one/), ma questo è materiale per un altro articolo.
