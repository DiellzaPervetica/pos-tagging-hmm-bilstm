# Context Matters: HMM dhe BiLSTM për POS Tagging

Projekt i vogël për detyrë aktiviteti në NLP. Kodi dhe shpjegimet gjenden në
**POS_Tagging_HMM_BiLSTM.ipynb**. Komentet dhe udhëzimet janë në shqip;
fjalitë që analizohen janë në anglisht.

## Për çfarë bëhet fjalë?

POS Tagging do të thotë t'i caktojmë secilës fjalë kategorinë gramatikore.
Te “I bought a book”, **book** është emër; te “I will book a flight”, është folje.
Projekti krahason një model statistikor, **HMM**, me një rrjet nervor, **BiLSTM**.

Materiali i dhënë ishte propozim për një eksperiment, jo projekt me rezultate të
gatshme. Notebook-u e realizon atë propozim me dy modele dhe katër eksperimente:

1. Saktësia, Macro F1 dhe koha e trajnimit të të dy modeleve.
2. F1 për secilën kategori gramatikore.
3. Gabimet reale, fjalët e panjohura dhe matricat e ngatërrimeve.
4. Ndikimi i 250, 1 000 dhe 2 500 fjalive të trajnimit.

Rezultatet llogariten nga ekzekutimi. Nuk supozojmë se BiLSTM patjetër fiton.

## Rezultatet e ekzekutimit të përfshirë

Notebook-u është ekzekutuar dhe ruajtur me rezultatet reale. Me 2 500 fjali
trajnimi dhe 9 350 tokenë në test dolën këto vlera:

| Modeli | Accuracy | Macro F1 | Trajnimi |
|---|---:|---:|---:|
| HMM | 92.12% | 0.8441 | 0.09 s |
| BiLSTM | 94.87% | 0.8682 | 110.57 s |

Macro F1 është llogaritur mbi të 12 etiketat; `X` nuk kishte shembuj në test
dhe merr F1 = 0. Kjo e ul mesataren për të dy modelet. Koha e trajnimit dhe
vlerat mund të ndryshojnë pak në pajisje të tjera.

Dosja `rezultatet/` përmban katër grafikët PNG, tabelat CSV dhe konfigurimin
e ekzekutimit. Ato gjenden edhe brenda notebook-ut. Nëse e ekzekuton sërish në
Colab, krahaso rezultatet e reja në notebook; skedarët CSV/PNG të kësaj pakete
janë eksporti i provës lokale.

## Nisja më e lehtë: Google Colab

1. Hape [Google Colab](https://colab.research.google.com/).
2. Zgjidh **File → Upload notebook** dhe ngarko `POS_Tagging_HMM_BiLSTM.ipynb`.
3. Zgjidh **Runtime → Run all**. Duhet internet për bibliotekat dhe dataset-in.
4. Prit derisa të përfundojë trajnimi. Nuk nevojitet GPU; koha varet nga pajisja.
5. Lexo tabelat dhe grafikët e katër eksperimenteve. Notebook-u përfundon te pika 9.
6. Ruaje notebook-un pasi të përfundojë, që rezultatet të jenë të dukshme edhe
   para prezantimit.

Notebook-u është i pavarur: nuk ke nevojë të ngarkosh skedarë të tjerë në Colab.
Për provën e parë mund ta ndryshosh `EPOCHS = 10` në `EPOCHS = 2`;
për rezultatet e prezantimit ktheje në 10 dhe ekzekutoje nga fillimi.

## Në kompjuterin tënd, nëse dëshiron

Në PowerShell, brenda kësaj dosjeje:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m jupyterlab
```

Hape notebook-un dhe ekzekuto qelizat sipas rendit. Nëse instalimi i TensorFlow
nuk përputhet me versionin tënd të Python-it, përdor Colab.
Qeliza e parë e instalimit nevojitet në Colab; lokalisht mund ta kalosh nëse
ke instaluar `requirements.txt`.

## Si ta mësosh për prezantim

Fillo me `PREZANTIMI.txt`, pastaj ndiq shpjegimet mbi çdo qelizë në notebook.
PowerPoint-i `HMM_dhe_BiLSTM.pptx` ka 5 slajde vetëm për arkitekturat dhe dallimet.
Mëso rrjedhën: **të dhënat → ndarja → trajnimi → parashikimi → vlerësimi**.
Nuk ke nevojë të implementosh Viterbi ose LSTM nga zero.

## Zgjedhjet që e mbajnë projektin të thjeshtë

- Një notebook, pa aplikacion web dhe pa databazë.
- Treebank nga NLTK dhe 12 etiketa Universal POS të vitit 2012.
- HMM i gatshëm nga NLTK; BiLSTM me Embedding → Bidirectional LSTM → Dense.
- Të njëjtat të dhëna testimi për të dy modelet; fjalori mësohet vetëm nga trajnimi.
- Fjalët bëhen me shkronja të vogla për të dy modelet. Fjalët me një paraqitje
  në trajnim zëvendësohen me `<UNK>`, që modelet të mësojnë edhe fjalët e panjohura.
- Padding-u injorohet gjatë mësimit dhe hiqet nga metrikat. Fjalitë nuk shkurtohen.
- Një ndarje e rastësishme sipas fjalive dhe një seed; ky është eksperiment
  mësimor, jo riprodhim i rezultateve të artikujve shkencorë. Fjali nga i njëjti
  dokument mund të përfundojnë në ndarje të ndryshme.
- Vetëm një ekzekutim për konfigurim. Për një studim më të fortë do të duheshin
  disa seeds, ndarje sipas dokumenteve dhe përzgjedhje më e gjerë parametrash.

## Burimet

- [NLTK: Hidden Markov Model](https://www.nltk.org/api/nltk.tag.hmm.html)
- [Keras: Bidirectional layer](https://keras.io/api/layers/recurrent_layers/bidirectional/)
- [Petrov et al. (2012): Universal POS Tagset](https://aclanthology.org/L12-1115/)
- [Plank et al. (2016): POS Tagging me BiLSTM](https://aclanthology.org/P16-2067/)

Notebook-u përmban vetëm pikat 1–9 dhe të gjithë kodin e detyrës.
Mjedisi lokal, dataset-i i shkarkuar dhe mjetet e përkohshme të kontrollit
(`.venv/`, `.nltk_data/`, `.verification/`) nuk përfshihen në repository.
