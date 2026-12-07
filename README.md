# Arias, pagina di emergenza e controllo del sito

Due cose, tutte e due gratuite e fuori da Aruba.

## 1. La pagina di emergenza

`index.html` e' il programma completo della Notte dell'Arias con la prenotazione
via WhatsApp. Sta online qui:

**https://n0st0li.github.io/arias-emergenza/**

Serve quando `ariaspoker.it` non risponde: si manda quel link su WhatsApp e su
Instagram e i giocatori hanno lo stesso identico programma, gli orari, i prezzi
e il modo di prenotare.

Caratteristiche: un file solo, zero JavaScript, zero immagini, zero chiamate a
server. Si apre con mezza tacca di rete e dentro il browser di WhatsApp su
iPhone. Ha `noindex`, quindi Google la ignora e non fa concorrenza al sito vero.

La copia di lavoro sta nel repository privato del sito, in `emergenza/index.html`.
Per aggiornare la pagina: si modifica li', poi si copia il file qui e si fa push.

## 2. Il controllo automatico

`.github/workflows/controllo-sito.yml` prova `ariaspoker.it` ogni 10 minuti dai
computer di GitHub. Tre tentativi prima di dire che e' giu', cosi' non si
spaventa per un singhiozzo.

- Sito giu' -> apre una segnalazione in questo repository, e GitHub manda
  l'email al proprietario.
- Sito tornato -> commenta quanto e' durato e chiude la segnalazione da sola.

Gira sulla rete di GitHub, non sulla linea di casa: vede il sito come lo vede un
giocatore qualsiasi.

Attenzione: GitHub spegne i controlli programmati nei repository fermi da 60
giorni. Basta un commit ogni tanto per tenerlo vivo.
